---
title: Genel bir dönüşüm neye benzer
source: content/G9-differential-topology/02-transversality/08-trnv-generic.md
source_hash: "b05f4234"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük bir itmeden sonra bir dönüşümün hangi tekil noktaları olabilir? Jet teoremiyle cevap bir boyut sayımıdır ve bu sayım matrislerle başlar.

## Rankı verilen matrisler

Satırları $(a, b)$ ve $(b, d)$ olan simetrik $2 \times 2$ matrisler $3$ boyutlu bir uzay oluşturur. Bunlardan rankı en çok $1$ olanlar $ad = b^2$ eşitliğini sağlar. Bu, @fig:trnv-rank ile gösterildiği gibi bir konidir. Genel konumdaki bir eğri koniyi tek tek noktalarda keser ve sıfır matrisinden geçmez.

::: figure fig:trnv-rank {fig=g9-trnv-rank width=0.8}
Simetrik $2 \times 2$ matrislerin uzayında $ad = b^2$ konisi. Koninin uç dışındaki noktaları rankı $1$ olan matrislerdir ve bir yüzey oluşturur. Uç, sıfır matrisidir. Uçtan geçen düz çizgili eğri uçtan itilerek ayrılabilir: kesikli eğri itilmiş olan eğridir ve ucun önünden geçer. Öbür eğri koniyi bir açıyla keser ve küçük bir itmeden sonra da koniyi keser.
:::

Resim yalnızca simetrik matrisleri gösteriyor. Bütün $2 \times 2$ matrisler $4$ boyutlu bir uzay oluşturur. Orada rankı $1$ olan matrislerin boyutu $3$, sıfır matrisinin koboyutu $4$'tür.

::: proposition prop:trnv-rank (Rankı i olan matrisler) {lean="none: Mathlib has no statement that the matrices of a given rank form a manifold"}
$0 \leq i \leq \min(m, n)$ olsun. Rankı $i$ olan $n \times m$ matrisler, $\mathbb{R}^{nm}$ uzayının koboyutu $(m - i)(n - i)$ olan bir altmanifoldunu oluşturur. $\operatorname{rank} L = i$ koşulunu sağlayan $(x, y, L)$ 1-jetleri, $J^1(M, N)$ manifoldunun aynı koboyutlu bir $L_i(M, N)$ altmanifoldunu oluşturur.
:::

