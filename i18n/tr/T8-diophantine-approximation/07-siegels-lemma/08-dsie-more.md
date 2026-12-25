---
title: Daha yüksek derece ve daha çok değişken
source: content/T8-diophantine-approximation/07-siegels-lemma/08-dsie-more.md
source_hash: "5acb6b8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Thue'nun üssü, $y$'ye göre derecesi $1$ olan polinomlardan gelir. Bu kısımdaki sayımlar başka polinomların ne verebileceğini gösterir. Bunlar ispat değildir, çünkü zor adımı, yani sıfır olmayan değeri dışarıda bırakırlar.

## İkinci değişkende daha yüksek derece

*Siegel.* $y$'ye göre $s$ derecesine izin verin. Polinomun yaklaşık $(s + 1)k$ katsayısı vardır ve $P(x, \alpha)$'nın $m$ mertebeli bir sıfırı bunların $nm$ tanesine mal olur. Demek ki $k$, $\frac{nm}{s+1}$ sayısına yakındır. Bir değerin paydası $q_1^kq_2^s$ olur. $q_2$, $q_1^m$'ye yakınken bu $q_1^{k+sm}$ olur ve değer yaklaşık $q_1^{-\tau m}$ kadardır. Demek ki şu gerekir:
$$ \tau > \frac n{s+1} + s . $$ {#eq:dsie-siegel-count}

*Dyson ve Gelfond.* Şimdi $P(x, \alpha)$'nın bir sıfırını değil, büyük bir indeks isteyin. $P$'nin dereceleri en çok $d_1$ ve $d_2$ olsun; $q_1^{d_1}$ de $q_2^{d_2}$'ye yakın olsun. @sec:dsie-index gereğince, $(\alpha, \alpha)$'da en az $t \leq 1$ olan bir indeks, $n$ koordinatın her biri için katsayıların $\frac{t^2}2$ kadarlık parçasına mal olur. Demek ki şu koşulu sağlayan her $t$ elde edilebilir:
$$ n\,\frac{t^2}2 < 1 . $$ {#eq:dsie-dyson-count}
$\frac i{d_1} + \frac j{d_2} \geq t$ olan bir Taylor terimi en çok yaklaşık $q_1^{-\tau i}q_2^{-\tau j} \leq q_1^{-\tau td_1}$ kadardır. Payda $q_1^{d_1}q_2^{d_2}$'dir ve $q_1^{2d_1}$'e yakındır. Demek ki $\tau t > 2$ gerekir ve $\sqrt{2/n}$'ye yakın $t$ için bu, $\tau > \sqrt{2n}$ demektir.

::: theorem thm:dsie-dyson (Dyson, Gelfond) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
$\alpha$, derecesi $n \geq 2$ olan gerçek bir cebirsel sayı ve $\tau > \sqrt{2n}$ olsun. O zaman yalnızca sonlu sayıda kesir $\lvert\alpha - p/q\rvert < q^{-\tau}$ eşitsizliğini sağlar.
:::

Bu teoreme **Dyson teoremi** (Dyson's theorem) denir [@dyson1947; @gelfond1960]. Onu ispatlamıyoruz, çünkü Bölüm 8'deki Roth teoremi onu içerir.

## Daha çok değişken

İki değişkenle sayım, $n \geq 3$ için $2$'yi veremez: $\frac{t^2}2$ alanı daha büyük bir $t$'ye izin vermez. Bu yüzden $m$ değişken, $m$ iyi kesir ve bütün $q_i^{d_i}$ sayıları yaklaşık aynı büyüklükte olacak şekilde $d_i$ dereceleri alın. $V_m(t)$, $[0, 1]^m$ küpünün $x_1 + \dots + x_m \leq t$ olan parçasının hacmi olsun. İki koşul şu hâle gelir:
$$ n\,V_m(t) < 1, \qquad \tau t > m . $$ {#eq:dsie-many}
$n$ çarpanı olmasaydı $t$'yi $\frac m2$'ye yakın alabilir ve $\tau > 2$ elde edebilirdik. Şimdi, çok boyutlu bir küpün hacmi ortasının yakınında bulunur. $x$ küpün rastgele bir noktasıysa, koordinatlarının toplamının beklenen değeri $\frac m2$ ve varyansı $\frac m{12}$ olur. Chebyshev eşitsizliği gereğince
$$ V_m\bigl(\tfrac m2 - \eta m\bigr) \leq \frac{m/12}{\eta^2m^2} = \frac1{12\eta^2m} . $$ {#eq:dsie-chebyshev}
Sabit tutulan her $\eta > 0$ için bu $0$'a gider. Demek ki büyük $m$ için, $n$ ne olursa olsun $t = (\frac12 - \eta)m$ alabiliriz ve @eq:dsie-many koşulu $\tau > 1/(\frac12 - \eta)$ olmasını ister. Bu, $2$'ye istediğimiz kadar yakındır. @fig:dsie-slice kareden küpe giden ilk adımı gösteriyor.

::: figure fig:dsie-slice {fig=t8-dsie-slice width=0.9}
Karenin ve küpün, koordinatların ortalamasının $\frac12$'den en çok $\frac1{20}$ kadar farklı olduğu parçası. Karede bu parçanın alanı $0.19$, küpte hacmi $0.223$ olur. $20$ boyutu için bu değer $0.56$'dır.
:::

$n = 3$ için sayım $2.449$, $2.357$ ve $2.296$ üslerini sırasıyla $m = 2$, $3$ ve $4$ için verir; $m = 20$ için ise üs hâlâ $2.119$'dur. Çok sayıda değişkenin bedeli 3. adımdır. $m$ değişkenli bir polinom $(p_1/q_1, \dots, p_m/q_m)$ noktasında yüksek bir mertebeden sıfır olabilir ve @sec:dsie-wronskian kısmındaki determinant bunu dışlamaya yetmez. Bunu Bölüm 8'deki Roth lemması yapar.

::: check chk:dsie-more
1. $n = 9$ ve $s = 2$ olsun. @eq:dsie-siegel-count hangi $\tau$ değerlerine izin verir?
2. $0 \leq t \leq 1$ için $V_2(t)$'yi ve $0 \leq t \leq 1$ için $V_3(t)$'yi hesaplayın.
3. $\eta = \frac1{20}$ için hangi $m$ değerleri @eq:dsie-chebyshev eşitsizliğinin sağ tarafını $\frac13$'ten küçük yapar?
:::
