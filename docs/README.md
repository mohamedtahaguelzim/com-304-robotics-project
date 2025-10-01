# EPFL Robotics Track – TurtleBot4 Troubleshooting Docs

This comprehensive troubleshooting guide covers common issues encountered when working with ROS2 Humble and TurtleBot4. Issues are organized by category for easy navigation and systematic diagnosis.

---

## Hardware/Physical Issues

### Problem: Raspberry Pi Power LED Not Illuminated
**Symptoms:**
- Robot does not turn on or respond
- No access point visible
- Complete system unresponsiveness

**Cause:**
- Raspberry Pi not receiving power from Create 3 base
- USB-C connection loose or damaged
- Create 3 power adapter board not fully inserted

**Fix:**
- Check USB-C connection between Create 3 and Raspberry Pi
- Ensure Create 3 power adapter board is fully inserted
- Verify Create 3 battery is charged by placing on dock
- Check for loose connections in power chain

---

### Problem: TurtleBot4 WiFi Access Point Not Visible
**Symptoms:**
- Cannot see "Turtlebot4" WiFi network
- Unable to connect to robot wirelessly
- Robot appears powered but not accessible

**Cause:**
- Physical obstruction of WiFi antenna
- Ribbon cable or fan wires blocking WiFi module
- System not fully booted (wait 30+ seconds)

**Fix:**
- Check for wire obstructions around Raspberry Pi WiFi module
- Ensure ribbon cable to UI PCBA is not blocking antenna
- Restart robot by holding power button until off, then redocking
- Wait at least 30 seconds after power on for access point to appear

---

### Problem: SD Card Corruption or Improper Flashing
**Symptoms:**
- Robot boots but behaves unexpectedly
- SSH connection shows "No route to host" error
- Inconsistent system behavior

**Cause:**
- SD card image not properly extracted before flashing
- Image flashed to partition instead of entire SD card
- SD card hardware failure

**Fix:**
- Re-flash SD card with latest TurtleBot4 Lite Humble image
- Extract .img file from zip before flashing
- Use proper flashing tool (dcfldd) as per official instructions
- Try different SD card if issues persist

---

### Problem: Component Wear and Hardware Failures
**Symptoms:**
- Wheels not moving properly
- Battery not holding charge
- Mechanical grinding noises

**Cause:**
- Normal wear of Create 3 components
- Battery degradation over time
- Wheel module mechanical failure

**Fix:**
- Replace worn wheel modules (available from iRobot)
- Replace lithium-ion battery if capacity reduced
- Check for debris in wheel assemblies
- Contact support for major hardware failures

---

## Connectivity & Networking Issues

### Problem: Create 3 Topics Not Visible on PC
**Symptoms:**
- `ros2 topic list` shows different topics on PC vs robot
- Cannot control robot from PC
- ROS2 commands work on robot but not remotely

**Cause:**
- Create 3 not connected to WiFi network
- CycloneDDS configuration missing
- ROS_DOMAIN_ID mismatch between devices

**Fix:**
- Verify Create 3 WiFi connection via web portal (robot IP in browser)
- Set CycloneDDS configuration: `export CYCLONEDDS_URI='<CycloneDX><Domain><General><DontRoute>true</></></></>'`
- Match ROS_DOMAIN_ID on both devices: `export ROS_DOMAIN_ID=0`
- Restart Create 3 application via web portal if needed

---

### Problem: Ethernet Connection Fallback Issues
**Symptoms:**
- Cannot SSH using ethernet when WiFi fails
- "No route to host" error over ethernet
- Static IP conflicts

**Cause:**
- PC not configured for correct subnet
- IP address conflicts with robot's static IP
- Ethernet adapter compatibility issues

