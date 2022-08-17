- Create development docker container for project
- Base docker image of moveitstudio hackathon image
  - volume map siteconfig into container
  - colcon build should build siteconfig, NOT studio
  - studio tutorial should be the jumping off point for establishing dev container 
- Create site config using tutorial
- Pull in nav2 as dep
- Pull in gazebo (ignition)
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

- Send goal from MoveIt Studio to Nav 2
  - add behavior in siteconfig to send goal position to Nav 2

- Send Nav 2 goals to Gazebo and publish odom