# ⚡ AI-Based Electrical Fault Detection System

## 📌 Project Overview
This project focuses on detecting faults in an electrical system using **voltage, current, and power measurements**.  
A **Logistic Regression** machine learning model is trained to classify system states as **Normal** or **Faulty**.

The project demonstrates the application of **AI/ML concepts in core Electrical/Electronics engineering**, making it suitable for academic evaluation, internships, and placement portfolios.

---

## 🎯 Objectives
- To simulate electrical sensor data
- To detect abnormal (faulty) operating conditions
- To apply machine learning for fault classification
- To visualize system behavior and model performance

---

## 🛠️ Tech Stack
- **Python 3**
- **Pandas & NumPy** – Data handling
- **Scikit-learn** – Machine learning model
- **Matplotlib** – Data visualization
- **Jupyter Notebook**

---
## Project Structure
├── fault_detection.ipynb # Main notebook containing code and analysis
├── data/
│ └── electrical_data.csv # Generated dataset
├── fault_detection_model.pkl # Saved trained model
├── README.md # Project documentation


---

## Methodology
1. **Data Generation**  
   Electrical parameters such as voltage, current, and power are generated to simulate real-world sensor readings.

2. **Data Preprocessing**  
   The dataset is cleaned and prepared for training the machine learning model.

3. **Model Training**  
   Logistic Regression is used to classify the system state into Normal or Faulty.

4. **Evaluation**  
   Model performance is evaluated using accuracy score and confusion matrix.

5. **Visualization**  
   Voltage vs Current plots are used to visually distinguish between normal and faulty states.

---

## Machine Learning Model
- Algorithm: Logistic Regression
- Input Features: Voltage, Current, Power
- Output: System State (Normal / Faulty)

---

## Results and Observations
- The model successfully classifies electrical system conditions.
- Clear separation between normal and faulty data points is observed.
- Visualization supports the model’s predictions and understanding of faults.

---

## Practical Applications
- Electrical fault monitoring systems
- Predictive maintenance in power systems
- Smart grid fault detection
- Educational demonstration of AI in core engineering

---

## Limitations
- The dataset is simulated, not real-time
- Model performance may vary with real sensor data
- Only one machine learning algorithm is used

---

## Future Scope
- Integration with real sensor data
- Use of advanced models like Random Forest or SVM
- Real-time fault detection system
- Deployment using a web-based interface

---

## Notes
AI tools were used for planning and guidance.  
All data generation, model training, visualization, and analysis were performed manually to ensure conceptual clarity.

---
 
 Note: The .pkl file is a binary serialized ML model and should be loaded using Python only.

## Author
**Nikhil_Ahlawat**  
B.Tech – Electronics Engineering  
Minor in Artificial Intelligence

---

This project is intended for academic learning and portfolio demonstration.

