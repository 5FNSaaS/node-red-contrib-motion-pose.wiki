There are several ways to use our motion-pose node.

## 1) Hands IoT Control Flow

[This flow](https://flows.nodered.org/flow/25e347ba4db631cbe76c7d34e928e8a9/in/uPn0CBnoad4m)
 shows how to control Samsung SmartThings IoT devices using node-red-contrib-motion-pose and node-red-contrib-samsung-automation-studio-nodes.

This flow can do the follows.
- control IoT devices with hands motion input from webcam or Samsung SmartThings IoT camera.
- register custom hands motion.
- check if there is similar hands motion already registered.

![image](https://user-images.githubusercontent.com/45550607/136279897-5fa44869-f7ba-412a-b514-7dc6030e2c3b.png)

## 2) Body IoT Control Flow

[This flow](https://flows.nodered.org/flow/07589659baec7e590edf254135c5e857/in/uPn0CBnoad4m) shows how to control Samsung SmartThings IoT devices using node-red-contrib-motion-pose and node-red-contrib-samsung-automation-studio-nodes.

This flow can do the follows.
- control IoT devices with body motion input from webcam or Samsung SmartThings IoT camera.
- register custom body motion.
- check if there is similar body motion already registered.

![image](https://user-images.githubusercontent.com/57279882/136281140-6900bad7-dc46-491e-9d8e-f28a7c1cdb4b.png)


## 3) Body Home Training Flow

[This flow](https://flows.nodered.org/flow/edf8f6f1a39d7d0f2e8ecaca1b0f9a38/in/uPn0CBnoad4m) shows how to enhance a home training exprience using node-red-contrib-motion-pose and node-red-contrib-samsung-automation-studio-nodes.

This flow can do the follows.

- start by Bixby utterances.
  - [This capsule](https://github.com/5FNSaaS/BixbyPoseCapsule) was used to control Bixby using speech patterns in the flow.
- connect a webcam or Samsung Smartthings IoT camera to recognize the motion.
- count how many squats you did.
- register custom motion to recognize and count.
- check if there is similar motion already registered.

![image](https://user-images.githubusercontent.com/57279882/136281347-111db9cd-cd86-4a68-be79-24e7b18be4fe.png)
