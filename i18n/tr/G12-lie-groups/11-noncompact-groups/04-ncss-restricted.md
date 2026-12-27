---
title: "Kısıtlanmış kökler"
source: content/G12-lie-groups/11-noncompact-groups/04-ncss-restricted.md
source_hash: "6683d9a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X \in \mathfrak{p}$ için $\operatorname{ad} X$ dönüşümü $\kappa_\theta$'ya göre simetriktir, dolayısıyla özdeğerleri gerçektir. $\mathfrak{p}$'nin bir alt uzayının elemanları birbiriyle değişmeliyse dönüşümlerinin, özvektörlerden oluşan ortak bir tabanı vardır.

::: definition def:ncss-restricted-roots (Kısıtlanmış kökler)
$\mathfrak{a}$, $\mathfrak{p}$'nin maksimal değişmeli bir alt uzayı olsun. $\mathfrak{a}$ üzerindeki bir $\alpha$ doğrusal formu için $\mathfrak{g}_\alpha$, bütün $H \in \mathfrak{a}$ için $[H, X] = \alpha(H)X$ olan $X \in \mathfrak{g}$'lerin uzayı olsun. $\mathfrak{g}_\alpha \ne 0$ olan bir $\alpha \ne 0$ formuna **kısıtlanmış kök** (restricted root), $m_\alpha = \dim\mathfrak{g}_\alpha$ sayısına da onun *katlılığı* denir. Kısıtlanmış köklerin kümesi $\Phi$'dir.
:::

::: lean def:ncss-restricted-roots
:::

::: example ex:ncss-roots-sln ($SL(n, \mathbb{R})$ grubu)
Burada $\mathfrak{a}$, izi $0$ olan $H = \operatorname{diag}(t_1, \dots, t_n)$ köşegen matrislerinin uzayıdır. $[H, E_{ij}] = (t_i - t_j)E_{ij}$ olduğundan kısıtlanmış kökler, $i \ne j$ için, hepsinin katlılığı $1$ olan $t_i - t_j$'lerdir. $A_{n - 1}$ sistemini oluştururlar. $SL(n, \mathbb{C})$ için $\mathfrak{a}$ uzayı aynıdır, ama $E_{ij}$ ve $iE_{ij}$, $\mathfrak{g}_\alpha$'yı $\mathbb{R}$ üzerinde gerer, dolayısıyla $m_\alpha = 2$'dir.
:::

::: lemma lem:ncss-root-spaces (Ayrışım) {lean="none: the proof is long and is left to a later pass"}
1. $\mathfrak{g} = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha$, $\kappa_\theta$'ya göre ortogonal bir toplamdır ve $\Phi$ sonludur ve $\mathfrak{a}^*$'ı gerer.
2. $[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] \subseteq \mathfrak{g}_{\alpha + \beta}$ ve $\theta\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$'dır.
3. $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$'dır; burada $\mathfrak{m} = \{U \in \mathfrak{k} : [U, \mathfrak{a}] = 0\}$'dır.
4. $H \in \mathfrak{a}$ *düzenli* ise, yani bütün $\alpha \in \Phi$ için $\alpha(H) \ne 0$ ise, $\mathfrak{p}$'nin $H$ ile değişmeli olan elemanları tam olarak $\mathfrak{a}$'nın elemanlarıdır.
:::

::: proof
1\. Bu, değişmeli simetrik dönüşümler için spektral teoremdir. Bütün $\alpha(H)$'ler $0$ ise $\operatorname{ad} H = 0$ ve $H = 0$'dır. Demek ki $\Phi$, $\mathfrak{a}^*$'ı gerer.

2\. Birinci iddia Jacobi özdeşliğidir. İkincisi, $\theta H = -H$ olduğu için geçerlidir.

3\. Madde 2 gereğince $\theta\mathfrak{g}_0 = \mathfrak{g}_0$'dır, dolayısıyla $\mathfrak{g}_0$, $\mathfrak{k}$ ve $\mathfrak{p}$ içindeki kısımlarının toplamıdır. Birincisi $\mathfrak{m}$'dir. $\mathfrak{p}$'nin $\mathfrak{a}$ ile değişmeli olan bir elemanı $\mathfrak{a}$'dadır, çünkü $\mathfrak{a}$ maksimaldir.

