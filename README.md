# Content-Based Image Retrieval (CBIR): Handwritten Digits

An educational computer-vision notebook exploring how images can be retrieved by
visual content rather than labels or filenames. The notebook compares two
lightweight retrieval methods on the same handwritten-digit dataset.

## Approach

- **Baseline:** flatten the original 8 × 8 grayscale image into a 64-dimensional
  vector and rank gallery images by Euclidean distance.
- **HOG:** resize each image to 32 × 32, summarize gradient directions in 8 × 8
  cells with nine orientation bins, and normalize neighboring 2 × 2 cell blocks.
  The simplified NumPy HOG implementation produces a 324-dimensional vector.
  Rank gallery images by cosine similarity.
- Split the 1,797 images into a gallery of 1,347 and a disjoint query set of 450
  using a stratified split with random seed 42.
- Retrieve the top five gallery images for each query. Digit labels are used
  only for stratification and evaluation, not as retrieval features.

## Results

Results reproduced from all code cells in the supplied notebook.

| Method | Precision@5 | First-result hit rate |
| --- | ---: | ---: |
| Raw pixels + Euclidean distance | 97.24% | 98.44% |
| HOG + cosine similarity | 98.27% | 98.89% |

Here, relevance means matching the query's digit class. Precision@5 averages
the fraction of relevant images among the five retrieved results.

## Run

Open `CBIR_Gorsel_Benzerlik.ipynb` in Google Colab or Jupyter and run all cells.
For a local environment:

```bash
python -m venv .venv
# Activate the virtual environment:
# Linux/macOS: source .venv/bin/activate
# Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook CBIR_Gorsel_Benzerlik.ipynb
```

The notebook uses the dataset bundled with scikit-learn; no separate download,
GPU, credentials or API key is needed. The example query can be changed by
editing `SORGU_NO` in the retrieval cell. The notebook contains Turkish
explanations and labels.

## Dataset and limitations

The dataset is the [scikit-learn Digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html),
a copy of the test subset of the UCI [Optical Recognition of Handwritten Digits](https://archive.ics.uci.edu/ml/datasets/Optical+Recognition+of+Handwritten+Digits)
dataset (E. Alpaydin and C. Kaynak). It is **not MNIST**. Raw data is not stored
in this repository; refer to the upstream dataset for attribution and terms.

The results are specific to small grayscale digit images, the random
image-level split and class-based relevance definition. This split does not
establish a separate-writer evaluation. The experiment does not establish
performance on photographs, larger galleries or arbitrary image similarity.
The 32 × 32 interpolation does not create additional original image detail.

## Türkçe

Bu eğitim amaçlı uygulama, bir el yazısı rakamının görüntüsünden benzer
görüntüleri getirmek için ham piksel + Öklid ve HOG + kosinüs yöntemlerini
karşılaştırır. Arama etiketleri kullanmaz; etiketler yalnızca veri bölme ve
sonuçların değerlendirilmesinde kullanılır. Sonuçlar scikit-learn Digits
veri setindeki bu deneyle sınırlıdır.

