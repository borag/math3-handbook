---
title: "Klasik gruplar ve tekil küme"
source: content/G12-lie-groups/08-maximal-tori/08-mtor-classical.md
source_hash: "3cd7c2cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Beş aile

$i\mathfrak{t}$ üzerinde, @ex:mtor-classical-tori örneğindeki simitlerin $j$ numaralı açısını veren doğrusal fonksiyon için de $\theta_j$ yazarız. Demek ki $e^{\theta_j}(t) = e^{i\theta_j}$'dir.

::: proposition prop:mtor-classical (Klasik grupların kökleri ve Weyl grupları) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$n \ge 1$ ve $T$, @ex:mtor-classical-tori örneğindeki gibi olsun. $j, k$ indisleri $1$ ile $n$ arasındadır.

| $G$ | $\dim T$ | Kökler, $j < k$ ile | $\lvert\Phi\rvert$ | $\lvert W\rvert$ | Merkez |
| --- | --- | --- | --- | --- | --- |
| $U(n)$ | $n$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | $\lvert z\rvert = 1$ olan $zI$ skalerleri |
| $SU(n)$ | $n - 1$ | $\pm(\theta_j - \theta_k)$ | $n(n-1)$ | $n!$ | $z^n = 1$ olan $zI$'lar |
| $SO(2n+1)$ | $n$ | $\pm\theta_j \pm \theta_k$ ve $\pm\theta_j$ | $2n^2$ | $2^nn!$ | $\{I\}$ |
| $Sp(n)$ | $n$ | $\pm\theta_j \pm \theta_k$ ve $\pm2\theta_j$ | $2n^2$ | $2^nn!$ | $\{\pm I\}$ |
| $SO(2n)$ | $n$ | $\pm\theta_j \pm \theta_k$ | $2n(n-1)$ | $2^{n-1}n!$ | $n \ge 2$ için $\{\pm I\}$ |

$W$ açılara, $U(n)$ ve $SU(n)$ için bütün permütasyonlarla etki eder. $SO(2n+1)$ ve $Sp(n)$ için bütün permütasyonlarla ve bütün işaret değişiklikleriyle etki eder. $SO(2n)$ için bütün permütasyonlarla ve çift sayıda işaretin bütün değişiklikleriyle etki eder.
:::

::: proof
*Kökler.* $U(n)$ ve $SU(n)$ için @ex:mtor-su3-roots örneğine bakın. Öteki gruplar için, $T$'nin, matrislerin etki ettiği $V = \mathbb{C}^N$ uzayı üzerindeki ağırlıklarına bakarız. $R(\theta)$ dönüşümü $\mathbf{e}_1 - i\mathbf{e}_2$'yi $e^{i\theta}(\mathbf{e}_1 - i\mathbf{e}_2)$'ye, $\mathbf{e}_1 + i\mathbf{e}_2$'yi $e^{-i\theta}(\mathbf{e}_1 + i\mathbf{e}_2)$'ye götürür. Demek ki $SO(2n)$ için $\mathbb{C}^{2n}$ üzerindeki ağırlıklar $\theta_1, -\theta_1, \dots, \theta_n, -\theta_n$'dir; $SO(2n+1)$ için $\mathbb{C}^{2n+1}$ üzerinde $0$ ağırlığı da vardır. @eq:gliea-quaternionic gereğince $Sp(n)$, $\mathbb{C}^{2n}$'ye etki eder ve $\operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$, elemanları $e^{i\theta_j}$ ve $e^{-i\theta_j}$ olan köşegen matris olur. Demek ki burada da ağırlıklar $\pm\theta_1, \dots, \pm\theta_n$'dir.

