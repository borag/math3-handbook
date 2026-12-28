---
title: Regüler değerler ve sınırlar
source: content/G9-differential-topology/01-sard-theorem/06-msrd-boundary.md
source_hash: "8d4ed993"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan itibaren bütün dönüşümler pürüzsüzdür ve Sard teoreminin G4'teki biçimi yeterlidir (@thm:pou-sard).

::: corollary cor:msrd-dense (Regüler değerler yoğundur) {lean="none: Mathlib has no regular values of maps between manifolds"}
$N$ bir pürüzsüz manifold olsun ve $j = 1, 2, \dots$ için $f_j \colon M_j \to N$, pürüzsüz manifoldlardan sayılabilir çoklukta pürüzsüz dönüşüm olsun. $N$'nin, bütün $f_j$'lerin regüler değeri olan noktaları yoğun bir küme oluşturur ve diğer noktalar sıfır ölçülüdür. Bir $f \colon M \to N$ dönüşümü [[proper-map|has]] ise, regüler değerlerinin kümesi ayrıca açıktır.
:::

::: proof
Her $f_j$'nin kritik değerleri sıfır ölçülüdür, dolayısıyla bunların sayılabilir birleşimi de sıfır ölçülüdür. Sıfır ölçülü bir kümenin tümleyeni yoğundur. $f$ has olsun. $df_p$'nin örten olduğu bir noktanın yakınında Jacobi matrisinin bir minörü $0$ değildir, bu yüzden $df$ örten kalır. Demek ki kritik noktalar kapalı bir küme oluşturur. Bir manifolda giden has bir dönüşüm kapalıdır (@prop:tcpt-proper-closed), bu yüzden kritik değerler kapalı bir küme oluşturur.
:::

$M$ kompakt ise her dönüşüm hastır. $f$ has değilse, regüler değerlerin açık bir küme oluşturması gerekmez: bkz. @chk:msrd-boundary.

## Sınırı olan bir manifoldda ters görüntüler

$X$ sınırı olan pürüzsüz bir $m$-manifold ve $f \colon X \to N$, sınırı olmayan bir $n$-manifolda giden pürüzsüz bir dönüşüm olsun. Bir sınır noktasının yakınında $f$, bir haritada, $\mathbb{R}^m$'nin açık bir kümesi üzerindeki pürüzsüz bir dönüşümün $\mathbb{H}^m$ yarı uzayına kısıtlamasıdır (@def:smf-half-space). $\partial f$ dönüşümü, $f$'nin $\partial X$'e kısıtlamasıdır; $\partial X$, boyutu $m - 1$ olan bir manifolddur (@thm:smf-boundary-manifold; $m = 1$ için ayrık bir küme). Her $p \in f^{-1}(c)$ için, $p \in \partial X$ olduğunda da, $df_p$ örten ise $c$ değeri $f$ için regülerdir.

::: theorem thm:msrd-preimage-boundary (Sınırı olan manifoldda ters görüntüler) {lean="none: Mathlib has no preimage theorem for regular values"}
$c \in N$, $f$'nin ve $\partial f$'nin bir regüler değeri olsun. O zaman $S = f^{-1}(c)$ ya boştur ya da boyutu $m - n$ olan, sınırı olan pürüzsüz bir manifolddur. $X$'in kapalı bir alt kümesidir ve $\partial S = S \cap \partial X$ olur.
:::

::: proof
$f$ sürekli olduğundan $S$ kümesi kapalıdır. $n = 0$ ise $S$, $X$'in bileşenlerinin bir birleşimidir. $n \geq 1$ olsun. $X$'in içinde iddia, @thm:sie-regular-level-set ile verilen sonuçtur: $S$'nin her noktasının yakınında $X$'in öyle $x$ koordinatları vardır ki $S$ bu koordinatlarda $x^1 = \dots = x^n = 0$ ile verilir.

