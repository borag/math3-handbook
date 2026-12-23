---
title: "Türevler"
source: content/N13-harmonic-analysis/06-multipliers/06-hml-derivatives.md
source_hash: "abb05e35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\partial^\beta$ türevinin sembolü $(2\pi i \xi)^\beta$'dır ve sınırlı değildir. Ama böyle sembollerin oranları sınırlı olabilir ve o zaman bir türev bir başkasını denetler. Örneğin $m = \xi_i \xi_j / |\xi|^2$ ile $\partial_i \partial_j u = T_m \Delta u$'dur. Bunu, $u$'nun $L^p$'de $k$ türevi olduğunu söylemenin iki yolunu karşılaştırmak için kullanırız.

$s \in \mathbb{R}$ için $\langle \xi \rangle = (1 + |\xi|^2)^{1/2}$ olsun ve $J_s$, $\mathcal{S}'(\mathbb{R}^n)$ üzerinde sembolü $\langle \xi \rangle^s$ olan operatör olsun. Bu sembol yavaş artan bir fonksiyondur ve $J_s J_t = J_{s+t}$'dir. Demek ki $J_s$, tersi $J_{-s}$ olan birebir örten bir dönüşümdür.

::: definition def:hml-bessel-potential (Bessel potansiyel uzayı) {lean="none: Mathlib has these operators on tempered distributions but not the spaces for p other than 2"}
$1 < p < \infty$ ve $s \in \mathbb{R}$ olsun. $J_s u \in L^p(\mathbb{R}^n)$ olan bütün $u \in \mathcal{S}'(\mathbb{R}^n)$'lerin $H^{s,p}(\mathbb{R}^n)$ uzayına **Bessel potansiyel uzayı** (Bessel potential space) denir. Normu $\lVert u \rVert_{H^{s,p}} = \lVert J_s u \rVert_p$'dir.
:::

$J_s$ dönüşümü $H^{s,p}$'den $L^p$ üzerine bir izometridir, dolayısıyla $H^{s,p}$ bir Banach uzayıdır. $p = 2$ için bu, @def:tdis-sobolev tanımındaki $H^s$ uzayıdır. $H^{s,p}$'deki fonksiyonlar, $f \in L^p$ olmak üzere $J_{-s} f$'lerdir ve $J_{-s} f$, $f$'nin bir Bessel potansiyelidir.

