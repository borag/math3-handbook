---
title: "Görüntü işleme"
source: content/C6-signal-processing/08-image-processing/index.md
source_hash: "ebfc9cfa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir resmin 64 satırı ve 64 sütunu vardır. Resim, $0$ zemini üzerinde yarıçapı 20 ve gri değeri $1$ olan bir diski gösterir ve her değerde standart sapması $0.2$ olan bir gürültü vardır. Bir program @fig:imgp-edges içindeki diskin çevre çizgisini nasıl bulur?

::: figure fig:imgp-edges {fig=c6-imgp-edges width=0.95}
Soldan sağa: gürültülü disk, yumuşatmadan sonra gradyanın büyüklüğü, bu büyüklüğün gradyan yönü boyunca en büyük olduğu noktalar ve geriye kalan çevre çizgisi. Noktaların birçoğu gürültüden gelir. İlk iki resimde beyaz, büyük demektir.
:::

Program $149$ nokta bulur ve bunların her biri çembere $0.8$'den daha yakındır. Program önce resmi yumuşatır, çünkü komşuların bir farkı çoğunlukla gürültüyü gösterirdi. Sonra gri değerin en hızlı değiştiği yerleri arar.

Bu bölümde resimleri yumuşatıyor, kenarları buluyor, bir bulanıklığı geri alıyor ve kenarları kaydırmadan gürültüyü gideriyoruz. Sonra bir resmi az sayıyla saklıyoruz. Sonunda bir cismin kesitini birçok yöndeki gölgelerinden hesaplıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir görüntüyü bir maskeyle filtrelemek ve olanaklı olduğunda maskeyi tek yönlü iki filtreye ayırmak;
- Gauss filtresinin neden özel olduğunu ve yumuşatmanın farklı genişliklerde ne yaptığını açıklamak;
- bir gradyan ve iki eşikle kenarları bulmak;
- ortalama ile ortanca arasında seçim yapmak ve her birinin bir kenara ne yaptığını söylemek;
- bulanık bir görüntüyü, gürültüyü hesaba katan bir filtreyle onarmak;
- toplam değişimle gürültü gidermek ve bir basamak için cevabı hesaplamak;
- JPEG'in adımlarını betimlemek ve bir tabanın ne kadar yardım ettiğini ölçmek;
- basit şekillerin izdüşümlerini hesaplamak ve bir görüntüyü bunlardan yeniden kurmak.

## Ön koşullar

N8'den Fourier dönüşümü (@def:ftr-fourier-transform), evrişim teoremiyle birlikte (@thm:ftr-convolution, @thm:tgi-convolution), Gauss fonksiyonu (@thm:ftr-gaussian) ve ters çevirme formülü (@thm:ftr-inversion) gerekir. N6'dan @thm:fub-fubini ve @thm:cvar-polar gerekir. C4'ten Fenchel dualitesi (@thm:ldual-fenchel) ve hızlandırılmış proksimal yöntem (@def:prox-fista) gerekir. C3'ten Tikhonov yöntemi (@def:svdc-tikhonov), A1'den spektral teorem (@thm:spectral-real) gerekir. Rastgele vektörler ve kovaryanslar P1'dedir (@def:random-vector, @def:covariance).

Düzlemde $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$'tir. Bir görüntünün $\lVert \cdot \rVert$ normu Öklid normudur, yani elemanlarının kareleri toplamının köküdür. $x$ değişkeni bir satır boyunca sağa doğru ilerler. Bir görüntünün ızgarasında $y$, satır numaraları gibi, aşağıya doğru ilerler.
