# Ceramic Composite Properties Prediction Model - Performance Report

## 📋 Project Overview

This machine learning model predicts critical performance properties of ceramic-carbon composite materials based on their chemical composition and processing parameters. The system is designed to accelerate the development of advanced ceramic products by reducing the need for extensive physical laboratory testing.

In traditional ceramic product development, each new formulation requires multiple rounds of:
- Raw material preparation and mixing
- Sample fabrication and curing
- Comprehensive laboratory testing (mechanical, thermal, chemical)
- Performance validation under various conditions

This process typically takes **weeks to months** and involves **significant material costs and laboratory resources**. Our ML model provides instant predictions for 8 key performance metrics, enabling researchers to:
- Screen hundreds of virtual formulations in hours instead of testing few physically
- Optimize composition for target properties before any lab work
- Reduce failed experiments and material waste
- Accelerate R&D cycles for new ceramic products

## 🎯 Model Performance Summary

| Target Property | MAE | RMSE | R² Score | Performance Level |
|----------------|-----|------|----------|-------------------|
| **Porosity (%)** | 0.923 | 1.105 | 0.605 | ✅ Good |
| **Density (g/cm³)** | 0.031 | 0.038 | 0.698 | ✅ Good |
| **Thermal Conductivity (W/mK)** | 1.929 | 2.707 | 0.769 | ✅ Very Good |
| **Oxidation Mass Loss (%)** | 0.221 | 0.394 | 0.488 | ⚠️ Moderate |
| **Oxidation Penetration (mm)** | 1.179 | 1.516 | 0.649 | ✅ Good |
| **Hot MOR (MPa)** | 14.880 | 21.745 | 0.716 | ✅ Good |
| **Slag Contact Angle (°)** | 4.702 | 6.287 | 0.754 | ✅ Very Good |
| **Residual Strength After Shock (%)** | 8.807 | 11.603 | 0.809 | ✅ Excellent |

## 📊 Input Features

### **Composition Features**
- `total_carbon_wt%` - Total carbon content
- `graphite_wt%` - Graphite percentage
- `carbon_black_wt%` - Carbon black percentage
- `resin_wt%` - Resin binder content
- `pitch_wt%` - Pitch content
- `graphene_wt%` - Graphene reinforcement
- `cnt_wt%` - Carbon nanotube content
- `gnp_wt%` - Graphene nanoplatelet content
- `antioxidant_wt%` - Antioxidant additive
- `dominant_carbon_source` - Primary carbon material type

### **Processing Features**
- `setting` - Processing condition/setting
- `mgo_purity_pct` - Magnesium oxide purity percentage
- `d50_micron` - Particle size distribution (median)

## 🎯 Target Properties

1. **Porosity (%)** - Material void fraction
2. **Density (g/cm³)** - Bulk density measurement
3. **Thermal Conductivity (W/mK)** - Heat transfer capability
4. **Oxidation Mass Loss (%)** - Weight loss under oxidation
5. **Oxidation Penetration (mm)** - Oxidation depth
6. **Hot MOR (MPa)** - Modulus of rupture at elevated temperature
7. **Slag Contact Angle (°)** - Wettability with slag
8. **Residual Strength After Shock (%)** - Strength retention after thermal shock

## 📈 Performance Interpretation

### **Excellent Performance (R² > 0.80)**
- **Residual Strength After Shock**: Strong predictive capability (80.9%)

### **Very Good Performance (R² 0.75-0.80)**
- **Thermal Conductivity**: 76.9% variance explained
- **Slag Contact Angle**: 75.4% variance explained

### **Good Performance (R² 0.60-0.75)**
- **Hot MOR**: 71.6% accuracy
- **Density**: 69.8% accuracy  
- **Oxidation Penetration**: 64.9% accuracy
- **Porosity**: 60.5% accuracy

### **Moderate Performance (R² < 0.60)**
- **Oxidation Mass Loss**: 48.8% variance explained - **Area for improvement**

## 🔧 Model Details

- **Algorithm**: Ensemble method with feature engineering
- **Preprocessing**: Yeo-Johnson transformation applied to specific features
- **Validation**: Cross-validation with multiple metrics
- **Features**: 13 input parameters (10 composition + 3 processing)

## 💡 Recommendations

1. **High Confidence Predictions**: Use model for thermal conductivity, slag contact angle, and residual strength predictions
2. **Moderate Confidence**: Density, hot MOR, and oxidation penetration predictions are reliable
3. **Improvement Needed**: Oxidation mass loss prediction requires model refinement
4. **Application**: Suitable for material design optimization and quality control

## 📝 Notes

- All R² scores indicate the proportion of variance explained by the model
- Lower MAE and RMSE values indicate better prediction accuracy
- The model demonstrates strong capability in predicting mechanical and thermal properties
- Composition features show significant influence on material behavior predictions

---
*Model trained on experimental data of carbon composite materials*
