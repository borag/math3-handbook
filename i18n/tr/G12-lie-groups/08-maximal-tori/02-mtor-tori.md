---
title: "Simitler"
source: content/G12-lie-groups/08-maximal-tori/02-mtor-tori.md
source_hash: "9c42fcf3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simit derken, bir $r \ge 0$ için $U(1)^r$'ye izomorf olan bir Lie grubunu anlarız. @thm:gexp-abelian gereğince bunlar kompakt bağlantılı değişmeli Lie gruplarıdır. Aşikâr grup $r = 0$ olan simittir.

## Kafesler ve karakterler

$T$, Lie cebiri $r$ boyutlu $\mathfrak{t}$ olan bir simit olsun. @thm:gexp-abelian gereğince $\exp \colon \mathfrak{t} \to T$ dönüşümü, çekirdeği ayrık olan, $T$ üzerine bir homomorfizmadır. Üniter matrislerden oluşan bir grup için $\mathfrak{t}$'nin elemanlarının özdeğerleri sanaldır. Bu yüzden özdeğerlerin gerçek olduğu $i\mathfrak{t} \subset \mathfrak{t}_{\mathbb{C}}$ gerçek vektör uzayıyla çalışmak daha iyidir. Şunları koyun:
$$ X_*(T) = \{ H \in i\mathfrak{t} : \exp(2\pi iH) = e \} , \qquad X^*(T) = \{ \lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{, şu elemanların her biri için: } H \in X_*(T) \} . $$ {#eq:mtor-lattices}
Burada $i\mathfrak{t}^*$, $i\mathfrak{t}$ üzerinde gerçek değerler alan doğrusal $\lambda \colon \mathfrak{t}_{\mathbb{C}} \to \mathbb{C}$ dönüşümlerinin uzayıdır. $T = U(1)^r$ için birinci küme, elemanları tam sayı olan köşegen matrislerden oluşur. Demek ki $X_*(T)$'nin, aynı zamanda $i\mathfrak{t}$'nin bir tabanı olan bir $H_1, \dots, H_r$ tabanı vardır ve $X^*(T)$, $m_j = \lambda(H_j)$ değerleri tam sayı olan $\lambda$'ların kümesidir. $X_*(T)$'nin elemanlarına $T$'nin [eş karakter]{.idx}leri denir: böyle bir $H$, $U(1)$'den $T$'ye $e^{is} \mapsto \exp(isH)$ homomorfizmasını verir.

$\chi \colon T \to U(1)$ sürekli bir homomorfizma olsun. @thm:gexp-continuous-smooth gereğince pürüzsüzdür, dolayısıyla $\mathfrak{t}$ üzerinde sanal değerler alan doğrusal bir $\lambda$ dönüşümüyle, $H \in \mathfrak{t}$ için $\chi(\exp H) = e^{\lambda(H)}$'dir. $\lambda$'yı $\mathfrak{t}_{\mathbb{C}}$ üzerinde karmaşık doğrusal bir dönüşüme genişletiriz. O zaman $\lambda$, $i\mathfrak{t}$ üzerinde gerçektir. $H \in X_*(T)$ için $e^{2\pi i\lambda(H)} = \chi(e) = 1$ elde ederiz, dolayısıyla $\lambda \in X^*(T)$'dir. Tersine her $\lambda \in X^*(T)$ bu yolla bir homomorfizma verir. Onu $e^\lambda$ olarak yazarız. Demek ki
$$ e^\lambda(\exp H) = e^{\lambda(H)} \;\; (H \in \mathfrak{t}) , \qquad e^\lambda\Big( \exp\Big( 2\pi i \sum_j x_jH_j \Big) \Big) = e^{2\pi i(m_1x_1 + \dots + m_rx_r)} . $$ {#eq:mtor-character}
$X^*(T)$'nin elemanları $T$'nin tam [ağırlık]{.idx}larıdır ve $e^{\lambda + \mu} = e^\lambda e^\mu$'dür.

::: example ex:mtor-diagonal (Köşegen matrisler)
$T$, $U(n)$'deki köşegen matrislerin grubu olsun. O zaman $i\mathfrak{t}$ gerçek köşegen $H$ matrislerinden oluşur ve $j$ numaralı eleman için $\theta_j(H)$ yazarız. Demek ki $\exp(iH) = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$'dir. $X_*(T)$, elemanları tam sayı olan $H$'lerden oluşur. $X^*(T)$, $m_j$'ler tam sayı olmak üzere $m_1\theta_1 + \dots + m_n\theta_n$'lerden oluşur. $SU(n)$ için $H$'nin elemanlarının toplamı $0$'dır. O zaman $i\mathfrak{t}$ üzerinde $\theta_1 + \dots + \theta_n = 0$'dır, dolayısıyla farklı $m_j$ tam sayıları aynı ağırlığı verebilir.
:::

## Bir simidi üreten tek bir eleman

::: definition def:mtor-generator (Topolojik üreteç)
Bir $T$ simidinin bir $t$ elemanının $t^n$, $n \in \mathbb{Z}$, kuvvetlerinin kümesi $T$'de yoğun ise $t$'ye $T$'nin bir **topolojik üreteç**i (topological generator) denir.
:::

::: lean def:mtor-generator
:::

::: theorem thm:mtor-kronecker (Kronecker teoremi) {lean="none: Mathlib has no Kronecker theorem for tori"}
$T$ boyutu $r$ olan bir simit ve $x \in \mathbb{R}^r$ olmak üzere $t = \exp(2\pi i\sum_j x_jH_j)$ olsun.

1. $t$ elemanı, ancak ve ancak $X^*(T)$'deki her $\lambda \ne 0$ için $e^\lambda(t) \ne 1$ ise $T$'nin bir topolojik üretecidir. Bu, ancak ve ancak $1, x_1, \dots, x_r$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız ise geçerlidir.
2. Topolojik üreteç olmayan elemanlar, $T$'nin Haar ölçüsü için ölçüsü $0$ olan bir küme oluşturur. Özel olarak her simidin bir topolojik üreteci vardır ve topolojik üreteçler yoğundur.
:::

::: proof
*Madde 1.* $S$, $t$'nin kuvvetlerinin kümesinin kapanışı olsun. Bu kapalı bir alt gruptur. $\lambda \ne 0$ ile $e^\lambda(t) = 1$ ise $S$ üzerinde $e^\lambda = 1$'dir. Ama $e^\lambda$, $T$ üzerinde sabit değildir, dolayısıyla $S \ne T$'dir.

Şimdi $S \ne T$ olsun. $T/S$ grubu kompakt bağlantılı değişmeli bir Lie grubudur (@cor:gsub-quotient-group), dolayısıyla bir simittir. Aşikâr değildir, dolayısıyla $k \ge 1$ ile $U(1)^k$'ye izomorftur ve $U(1)$'e sabit olmayan sürekli bir homomorfizması vardır. Bunun $T \to T/S$ ile bileşkesi, $\lambda \ne 0$ ve $e^\lambda(t) = 1$ olan bir $e^\lambda$'dır.

@eq:mtor-character gereğince $e^\lambda(t) = 1$, $m_1x_1 + \dots + m_rx_r$'nin bir tam sayı olması demektir. En az biri $0$'dan farklı olan $m_j$ tam sayılarıyla böyle bir bağıntı, ancak ve ancak $1, x_1, \dots, x_r$ $\mathbb{Q}$ üzerinde doğrusal bağımlı ise vardır. Bunu görmek için rasyonel bir bağıntıyı ortak bir paydayla çarpın. Bu bağıntıda en az bir $x_j$'nin katsayısı $0$'dan farklıdır.

*Madde 2.* $\lambda \ne 0$ olsun. $e^\lambda \colon T \to U(1)$ dönüşümü örtendir, çünkü görüntüsü bağlantılıdır ve birden çok nokta içerir. $k = 1, 2, 3, \dots$ için $e^\lambda(c_k) = e^{2\pi i/k}$ olan bir $c_k$ seçin. $c_k\ker e^\lambda$ yan kümeleri ayrıktır ve $T$'nin ölçüsü değişmez olduğundan ölçüleri aynıdır. Toplam kütle $1$'dir, dolayısıyla $\ker e^\lambda$'nın ölçüsü $0$'dır. $X^*(T)$ kümesi sayılabilirdir. 1\. madde gereğince söz konusu küme, $\lambda \ne 0$ olan sayılabilir çokluktaki $\ker e^\lambda$ kümelerinin birleşimidir. Boş olmayan açık bir kümenin ölçüsü pozitiftir (@thm:lhaa-haar), dolayısıyla bir topolojik üreteç içerir.
:::

$r = 1$ için bu, çember üzerine bir olgudur: $e^{2\pi ix}$'in kuvvetleri, ancak ve ancak $x$ irrasyonel ise yoğundur. @fig:mtor-kronecker gizli bir bağıntının ne yaptığını gösterir.

::: figure fig:mtor-kronecker {fig=g12-mtor-kronecker width=1.0}
Karşılıklı kenarları yapıştırılmış bir kare olarak çizilen $U(1)^2$ simidinde $t$'nin ilk $200$ kuvveti. Solda: $x = (\sqrt2, \sqrt3)$, bir topolojik üreteç. Sağda: $x = (\sqrt2, \sqrt2 + \frac12)$. Burada $2x_1 - 2x_2$ bir tam sayıdır, dolayısıyla kuvvetler iki kapalı eğrinin üzerinde kalır.
:::

$t$ bir topolojik üreteç ise her $k \ne 0$ için $t^k$ da öyledir, çünkü $1, kx_1, \dots, kx_r$ de bağımsızdır. Bunu $k = 2$ için kullanacağız.

## Maksimal simitler

$G$ kompakt bir Lie grubu olsun. $G$'deki bir simit, $G$'nin simit olan kapalı bir alt grubudur.

::: definition def:mtor-maximal-torus (Maksimal simit)
$T \subseteq G$ bir simit olsun ve $G$'de, $T$'den başka $T$'yi içeren hiçbir simit bulunmasın. Böyle bir $T$ simidine **kompakt grubun maksimal simidi** (maximal torus of a compact group) denir; buradaki grup $G$'dir.
:::

::: lean def:mtor-maximal-torus
:::

::: proposition prop:mtor-maximal (Maksimal simitler ve maksimal değişmeli alt cebirler) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$G$ kompakt bir Lie grubu olsun.

1. $\mathfrak{a}$, $\mathfrak{g}$'nin maksimal değişmeli bir alt cebiri ise $\exp\mathfrak{a}$, $G$'nin, Lie cebiri $\mathfrak{a}$ olan bir maksimal simididir.
2. Bir $T \subseteq G$ simidi, ancak ve ancak $\mathfrak{t}$ $\mathfrak{g}$'nin maksimal değişmeli bir alt cebiri ise maksimaldir.
3. $G$'deki her simit bir maksimal simidin içindedir ve her $X \in \mathfrak{g}$ bir maksimal simidin Lie cebirindedir.
:::

::: proof
*Madde 1.* @lem:gexp-commuting gereğince $\exp\mathfrak{a}$ kümesi değişmeli bir alt gruptur ve bağlantılıdır. $A$ kapanışı kompakt bağlantılı değişmeli bir gruptur ve @thm:gsub-closed-subgroup gereğince bir Lie grubudur. Demek ki $A$ bir simittir. Lie cebiri değişmelidir ve $\mathfrak{a}$'yı içerir. $\mathfrak{a}$ maksimal olduğundan ikisi eşittir. Şimdi @thm:gexp-abelian gereğince $A = \exp\mathfrak{a}$'dır, dolayısıyla $\exp\mathfrak{a}$ kümesi zaten kapalıydı. Bir $T'$ simidi $A$'yı içeriyorsa Lie cebiri değişmelidir ve $\mathfrak{a}$'yı içerir, dolayısıyla $\mathfrak{a}$'dır. Buradan $T' = \exp\mathfrak{a} = A$'dır.

*Madde 2 ve 3.* $\mathfrak{t}$ maksimal değişmeli ise 1. madde gereğince $T = \exp\mathfrak{t}$ bir maksimal simittir. $T$, $G$'de herhangi bir simit olsun. $\mathfrak{t}$'yi içeren değişmeli alt cebirler arasından boyutu en büyük olan bir $\mathfrak{a}$ alın. Bu maksimal değişmelidir ve $T = \exp\mathfrak{t} \subseteq \exp\mathfrak{a}$'dır. Bu bir maksimal simittir. $T$'nin kendisi maksimal ise $T = \exp\mathfrak{a}$ ve $\mathfrak{t} = \mathfrak{a}$'dır. $X \in \mathfrak{g}$ için $\mathfrak{t}$'nin yerine $\mathbb{R}X$ değişmeli alt cebirini kullanın.
:::

::: example ex:mtor-classical-tori (Klasik grupların simitleri)
Şu gruplar maksimal simittir:

- $U(n)$ ve $SU(n)$'de köşegen matrisler;
- $SO(2n)$ ve $SO(2n + 1)$'de $R(\theta_1, \dots, \theta_n)$ matrisleri;
- $Sp(n)$'de, elemanları $\mathbb{C} \subset \mathbb{H}$'de $e^{i\theta_1}, \dots, e^{i\theta_n}$ olan köşegen matrisler.

@prop:mtor-maximal gereğince, $\mathfrak{t}$ ile değişmeli olan bir $X \in \mathfrak{g}$ matrisinin $\mathfrak{t}$'de olduğunu göstermek yeter. $U(n)$ ve $SU(n)$ için $D \in \mathfrak{t}$'nin elemanları birbirinden farklı olsun. $D$ ile değişmeli olan bir matris onun özuzaylarını korur, dolayısıyla köşegendir. $SO(m)$ için $D \in \mathfrak{t}$, koordinat düzlemlerini birbirinden farklı $\theta_j > 0$ hızlarıyla döndürsün. O zaman $X$, $D^2$'nin özuzaylarını korur; bunlar koordinat düzlemleri ve $m$ tek sayı ise son eksendir. Çarpık simetrik bir $2 \times 2$ matris $R(\theta)$'nın türevinin bir katıdır, çarpık simetrik bir $1 \times 1$ matris ise $0$'dır. Demek ki $X \in \mathfrak{t}$'dir. $Sp(n)$ için $D$'nin elemanları, birbirinden farklı $\theta_j > 0$ ile $i\theta_j$ olsun. $X$'in $p$ satırındaki ve $q$ sütunundaki elemanı $a, b \in \mathbb{C}$ olmak üzere $a + b\mathbf{j}$'dir. $\mathbf{j}i = -i\mathbf{j}$ olduğundan $DX = XD$ denklemi $\theta_pa = \theta_qa$ ve $\theta_pb = -\theta_qb$ der. Demek ki $b = 0$'dır ve $p \ne q$ için $a = 0$'dır.
:::

$\mathfrak{so}(3)$'ün parantezi vektörel çarpımdır, dolayısıyla iki eleman ancak ve ancak paralel ise değişmelidir. Buradan maksimal değişmeli alt cebirler doğrulardır ve $SO(3)$'ün maksimal simitleri, tek bir eksen çevresindeki dönmelerin gruplarıdır. @fig:mtor-tori bunlardan üçünü gösterir.

::: figure fig:mtor-tori {fig=g12-mtor-tori width=0.75}
$SO(3)$'ün üç maksimal simidi. $u$ birim vektörü çevresinde $\theta$ kadar bir dönme, yarıçapı $\pi$ olan bir yuvarın $\theta u$ noktası olarak çizilmiştir. Kürenin karşılıklı noktaları aynı dönmedir, dolayısıyla her çap kapalı bir eğridir. Bir $g$ dönmesi, $u$ ekseninin simidini $gu$ ekseninin simidine götürür.
:::

::: pitfall pit:mtor-four-group (Değişmeli bir grup hiçbir simidin içinde olmayabilir)
Determinantı $1$ olan dört $\operatorname{diag}(\pm1, \pm1, \pm1)$ matrisi $SO(3)$'ün değişmeli bir alt grubunu oluşturur. Bunlardan $I$ olmayan üçü, üç koordinat ekseni çevresinde $180^\circ$'lik dönmelerdir. $SO(3)$'ün bir maksimal simidi $180^\circ$'lik yalnız bir dönme içerir. Demek ki hiçbir simit bu grubu içermez ve aşağıdaki teoremler, bağlantılı olmayan değişmeli alt gruplar için geçerli değildir.
:::

::: check chk:mtor-tori
1. $(e^i, e^{2i})$, $U(1)^2$'nin bir topolojik üreteci midir? $e^i$, $U(1)$'in bir topolojik üreteci midir?
2. $SU(2)$'nin köşegen simidi için $X_*(T)$ ve $X^*(T)$'yi bulun.
3. Sonlu bir grubun ve bir simidin maksimal simitleri nelerdir?
:::