**Fix:**
- Set PC static IP to 192.168.185.X (not .3, which is robot's IP)
- Use manual IPv4 configuration with matching subnet
- Try different ethernet adapter if connection fails
- SSH to ubuntu@192.168.185.3 once network configured

---

### Problem: ROS2 Node Discovery Failures
**Symptoms:**
- Nodes on different devices cannot see each other
- Topics visible locally but not across network
- Services not available between devices

**Cause:**
- Network firewall blocking ROS2 traffic
- Incorrect DDS configuration
- Network topology preventing multicast

**Fix:**
- Configure firewall to allow ROS2 traffic (ports 7400-7500)
- Use Discovery Server for complex networks
- Verify multicast support on network infrastructure
- Check network routing between devices

---

## Software & Configuration Issues

### Problem: "ros2: command not found" Error
**Symptoms:**
- Cannot execute any ROS2 commands
- Terminal doesn't recognize ROS2 installation
- Commands work in some terminals but not others

**Cause:**
- ROS2 not sourced in current terminal
- Installation incomplete or corrupted
- Environment variables not set

**Fix:**
- Source ROS2: `source /opt/ros/humble/setup.bash`
- Add to .bashrc for automatic sourcing: `echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc`
- Verify installation: `apt list --installed | grep ros-humble`
- Re-install if packages missing: `sudo apt install ros-humble-desktop`

---

### Problem: Bluetooth Service Issues
**Symptoms:**
- "Waiting to connect to bluetoothd..." message
- Cannot pair bluetooth devices
- Bluetooth commands fail

**Cause:**
- Bluetooth system service stopped
- hciuart service conflicts
- Bluetooth controller unavailable

**Fix:**
- Start bluetooth service: `sudo systemctl start bluetooth`
- For "No default controller" error: `sudo systemctl disable hciuart`, reboot, then `sudo systemctl restart hciuart`
- Check service status: `sudo systemctl status bluetooth`

---

### Problem: Missing TurtleBot4 Packages or Dependencies
**Symptoms:**
- Launch files not found
- Import errors for TurtleBot4 modules
- Compilation failures

**Cause:**
- Incomplete package installation
- Missing dependencies
- Version incompatibilities

**Fix:**
- Install complete package set:
  ```bash
  sudo apt install ros-humble-turtlebot4-desktop \
  ros-humble-turtlebot4-description \
  ros-humble-turtlebot4-msgs \
  ros-humble-turtlebot4-navigation \
  ros-humble-turtlebot4-node
  ```
- Update package database: `sudo apt update`
- Resolve dependencies: `rosdep install --from-paths src --ignore-src -r -y`

---

## Simulation & Development Issues

### Problem: Ignition Gazebo Simulator Won't Start
**Symptoms:**
- Launch command fails or hangs
- Simulator window doesn't appear
- Error messages about missing dependencies

**Cause:**
- Ignition Fortress not installed
- Missing simulator packages
- Resource path not configured

**Fix:**
- Install Ignition Fortress:
  ```bash
  sudo apt-get update && sudo apt-get install wget
  sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
  wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
  sudo apt-get update && sudo apt-get install ignition-fortress
  ```
- Install TurtleBot4 simulator: `sudo apt install ros-humble-turtlebot4-simulator`

---

### Problem: Robot Model Not Spawning in Simulation
**Symptoms:**
- Empty simulation world loads
- Robot model missing or incorrect
- Spawn errors in terminal

**Cause:**
- Model paths not configured
- Launch file parameters incorrect
- Resource files missing

**Fix:**
- Verify launch command: `ros2 launch turtlebot4_ignition_bringup turtlebot4_ignition.launch.py model:=lite`
- Check resource paths are set correctly
- Press play button (▶) in simulator to start physics
- Wait for initial asset download on first run

---

### Problem: Launch File Configuration Errors
**Symptoms:**
- Launch files fail with parameter errors
- Nodes start but with wrong configuration
- Namespace or remapping issues

**Cause:**
- Incorrect launch file syntax
- Missing or wrong parameters
- Package paths not found

**Fix:**
- Validate launch file syntax
- Check all required parameters are provided
- Verify package names in launch files match installed packages
- Use `ros2 launch --debug` for detailed error information

---

## Sensor & Motion Control Issues

### Problem: OAK-D Camera Topics Not Present
**Symptoms:**
- No camera topics in `ros2 topic list`
- Image data not available
- Vision-based navigation fails

**Cause:**
- Robot is docked (automatic power-saving mode)
- OAK-D driver not running
- USB connection issues

**Fix:**
- Undock robot: `ros2 action send_goal /undock irobot_create_msgs/action/Undock "{}"`
- Check if topics appear after undocking
- Restart OAK-D node if needed
- Verify USB connections to camera module

---

### Problem: Robot Freezes When Moving Backward
**Symptoms:**
- Robot stops responding after backward movement command
- Forward movement works fine
- Robot requires restart after freeze

**Cause:**
- Known limitation of Create 3 base
- Safety feature preventing backward collisions
- Motor controller protection

**Fix:**
- Avoid sustained backward movement
- Rotate robot to face desired direction, then drive forward
- Use small backward movements if necessary
- Plan paths to minimize backward motion requirements

---

### Problem: Navigation Stack Failures
**Symptoms:**
- Robot cannot generate or follow paths
- Localization errors
- Map building fails

**Cause:**
- Incorrect sensor calibration
- Missing or corrupted map data
- Navigation parameters misconfigured

**Fix:**
- Verify all sensors publishing data: `ros2 topic list`
- Check sensor data quality: `ros2 topic echo /scan`
- Recalibrate sensors if needed
- Use known good map for testing
- Check navigation parameter files

---

### Problem: Action Server Timeouts
**Symptoms:**
- Movement commands timeout
- Actions report failure after delay
- Inconsistent action completion

**Cause:**
- Network latency between devices
- Resource constraints causing delays
- Action server overloaded

**Fix:**
- Increase action timeout values in client code
- Check system resource usage: `top` or `htop`
- Verify stable network connection
- Restart action servers: `ros2 launch turtlebot4_bringup standard.launch.py`

---

## Communication & Performance Issues

### Problem: High CPU Usage and Performance Degradation
**Symptoms:**
- System sluggish or unresponsive
- High CPU usage in diagnostics
- Real-time performance issues

**Cause:**
- Diagnostics consuming excessive resources
- Too many nodes running simultaneously
- Memory leaks in custom code

**Fix:**
- Disable diagnostics if not needed:
  ```bash
  turtlebot4-setup
  # Navigate to ROS Setup > Bash Setup > DIAGNOSTICS = False
  ```
- Monitor resource usage: `ros2 launch turtlebot4_viz view_diagnostics.launch.py`
- Kill unnecessary nodes
- Optimize custom node performance

---

### Problem: Topic Communication Latency
**Symptoms:**
- Delayed response to commands
- High latency in sensor data
- Synchronization issues between sensors

**Cause:**
- Network bandwidth limitations
- QoS settings inappropriate for application
- Message queue overflow

**Fix:**
- Optimize QoS settings for topic requirements
- Reduce message frequency for high-bandwidth topics
- Use appropriate message types and compression
- Monitor network usage

---

### Problem: Custom Node Development Issues
**Symptoms:**
- Nodes crash unexpectedly
- Parameters not loading correctly
- Build errors with custom packages

**Cause:**
- Incorrect node lifecycle implementation
- Missing dependencies in package.xml
- CMake configuration errors

**Fix:**
- Follow ROS2 node development best practices
- Verify all dependencies listed in package.xml
- Use proper CMake targets and linking
- Test nodes in isolation before integration

---

### Problem: Multi-Robot Interference
**Symptoms:**
- Robots responding to each other's commands
- Topic name conflicts
- Coordination failures

**Cause:**
- Namespace conflicts between robots
- Same ROS_DOMAIN_ID used for multiple robots
- Shared resource contention

**Fix:**
- Use unique namespaces for each robot
- Set different ROS_DOMAIN_ID for each robot: `export ROS_DOMAIN_ID=1`
- Implement proper multi-robot coordination
- Use robot-specific parameter files

---

## System Recovery & Maintenance

### Problem: System Configuration Corrupted
**Symptoms:**
- Multiple unexplained errors
- Services failing to start
- Inconsistent system behavior

**Cause:**
- Configuration files corrupted
- Failed system updates
- File system errors

**Fix:**
- Factory reset via TurtleBot4 setup tool:
  ```bash
  turtlebot4-setup
  # Use factory reset option
  ```
- Re-flash SD card with clean image if needed
- Restore from backup if available

---

### Problem: Firmware and Software Updates
**Symptoms:**
- Features not working as documented
- Compatibility issues with new packages
- Security vulnerabilities

**Cause:**
- Outdated Create 3 firmware
- Outdated system packages
- Version incompatibilities

**Fix:**
- Update Create 3 firmware via web portal
- Update system packages: `sudo apt update && sudo apt upgrade`
- Keep currently installed version of `/etc/turtlebot4/system` when prompted
- Check TurtleBot4 changelog for breaking changes

---

## Diagnostics and Monitoring

### Problem: Diagnostics Not Running
**Symptoms:**
- No diagnostic topics available
- Cannot use rqt_robot_monitor
- Missing system health information

**Cause:**
- Diagnostics service disabled
- Node crashes on startup
- Missing diagnostic packages

**Fix:**
- Check diagnostics node: `ros2 node list | grep diagnostics`
- Start manually: `ros2 launch turtlebot4_diagnostics diagnostics.launch.py`
- View diagnostics: `ros2 launch turtlebot4_viz view_diagnostics.launch.py`
- Enable in setup tool if disabled

---

**Quick Reference Links:**
- [Official TurtleBot4 Documentation](https://turtlebot.github.io/turtlebot4-user-manual/)
- [TurtleBot4 Troubleshooting](https://turtlebot.github.io/turtlebot4-user-manual/troubleshooting/)
- [ROS2 Humble Documentation](https://docs.ros.org/en/humble/)
- [Create 3 Specifications](https://www.generationrobots.com/media/turtlebot4/Turtlebot_4_OverviewBrochure.pdf)

---