::: example ex:hml-bessel-kernel ($n = 1$ ve $s = 2$ için çekirdek)
$\mathbb{R}$ üzerinde $G(x) = \pi e^{-2\pi |x|}$ olsun. O zaman
$$ \hat G(\xi) = \pi \int_0^\infty \big( e^{-2\pi x (1 + i\xi)} + e^{-2\pi x (1 - i\xi)} \big) \, dx = \frac12 \Big( \frac{1}{1 + i\xi} + \frac{1}{1 - i\xi} \Big) = \frac{1}{1 + \xi^2} . $$ {#eq:hml-bessel-kernel}
Demek ki $J_{-2} f = f * G$ ve $\int G \, dx = \hat G(0) = 1$'dir. @ex:hml-positive gereğince $J_{-2}$'nin $L^p$ üzerindeki normu bütün $p$'ler için $1$'dir. $u = f * G$ fonksiyonu $u - \frac{1}{4\pi^2} u'' = f$'yi çözer. Bu kitabın ölçeğinde $J_2 = I - \frac{1}{4\pi^2} \Delta$'dır, çünkü $\Delta$'nın sembolü $-4\pi^2 |\xi|^2$'dir. $x \mapsto 2\pi x$ genleşmesi onu $I - \Delta$'ya çevirir.
:::

İkinci yol türevlerin kendilerini kullanır.

::: definition def:hml-wkp ($L^p$'de türevler) {lean="none: Mathlib has no Sobolev spaces with weak derivatives on Rn for general p"}
$k \ge 0$ bir tam sayı ve $1 \le p \le \infty$ olsun. $W^{k,p}(\mathbb{R}^n)$ uzayı, $|\beta| \le k$ için distribüsyonlar anlamındaki $\partial^\beta u$ türevleri $L^p(\mathbb{R}^n)$'de olan $u \in L^p(\mathbb{R}^n)$ fonksiyonlarından oluşur. Normu $\lVert u \rVert_{W^{k,p}} = \sum_{|\beta| \le k} \lVert \partial^\beta u \rVert_p$'dir.
:::

::: theorem thm:hml-bessel-potential (İki uzay eşittir) {lean="none: new; Mathlib has no multiplier theorem on Lp"}
$1 < p < \infty$ olsun ve $k \ge 0$ ve $n \ge 1$ tam sayılar olsun. $u \in \mathcal{S}'(\mathbb{R}^n)$ için aşağıdakiler denktir.

1. $u \in H^{k,p}(\mathbb{R}^n)$.
2. $u \in W^{k,p}(\mathbb{R}^n)$.
3. $u \in L^p(\mathbb{R}^n)$ ve $j = 1, \dots, n$ için $\partial_j^k u \in L^p(\mathbb{R}^n)$.

Yalnızca $k$, $p$ ve $n$'ye bağlı öyle bir $C$ sabiti vardır ki bu $u$'lar için
$$ \tfrac1C \lVert u \rVert_{H^{k,p}} \le \lVert u \rVert_p + \sum_{j=1}^n \lVert \partial_j^k u \rVert_p \le (n + 1) \lVert u \rVert_{W^{k,p}} \le C \lVert u \rVert_{H^{k,p}} . $$ {#eq:hml-bessel-equivalence}
:::

Demek ki en yüksek mertebeden saf türevler bütün karışık türevleri ve bütün ara türevleri denetler. İspat her işlemi bir çarpan olarak yazar ve Mikhlin koşulunu test eder. Uzun türevlerden kaçınmak için önce, türevleri doğru büyüklükte olan sembolleri bir araya toplarız.

::: proof
*Mertebeler.* $\mathbb{R}^n$ üzerinde pürüzsüz bir $g$ fonksiyonu için, bütün $\xi$ ve $\gamma$'larda $|\partial^\gamma g(\xi)| \le C_\gamma \langle \xi \rangle^{r - |\gamma|}$ ise $g$'nin mertebesi $r \in \mathbb{R}$'dir diyelim. Dört olgu kullanırız.

- Derecesi en çok $d$ olan bir polinomun mertebesi $d$'dir.
- $g$ ve $h$'nin mertebeleri $r$ ve $s$ ise, çarpım kuralı gereğince $gh$'nin mertebesi $r + s$'dir.
- $g > 0$'ın mertebesi $r$ olsun, $c > 0$ ile $g \ge c \langle \xi \rangle^r$ olsun ve $a \in \mathbb{R}$ olsun. O zaman $g^a$'nın mertebesi $ar$'dir, çünkü $\partial^\gamma g^a$, $\gamma_1 + \dots + \gamma_l = \gamma$ olan $C g^{a - l} \, \partial^{\gamma_1} g \cdots \partial^{\gamma_l} g$ terimlerinin bir toplamıdır. Özel olarak $\langle \xi \rangle^s = (1 + |\xi|^2)^{s/2}$'nin mertebesi $s$'dir.
- Mertebesi bir $r \le 0$ olan bir fonksiyon @eq:hml-mikhlin koşulunu sağlar, çünkü $\langle \xi \rangle^{r - |\gamma|} \le |\xi|^{-|\gamma|}$'dır. @thm:hml-mikhlin gereğince $\mathcal{M}_p$'dedir. $\mathcal{S}$ üzerinde @def:fpde-multiplier tanımının iki durumunun operatörleri çakışır. İkisi de $L^p$'den $\mathcal{S}'$'ye süreklidir, dolayısıyla $L^p$ üzerinde çakışırlar.

*1'den 2'ye.* $f = J_k u \in L^p$ olsun. $|\beta| \le k$ için $a(\xi) = (2\pi i \xi)^\beta \langle \xi \rangle^{-k}$ ile $\partial^\beta u = T_a f$'dir. Bu fonksiyonun mertebesi $|\beta| - k \le 0$'dır. Demek ki $\lVert \partial^\beta u \rVert_p \le C \lVert f \rVert_p$'dir ve bu, @eq:hml-bessel-equivalence içindeki son eşitsizliği verir.

*2'den 3'e.* Bu, tanım gereğince geçerlidir ve ortadaki eşitsizliği verir.

*3'ten 1'e.* $k \ge 1$ ve $D(\xi) = 1 + \sum_j \xi_j^{2k}$ olsun. $\sum_j \xi_j^{2k}$ fonksiyonu homojendir ve birim küre üzerinde pozitiftir, dolayısıyla bir $c > 0$ ile $D \ge c \langle \xi \rangle^{2k}$'dir. Şöyle ayırırız:
$$ \langle \xi \rangle^k = b_0(\xi) + \sum_{j=1}^n b_j(\xi) \, \xi_j^k , \qquad b_0 = \frac{\langle \xi \rangle^k}{D} , \quad b_j = \frac{\langle \xi \rangle^k \xi_j^k}{D} . $$ {#eq:hml-split}
Yukarıdaki olgular gereğince $b_0$'ın mertebesi $k - 2k = -k$, $b_j$'nin mertebesi $k + k - 2k = 0$'dır. Demek ki hepsi $\mathcal{M}_p$'dedir. $\partial_j^k$'nin sembolü $(2\pi i \xi_j)^k$'dir. Buradan
$$ J_k u = T_{b_0} u + (2\pi i)^{-k} \sum_{j=1}^n T_{b_j} \partial_j^k u . $$
Sağ taraf $L^p$'dedir ve normu en çok $C \big( \lVert u \rVert_p + \sum_j \lVert \partial_j^k u \rVert_p \big)$'dir. $k = 0$ için ispatlanacak bir şey yoktur.
:::

::: pitfall
$p = 1$ ve $p = \infty$ için ispat çöker, çünkü $b_j$ genel olarak $\mathcal{M}_1$'de değildir. $n \ge 2$ ve $k \ge 1$ için sonuç da geçersizdir [@stein1970, Bölüm V]. @exr:hml-l1 bir nedenini gösterir: $\Delta u \in L^1$ olması $\partial_1^2 u$'yu $L^1$'de denetlemez.
:::

Aynı akıl yürütme eliptik denklemler için de işler. $P(\xi)$, $|P(\xi)| \ge c \langle \xi \rangle^k$ olan $k$ dereceden bir polinomsa, $f \in L^p$ olduğunda $u = T_{1/P} f$'nin mertebesi en çok $k$ olan bütün türevleri $L^p$'dedir. N11 bunu değişken katsayılı denklemlere ve bölgelere genişletir.

::: check chk:hml-derivatives
1. $1 < p < \infty$ olan hangi $p$'ler için $\delta_0 \in H^{-2,p}(\mathbb{R})$'dir?
2. $1 < p < \infty$ ve $u \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert \partial_1 u \rVert_p \le C (\lVert u \rVert_p + \lVert \Delta u \rVert_p)$ olduğunu gösterin.
3. İspatın hangi adımı $k$'nin bir tam sayı olmasını kullanır?
:::
