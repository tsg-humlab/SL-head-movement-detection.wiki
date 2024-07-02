Various features were found to use for training

Pose estimation
Head pose estimation was done using the model by Shaw-git: [Lightweight-Head-Pose-Estimation](https://github.com/Shaw-git/Lightweight-Head-Pose-Estimation)

The video was split into overlapping sequences of 37 frames, where it's class was based on the annotation value of the middle frame. The sequences are smoothed by taking the average of a window of 3 frames. This results in shake sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/b24c7481-f155-44bf-8f1f-3edde9960a41)


 and nod sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/a0ce359c-500c-40eb-8f0a-2fafdd6e5214)


and background sequences:

![image](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/078666b4-b617-4dd2-bdf6-6be42551f936)


### Scaler

The data was scaled using a standarscaler. 
Nod before scaling:

![nod_before_scaling_1](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/4878e078-7118-4968-93ad-750872b26615)

Nod after scaling:

![nod_after_scaling_1](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/e7d22347-2a08-48b8-961e-5c369cdcff5b)

Shake before scaling: 

![shake_before_scaling_1](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/0d903224-c8ab-4ae9-b7ee-decbd7a5eb4c)

Shake after scaling:

![shake_after_scaling_1](https://github.com/tsg-humlab/SL-head-movement-detection/assets/10157482/4a264bfe-51ae-420e-92a2-12be1eb0071b)
