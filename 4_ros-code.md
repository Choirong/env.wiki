# catkin code
https://adioshun.gitbooks.io/ros_autoware/content/Fundamentals/catkin-make.html

# ros pkg problem
First, you must have to catkin_make instead of catkin_build 

~~~shell
$ mkdir ~/catkin_ws
$ mkdir ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ git clone https://github.com/robopeak/rplidar_ros
$ cd ~/catkin_ws
$ ls -l /dev/ttyUSB0
$ sudo chmod 666 /dev/ttyUSB0
$ catkin_make rplidarNode
$ source ~/catkin_ws/devel/setup.bash
$ roscd {rplidar_ros}
$ roslaunch {rplidar_ros} {view_rplidar.launch}
~~~

# ros code
https://happyobo.github.io/ros/ros6-post/
http://www.ctplex.com/tech/ros/ros-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%9A%94%EC%95%BD/

# ros gazebo

~~~shell
roslaunch gazebo_ros empty_world.launch
~~~

# create a workspace for catkin
http://wiki.ros.org/catkin/Tutorials/create_a_workspace

# When you got error with catkin_make
I can't solve this problem. But it worked well with new 'catkin_ws1'

# Care when you use catkin_init_workspace
https://robertchoi.gitbook.io/ros/install

# rospy.Subscriber
rospy.Subscriber('<topic-name>',<message_type>, callback)

~~~python
rospy.Subscriber('/customizableTable/Cuboid', Vector3, callback)
~~~

If you wanna know <message_type>
~~~shell
rostopic info {topic_name}
~~~
And example 'from geometry_msgs import Vector3

# python rostopic publisher
https://stackoverflow.com/questions/70070413/is-this-the-right-way-to-publish-msg-to-the-topic