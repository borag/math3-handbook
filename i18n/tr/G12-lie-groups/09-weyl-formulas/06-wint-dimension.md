---
title: "Weyl boyut formülü"
source: content/G12-lie-groups/09-weyl-formulas/06-wint-dimension.md
source_hash: "3e6a3452"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V(\lambda)$'nın boyutu $\chi_\lambda(e)$'dir. Ama $e$'de karakter formülündeki oran $\frac00$'dır. Bu nedenle $e$'ye düzenli elemanlardan oluşan bir eğri boyunca gideriz.

::: corollary cor:wint-dimension (Weyl boyut formülü) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
$\lambda \in X^*(T)$ baskın olsun. $i\mathfrak{t}^*$ üzerinde $W$'nin koruduğu her iç çarpım için
$$ d_{V(\lambda)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho)(\alpha^\vee)}{\rho(\alpha^\vee)} . $$ {#eq:wint-dimension}
:::

::: proof
İki çarpım aynıdır, çünkü her $\mu \in i\mathfrak{t}^*$ için $\mu(\alpha^\vee) = 2(\mu, \alpha)/(\alpha, \alpha)$'dır. ($s_\alpha\mu = \mu - \mu(\alpha^\vee)\alpha$ olduğundan ve $s_\alpha$ iç çarpımı koruduğundan iki taraf aynı yansımayı verir.) $\nu \in i\mathfrak{t}^*$ için $H_\nu \in i\mathfrak{t}$, her $\mu$ için $\mu(H_\nu) = (\mu, \nu)$ olan eleman olsun.

*Bir simetri.* Gerçek $s$ ve $\nu, \nu' \in \rho + X^*(T)$ için
$$ A_\nu(isH_{\nu'}) = \sum_{w \in W} \det(w)\, e^{is(w\nu, \nu')} = \sum_{w \in W} \det(w)\, e^{is(w\nu', \nu)} = A_{\nu'}(isH_\nu) . $$ {#eq:wint-swap}
Ortadaki adım için $(w\nu, \nu') = (\nu, w^{-1}\nu')$ eşitliğini kullanın ve $w^{-1}$ yerine $w$ yazın.

*Limit.* $e$'ye $s \mapsto \exp(isH_\rho)$ tek parametreli grubu boyunca gideriz. $\nu = \lambda + \rho$ ve $\nu' = \rho$ için @eq:wint-swap gereğince ve @eq:wint-a-rho gereğince
$$ A_{\lambda + \rho}(isH_\rho) = A_\rho(isH_{\lambda + \rho}) = \prod_{\alpha \in \Phi^+} \big( e^{is(\lambda + \rho, \alpha)/2} - e^{-is(\lambda + \rho, \alpha)/2} \big) = \prod_{\alpha \in \Phi^+} 2i\sin\frac{s(\lambda + \rho, \alpha)}{2} . $$
$\lambda = 0$ için bu $A_\rho(isH_\rho)$'dur. $(\rho, \alpha)$ sayıları pozitiftir, dolayısıyla küçük $s > 0$ için $A_\rho(isH_\rho)$'nun hiçbir çarpanı $0$ değildir. Bu nedenle
$$ \chi_\lambda(\exp(isH_\rho)) = \prod_{\alpha \in \Phi^+} \frac{\sin(s(\lambda + \rho, \alpha)/2)}{\sin(s(\rho, \alpha)/2)} . $$ {#eq:wint-principal}
$s \to 0$ için sol taraf $\chi_\lambda(e) = d_{V(\lambda)}$'ya, her çarpan $(\lambda + \rho, \alpha)/(\rho, \alpha)$'ya yakınsar.
:::

::: example ex:wint-dimensions (Dört grup)
*$SU(3)$.* Pozitif kökler $\alpha_1$, $\alpha_2$ ve $\alpha_1 + \alpha_2$'dir ve sonuncunun eş kökü $\alpha_1^\vee + \alpha_2^\vee$'dir. Demek ki
$$ \dim V(a, b) = \tfrac12(a + 1)(b + 1)(a + b + 2) . $$ {#eq:wint-su3-dimension}

| Boyut | $1$ | $3$ | $6$ | $8$ | $10$ | $15$ | $21$ | $24$ | $27$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(a, b)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(1,1)$ | $(3,0)$ | $(2,1)$, $(4,0)$ | $(5,0)$ | $(3,1)$ | $(2,2)$ |

$(a, b)$ ile birlikte $(b, a)$'nın da boyutu tablodaki boyuttur. Demek ki boyutu $15$ olan dört temsil vardır.

*$U(n)$.* $\alpha = \theta_j - \theta_k$ için $\rho(\alpha^\vee) = k - j$'dir, dolayısıyla
$$ d_{V(\lambda)} = \prod_{j < k} \frac{\lambda_j - \lambda_k + k - j}{k - j} . $$ {#eq:wint-un-dimension}

*$Sp(2)$.* Pozitif kökler $\theta_1 \pm \theta_2$, $2\theta_1$ ve $2\theta_2$'dir. Demek ki $\rho = 2\theta_1 + \theta_2$'dir ve $\lambda_1 \ge \lambda_2 \ge 0$ olan $\lambda = \lambda_1\theta_1 + \lambda_2\theta_2$ için boyut $\frac16(\lambda_1 - \lambda_2 + 1)(\lambda_1 + \lambda_2 + 3)(\lambda_1 + 2)(\lambda_2 + 1)$'dir. En küçük boyutlar $1$, $4$, $5$, $10$, $14$, $16$ ve $20$'dir.

*$G_2$.* $G$, kök sistemi $G_2$ olan bir kompakt bağlantılı grup, $\alpha_1$ de tabanın kısa kökü olsun. Burada $\mathbb{Z}\Phi = P$'dir, dolayısıyla her $(a, b) = a\omega_1 + b\omega_2$ için bir temsil vardır. Boyutlar $1$, $7$, $14$, $27$, $64$, $77$ ve $77$ ile başlar (@fig:wint-g2).
:::

::: figure fig:wint-g2 {fig=g12-wint-g2 width=0.8}
$G_2$'nin baskın ağırlıkları, temsillerin boyutlarıyla. Gölgeli koni kapalı odadır. Açısı $30^\circ$'dir. Oklar tabanın iki köküdür.
:::

## Aynı formülün iki ispatı

A9'da karakter formülü (@thm:wchf-character-formula) ve boyut formülü (@thm:wchf-dimension) yarı basit bir karmaşık Lie cebiri için vardır.

A9'daki ispat cebirdir. $L(\lambda)$'nın karakterini, sonsuz boyutlu olan Verma modüllerinin karakterlerinin bir bileşimi olarak yazar. Katsayıları Casimir elemanı ve $W$ altındaki simetri belirler. İspat ne grup, ne integral, ne de topoloji gerektirir. Ayrıca her baskın $\lambda \in P$ için $L(\lambda)$'yı kurar.

Buradaki ispat kompakt bir grup üzerinde analizdir. Haar ölçüsünü, $q$ dönüşümünün derecesini ve, $V(\lambda)$'nın varlığı için, Peter-Weyl teoremini gerektirir. Buna karşılık ana adım tek satırdır: tam sayıların karelerinin bir toplamı $1$'dir. Sonuç, $U(n)$ gibi merkezinin boyutu pozitif olan grupları da kapsar. Hangi ağırlıkların gruba ait olduğunu da söyler. Ama $V(\lambda)$'yı kurmaz.

İki ispat da $A_\rho$ alterne toplamını bir çarpıma dönüştüren payda özdeşliğini kullanır. Yarı basit bir $G$ için sonuçlar uyuşur, çünkü $V(\lambda)$'nın türevi $L(\lambda)$'dır.

::: check chk:wint-dimension
1. $\rho \in X^*(T)$ ise, $N = |\Phi^+|$ olmak üzere $d_{V(\rho)} = 2^N$ olduğunu gösterin.
2. $U(3)$ için $V(2, 1, 0)$ ve $V(5, 4, 3)$'ün boyutlarını bulun.
3. @eq:wint-principal eşitliğini $SU(2)$ için kullanın. Hangi formülü elde edersiniz?
:::