$p \in S \cap \partial X$ olsun. $X$'in $p \mapsto 0 \in \mathbb{H}^m$ olan bir haritasını ve $N$'nin $c \mapsto 0 \in \mathbb{R}^n$ olan bir haritasını alalım. Bu haritalarda $f$, $\mathbb{R}^m$'nin açık bir $O \ni 0$ kümesi üzerindeki pürüzsüz bir $F \colon O \to \mathbb{R}^n$ dönüşümünün kısıtlamasıdır. $\partial f$'nin $0$'daki türevi, $DF(0)$'ın ilk $m - 1$ sütunundan oluşur. $c$, $\partial f$'nin bir regüler değeri olduğu için bu türev örtendir. Bu yüzden $n \leq m - 1$ olur ve $x^1, \dots, x^{m-1}$ koordinatlarının bir permütasyonundan sonra ilk $n$ sütun tersinir bir matris oluşturur. O zaman
$$ \Phi(x) = \bigl( F^1(x), \dots, F^n(x), \, x^{n+1}, \dots, x^m \bigr) $$ {#eq:msrd-boundary-chart}
dönüşümünün $0$'daki türevi tersinirdir, bu yüzden bu dönüşüm $0$'ın bir komşuluğundan açık bir küme üzerine bir difeomorfizmadır (@thm:inverse-function). Son koordinat $x^m$'yi değiştirmez. Bu yüzden $x^m \geq 0$ olan noktaları yine böyle noktalara götürür ve $X$'in $p$'de yeni bir haritasını verir. Bu haritada $S$ şu kümedir:
$$ y^1 = \dots = y^n = 0 , \qquad y^m \geq 0 . $$
$(y^{n+1}, \dots, y^m)$ koordinatları, $S$'nin $\mathbb{H}^{m-n}$'nin açık bir kümesi üzerine bir haritasıdır. $S$'nin sınır noktaları $y^m = 0$ olan noktalardır ve bunlar $\partial X$ içindeki noktalardır. Bütün bu haritalar, $X$'in haritalarının koordinat düzlemlerine kısıtlamalarıdır, bu yüzden geçiş dönüşümleri pürüzsüzdür. $S$ uzayı, $X$'in bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir.
:::

Bir sınır noktasında $\partial f$'nin regülerliği $f$'nin regülerliğini gerektirir. Karşıtı yanlıştır ve $\partial f$ üzerindeki koşul gereklidir.

::: example ex:msrd-touching (Sınıra değen bir seviye)
$X = \mathbb{H}^2$, $y \geq 0$ yarı düzlemi olsun ve $f(x, y) = y + x^2$ olsun. $(2x, 1)$ türevi hiçbir zaman $0$ değildir, bu yüzden $0$, $f$'nin bir regüler değeridir. Ama $\partial f(x) = x^2$ olur ve $0$, $\partial f$'nin bir kritik değeridir. $f^{-1}(0)$ kümesi $(0, 0)$ noktasıdır, yani boyutu $0$ olan bir manifolddur. Teorem ise $1$ boyutunu verirdi. $f(x, y) = y - x^2$ için $0$'ın ters görüntüsü, $\partial X$ ile orijinde buluşmasına rağmen sınır noktası olmayan bir paraboldür.
:::

@cor:msrd-dense, $f$'nin $X$'in içine kısıtlamasına ve $\partial f$'ye uygulanırsa, hemen her $c \in N$ her iki koşulu da sağlar. Bölüm 2-4 teoremi bu biçimde kullanır.

::: proposition prop:msrd-sublevel (Alt düzey kümeleri) {lean="none: Mathlib has no preimage theorem for regular values"}
$M$, $n \geq 1$ olmak üzere sınırı olmayan pürüzsüz bir $n$-manifold olsun ve $c$, pürüzsüz bir $f \colon M \to \mathbb{R}$ fonksiyonunun bir regüler değeri olsun. O zaman $M_c = \{ p \in M : f(p) \leq c \}$ ya boştur ya da sınırı olan pürüzsüz bir $n$-manifolddur ve $\partial M_c = f^{-1}(c)$ olur.
:::

::: proof
$f < c$ kümesi $M$ içinde açıktır, bu yüzden bir $n$-manifolddur. $f(p) = c$ olsun. $p$'deki bir haritada $f$'nin bir kısmi türevi $0$ değildir; bu türev $\partial f/\partial x^n$ olsun. Ters fonksiyon teoremi gereğince $x^1, \dots, x^{n-1}, c - f$ fonksiyonları $p$ yakınında $M$'nin koordinatlarıdır. Bu koordinatlarda $M_c$, son koordinatın en az $0$ olması koşuluyla verilir. Bu yüzden bunlar, $M_c$'nin $\mathbb{H}^n$'nin açık bir kümesi üzerine bir haritasını verir ve bu harita $f = c$ olan noktaları $\partial\mathbb{H}^n$'ye götürür. Bütün bu haritalar, $M$'nin haritalarının $M_c$'ye kısıtlamalarıdır, bu yüzden geçiş dönüşümleri pürüzsüzdür. $M_c$ uzayı, $M$'nin bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir.
:::

$M$'nin kendisinin $f^{-1}(c)$ ile buluşan bir sınırı varsa köşeler ortaya çıkabilir: kapalı diski ve $c = 0$ ile $y$ fonksiyonunu alın. Bölüm 6 ve 7 bundan kaçınır: orada $f$, sınırın her bileşeni üzerinde sabittir.

::: check chk:msrd-boundary
1. $\mathbb{R}$ üzerinde, kritik değerleri $\mathbb{R}$ içinde yoğun olan pürüzsüz bir fonksiyon bulun. Bu fonksiyonun regüler değerlerinin kümesi neden açık değildir?
2. $X$ kapalı birim disk ve $f(x, y) = x$ olsun. Hangi $c$ değerleri için $f^{-1}(c)$, sınırı $f^{-1}(c) \cap \partial X$ olan bir manifolddur?
3. $f \colon M \to \mathbb{R}$ pürüzsüz ve has olsun ve $f \geq 0$ olsun. Her $c$ için $M_c$'nin kompakt olduğunu gösterin.
:::
