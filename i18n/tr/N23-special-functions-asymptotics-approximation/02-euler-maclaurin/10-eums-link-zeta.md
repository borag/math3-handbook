---
title: "Bağlantı: kritik şerit"
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/10-eums-link-zeta.md
source_hash: "a617e15e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümün formüllerini T3'ün kritik şeritte zeta fonksiyonu için kullandığı yöntemlerle karşılaştırır.

## Kritik şeritte zeta fonksiyonu {#sec:eums-link-strip link=T3}

$\zeta$'nın $0 < \operatorname{Re} s < 1$ olan sıfırları asal sayıların ne kadar düzenli olduğunu belirler. T3'te aynı Euler-Maclaurin formülü @thm:anzf-zeta-em olarak vardır ve @thm:eums-zeta onunla uyuşur. Oradaki @eq:anzf-em-bound sınırı @prop:eums-zeta-error önermesinin sınırıdır. T3 onu, $\operatorname{Re} s = \frac12$ doğrusu üzerinde sıfır bulmak için @alg:anzf-sign-changes içinde kullanır. Algoritma, mutlak değeri $\zeta(\frac12 + it)$'ninkiyle aynı olan gerçek bir fonksiyonu hesaplar ve bu fonksiyonun her işaret değişimi bir sıfırın bulunduğunu ispatlar. Hata sınırı bu ispatın bir parçasıdır, çünkü bir işaret ancak değer sınırdan büyükse kesindir.

İlk sıfırlar $t = 14.134725$, $21.022040$ ve $25.010858$'dedir. @fig:eums-zeta içinde bunlar eğrinin eksene değdiği noktalardır. @exr:eums-zeta-zero alıştırması $\zeta$'yı birincinin yakınında hesaplar.

Bu ne kadar iş ister? @eq:eums-zeta-quotient gereğince $N$ sayısı yaklaşık $|t|/(2\pi)$'den büyük olmalıdır, yoksa düzeltmeler azalmaz. Demek ki $\zeta(\frac12 + it)$'nin bir değeri, bir $C$ sabitiyle, yaklaşık $C |t|$ toplama işlemine mal olur. Bu, $t = 100$ için iyi, $t = 10^{12}$ için kötüdür. T3'te büyük $t$ için daha iyi bir formül vardır. @eq:anzf-riemann-siegel Riemann-Siegel formülünde ana toplamın yalnızca yaklaşık $\sqrt{t/(2\pi)}$ terimi vardır. $t = 1000$ için iki sayı 159 ve 12'dir.

| $t$ yüksekliği | $t/(2\pi)$ | $\sqrt{t/(2\pi)}$ |
| --- | --- | --- |
| $10^2$ | $16$ | $4$ |
| $10^4$ | $1592$ | $40$ |
| $10^{6}$ | $1.6 \cdot 10^{5}$ | $399$ |
| $10^{12}$ | $1.6 \cdot 10^{11}$ | $4 \cdot 10^{5}$ |

T3'te Stirling formülü de gerekir. Yukarıdaki gerçek fonksiyon $\Gamma(\frac14 + \frac{it}{2})$'nin argümanını içerir ve $T$ yüksekliğine kadar olan sıfırların sayısı bu argümanın değişiminden gelir. T3, kendisine gereken biçimi, bir sektörde $O(1/|z|)$ hatasıyla, @thm:anzf-stirling teoreminde ispatlar; @cor:anzf-gamma-size ise @cor:eums-vertical sonucudur. Buradaki @thm:eums-stirling her terim sayısı için açık bir sınır ekler.

::: check chk:eums-link-zeta
1. $t = 5000$ yakınında Riemann-Siegel formülünün ana toplamının kaç terimi vardır ve Euler-Maclaurin formülü için en az hangi $N$ gerekir?
2. @prop:eums-zeta-error önermesindeki sınır, yalnızca basamak sayısı için değil, bir sıfırın bulunduğunun ispatı için de neden önemlidir?
:::