4\. Düzenli bir $H$ için $\operatorname{ad} H$'nin çekirdeği $\mathfrak{g}_0$'dır ve $\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$'dır.
:::

## $\mathfrak{a}$'nın seçimi {#sec:ncss-choice}

Simetrik bir matris bir dönmeyle köşegenleştirilebilir. Böyle bir dönmeyi bir maksimumla buluyoruz. Lemmadaki sabit tutulan $Z$ elemanı ileride bize yardım edecektir.

::: lemma lem:ncss-maximum (Bir uzayı ötekine taşımak) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$\mathfrak{a}$ ve $\mathfrak{b}$, $\mathfrak{p}$'nin maksimal değişmeli alt uzayları ve $Z \in \mathfrak{a} \cap \mathfrak{b}$ olsun. $\operatorname{Ad}(k)Z = Z$ ve $\operatorname{Ad}(k)\mathfrak{b} = \mathfrak{a}$ olan bir $k \in K$ vardır.
:::

::: proof
$H \in \mathfrak{a}$ ve $B \in \mathfrak{b}$ düzenli olsun. $\operatorname{Ad}(K) = K_1$ kompakt olduğundan $L = \{l \in \operatorname{Ad}(K) : lZ = Z\}$ grubu kompakttır. $l$, $l \mapsto \kappa(lB, H)$'nin $L$ üzerindeki maksimumunu aldığı bir nokta ve $Y = lB \in \mathfrak{p}$ olsun. $[U, Z] = 0$ olan $U \in \mathfrak{k}$ için $\kappa(e^{t\operatorname{ad} U}Y, H)$'nin $t = 0$'daki türevi $\kappa([U, Y], H) = \kappa(U, [Y, H]) = 0$'dır. Şimdi $[Y, H]$, $\mathfrak{k}$'dedir. $Y$ ve $H$, $Z$ ile değişmeli olduğundan $[Y, H]$ de $Z$ ile değişmelidir. Demek ki $U = [Y, H]$ alabiliriz ve $\kappa$, $\mathfrak{k}$ üzerinde negatif tanımlı olduğundan $U = 0$'dır. @lem:ncss-root-spaces gereğince $Y \in \mathfrak{a}$'dır. $\mathfrak{p}$'nin $Y$ ile değişmeli olan elemanları $l\mathfrak{b}$'nin elemanlarıdır, dolayısıyla $\mathfrak{a} \subseteq l\mathfrak{b}$'dir. $\mathfrak{a}$ maksimal olduğundan $\mathfrak{a} = l\mathfrak{b}$'dir.
:::

::: theorem thm:ncss-a-conjugate (Maksimal değişmeli alt uzaylar eşleniktir) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
1. $\mathfrak{a}$ ve $\mathfrak{b}$, $\mathfrak{p}$'nin maksimal değişmeli alt uzayları ise bir $k \in K$ için $\mathfrak{a} = \operatorname{Ad}(k)\mathfrak{b}$'dir.
2. Her $X \in \mathfrak{p}$ için $\operatorname{Ad}(k)X \in \mathfrak{a}$ olan bir $k \in K$ vardır.
:::

::: proof
Madde 1 için @lem:ncss-maximum içinde $Z = 0$ alın. Madde 2 için $X$'i içeren maksimal değişmeli bir $\mathfrak{b}$ alt uzayı seçin.
:::

::: definition def:ncss-real-rank (Gerçek rank)
$\dim\mathfrak{a}$ sayısına $\mathfrak{g}$'nin ve $G$'nin **gerçek rank**ı (real rank) denir.
:::

::: lean def:ncss-real-rank
:::

@thm:ncss-a-conjugate ve @thm:ncss-conjugate gereğince yalnızca $\mathfrak{g}$'ye bağlıdır. Ancak ve ancak $\mathfrak{p} = 0$ ise, yani ancak ve ancak $\mathfrak{g}$ kompaktsa $0$'dır.

## Bir kök sistemi {#sec:ncss-root-system}

