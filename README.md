# Doğrudan Banka Pazarlamasında Vadeli Mevduat Tahmini

UCI Bank Marketing (`bank-additional-full.csv`, n = 41.188) veri seti üzerinde altı farklı veri madenciliği algoritma ailesinin sızıntısız karşılaştırılması, iş değeri (Gain/Lift) analizi ve TreeSHAP açıklanabilirlik çalışması.

## Öne Çıkan Bulgular
- **Veri Mühendisliği:** 12 mükerrer kayıt temizlendi, `"unknown"` etiketlerinin bilgilendirici eksiklik (MNAR) yapısı kanıtlandı, `pdays=999` sentinel kodu ayrıştırıldı ve makroekonomik değişkenlerdeki çoklu doğrusal bağlantı (VIF ≤ 64,33) belgelendi.
- **Ablasyon Deneyleri:** `duration` hedef sızıntısının ROC-AUC'yi yapay olarak ~0,15 şişirdiği ve CV içi SMOTE'un sıralama kalitesini düşürdüğü deneysel olarak gösterildi.
- **Mühürlü Test Seti (n = 8.236):**
  - **Random Forest:** PR-AUC = `0.4959`, ROC-AUC = `0.8140`, Brier = `0.0747`
  - **XGBoost:** F1 = `0.5318`, Recall = `0.5991`, MCC = `0.4686`
  - **McNemar Testi:** Topluluk modelleri doğrusal tabanlara karşı anlamlı üstünlük sağladı (`p < 0.05`).
- **İş Değeri:** En yüksek skorlu %20'lik müşteri dilimiyle toplam vadeli mevduat satışlarının **%66,81'i** (3,34x Lift) yakalanabilmektedir.

## Proje Yapısı
- `notebooks/` — `01_eda_ve_veri_denetimi.ipynb`, `02_on_isleme_ve_modelleme.ipynb`, `03_test_degerlendirme_ve_shap.ipynb`
- `data/raw/` — `bank-additional-full.csv`
- `outputs/figures/` — 300 DPI analiz ve SHAP grafikleri
- `outputs/tables/` — 14 deneysel özet tablosu
- `report/` — Nihai akademik proje raporu (PDF)

## Kurulum
```bash
pip install -r requirements.txt



## 3. GitHub'da Repo Aç ve Projeyi Gönder

1. [GitHub](https://github.com) hesabına girip sağ üstten **New repository** de.
2. Repo adını `bank-marketing-data-mining` (veya benzeri) yaz, **Public** seç ve *Add a README / .gitignore* kutucuklarını **işaretlemeden** **Create repository** butonuna bas.
3. VS Code'da proje klasörünün terminalini açıp aşağıdaki komutları sırayla çalıştır (`KULLANICI_ADIN` kısmını kendi GitHub kullanıcı adınla değiştir):

```bash
git init
git add .
git commit -m "Initial commit: Bank Marketing data mining project, notebooks, outputs and report"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/bank-marketing-data-mining.git
git push -u origin main