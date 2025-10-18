# 🎵 Music Genre Classification using Constant-Q Transform and BBNN

This project demonstrates **music genre classification** using the **Balanced Broadcast Neural Network (BBNN)** trained on **Constant-Q Transform (CQT)** audio features extracted from the **FMA (Free Music Archive)** dataset.

The model is implemented and trained in Google Colab and achieves ~47 % test accuracy using CQT features.

---

## 🚀 Run the Notebook on Google Colab

Click below to open the full notebook in Colab (no setup required):

👉 [**Open in Google Colab**](https://colab.research.google.com/drive/1JEk0eH43M8Z3pXFkLb1DWk5GLhMslx5V?usp=sharing)


---

## 🧰 Requirements

The notebook automatically installs dependencies in Colab.
If running locally, install manually:

```bash
pip install torch librosa pydub tqdm numpy pandas matplotlib
```

---

## 🧩 References

* **Dataset:** Defferrard, M., Benzi, K., Vandergheynst, P., & Bresson, X. (2017). *FMA: A Dataset for Music Analysis*. 18th International Society for Music Information Retrieval Conference (ISMIR 2017).
* **BBNN Architecture:**
  Liu, H., Li, L., Liu, M., & Chen, S. (2020). *Bottom-up Broadcast Neural Network for Music Genre Classification*. *IEEE Access*, 8, 19913–19922.
  [https://doi.org/10.1109/ACCESS.2020.2969138](https://doi.org/10.1109/ACCESS.2020.2969138)


