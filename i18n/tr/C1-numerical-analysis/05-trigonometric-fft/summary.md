---
title: Özet
source: content/C1-numerical-analysis/05-trigonometric-fft/summary.md
source_hash: "bc124ab5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $N$ eşit aralıklı örneğin trigonometrik interpolasyon polinomunun katsayıları $\tilde{c}_k = F_k/N$ ile verilir. Burada $F$, örneklerin ölçeklenmemiş ayrık Fourier dönüşümüdür (@def:tgi-interpolant). Çift $N$ için en üst terim $\tilde{c}_{N/2} \cos(Nx/2)$ olur. İnterpolasyon polinomu vardır, boyutu $N$ olan uzayında tektir ve gerçek veri için gerçektir (@thm:tgi-interpolant).
- $e^{i(k + N)x}$ dalgasının örnekleri $e^{ikx}$ dalgasının örnekleriyle aynıdır. Bu yüzden $\tilde{c}_k$, $c_{k + mN}$ kesin katsayılarının toplamıdır (@thm:tgi-aliasing) ve interpolasyon hatası en çok $\sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert$ kuyruğunun iki katıdır.
- $\lvert \operatorname{Im} z \rvert < a$ şeridinde analitik olan periyodik bir fonksiyon için katsayılar $e^{-a \lvert k \rvert}$ gibi, interpolasyon hatası $e^{-aN/2}$ gibi azalır (@thm:tgi-geometric). Böyle bir fonksiyon için yamuk kuralının hatası $e^{-aN}$ mertebesindedir (@prop:tgi-trapezoid-periodic).
- Radix-2 FFT, $N$ uzunluğundaki bir dönüşümü $N/2$ uzunluğunda iki dönüşüme böler ve bunları $N/2$ kelebek ile birleştirir (@def:tgi-butterfly). Maliyeti $\frac{N}{2} \log_2 N$ karmaşık çarpmadır (@thm:tgi-fft-count). Yinelemeli biçim önce bit tersleme permütasyonunu uygular (@def:tgi-bit-reversal). Ters dönüşüm ise eşlenik almalı bir ileri dönüşümdür (@prop:tgi-inverse).
- Dönüşüm dairesel evrişimi eleman eleman çarpıma çevirir (@thm:tgi-convolution). $L + M - 1$ uzunluğuna sıfır doldurma yapılırsa dairesel evrişim doğrusal evrişimi verir (@prop:tgi-zero-padding). Böylece polinomlar ve uzun tam sayılar $O(n \log n)$ işlemle çarpılabilir.
- Spektral türev alma, $\tilde{c}_k$ katsayılarını $ik$ ile çarpar (@prop:tgi-spectral-derivative). Periyodik analitik fonksiyonlar için geometrik olarak yakınsar. Merkezi farkın hatası ise $O(h^2)$'dir. Ama gürültüyü $N$ mertebesinde bir çarpanla büyütür.
- $n + 1$ Chebyshev noktasındaki interpolasyon polinomunun Chebyshev katsayıları, çift bir dizinin $2n$ uzunluğundaki tek bir FFT'sinden, yani bir ayrık kosinüs dönüşümünden elde edilir (@def:tgi-dct, @prop:tgi-chebyshev-dct).
- FFT'nin yuvarlama hatası 2-normunda $u \log_2 N$ gibi büyür. Doğrudan toplam için sınır ise $N$'nin bir kuvveti gibi büyür. Ölçülen hatalar $\log N$ gibi ve $\sqrt{N}$ gibi büyür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\omega_{N}$ | $e^{2\pi i/N}$ birim kökü | @sec:tgi-interpolation |
| $F_{k}$ | örneklerin ölçeklenmemiş ayrık Fourier dönüşümü $\sum_j f_j \omega^{-jk}$ | @sec:tgi-interpolation |
| $\tilde{c}_{k}$ | $N$ noktadaki örneklerin ayrık Fourier katsayısı $F_k/N$ | @sec:tgi-interpolation |
| $a \circledast b$ | $N$ uzunluğundaki iki vektörün dairesel evrişimi | @sec:tgi-convolution |
