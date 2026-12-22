---
title: "Ayrık Fourier dönüşümü ve FFT"
source: content/C6-signal-processing/03-discrete-fourier-transform/index.md
source_hash: "9b3d0bff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sesi saniyenin sekizde biri boyunca, saniyede 8000 örnekle 1024 sayı olarak kaydediyor ve içinde hangi notaların bulunduğunu soruyorsunuz. Bir bilgisayar bu 1024 sayıyı alır ve bir milisaniyeden çok daha kısa sürede 1024 karmaşık sayı döndürür. @fig:fftp-bins, 440 Hz'lik tek bir saf tonun kaydı için bunların en büyüklerini gösterir. Hiçbir eleman 440 Hz'e karşılık gelmez. Ona yakın iki eleman büyüktür ve başka birçoğu da sıfır değildir. Bu sayılar ses hakkında ne söyler?

::: figure fig:fftp-bins {fig=c6-fftp-bins width=1}
Genliği 1 olan 440 Hz'lik bir ton, saniyede 8000 örnekle 1024 örneğe kesilmiş. İnce eğri $\frac{2}{N} \lvert \hat x \rvert$'dir, yani kesilmiş sinyalin dönüşümünün genlik birimiyle büyüklüğüdür. Noktalar, eğrinin aralarında $7.8125$ Hz olan kutulardaki değerleridir. Ton $56.32$ konumundadır (kesikli doğru). 56. kutu $0.840$, 57. kutu $0.395$ gösterir.
:::

İlk iki kısım böyle bir spektrumu okur. Bir ton neden birçok elemana yayılır ve bir pencere, güçlü bir tonun yanındaki zayıf bir tonu nasıl görünür kılar? Sonraki kısımlar hız üzerinedir. N8'in hızlı dönüşümü, 2'nin kuvveti olan bir uzunluk gerektirir. Bu koşulu kaldırıyor, tek bir dönüşüm için fazla uzun olan sinyalleri filtreliyor, doğrusal sistemleri çözüyor ve yuvarlama hatalarını sınırlıyoruz.

Son kısım gürültü üzerinedir. Gürültünün spektrumu, ne kadar uzun kayıt yaparsak yapalım pürüzlü kalır. Elemanlarının dağılımını ve onunla birlikte, gizli bir tonu rastlantıdan ayırt eden bir testi buluyoruz.

Programlar `examples/C6/fft/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ayrık Fourier dönüşümünden frekansları ve genlikleri okumak ve bir ölçüm için pencere seçmek;
- her uzunluktaki dönüşümleri, asal $N$ için de, $N \log N$ mertebesinde hesaplamak ve işlemleri saymak;
- uzun bir sinyali bloklar hâlinde filtrelemek ve blokların uzunluğunu seçmek;
- bir Toeplitz sistemini eşlenik gradyanlarla ve dolaşımlı bir ön koşullandırıcıyla çözmek;
- hızlı dönüşümün yuvarlama hatasını sınırlamak;
- periodogramların ortalamasını almak ve bir spektrumdaki bir tepenin ton mu, gürültü mü olduğunu test etmek.

## Ön koşullar

Ayrık Fourier dönüşümü (@def:cip-dft), 2 tabanlı dönüşüm (@thm:fagr-fft, @thm:tgi-fft-count) ve sıfır doldurmayla birlikte evrişim teoremi (@thm:tgi-convolution, @prop:tgi-zero-padding) gerekir. Bu ciltten bir sinyalin $\hat x(\omega)$ dönüşümü (@def:ltis-frequency-response), beyaz gürültü (@def:ltis-white-noise) ve frekansların katlanması (@prop:smpl-folding) gerekir. Kısım 3.6 ön koşullandırılmış eşlenik gradyanları (@alg:pcd-pcg, @prop:cgm-cluster), Kısım 3.7 yuvarlama hatalarının modelini (@lem:bks-gamma-rules) kullanır. Kısım 3.8 normal, üstel ve ki-kare dağılımlarını (@def:normal-law, @def:exponential-law, @def:cl-chi-squared) kullanır.
