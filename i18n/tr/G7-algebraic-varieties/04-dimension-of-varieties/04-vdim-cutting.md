---
title: "Bir hiperyüzeyle kesmek"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/04-vdim-cutting.md
source_hash: "bce11e53"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir denklem

$x^2 + y^2 + z^2 = 1$ küresini bir düzlemle, derecesi $2$ olan bir yüzeyle ve derecesi $3$ olan bir yüzeyle kesin. Her seferinde eğriler elde ederiz (@fig:vdim-cut). Derece, eğrilerin biçimini ve sayısını değiştirir, ama boyutu değiştirmez.

::: figure fig:vdim-cut {fig=g7-vdim-cut width=0.95}
Dereceleri $1$, $2$ ve $3$ olan yüzeylerle kesilen $x^2 + y^2 + z^2 = 1$ küresi: $z = \tfrac{3}{10}$, $z^2 = \tfrac14$ ve $4z^3 - 3z = \tfrac12(4x^3 - 3x)$. Gerçek bir resimde $z = 2$ düzlemi küreye değmez. $\mathbb{C}$ üzerinde ise ondan $x^2 + y^2 = -3$ eğrisini keser.
:::

::: theorem thm:vdim-hypersurface (Bir hiperyüzeyle kesmek) {lean="none: Mathlib has Krull's principal ideal theorem, but not its form for the components of V(f) in an irreducible variety with their dimension r - 1"}
1. $X$, boyutu $r$ olan indirgenemez bir kuazi projektif varyete ve $f \in \mathcal{O}_X(X)$, $f \ne 0$ olsun. O zaman $V(f) = \{ p \in X : f(p) = 0 \}$'ın her bileşeninin boyutu $r - 1$'dir. $X$ afin ise $V(f)$ yalnızca $f$, $k[X]$'in bir tersinir elemanı ise boştur.
2. $X \subseteq \mathbb{P}^n$, boyutu $r$ olan indirgenemez bir projektif varyete ve $F$, derecesi en az $1$ olan ve $X$ üzerinde özdeş olarak $0$ olmayan bir form olsun. $r \ge 1$ ise $X \cap V(F)$ boş değildir ve saf boyutu $r - 1$'dir. $r = 0$ ise boştur.
:::

::: proof
*1\. madde.* $W$, $V(f)$'nin bir bileşeni olsun ve $W$ ile kesişen bir $U$ afin açık kümesi seçin. O zaman @eq:vdim-open-chains gereğince $W \cap U$, $V(f) \cap U$'nun bir bileşenidir ve boyutu $W$'ninkiyle aynıdır. $U$, $X$ içinde yoğun olduğundan $f$ fonksiyonu $U$ üzerinde özdeş olarak $0$ değildir (@lem:mrat-continuous). Demek ki $X = U$ afin olsun. $W$ bileşeni, $k[X]$ tamlık bölgesinin $(f)$ üzerinde minimal olan bir $\mathfrak{p}$ asal idealine aittir. Burada $f$ ne $0$'dır ne de tersinirdir. Krull esas ideal teoremi gereğince $\mathfrak{p}$'nin yüksekliği $1$'dir (A7, @prop:kpit-principal-prime). Şimdi $\operatorname{ht} \mathfrak{p} + \dim k[X]/\mathfrak{p} = \dim k[X]$'tir (A7, @prop:nlst-catenary), dolayısıyla $\dim W = r - 1$ olur. Son iddia Nullstellensatz'dır: $V(f) = \emptyset$ ise $f$ hiçbir maksimal idealin içinde değildir.

*2\. madde, boyut.* $W$, $X \cap V(F)$'nin bir bileşeni ve $x_j$, $W$ üzerinde özdeş olarak $0$ olmayan bir koordinat olsun. $X \setminus V(x_j)$ üzerinde $F/x_j^{\deg F}$ fonksiyonu regülerdir ve özdeş olarak $0$ değildir, sıfır kümesi ise $(X \cap V(F)) \setminus V(x_j)$'dir. 1\. madde gereğince $\dim W = r - 1$ elde ederiz.

