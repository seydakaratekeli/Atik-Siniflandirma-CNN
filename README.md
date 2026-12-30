# Atik-Siniflandirma-CNN

RealWaste veri seti kullanılarak atık görüntülerinin 9 sınıfa ayrılması için geliştirilen derin öğrenme projesi. Çalışmada sıfırdan eğitilen CNN, ön eğitimli CNN mimarileri ve Vision Transformer karşılaştırılmıştır.

## İçerik

- `notebooks/`: Eğitim, değerlendirme ve model karşılaştırma notebook'u
- `docs/`: Final proje raporu
- `models/`: Önbelleğe alınmış veri dosyası
- `results/`: Eğitim geçmişleri ve model karşılaştırma sonuçları
- `figures/`: Karışıklık matrisleri, eğitim grafikleri ve veri dağılım görselleri

## Modeller

| Yaklaşım | Modeller |
|---|---|
| Sıfırdan CNN | WasteNet |
| Transfer öğrenme - CNN | ResNet18, ResNet50, EfficientNet-B0, VGG16, MobileNetV3-Large |
| Transfer öğrenme - Transformer | ViT-B/16 |

## Veri Seti

Bu depo RealWaste veri setini içermez. Veri seti ayrıca indirilmeli veya yerel ortamda `RealWaste/` klasörü altında bulunmalıdır.

- Veri seti sınıfları: Cardboard, Food Organics, Glass, Metal, Miscellaneous Trash, Paper, Plastic, Textile Trash, Vegetation
- Notebook GPU ve Colab ortamında hazırlanmıştır.
- Klasör bulunamazsa notebook veri setini GitHub'dan otomatik olarak indirmeyi deneyebilir.

Veri seti: https://github.com/sam-single/realwaste

## Önemli Sonuçlar

| Model | Tür | Test Accuracy | Macro F1 |
|---|---|---:|---:|
| VGG16 | Hazır CNN | 91.58% | 91.79% |
| MobileNetV3-Large | Hazır CNN | 89.48% | 90.35% |
| ViT-B/16 | Transformer | 88.92% | 89.71% |
| ResNet18 | Hazır CNN | 88.64% | 89.30% |
| ResNet50 | Hazır CNN | 88.36% | 89.21% |
| WasteNet | Sıfırdan CNN | 87.66% | 88.28% |
| EfficientNet-B0 | Hazır CNN | 83.73% | 84.05% |

Detaylı sonuçlar `results/model_karsilastirma_sonuclari.csv` dosyasındadır.

## Kurulum

```bash
pip install -U numpy pandas matplotlib pillow scikit-learn tqdm torch torchvision
```

## Çalıştırma

1. Depoyu klonlayın.
2. Notebook'u Jupyter, VS Code veya Google Colab'da açın.
3. Gerekli RealWaste veri setini hazırlayın.
4. `notebooks/AtikSiniflandirma_CNN_TL_TRANSFORMER.ipynb` dosyasını çalıştırın.

## Yazar

Şeyda Karatekelioğlu
