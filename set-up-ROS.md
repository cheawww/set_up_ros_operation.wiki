# open ros master 

`roscore` 

open gazebo turtlebot 2

`roslaunch turtlebot_gazebo turtlebot_world.launch`

path to map

`roslaunch turtlebot_gazebo amcl_demo.launch map_file:=/home/vladilena/map.yaml`

open rviz

`roslaunch turtlebot_rviz_launchers view_navigation.launch`


## set up piper tts

`echo '{text to speech}' | \ ./piper/piper --model en_GB-semaine-medium.onnx --output_file {name file}.wav`


openc camera

`roslaunch usb_cam usb_cam-test.launch`