*2\. madde, boş değildir.* $C(X) \subseteq \mathbb{A}^{n + 1}$ konisi indirgenemezdir ve boyutu $r + 1$'dir (@lem:vdim-cone). $F$ polinomu $C(X)$ üzerinde, orijinde sıfır olan, ama özdeş olarak sıfır olmayan bir fonksiyondur. $W$, sıfır kümesinin orijini içeren bir bileşeni olsun. 1\. madde gereğince boyutu $r$'dir. $r \ge 1$ ise $W$'nin orijinden başka bir noktası vardır ve bu, $X \cap V(F)$'nin bir noktasını verir. $r = 0$ ise $X$ tek bir noktadır ve $F$ orada $0$ değildir.
:::

1\. maddenin ispatı, $k[X]$ içindeki bütün maksimal asal ideal zincirlerinin aynı uzunlukta olmasını gerektirir. Esas ideal teoremi, $W$'nin $X$'in altında olabildiğince *büyük* olduğunu söyler. Bunu $\dim W$ sayısına ancak zincirlerin eşit uzunluğu dönüştürür.

::: corollary cor:vdim-many-equations (Birkaç denklem) {lean="none: Mathlib has the height bound of Krull, but not its form for the components of V(f_1, ..., f_m) in an irreducible variety"}
$X$ indirgenemez ve boyutu $r$ olsun.

1. $X$ kuazi projektif ve $f_1, \dots, f_m \in \mathcal{O}_X(X)$ ise $V(f_1, \dots, f_m) \subseteq X$'in her bileşeninin boyutu en az $r - m$'dir.
2. $X \subseteq \mathbb{P}^n$ projektif ve $F_1, \dots, F_m$ dereceleri en az $1$ olan formlar ise $X \cap V(F_1, \dots, F_m)$'nin her bileşeninin boyutu en az $r - m$'dir. $m \le r$ ise bu küme boş değildir.
:::

::: proof
$m$ üzerinde tümevarım; $m = 0$ için ispatlanacak bir şey yoktur. $W$, $m$ denklemin ortak sıfır kümesinin bir bileşeni olsun. İlk $m - 1$ denklemin sıfır kümesinin bir $W'$ bileşeninin içindedir ve $\dim W' \ge r - m + 1$'dir. Şimdi $W$, son denklemin $W'$ üzerindeki sıfır kümesinin bir bileşenidir. Demek ki $W = W'$ ya da @thm:vdim-hypersurface gereğince $\dim W = \dim W' - 1$ olur. Bu, iki maddedeki sınırdır. $X$ projektif ve $m \le r$ ise tümevarımla bir $W'$ vardır ve $\dim W' \ge 1$'dir. Demek ki son formun $W'$ üzerinde bir sıfırı vardır.
:::

$X = \mathbb{P}^n$ için bu, $n + 1$ değişkenli, pozitif dereceli $n$ formun her zaman $0$'dan başka bir ortak sıfırı olduğunu söyler. Örneğin $\mathbb{P}^2$ içindeki iki $V(F)$ ve $V(G)$ eğrisi her zaman kesişir. Denklem sayısı için bir alt sınır da verir: $\mathbb{P}^3$ ya da $\mathbb{A}^3$ içindeki bir eğri en az iki denklem gerektirir.

## İki alt varyete

Doğrusal cebirde $k^n$ içindeki, boyutları $r$ ve $s$ olan iki alt uzayın kesişiminin boyutu en az $r + s - n$'dir. Varyeteler için aynı sınır geçerlidir. Bir hüner, $X$, $Y$ ikilisinin yerine tek bir varyete koyar: $X \cap Y$ kesişimi, $X \times Y$'nin köşegenle kesişimiyle aynıdır. @fig:vdim-diagonal bunu bir doğru üzerindeki sonlu kümeler için gösterir.

::: figure fig:vdim-diagonal {fig=g7-vdim-diagonal width=0.55}
Bir doğrunun, iki eksenin $X$ ve $Y$ alt kümeleri olarak çizilmiş iki sonlu alt kümesi. $X \times Y$'nin köşegen üzerindeki noktaları $X \cap Y$'nin noktalarına aittir.
:::

