Various features were found to use for training

Pose estimation
Head pose estimation was done using the model by Shaw-git: [Lightweight-Head-Pose-Estimation](https://github.com/Shaw-git/Lightweight-Head-Pose-Estimation)

The video was split into overlapping sequences of 35 frames, where it's class was based on the annotation value of the middle frame. This resulting in shake sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/b24c7481-f155-44bf-8f1f-3edde9960a41)


 and nod sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/a0ce359c-500c-40eb-8f0a-2fafdd6e5214)


and background sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/078666b4-b617-4dd2-bdf6-6be42551f936)


### Scaler