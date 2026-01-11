# CURE CUE - AI-Powered Symptom-to-Solution Healthcare Assistant

## Project Overview
CURE CUE is an innovative healthcare assistant that leverages artificial intelligence to transform user-reported symptoms into actionable health solutions.

## Key Features
- Symptom checker powered by AI
- Personalized health recommendations
- Healthcare professional connection
- Medication tracking
- Health monitoring tools

## Medical Datasets Integration
CURE CUE integrates medical knowledge from WHO and AYUSH databases to provide evidence-based health recommendations:

- **WHO Datasets**: Used for evidence-based medical conditions, symptoms, and treatment protocols
- **AYUSH Datasets**: Integrated traditional medicine knowledge including Ayurveda, Yoga, Unani, Siddha, and Homeopathy data
- **Medical Knowledge Service**: The `services/medical_knowledge_service.dart` contains WHO/AAYUSH medical data including:
  - Symptom-to-condition mappings from both WHO and AYUSH sources
  - Condition descriptions, symptoms, and severity levels
  - Treatment approaches from both modern medicine and traditional systems
  - Ayurvedic remedies and traditional treatment protocols
- **Disease Prediction**: The `services/symptom_service.dart` uses WHO/AAYUSH data to predict conditions based on user-reported symptoms
- **Treatment Comparisons**: Provides both WHO (modern medicine) and AYUSH (traditional medicine) treatment approaches for conditions

## Tech Stack
- Flutter (Cross-platform mobile development)
- Dart programming language
- SQLite database for local data storage
- AI/ML integration for symptom analysis
- Modern UI/UX design with professional styling

## Development Goals
1. Create an intuitive and accessible healthcare interface
2. Implement accurate symptom-based recommendations using WHO/AAYUSH datasets
3. Ensure privacy and security of health data
4. Provide seamless user experience with both modern and traditional medical approaches