# Computer Vision & 3D Spatial Perception Suite

A comprehensive implementation of core computer vision and robotics algorithms, focusing on camera geometry, automated image stitching, and LiDAR-based SLAM fundamentals.

##Key Features

### 1. Geometric Camera Calibration
* **Automated Corner Detection:** Utilized OpenCV for sub-pixel accurate chessboard corner detection.
* **Parameter Estimation:** Calculated Intrinsic (focal length, principal point) and Extrinsic (R, t) matrices using Zhang’s Method.
* **Distortion Correction:** Estimated radial distortion coefficients to undistort raw imagery and computed checkerboard plane normals.
* **Error Analysis:** Quantified performance via Re-projection Error plots (Mean & SD).

### 2. Automated Panorama Generation
* **Image Clustering:** Implemented K-Means clustering using Color Histograms and Visual Bag of Words (BoW) to pre-process mixed datasets.
* **Feature Engineering:** Extracted SIFT descriptors and performed matching via FLANN and Brute-Force algorithms.
* **Homography & Warping:** Computed robust Homography matrices using RANSAC to stitch multi-image sets into seamless panoramas.

### 3. LiDAR Odometry & Point Cloud Registration
* **ICP Algorithm:** Implemented Point-to-Point Iterative Closest Point (ICP) using Open3D for trajectory estimation.
* **Optimization:** Conducted hyperparameter sweeps (thresholds, initial guesses) to maximize fitness and minimize RMSE.
* **Trajectory Mapping:** Generated 3D trajectory plots and global registered point clouds for a TurtleBot mobile base.

## 🛠️ Tech Stack
* **Languages:** Python
* **Libraries:** OpenCV, NumPy, Open3D, Matplotlib, Scikit-learn