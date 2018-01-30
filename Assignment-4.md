The following are notes from working through Labs 11-18.

# Lab 11: Visualizations in ROS with RViz

## Basics
* RViz is a ROS node that lets you visualize ROS topics (it's different from Gazebo, which is a *simulator*)
* You can launch RViz with `rosrun rviz rviz`

## Configs
* The set of topics you're visualizing, and the way they are being visualized, is stored in an RViz config.
* You can launch configs with the command line using `rosrun rviz rvis -d <config path>`

## Switching between Gazebo and the real robot
* Run `setrobot astro` to interact with the real robot
* Run `setrobot sim` to interact with the simulated robot.

## Tasks
✅ Make sure you can view the robot in RViz

# Lab 12: Markers in RViz

## Basics
* Markers are custom objects-to-visualize that you can publish in ROS, either as single `Marker` or multi-marker `MarkerArray` messages.
* The Marker type is documented [here](docs.ros.org/api/visualization_msgs/html/msg/Marker.html).  

## Writing Nodes to Visualize Topics
* When writing nodes to visualize topics, you should create a class to maintain the visualization state, and then, in the main method, attach a callback method from that class to the topic you're trying to visualize.
* After creating a publisher, you will usually need to sleep a bit (`rospy.sleep(0.5)`) to wait for subscribers to subscribe to your topic.

## Tasks
✅ Make a robot-odometry following path generator (`applications/marker_demo.py`)

# Lab 13: Interactive Markers in RViz

## Basics
* Interactive markers _need_ an `InteractiveMarkerServer` instance to be running.  The server will interact with RViz (or web RViz) on behalf of your node.
* The actual topic you subscribe to in the client is `<InteractiveMarkerServer name>/update`.  The client sends messages back (e.g. user interactions) via the `<InteractiveMarkerServer name>/feedback` topic.

## Tasks

✅ Make a clickable interactive marker (`applications/interactive_marker_demo.py`)

# Lab 14: Odometry & Rotations

## Basics

* The `/odom` topic tells you the pose of the robot relative to the pose it was in when it started keeping track of odometry.
* There are lots of formats for 3D rotations; the most interpretable is probably the 3x3 rotation matrix.  The columns of a rotation matrix give the unit vectors of the transformed space, in the coordinates of the original space.
* Quaternions are another format. They're hard to interpret, but compact.  The unit quaternion is `w=1, x=0, y=0, z=0` (representing no rotation).

## Tasks
(None)

# Lab 15: Driving with Odometry

## Basics
* Circular movement math can be trickier than normal movement math since there are two ways to move to a given angle.
* You can use the modulo `%` operator to limit things to a range (frequently you'll want to limit radians between 0 and 2pi by taking `angle % (2 * math.pi)`.
* When trying to get the robot to a specific position, it's usually a good idea to include some sort of speed falloff as it gets closer to the target (for a _very_ simple approximation to a [PID Controller](https://en.wikipedia.org/wiki/PID_controller), I guess)

## Tasks
✅ Update `base.py` to support `go_forward()` and `turn()`

# Lab 16: Mapping and Navigation

## Basics
* AMCL = "Adaptive Monte Carlo Localization", a way to localize within a known map.

## Tasks
✅ Save a SLAM RViz config file to `/applications/config/navigation.rviz`
✅ Save a SLAM launch file `/applications/launch/build_map.launch`
✅ Save a navigation/localization launch file in `applications/launch/nav_rviz.launch`

# Lab 17-18

## Tasks