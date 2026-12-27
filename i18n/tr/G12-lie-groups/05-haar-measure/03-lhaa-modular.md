---
title: "Modüler fonksiyon"
source: content/G12-lie-groups/05-haar-measure/03-lhaa-modular.md
source_hash: "591f891b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g \in G$ olsun. $(hA)g = h(Ag)$ olduğundan $A \mapsto \mu_G(Ag)$ ölçüsü sol değişmezdir. Bu bir sol Haar ölçüsüdür. @thm:lhaa-haar gereğince $\mu_G$'nin pozitif bir katıdır ve çarpan $\mu_G$'nin seçimine bağlı değildir.

::: definition def:lhaa-modular (Modüler fonksiyon)
Bir $G$ Lie grubunun **modüler fonksiyon**u (modular function), bütün $A$ Borel kümeleri için
$$ \mu_G(Ag) = \Delta_G(g) \, \mu_G(A) $$ {#eq:lhaa-modular}
olan $\Delta_G \colon G \to (0, \infty)$ fonksiyonudur. $\Delta_G = 1$ ise, yani $\mu_G$ aynı zamanda bir sağ Haar ölçüsüyse, $G$ grubu bir **unimodüler grup**tur (unimodular group).
:::

::: lean def:lhaa-modular
:::

$A$'nın gösterge fonksiyonu için $1_A(xg^{-1}) = 1_{Ag}(x)$'tir. Demek ki her $f \ge 0$ Borel fonksiyonu için
$$ \int_G f(xg) \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G f(x) \, d\mu_G(x) . $$ {#eq:lhaa-right-translate}

::: proposition prop:lhaa-modular (Modüler fonksiyon ve adjoint temsil) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
$G$ bir Lie grubu olsun.

1. $\Delta_G$ pürüzsüz bir homomorfizmadır ve $\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$'dir.
2. Her $f \ge 0$ Borel fonksiyonu için
$$ \int_G f(x^{-1}) \, d\mu_G(x) = \int_G f(x)\Delta_G(x)^{-1} \, d\mu_G(x) . $$ {#eq:lhaa-inversion}
Bu integral $G$ üzerinde bir sağ Haar ölçüsüdür ve her sağ Haar ölçüsü onun bir katıdır.
3. $K$, $G$'nin kompakt bir alt grubu ise $K$ üzerinde $\Delta_G = 1$'dir.
:::

::: proof
1\. $\omega$, $\omega \ne 0$ olan bir sol değişmez $n$-form ve $\mu_G = |\omega|$ olsun. $R_g$ sol ötelemelerle değişmeli olduğundan $R_g^*\omega$ formu da sol değişmezdir. Demek ki $\omega$'nın bir katıdır ve çarpanı $e$'de hesaplarız. $X_1, \dots, X_n \in \mathfrak{g}$ için
$$ (R_g^*\omega)_e(X_1, \dots, X_n) = \omega_g(dR_gX_1, \dots, dR_gX_n) = \omega_e(\operatorname{Ad}(g^{-1})X_1, \dots, \operatorname{Ad}(g^{-1})X_n) , $$
çünkü $\omega_g = (L_{g^{-1}})^*\omega_e$ ve $\mathfrak{g}$ üzerinde $dL_{g^{-1}}dR_g = \operatorname{Ad}(g^{-1})$'dir. Demek ki $R_g^*\omega = \det\operatorname{Ad}(g^{-1}) \, \omega$'dır. @lem:lhaa-density lemmasının 2. maddesi formülü verir. @thm:gliea-ad gereğince $\operatorname{Ad}$ pürüzsüz bir homomorfizmadır ve determinant $0$ değildir. Demek ki $\Delta_G$ pürüzsüzdür ve değişmeli $(0, \infty)$ grubuna giden bir homomorfizmadır.

2\. $\lambda(A) = \int_A \Delta_G^{-1} \, d\mu_G$ olsun. Bu sağ değişmezdir:
$$ \lambda(Ag) = \int_G 1_A(xg^{-1})\Delta_G(x)^{-1} \, d\mu_G(x) = \Delta_G(g)^{-1} \int_G (1_A\Delta_G^{-1})(xg^{-1}) \, d\mu_G(x) = \lambda(A) . $$
Son adım, $g^{-1}$ için @eq:lhaa-right-translate eşitliğidir. $(Ag)^{-1} = g^{-1}A^{-1}$ olduğundan $\mu'(A) = \mu_G(A^{-1})$ ölçüsü de sağ değişmezdir. Ters alma, sol ve sağ Haar ölçülerini birbirine dönüştürür. Demek ki @thm:lhaa-haar gereğince sağ Haar ölçüleri bir çarpan farkıyla biriciktir ve $\mu' = c\lambda$'dır. $c$'yi bulmak için $\varepsilon > 0$ olsun ve $e$'nin, üzerinde $|\Delta_G^{-1} - 1| \le \varepsilon$ olan kompakt bir $A = A^{-1}$ komşuluğunu seçin. O zaman $\mu'(A) = \mu_G(A) > 0$ ve $|\lambda(A) - \mu_G(A)| \le \varepsilon\mu_G(A)$, dolayısıyla $|1/c - 1| \le \varepsilon$'dur. $\varepsilon$ keyfî olduğundan $c = 1$'dir.

3\. $\Delta_G(K)$, $(0, \infty)$'un kompakt bir alt grubudur. Bir $t \ne 1$ içerseydi $t$'nin bütün kuvvetlerini de içerirdi; bunlar ise ya sınırlı değildir ya da $0$'a istenildiği kadar yaklaşır. Demek ki $\{1\}$'dir.
:::

Demek ki ters alma, $\mu_G$'yi $\Delta_G^{-1}\mu_G$ ölçüsüne götürür. Unimodüler bir grupta $x \to gx$, $xg$ ve $x^{-1}$ değişken değiştirmelerinin hepsi integrali korur.

::: example ex:lhaa-axb-modular (Bir kutu ve ötelemeleri)
$ax + b$ dönüşümlerinin grubunda $\operatorname{Ad}(a, b)$'nin matrisinin determinantı $a$'dır (@ex:gliea-ad-affine). Demek ki $\Delta_G(a, b) = 1/a$ ve $\Delta_G^{-1} \cdot \frac{da \, db}{a^2} = \frac{da \, db}{a}$'dır; bu, @ex:lhaa-axb ile uyuşur. $Q$, $1 \le a \le 2$, $0 \le b \le 1$ kutusu ve $g = (2, 1)$ olsun. $gQ$ sol ötelemesi $2 \le a \le 4$, $1 \le b \le 3$ kutusudur ve sol ölçüsü yine $\frac12$'dir. $Qg$ sağ ötelemesi $(2a, a + b)$ noktalarından oluşur; bu, köşeleri $(2, 1)$, $(4, 2)$, $(4, 3)$, $(2, 2)$ olan bir paralelkenardır. Sol ölçüsü $\int_2^4 a^{-2} \, da = \frac14$'tür ve bu $\Delta_G(2, 1) \cdot \frac12$'dir (@fig:lhaa-modular).
:::

::: figure fig:lhaa-modular {fig=g12-lhaa-modular width=0.9}
$ax + b$ dönüşümlerinin yarı düzleminde $Q$ kutusu ve $g = (2, 1)$ için $gQ$ sol ötelemesi ile $Qg$ sağ ötelemesi. Sol Haar ölçüleri $\frac12$, $\frac12$ ve $\frac14$'tür.
:::

## Unimodüler gruplar

Değişmeli gruplar unimodülerdir, çünkü sol ve sağ ötelemeler aynıdır.

::: proposition prop:lhaa-unimodular (Unimodüler grupların dört sınıfı)
Bir $G$ Lie grubu şu durumların her birinde unimodülerdir:

1. $G$ kompakttır.
2. $\mathfrak{g}$ Lie cebiri [[semisimple-lie-algebra|yarı basittir]]. $G$'nin bileşenlerinin sayısı herhangi bir sayı olabilir.
3. $G$ bağlantılıdır ve $\mathfrak{g}$ [[nilpotent-lie-algebra|nilpotenttir]].
4. $G$ ayrıktır.
:::

::: proof
1\. Bu, $K = G$ ile @prop:lhaa-modular önermesinin 3. maddesidir.

2\. $g \in G$ olsun. @thm:gliea-ad gereğince $\operatorname{Ad}(g)$ dönüşümü $\mathfrak{g}$'nin bir otomorfizmasıdır, dolayısıyla @prop:kill-iso gereğince $\kappa$ [[killing-form|Killing formunu]] korur. Bir tabanda $B$, $\kappa$'nın matrisi, $M$ de $\operatorname{Ad}(g)$'nin matrisi olsun. O zaman $M^{\mathsf{T}}BM = B$'dir ve @thm:kill-cartan-semisimple gereğince $\det B \ne 0$'dır. Demek ki $(\det M)^2 = 1$'dir.

3\. Her $\operatorname{ad} X$ nilpotent bir dönüşümdür, dolayısıyla izi $0$'dır. @eq:gliea-ad-exp gereğince $\det\operatorname{Ad}(\exp X) = \det e^{\operatorname{ad} X} = e^{\operatorname{tr}\operatorname{ad} X} = 1$'dir. $\exp X$ elemanları bağlantılı $G$ grubunu üretir (@lem:lgp-generated) ve $\Delta_G$ bir homomorfizmadır.

4\. Bir kümenin elemanlarının sayısı iki yandan da değişmezdir.
:::

::: lean prop:lhaa-unimodular
:::

2\. maddede $\operatorname{Ad}(g)$'nin determinantı, $O(4)$'te bir $g$ yansıması için olduğu gibi, $-1$ olabilir. 3. durum, “bağlantılı” sözcüğü olmadan yanlıştır. $G$, $k \in \mathbb{Z}$ ve $b \in \mathbb{R}$ olmak üzere $x \mapsto 2^kx + b$ dönüşümlerinin grubu olsun. Lie cebiri, değişmeli olan $\mathbb{R}$'dir. $\operatorname{Ad}(2^k, b)$ dönüşümü $2^k$ ile çarpmadır, dolayısıyla $\Delta_G(2^k, b) = 2^{-k}$'dir.

::: pitfall pit:lhaa-subgroup
Unimodüler bir grubun kapalı bir alt grubu unimodüler olmayabilir. $a > 0$ olan $\begin{pmatrix} a & b \\ 0 & 1/a \end{pmatrix}$ matrisleri, unimodüler $SL(2, \mathbb{R})$ grubunun kapalı bir alt grubunu oluşturur. Bunlar $x \mapsto a^2x + ab$ ile etki eder, dolayısıyla bu alt grup $ax + b$ dönüşümlerinin grubuna izomorftur. Determinantı $\pm 1$ olan bir matris için kullanılan “unimodüler” sözcüğünün anlamı başkadır.
:::

::: check chk:lhaa-modular
1. $\mu_G(A) = 3$ ve $\Delta_G(g) = 2$ olsun. $\mu_G(gA)$, $\mu_G(Ag)$ ve $\mu_G(Ag^{-1})$'i bulun.
2. $G$ bağlantılı olsun. $G$'nin ancak ve ancak bütün $X \in \mathfrak{g}$ için $\operatorname{tr}\operatorname{ad} X = 0$ ise unimodüler olduğunu gösterin.
3. $SL(n, \mathbb{R})$ neden unimodülerdir? $GL(n, \mathbb{R})$ neden unimodülerdir?
:::
