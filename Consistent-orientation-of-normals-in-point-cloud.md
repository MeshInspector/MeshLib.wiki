Many algorithms for point clouds require consistent orientation of normals in all points to understand where the object has inside and outside. It is not an easy task to achieve. The most famous algorithm here is [Surface Reconstruction from Unorganized Points](https://hhoppe.com/proj/recon/), and it is based on orientation propagation along Minimum Spanning Tree. This algorithm is implemented with certain variations in several software packages and libraries, including MeshLib. Also MeshLib provides another algorithm that can outperform the former in many real cases as will be shown below.

## Sample case

Let us take an example point cloud of a triumphal arch from Eastern Europe, containing almost 300'000 points. Unoriented normals were computed by MeshLib and shown here:

![unoriented normals](https://github.com/user-attachments/assets/c884c149-e670-4cdc-8dae-db3747ff5d34)

Blue points have normals toward the camera, and yellow ones - away from camera. So the lack of consistent orientation is visible.

### Open3D

[Open3D](https://www.open3d.org/) is a library with Python interface, that can solve this task as follows:
```python
import open3d as o3d
import time

pcd = o3d.io.read_point_cloud("arch-unoriented_normals.xyzn")

start = time.time()
pcd.orient_normals_consistent_tangent_plane(16)
end = time.time()
print('Open3d orient normals time: ', end - start, 'sec')

o3d.io.write_point_cloud("arch-open3d-orientation.xyzn", pcd)
```
Open3D result:

![arch-open3d-orientation](https://github.com/user-attachments/assets/c2d5e693-0feb-4cd0-838f-71c0780f22c1)

Red arrows point on the places with incorrect orientation of normals, which are numerous.

### CloudCompare

CloudCompare is a free software implementing normal orientation algorithm. Here it was launched from UI.

1. Open input file as ASCII cloud:

![image](https://github.com/user-attachments/assets/a8cb2d8c-6568-426d-a5ac-88b7b813b27a)

2. Select imported object and Orient normals with Minimum Spanning Tree with 16 neighbors of each node:

![image](https://github.com/user-attachments/assets/1f701faf-8045-4905-ba00-7cdd362a2783)

![image](https://github.com/user-attachments/assets/4132df11-2779-4a76-9f8d-69af12666edd)

3. Invert all normals (since they are formed on step 2. mostly inside) and export the result in file.

CloudCompare result:

![arch-cloudcompare-orientation](https://github.com/user-attachments/assets/1c7bd161-709d-4add-b1a4-5fef1dbb96a8)

Red arrows point on the places with incorrect orientation of normals, which are less numerous than in Open3D, but still visible.

### MeshLib

Advanced normals orientation of MeshLib can be invoked from Python as well:

```python
import meshlib.mrmeshpy as mr
import time

cloud = mr.loadPoints("arch-unoriented_normals.xyzn")

start = time.time()
settings = mr.TriangulationHelpersSettings()
settings.numNeis = 16
allLocal = mr.buildUnitedLocalTriangulations(cloud, settings)
cloud.normals = mr.makeOrientedNormals(cloud, allLocal)
end = time.time()
print('MeshLib make oriented normals: ', end - start, 'sec')

mr.savePoints(cloud, "arch-meshlib-normals.xyzn")
```

MeshLib result:

![arch-meshlib-normals](https://github.com/user-attachments/assets/d6524d70-295c-4e13-9aea-6bcb20c191e8)

No visual inconsistencies in the normals can be seen.

### Data files

* [arch-unoriented_normals.xyzn.zip](https://github.com/user-attachments/files/17394258/arch-unoriented_normals.xyzn.zip)
* [arch-open3d-orientation.xyzn.zip](https://github.com/user-attachments/files/17394327/arch-open3d-orientation.xyzn.zip)
* [arch-cloudcompare-orientation.xyzn.zip](https://github.com/user-attachments/files/17394331/arch-cloudcompare-orientation.xyzn.zip)
* [arch-meshlib-normals.xyzn.zip](https://github.com/user-attachments/files/17394336/arch-meshlib-normals.xyzn.zip)

### Performance measurements

Apart of result correctness, the performance of the implementations is also very important especially for huge point clouds.

Below measurements were made on a computer with
```
OS: Windows 11
CPU: AMD Ryzen 9 3900X 12-Core Processor, 24 Concurrent Threads
Memory: 64 Gb
```

| Implementation       | Time     |
| -------------------- | -------- |
| Open3D 0.18.0        | 11.3 sec |
| CloudCompare v2.13.1 | 4 sec    |
| MeshLib v3.0.0.40    | 0.5 sec  |

MeshLib is a clear winner in this example, both from quality perspective, and also it is the fastest in particularly because of excellent parallelization.

## MeshLib's advanced algorithm

The idea behind the classical Minimum Spanning Tree algorithm is to construct the graph with nodes in cloud points, and edges among given number of closest points. Then every edge is given a weight depending on Euclidean distance between two points it connects, and absolute value of dot product of their unoriented normals. Iterative Minimum Spanning Tree construction is equivalent to finding the edge with the smallest weight, connecting one point from already processed set and another point from yet unprocessed points, and the reached unprocessed point gets its orientation there and the algorithm goes on.

MeshLib goes further by considering independently constructed local Delaunay triangulations around each point. Here for example two near points are shown, each with its own local Delaunay triangulation:

![image](https://github.com/user-attachments/assets/142ff799-3402-4005-88bd-2842c83c1b7e)
![image](https://github.com/user-attachments/assets/e5fd63ad-9485-4d03-a97d-b1baed76a79c)

The orientation starts from most distant point from the center of point cloud, where the normal is oriented outside. Then the algorithm finds the unoriented point with the largest amount of local triangles present in local triangulations of already oriented points, and the found unprocessed point gets its orientation there and the algorithm goes on. Considering neighbor points sharing at least one triangle from local Delaunay triangulations allows filter out unrelated points, which both improves the quality and the performance of the algorithm.