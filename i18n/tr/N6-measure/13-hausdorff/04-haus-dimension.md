---
title: Hausdorff boyutu
source: content/N6-measure/13-hausdorff/04-haus-dimension.md
source_hash: "0a1fe2ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cantor kümesi için, $C_k$ ile yapılan örtü $\delta = 3^{-k}$ olmak üzere $\mathcal{H}^s_\delta(C) \le (2 \cdot 3^{-s})^k$ verir. @fig:haus-jump bu sınırları $s$'ye karşı çizer. $k$ büyüdükçe bu sınırlar, $\log 2/\log 3$'ün solunda sonsuza yükselir, sağında ise $0$'a düşer. Sonraki teorem her kümenin böyle davrandığını gösterir.

::: figure fig:haus-jump {fig=n6-haus-jump width=0.8}
$s \in [0, 1]$ için $\mathcal{H}^s(C)$'nin $(2 \cdot 3^{-s})^k$ sınırları, $k = 1, 2, 4, 8, 16$ için, $3$ yüksekliğinde kesilmiş olarak. Hepsi $s_0 = \log 2/\log 3 \approx 0.6309$ olmak üzere $(s_0, 1)$ noktasından geçer (kesikli çizgi).
:::

::: theorem thm:haus-jump (Sıçrama)
$E \subseteq X$ ve $0 \le s < t$ olsun. $\mathcal{H}^s(E) < \infty$ ise $\mathcal{H}^t(E) = 0$ olur. Yani $\mathcal{H}^t(E) > 0$ ise $\mathcal{H}^s(E) = \infty$ olur.
:::

::: proof
$E$'nin bir δ-örtüsü $\{U_j\}$ için $\sum_j (\operatorname{diam} U_j)^t \le \delta^{t - s} \sum_j (\operatorname{diam} U_j)^s$ olur. Böylece $\mathcal{H}^t_\delta(E) \le \delta^{t - s} \mathcal{H}^s_\delta(E) \le \delta^{t - s} \mathcal{H}^s(E)$ elde edilir ve bu, $\delta$ ile birlikte $0$'a yakınsar.
:::

Demek ki $s \mapsto \mathcal{H}^s(E)$ bir noktaya kadar $\infty$, ondan sonra $0$'dır. $(0, \infty)$ içinde bir değeri ancak o noktada alabilir.

::: definition def:haus-dimension (Hausdorff boyutu)
$E \subseteq X$ kümesinin **Hausdorff boyutu** (Hausdorff dimension) şudur:
$$ \dim_H E = \sup\{ s \ge 0 : \mathcal{H}^s(E) = \infty \} = \inf\{ s \ge 0 : \mathcal{H}^s(E) = 0 \} , $$
Burada $\sup \varnothing = 0$ ve $\inf \varnothing = \infty$ alınır.
:::

İki formül @thm:haus-jump gereğince aynı değeri verir. $s = \dim_H E$ noktasında $\mathcal{H}^s(E)$ değeri $0$, $\infty$ ya da bunların arasında bir sayı olabilir. $0 < \mathcal{H}^s(E) < \infty$ ise $\dim_H E = s$ olur.

::: proposition prop:haus-countable-stability
$A, E, E_1, E_2, \dots \subseteq X$ olsun.

1. $A \subseteq E$ ise $\dim_H A \le \dim_H E$ olur.
2. $\dim_H \bigcup_i E_i = \sup_i \dim_H E_i$ olur.
3. Sayılabilir bir kümenin Hausdorff boyutu $0$'dır.
4. $f : E \to Y$ dönüşümü $L$ sabitiyle Lipschitz ise $\dim_H f(E) \le \dim_H E$ olur.
:::

::: proof
(1) $\mathcal{H}^s$ monotondur. (2) $\ge$ eşitsizliği (1)'den çıkar. $s > \sup_i \dim_H E_i$ ise her $i$ için $\mathcal{H}^s(E_i) = 0$ olur, dolayısıyla $\mathcal{H}^s(\bigcup_i E_i) \le \sum_i \mathcal{H}^s(E_i) = 0$ bulunur. (3) Bir noktanın $\mathcal{H}^0$ değeri $1$'dir, yani boyutu $0$'dır; (2)'yi kullanın. (4) $s > \dim_H E$ ise @prop:haus-lipschitz gereğince $\mathcal{H}^s(f(E)) \le L^s \mathcal{H}^s(E) = 0$ olur.
:::

::: example ex:haus-dimension-examples
1. $\mathbb{R}^n$ içinde her $E$ için $\dim_H E \le n$ olur. Gerçekten de $\mathbb{R}^n$, sayılabilir çoklukta birim küpün birleşimidir ve her biri için $\mathcal{H}^n = \kappa_n < \infty$ olur (@prop:haus-lebesgue-line), dolayısıyla $t > n$ için $\mathcal{H}^t(\mathbb{R}^n) = 0$ olur. Boş olmayan bir açık küme, $\mathcal{H}^n(Q') = \kappa_n m_n(Q') > 0$ olan bir $Q'$ küpünü içerir, bu yüzden boyutu $n$'dir.
2. $\gamma : [a, b] \to \mathbb{R}^n$ sürekli türevli ve sabit olmayan bir fonksiyon olsun. Ortalama değer eşitsizliği gereğince $\gamma$ Lipschitz'tir, bu yüzden $\dim_H \gamma([a, b]) \le 1$ olur. $t \mapsto \gamma(t) \cdot v$ sabit olmayacak şekilde bir $v$ birim vektörü alın. $p(x) = x \cdot v$ dönüşümü $L = 1$ ile Lipschitz'tir ve $p(\gamma([a, b]))$ pozitif uzunlukta bir aralıktır. Böylece $0 < m(p(\gamma([a,b]))) \le \mathcal{H}^1(\gamma([a, b]))$ olur ve eğrinin boyutu $1$'dir.
3. $\mathbb{Q}$, $\mathbb{Q}^n$ ve cebirsel sayılar sayılabilirdir, bu yüzden boyutları $0$'dır.
:::

::: check chk:haus-dimension
1. $\mathcal{H}^1(E) = 5$ ise $\mathcal{H}^{1/2}(E)$, $\mathcal{H}^2(E)$ ve $\dim_H E$ nedir?
2. $\mathbb{R}^2$ içinde $\dim_H \big( ([0, 1] \times \{0\}) \cup \mathbb{Q}^2 \big)$ değerini bulun.
3. Birim karenin boyutunu düşüren bir Lipschitz dönüşümü verin.
:::
