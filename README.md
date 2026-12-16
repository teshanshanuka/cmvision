# cmvision - Fast color blob detector

## cmvision port for ROS Noetic. Tested on Ubuntu 20.04

![demo.gif](static/demo.gif)

### Dependancies

* WxWidgets

    ```sh
    apt install --no-install-recommends -y \
    libgtk-3-dev  \
    wx3.0-headers \
    libwxgtk3.0-gtk3-dev
    ```
### Usage

1. Use `colorgui` node to select the color ranges for your blobs (Sample launch file in `launch/colorgui.launch`)

    * Click on the colors you want as the images play on the window. The **AB** range will get updated with the each click. 
      Use this range in the colors file (Sample file in `config/colors.txt`)

2. Use `cmvision` node for blob detection (Sample launch file in `launch/cmvision.launch`)

    * Pass the colors file with param `cmvision/color_file`

    * Set param `cmvision/debug_on` to `true` to display the detections

### TODO

1. Remove WxWidgets dependancy and use OpenCV highgui for `colorgui`

2. Publish debug image to a rostopic with a new param to enable it

3. Remove the need for the spaces being exactly correctly for specifying colors in `colors.txt` 

## Credits

- [Original work](http://library.isr.ist.utl.pt/docs/roswiki/cmvision.html) by Nate Koenig

- [ROS Hydro port](https://github.com/utexas-bwi/cmvision) by Piyush Khandelwal

- [ROS Melodic port](https://github.com/kbogert/cmvision) by Kenneth Bogert

## Usage

### Selecting Blob Colors

![attachment:lewis_cmvision.png](doc/lewis_cmvision.png)



```
rosrun cmvision colorgui image:=<image topic>
```

 The above command will bring up an interface
that provides a means for graphically selecting desired colors for
blobs. `colorgui` displays values for `RGB` and `YUV` which can be
used in a colors file.

### Colors File Format

Blob parameters are specified to `cmvision` using two components:

- Blob colors in `RGB` color space, specified as follows: (r, g, b)
  merge expected_num name
- Blob threshold parameters in `YUV` color space, specified as
  follows: (min_y:max_y, min_u:max_u, min_v:max_v)

Example `colors.txt` for detecting a *Research Robot Red* RWI B21r


```
[colors]
(159,  62, 71) 0.000000 7 ResearchRobotRed

[thresholds]
(56:99, 108:117, 173:193)
```



Multiple blob colors can be specified in the same file by adding lines
under `colors` and `thresholds`.

### Detecting Blobs



```
rosparam set /cmvision/color_file /path/to/colors.txt
rosrun cmvision cmvision image:=<image topic>
```



![](https://raw.githubusercontent.com/teshanshanuka/cmvision/noetic-devel/static/demo.gif)

## Nodes

### colorgui

Simple node for selecting blob colors.

#### Subscribed Topics

- `image`
  ([sensor_msgs/msg/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html)):
  The image topic. Should be remapped to the name of the real image
  topic.

### cmvision

Node for detecting blobs.

#### Subscribed Topics

- `image`
  ([sensor_msgs/msg/Image](https://docs.ros.org/en/rolling/p/sensor_msgs/msg/Image.html)):
  The image topic. Should be remapped to the name of the real image
  appropriately.

#### Published Topics

- `blobs`
  ([cmvision/msg/Blobs](https://docs.ros.org/en/rolling/p/cmvision/msg/Blobs.html)):
  A list of detected blobs.

#### Parameters

- `/cmvision/color_file` (`string`, default: `""`): Specifies a path to
  the colors file.
- `/cmvision/mean_shift_on` (`bool`, default: `false`): If `true`,
  smooth the image using the mean shift algorithm before doing blob
  detection.
- `/cmvision/debug_on` (`bool`, default: `false`): Enables or disables
  debug output.
- `/cmvision/spatial_radius_pix` (`int`, default: `0`): If using mean
  shift, sets mean shift's spacial radius parameter.
- `/cmvision/color_radius_pix` (`int`): If using mean shift, sets mean
  shift's color radius parameter.
- (default: `0`)
