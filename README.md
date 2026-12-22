# Klasik Segmentasyon ve U-Net ile Hücre Çekirdeklerinden Görüntü Sekansının Belirlenmesi

YZM507 Sayısal Görüntü İşleme · Final Projesi · Kübra Girit Kopuz (244329057)

Bu çalışmada Fluo-N2DH-GOWT1 veri setinin iki sekansındaki çekirdekler iki yöntemle segmente edilmiştir:

- **A:** vizedeki klasik yöntem (Gauss → CLAHE → k-means → morfoloji)
- **B:** silver-truth (ST) ile eğitilen bir U-Net

İki yöntemin maskelerinden aynı 24 öznitelik çıkarılmış ve karenin hangi sekansa ait olduğu 16 deneyle (D01–D16) sınıflandırılmıştır. Yöntem, sonuçlar ve tartışma raporda yer almaktadır.

## Veri

- Kaynak: Cell Tracking Challenge, *Fluo-N2DH-GOWT1* eğitim verisi.
  <https://celltrackingchallenge.net/2d-datasets/> (doğrudan indirme: `https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip`)
- Arşivi açıp `data/Fluo-N2DH-GOWT1/` altına koyunuz. Bu klasörde `01`, `02`, `01_GT`, `02_GT`, `01_ST`, `02_ST` bulunmalıdır.
- Ham görüntüler, maskeler, model ağırlıkları ve görüntü içeren notebook çıktıları depoya **yüklenmemiştir** (`.gitignore`). Bunlar özel teslimde paylaşılmaktadır.

## Kurulum

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Notebook çıktılarındaki görüntüleri commit'ten önce temizleyen git filtresi (bir kez çalıştırılır):

```bash
git config filter.stripimg.clean ".venv/bin/python3.11 tools/strip_images.py"
git config filter.stripimg.smudge cat
```

## Sürümler ve donanım

| Ortam | Kullanım | Ayrıntı |
|---|---|---|
| Yerel (macOS, Intel) | `main.ipynb`: A yöntemi, son işlem, öznitelikler, sınıflandırma, kontroller | Python 3.11.9; paket sürümleri aşağıda |
| Google Colab | `UNet_Starter.ipynb`: U-Net eğitimi ve tahmini, aynı donanımda süre ölçümü | Tesla T4 GPU, Intel Xeon 2.00 GHz; PyTorch 2.14.1+cu130 |

Yerel paket sürümleri (`requirements.txt` içinde sabitlenmiştir):

| Paket | Sürüm |
|---|---|
| numpy | 2.4.6 |
| scipy | 1.17.1 |
| pandas | 3.1.2 |
| scikit-image | 0.26.0 |
| opencv-python | 5.1.0.95 |
| matplotlib | 3.11.2 |
| tifffile | 2026.3.3 |
| imagecodecs | 2026.3.6 |
| ipykernel | 7.4.0 |

- **Seed:** 31083 (öğrenci numarasının son beş hanesi 29057 + 2026). Tüm rastgele işlemlerde ve U-Net eğitiminde kullanılmıştır.
- **U-Net eğitimi:** 247 s; en iyi epoch 6/11; doğrulama ST Dice 0.954.
- **Aynı donanımda süre** (`timing_same_hw.json`): A 91 ms/kare (CPU), B 130 ms/kare (GPU) ve 1767 ms/kare (CPU).

## Çalıştırma sırası

| Sıra | Ortam | Yapılacak işlem | Çıktılar |
|---|---|---|---|
| 1 | Yerel | `main.ipynb` Hücre 1–3: kurulum, veri envanteri, zaman blokları, iz ve GT kapsamı kontrolü | `split.csv`, `track_overlap.csv`, `gt_coverage.csv` |
| 2 | Yerel | Hücre 4–5: görsel tahmin (sayısal sonuçlardan önce) | `visual_guesses.csv`, `blind/` |
| 3 | Yerel | Hücre 6–7: A yöntemi ve A0/A1 karşılaştırması | `A_variants_val.csv` |
| 4 | Colab | `UNet_Starter.ipynb`: U-Net eğitimi, tahmin ve süre ölçümü. `unet_out/UNet_final_31083/` klasörünü yerele indirin | `best_model.pth`, `binary/`, `training.csv`, `unet_config.json`, `unet_hardware.json`, `timing_same_hw.json` |
| 5 | Yerel | Hücre 8–12: son işlem seçimi, maskeler, segmentasyon ve sayım ölçütleri (doğrulama) | `postprocess_val.csv`, `masks/`, `segmentation.csv` |
| 6 | Yerel | Hücre 13–15: GLCM deneyi ve 24 öznitelik | `glcm_experiment.csv`, `objects.csv`, `cells.csv`, `frames.csv`, `config.json` |
| 7 | Yerel | Hücre 16–19: öznitelik seçimi, D01–D16, D12 seçimi; **test tahminleri** | `selection.csv`, `predictions.csv` → **kilit commit** |
| 8 | Yerel | Hücre 20–22: test metrikleri, test segmentasyonu, görsel tahmin karşılaştırması | `metrics.csv`, `segmentation.csv`, `visual_guess_comparison.csv` → **ikinci commit** |
| 9 | Yerel | Hücre 23–25: ön işleme ve sınır hatası kontrolleri, hata galerisi | `control_*.csv`, `gt_matches.csv`, `error_*.csv` |
| 10 | Yerel | Hücre 26–29: bonus deneyler B1–B4 | `bonus_B*.csv` |

Grafikler `figures/` klasörüne yazılır (PNG dosyaları depoya yüklenmez).

## Test kaydı (commit'ler)

| Commit | İçerik |
|---|---|
| `16f28e8` | Görsel tahminler (sonuçlardan önce) |
| `7387145` | **Kilit:** `config.json`, `selection.csv`, `cells.csv` ve D01–D16 test tahminleri (test metriği yok) |
| `652e4ea` | **Kilit (kod):** bu tahminleri üreten notebook hücreleri |
| `3598092`, `c54ace0` | Test metrikleri ve notebook güncellemesi |
| `39b727e` | Kontroller ve hata galerisi |
| `07263dc` | Bonus deneyler B1–B4 |

## Dosyalar

| Dosya | İçerik |
|---|---|
| `split.csv` | Sekans, kare, veri grubu (test / doğrulama / geliştirme / tampon), etiket, ST/GT/TRA durumu |
| `config.json` | A ve B ayarları, son işlem, öznitelik ve sınıflandırma kuralları, kontrol ayarları |
| `training.csv` | U-Net epoch kaydı |
| `segmentation.csv` | Kare bazında Dice/IoU (ST), sayım (TRA), GT nesne ölçütleri, hata türleri ve süre |
| `objects.csv`, `cells.csv`, `frames.csv` | Nesne ve çekirdek öznitelikleri, kare özetleri (72 sütun) |
| `selection.csv` | Fisher puanı, Cohen d, sıralama ve seçim durumu |
| `predictions.csv`, `metrics.csv` | D01–D16 tahminleri (oylar ve uzaklıklar dahil) ve toplu metrikler |
| `UNet_Starter_v2.ipynb` | Ders kapsamında verilen orijinal başlangıç defteri (haricî kod) |

## Haricî kod

- `UNet_Starter_v2.ipynb`: ders kapsamında verilmiştir. `UNet_Starter.ipynb` bu defterin mimari ve eğitim ayarları değiştirilmeden uyarlanmış hâlidir.
- Diğer tüm kodlar NumPy, SciPy, pandas, scikit-image, OpenCV, matplotlib ve PyTorch kütüphaneleriyle bu çalışma için yazılmıştır.