::: theorem thm:vdim-intersection (Bir kesişimin boyutu) {lean="none: Mathlib has no reduction to the diagonal for varieties and no dimension of a product, so the dimension of an intersection has no statement there"}
$X$ ve $Y$, $\mathbb{A}^n$'nin ya da $\mathbb{P}^n$'nin indirgenemez kapalı alt kümeleri ve $\dim X = r$, $\dim Y = s$ olsun.

1. $X \cap Y$'nin her bileşeninin boyutu en az $r + s - n$'dir.
2. $\mathbb{P}^n$ içinde $r + s \ge n$ ise $X \cap Y$ boş değildir.
:::

::: proof
*$\mathbb{A}^n$ içinde 1. madde.* $p \mapsto (p, p)$ dönüşümü, $X \cap Y$'den $X \times Y \subseteq \mathbb{A}^{2n}$'nin $x_1 - y_1 = 0, \dots, x_n - y_n = 0$ biçimindeki $n$ denklemle verilen alt kümesine bir izomorfizmadır. @prop:vdim-product gereğince $X \times Y$ varyetesi indirgenemezdir ve boyutu $r + s$'dir. Demek ki iddia @cor:vdim-many-equations olur.

*$\mathbb{P}^n$ içinde 1. madde.* $X \cap Y$'nin bir $W$ bileşeni bir $U_j \cong \mathbb{A}^n$ ile kesişir. Orada $W \cap U_j$, $X \cap U_j$ ile $Y \cap U_j$'nin kesişiminin bir bileşenidir. Bu iki küme indirgenemezdir ve $U_j$ içinde kapalıdır, boyutları $r$ ve $s$'dir.

*2\. madde.* $\mathbb{A}^{n + 1}$ içindeki $C(X)$ ve $C(Y)$ konileri indirgenemezdir, boyutları $r + 1$ ve $s + 1$'dir ve ikisi de orijini içerir. 1\. madde gereğince $C(X) \cap C(Y)$'nin orijini içeren bir bileşeninin boyutu en az $(r + 1) + (s + 1) - (n + 1) \ge 1$'dir. Demek ki başka bir nokta içerir ve bu, $X \cap Y$'nin bir noktasını verir.
:::

::: pitfall pit:vdim-ambient (Çevreleyen uzay önemlidir)
2\. madde $\mathbb{A}^n$ içinde yanlıştır: paralel doğruları düşünün. $\mathbb{P}^2$'nin yerine $\mathbb{P}^1 \times \mathbb{P}^1$ yüzeyini koyarsak da yanlıştır; orada $p \ne q$ için $\{ p \} \times \mathbb{P}^1$ ve $\{ q \} \times \mathbb{P}^1$ doğruları ayrıktır. Demek ki $\mathbb{P}^1 \times \mathbb{P}^1$, $\mathbb{P}^2$'ye izomorf değildir. Kötü bir noktası olan bir varyetede 1. madde bile yanlış olabilir (@exr:vdim-two-surfaces).
:::

Sınır her zaman bir eşitlik değildir. $\mathbb{P}^3$ içindeki $z = 0$ ve $w = 0$ düzlemleri, sınırın söylediği gibi, bir doğruda kesişir. $Y = X$ ise $X \cap Y$'nin boyutu $r$'dir ve sınır yalnızca $2r - n$ verir.

::: check chk:vdim-cutting
1. $X = V(xy) \subseteq \mathbb{A}^2$ ve $f = x$ olsun. $V(f) \subseteq X$'in boyutu nedir? @thm:vdim-hypersurface teoreminin hangi varsayımı sağlanmaz?
2. $X$ indirgenemez, projektif ve boyutu $2$ olsun, $F$ ve $G$ de pozitif dereceli formlar olsun. $X \cap V(F, G)$ boş olabilir mi? Bir eğri olabilir mi?
3. $\mathbb{P}^4$ içindeki iki indirgenemez yüzeyin bir ortak noktası vardır. Bu, onların tek ortak noktası olabilir mi? $\mathbb{P}^3$ içindeki iki indirgenemez yüzeyin yalnız bir ortak noktası olabilir mi?
:::
