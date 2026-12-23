---
title: "Bir daha hiç buluşmayan jeodezikler"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/01-chad-opening.md
source_hash: "8625533f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$, bütün kesit eğrilikleri en çok $0$ olan tam bir manifold olsun. Bunun için $K \le 0$ yazarız. $n = 1$ için kesit eğriliği yoktur ve koşul boştur.

## Eğrilik ne verir?

$w, v \in T_pM$ olsun ve $J$, $\gamma(t) = \exp_p(tv)$ boyunca $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı olsun. @prop:jac-nonpositive gereğince $|J|$ fonksiyonu dışbükeydir ve $|J(t)| \ge t|w|$'dir. Eşlenik nokta yoktur ve @eq:jac-expanding gereğince
$$ |d(\exp_p)_v(w)| \ge |w| \qquad \text{şu vektörlerin her biri için: } v, w \in T_pM . $$ {#eq:chad-expand}
Düzlemde eşitlik vardır. Demek ki $p$'den çıkan komşu jeodezikler en az düzlemdeki kadar hızlı ayrılır. Eğrilik onları hiçbir zaman yeniden bir araya getirmez.

## Jeodezikler neden yine de buluşabilir?

$\mathbb{R}^2/\mathbb{Z}^2$ düz simidi üzerinde $K = 0$'dır. $p = (0, 0)$'dan çıkan $t \mapsto (t, 0)$ ve $t \mapsto (0, t)$ jeodezikleri dik açıyla ayrılır ve $1$ anında yine $p$'de buluşur. Onları eğrilik bükmemiştir. Buluşmalarının nedeni, düzlemin $(1, 0)$ ve $(0, 1)$ noktalarının simidin aynı noktası olmasıdır.

$x^2 + y^2 - z^2 = 1$ hiperboloidi daha basittir. Onun için $K < 0$'dır. $z = 0$ bel çemberinin iki yarısı $(1, 0, 0)$'dan çıkan jeodeziklerdir ve $(-1, 0, 0)$'da buluşurlar. Birlikte yüzeyin çevresini bir kez dolaşırlar ve yüzeyde, uçlar sabitken bir yarıyı öbürüne götüren hiçbir homotopi yoktur.

İki durumda da jeodezikler $M$'de buluşur, ama evrensel örtüye yükseltmeleri buluşmaz. $T_pM$ teğet uzayı, $\exp_p v = \exp_p w$ olsa bile $v \ne w$ vektörlerini ayrı tutar. Bir sonraki kısım, doğru metrikle $T_pM$'nin evrensel örtünün *kendisi* olduğunu gösterir.

::: check chk:chad-opening
1. $M$, $K \le 0$ ile tam olsun. $\exp_p(v)$ noktası $t \mapsto \exp_p(tv)$ boyunca $p$'ye eşlenik olabilir mi?
2. $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $(0, 0)$'dan çıkan ve ilk kez $(\frac{1}{2}, \frac{1}{2})$'de buluşan iki jeodezik bulun.
3. $\mathbb{R}^3$'teki dönel simidin $K > 0$ olan noktaları ve $K < 0$ olan noktaları vardır. Bu kısmın hangi parçası onun için geçersizdir?
:::