$\mathfrak{so}(N)$'nin karmaşıklaştırması, karmaşık çarpık simetrik matrislerin uzayıdır. $u, v \in \mathbb{C}^N$ için $uv^{\mathsf T} - vu^{\mathsf T}$ matrisi çarpık simetriktir ve $g \in SO(N)$ onu eşlemeyle $(gu)(gv)^{\mathsf T} - (gv)(gu)^{\mathsf T}$'ye götürür. $u_1, \dots, u_N$, ağırlık vektörlerinden oluşan bir taban olsun. $p < q$ olan $u_pu_q^{\mathsf T} - u_qu_p^{\mathsf T}$ matrisleri doğrusal bağımsızdır ve sayıları $\dim\mathfrak{so}(N)$'dir. Demek ki ağırlık vektörlerinden oluşan bir tabandırlar ve $\operatorname{Ad}$'ın ağırlıkları, farklı iki taban vektörünün ağırlıklarının toplamlarıdır. $\theta_j + (-\theta_j) = 0$ toplamı $n$ kez bulunur. Öteki toplamlar tablodaki köklerdir.

$Sp(n)$ için $J_0 = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$ yazın. $\mathfrak{sp}(n)$'nin karmaşıklaştırması, $X^{\mathsf T}J_0 + J_0X = 0$ olan $X \in M(2n, \mathbb{C})$'lerin cebiridir, çünkü $X$ ile birlikte $X^*$ da bu denklemi sağlar. Denklem, $XJ_0$'ın simetrik olduğunu söyler. $g \in Sp(n)$ için $gJ_0g^{\mathsf T} = J_0$'dır, dolayısıyla $gXg^{-1}J_0 = g(XJ_0)g^{\mathsf T}$'dir. Demek ki ağırlıklar, $M \mapsto gMg^{\mathsf T}$ etkisiyle simetrik matrislerin ağırlıklarıdır. Bunların tabanı, $p \le q$ olan $u_pu_q^{\mathsf T} + u_qu_p^{\mathsf T}$'lerdir. Şimdi bir taban vektörü kendisiyle eşleştirilebilir ve bu, $\pm2\theta_j$ köklerini verir.

*Weyl grupları.* @thm:mtor-weyl-roots gereğince $W$'yi $s_\alpha$ yansımaları üretir. $-\operatorname{tr}(XY)$ formu, $\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım verir ve $i\mathfrak{t}$ üzerinde bu, bir çarpan farkıyla, $\sum \theta_j\theta'_j$'dür. Demek ki $s_\alpha$, $\alpha = 0$ hiperdüzlemine göre bildiğimiz yansımadır. $\theta_j - \theta_k$ için iki açının yerlerini değiştirir. $\theta_j + \theta_k$ için yerlerini ve her ikisinin işaretini değiştirir. $\theta_j$ için ve $2\theta_j$ için tek bir açının işaretini değiştirir. Yer değiştirmeler bütün permütasyonları üretir. Tek bir işaretin değişikliğiyle birlikte bütün işaret değişikliklerini, iki işaretin değişikliğiyle birlikte de çift sayıda işaretin değişikliklerini üretirler. Bu, tablodaki grupları verir. Mertebeleri $n!$, $2^nn!$ ve $2^{n-1}n!$'dir. $U(1)$, $SU(1)$ ve $SO(2)$ için kök yoktur ve $W$ aşikârdır.

*Merkezler.* @eq:mtor-center-roots eşitliğini kullanın. $U(n)$ ve $SU(n)$ için bütün $e^{i\theta_j}$'ler eşittir. $SO(2n+1)$ için bütün $e^{i\theta_j}$'ler $1$'dir. $Sp(n)$ için $e^{2i\theta_j} = 1$ ve $e^{i\theta_j} = e^{i\theta_k}$'dir. $n \ge 2$ ile $SO(2n)$ için $e^{i\theta_j} = e^{i\theta_k} = e^{-i\theta_k}$'dir, dolayısıyla bütün $e^{i\theta_j}$'ler aynı sayıdır: $1$ ya da $-1$.
:::

$SO(2n+1)$ ve $Sp(n)$ gruplarının boyutları aynı, rankları aynı ve Weyl grupları izomorftur. $n \ge 2$ için kökleri farklıdır: içinde yalnız bir açı bulunan kökler $SO(2n+1)$ için kısa, $Sp(n)$ için uzundur. $n = 2$ için iki kök kümesi de, köşeleri ve kenarlarının orta noktalarıyla bir karedir. $45^\circ$'lik bir dönme ve $\sqrt2$ ile bir uzatma, $SO(5)$'in köklerini $Sp(2)$'ninkilere götürür. $SO(2)$ grubu bir simittir ve merkezi bütün gruptur.

