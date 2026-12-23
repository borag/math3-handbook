---
title: "Preissmann teoremi"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/07-chad-preissmann.md
source_hash: "a71cadc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simidin grubu $\mathbb{Z}^2$'dir ve düz bir metriği vardır. Grubu $\mathbb{Z}^2$ olan ya da onu içeren daha büyük bir grup olan kompakt bir manifoldun $K < 0$ olan bir metriği olabilir mi?

::: theorem thm:chad-preissmann (Preissmann)
$M$, $K < 0$ olan kompakt ve bağlantılı bir manifold olsun. O zaman $\pi_1(M)$'nin birden çok elemanı olan her değişmeli alt grubu sonsuz devirlidir.
:::

Bu, **Preissmann teoremi**dir (Preissmann's theorem). *Plan:* $\alpha$ ile değişmeli olan bir $\beta$ elemanı $\alpha$'nın eksenini korur. Yalnız bir eksen vardır, dolayısıyla grubun tamamı aynı doğru üzerinde etki eder.

::: proof
$H$ evrensel örtü olsun ve $\Gamma \cong \pi_1(M)$ güverte dönüşümleri grubu olsun. $A \subseteq \Gamma$ değişmeli olsun ve $\alpha \in A$, $\alpha \ne \mathrm{id}$ olsun. @prop:chad-axis, 3 gereğince $\alpha$'nın, $\alpha(c(t)) = c(t + \ell)$ ve $\ell > 0$ olan bir $c$ ekseni vardır. @cor:chad-one-axis gereğince bu biricik eksendir.

*Grup ekseni korur.* $\beta \in A$ olsun. O zaman $\alpha(\beta(c(t))) = \beta(\alpha(c(t))) = \beta(c(t + \ell))$'dir. Demek ki $\beta \circ c$ de $\alpha$'nın bir eksenidir ve $\beta(c(\mathbb{R})) = c(\mathbb{R})$'dir. Dolayısıyla bir $b$ sayısıyla $\beta(c(t)) = c(\pm t + b)$'dir. $-$ işaretiyle $c(\frac{b}{2})$ noktası sabit kalır ve o zaman, işareti $+$ olan $\beta = \mathrm{id}$'dir. Demek ki $\beta(c(t)) = c(t + b(\beta))$'dır.

*Grup devirlidir.* $b \colon A \to \mathbb{R}$ dönüşümü bir homomorfizmadır. Birebirdir, çünkü $b(\beta) = 0$ sabit noktalar verir. $c(0)$ noktasının, bütün $\beta \ne \mathrm{id}$ altındaki görüntülerinden ayrık olan bir $\varepsilon > 0$ yarıçaplı bir yuvarı vardır. Dolayısıyla bu $\beta$'lar için $|b(\beta)| \ge \varepsilon$'dur. $\mathbb{R}$'nin bu özelliği taşıyan ve $0$ olmayan bir alt grubunu en küçük pozitif elemanı üretir. Demek ki $A \cong \mathbb{Z}$'dir.
:::

@fig:chad-preissmann değişmeli olmayan iki eleman gösterir.

::: figure fig:chad-preissmann {fig=g8-chad-preissmann width=0.62}
Cinsi $2$ olan yüzey için $\mathbb{H}^2$'nin iki $a$ ve $b$ güverte dönüşümü. $a$'nın ekseni $c$, $bab^{-1}$'in ekseni $b(c)$'dir. $b$ dönüşümü $c$'nin $y$ noktasını $b(c)$'nin $by$ noktasına götürür. $a$ ve $b$ değişmeli olsaydı iki doğru da $a$'nın ekseni olurdu. $c$ ve $b(c)$ doğruları farklıdır, dolayısıyla $ab \ne ba$'dır.
:::

::: corollary cor:chad-products (Simitler ve çarpımlar)
Şu manifoldların $K < 0$ olan bir metriği yoktur:

1. $n \ge 2$ için $T^n$ simidi;
2. boyutları en az $1$ olan kompakt ve bağlantılı manifoldların her $A \times B$ çarpımı.
:::

::: proof
1 için, $\pi_1(T^n) \cong \mathbb{Z}^n$ (@cor:fgrp-torus, @prop:fgrp-product) değişmelidir ve devirli değildir.

2 için, $A \times B$'nin $K < 0$ olan bir metriği olduğunu varsayalım. $\tilde{A} \times \tilde{B}$ evrensel örtüsü $\mathbb{R}^m$'ye difeomorftur, dolayısıyla büzülebilirdir. $\pi_1(A)$'nın aşikâr olmadığını gösteriyoruz. Aksi hâlde $\tilde{A} = A$, boyutu $k \ge 1$ olan kompakt bir manifolddur. $q \in \tilde{B}$ için, $x \mapsto (x, q)$ ile izdüşümün $A \to A \times \tilde{B} \to A$ bileşkesi birim dönüşümdür. Demek ki $H_k(A; \mathbb{Z}/2)$'nin birim dönüşümü $H_k(\mathbb{R}^m; \mathbb{Z}/2) = 0$ üzerinden geçer. Ama @thm:pdual-top-homology gereğince $H_k(A; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir; bu bir çelişkidir. Aynı biçimde $\pi_1(B)$ aşikâr değildir.

Şimdi $\alpha \in \pi_1(A)$ ve $\beta \in \pi_1(B)$, $1$'den farklı olsun. $\pi_1(A \times B) = \pi_1(A) \times \pi_1(B)$'de (@prop:fgrp-product) değişmelidirler. @cor:chad-torsion-free gereğince mertebeleri sonsuzdur, dolayısıyla bir $\mathbb{Z}^2$ grubu üretirler. Bu grup değişmelidir ve devirli değildir; bu, @thm:chad-preissmann ile çelişir.
:::

::: example ex:chad-genus-two-product (Pozitif olmayan, negatif demek değildir)
$\Sigma$, cinsi $2$ olan ve $K = -1$ olan bir metriği bulunan kapalı yönlendirilmiş bir yüzey olsun. $\Sigma \times \Sigma$ üzerindeki çarpım metriği için $K \le 0$'dır (@exr:chad-product). Grup $\mathbb{Z}^2$'yi içerir, dolayısıyla bu manifold üzerindeki hiçbir metrik için $K < 0$ değildir. Aynısı, düz bir metriği olan bir Klein şişesi için de geçerlidir: @ex:chad-flat-manifolds içindeki $\alpha^2$ ve $\beta$ elemanları $\mathbb{Z}^2$'yi üretir.
:::

::: pitfall pit:chad-compact (Manifold kompakt olmalıdır)
$\mathbb{R} \times T^2$ üzerindeki $dr^2 + e^{2r}(dx^2 + dy^2)$ metriği tamdır ve onun için $K = -1$'dir. Grubu $\mathbb{Z}^2$'dir. Evrensel örtü $\mathbb{H}^3$'tür ve güverte dönüşümleri yarı uzayın $(x, y) \mapsto (x + k, y + l)$ ötelemeleridir. @ex:chad-plane-isometries içindeki $z \mapsto z + 1$ gibi, eksenleri yoktur.
:::

::: check chk:chad-preissmann
1. $K < 0$ olan, $n \ge 2$ boyutlu kompakt bir $M$'nin $\pi_1$'i neden değişmeli değildir? @exr:chad-centre-trivial alıştırmasını kullanın.
2. Düz simit için ispatın hangi adımları bozulur?
3. $S^1 \times S^2$'nin $K < 0$ olan bir metriği var mıdır? İki neden verin.
:::
