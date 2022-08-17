# MILESTONE 1: Go to Pose / point to point nav
# MILESTONE 2: Basic Mission control - navigate around obstacles


- Create development docker container for project
- Base docker image of moveitstudio hackathon image
  - volume map siteconfig into container
  - colcon build should build siteconfig, NOT studio
  - studio tutorial should be the jumping off point for establishing dev container 
- Create site config using tutorial
- Pull in nav2 as dep
  - Needs to be source.
- Pull in gazebo (ignition) as dep
  - def of done: gazebo launches
- 2 launch files:
  - Simulator launch file
  - system(?) launch file

- Simulator launch file depends on system launch file
- Simulator launch file should launch studio and gazebo [Sim step 1]

- System launch file launches Nav2

- Establish that Nav 2 tutorial functions
  - ensure success
  - use as config jumping point

- Nav 2 config aligns with c3pzero config

- Port c3pzero simulation [Sim step 2]
  - ensure simulation specifically uses gazebo ignition
  - def of done: send twist on cmd_vel and robot should move. Also add ground truth odom.

- Send goal from MoveIt Studio to Nav 2
  - add behavior in siteconfig to send goal position to Nav 2
  - write behavior that allows user to type in (x, y, yaw) and send this coord to Nav 2

- Send Nav 2 goals to Gazebo and publish odom

-- END [MILESTONE 1] --

- Behavior that reads yaml file of goal locations(key | coord(x,y,yaw) pairs) [MILESTONE 2]
  - When user loads behavior in Studio, Robot performs mission successfully 
  - behavior will read in locations from yaml file sequentially
  - Robot will loop through goal positions

Milestone 2 track 1: Simulation Env/world additions
- add obstacles to gazebo
- add static map
  - use Gimp
  - map params defined in yaml
- in a separate launch file, launch Gazebo with obstacles
  - empty world will be maintained
  - world with obstacles is a new world file
- Verify Gazebo publishes laser scan messages via lidar
- Nav 2 needs to load map
  - Define cost map params
- With Go to Pose behavior, Robot should be able to navigate around obstacles

Milestone 2 track 2: Enhance mission control
- update mission yaml with flags for robot state
- define home location
  - home location should be free of obstacles and should be able to navigate to other goal poses
  - home =/= dock
- Robot publishes home states on ready
- When robot receives "Go Home" message, Robot should return home when in "wait/ready state"
- When robot receives "Go Next" message, Robot should proceed with next mission when in "wait/ready state"
- On mission failure, Robot returns home

- Implement BT that takes 
- robot will successful execute mission that requires robot to navigate from home pose to sequential named goal poses before returning home 