## Düzenli ve tekil elemanlar

::: definition def:mtor-regular (Düzenli eleman)
$G$, bağlantılı bir Lie grubu olan kompakt bir grup olmak üzere, $G$'nin tam olarak bir maksimal simidinde bulunan bir elemana **kompakt grubun düzenli elemanı** (regular element of a compact group) denir. Öteki elemanlara [tekil]{.idx} denir.
:::

::: lean def:mtor-regular
:::

::: lemma lem:mtor-regular (Bir simidin düzenli elemanları) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$x \in T$ için şunlar denktir: $x$ düzenlidir; bütün $\alpha \in \Phi$ için $e^\alpha(x) \ne 1$'dir; $Z_G(x)$'in birim bileşeni $T$'dir.
:::

::: proof
$K$, $Z_G(x)$'in birim bileşeni olsun. @cor:gsub-centralizer gereğince $Z_G(x)$'in Lie cebiri, $\operatorname{Ad}(x)X = X$ olan $X$'lerden oluşur. @eq:mtor-root-spaces gereğince bunun karmaşıklaştırması, $\mathfrak{t}_{\mathbb{C}}$ ile $e^\alpha(x) = 1$ olan $\mathfrak{g}_\alpha$'ların toplamıdır. $T \subseteq K$ olduğundan ikinci ve üçüncü ifade denktir. $G$'nin $x$'i içeren bir maksimal simidi $K$'nin içindedir ve $K$'nin bir maksimal simididir. $K = T$ ise bunlardan yalnız bir tane vardır. Şimdi $x$ düzenli olsun. $h \in K$ olan her $hTh^{-1}$ eşleniği $x$'i içerir, dolayısıyla $T$'dir. @thm:mtor-conjugacy gereğince bu eşlenikler $K$'yi doldurur. Demek ki $K = T$'dir.
:::

::: pitfall pit:mtor-regular (Düzenli olmak, merkezleyenin $T$ olması demek değildir)
$SO(3)$'te $z$ ekseni çevresinde $180^\circ$'lik dönme düzenlidir, çünkü yalnız bir maksimal simidin içindedir. Merkezleyeninin iki bileşeni vardır (@ex:mtor-centralizer-so3). Genel olarak $W$'nin, $T$'nin düzenli bir $x$ elemanını sabit bırakan $w \ne e$ elemanları olabilir. Ama @thm:mtor-weyl-roots teoreminin ispatı gereğince, bütün $\alpha$'lar için $\alpha(H) \ne 0$ olan bir $H \in i\mathfrak{t}$ vektörünü hiçbir $w \ne e$ sabit bırakmaz.
:::

::: proposition prop:mtor-singular-codimension (Tekil kümenin koboyutu en az 3'tür) {lean="none: the proof is long and is left to a later pass"}
$G$ kompakt bağlantılı bir Lie grubu olsun. Tekil elemanların kümesi, boyutu $\dim G - 3$ olan kompakt manifoldların pürüzsüz dönüşümler altındaki görüntülerinin sonlu bir birleşimidir. Demek ki kapalıdır ve ölçüsü $0$'dır. $G$ bir simit ise bu küme boştur.
:::

::: proof
$r = \dim T$ ve $\alpha \in \Phi$ olsun. $U_\alpha = \{ t \in T : e^\alpha(t) = 1 \}$ grubu kapalıdır ve boyutu $r - 1$'dir. Bağlantılı olmayabilir. $S_\alpha$ birim bileşeni, Lie cebiri $\{ H \in \mathfrak{t} : \alpha(H) = 0 \}$ olan bir simittir. $K_\alpha = Z_G(S_\alpha)$ olsun. @thm:mtor-centralizer gereğince bağlantılıdır. Bir kök, ancak ve ancak $\alpha$'nın bir katı ise $S_\alpha$'nın Lie cebiri üzerinde $0$'dır ve @prop:mtor-roots-a9 gereğince bunlar $\pm\alpha$'dır. Demek ki $K_\alpha$'nın karmaşıklaştırılmış Lie cebiri $\mathfrak{t}_{\mathbb{C}} \oplus \mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha}$'dır ve $\dim K_\alpha = r + 2$'dir.

