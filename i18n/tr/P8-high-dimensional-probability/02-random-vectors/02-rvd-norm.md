---
title: Bir vektörün uzunluğu
source: content/P8-high-dimensional-probability/02-random-vectors/02-rvd-norm.md
source_hash: "033d4b67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X = (X_1, \ldots, X_n)$ vektörünün koordinatları bağımsız ve $\mathbb{E}[X_i^2] = 1$ olsun. Önceki gibi $\mathbb{E} \lvert X \rvert^2 = n$ olur. Dördüncü momentler sınırlı olduğunda Chebyshev eşitsizliği zaten sınırlı kalınlıkta bir kabuk verir, ama kuyrukları zayıftır. Alt Gauss koordinatlar daha fazlasını verir.

::: theorem thm:rvd-norm (Rastgele bir vektörün uzunluğu) {lean="none: the sub-Gaussian norm is not in Mathlib"}
$X_1, \ldots, X_n$ bağımsız rastgele değişkenler olsun; her $i$ için $\mathbb{E}[X_i^2] = 1$ ve $\lVert X_i \rVert_{\psi_2} \le K$ olsun. O zaman şu geçerlidir:
$$ \big\lVert \lvert X \rvert - \sqrt n \big\rVert_{\psi_2} \le C K^2 . $$ {#eq:rvd-norm}
Her $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \big\lvert \lvert X \rvert - \sqrt n \big\rvert \ge t \big) \le 2 \exp\Big( - \frac{t^2}{25 K^4} \Big) . $$ {#eq:rvd-norm-tail}
:::

Koordinatların aynı dağılıma sahip olması ya da ortalamalarının $0$ olması gerekmez. $\lvert X \rvert^2$ karesi, yalnızca üstel kuyrukları olan bağımsız değişkenlerin bir toplamıdır, bu yüzden Bernstein eşitsizliği iki rejimli bir sınır verir. Ortalamanın yakınında üs, $\lvert X \rvert^2$'nin sapmasına göre kuadratiktir; ortalamadan uzakta ise üs doğrusaldır. Karekök bunu onarır: ortalamadan uzakta, uzunluğun $t$ kadar sapması için karenin $t^2$ mertebesinde sapması gerekir.

::: proof
Önce, $K \ge 1$ olur. @eq:sgv-attained ve $e^x \ge 1 + x$ gereğince $2 \ge \mathbb{E} \exp(X_1^2/K^2) \ge 1 + 1/K^2$.

*Terimler.* $Y_i = X_i^2 - 1$ olsun. Bu değişkenler bağımsızdır ve ortalamaları $0$'dır. @lem:sgv-product gereğince $\lVert X_i^2 \rVert_{\psi_1} = \lVert X_i \rVert_{\psi_2}^2 \le K^2$ olur; $1$ sabitinin normu ise $1/\log 2 < 1.5$ olur, çünkü $e^{1/s} \le 2$ eşitsizliği $s \ge 1/\log 2$ için geçerlidir. Norm için üçgen eşitsizliği (@sec:sgv-psi1) ve $K \ge 1$, $\lVert Y_i \rVert_{\psi_1} \le K^2 + 1.5 \le L$ sonucunu verir; burada $L = \frac52 K^2$.

*Bernstein eşitsizliği.* $u \ge 0$ olsun. @thm:sgv-bernstein ile $\sum Y_i$ için $nu$ noktasında verilen sınırda $V \le n L^2$ ve $M \le L$ olur. Bunu $Y_i$'ler ve $-Y_i$'ler için kullanırız ve şunu elde ederiz:
$$ \mathbb{P}\Big( \Big\lvert \frac{\lvert X \rvert^2}{n} - 1 \Big\rvert \ge u \Big) \le 2 \exp\Big( - n \min\Big( \frac{u^2}{4 L^2} , \frac{u}{2L} \Big) \Big) . $$ {#eq:rvd-square-tail}

*Kareden uzunluğa.* $z \ge 0$ ve $\delta \ge 0$ için $\lvert z - 1 \rvert \ge \delta$ ise $\lvert z^2 - 1 \rvert \ge \max(\delta, \delta^2)$ olur. Gerçekten de $\lvert z^2 - 1 \rvert = \lvert z - 1 \rvert (z + 1)$ olur ve $z + 1$ en az $1$'dir ve en az $\lvert z - 1 \rvert$ kadardır. $z = \lvert X \rvert / \sqrt n$ ve $u = \max(\delta, \delta^2)$ alalım. O zaman $u^2 \ge \delta^2$ ve $u \ge \delta^2$ olur; ayrıca $4L^2 \ge 2L$ olur, çünkü $L \ge 1$. Bu yüzden @eq:rvd-square-tail içindeki minimum en az $\delta^2 / (4L^2)$ olur ve şu elde edilir:
$$ \mathbb{P}\big( \big\lvert \lvert X \rvert - \sqrt n \big\rvert \ge \delta \sqrt n \big) \le 2 \exp\Big( - \frac{n \delta^2}{4 L^2} \Big) = 2 \exp\Big( - \frac{n \delta^2}{25 K^4} \Big) . $$
$\delta = t / \sqrt n$ alındığında bu, @eq:rvd-norm-tail eşitsizliğidir. @thm:sgv-equivalence içinde kuyruklardan norma geçen adım, yani (1)'den (3)'e geçiş, $\sqrt3$ çarpanına mal olur. Bu yüzden @eq:rvd-norm, $C = 5 \sqrt3 < 9$ ile geçerlidir.
:::

Sınırda $n$ yoktur. Gauss durumunda, yani $K = \sqrt{8/3}$ iken, sınırın mertebesi doğrudur ama sayısı doğru değildir: standart sapma $1$'in altındadır, $C K^2$ ise $23$'tür. Bölüm 5, $\mathbb{P}(\lvert g \rvert \ge \mathbb{E} \lvert g \rvert + t) \le e^{-t^2/2}$ eşitsizliğini en iyi üsle ispatlar. @fig:rvd-shell içinde yoğunluklar $n$ ile birlikte sağa kayar ve genişliklerini korur.

::: figure fig:rvd-shell {fig=p8-rvd-shell width=0.9}
Standart bir Gauss vektörü için $\lvert g \rvert$'nin yoğunluğu; boyut $n = 1$, $3$, $10$, $30$ ve $100$. Eksen üzerindeki noktalar $\sqrt n$ noktalarıdır.
:::

Teorem ortalamayı ve varyansı da denetler. @prop:sgv-norm içindeki madde 3 gereğince $Z = \lvert X \rvert - \sqrt n$ değişkeni için $\mathbb{E}[Z^2] \le \lVert Z \rVert_{\psi_2}^2$ olur. Böylece teoremin $C$ sabitiyle şu geçerlidir:
$$ \sqrt n - C K^2 \le \mathbb{E} \lvert X \rvert \le (\mathbb{E} \lvert X \rvert^2)^{1/2} = \sqrt n , \qquad \operatorname{Var} \lvert X \rvert \le \mathbb{E}[Z^2] \le C^2 K^4 . $$ {#eq:rvd-norm-mean}

::: example ex:rvd-sparse (Sınır neden K'ye bağlı olmak zorundadır)
$X_i = 0$ değeri $1 - p$ olasılıkla, $X_i = \pm p^{-1/2}$ değerlerinin her biri $\frac p2$ olasılıkla alınsın. O zaman $\mathbb{E}[X_i^2] = 1$ ve $\lvert X \rvert^2 = N/p$ olur; burada $N$, $0$ olmayan koordinatların sayısıdır. $p = \frac1n$ için uzunluk $(1 - \frac1n)^n$ olasılıkla $0$'dır ve bu olasılık $\frac1e$'ye yakındır. Burada $K$, $n$ ile birlikte büyür: $1 - p + p \, e^{1/(p K^2)} \le 2$ koşulu $K^2 = n / \log(n + 1)$ verir ve @eq:rvd-norm eşitsizliğinin sağ tarafı $\sqrt n$'den büyüktür.
:::

::: check chk:rvd-norm
1. $X$, $\{-1, 1\}^n$ üzerinde düzgün dağılmış olsun. $\lvert X \rvert - \sqrt n$ nedir ve teorem onun hakkında ne söyler?
2. Koordinatlar bağımsız değilse ispatın hangi adımı geçersiz olur?
3. Koordinatlar için $1$ yerine $\mathbb{E}[X_i^2] = \sigma^2$ olsun. Sınır nedir?
:::
