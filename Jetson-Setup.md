# F1TENTH Jetson Setup

## 1. Prepare the Jetson

The Jetson software is already installed. Update the apt packages and install `nano`:

```bash
sudo apt update
sudo apt install nano
```

## 2. Connect via SSH

You will mostly work with the racer over a remote connection. SSH is convenient and usually enough, but you can set up a remote desktop if needed.

```bash
ssh your-user@your-board-ip
```

## 3. Install ROS 2

Follow the [[official ROS 2 Humble docs](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) to set up ROS 2 on the racer. At the install step, choose **ROS-Base Install (Bare Bones)**. It is enough for working with the racer.

## 4. Install rosdep

rosdep is needed to install the driver stack's dependencies. Follow the [[rosdep docs](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#installing-and-initializing-rosdep)](https://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Install-Binary.html#installing-and-initializing-rosdep).

## 5. Set up the udev rule for the VESC

The VESC is connected over USB, so Ubuntu may not always give it the same device name. A udev rule gives it a fixed name.

Open the rule file:

```bash
sudo nano /etc/udev/rules.d/99-vesc.rules
```

Paste in this line (use **Ctrl+Shift+V** in a Linux terminal, or **Cmd+V** in a Mac terminal):

```
KERNEL=="ttyACM[0-9]*", ACTION=="add", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", MODE="0666", GROUP="dialout", SYMLINK+="sensors/vesc"
```


Save and exit: **Ctrl+O**, **Enter**, then **Ctrl+X**.

Reload the rules so they take effect:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

After rebooting the Jetson, the VESC should show up here:

```bash
ls /dev/sensors
```

## 6. Set up the udev rule for the joystick

Open the rule file:

```bash
sudo nano /etc/udev/rules.d/99-joypad-f710.rules
```

Paste in this line, then save and exit as before:

```
KERNEL=="js[0-9]*", ACTION=="add", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="c219", SYMLINK+="input/joypad-f710"
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 7. Set up the lidar connection

The Hokuyo UST-10LX connects to the Jetson over Ethernet. It needs a static connection before it can be used.

### Option A: Over SSH (no GUI)

There is no GUI over SSH, so use `nmcli`.

Find the Ethernet port name. It is usually `eth0` or `enP8p1s0`:

```bash
nmcli device status
```

Create the Hokuyo connection. Replace `eth0` with your port name (enP8p1s0) if it is different:

```bash
sudo nmcli con add type ethernet con-name Hokuyo ifname enP8p1s0 \
  ipv4.method manual ipv4.addresses 192.168.0.15/24 ipv4.gateway 192.168.0.10
```

Turn it on:

```bash
sudo nmcli con up Hokuyo
```

Check it. The Hokuyo should reply:

```bash
ping -c 4 192.168.0.10
```

### Option B: On the Jetson desktop (GUI)

1. Open **Network Configuration**.
2. Add a new wired connection on `eth0` (or `enP8p1s0`).
3. In the **IPv4** tab, set the method to **Manual** and enter:
   - Address: `192.168.0.15`
   - Netmask: `255.255.255.0`
   - Gateway: `192.168.0.10`
4. Save the connection as `Hokuyo`.
5. Check it with `ping -c 4 192.168.0.10`.

## 8. Build the F1TENTH driver stack

The [[f1tenth_system](https://github.com/f1tenth/f1tenth_system)](https://github.com/f1tenth/f1tenth_system) workspace holds the drivers for the VESC, the Hokuyo lidar and the joystick. It also has `ackermann_mux`, which lets the joystick override autonomy.

First, install ASIO with 

```
sudo apt install ros-humble-asio-cmake-module 
```

```bash
mkdir -p ~/f1tenth_ws/src && cd ~/f1tenth_ws/src
git clone -b humble-devel https://github.com/f1tenth/f1tenth_system.git
cd f1tenth_system && git submodule update --init --force --remote
cd ~/f1tenth_ws
rosdep install --from-paths src -i -y
colcon build
echo "source ~/f1tenth_ws/install/setup.bash" >> ~/.bashrc
```

> **Note:** The VESC settings for this car (steering offset, servo limits, motor direction) don't come from this workspace. Exploration starts the VESC with `f1tenth_exploration/vesc_ekf.yaml` from our repo instead.


Now you have to add the LiDAR's IP to the f1-tenth config stack

```
 nano f1tenth_ws/src/f1tenth_system/f1tenth_stack/config/sensors.yaml 
```

Next change `ip_address` to the `192.168.0.10` 

## 9. Connecting Joystick
 After ssh into your car. Restart the Bluetooth service with

```
sudo systemctl restart bluetooth
```

Next power on the Bluetooth and make it pairable
**Note** Some of these commands will fail if the bluetooth is already ready

```
bluetoothctl power on
```

Next run 
```
bluetoothctl agent on
```

Then run 

```
bluetoothctl default-agent
```
And lastly 
```
bluetoothctl pairable on
```

Use this command to search for the controller. 
Press the PlayStation button and the Share button simultaneously until the light bar starts double flashing

```
bluetoothctl --timeout 30 scan on | grep -iE "wireless|controller|dual"
```
You should see something like this 

```
[CHG] Controller F8:3D:C6:AD:A4:D6 Discovering: yes
[NEW] Device 50:EE:32:2E:9D:50 Wireless Controller
```
Copy the MAC address right before Wireless Controller, e.g  50:EE:32:2E:9D:50

```
bluetoothctl pair MAC_ADDRESS
```

Trust the address so the controller autoconnects

```
bluetoothctl trust MAC_ADDRESS
```

Make sure the double flashing has stopped, and press the PlayStation button, then run

```
bluetoothctl connect MAC_ADDRESS
```
** Note: ** If the command fails, check if the light bar is on. If it is, the controller has connected


Finally, double-check if the controller has connected
```
ls /dev/input/js*      
```

You should see something like this

```
/dev/input/js0
```

Next run this command to enable the controller to autoconnect at start up

```
sudo sed -i 's/#AutoEnable=false/AutoEnable=true/' /etc/bluetooth/main.conf
sudo systemctl restart bluetooth
```

Lastly add permissions for the user

```
sudo usermod -aG input $USER
```


### Test it

With the car on a stand, run:

```bash
ros2 launch f1tenth_stack bringup_launch.py
```

Hold **LB** and move the sticks. The wheels should respond.


### Required Only if you are planning to run robot without joystick

In `src/f1tenth_system/f1tenth_stack/config/joy_teleop.yaml`, the `default` mapping publishes zero speed to `teleop` whenever a joystick is connected. That blocks every autonomous command.


1. Change the `default` mapping's `topic_name` from `teleop` to `/dev/null_default`.
2. Rebuild:

   ```bash
   cd ~/f1tenth_ws
   colcon build
   ```

Holding **LB** (button 4) still gives manual control and works as the e-stop.
