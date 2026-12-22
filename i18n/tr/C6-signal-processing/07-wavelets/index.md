---
title: "Dalgacıklar ve çok çözünürlüklü analiz"
source: content/C6-signal-processing/07-wavelets/index.md
source_hash: "e159b270"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kayıtta $1024$ örnek vardır. İlk $341$'i $0$, öbürleri $1$'dir. Onu tek bir sayı betimler: sıçramanın yeri. Ama ayrık Fourier dönüşümünün $1024$ değerinin hepsi $0$'dan farklıdır ve en büyük $11$ değer, normca kaydın $\%14$'ünü kaçırır. Hangi taban, sıçraması olan bir sinyali az sayıda sayıyla betimleyebilir?

Fikir, sinyalin birkaç ölçekte bir resmidir. Her komşu çiftin yerine ortalamasını koyar ve farkı yazarız. Sonra aynı şeyi ortalamalarla yaparız ve böyle sürdürürüz (@fig:wvlt-haar). Sinyalin sabit olduğu yerde farklar $0$'dır. Tek bir sıçraması olan kaydın sıfırdan farklı $10$ farkı ve bir ortalaması vardır, dolayısıyla $11$ sayı onu tam olarak verir.

::: figure fig:wvlt-haar {fig=c6-wvlt-haar width=0.95}
$(3, 5, 4, 8, 13, 11, 7, 5)$ blok sinyali (sol üstte) ve $2$, $4$ ve $8$ örnek üzerinden ortalamaları (solda, aşağıya doğru). Sağda: her ortalamanın yerini aldığı iki komşunun farkının yarısı. Bir satırın ortalamaları ve yanlarındaki farklar üstteki satırı geri verir.
:::

Ortalamalar ve farklar basamaklar oluşturur ve basamaklar pürüzsüz bir sinyal için kaba bir araçtır. Bu bölüm onların yerine daha iyi fonksiyonlar koyar. Ortalamanın yerini az sayıda katsayısı olan bir filtre, farkın yerini ikinci bir filtre alır. Hangi filtrelerin $L^2(\mathbb{R})$'nin bir ortonormal tabanını verdiğini buluyor ve Daubechies'in ünlü filtrelerini kuruyoruz. Dört katsayıdan başlayarak bunların fonksiyonları süreklidir. Fonksiyonlar sınırlı bir aralığın dışında sıfırdır ve dalgacıklar, Haar dalgacığının sabitlere ortogonal olması gibi, derecesi küçük olan bütün polinomlara ortogonaldir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kaydın Haar dönüşümünü hesaplamak ve sıçramalarını ondan okumak;
- bir çok çözünürlüklü analizi tanımlamak ve ölçekleme fonksiyonunun filtresini bulmak;
- bir filtreden ortonormal bir dalgacık tabanı kurmak ve bunun bir taban olduğunu ispatlamak;
- bir kaydı doğrusal zamanda dönüştürmek ve geri almak;
- sonlu sayıda katsayısı olan bir filtrenin ne zaman bir ölçekleme fonksiyonu verdiğine karar vermek ve fonksiyonu çizmek;
- pürüzsüz bir fonksiyonun dalgacık katsayılarını sınırlamak ve Daubechies'in en kısa filtreler üzerine teoremini ispatlamak;
- kaldırma ile tam sayıları tam sayılara dönüştürmek ve bir görüntüyü dönüştürmek.

## Ön koşullar

N8'den, kurallarıyla birlikte Fourier dönüşümü (@prop:ftr-rules, @prop:ftr-derivative), Plancherel teoremi (@thm:plch-plancherel) ve Fourier katsayılarının biricikliği (@thm:fser-uniqueness) gerekir. N7'den tam ortonormal sistemler (@thm:hilb-parseval) ve $[0, 1]$ üzerindeki Haar sistemi (@prop:hilb-haar-complete) gerekir. N6'dan Fatou lemması ve baskın yakınsaklık (@thm:mct-fatou, @thm:mct-dominated), N3'ten ise Hölder koşulu (@def:mcont-holder) gerekir. Bu ciltten bir dizinin dönüşümü (@def:ltis-frequency-response), örnekleme hızının değiştirilmesi (@def:smpl-resampling) ve Fejér ve Riesz teoremi (@thm:ztrf-fejer-riesz) gerekir.

Önceki gibi bir fonksiyon için $\hat f(\xi) = \int f(x) \, e^{-2\pi i x \xi} \, dx$, bir dizi için $\hat h(\omega) = \sum_n h[n] \, e^{-in\omega}$ ve $\langle f, g \rangle = \int \overline{f} g$'dir. $\mathbb{R}$ üzerindeki bir $f$ fonksiyonu ve $j$, $k$ tam sayıları için şunu yazarız:
$$ f_{j, k}(x) = 2^{j/2} f(2^j x - k) . $$ {#eq:wvlt-jk}
$2^{j/2}$ çarpanı normu korur. Büyük bir $j$ ince bir ölçek demektir: $f$, $[0, 1]$ üzerinde yaşıyorsa $f_{j, k}$, $[k 2^{-j}, (k + 1) 2^{-j}]$ üzerinde yaşar.
