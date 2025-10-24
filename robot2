from launch import LaunchDescription
from launch_ros.actions import Node
import os

def generate_launch_description():
    # Path to the URDF file
    urdf_path = os.path.join(
        os.path.dirname(__file__),
        '../urdf/basic_robot.urdf'
    )

    # Read the URDF content
    with open(urdf_path, 'r') as infp:
        robot_desc = infp.read()

    # Create and return the LaunchDescription
    return LaunchDescription([
        # Node to publish the robot description
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            parameters=[{'robot_description': robot_desc}]
        ),

        # Node to open RViz2 for visualization
        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz2',
            output='screen'
        )
    ])
