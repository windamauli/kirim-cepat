# Case Study 1 - Kirim Cepat

**Course** = Applied Data Science with AI - Revou x ITB

**Name** = Winda Mauli Kristy

Analisis on-time delivery Kirim Cepat periode 1 Juni – 30 Agustus 2026. 

**Question**: apakah penurunan on-time di satu kota perlu ditindak, atau cukup dipantau?

**Key findings:** on-time Antar Jaya di Surabaya turun dari 76.7% ke 36.7% sejak minggu ke-8 (20 Juli) dan belum pulih. Detailnya ada di `docs/decision_brief.md`

## Repository Contents
- `docs/decision_brief.md`: keputusan, hasil, dan rekomendasi
- `docs/data_dictionary.md`: penjelasan tiap kolom
- `notebook/kirim_cepat_analysis.ipynb`: data validation, EDA, dan uji statistik
- `data/kirim_cepat_delivery_events.csv`: data synthetic untuk kebutuhan case study dari Revou

## How to Run
**Google Colab**
1. Buka [notebook di Colab](https://colab.research.google.com/github/windamauli/kirim-cepat/blob/main/notebook/kirim_cepat_analysis.ipynb)
2. Pilih Runtime > Restart session and run all. CSV-nya otomatis dibaca dari GitHub

**Local Notebook**
1. Clone repo 
2. Install library: `pip install pandas matplotlib scipy jupyter`
3. Buka notebook, lalu Restart & Run All