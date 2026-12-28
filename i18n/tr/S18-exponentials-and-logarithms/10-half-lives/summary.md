---
title: Özet
source: content/S18-exponentials-and-logarithms/10-half-lives/summary.md
source_hash: "69beafaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $b > 1$ olan $Q(t) = a \cdot b^t$ büyüme modelinde nicelik, hangi andan başlarsak başlayalım, aynı $T$ süresinde ikiye katlanır. İkiye katlanma süresi $T = \log_b 2 = \frac{\log 2}{\log b}$ ve $Q(t) = a \cdot 2^{t/T}$ olur.
2. $0 < b < 1$ olan bir azalma modelinde nicelik, hangi andan başlarsak başlayalım, aynı $H$ süresinde yarıya iner. Yarı ömür $H = \frac{\log 2}{\log \frac1b}$ ve $Q(t) = a \left(\frac12\right)^{t/H}$ olur. $Q(t) = a\,e^{-kt}$ için $H = \frac{\ln 2}{k}$.
3. $Q$, $D$ süresinde $F$ çarpanıyla büyürse $T = \frac{D \log 2}{\log F}$ olur.
4. Her yarı ömürde alınan $D$ dozları, $D\left(2 - \frac{1}{2^{n-1}}\right)$ miktarlarını verir. Bu miktarlar $2D$'ye doğru artar.
5. $r > -1$ ve $r \ne 0$ için $\frac{r}{1 + r} < \ln(1 + r) < r$ olur. Bu yüzden $\%p$ oranında ikiye katlanma süresi $\frac{69.3}{p}$ ile $\frac{69.3}{p} + 0.693$ arasındadır.
6. 70 kuralı: $\%p$ oranında ikiye katlanma süresi yaklaşık $\frac{70}{p}$'dir. $p \ge 1$ için hata 0.7 dönemden azdır. $r$ oranıyla sürekli büyümede $T = \frac{\ln 2}{r}$ tam olarak doğrudur.
7. Karbon-14'ün yarı ömrü yaklaşık 5730 yıldır. $f$ oranını koruyan bir örnek $5730 \log_2 \frac1f$ yıl yaşındadır. Yöntem yaklaşık 50 000 yıla kadar işe yarar.
8. Yarı logaritmik grafik, $Q$ değerini $\log Q$ yüksekliğine koyar. Üstel veriler, eğimi $\log b$ olan bir doğru üzerinde yer alır. Bu yüzden eğimi $m > 0$ olan bir doğru için $T = \frac{\log 2}{m}$ olur.
