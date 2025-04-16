This pages contains documentation on various common tasks that we tend to have to do in ROS.

Contents:
  - [Convert Rosbags](#convert-rosbags)
  - [ROS Clock Timers](#ros-clock-timers)
  - [Image Transport](#image-transport)
  - [Topic Latching](#topic-latching)
  - [Getting Around Inheriting From Node](#getting-around-inheriting-from-node)
  - [Private Linkage with Ament Targets](#private-linkage-with-ament-targets)

### Convert rosbags

[This](https://pypi.org/project/rosbags/) will handle the conversion process. Running the conversion:
```
python3 -m virtualenv path/to/env --download
source path/to/env/bin/activate
pip install rosbags

rosbags-convert --src path/to/ros1.bag --dest path/to/ros2
```
You may have to rewrite the ROS1 bag (in ROS1 via [this](https://github.com/MIT-SPARK/spark_dataset_interfaces/blob/main/scripts/rewrite_bag.py)).

Playing back converted rosbags may require overriding `/tf_static`. This can be done via creating a YAML file with the contents
```yaml
/tf_static:
  depth: 1
  durability: transient_local
```
and then specifying the overrides when playing the bag via
```
ros2 bag play PATH_TO_BAG --qos-profile-overrides-path tf_override.yaml
```
It may be possible to rewrite the ros2 bag to change the QoS profile to avoid this, but the conversion tool does not support this yet.

### ROS Clock Timers

Note that non-wall clock timers require an extra `reset`:
```cpp
// Example written in the body of a class inheriting from rclcpp::Node

using namespace std::chrono_literals;
// normal timer creation
auto wall_timer = create_wall_timer(500ms, std::bind(&callback, this));
// ROS clock timer creation
auto ros_timer = create_timer(this, get_clock(), rclcpp::Duration::from_seconds(0.02), std::bind(&callback, this));
ros_timer->reset(); // note the pointer dereference here
```

### Image Transport

**New:** Probably best not to use `image_transport`, as it doesn't allow for use of the node interfaces abstraction and appears hard to actually make use of intra-process communication when using components.

```cpp
// must be called outside of the constructor so shared_from_this works
auto transport = image_transport::ImageTransport(shared_from_this());
```

### Topic Latching

```cpp
auto pub = create_publisher<std_msgs::msg::String>("topic", rclcpp::QoS(1).transient_local());
```

Depending on the ROS2 version, this may also require running echo with the option `--qos-durability transient_local`.
At least on iron, this requires changing the subscription settings in RViZ (to be `transient_local`).

### Getting around inheriting from Node

Publishers and subscribers without inheriting from `rclcpp::Node` (e.g., situations where in ROS1 we used to use plain `ros::NodeHandles` that were namespaced under the true node) can be emulated via
```cpp
#include <rclcpp/node_interfaces/node_interfaces.hpp>
#include <rclcpp/node_interfaces/node_base_interface.hpp>
#include <rclcpp/node_interfaces/node_topics_interface.hpp>
#include <rclcpp/node_interfaces/node_parameters_interface.hpp>
#include <rclcpp/create_publisher.hpp> // probably not needed if you include node.hpp

using NodeHandle = rclcpp::node_interfaces::NodeInterface<rclcpp::node_interfaces::NodeBaseInterface,
                                                          rclcpp::node_interfaces::NodeTopicsInterface,
                                                          rclcpp::node_interfaces::NodePArametersInterface>;

NodeHandle nh(node); // where node is (typically) something that inherits from rclcpp::Node

auto pub = rclcpp::create_publisher<std_msgs::msg::String>(nh, "some_topic", 1);
```

See [here](https://github.com/MIT-SPARK/Ianvs/include/node_handle.h) for our standard implementation of a ROS1-like node handle.

### Private Linkage with Ament Targets

To get private linkage, you need to create a shim interface target:
```cmake
find_package(visualization_msgs REQUIRED)  # interface package we would like to hide

add_library(cool_library SHARED src/some_library_file.cpp)

## We can't use the normal approach because visualization_msgs::visualization_msgs does not exist
## and we can't predict the actual target name to link against for interfaces
# target_link_libraries(cool_library PRIVATE visualization_msgs::visualization_msgs)

## Don't do this! this will take forever to compile
# target_link_libraries(cool_library PRIVATE ${visualization_msgs_LIBRARIES})

# This is the correct approach (you can add more deps as needed)
add_library(private_shim INTERFACE)
ament_target_dependencies(private_shim INTERFACE visualization_msgs)
target_link_libraries(cool_library PRIVATE private_shim)
```