# Otonom Denizaltı – ROS 2 Gazebo Simülasyonu

ROS 2 (Humble) ve Gazebo ile hazırlanmış bir denizaltı robot modeli. Model URDF/Xacro ile tanımlandı; RViz'de görüntülenebiliyor ve Gazebo'da simülasyon ortamına eklenebiliyor.

## Paketler

| Paket | İçerik |
|---|---|
| `submarine_description` | Denizaltının URDF/Xacro modeli (gövde, burun, üst ve alt yüzgeç, yatay ve dikey pervane), RViz ayar dosyası ve görüntüleme launch dosyaları |
| `submarine_bringup` | Modeli `robot_state_publisher` ile yayınlayıp Gazebo'ya ekleyen launch dosyası |

## Kurulum

Gerekenler: Ubuntu 22.04, ROS 2 Humble, Gazebo ve `gazebo_ros_pkgs`.

```bash
git clone https://github.com/Kadir11511/ros2_ws.git
cd ros2_ws
colcon build
source install/setup.bash
```

## Çalıştırma

Modeli RViz'de görüntülemek için:

```bash
ros2 launch submarine_description display.launch.py
```

Modeli Gazebo'da açmak için:

```bash
ros2 launch submarine_bringup submarine_gazebo.launch.xml
```

## Kullanılan teknolojiler

ROS 2 Humble, Gazebo, URDF/Xacro, RViz2, Python (launch), CMake (ament_cmake)
