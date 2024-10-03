# KHI Robot でやること

- [x] ひとつのロボットでモデルを表示する
   - [x] URDF ファイルを RViz で表示する
   - [x] *description を colcon ビルドする
   - [x] URDF ファイルを Gazebo で表示する
- [ ] ひとつのモデルをコントロールする
   - [x] ROS2 Control で制御する
   - [ ] Gazebo プラグインで制御する
   - [x] GZ ROS2 Control で制御する
   - [x] カスタムハードウェアを実装する
   - [ ] カスタムコントローラーを実装する

# 覚書

- Ubuntu 24.04 は MESA ドライバを更新する必要がある

```sh
$ sudo apt install mesa-utils software-properties-common -y
$ glxinfo | grep "OpenGL version"
OpenGL version string: 4.5 (Compatibility Profile) Mesa 24.0.9-0ubuntu0.1
$ sudo add-apt-repository ppa:kisak/kisak-mesa -y
$ sudo apt update && sudo apt upgrade -y
$ glxinfo | grep "OpenGL version"
OpenGL version string: 4.5 (Compatibility Profile) Mesa 24.1.5 - kisak-mesa PPA
```

- `colcon-argcomplete.sh` がない -> `colcon_cd.sh` を使う

# Templates

## CMakeLists.txt for Custom Hardware

```cmake
cmake_minimum_required(VERSION 3.16)
project(your_package LANGUAGES CXX)

if(CMAKE_CXX_COMPILER_ID MATCHES "(GNU|Clang)")
  add_compile_options(-Wall -Wextra -Wpedantic -Wno-implicit-fallthrough)
endif()

# set the same behavior for windows as it is on linux
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)

# find dependencies
find_package(ament_cmake_auto REQUIRED)
ament_auto_find_build_dependencies()

# COMPILE
ament_auto_add_library(
  ${PROJECT_NAME}
  NO_TARGET_LINK_LIBRARIES
  SHARED
  src/custom_hardware.cpp
)
target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_17)

# Export hardware plugins
pluginlib_export_plugin_description_file(hardware_interface ${PROJECT_NAME}.xml)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_auto_package()
```

