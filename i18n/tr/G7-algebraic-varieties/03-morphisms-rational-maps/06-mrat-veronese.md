---
title: "Veronese gömmesi"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/06-mrat-veronese.md
source_hash: "d8b191e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir hiperdüzlem kesitini anlamak, derecesi $d$ olan bir hiperyüzeyle alınan bir kesiti anlamaktan daha kolaydır. Veronese gömmesi ikincisini birincisine dönüştürür: $d$ dereceli bütün tek terimlileri yeni koordinatlar olarak kullanır.

Bir $\alpha = (\alpha_0, \dots, \alpha_n)$ üs vektörü için $x^\alpha = x_0^{\alpha_0} \cdots x_n^{\alpha_n}$ yazın ve $|\alpha|$, elemanlarının toplamı olsun. $|\alpha| = d$ olan $\binom{n + d}{n}$ tek terimli vardır. $N = \binom{n + d}{n} - 1$ olsun ve $\mathbb{P}^N$'nin $z_\alpha$ koordinatlarının indisleri $|\alpha| = d$ olan vektörler olsun.

::: proposition prop:mrat-veronese (Veronese gömmesi) {lean="none: Mathlib has no Veronese map of projective spaces, and the isomorphism onto its image needs morphisms of quasi-projective varieties that Mathlib does not have"}
$d \ge 1$ olsun. Şu dönüşümü alın:
$$ \nu_d : \mathbb{P}^n \to \mathbb{P}^N , \qquad \nu_d([x]) = [x^\alpha]_{|\alpha| = d} $$ {#eq:mrat-veronese}
Bu, $\mathbb{P}^n$'den, denklemleri aşağıdakiler olan $V$ projektif varyetesinin üzerine bir izomorfizmadır:
$$ z_\alpha z_\beta = z_\gamma z_\delta \quad \text{şu koşulu sağlayan bütün } \alpha, \beta, \gamma, \delta \text{ için: } \alpha + \beta = \gamma + \delta . $$ {#eq:mrat-veronese-equations}
:::

::: proof
$x_i^d$ kuvvetlerinin ortak sıfırı yoktur, dolayısıyla @prop:mrat-forms gereğince $\nu_d$ bir morfizmadır. $\alpha + \beta = \gamma + \delta$ ise $x^\alpha x^\beta = x^\gamma x^\delta$ olduğundan görüntüsü $V$'nin içindedir. $e_i$, $x_i$'nin üs vektörü olsun.

*Bir $z_{de_i}$ koordinatı $0$ değildir.* $z \in V$ olsun. $z_\alpha \ne 0$ olan bütün $\alpha$'lar arasında, olabilecek en büyük $\alpha_i$ elemanını taşıyan birini seçin; demek ki $\alpha_i \ge 1$'dir. $\alpha \ne de_i$ olduğunu varsayın. O zaman bir $j \ne i$ için $\alpha_j \ge 1$ olur. Şu denklem
$$ z_\alpha^2 = z_{\alpha + e_i - e_j}\, z_{\alpha - e_i + e_j} $$
$z_{\alpha + e_i - e_j} \ne 0$ olduğunu gösterir. Bu indisin elemanı daha büyüktür: $\alpha_i + 1$. Bu bir çelişkidir.

*Ters dönüşüm.* $V_i = \{ z \in V : z_{de_i} \ne 0 \}$ açık kümesi üzerinde şunu tanımlayın:
$$ \psi_i(z) = [\, z_{(d - 1)e_i + e_0} : \dots : z_{(d - 1)e_i + e_n} \,] \in \mathbb{P}^n . $$
İndisi $(d - 1)e_i + e_i$ olan koordinat $0$ olmadığından bu bir morfizmadır. $x_i \ne 0$ olmak üzere $z = \nu_d([x])$ ise $\psi_i(z) = [x_i^{d - 1}x_0 : \dots : x_i^{d - 1}x_n] = [x]$ olur.

Geriye $z \in V_i$ için $\nu_d(\psi_i(z)) = z$ olduğunu göstermek kalır. $c = z_{de_i}$ ve $x_j = z_{(d - 1)e_i + e_j}$ koyun. $|\beta| = m < d$ olsun. @eq:mrat-veronese-equations gereğince şu geçerlidir:
$$ z_{(d - m)e_i + \beta}\, x_j = c\, z_{(d - m - 1)e_i + \beta + e_j} , $$
çünkü indislerin toplamları çakışır. Bunu, $|\alpha| = d$ olan bir $x^\alpha$ tek terimlisinin birinciden sonraki her çarpanı için bir kez kullanırız ve $x^\alpha = c^{d - 1}z_\alpha$ elde ederiz. Demek ki $\nu_d(\psi_i(z)) = z$ olur. Bu nedenle $\nu_d$, $V$'nin üzerine bir birebir eşlemedir ve tersi, her $V_i$ üzerinde $\psi_i$ morfizmasıdır.
:::

$\nu_d$ dönüşümüne $d$ dereceli **Veronese gömmesi** (Veronese embedding) denir. $n = 2$ ve $d = 2$ için altı koordinat @fig:mrat-veronese içindeki tek terimlilerdir ve görüntü $\mathbb{P}^5$ içindeki *Veronese yüzeyidir*.

::: figure fig:mrat-veronese {fig=g7-mrat-veronese width=0.6}
$x, y, z$ değişkenli, derecesi $2$ olan altı tek terimli, üslerine göre yerleştirilmiştir. Orta noktaları aynı olan iki ikilinin çarpımları aynıdır. İşaretli ikililer $x^2 \cdot y^2 = (xy)^2$ ve $xz \cdot yz = xy \cdot z^2$ verir. Böyle altı denklem vardır ve bunlar Veronese yüzeyini tanımlar.
:::

## Hiperyüzeyler hiperdüzlemlere dönüşür

$F = \sum c_\alpha x^\alpha$, derecesi $d$ olan sıfırdan farklı bir form ve $H_F$, $\mathbb{P}^N$'nin $\sum c_\alpha z_\alpha = 0$ hiperdüzlemi olsun. O zaman şu geçerlidir:
$$ \nu_d(V(F)) = \nu_d(\mathbb{P}^n) \cap H_F . $$ {#eq:mrat-hyperplane-section}
Demek ki $\nu_d$, $\mathbb{P}^n \setminus V(F)$'yi $\mathbb{P}^N \setminus H_F$'nin kapalı bir alt kümesine götürür. Bir hiperdüzlemin tümleyeni $\mathbb{A}^N$'nin bir kopyasıdır. Bu nedenle $\mathbb{P}^n$ içindeki bir hiperyüzeyin tümleyeni afindir. Bu, kümenin genellikle tek bir standart parçanın içinde kalmadığı $\mathbb{P}^n$ koordinatlarında görünmez. @exr:mrat-complement bunun regüler fonksiyonlarını bulur.

::: example ex:mrat-veronese-degree (Konikler ve Veronese yüzeyinin derecesi)
@eq:mrat-hyperplane-section gereğince $\mathbb{P}^2$ içindeki her konik, Veronese yüzeyinin bir hiperdüzlem kesitidir. İki $H_F$ ve $H_G$ hiperdüzlemi yüzeyi, $F = 0$ ve $G = 0$ koniklerinin $p$ ortak noktaları için $\nu_2(p)$ noktalarında keser. $\mathbb{P}^5$ içindeki bir yüzeyin *derecesi*, genel konumdaki iki hiperdüzlemle ortak noktalarının sayısıdır. $\mathbb{C}$ üzerinde @ex:pvar-two-ellipses içindeki $x^2 + 4y^2 = 4z^2$ ve $4x^2 + y^2 = 4z^2$ elipslerinin tam olarak dört ortak noktası vardır; bunlar $x^2 = y^2 = \tfrac45z^2$ olan $[x : y : z]$ noktalarıdır. Bölüm 7, katlılıklarıyla sayarsak, ortak bileşeni olmayan iki koniğin her zaman dört ortak noktası olduğunu ispatlar. Demek ki Veronese yüzeyinin derecesi $4$'tür.
:::

Segre ve Veronese gömmeleri birbirine uyar. $\delta : \mathbb{P}^n \to \mathbb{P}^n \times \mathbb{P}^n$, $p \mapsto (p, p)$ köşegen dönüşümü olsun. O zaman $\sigma(\delta([x]))$, $(x_ix_j)$ simetrik matrisidir. Bunun elemanları derecesi $2$ olan tek terimlilerdir. Böylece @fig:mrat-square içindeki kareyi elde ederiz; burada $\iota$, $z_\alpha$ koordinatlarını simetrik bir matrise yazar. Demek ki $\nu_2(\mathbb{P}^n)$ görüntüsü, çarpan farkıyla, rankı $1$ olan simetrik matrislerin kümesidir ve $d = 2$ için @eq:mrat-veronese-equations denklemleri bunun $2 \times 2$ minörleridir.

::: figure fig:mrat-square {fig=g7-mrat-square width=0.72}
$M = (n + 1)^2 - 1$ olmak üzere, tek bir karede Segre ve Veronese gömmeleri. $\mathbb{P}^n$'den $\mathbb{P}^M$'ye giden iki yol da $[x]$'i $(x_ix_j)$ matrisine gönderir. $n = 1$ için bu, satırları $(x^2, xy)$ ve $(xy, y^2)$ olan matristir.
:::

## Rasyonel normal eğriler

$n = 1$ için $\nu_d$'nin görüntüsü şu eğridir:
$$ \{ [s^d : s^{d - 1}t : s^{d - 2}t^2 : \dots : t^d] : [s : t] \in \mathbb{P}^1 \} \subseteq \mathbb{P}^d . $$ {#eq:mrat-normal-curve}
$\mathbb{P}^d$ içinde bundan bir projektif dönüşümle ortaya çıkan bir eğriye **rasyonel normal eğri** (rational normal curve) denir. @prop:mrat-veronese gereğince $\mathbb{P}^1$'e izomorftur. $d = 2$ için bir koniktir, $xz = y^2$, ve $d = 3$ için burulmuş kübiktir (@def:pvar-twisted-cubic). $V$'nin denklemleri şu matrisin bütün $2 \times 2$ minörlerinin
$$ \begin{pmatrix} z_0 & z_1 & \dots & z_{d - 1} \\ z_1 & z_2 & \dots & z_d \end{pmatrix} $$
$0$ olduğunu söyler; burada $z_i$, $s^{d - i}t^i$'nin koordinatıdır. Bir $\sum c_iz_i = 0$ hiperdüzlemi eğriyle, $\sum c_is^{d - i}t^i$ ikili formunun $0$ olduğu yerde kesişir. Demek ki eğriyle en az bir, en çok $d$ noktada kesişir.

::: check chk:mrat-veronese
1. $\nu_3 : \mathbb{P}^2 \to \mathbb{P}^N$ için $N$ nedir ve hangi hiperyüzeyler hiperdüzlem kesitlerine dönüşür?
2. $\mathbb{P}^5$'in hangi hiperdüzlemi Veronese yüzeyini, $x = 0$ doğrusunun $\nu_2$ altındaki görüntüsünde keser?
3. $\mathbb{C}$ üzerinde burulmuş kübiğin kaç farklı noktası $z_0 = z_3$ düzleminin içindedir?
:::
