# AI-Powered Image and Video Colorization Using Deep Learning

**Developed by:** Ridhman Kaur  
**Project Type:** Individual MCA Academic Project  
**Domain:** Image and Video Processing, Deep Learning, Computer Vision

---

## 1. Project Overview

AI-Powered Image and Video Colorization Using Deep Learning is a computer vision project designed to transform grayscale images and videos into colorized versions using a pre-trained Convolutional Neural Network (CNN).

The project uses deep learning techniques to predict missing color information from grayscale media. It works with the LAB color space, where the model predicts the chrominance components (a and b) using the luminance component (L) as input.

The application supports image and video colorization through a Python-based processing system and a Streamlit web interface.

This project further aims to improve the usability and functionality of the existing implementation by introducing an enhanced interface, improved media upload functionality, before-and-after comparisons, and additional image enhancement options.

## 2. Project Objectives

- Develop an AI-based system for automatic grayscale image colorization.
- Extend colorization functionality to video files.
- Understand the application of CNNs in image processing.
- Implement LAB color space transformations.
- Develop an interactive and user-friendly application.
- Introduce additional image enhancement features.
- Provide downloadable processed media.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Image and video processing |
| NumPy | Numerical computations |
| Streamlit | Interactive web interface |
| CNN | Deep learning-based color prediction |
| Caffe Model | Pre-trained colorization model |
| Google Colab | Development and experimentation environment |

## 4. Deep Learning Methodology

The project uses a pre-trained CNN-based colorization model to predict color information for grayscale images.

The process involves:

1. **Input Processing:** The grayscale image is converted into LAB color space.
2. **Feature Extraction:** The pre-trained neural network extracts image features.
3. **Color Prediction:** The network predicts the missing a and b chrominance channels.
4. **Image Reconstruction:** The predicted channels are combined with the original L channel.
5. **Color Conversion:** The reconstructed LAB image is converted into RGB format.
6. **Output Generation:** The final colorized image is displayed and can be downloaded.

### LAB Color Space

The LAB color space consists of three channels:

- **L:** Represents lightness or brightness.
- **a:** Represents the green-to-red color component.
- **b:** Represents the blue-to-yellow color component.

The neural network predicts the a and b channels while retaining the original lightness information.

## 5. Project Architecture

### Image Colorization

The image processing pipeline follows:

Grayscale Image → LAB Conversion → CNN Prediction → Channel Reconstruction → RGB Conversion → Colorized Image.

### Video Colorization

The video processing pipeline involves:

Video Upload → Frame Extraction → Grayscale Conversion → CNN-Based Colorization → Frame Reconstruction → Output Video.

Each video frame is processed using the image colorization model.

## 6. Project Features

### Original Project Functionality

The downloaded implementation provides:

- Grayscale image colorization.
- Video colorization through frame-by-frame processing.
- Pre-trained deep learning model integration.
- OpenCV-based image and video processing.
- Streamlit-based application interface.

### Planned Enhancements

The following improvements are planned as part of this individual project:

**1. Enhanced User Interface**
- Improve the application layout.
- Organize image and video processing options.
- Make the application easier to navigate.

**2. Image and Video Upload**
- Provide convenient media upload functionality.
- Support commonly used image and video formats.
- Improve input handling.

**3. Before-and-After Comparison**
- Display original grayscale media alongside colorized output.
- Make visual comparison easier.
- Allow users to evaluate the processing results.

**4. Additional Image Enhancement Options**
- Introduce brightness and contrast adjustment.
- Provide saturation controls.
- Explore additional image enhancement techniques.

*Note: These enhancements are planned modifications and will be marked as implemented only after development and testing.*

## 7. Model Components

The project uses the following pre-trained model components:

| File | Description |
|---|---|
| colorization_release_v2.caffemodel | Contains the pre-trained neural network weights |
| models_colorization_deploy_v2.prototxt | Defines the neural network architecture |
| pts_in_hull.npy | Contains chrominance cluster centers used by the model |

These files are required for the colorization process.

## 8. Software Requirements

- Python 3.8 or later
- OpenCV
- NumPy
- Streamlit
- FFmpeg (if required by the video-processing implementation)
- Google Colab or a compatible Python environment

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## 9. Execution Instructions

### Running the Application

1. Download or extract the project repository.
2. Ensure all required model files are available inside the models directory.
3. Install the required Python dependencies.
4. Execute the Streamlit application.

```bash
streamlit run app.py
```

5. Open the application URL provided by Streamlit.
6. Upload an image or video.
7. Process the uploaded media and view the output.

*The final execution instructions will be updated after testing the application in Google Colab.*

## 10. Expected Outcomes

The project aims to provide:

- Automatic colorization of grayscale images.
- Colorization of grayscale video content.
- An interactive interface for media processing.
- Visual comparison between original and processed media.
- Additional image enhancement capabilities.

Actual results, screenshots and performance observations will be added after implementation and testing.

## 11. Limitations

- Predicted colors may differ from the original real-world colors.
- Some complex images may produce less accurate results.
- Video processing may require significant computational time.
- Frame-by-frame colorization may introduce color inconsistencies between consecutive frames.
- Results depend on the capabilities and limitations of the pre-trained model.

## 12. Future Scope

Possible future improvements include:

- Real-time video colorization.
- Improved temporal consistency between video frames.
- Advanced deep learning colorization architectures.
- AI-based image restoration and super-resolution.
- More advanced image enhancement functionality.

## 13. Original Project Attribution

This project is based on the existing open-source implementation:

**Original Repository:**  
https://github.com/Hanshu110/Image_and_Video-Colorization-using-Deep-Learning

The original repository and its contributors are acknowledged for providing the initial implementation and model integration.

This individual academic project builds upon that implementation through planned modifications, additional functionality, testing and documentation.

The original repository's license and attribution notices are retained.

## 14. Author

**Ridhman Kaur**  
Master of Computer Applications (MCA)  
Individual Academic Project  
Domain: Image and Video Processing

---

**Project Status:** Initial implementation downloaded. Custom enhancements planned and under development.