Many algorithms for point clouds require consistent orientation of normals in all points to understand where the object has inside and outside. It is not an easy task to achieve. The most famous algorithm here is [Surface Reconstruction from Unorganized Points](https://hhoppe.com/proj/recon/), and it is based on orientation propagation along Minimum Spanning Tree. This algorithm is implemented with certain variations in several software packages and libraries, including MeshLib. Also MeshLib provides another algorithm that can outperform the former in many real cases as will be shown below.

## Sample case

Let us take an example point cloud of a triumphal arch from Eastern Europe, containing almost 300'000 points. Unoriented normals were computed by MeshLib and shown here:

![unoriented normals](https://github.com/user-attachments/assets/c884c149-e670-4cdc-8dae-db3747ff5d34)

Blue points have normals toward the camera, and yellow ones - away from camera. So the lack of consistent orientation is visible.

# Data files

* [arch-unoriented_normals.xyzn.zip](https://github.com/user-attachments/files/17394258/arch-unoriented_normals.xyzn.zip)
* [arch-open3d-orientation.xyzn.zip](https://github.com/user-attachments/files/17394327/arch-open3d-orientation.xyzn.zip)
* [arch-cloudcompare-orientation.xyzn.zip](https://github.com/user-attachments/files/17394331/arch-cloudcompare-orientation.xyzn.zip)
* [arch-meshlib-normals.xyzn.zip](https://github.com/user-attachments/files/17394336/arch-meshlib-normals.xyzn.zip)

# Performance measurements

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