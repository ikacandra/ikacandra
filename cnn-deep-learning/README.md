# Modul Pembelajaran CNN (Convolutional Neural Network)

Notebook Jupyter berbahasa Indonesia yang menjelaskan konsep CNN secara bertahap, lengkap dengan contoh kode yang dapat dijalankan.

**File utama:** [`CNN_Konsep_dan_Implementasi.ipynb`](CNN_Konsep_dan_Implementasi.ipynb)

## Isi

| Bagian | Topik |
|---|---|
| 1–12 | Konsep dari nol dengan NumPy: mengapa CNN, citra sebagai tensor, konvolusi, filter klasik (Sobel, blur, sharpen), *translation equivariance*, padding & stride, konvolusi multi-kanal, ReLU, pooling, softmax & cross-entropy, forward pass CNN, receptive field, dan eksperimen layer konvolusi yang "menemukan" filter Sobel sendiri lewat *gradient descent* |
| 13–19 | Implementasi PyTorch pada MNIST: DataLoader, model CNN, training loop, evaluasi (classification report, confusion matrix), visualisasi filter & feature map, CNN vs MLP (termasuk uji ketahanan terhadap pergeseran citra), BatchNorm, Dropout, dan data augmentation |
| 20–22 | Arsitektur populer (LeNet-5 hingga ConvNeXt), residual block, depthwise separable convolution, global average pooling, transfer learning, serta menyimpan dan memuat model |
| 23–25 | Ringkasan, latihan (dengan kunci jawaban), dan referensi |

## Cara menjalankan di Visual Studio Code

1. Instal **Python 3.10+** dan ekstensi VS Code **Python** serta **Jupyter** (dari Microsoft).
2. Buka folder ini di VS Code, lalu buat *virtual environment* dan instal pustaka:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # Windows
   source .venv/bin/activate       # Linux / macOS
   pip install -r requirements.txt
   ```
   Alternatif tanpa terminal: `Ctrl+Shift+P` → **Python: Create Environment** → **Venv** → centang `requirements.txt`.
3. Buka notebook, klik **Select Kernel** (pojok kanan atas) → pilih `.venv`, lalu klik **Run All**.

## Catatan

- Seluruh notebook berjalan di **CPU** (tanpa GPU) dalam ±3 menit pada CPU 4 core.
- Dataset MNIST (±12 MB) diunduh sekali ke folder `./data`. Jika komputer **offline**, notebook otomatis memakai dataset *digits* bawaan scikit-learn sehingga semua sel tetap dapat dijalankan.
- Notebook disimpan beserta outputnya, sehingga hasil dan grafiknya dapat dibaca tanpa menjalankannya.
- Telah diuji dengan Python 3.13, PyTorch 2.15, torchvision 0.29, NumPy 2.5, scikit-learn 1.10, dan matplotlib 3.11.