$\kappa$ formu $\mathfrak{a}$ üzerinde bir iç çarpımdır. $\alpha \in \mathfrak{a}^*$ için $H_\alpha \in \mathfrak{a}$, $\kappa(H, H_\alpha) = \alpha(H)$ olan vektör ve $(\alpha, \beta) = \kappa(H_\alpha, H_\beta)$ olsun. $s_\alpha$ yansıması $\mathfrak{a}$ üzerinde $s_\alpha(H) = H - \alpha(H)\frac{2H_\alpha}{(\alpha, \alpha)}$'dır ve $\mathfrak{a}^*$ üzerinde de aynı biçimde etki eder. $W$, $\alpha \in \Phi$ olan $s_\alpha$'ların ürettiği grup olsun. $N_K(\mathfrak{a})$ ve $Z_K(\mathfrak{a})$, sırasıyla, $\operatorname{Ad}(k)$'si $\mathfrak{a}$ uzayını koruyan ve $\mathfrak{a}$'nın her noktasını sabit bırakan $k \in K$'lerin grupları olsun.

::: theorem thm:ncss-restricted-system (Kısıtlanmış kök sistemi) {lean="none: Mathlib has root systems, but not the restricted root system of a real semisimple Lie algebra"}
$\mathfrak{a} \ne 0$ olsun.

1. $\alpha, \beta \in \Phi$ için $2(\beta, \alpha)/(\alpha, \alpha)$ sayısı bir tam sayıdır, $s_\alpha\Phi = \Phi$ ve $m_{s_\alpha\beta} = m_\beta$'dır. Bir $c$ sayısı için $c\alpha \in \Phi$ ise $c \in \{\pm\frac12, \pm1, \pm2\}$'dir.
2. $\Phi_0 = \{\alpha \in \Phi : \frac12\alpha \notin \Phi\}$ kümesi, @def:rsys-root-system anlamında bir kök sistemidir ve $W$ grubu aynıdır.
3. $\mathfrak{a}$ üzerindeki etki bir $N_K(\mathfrak{a})/Z_K(\mathfrak{a}) \cong W$ izomorfizması verir.
:::

*Plan:* her kısıtlanmış kök, $\mathfrak{sl}(2, \mathbb{R})$'nin bir kopyasını verir. Bu kopya, $\mathfrak{a}$ üzerinde $s_\alpha$ olarak etki eden $90^\circ$ açılı bir dönme içerir. Madde 3 için kompakt bir grupta bir simit kullanıyoruz.

::: proof
*$\mathfrak{sl}(2, \mathbb{R})$'nin bir kopyası.* $E \in \mathfrak{g}_\alpha$, $E \ne 0$ olsun. $[E, \theta E]$ elemanı $\mathfrak{g}_0$'dadır ve $\theta$ onu negatifine götürür, dolayısıyla $\mathfrak{a}$'dadır. $H \in \mathfrak{a}$ için $[\theta E, H] = \alpha(H)\theta E$'dir, dolayısıyla $\kappa([E, \theta E], H) = \kappa(E, [\theta E, H]) = -\alpha(H)\kappa_\theta(E, E)$'dir. Demek ki $[E, \theta E] = -\kappa_\theta(E, E)H_\alpha$'dır. $E$'yi $\kappa_\theta(E, E) = 2/(\alpha, \alpha)$ olacak biçimde ölçekleyin ve $F = -\theta E$ ve $h = 2H_\alpha/(\alpha, \alpha)$ olsun. O zaman $[E, F] = h$, $[h, E] = 2E$ ve $[h, F] = -2F$'dir. Bunlar $\mathfrak{sl}(2, \mathbb{R})$'nin parantezleridir.

*Madde 1.* $\mathfrak{g}_\beta$ üzerinde $\operatorname{ad} h$ dönüşümü $\beta(h) = 2(\beta, \alpha)/(\alpha, \alpha)$ sayısıdır. $\mathfrak{g}_{\mathbb{C}}$'ye uygulanan @cor:ssla-integer-eigenvalues gereğince bu bir tam sayıdır. $\beta = c\alpha$ için $2c$ ve $2/c$ sayıları tam sayıdır, dolayısıyla $|2c|$, $4$'ü böler. $k_\alpha = \exp(\frac\pi2(E - F)) = \exp(\frac\pi2(E + \theta E)) \in K$ olsun. $\alpha(H) = 0$ ise $E - F$, $H$ ile değişmelidir ve $\operatorname{Ad}(k_\alpha)H = H$'dir. $\operatorname{Ad}(k_\alpha)h$ vektörü yalnızca bu parantezlere bağlıdır, dolayısıyla onu matrislerle hesaplayabiliriz. Orada $k_\alpha$, $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ olur ve $h = \operatorname{diag}(1, -1)$ için $JhJ^{-1} = -h$'dir. Demek ki $\mathfrak{a}$ üzerinde $\operatorname{Ad}(k_\alpha) = s_\alpha$'dır. Her $k \in N_K(\mathfrak{a})$, $\mathfrak{g}_\beta$'yı $\beta' = \beta \circ \operatorname{Ad}(k)^{-1}$ ile $\mathfrak{g}_{\beta'}$'ye götürür. $k = k_\alpha$ için bu, $s_\alpha\Phi = \Phi$'yi ve katlılıkların eşitliğini verir.

