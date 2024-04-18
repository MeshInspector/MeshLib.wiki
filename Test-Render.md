## How to run the test

1. Start MeshInspector with `-develop` command line option. 
2. Go to `Test` tab of the ribbon.
3. Click on `Test Render` to open the dialog.
4. Click on `Create Mesh` in the dialog.
5. Click `Start` to run the test.
6. Put the value `Avg. FPS` in the table below:

![image](https://github.com/MeshInspector/MeshLib/assets/3136125/282bbe5f-8a09-4b24-a275-4a9abd4ed2ff)

## How to change MSAA setting

1. Go to `Home` tab of the ribbon.
2. Click on `Settings` to open the dialog.
3. Select `3D View` tab in the dialog.
4. Change the setting in MSAA group.
5. Restart the application to apply new settings.

![image](https://github.com/MeshInspector/MeshLib/assets/3136125/ce13a039-bf35-4a75-ae37-242467019d71)

## Results 

Below are the results of running Test Render with default 2M triangle sphere on various graphics cards:

| Manufacturer | Model                   | Driver version    | Screen resolution     | MSAA | MeshInspector |  OS          | FPS                |
|--------------|-------------------------|-------------------|-----------------------|------|---------------|--------------|--------------------|
| Nvidia       | GeForce GTX Titan X     | 516.94            | 1920 x 1200           |      | 0.0.127.22    | Windows 10   | 60 (Maximal)       |
| Nvidia       | GeForce GTX 1080 Ti     | 510.60            | 2560 x 1440           |      | 0.0.127.22    | Ubuntu 20.04 | 60 (Maximal)       |
| Intel        | HD Graphics 620         | 30.0.100.9865     | 2560 x 1440           |      | 0.0.127.29    | Windows 10   | 16                 |
| Intel        | HD Graphics 620         | 30.0.100.9865     | 1920 x 1080           |      | 0.0.127.29    | Windows 10   | 22                 |
| Intel        | HD Graphics 520         | 25.20.100.6518    | 1366 x 768            |  Off | 0.0.127.42    | Windows 10   | 43.0               |
| Intel        | HD Graphics 520         | 25.20.100.6518    | 1366 x 768            |   8  | 0.0.127.42    | Windows 10   | 27.2               |
| AMD          | Radeon Vega 8 (Cezanne) | 5.15.0-56-generic | 1440 x 900            |  Off | 0.0.127.43    | Ubuntu 22.04 | 89                 |
| AMD          | Radeon Vega 8 (Cezanne) | 5.15.0-56-generic | 1440 x 900            |   8  | 0.0.127.43    | Ubuntu 22.04 | 34                 |
| Intel        | HD Graphics 4000        | 10.18.10.5161     | 1920 x 1200           |  Off | 0.0.127.35    | Windows 10   | 20                 |
| Intel        | HD Graphics 4000        | 10.18.10.5161     | 1920 x 1200           |   8  | 0.0.127.35    | Windows 10   | 12                 |
| Apple        | M2 Pro                  |MacOS 13.4 embedded| 3456 x 1958           |  Off | 2.2.0.79      | Ventura 13.4 | 120 (Maximal)      |
| Apple        | M2 Pro                  |MacOS 13.4 embedded| 3456 x 1958           |  4   | 2.2.0.79      | Ventura 13.4 | 120 (Maximal)      |
| Apple        | M1, 7-Core GPU          |MacOS 13.0 embedded| 2560 x 1440           |  Off | 0.0.128.2     | Ventura 13.0 | 66.0               |
| Apple        | M1, 7-Core GPU          |MacOS 13.0 embedded| 2560 x 1440           |  4   | 0.0.128.2     | Ventura 13.0 | 39.6               |
| Apple        | Intel Iris 1536 MB      |MacOS 12.6 embedded| 1920 x 1080           |  Off | 0.0.128.21    | Monterey 12.6| 42.8               |
| Apple        | Intel Iris 1536 MB      |MacOS 12.6 embedded| 1920 x 1080           |  8   | 0.0.128.21    | Monterey 12.6| 24.6               |
| Nvidia       | GeForce 310M            | 342.01            | 1366 x 768            |  Off | 0.0.127.36    | Windows 10   | 15                 |
| Nvidia       | GeForce 310M            | 342.01            | 1366 x 768            |   8  | 0.0.127.36    | Windows 10   | 8                  |
| Nvidia       | GeForce GTX 1050 Ti     | 526.98 Game Ready | 1920 x 1080           |      | 0.0.127.36    | Windows 10   | 60 (Maximal)       |
| Nvidia       | GeForce MX 450          | 526.56 Game Ready | 3840 x 2160 zoom 150% |      | 0.0.127.43    | Windows 11   | 44.2               |
| Nvidia       | GeForce RTX 3070 Laptop | 527.56 Game Ready | 1920 x 1080 zoom 125% |   8  | 0.0.128.2     | Windows 11   | 237.7              |
| Intel        | UHD Graphics            | 31.0.101.2114     | 1920 x 1080 zoom 125% |  Off | 0.0.128.2     | Windows 11   | 48                 |
| Intel        | UHD Graphics            | 31.0.101.2114     | 1920 x 1080 zoom 125% |   8  | 0.0.128.2     | Windows 11   | 30.4               |
| Intel        | HD Graphics 530         | 31.0.101.2111     | 2560 x 1440           |   8  | 0.0.128.2     | Windows 10   | 21.9               |
| Intel        | HD Graphics 530         | 31.0.101.2111     | 2560 x 1440           |  Off | 0.0.128.2     | Windows 10   | 35.8               |
| Nvidia       | GeForce GTX 970         | 516.94            | 2560 x 1440           |   8  | 0.0.128.2     | Windows 11   | 60 (Maximal)       |
| AMD          | Radeon 780M             | Linux 6.9.0-rc4, Mesa 24.0.5 | 2944 x 1840        |  Off | 2.4.0.159     | Arch Linux   | 81.3       |
| AMD          | Radeon 780M             | Linux 6.9.0-rc4, Mesa 24.0.5 | 2944 x 1840        |   4  | 2.4.0.159     | Arch Linux   | 72.5       |
| AMD          | Radeon 780M             | Linux 6.9.0-rc4, Mesa 24.0.5 | 2944 x 1840        |   8  | 2.4.0.159     | Arch Linux   | 60.3       |
| Nvidia       | GeForce RTX 4050 Laptop | 31.0.101.2111     | 1920 x 1080 zoom 125% |   8  | 2.4.0.192      | Win 11      | 236.9              |
| AMD          | Radeon RX Vega 7        | Linux 6.6.27-1-lts | 1920 x 1080          |   8  | 2.4.0.193      | Arch Linux  | 59.1               |
| Nvidia       | GeForce RTX 3060        | 546.12            | 3840 x 2160 zoom 150% |   8  | 2.4.0.197     | Windows 11   | 58.9               |
| Nvidia       | GeForce RTX 4060 Laptop | 552.22 Game Ready | 2560 x 1440 zoom 150% |   2  | 2.4.0.197      | Windows 11  | 161.9              |
| Nvidia       | RTX A2000 12GB/PCIe/SSE2 | 4.3.0 NVIDIA 551.52 | 2560 x 1440         |  16  | 2.4.0.198      | Windows 11  | 59.1              |