# Welcome to the node-red-contrib-motion-pose wiki!

<br><div align="center">
<img width="150px" src="https://user-images.githubusercontent.com/45550607/135408100-b4899882-a518-4ba2-bef8-64d0d400277c.png">
</div><br>

## Background

<div align="center">
<img src="https://user-images.githubusercontent.com/45550607/136321208-3ea3a89a-5417-46f0-90f7-ea02dbfe2345.gif">
<img src="https://user-images.githubusercontent.com/45550607/136321210-dba932be-f547-4910-92ab-4de114bfcc1e.gif">
</div><br>

기존에 손쉽게 사용하던 터치제어나 음성제어를 사용할 수 없는 경우들이 종종 생깁니다.
전등의 버튼이 멀리 있어 움직여서 전원을 끈다던지, 주방에서 요리를 하며 터치 조작을 할 수도 없으며, 조리 중 소음으로 음성 조작도 힘들어 난감한 상황이 종종 발생하죠.

단순한 귀찮음을 넘어 부상이나 장애로 스마트 기기의 조작이 어려운 사용자들도 존재합니다.
또, 스마트기기의 섬세한 조작이 낯설어 디지털소외를 느끼는 취약계층 역시 다양한 기기를 자유롭게 활용할 수가 없습니다.

따라서 보다 직관적으로 사용할 수 있는 동작 제어 솔루션을 제시하고자 합니다.
동작을 통해 삼성 생태계의 SmartThing의 기기들을 조작할 수 있고, Bixby를 통해 신체 정보를 얻어 활용할 수 있습니다.

특히 현재 팬더믹을 초래한 코로나-19에서는 최소한의 접촉, 최소한의 대화를 권장하고 있습니다.
5FNSaaS가 제시하는 동작 제어 솔루션은 이러한 불편함과 문제점을 해결해, 동작 인식을 넘어 삼성 생태계에서 높은 활용성을 보일 수 있습니다.

<br>

## Used Motion Pose

<div align="center">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136330471-f861f574-05dc-4bda-8174-741ffdc4de49.gif">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136330468-97b141a0-4fa5-4d3a-aa78-681ae9ad3652.gif">
</div><br>

동작 인식/제어 중에서 가장 기본적이고 많이 활용할 수 있는 기본적인 모델인 몸 동작과 손 동작을 최우선으로 개발하였습니다.
- 모델 적용 화면 : 현재 보여지는 Webcam 혹은 외부 IoTCam 영상에 모델이 정상적으로 적용이 되는지 확인할 수 있습니다.
- 타이머 : 등록하는 과정에서 더 자유로운 동작을 위해 타이머 기능을 추가했습니다.
- 결과창 : 결과적으로 등록된 모델 적용 화면 및 KeyPoint의 값을 Table로 제공합니다.

<br>

## Solved

<div align="center">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136340703-9c889aae-6cb7-47e5-ba59-b2f66023d862.gif">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136331864-815c6c30-d59e-4eff-a460-9e20bb75bf32.gif">
</div><br>

사전에 등록한 동작과 가장 유사한 동작을 찾는 알고리즘을 통해 원하는 결과를 동작할 수 있도록 합니다.<br>
사용자가 원하는 다양한 상황을 언제든 해결할 수 있게 되는 것이 가장 큰 장점이 되겠습니다.

<br>

## Utilization Service Flow

<div align="center">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136343637-7819bef6-ced3-4360-b039-0b0dfb27652b.gif"><br>
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136343648-43feb601-f20f-43a5-93a7-48d72020e8b9.gif">
<img width="400px" src="https://user-images.githubusercontent.com/45550607/136343645-7c14aecf-3f9c-414d-a312-f1cb0ac3ec34.gif">
</div><br>

동작을 활용해서 스스로가 원하는 서비스를 개발할 수 있습니다.<br>
Samsung Automation Studio for Mashup(SASM)을 활용해 삼성의 생태계를 활용한다면, Bixby에게 서비스 시작을 요청하고 그 결과를 받을 수도 있습니다.<br>
현재 5FNSaaS에서 제시하는 활용 Flow는 "헬스 트레이닝" 입니다.<br>
이것을 응용해 매일 규칙적인 운동 습관을 할 수 있는 Bixby 루틴도 만들 수 있으며, Notification을 통해 결과를 안내할 수도 있습니다.

<br>

## Release

### [npm package](https://www.npmjs.com/package/node-red-contrib-motion-pose)

![image](https://user-images.githubusercontent.com/45550607/136333253-198c52fe-65c8-4968-8cfb-bd686ee03fd4.png)

### Node-RED

![image](https://user-images.githubusercontent.com/45550607/136333628-1de65f15-ef3e-4839-bb53-de0dcd0172d5.png)

- [motion pose collection](https://flows.nodered.org/collection/MDvLUXQBFHGG)
- [node-red-contrib-motion-pose](https://flows.nodered.org/node/node-red-contrib-motion-pose)

**Flow**
- [Hands IoT Control](https://flows.nodered.org/flow/11e9e20051be2accf8529913717c1047/in/MDvLUXQBFHGG)
- [Body IoT Control](https://flows.nodered.org/flow/07589659baec7e590edf254135c5e857/in/MDvLUXQBFHGG)
- [Body Home Training](https://flows.nodered.org/flow/246bfb2666a7c8f319a9e58001d992e9/in/MDvLUXQBFHGG)
