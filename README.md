# UAS-JST

# Eksperimen Perbandingan Perceptron dan Backpropagation
## Dataset Mendeley: Bachelor students data (6 semester GPA, gender, high school, and town)

Notebook ini mengolah workbook `data_raw.xlsx`, sheet utama `analitik_forecast`, dengan target **kelas kuartil IPK semester 6**.

**Definisi target:** Q1 = kuartil IPK semester 6 terendah, Q4 = kuartil tertinggi. Batas kuartil dihitung dari data training pada setiap skenario, kemudian batas yang sama diterapkan pada data testing. Dengan demikian, data testing tidak ikut menentukan batas kelas.

**Model yang dibandingkan:**
1. Baseline mayoritas.
2. Single-Layer Perceptron.
3. Backpropagation/MLP dengan 5 neuron pada satu hidden layer.
4. Backpropagation/MLP dengan 10 neuron pada satu hidden layer.