*Madde 2.* $\alpha \in \Phi$, $\Phi_0$'da değilse $\frac12\alpha \in \Phi$'dir ve madde 1 gereğince $\frac14\alpha \notin \Phi$'dir. Demek ki $\frac12\alpha \in \Phi_0$'dır ve yansıması aynıdır. Dolayısıyla $\Phi_0$, $\mathfrak{a}^*$'ı gerer ve aynı $W$'yi verir. Madde 1 gereğince sonludur, $s_\alpha$ onu korur ve sayılar tam sayıdır. $\alpha$ ve $c\alpha$, $\Phi_0$'daysa $c = \pm1$'dir.

*Madde 3, görüntü $W$'dir.* $N_K(\mathfrak{a})$'nın etkisinin çekirdeği $Z_K(\mathfrak{a})$'dır ve görüntü bütün $s_\alpha$'ları içerir. Her $k \in N_K(\mathfrak{a})$'nın $w$ görüntüsünün $W$'de olduğunu göstermeliyiz. $w$, $\Phi$'yi permüte eder, dolayısıyla $\Phi_0$'ın $\mathfrak{a}$'daki odalarını permüte eder. $W$ grubu odalar üzerinde geçişli olarak etki eder (@thm:wgrp-regular). Demek ki $k$'yi $k_\alpha$ elemanlarıyla çarpabilir ve $w$'nin bir $\mathfrak{a}^+$ odasını koruduğunu varsayabiliriz. O zaman $w = 1$ olduğunu gösteriyoruz. $\Phi$ kümesi sonludur ve $\mathfrak{a}^*$'ı gerer, dolayısıyla $w$'nin mertebesi sonlu bir $r$'dir. $\mathfrak{a}^+$ dışbükey konisinin bir $H$ noktasını alın. O zaman $H_0 = \sum_{j = 1}^r w^jH$, $\mathfrak{a}^+$'dadır ve $\operatorname{Ad}(k)H_0 = H_0$'dır.

*Simit.* $\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$ uzayı, $\mathfrak{g}_{\mathbb{C}}$'de gerçek bir Lie cebiridir ve $\kappa$ onun üzerinde negatif tanımlıdır. $U$, $\operatorname{Aut}(\mathfrak{u})$'nun birim bileşeni olsun. Bir ortogonal grubun kapalı bir alt grubudur, dolayısıyla kompakttır ve Lie cebiri $\operatorname{ad}\mathfrak{u}$'dur. Bağlantılı $\operatorname{Ad}(K)$ grubu $\mathfrak{g}_{\mathbb{C}}$ üzerinde etki eder ve $\mathfrak{u}$'yu korur, dolayısıyla $\mathfrak{u}$ üzerinde $U$'nun elemanlarıyla etki eder. $\{e^{t\operatorname{ad} iH_0}\}$ grubunun $U$'daki $S$ kapanışı bir simittir ve $\operatorname{Ad}(k)$ onunla değişmelidir. @thm:mtor-centralizer gereğince $Z_U(S)$ merkezleyeni bağlantılıdır. Lie cebiri, $[H_0, X] = 0$ olan bütün $X \in \mathfrak{u}$'ların uzayının $\operatorname{ad}$ altındaki görüntüsüdür. $H_0$ düzenli olduğundan bu uzay $\mathfrak{m} \oplus i\mathfrak{a}$'dır ve $\mathfrak{a}$ ile değişmelidir. Demek ki $Z_U(S)$'nin her elemanı $i\mathfrak{a}$'nın her noktasını sabit bırakır. Özel olarak $w = 1$'dir.
:::