$s \in U_\alpha$ olsun. O zaman $\operatorname{Ad}(s)$ bu Lie cebiri üzerinde birim dönüşümdür. Demek ki $s$, ondaki bütün $X$'ler için $\exp X$ ile, buradan da bağlantılı $K_\alpha$ grubuyla değişmelidir (@lem:lgp-generated). Demek ki
$$ G/K_\alpha \times U_\alpha \to G , \qquad (gK_\alpha, s) \mapsto gsg^{-1} $$ {#eq:mtor-singular-map}
dönüşümü iyi tanımlıdır ve pürüzsüzdür. Soldaki uzay kompakttır ve boyutu şudur:
$$ (\dim G - r - 2) + (r - 1) = \dim G - 3 . $$
@thm:mtor-conjugacy gereğince her tekil eleman $s \in T$ ile $gsg^{-1}$'dir ve $s$ de tekildir. @lem:mtor-regular gereğince bir $\alpha$ için $s \in U_\alpha$'dır. Tersine, görüntülerin bütün noktaları tekildir. Demek ki tekil küme, $\alpha \in \Phi$ için görüntülerin birleşimidir. Kompakt kümelerin görüntüleri kapalıdır ve daha küçük bir boyuttan gelen bir görüntünün ölçüsü $0$'dır (@prop:pou-mini-sard).
:::

::: example ex:mtor-singular (İki tekil küme)
*$SU(2)$.* Burada $\alpha = 2\theta$ ve $U_\alpha = \{I, -I\}$'dır. $S_\alpha$ grubu aşikârdır ve $K_\alpha = G$'dir. Demek ki tekil küme $\pm I$ olmak üzere iki noktadan oluşur ve $0 = 3 - 3$'tür.

*$SU(3)$.* $\alpha = \theta_1 - \theta_2$ için $U_\alpha$ grubu $\operatorname{diag}(z, z, z^{-2})$ matrislerinden oluşur. Bir çemberdir ve $K_\alpha \cong U(2)$'dir. $G/K_\alpha$ uzayı, boyutu $4$ olan karmaşık projektif düzlemdir. Demek ki tekil matrisler en az iki özdeğeri eşit olanlardır ve boyutu $5 = 8 - 3$ olan bir küme oluştururlar. $T$ simidinde tekil elemanlar üç çember oluşturur (@fig:mtor-singular).
:::

::: figure fig:mtor-singular {fig=g12-mtor-singular width=0.95}
Solda: $SU(2) = S^3$'ün tekil kümesinin iki noktası vardır; bunlar, $S^3$'ün resimdeki parçasının kutuplarıdır. Sağda: $SU(3)$'ün, açıları $\theta_1$ ve $\theta_2$ olan maksimal simidi, kenarları yapıştırılmış bir kare olarak. Üç eğri, $\theta_1 = \theta_2$, $\theta_2 = \theta_3$ ve $\theta_1 = \theta_3$ tekil elemanlarıdır. Bunlar merkezin üç elemanında kesişir.
:::

Koboyutun $3$ olması önemlidir. Koboyutu $2$ olan bir küme, $\mathbb{R}^3$'te bir doğrunun yaptığı gibi, bir ilmeğin bir noktaya büzülmesini engelleyebilir. Koboyutu $3$ olan bir küme engelleyemez. Demek ki düzenli elemanların kümesinin temel grubu $G$'ninkiyle aynıdır.

::: check chk:mtor-classical
1. $SO(5)$'in $R(\pi, 0)$ ve $R(\pi, \frac\pi2)$ elemanlarından hangileri düzenlidir?
2. $SO(3)$ için $S_\alpha$, $U_\alpha$ ve $K_\alpha$'yı ve tekil kümeyi bulun.
3. $SO(5)$ ve $Sp(2)$ için $\dim G$ ve $|W|$'yi karşılaştırın. Tablonun hangi sütunu iki grubun izomorf olmadığını gösterir?
:::
