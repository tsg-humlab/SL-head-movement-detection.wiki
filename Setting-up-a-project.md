The data used as input for training consists of pairs of video files and eaf files, each concerning a single signer. This means that some processing is necessary for most corpora, where two signers are recorded in separate videos but their annotations are in the same eaf file. For each video, we separate the annotations per signer into two separate eaf files. This was done because we added data from a corpus that had incomplete annotations. We only used the annotated parts (which are different for each signer) such that missed shakes or nods would not be fed to the model for training as being background/neutral. We added the notebooks used for this file separation step to the repo as examples. 

### Naming conventions:
- Videos are named [dataset][video id]_[speaker id].mp4
- Eaf files are named [dataset][video id] ]_[speaker id].eaf
  - The eaf files contain a tier called ‘Head movement’ labeled according to the labels in the annotation guide as provided here (or at least ‘nod’ and ‘shake’).

## Setup steps
1. First you need to add your videos and eaf files to the right folders (see the file structure below)
2. Then you need to create an overview.csv with the create_overview command, which adds those eaf+video files it can find in a nice table structure
3. After that, run create_pose_csv which adds in the (to be made) file locations of the corresponding .npy files that contain information on keypoints, headpose etc. taken from the videos
4. Then you create the pose estimations by running process_dataset. This takes a long while. It is strongly recommended to use a GPU for this. The code is built in such a way that it will automatically do so if one is available. 
5. After that, you can create the label files with create_label_files. This will convert the annotations from the eaf files into annotations in label arrays, where each frame is labeled 0 (neutral/background), 1 (shake), or 2 (nod). The label arrays are saved to the output folder. It can also add start and end frames, although this depends on your dataset. The current start and end frames are set to remove the license frames at the beginning and end of the NGT videos.
6. Then, split the dataset into training, validation and test sets with split_dataset. This will split the data in a more-or-less balanced way, dividing the videos with a shake and nod count, while also making sure that each speaker only occurs in one of the splits. This works best if you have many different speakers.

## File structure
We need to add a couple of folders to get the code to find the right file locations. 
- Data
  - eaf_files
  - output
  - pose_detections
    - boxes
    - headboxes
    - headposes
    - keypoint_video
    - keypoints
    - pose_video
  - results
  - statistics
  - store
  - videos

## Dependencies
This repo was built using python 3.10.12

The code is built to work with videos of 25fps. We therefore advise to convert your videos to 25fps first.

Head pose estimation was done in two steps: 
1.	Estimation of head bounding box using yolov8n-face
https://github.com/derronqi/yolov8-face

2.	Estimation of yaw, pitch, roll, on the estimated bounding boxes using a lightweight head pose estimation model
https://github.com/Shaw-git/Lightweight-Head-Pose-Estimation/tree/main
