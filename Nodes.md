# Nodes

This page briefly describes each node developed by the `node-red-contrib-motion-pose` module. Refer to the link linked to each header for detailed attributes, inputs values, output values, and codes for each node.

## Body

### [pose-detection-webcam](https://github.com/5FNSaaS/node-red-contrib-motion-pose/tree/master/body/pose-detection-webcam)

A simple node that recognizes and visualizes pose using a webcam.

This node provides body tracking in a browser environment to recognize body pose.

Basically, we use webcam devices mounted on computers. When a person is recognized on a webcam, 33 landmark coordinates are predicted and visually shown as shown in the picture below.

![image](https://user-images.githubusercontent.com/30489264/136204900-ef4e1304-bca2-41e6-bc31-00aaf3df2467.png)

Specify a pose to save and press the capture button to record the pose model at a specific time. When the pose is captured, the image and coordinate information are displayed. Check the registration status through the `register` and `cancel` buttons.

<br>

### [pose-detection-iotcam](https://github.com/5FNSaaS/node-red-contrib-motion-pose/tree/master/body/pose-detection-iotcam)

A simple node that recognizes and visualizes pose using a external camera device which support Samsung SmartThings.



This node provides exactly the same function as the [pose-detection-webcam](#pose-detection-webcam) node, but there is a difference in using an external camera device.

## Hand