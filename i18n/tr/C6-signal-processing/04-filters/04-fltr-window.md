---
title: "Pencereyle tasarım"
source: content/C6-signal-processing/04-filters/04-fltr-window.md
source_hash: "81365179"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesilmiş bir filtrenin dalgalanmaları, katsayılarının birden bitmesinden gelir. Bir pencere, Bölüm 3'te bir kaydın birden bitmesine yardım ettiği gibi, burada da yardım eder.

## Bir pencere yanıtı bulanıklaştırır

::: proposition prop:fltr-window (Bir filtre ile bir pencerenin çarpımının yanıtı) {lean="none: the response of a windowed filter as a convolution on the circle needs the identification of l^2 signals with L^2 of the circle and a convolution there, which the Lean files do not develop"}
$h \in \ell^2$ ve $w$ sonlu bir sinyal olsun. $g[n] = w[n]\, h[n]$ filtresinin yanıtı şudur:
$$ \hat g(\omega) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu)\, \hat w(\omega - \nu)\, d\nu . $$ {#eq:fltr-window}
:::

Yeni yanıt, ağırlığı pencerenin dönüşümü olmak üzere, eskisinin dairesel bir ortalamasıdır. Formülü @exr:fltr-window alıştırmasında ispatlarsınız.

$h$, kesim frekansı $\omega_c$ olan ideal filtre, $w$ da $0$ çevresinde simetrik olsun. O zaman $\hat w$ gerçektir ve @eq:fltr-window, $\frac{1}{2\pi} \hat w$'nin $\omega - \omega_c$'den $\omega + \omega_c$'ye kadar olan aralık üzerindeki integralidir. $\omega$ kesim frekansını geçerken bu aralığın bir ucu $\hat w$'nin ana lobunun üzerinden geçer. Demek ki geçiş bandı yaklaşık olarak ana lob kadar geniştir. Yan loblar iki bantta da dalgalanmaları oluşturur.

Dikdörtgen pencerenin yan lobları yüksektir ve @ex:fltr-gibbs örneğindeki 21 dB'yi elde ederiz. Yan lobları alçak olan bir pencere, küçük dalgalanmalar ve geniş bir geçiş bandı verir. Daha çok katsayı ana lobu daraltır. Bu yüzden önce zayıflama için pencerenin biçimini, sonra genişlik için katsayı sayısını seçeriz. Buna **pencereyle tasarım yöntemi** (window design method) denir.

## Kaiser kuralı

Kaiser penceresinin bu seçim için bir $\beta$ parametresi vardır (@def:fftp-window). $M + 1$ katsayı için onun simetrik biçimini kullanırız:
$$ w[n] = \frac{I_0\big( \beta \sqrt{1 - (\tfrac{2n}{M} - 1)^2} \big)}{I_0(\beta)} , \qquad 0 \le n \le M , $$ {#eq:fltr-kaiser-window}
bu, Bölüm 3'teki $M$ uzunluğundaki pencereye $n = M$'deki değer eklenerek elde edilir.

::: algorithm alg:fltr-kaiser (Kaiser penceresiyle alçak geçiren filtre)
**Girdi:** bantların $\omega_p < \omega_s$ uçları ve iki bant için desibel cinsinden bir $\alpha \ge 21$ zayıflaması.

1. $\Delta\omega \leftarrow \omega_s - \omega_p$ ve $\omega_c \leftarrow \frac12 (\omega_p + \omega_s)$
2. $\alpha > 50$ ise $\beta \leftarrow 0.1102\, (\alpha - 8.7)$. $\alpha \le 50$ için $\beta \leftarrow 0.5842\, (\alpha - 21)^{0.4} + 0.07886\, (\alpha - 21)$
3. $M \leftarrow \big\lceil \frac{\alpha - 8}{2.285\, \Delta\omega} \big\rceil$; I. tip gerekiyorsa ve $M$ tek sayıysa $1$ ekleyin
4. $n = 0, \dots, M$ için: @eq:fltr-kaiser-window içindeki $w$ ile ve $n = \frac M2$'de $\frac{\omega_c}{\pi}$ çarpanıyla $h[n] \leftarrow w[n]\, \frac{\sin \omega_c (n - M/2)}{\pi (n - M/2)}$

**Çıktı:** $h[0], \dots, h[M]$ katsayıları.
:::

2\. ve 3. adımlardaki iki formül teorem değildir. J. F. Kaiser onları hesaplanmış birçok tasarıma uydurdu [@oppenheimschafer2010, Bölüm 7]. Program `examples/C6/filters/kaiser.go`'dur.

::: example ex:fltr-kaiser (60 dB zayıflama)
$0.45\pi$'ye kadar bir geçirme bandı, $0.55\pi$'den başlayan bir durdurma bandı ve ikisinde de en çok $\delta = 0.001$ olan hatalar istiyoruz. Bu belirtimi bölümün geri kalanında tutuyoruz. Burada $\alpha = 60$ ve $\Delta\omega = 0.1\pi$'dir. Kural $\beta = 0.1102 \cdot 51.3 = 5.65326$ ve $M = \lceil 52/0.71785 \rceil = \lceil 72.44 \rceil = 73$, dolayısıyla 74 katsayı verir.

Bu filtre II. tiptendir ve ölçülen zayıflaması $59.26$ dB'dir. Bir sonraki tek sayı 75'tir. Aynı $\beta$ ile zayıflama $59.62$ dB'dir (@fig:fltr-kaiser). Kural yakındır, ama kesin değildir. $61.1$ dB'nin biçimi olan $\beta = 5.777$ ile 75 katsayı $60.60$ dB'ye ulaşır.
:::

::: figure fig:fltr-kaiser {fig=c6-fltr-kaiser width=1}
75 katsayılı ve $\beta = 5.65326$ olan tasarım. (a) Pencere. (b) Desibel cinsinden kazanç (düz çizgi) ve penceresiz olarak 75 katsayıya kesilmiş ideal filtrenin kazancı (noktalı). İnce doğru $-59.62$ dB'dedir.
:::

::: example ex:fltr-telephone (Uğultu ve ses)
Uğultu için alçak geçiren filtrede $\Delta\omega = 0.05\pi$ ve kesim frekansı $0.05\pi$, yani 200 Hz'dir. Onun yüksek geçiren eşi $S^{M/2} \delta - h$ sesi tutar. $\alpha = 40$ için kural $\beta = 3.395$ ve $M = 90$, dolayısıyla 91 katsayı verir. Ölçülen zayıflama yalnızca $37.5$ dB'dir. İdeal yanıtın $\pm\omega_c$'deki iki sıçraması burada birbirine yakındır ve dalgalanmaları toplanır.

Bu yüzden 43 dB isteriz. Kural $\beta = 3.746$ ve 99 katsayı verir ve ölçülen hatalar iki bantta da en çok $0.0096$'dır. Çıktı $49$ örnek, yani $6.1$ milisaniye gecikir.
:::

Yöntemdeki hiçbir şey, hataların olabildiğince küçük olduğunu söylemez. Sonraki iki kısım hatadan başlar.

::: check chk:fltr-window
1. Yalnızca $\lvert n \rvert \le K$'ye kesilmiş filtreye hangi $w$ penceresi karşılık gelir? @eq:fltr-window onun için ne söyler?
2. Katsayı sayısını iki katına çıkarıyor ve $\beta$'yı koruyorsunuz. Geçiş bandına ve zayıflamaya ne olur?
3. 30 dB ve $\Delta\omega = 0.1\pi$ için $\beta$'yı ve katsayı sayısını hesaplayın.
:::
