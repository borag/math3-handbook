---
title: "Ayrışık sistemler"
source: content/N16-ergodic-theory/10-ergodic-decomposition/07-edc-joinings.md
source_hash: "4f443a89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki sistemin her zaman en az bir birleştirmesi vardır: çarpım (@def:orn-joining). Bazı çiftler için başkası yoktur.

::: definition def:edc-disjoint (Ayrışık sistemler)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ sistemlerinin biricik birleştirmesi $\mu \times \nu$ ise bunlara **ayrışık sistemler** (disjoint systems) denir.
:::

Bu kısımda $Y$, $X$'in bir çarpanı olmayabilir, dönüşümler tersinir olmayabilir ve uzaylar standart olmayabilir.

::: theorem thm:edc-disjoint (Ayrışık sistemlerin iki durumu)
1. Bir olasılık uzayının birim dönüşümü her ergodik sistemden ayrışıktır.
2. Ayrık spektrumlu bir sistem her zayıf karıştırıcı sistemden ayrışıktır.
:::

::: proof
$\lambda$ bir birleştirme olsun. $f \in L^2(\mu)$ için $g \mapsto \int \overline{f(x)} \, g(y) \, d\lambda$ dönüşümü, $\lambda$'nın izdüşümleri $\mu$ ve $\nu$ olduğundan, $L^2(\nu)$ üzerinde, normu en çok $\lVert f \rVert$ olan sınırlı doğrusal bir fonksiyoneldir. Demek ki şu eşitliği sağlayan yalnız bir $Pf \in L^2(\nu)$ vardır:
$$ \int f(x) \, \overline{g(y)} \, d\lambda(x, y) = \int (Pf) \, \overline{g} \, d\nu \qquad \text{her fonksiyon için: } g \in L^2(\nu) . $$ {#eq:edc-coupling-operator}
$P$ dönüşümü doğrusaldır, $\lVert Pf \rVert \le \lVert f \rVert$'dir ve $g = 1$ ile $\int Pf \, d\nu = \int f \, d\mu$'dür. $T \times S$, $\lambda$'yı koruduğundan $\langle P U_T f, U_S g \rangle = \langle Pf, g \rangle$, yani $U_S^* P U_T = P$'dir.

*Özfonksiyonlar özfonksiyonlara gider.* $\lvert a \rvert = 1$ ile $U_T f = af$ olsun. O zaman $a U_S^* Pf = Pf$'dir. $a U_S^*$ operatörü, $\overline{a} U_S$ büzülmesinin eşlenik operatörüdür. @lem:bkh-fixed gereğince aynı zamanda $\overline{a} U_S Pf = Pf$'dir, dolayısıyla $U_S Pf = a Pf$'dir.

*$Pf$ fonksiyonu sabittir.* 1. maddede her $f \in L^2(\mu)$ için $U_T f = f$'dir. Demek ki $Pf$ değişmezdir ve $S$ ergodik olduğundan sabittir. 2. maddede $f$, $T$'nin bir özfonksiyonu olsun. O zaman $Pf$, $0$'dır ya da $S$'nin bir özfonksiyonudur. Demek ki @thm:wmx-eigenfunctions gereğince sabittir. İki durumda da $Pf = \int f \, d\mu$'dür. Bu eşitlik $f$'ye göre doğrusal ve süreklidir. 2. maddede özfonksiyonlar yoğun bir alt uzay gerer, dolayısıyla eşitlik bütün $f \in L^2(\mu)$ için geçerlidir.

$f = 1_A$ ve $g = 1_C$ ile, bütün $A \in \mathcal{B}$ ve $C \in \mathcal{C}$ için $\lambda(A \times C) = \mu(A) \nu(C)$ elde ederiz. Demek ki $\lambda = \mu \times \nu$'dür.
:::

::: example ex:edc-rotation-joinings (Bir dönmenin kendisiyle bütün birleştirmeleri)
$R$, çemberin irrasyonel bir dönmesi ve $\lambda$, $R$'nin kendisiyle bir birleştirmesi olsun. $(x, x') \mapsto (x, x' - x)$ dönüşümü $R \times R$'yi $R \times \mathrm{id}$'ye götürür. $\lambda$'yı da $R$ ile, $(\mathbb{T}, P)$ üzerindeki birim dönüşümün bir birleştirmesine götürür; burada $P$, $x' - x$'in dağılımıdır. Teoremin 1. maddesi gereğince bu, $m \times P$'dir. Demek ki $\lambda = \int \lambda_c \, dP(c)$'dir; burada $\lambda_c$, düzgün $x$ için $(x, x + c)$'nin dağılımıdır. $\lambda_c$ ölçüsü, eğimi $1$ olan bir tek doğru üzerinde yaşar (@fig:edc-disjoint). $R$'nin bir kopyası olduğundan ergodiktir. Çarpım, $P = m$ durumudur. Çarpım ergodik değildir.
:::

::: figure fig:edc-disjoint {fig=n16-edc-disjoint width=0.95 panels=2}
Sol: irrasyonel bir dönmenin kendisiyle birleştirmeleri. Eğimi $1$ olan her doğru bir $\lambda_c$ ergodik birleştirmesini taşır ve her birleştirme bunların bir ortalamasıdır. Sağ: dönmenin zayıf karıştırıcı bir dönüşümle bir birleştirmesi. Yalnızca çarpım vardır.
:::

Entropi üçüncü bir durum verir. Entropisi $0$ olan bir sistem her K-otomorfizmadan ayrışıktır (@def:orn-k). İspat için de la Rue'ye bakın [@delarue2006, Teorem 3.6]; @exr:edc-zero-entropy Bernoulli kaydırmalarını ele alır. Ayrışık iki sistemin nokta dışında ortak bir çarpanı yoktur (@exr:edc-common-factor). Karşıtı yanlıştır [@delarue2006, Önerme 3.4].

::: check chk:edc-joinings
1. İrrasyonel bir dönme, ikiye katlama dönüşümünden ayrışık mıdır?
2. Uzunlukları $2$ ve $3$ olan, eşit ağırlıklı döngüler ayrışık mıdır? Uzunlukları $2$ ve $4$ olan döngüler ayrışık mıdır?
3. 2\. maddenin ispatı, bir tek irrasyonel dönmenin iki kopyası için nerede bozulur?
:::
