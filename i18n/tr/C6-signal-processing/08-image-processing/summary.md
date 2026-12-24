---
title: "Özet"
source: content/C6-signal-processing/08-image-processing/summary.md
source_hash: "3130f9cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sayısal bir görüntü bir gri değerler tablosudur (@def:imgp-image). Maskenin rankı $1$ ise iki geçiş yeter (@def:imgp-separable, @prop:imgp-separable).
- Gauss fonksiyonları, bir çarpan dışında, düzlemde çarpım olan ve dönmeler altında değişmeyen biricik sürekli integrallenebilir fonksiyonlardır (@thm:imgp-gaussian). Bütün genişliklerle yumuşatma ısı denklemini çözer ve eski sınırları hiçbir zaman aşmaz (@prop:imgp-scale-space).
- Yumuşatılmış bir basamağın gradyanı kenarın üzerinde en büyüktür ve kenara dik yöndedir (@def:imgp-gradient, @prop:imgp-edge). Canny'nin bulucusu, kenara dik yönde en büyük değerleri tutar ve iki eşik kullanır (@alg:imgp-canny).
- Histogram eşitleme gri değerleri yayar (@prop:imgp-equalization). Ortanca filtresi tek başına duran yanlış değerleri giderir ve monoton satırları korur, dolayısıyla kenarları korur (@prop:imgp-median).
- $\hat h$'ye bölme bir bulanıklığı geri alır, ama gürültüyü büyütür (@def:imgp-blur). Wiener filtresinin ortalama hatası bütün doğrusal dönüşümler arasında en küçüktür (@prop:imgp-wiener-deconvolution).
- Toplam değişimle gürültü giderme, $f$'den, onun dışbükey bir küme üzerine izdüşümünü çıkarır (@def:imgp-total-variation, @thm:imgp-chambolle, @alg:imgp-chambolle).
- II. tip kosinüsler, uçları yansıtan ikinci farkın özvektörleridir (@prop:imgp-dct). Karhunen-Loève dönüşümü her $k$ için $k$ katsayıda en çok ortalama enerjiyi tutar (@thm:imgp-karhunen-loeve). JPEG, blokların katsayılarını bir tablodaki adımlarla yuvarlar (@alg:imgp-jpeg).
- Bir izdüşümün dönüşümü, $0$'dan geçen bir doğru üzerinde $\hat f$'dir (@def:imgp-radon, @thm:imgp-fourier-slice). Filtrelenmiş geri izdüşüm $f$'yi ya da bilinen bir fonksiyonla yumuşatılmış $f$'yi geri verir (@thm:imgp-filtered-back-projection, @alg:imgp-back-projection).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G_s$ | düzlemde genişliği $s$, integrali 1 olan Gauss fonksiyonu | @sec:imgp-gaussian |
| $\nabla f[i,j]$ | bir pikseldeki merkezî farkların ikilisi | @sec:imgp-edges |
| $\hat f$ | düzlemdeki Fourier dönüşümü, @sec:imgp-deblurring kısmında ise bir görüntünün DFT'si | @sec:imgp-deblurring |
| $S_f$ | rastgele bir görüntünün güç spektrumu | @sec:imgp-deblurring |
| $D$ | satırlar ve sütunlar boyunca ileri farklara giden dönüşüm | @sec:imgp-total-variation |
| $\operatorname{TV}(u)$ | bir görüntünün ayrık toplam değişimi | @sec:imgp-total-variation |
| $c_k$ | II. tip kosinüs dönüşümünün vektörleri | @sec:imgp-jpeg |
| $Rf$ | Radon dönüşümü, bütün doğrular üzerinden integraller | @sec:imgp-radon |
| $\theta^\perp$ | $\varphi$ açısındaki doğruların yönü | @sec:imgp-radon |
