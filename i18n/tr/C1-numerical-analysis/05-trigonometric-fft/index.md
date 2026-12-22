---
title: Trigonometrik interpolasyon ve hızlı Fourier dönüşümü
source: content/C1-numerical-analysis/05-trigonometric-fft/index.md
source_hash: "c7d1ca78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 ve 4, bir aralıktaki fonksiyonlara polinomlarla yaklaşmıştı. Bilimdeki birçok fonksiyon periyodiktir, örneğin bir ses dalgası ya da bir yıl boyunca sıcaklık. Bunlar için doğal taban $1, x, x^2, \dots$ değil, $e^{ikx}$ dalgalarıdır ve doğal noktalar eşit aralıklı noktalardır. @fig:tgi-opening, $e^{\sin 2x}$ periyodik fonksiyonunu ve onun 8 ve 16 örneğinden geçen interpolasyon polinomlarını gösterir.

::: figure fig:tgi-opening {fig=c1-tgi-opening width=0.95}
$[0, 2\pi]$ üzerinde $f(x) = e^{\sin 2x}$ fonksiyonu (gri) ve onun $N$ eşit aralıklı örnekten (noktalar) geçen trigonometrik interpolasyon polinomu (vurgulu). (a) $N = 8$: en büyük hata $0.0785$'tir. (b) $N = 16$: en büyük hata $0.00107$'dir ve iki eğri birbirinden ayırt edilemez.
:::

Nokta sayısını iki katına çıkarmak hatayı 73'e böldü. Eşit aralıklı noktalarda polinomlar için Bölüm 3 bunun tersini göstermişti, ama burada fonksiyon da taban da periyodiktir.

İnterpolasyon polinomunun katsayıları örneklerin bir ayrık Fourier dönüşümü olduğundan, yöntemin maliyeti bu dönüşümün maliyetidir. Doğrudan toplam $N^2$ çarpma ister, hızlı Fourier dönüşümü ya da FFT ise yaklaşık $\frac{N}{2} \log_2 N$ çarpma ister. FFT sayesinde evrişimler, uzun polinomların ve uzun tam sayıların çarpımları, periyodik verilerin türevleri ve Bölüm 4'teki Chebyshev katsayılarının hepsi $O(N \log N)$ işleme mal olur.

Programlar `examples/C1/fourier/` içindedir ve her şekil, sayılarını kontrol eden `figs/C1/` içindeki bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çift ve tek $N$ için, $N$ periyodik örneğin trigonometrik interpolasyon polinomunu bir ayrık Fourier dönüşümünden hesaplamak;
- örtüşmeyi örtüşme formülüyle açıklamak ve periyodik bir analitik fonksiyonun interpolasyon polinomunun hatasını sınırlamak;
- radix-2 FFT'yi türetmek, işlem sayısını bulmak ve bit tersleme permütasyonuyla yinelemeli biçimde yazmak;
- dairesel ve doğrusal evrişimleri FFT ile hesaplamak ve bunları polinomları ve uzun tam sayıları çarpmak için kullanmak;
- periyodik verilerin türevini spektral olarak almak ve doğruluğunu sonlu farklarla karşılaştırmak;
- Chebyshev katsayılarını tek bir FFT ile hesaplamak ve FFT'nin yuvarlama hatasını kestirmek.

## Ön koşullar

A2'den [[discrete-fourier-transform|ayrık Fourier dönüşümü]] (@def:cip-dft), Fourier tabanının ortonormalliği (@prop:cip-dft-unitary) ve periyodik bir fonksiyonun Fourier katsayıları (@eq:cip-fourier-coefficient) gerekir. N1'den [[trapezoidal-rule|yamuk kuralı]] ve hatası (@thm:trapezoidal-error) ile [[geometric-series|geometrik seri]] gerekir. Bölüm 1 [[unit-roundoff|birim yuvarlama]] $u$'yu (@def:flp-unit-roundoff) ve toplamanın hatasını (@thm:flp-recursive-sum) verir. Bölüm 4 Chebyshev polinomlarını (@def:bap-chebyshev-t) ve Chebyshev interpolasyon polinomunun katsayılarını (@eq:bap-coeff-sum) verir. @sec:tgi-aliasing içindeki bir adımda karmaşık analizin Cauchy teoremi kullanılır.
