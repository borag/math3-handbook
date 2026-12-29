---
title: Kutuplardan büyüme
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/01-melh-opening.md
source_hash: "8cb92b9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Nedenini soran bir tablo

$x > 0$ için $D(x) = \sum_{n \ge 1} d(n) e^{-nx}$ yazarız. $d(n) \le n$ olduğundan seri yakınsar. Tablo $D(x)$'i şu yaklaşımlarla karşılaştırır:
$$ A_1(x) = \frac{\gamma - \ln x}{x} , \qquad A_2(x) = A_1(x) + \frac14 , \qquad A_3(x) = A_2(x) - \frac{x}{144} . $$ {#eq:melh-three-terms}

| $x$ | $D(x)$ | $A_1(x)$ | $A_2(x)$ | $A_3(x)$ |
| --- | --- | --- | --- | --- |
| $1$ | $0.8202595$ | $0.5772157$ | $0.8272157$ | $0.8202712$ |
| $0.1$ | $29.0473131229$ | $28.7980075790$ | $29.0480075790$ | $29.0473131345$ |
| $0.01$ | $518.488515645$ | $518.238585089$ | $518.488585089$ | $518.488515645$ |

$x = 0.1$ için $D$'nin ve $A_3$'ün ilk dokuz basamağı aynıdır. $x = 0.01$ için $D - A_3$ farkı $-1.2 \cdot 10^{-11}$'dir.

İlk terim tahmin edilebilir. Simetri gereğince $D(x)$, $(k, m)$ kafes noktalarını $e^{-kmx}$ ağırlığıyla sayar ve $k$ üzerinden bir toplam $D(x) = \sum_{m \ge 1} \frac{1}{e^{mx} - 1}$ verir. Küçük $mx$ için bir terim yaklaşık $\frac{1}{mx}$'tir ve $mx > 1$ olan terimler küçüktür. Demek ki $D(x)$ yaklaşık $\frac1x \sum_{m \le 1/x} \frac1m$'dir, bu da yaklaşık $\frac1x \ln \frac1x$'tir. Ama $\gamma$, $\frac14$ ve $-\frac{1}{144}$ sayıları böyle bir tahminden çıkmaz.

## Toplamdan çarpıma

$\operatorname{Re} s > 0$ için Euler integralini $\int_0^\infty e^{-nx} x^{s-1} \, dx = n^{-s} \Gamma(s)$ biçiminde kullanırız. Onu $d(n)$ ile çarpar ve $n$ üzerinden toplarız. $\operatorname{Re} s > 1$ için modüllerin integrallerinin toplamı $\sum d(n) n^{-\operatorname{Re} s} \Gamma(\operatorname{Re} s) < \infty$'dur, dolayısıyla toplam ile integralin sırasını değiştirebiliriz (@thm:fub-tonelli, @thm:fub-fubini). $\sum d(n) n^{-s} = \zeta(s)^2$ olduğundan
$$ \int_0^\infty D(x) \, x^{s-1} \, dx = \Gamma(s) \, \zeta(s)^2 \qquad (\operatorname{Re} s > 1) . $$ {#eq:melh-divisor-transform}
Sol tarafın yalnızca $\operatorname{Re} s > 1$ için bir anlamı vardır, ama sağ taraf düzlemde meromorftur. Sağdan başlayarak ilk kutupları $1$, $0$ ve $-1$'dedir. $\Gamma(s) \zeta(s)^2 x^{-s}$'nin buralardaki rezidülerini hesaplayalım.

*Kutup:* $s = 1$. $w = s - 1$ olsun. $\Gamma(1 + w) = 1 - \gamma w + O(w^2)$ ve $x^{-s} = \frac1x (1 - w \ln x + O(w^2))$'dir. @eq:gz-zeta-minus-pole içinde $s = 1$'deki değer $\sum_n \big( \frac1n - \ln \frac{n+1}{n} \big) = \gamma$'dır, dolayısıyla $\zeta(1 + w) = \frac1w + \gamma + O(w)$'dur. Bu yüzden
$$ \Gamma(s) \zeta(s)^2 x^{-s} = \frac1x \Big( \frac{1}{w^2} + \frac{2\gamma}{w} + O(1) \Big) \big( 1 - (\gamma + \ln x) w + O(w^2) \big) , $$
ve rezidü $\frac1x (2\gamma - \gamma - \ln x) = \frac{\gamma - \ln x}{x}$'tir.

*Kutup:* $s = 0$ ve $s = -1$. Burada $\Gamma$'nın rezidüleri $1$ ve $-1$'dir (@prop:gz-gamma-residues), ayrıca $\zeta(0) = -\frac12$ ve $\zeta(-1) = -\frac{1}{12}$'dir (@prop:gz-zeta-bernoulli). Rezidüler $\frac14$ ve $-\frac{x}{144}$'tür.

Bunlar @eq:melh-three-terms içindeki üç terimdir. $s = -2$'de fonksiyonun kutbu yoktur, çünkü $\zeta(-2) = 0$'dır. $s = -3$'te rezidü $-\frac16 \cdot \frac{1}{120^2} \, x^3 = -\frac{x^3}{86400}$'dür. $x = 0.1$ için bu $-1.1574 \cdot 10^{-8}$'dir ve tablodakinden daha çok basamakla $D - A_3 = -1.1575 \cdot 10^{-8}$'dir. Demek ki rezidü hatayı da açıklar.

Rezidülerin toplamı neden $D(x)$'i verir? Bromwich integralinin Laplace dönüşümü için yaptığı gibi, @eq:melh-divisor-transform eşitliğinin sağ tarafından $D$'ye geri dönen bir formüle ihtiyacımız vardır. O zaman integral doğrusunu kutupların üzerinden kaydırabiliriz. Ayrıca bir $\frac{\ln x}{x}$ teriminin $1$'deki çift katlı bir kutba ait olduğunu önceden bilmek isteriz. Sonraki üç kısım bunu genel bir fonksiyon için yapar.

::: check chk:melh-opening
1. $\Gamma(s) \zeta(s)^2$'nin $s = -5$'teki kutbu hangi terimi verir? $\zeta(-5) = -\frac{1}{252}$ değerini kullanın.
2. $d(n)$'nin yerine $1$ koyun. Hangi $D$ fonksiyonunu elde edersiniz ve bunun 0'daki açılımının ilk üç terimi nedir? $\Gamma(s) \zeta(s) x^{-s}$'nin rezidüleriyle karşılaştırın.
:::
