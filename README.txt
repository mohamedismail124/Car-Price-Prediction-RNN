 🚗 Car Price Prediction using RNN (GRU Model)

This project is a **Deep Learning model using RNN (GRU)** to predict car prices based on several features such as  
engine size, mileage, power, fuel type, model year, and more.  
The model is built with **TensorFlow/Keras** and trained on a structured dataset of 1000 car records.

---

 📌 Project Overview

The main goal of this project is to predict the **Market Price of a Car** using numerical features and a neural network architecture based on **GRU (Gated Recurrent Units)**.

✔ Uses an RNN model  
✔ Dataset cleaned and preprocessed  
✔ Scaled the features using MinMaxScaler  
✔ Built a multi-layer GRU model  
✔ Trained on real numeric car features  
✔ Evaluated using predictions vs actual values  

---

 🧠 Model Architecture (GRU)

The neural network consists of:

- Input Layer (RNN Input)
- GRU Layer 1 — 50 units, return_sequences=True
- GRU Layer 2 — 50 units
- Dense Layer — 25 units, ReLU
- Output Layer — 1 unit

Loss function: `mse`  
Optimizer: `adam`

---

 📊 Dataset Details

The dataset includes the following features:

| Feature | Type | Description |
|--------|------|-------------|
| Brand | Categorical | Car manufacturer |
| Model_Year | Integer | Year of manufacturing |
| Kilometers_Driven | Integer | Total distance driven |
| Fuel_Type | Integer | Fuel category |
| Transmission | Integer | Manual / Automatic |
| Owner_Type | Integer | Number of previous owners |
| Engine_CC | Integer | Engine size |
| Max_Power_bhp | Float | Car horsepower |
| Mileage_kmpl | Float | Fuel efficiency |
| Seats | Integer | Number of seats |
| Price_USD | Float | Target label|

Categorical column Brand was label-encoded.

---
 ⚙️ Preprocessing Steps

1️⃣  Dropped unnecessary columns  
2️⃣  Label-encoded the "Brand" column  
3️⃣  Scaled all numerical features  
4️⃣  Split data into training & test sets  
5️⃣  Reshaped input into RNN format  
6️⃣  Trained the GRU model  

---

 🚀 How to Use the Project

 Clone the repository
```bash
git clone https://github.com/mohamedismail124/Car-Price-Prediction-RNN.git
cd Car-Price-Prediction-RNN
