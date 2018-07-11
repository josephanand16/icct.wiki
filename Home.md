# Classes of Image corruption:
## 1. FileSystem Corruption
### a. Digital Image corruption caused by Data Fragmentation.
Files stores in storage devices are usually fragmented. When fragmented information is lost. It causes data corruption.

### b. Jpeg image corruption caused by corrupt jpeg markers.
Jpeg markers contain information of the camera make, model resolution, which when corrupt cannot display the jprg image.

### c. Storage image corruption caused by 'Bit Rot'
Bit rot is the slow deterioration in the performance and integrity of data stored on storage media. It is also known by the names bit decay, data rot, data decay and silent corruption.

### d. A bit Flip in the bit Depth field of jpeg Metadata
Corruptions of image metadata resulting in corrupt images.

## 2. Corruption due to camera Lens or Sensor
### a. Camera Lens failure to focus. 
Results in blurry images all the time.

## 3. Corruption due to improper image Processing
### a. Banding Noise. - Low light noise
Multiple sources of Banding Noise. Either Random (Due to the capturing environment ) or Hardware triggered.
#### a. Horizontal Banding noise 
#### b. Vertical Banding noise

### b. Random Noise. - Low Light noise
Caused by camera short exposure and high ISO speed.

### c. Fixed Pattern Noise : - Low light noise.
Caused due to long exposure and Low ISO speed.

### d. Improper image stitching that is used for AR.
Improper image stitching can cause objects to go undetected.

### e. Corruption due to channel inversion:
Using BGR instead of RGB. 

# Methods of Data Augmentation.

## 1. Image rotation at different angles

## 2. Applying Sharpening Filters to highlight the corruption.

## 3. Adding a fish eye filter to normal images.

## 4. Image resizing to show the corruption of different sizes.

## 5. Image Augmentation using the python library - "imgaug" - Also can be used for synthetic generation of corrupted images.

For Video file corruption:

# Generating Corrupt videos and images using DataMoshing tool:
http://datamoshing.com/




