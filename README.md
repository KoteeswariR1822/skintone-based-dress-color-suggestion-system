# Skin Tone Based Dress Color Suggestion System

## Overview

The Skin Tone Based Dress Color Suggestion System is an AI-powered application that analyzes a user's skin tone from a facial image and recommends outfit colors that best complement their complexion.

The project combines Computer Vision, Machine Learning, and Image Processing techniques to provide personalized fashion recommendations. The system detects facial skin tone, classifies it into predefined categories, and suggests suitable dress colors to enhance appearance and confidence.

---

## Features

- Skin tone detection from facial images
- Face region extraction using OpenCV
- Average skin color analysis
- Skin tone classification using K-Means Clustering
- Prediction using K-Nearest Neighbors (KNN)
- Personalized outfit color recommendations
- Interactive Streamlit web interface
- Real-time image processing

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Pandas
- Scikit-Learn
- Streamlit
- Pillow (PIL)

---

## Project Workflow

1. Upload or capture a facial image.
2. Detect and extract the face region.
3. Calculate average RGB skin color values.
4. Classify skin tone into:
   - Light
   - Medium
   - Tan
   - Dark
5. Generate personalized outfit color recommendations.
6. Display recommended colors through an interactive interface.

---

## Machine Learning Techniques

### K-Means Clustering
Used to group skin tones into different categories based on RGB color features.

### K-Nearest Neighbors (KNN)
Used to classify new images into the most suitable skin tone category.

---

## Recommended Outfit Colors

| Skin Tone | Recommended Colors |
|------------|------------------|
| Light | Navy Blue, Emerald Green, Maroon |
| Medium | White, Charcoal Gray, Cobalt Blue |
| Tan | Olive Green, Rust, Beige |
| Dark | Yellow, Royal Blue, Lavender |

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/Skin-Tone-Outfit-Recommendation.git
cd Skin-Tone-Outfit-Recommendation
