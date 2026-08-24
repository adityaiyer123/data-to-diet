# AI-Powered Personalized Nutrition & Food Tracking System

An AI-powered nutrition platform that takes a patient's **illness, health information, and activity level** as input to generate a personalized meal plan. The system then uses **food image recognition and nutritional data** to track consumed food, estimate calories and nutrients, and monitor daily limits.

## Key Features

- 🩺 **Personalized Meal Planning** based on the patient's illness, BMI, age, weight, height, and activity level
- 🤖 **ML-Based Nutritional Recommendations** using a Random Forest model
- 📸 **Food Image Recognition** using a CNN to identify food from uploaded images
- 🥗 **Nutritional Analysis** to determine calories and nutrient content of identified foods
- 📊 **Daily Nutrition Tracker** to track consumed calories and nutrients against personalized limits
- 🚨 **Limit Monitoring** that triggers a red danger indicator when a nutritional limit is exceeded
- 💬 **AI Nutrition Assistant** for natural-language nutrition queries
- ⚡ **FastAPI Backend** providing APIs for meal planning, food identification, and nutrition tracking

## Workflow

```text
Patient Health Information
        │
        ▼
Illness + Age + Weight + Height
+ BMI + Activity Level
        │
        ▼
ML-Based Personalized Meal Plan
        │
        ▼
Recommended Calorie & Nutrient Limits
        │
        ▼
     Add / Scan Food
        │
        ▼
CNN Food Identification
        │
        ▼
Nutritional & Calorie Analysis
        │
        ▼
Daily Nutrition Tracker
        │
        ├── Within Limit → 🟢 Safe
        │
        └── Limit Exceeded → 🔴 Danger
Personalized Meal Planning

The system takes patient information including:

Age
Weight
Height
BMI
Illness / Medical Condition
Activity Level

and predicts personalized nutritional requirements such as:

Protein
Carbohydrates
Sugar
Sodium
Total Fat
Cholesterol
Dietary Fiber

These values are used to formulate the user's meal and nutrition targets.

Food Scanning & Tracking

Users can upload an image of their food. The CNN model identifies the food and the nutrition dataset is used to determine its nutritional content.

Food Image
    ↓
CNN Classification
    ↓
Food Identified
    ↓
Calories & Nutrients
    ↓
Added to Daily Tracker

The tracker continuously compares the user's consumption against their personalized limits.

Daily Limit:     2,000 kcal
Consumed:        1,750 kcal
Remaining:         250 kcal
Status:              🟢

If the user exceeds a defined nutritional limit:

Daily Limit:     2,000 kcal
Consumed:        2,150 kcal
Status:              🔴 DANGER
API Endpoints
Endpoint	Purpose
POST /train	Train the food identification CNN
POST /predict	Identify food from an uploaded image
POST /query/	Generate nutrition recommendations and process nutrition queries
GET /	Health check
Tech Stack
Python
FastAPI
TensorFlow / Keras
OpenCV
Pandas / NumPy
Scikit-learn
Random Forest
CNN
LangChain
Groq / Llama
Example
Patient:
Age: 45
Weight: 80 kg
Height: 175 cm
BMI: 26.1
Condition: Diabetes
Activity Level: 2

        ↓

Personalized Meal Plan
        ↓
Daily Nutritional Targets
        ↓
User Scans Food
        ↓
Food Identified
        ↓
Calories & Nutrients Added
        ↓
Daily Tracker Updated
        ↓
Limit Check
        ↓
🟢 Within Limit / 🔴 Limit Exceeded

This creates an end-to-end pipeline from patient information → personalized meal planning → food recognition → nutritional analysis → real-time tracking → health-limit alerts.