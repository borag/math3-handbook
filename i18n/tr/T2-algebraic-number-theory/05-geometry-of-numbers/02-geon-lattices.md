---
title: "Kafesler"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/02-geon-lattices.md
source_hash: "16c1df8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tabanlar ve eş hacim

::: definition def:geon-lattice ($\mathbb{R}^n$'de kafes)
$v_1, \dots, v_n$, $n \geq 1$ olmak üzere, $\mathbb{R}^n$ vektör uzayının bir tabanı olsun. Şu küme
$$ \Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n = \{ a_1v_1 + \dots + a_nv_n : a_1, \dots, a_n \in \mathbb{Z} \} $$
bir **Öklid kafesi**dir (Euclidean lattice) ya da kısaca $\mathbb{R}^n$'de bir kafestir. $v_1, \dots, v_n$ vektörleri $\Lambda$ *kafesinin bir tabanı*dır.
:::

::: lean def:geon-lattice
:::

$B$, sütunları $v_1, \dots, v_n$ olan matris olsun. O zaman $\det B \neq 0$ ve $\Lambda = B\mathbb{Z}^n$'dir. Demek ki her kafes, $\mathbb{Z}^n$ standart kafesinin tersinir bir doğrusal dönüşüm altındaki görüntüsüdür. Bir kafesin birçok tabanı vardır.

::: proposition prop:geon-bases (Bir kafesin iki tabanı) {lean="none: Mathlib has no lemma that two bases give the same lattice exactly when they differ by an integer matrix of determinant 1 or -1"}
$B$ ve $B'$ tersinir gerçek $n \times n$ matrisler olsun. O zaman $B\mathbb{Z}^n = B'\mathbb{Z}^n$ ancak ve ancak $\det U = \pm1$ olan bir $U$ tam sayı matrisi için $B' = BU$ ise geçerlidir. Demek ki $\lvert\det B\rvert$, bir kafesin bütün tabanları için aynı sayıdır.
:::

İspat @exr:geon-bases alıştırmasıdır. Önerme gereğince sıradaki tanım tabana bağlı değildir.

::: definition def:geon-covolume (Eş hacim)
$\Lambda = B\mathbb{Z}^n$ **kafesin eş hacmi** (covolume of a lattice), $\operatorname{covol}(\Lambda) = \lvert\det B\rvert$ sayısıdır.
:::

::: lean def:geon-covolume
:::

Eş hacmin geometrik bir anlamı vardır. Bir $v_1, \dots, v_n$ tabanının *hücre*si şu paralelyüzdür:
$$ P = \{ t_1v_1 + \dots + t_nv_n : 0 \leq t_i < 1 \} = B\,[0, 1)^n . $$
Hacmi $\lvert\det B\rvert$'dir (N2, @thm:linear-change-volume). $t_i$'ler gerçek olmak üzere bir $x = \sum t_iv_i$ vektörü, $\lambda \in \Lambda$ ve $p \in P$ ile tek bir biçimde $\lambda + p$ olarak yazılabilir; bu, $\lambda = \sum \lfloor t_i \rfloor v_i$ ile olur. Başka bir deyişle şu geçerlidir:
$$ \mathbb{R}^n \text{, şu ayrık kümelerin birleşimidir: } \lambda + P, \quad \lambda \in \Lambda . $$ {#eq:geon-tiling}
Demek ki eş hacim, her kafes noktasına düşen uzay hacmidir. @fig:geon-bases içinde tek bir kafesin, alanları aynı olan iki farklı hücresi vardır.

::: figure fig:geon-bases {fig=t2-geon-bases width=0.8}
Tabanı $(2, 1)$, $(-1, 2)$ olan kafes ve onun alanı $5$ olan hücresi. Uzun $(3, 4)$ ve $(4, 7)$ vektörleri başka bir tabandır, çünkü geçiş matrisinin satırları $2, 3$ ve $1, 2$, determinantı $1$'dir. İnce hücrenin alanı da aynıdır: $3 \cdot 7 - 4 \cdot 4 = 5$.
:::

## Ayrık alt gruplar

Bir vektörler grubu, bir idealin görüntüsü gibi, çoğu zaman bir taban olmadan verilir. Sıradaki teorem bir kafesi noktalarının uzaklıklarından tanır. $\mathbb{R}^n$'nin bir $\Gamma$ alt grubuna, her yuvar $\Gamma$'nın yalnızca sonlu sayıda noktasını içerdiğinde *ayrık* diyoruz. $0$ çevresindeki tek bir yuvarın $\Gamma$'nın $0$ dışında hiçbir noktasını içermemesi yeter. Çünkü o zaman $\Gamma$'nın iki noktası arasındaki uzaklık en az bu yuvarın yarıçapı olan $\varepsilon$'dur ve sınırlı bir küme böyle noktalardan yalnızca sonlu sayıda içerir.

::: theorem thm:geon-discrete (Ayrık alt gruplar) {lean="none: this library has only one direction, for lattices of full rank"}
$\mathbb{R}^n$'nin bir $\Gamma$ alt grubu, ancak ve ancak $0 \leq r \leq n$ olmak üzere doğrusal bağımsız $v_1, \dots, v_r$ vektörleri için $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$ ise ayrıktır. Demek ki $\mathbb{R}^n$'deki kafesler, $\mathbb{R}^n$'yi geren ayrık alt gruplardır.
:::

::: proof
Bağımsız vektörlerle $\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$ olduğunu varsayalım. Bunları, matrisi $B$ olan bir $\mathbb{R}^n$ tabanına genişletin. $\gamma = a_1v_1 + \dots + a_rv_r$ noktasının koordinatları $B^{-1}\gamma = (a_1, \dots, a_r, 0, \dots, 0)$'dır. $\gamma$ verilen bir yuvardaysa $B^{-1}\gamma$'nın bileşenleri sınırlıdır. Demek ki $a_i$ tam sayıları için sonlu sayıda seçim vardır ve $\Gamma$ ayrıktır.

Tersine, $\Gamma$ ayrık olsun ve $r$, gerdiği uzayın boyutu olsun. $\Gamma$'yı $r$ bağımsız vektörün ürettiğini $r$ üzerinde tümevarımla ispatlıyoruz. $r = 0$ ise $\Gamma = \{0\}$'dır ve vektörlerin listesi boştur. $r \geq 1$ olsun. $\Gamma$'nın gerdiği uzayın, $\Gamma$'nın elemanlarından oluşan bir $w_1, \dots, w_r$ tabanı vardır. $V$, $w_1, \dots, w_{r-1}$'in gerdiği uzay olsun. $\Gamma \cap V$ grubu ayrıktır ve $V$'yi gerer, dolayısıyla tümevarım gereğince bağımsız $v_i$'lerle $\mathbb{Z}v_1 + \dots + \mathbb{Z}v_{r-1}$'dir. Her $\gamma \in \Gamma$, $t_i$ ve $s$ gerçek sayılarıyla şu biçimdedir:
$$ \gamma = t_1v_1 + \dots + t_{r-1}v_{r-1} + s\,w_r $$ {#eq:geon-discrete-coordinates}
Bütün $i$'ler için $0 \leq t_i < 1$ ve $0 < s \leq 1$ olan $\gamma \in \Gamma$'ları düşünün. Bunlar sınırlı bir kümededir, dolayısıyla sonlu sayıdadır. $w_r$ vektörü bunlardan biridir. Demek ki $s$'si en küçük olan birini seçebiliriz. Ona $v_r$ deyin ve $s_0 > 0$ onun $s$ değeri olsun.

$v_1, \dots, v_r$ vektörleri bağımsızdır, çünkü $s_0 \neq 0$'dır. $\Gamma$'yı ürettiklerini gösteriyoruz. $\gamma \in \Gamma$, @eq:geon-discrete-coordinates eşitliğindeki gibi olsun ve $\lfloor s/s_0 \rfloor v_r$'yi çıkarın. Yeni son koordinat $[0, s_0)$ aralığındadır. Sonra öteki koordinatlar $[0, 1)$ aralığına gelecek biçimde $v_1, \dots, v_{r-1}$'in tam sayı katlarını çıkarın. Elde edilen $\gamma'$, $\Gamma$'dadır. Son koordinatı $0$'dır, çünkü pozitif bir son koordinat $s_0$'ın seçimiyle çelişirdi. Demek ki $\gamma' \in \Gamma \cap V$, $\mathbb{Z}v_1 + \dots + \mathbb{Z}v_{r-1}$'dedir ve $\gamma$, $\mathbb{Z}v_1 + \dots + \mathbb{Z}v_r$'dedir.

Son cümle için: $r = n$, ancak ve ancak $\Gamma$, $\mathbb{R}^n$'yi gererse geçerlidir.
:::

::: example ex:geon-not-discrete (Yoğun bir grup)
$\mathbb{R}$'deki $\mathbb{Z} + \mathbb{Z}\sqrt2$ grubunu, $\mathbb{R}$ üzerinde doğrusal bağımsız olmayan iki vektör üretir. Ayrık değildir. $\sqrt2 - 1 = 0.41\ldots$'in kuvvetleri gruptadır ve $0$'a yakınsar. Bu, @fig:nfld-real-dense şeklinin üst kısmıdır.
:::

## Alt kafesler

::: proposition prop:geon-index (Bir alt kafesin eş hacmi) {lean="none: Mathlib has no lemma that the covolume of a sublattice is the index times the covolume of the lattice, and the proof through a change of basis is long"}
$\Lambda$, $\mathbb{R}^n$'de bir kafes ve $\Lambda'$, $\Lambda$'nın sonlu $m$ indeksli bir alt grubu olsun. O zaman $\Lambda'$ bir kafestir ve şu geçerlidir:
$$ \operatorname{covol}(\Lambda') = m \operatorname{covol}(\Lambda) . $$
Tersine, $\Lambda' \subseteq \Lambda$ kafesler ise indeks sonludur.
:::

İspat @exr:geon-index alıştırmasıdır. Bir alt kafesi çoğu zaman bir denklik tanımlar ve o zaman indeks, kalanların bir sayımıdır.

::: example ex:geon-congruence (Bir denklikten elde edilen kafes)
$m \geq 1$ ve $u$ tam sayılar olsun. $y \equiv ux \pmod m$ olan $(x, y) \in \mathbb{Z}^2$ çiftleri, örten $\mathbb{Z}^2 \to \mathbb{Z}/m\mathbb{Z}$, $(x, y) \mapsto y - ux$ homomorfizmasının çekirdeğidir. Demek ki indeksi $m$ ve eş hacmi $m$ olan bir kafestirler. Bir taban $(1, u)$, $(0, m)$'dir.
:::

::: check chk:geon-lattices
1. $(1, 2)$, $(3, 4)$, $\mathbb{Z}^2$'nin bir tabanı mıdır? Değilse ürettikleri kafesin indeksi nedir?
2. $\Gamma$, $\mathbb{R}^2$'de $(1, 0)$, $(0, 1)$ ve $(\frac12, \frac12)$'nin ürettiği grup olsun. Bir kafes olduğunu gösterin ve eş hacmini bulun.
3. $\mathbb{R}$'nin hangi alt grupları ayrıktır?
:::
