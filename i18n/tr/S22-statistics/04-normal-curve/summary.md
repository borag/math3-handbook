---
title: Özet
source: content/S22-statistics/04-normal-curve/summary.md
source_hash: "dcd241a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Yoğunluk eğrisi, altındaki toplam alanı 1 olan, $f \ge 0$ fonksiyonunun grafiğidir. Bir aralığın üzerindeki alan, değerlerin o aralıkta kalan oranıdır. Eğrinin yüksekliği bir oran değildir.
2. Tek bir sayının üzerindeki alan 0'dır, bu yüzden bir yoğunluk eğrisi altında “küçüktür” ve “en çok” aynı oranı verir.
3. Bir yoğunluk eğrisinin ortancasının solundaki alan $\frac12$'dir. $x = c$ doğrusuna göre simetrik olan bir eğrinin ortancası $c$'dir.
4. Standart normal eğri, $\varphi(z) = \frac{1}{\sqrt{2\pi}} e^{-z^2/2}$ fonksiyonunun grafiğidir. Toplam alanı 1'dir. Bu bilgi ispatsız kullanılır.
5. Standart normal eğri pozitiftir, $y$ eksenine göre simetriktir, 0'da $\frac{1}{\sqrt{2\pi}} \approx 0.3989$ yüksekliğiyle en yüksek noktasına ulaşır ve iki yanda da alçalır.
6. $\Phi(z)$, standart normal eğri altında $z$'nin solundaki alandır. $z$'nin sağındaki alan $1 - \Phi(z)$'dir, $a$ ile $b$ arasındaki alan $\Phi(b) - \Phi(a)$'dır ve $\Phi(-z) = 1 - \Phi(z)$'dir.
7. Ortalaması $\mu$ ve standart sapması $\sigma$ olan normal eğri, $\frac{1}{\sigma}\varphi\left(\frac{x - \mu}{\sigma}\right)$ fonksiyonunun grafiğidir. Bu eğri, standart eğrinin yatayda $\sigma$ katı uzatılmış, düşeyde $\sigma$ katı bastırılmış ve $\mu$ kadar ötelenmiş hâlidir.
8. Bu eğri altında $x$'in solundaki alan $\Phi\left(\frac{x - \mu}{\sigma}\right)$'dir.
9. 68-95-99.7 kuralı: Bir normal dağılımın yaklaşık %68'i, %95'i ve %99.7'si ortalamadan en çok bir, iki ve üç standart sapma uzaktadır. Tam %95'i ise en çok 1.96 standart sapma uzaktadır.
10. $np \ge 10$ ve $n(1 - p) \ge 10$ olan bir binom dağılımı bir normal eğriye yakındır. Sayımlar için süreklilik düzeltmesi kullanın: $P(a \le X \le b)$, $a - \frac12$ ile $b + \frac12$ arasındaki alandır.
11. Bir veri listesinin histogramı tek tepeli ve yaklaşık simetrikse, ortalaması ile ortancası birbirine yakınsa liste normale yakındır. Ayrıca değerlerin yaklaşık %68'i ve %95'i ortalamadan en çok bir ve en çok iki standart sapma uzakta olmalıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi(z)$ | standart normal eğrinin $z$'deki yüksekliği | @sec:nor-standard |
| $\Phi(z)$ | standart normal eğri altında $z$'nin solundaki alan | @sec:nor-areas |
| $\mu$ | bir normal eğrinin ortalaması | @sec:nor-any |
| $\sigma$ | bir normal eğrinin standart sapması | @sec:nor-any |