::: corollary cor:ncss-orbits ($\mathfrak{a}$'da yörüngeler) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
$H, H' \in \mathfrak{a}$ ve $k \in K$ ile $H' = \operatorname{Ad}(k)H$ ise bir $w \in W$ için $H' = wH$'dir.
:::

::: proof
@lem:ncss-maximum lemmasını $\mathfrak{b} = \operatorname{Ad}(k)\mathfrak{a}$ ve $Z = H'$ ile kullanın. $\operatorname{Ad}(l)H' = H'$ ve $\operatorname{Ad}(lk)\mathfrak{a} = \mathfrak{a}$ olan bir $l \in K$ verir. Demek ki $lk \in N_K(\mathfrak{a})$'dır ve $H$'yi $H'$'ne götürür.
:::

::: example ex:ncss-su21 (İndirgenmiş olmayan bir sistem)
$SU(2, 1)$, $|z_1|^2 + |z_2|^2 - |z_3|^2$ formunu koruyan ve determinantı $1$ olan matrislerin grubu olsun. Lie cebirinin boyutu $8$'dir ve $\theta X = -X^*$'dır. $\mathfrak{a}$ uzayını $H = E_{13} + E_{31}$ gerer. Kısıtlanmış kökler, $\lambda(H) = 1$ ile $\pm\lambda$ ve $\pm2\lambda$'dır. Katlılıklar $m_\lambda = 2$ ve $m_{2\lambda} = 1$'dir ve $\mathfrak{m}$, $i\operatorname{diag}(s, -2s, s)$ matrislerinin doğrusudur. Boyutların sayımı $8 = 1 + 1 + 2(2 + 1)$'dir. Kök vektörleri @exr:ncss-roots-su21 içindedir. Gerçek rank $1$ ve $W = \{1, -1\}$'dir.
:::

::: example ex:ncss-lorentz (Lorentz grupları)
$SO(1, n)_0$, $n \ge 2$ olmak üzere, $x_0^2 - x_1^2 - \dots - x_n^2$ formunun grubunun birim bileşeni olsun (@ex:gsub-lorentz). Burada $\mathfrak{p}$, $v \in \mathbb{R}^n$ ile $\begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$ matrislerinden oluşur. Bunların ikisi yalnızca paralel vektörler için değişmelidir, dolayısıyla gerçek rank $1$'dir. $K = SO(n)$'deki dönmeler $\mathfrak{a}$ doğruları üzerinde geçişli olarak etki eder. Pozitif kısıtlanmış kök bir tanedir ve katlılığı $n - 1$'dir. $SO(1, 3)_0$ için sayım $6 = 1 + 1 + 2 \cdot 2$'dir; burada $\mathfrak{m}$, boost yönü çevresindeki dönmelerdir.
:::

Bundan sonra $\mathfrak{a}$'da bir $\mathfrak{a}^+$ odası seçiyoruz (@fig:ncss-restricted). $\Phi^+$, onun üzerinde pozitif olan köklerin kümesi ve $\{\alpha_1, \dots, \alpha_r\}$, $\Phi_0$'ın bu odaya ait tabanı olsun. O zaman $\overline{\mathfrak{a}^+} = \{H : \alpha_i(H) \ge 0 \text{ şu indislerin her biri için: } i\}$'dir. $\mathfrak{n} = \bigoplus_{\alpha \in \Phi^+} \mathfrak{g}_\alpha$ ve $\rho = \frac12\sum_{\alpha \in \Phi^+} m_\alpha\alpha$ olsun. Demek ki $2\rho(H)$, $\operatorname{ad} H$'nin $\mathfrak{n}$ üzerindeki izidir. $\mathfrak{a} = 0$ ise $\Phi$ boştur, $W = 1$, $\mathfrak{n} = 0$ ve $\mathfrak{a}^+ = \{0\}$'dır.

::: figure fig:ncss-restricted {fig=g12-ncss-restricted width=1.0}
$SL(3, \mathbb{R})$, $SU(2, 1)$ ve $SU(3, 2)$'nin kısıtlanmış kökleri, her biri katlılığıyla. Bir $\mathfrak{a}^+$ odası boyalıdır. Ortadakinde bu bir ışındır.
:::

::: check chk:ncss-restricted
1. $SL(2, \mathbb{R})$ ve $SL(3, \mathbb{R})$ için $\mathfrak{a}$, $W$ ve $\rho$'yu bulun.
2. Gerçek rankı $1$, $m_\alpha = 5$ ve $2\alpha \notin \Phi$ olan bir Lie cebiri var mıdır?
:::