::: proof
$A_0$ matrisinin rankı $i$ olsun. Satırların ve sütunların bir permütasyonundan sonra sol üst $i \times i$ bloğu tersinirdir. $A_0$ yakınındaki $A$ için $A$'yı, $P$ bloğu $i \times i$ boyutunda olacak şekilde bloklarla yazın. Aşağıdaki ilk matris tersinirdir, bu yüzden $A$'nın rankı şu çarpımın rankıyla aynıdır:
$$ \begin{pmatrix} I & 0 \\ -RP^{-1} & I \end{pmatrix} \begin{pmatrix} P & Q \\ R & S \end{pmatrix} = \begin{pmatrix} P & Q \\ 0 & S - RP^{-1}Q \end{pmatrix} . $$ {#eq:trnv-block}
$P$ tersinir olduğundan, rank ancak ve ancak $S - RP^{-1}Q = 0$ ise $i$'dir. $(n - i) \times (m - i)$ boyutundaki matrislere giden $A \mapsto S - RP^{-1}Q$ dönüşümü bir batırmadır, çünkü $S$'yi serbestçe değiştirebiliriz. Dolayısıyla iddia @thm:sie-regular-level-set gereğince elde edilir. Haritalarda $(x, y, L)$ üzerindeki koşul yalnızca $L$'nin matrisi üzerinde bir koşuldur ve harita değişimi bu matrisi tersinir matrislerle çarpar.
:::

## Daldırmalar ve kritik noktalar

::: corollary cor:trnv-generic (Genel konumdaki daldırmalar ve fonksiyonlar) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
$M$, boyutu $m$ olan, sınırı olmayan kompakt bir manifold olsun.

1. $n \geq 2m$ ise $M \to N$ daldırmaları $C^1$ topolojisinde açıktır ve her pürüzsüz dönüşümün yakınında, her $d_q$ uzaklığına göre, daldırmalar vardır.
2. Her kritik noktada [[hessian-matrix|Hesse matrisi]] tersinir olan $f \colon M \to \mathbb{R}$ fonksiyonları $C^2$ topolojisinde açıktır ve her pürüzsüz fonksiyonun yakınında, her $d_q$ uzaklığına göre, böyle fonksiyonlar vardır. Böyle bir fonksiyonun sonlu sayıda kritik noktası vardır.
:::

::: proof
1. Küme @thm:trnv-stability gereğince açıktır. $k \geq 1$ olmak üzere $i = m - k$ için $L_i(M, N)$'nin koboyutu $k(n - m + k) \geq k(m + k) \geq m + 1$ olur. Bu, $\dim M$'den büyüktür. Dolayısıyla bütün $i < m$ için $j^1 g \pitchfork L_i(M, N)$ koşulunu sağlayan bir $g$ dönüşümünün, rankı $m$'den küçük olan noktası yoktur. @thm:trnv-jet gereğince her dönüşümün yakınında böyle dönüşümler vardır.

2. $N = \mathbb{R}$ için $L_0(M, \mathbb{R})$ kümesi kapalıdır ve koboyutu $m$'dir. Bir haritada $j^1 f(x) \in L_0(M, \mathbb{R})$ olması $\nabla f(x) = \mathbf{0}$ demektir ve $j^1 f$ orada $L_0(M, \mathbb{R})$'ye ancak ve ancak $x \mapsto \nabla f(x)$ dönüşümünün türevi örten ise transversaldir. Bu türev Hesse matrisidir. Dolayısıyla her iki iddia da @thm:trnv-jet teoreminin özel durumlarıdır. @thm:trnv-preimage-boundary gereğince kritik noktalar $0$ boyutlu kompakt bir altmanifold oluşturur, bu da sonlu bir kümedir.
:::

@sec:trnv-opening kısmındaki $f = xy$ fonksiyonunun Hesse matrisinin satırları $(0, 1)$ ve $(1, 0)$'dır. Dolayısıyla $j^1 f \pitchfork L_0$ olur ve kritik noktasının kalmasının nedeni budur.

$n \geq 2m$ sınırı $m = 2$ için keskindir. $w(x, y) = (x, xy, y^2)$ dönüşümünde $m = 2$ ve $n = 3$'tür. Türevinin sütunları $(1, y, 0)$ ve $(0, x, 2y)$'dir, bu yüzden rankı yalnızca $\mathbf{0}$ noktasında $1$'dir. @eq:trnv-block eşitliğinde $S - RP^{-1}Q = (x, 2y)$ olur ve bunun türevi tersinirdir. Dolayısıyla $\mathbf{0}$ noktasında $j^1 w \pitchfork L_1$ olur ve $w$ yakınındaki her dönüşümün $\mathbf{0}$ yakınında böyle bir noktası vardır.

## Yüzeyler: katlanmalar ve sivri noktalar

$M$ ve $N$ yüzey olsun. $L_0(M, N)$'nin koboyutu $4$'tür, bu yüzden genel konumdaki bir dönüşümün rankı $0$ olan noktası yoktur. $L_1(M, N)$'nin koboyutu $1$'dir. Dolayısıyla rankı $1$ olan noktalar $M$ içinde bir $S(f)$ eğrisi oluşturur. Bu eğrinin her $p$ noktasında $\ker df_p$ bir doğrudur. Bu doğru $S(f)$'ye teğet olabilir ya da olmayabilir. @fig:trnv-fold-cusp her iki durumu gösteriyor.

::: definition def:trnv-fold-cusp (Katlanmalar ve sivri noktalar) {lean="none: a definition of this chapter; Mathlib has no singularity theory of smooth maps"}
$f \colon M \to N$ yüzeyler arası pürüzsüz bir dönüşüm olsun ve $p \in M$ noktasında $\operatorname{rank} df_p = 1$ ve $p$'de $j^1 f \pitchfork L_1(M, N)$ olsun. $p$ yakınında rankı $1$ olan noktaların $S(f)$ kümesi bir eğridir.

- $\ker df_p$, $S(f)$'ye teğet değilse $p$'ye **katlanma noktası** (fold point) denir.
- $\ker df_p$, $S(f)$'ye teğet ise $f|_{S(f)}$ kısıtlamasının $p$'deki hız vektörü $\mathbf{0}$'dır. $p$'deki ikinci türevi $\mathbf{0}$ değilse $p$'ye **sivri nokta** (cusp point) denir. Hız vektörü $\mathbf{0}$ olduğundan bu koşul $S(f)$'nin parametresine ya da $N$'nin haritasına bağlı değildir.
:::

$f$'nin $p$'de türevi sıfırdan farklı olan bir bileşeni $x$ koordinatı olarak kullanılabilir, bu yüzden $p = \mathbf{0}$ ve $f(x, y) = (x, g(x, y))$, $g(\mathbf{0}) = 0$ olan haritalar vardır. Bu haritalarda tanım, $g$ üzerinde $\mathbf{0}$ noktasında bir koşuldur. $S(f)$ kümesi $\{ g_y = 0 \}$'dır, çekirdek $y$ yönüdür ve transversallik, $g_{xy}$ ile $g_{yy}$'nin ikisinin birden $0$ olmaması demektir. Bir katlanma noktasında $g_{yy} \neq 0$ olur. $g_{yy} = 0$ ise $S(f)$, $x'(0) = 0$ ve $x''(0) = -g_{yyy}/g_{xy}$ olan bir $x = x(y)$ eğrisidir. $f|_{S(f)}$'nin ikinci türevi $x''(0) \cdot (1, g_x)$'tir. Dolayısıyla $p$ ancak ve ancak $g_y = g_{yy} = 0$, $g_{xy} \neq 0$ ve $g_{yyy} \neq 0$ ise bir sivri noktadır.

::: figure fig:trnv-fold-cusp {fig=g9-trnv-fold-cusp width=1.0}
Yüzeyler arasında genel konumdaki dönüşümlerin iki tür tekil noktası. (a) Bir katlanma: $Y = y^2$ yüzeyi ve $y$ yönü boyunca izdüşümü. Görüntü doğrusunun üstündeki bir noktanın iki ters görüntüsü vardır, altındaki bir noktanın ise hiç yoktur. (b) $f(x, y) = (x, y^3 - xy)$ dönüşümünün $S(f)$ eğrisi. (c) $S(f)$'nin görüntüsü ve her iki taraftaki ters görüntü sayısı.
:::

::: example ex:trnv-cusp (Sivri nokta)
@fig:trnv-fold-cusp (b) ve (c) ile gösterilen $f(x, y) = (x, y^3 - xy)$ dönüşümünü alalım. O zaman $g_y = 3y^2 - x$ olur, bu yüzden $S(f)$, $x = 3y^2$ parabolüdür. $g_{yy} = 6y$, $g_{xy} = -1$ ve $g_{yyy} = 6$ buluruz. $g_{xy} \neq 0$ olduğundan $j^1 f$ jeti, rankı $1$ olan jetlerin kümesine $S(f)$'nin her noktasında transversaldir. Dolayısıyla $\mathbf{0}$ bir sivri noktadır ve $S(f)$'nin diğer bütün noktaları katlanma noktalarıdır. $S(f)$ üzerinde dönüşüm $y \mapsto (3y^2, -2y^3)$ olur ve bunun görüntüsü, sivri noktası olan $4X^3 = 27Y^2$ eğrisidir. $(X, Y)$'nin ters görüntüleri $y^3 - Xy - Y$'nin kökleridir. $4X^3 > 27Y^2$ için üç, $4X^3 < 27Y^2$ için bir tane vardır.
:::

Katlanmalar ve sivri noktalar yeterli midir? Bir $f$ pürüzsüz dönüşümü için, $C^\infty$ topolojisinde $f$ yakınındaki her dönüşüm, $\varphi$ $M$'nin ve $\psi$ $N$'nin difeomorfizması olmak üzere $\psi \circ f \circ \varphi$ biçimindeyse, $f$'ye kararlı deyin.

::: theorem thm:trnv-whitney-surfaces (Yüzeyler arası dönüşümler üzerine Whitney teoremi) {lean="none: Mathlib has no singularity theory of smooth maps"}
$M$ ve $N$ sınırı olmayan yüzeyler ve $M$ kompakt olsun.

1. Rankı $2$'den küçük olan noktalarının hepsi katlanma noktası ya da sivri nokta olan $M \to N$ dönüşümleri, $C^\infty$ topolojisinde açık ve yoğun bir küme oluşturur.
2. Bir katlanma noktasının yakınında, dönüşümün $(x, y^2)$ olduğu koordinatlar vardır. Bir sivri noktanın yakınında, dönüşümün $(x, y^3 - xy)$ olduğu koordinatlar vardır.
3. Her kararlı $M \to N$ dönüşümünün rankı $2$'den küçük olan noktaları yalnızca katlanma noktaları ve sivri noktalardır.
:::

*Madde 1* burada yalnızca kaynak gösterilerek veriliyor. Whitney bunu düzlemin dönüşümleri için ispatladı [@whitney1955], [@golubitsky1973, Bölüm VI] ise yüzeyleri ele alır.

*Madde 2'deki katlanma biçiminin* kısa bir ispatı vardır. Yukarıdaki gibi, $\mathbf{0}$ noktasında $g_y = 0$ ve $g_{yy} \neq 0$ olan $f(x, y) = (x, g(x, y))$ dönüşümünü alalım. Kapalı fonksiyon teoremi gereğince $g_y = 0$'ın $\mathbf{0}$ yakınındaki çözümleri, pürüzsüz bir $y_0$ fonksiyonu için $y = y_0(x)$ olan noktalardır. $a(x) = g(x, y_0(x))$ olsun. $y_0(x)$ noktasında $y$'ye göre Taylor formülü şunu verir:
$$ g(x, y) = a(x) \pm (y - y_0(x))^2 \, k(x, y) $$
Burada $k > 0$ pürüzsüzdür ve işaret $g_{yy}(\mathbf{0})$'ın işaretidir. Kaynakta, $\mathbf{0}$ noktasında $\partial y'/\partial y > 0$ olmak üzere, $x' = x$ ve $y' = (y - y_0(x)) \sqrt{k(x, y)}$ koordinatlarını alalım. Hedefte aynı işaretle $X' = X$ ve $Y' = \pm(Y - a(X))$ alalım. O zaman $f$, $(x', y'^2)$ dönüşümüdür.

*Madde 2'deki sivri nokta biçimi*, kaynak göstererek kullandığımız bir bölme teoreminden, @exr:trnv-cusp-form alıştırmasındaki hesapla elde edilir.

*Madde 3*, madde 1'den elde edilir. Kararlı bir $f$, yakınındaki, yalnızca katlanmaları ve sivri noktaları olan bir $g$ dönüşümüyle $\psi \circ g \circ \varphi$ biçimindedir ve difeomorfizmalar bu noktaları korur.

::: check chk:trnv-generic
1. Rankı $1$ olan $3 \times 3$ matrislerin koboyutu kaçtır? Genel konumdaki bir $M^3 \to N^3$ dönüşümünün rankı $1$ olan noktaları var mıdır?
2. $\mathbf{0}$ noktası $(x, y^2 + xy)$ için, $(x, y^4 + xy)$ için ve $(x, y^3)$ için bir katlanma noktası mıdır, bir sivri nokta mıdır, yoksa hiçbiri değil midir?
3. Birim kürenin $(x, y)$ düzlemine izdüşümünün rankı ekvator üzerinde $1$'dir. Bunlar ne tür noktalardır?
:::
