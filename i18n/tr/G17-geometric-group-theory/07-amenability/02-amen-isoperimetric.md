---
title: İzoperimetrik sabit
source: content/G17-geometric-group-theory/07-amenability/02-amen-isoperimetric.md
source_hash: "9e7eb95e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan itibaren $S$, $G$'nin sonlu ve simetrik bir üreteç kümesidir. $S$, mertebesi $2$ olan elemanlar içerebilir ve $1$'i içerebilir. $x \in F$ ve $y \notin F$ için, bir ayrıt $x$ ile $y$'yi ancak ve ancak bir $s \in S$ için $y = xs$ ise birleştirir ve bu durumda $s = x^{-1}y$ biriciktir. Dolayısıyla
$$ |\partial F| = \big| \{ (x, s) : x \in F, \ s \in S, \ xs \notin F \} \big| = \sum_{s \in S} |Fs \setminus F| . $$ {#eq:amen-count}
Son biçim geçerlidir, çünkü $x \mapsto xs$ dönüşümü $\{ x \in F : xs \notin F \}$ kümesinden $Fs \setminus F$ kümesine birebir örtendir. Mertebesi $2$ olan bir $s$ elemanı her köşede bir ayrıt verir, $s = 1$ ise hiç ayrıt vermez.

::: definition def:amen-constant (İzoperimetrik sabit)
$G$ grubu ve $S$ için **grubun izoperimetrik sabiti** (isoperimetric constant of a group) şudur:
$$ h(G, S) = \inf \Big\{ \frac{|\partial F|}{|F|} : F \subseteq G \text{ sonlu ve boş değil} \Big\} . $$ {#eq:amen-constant}
:::

::: definition def:amen-group (Amenabl grup)
Sonlu üreteçli bir $G$ grubu için, $h(G, S) = 0$ olacak şekilde sonlu ve simetrik bir $S$ üreteç kümesi varsa bu gruba **sonlu üretilmiş amenabl grup** (amenable finitely generated group) denir.
:::

@thm:amen-invariant, $S$ seçiminin önemli olmadığını gösterecek. Sonlu bir grup için $F = G$ alın. Bu kümeden hiçbir ayrıt çıkmaz, dolayısıyla $h(G, S) = 0$ olur ve $G$ amenabldır. Sonsuz bir grupta boş olmayan her sonlu kümeden çıkan bir ayrıt vardır, çünkü Cayley çizgesi bağlantılıdır. Bu durumda $h(G, S) = 0$ olması, $|\partial F_n| / |F_n| \to 0$ olacak şekilde sonlu $F_n$ kümelerinin var olduğu anlamına gelir.

::: example ex:amen-first (Kafesler ve serbest gruplar)
@ex:amen-square gereğince $\mathbb{Z}^2$ grubu amenabldır. $F_2$ ve $a, b$ tabanı için @prop:amen-tree-boundary, her $F$ için $|\partial F| / |F| = 2 + 2c/|F| > 2$ verir ve bağlantılı kümeler $2$'ye istediğimiz kadar yaklaşır. Dolayısıyla $h = 2$ olur. Bu en büyük alt sınıra hiçbir sonlu kümeyle ulaşılmaz.
:::

::: example ex:amen-lamplighter (Lambacı grubu)
$L_2$'nin elemanları, yanan lambaların sonlu bir $A$ kümesi ile lambacının $p$ konumundan oluşan $(A, p)$ ikilileridir (@def:wmet-lamplighter). $S = \{ a, t, t^{-1} \}$ alın. Burada $a$, $p$ konumundaki lambanın durumunu değiştirir, $t$ ve $t^{-1}$ ise bir adım hareket ettirir. $F_n$, $A \subseteq \{ 0, \dots, n - 1 \}$ ve $0 \leq p < n$ koşullarını sağlayan bütün $(A, p)$ ikililerini içersin. Bu kümenin $n2^n$ elemanı vardır. $a$ üreteci $F_n$'den çıkmaz. $t$ üreteci bu kümeden yalnızca $p = n - 1$ konumunda, $t^{-1}$ ise yalnızca $p = 0$ konumunda çıkar. Dolayısıyla $F_n$'den $2 \cdot 2^n$ ayrıt çıkar ve oran $\frac2n$ olur (@fig:amen-lamplighter). Grup, üstel büyümeli olmasına rağmen (@ex:grow-lamplighter) amenabldır.
:::

::: figure fig:amen-lamplighter {fig=g17-amen-lamplighter width=1.0}
Lambacı grubundaki $F_3$ kümesi. Bir sütun, yanan lambaların bir $A$ kümesidir, bir satır ise bir $p$ konumudur. Bir sütunun içindeki ayrıtlar adımlardır, bir satırdaki yaylar ise $a$ düğmesine aittir. Kesikli ayrıtlar kümeden çıkar: sekiz sütunun her birinde biri yukarı, biri aşağı, yani $24$ eleman için $16$ ayrıt.
:::

## Sınırlar ve komşuluklar

$m \geq 1$ için $N_m(F)$, $F$'ye uzaklığı en çok $m$ olan noktaların kümesi olsun ve $b(m) = |B(m)|$ olsun.

::: lemma lem:amen-thick (Ayrıtlar ve noktalar)
$F \subseteq G$ sonlu ve boş olmayan bir küme olsun ve $m \geq 1$ olsun. O zaman
$$ \frac{|\partial F|}{|S|} \leq |N_1(F) \setminus F| \qquad \text{ve} \qquad |N_m(F) \setminus F| \leq b(m) \, |\partial F| . $$
:::

::: proof
$\partial F$'nin her ayrıtı $N_1(F) \setminus F$ kümesinin bir noktasında biter ve bir noktanın en çok $|S|$ ayrıtı vardır. Bu, birinci eşitsizliktir. İkincisi için $y \in N_m(F) \setminus F$ olsun. En çok $m$ adımlık bir yol, $F$'nin bir noktasından $y$'ye gider. Bu yol $F$'den son kez $\partial F$'nin bir ayrıtı üzerinde çıkar. $z \notin F$ bu ayrıtın ucu olsun. O zaman $g \in B(m)$ olmak üzere $y = zg$ olur. Dolayısıyla $y$, $\partial F$'nin bir ayrıtı ve $B(m)$'nin bir elemanı ile belirlenir.
:::

::: theorem thm:amen-invariant (Amenabllık bir kuazi izometri değişmezidir)
$G$ ve $H$, sonlu ve simetrik üreteç kümeleri $S$ ve $T$ olan sonlu üreteçli gruplar olsun. $G$ ile $H$ kuazi izometrikse ve $h(H, T) = 0$ ise $h(G, S) = 0$ olur. Özel olarak, $h(G, S) = 0$ olup olmadığı $S$'ye bağlı değildir.
:::

::: proof
$f \colon G \to H$, sabitleri $(L, C)$ olan bir kuazi izometri olsun; burada $C \geq 1$ bir tam sayıdır. $F \subseteq H$ sonlu ve boş olmayan bir küme olsun. Şunu tanımlayalım:
$$ E = \{ x \in G : d(f(x), F) \leq C \} . $$

*$E$ kümesi küçük değildir.* Her $y \in F$ için $d(f(x), y) \leq C$ olan bir $x \in G$ vardır ve bu $x$, $E$'nin içindedir. Bir $x$, en çok $b_H(C)$ tane $y$ noktası için kullanılır. Dolayısıyla $|E| \geq |F| / b_H(C)$ olur ve $E$ boş değildir.

*Lifler.* $f(x) = f(x')$ ise, bir kuazi izometri için geçerli olan alt sınır gereğince $d(x, x') \leq LC$ olur. Dolayısıyla $H$'nin her noktasının en çok $b_G(LC)$ ters görüntüsü vardır. Özel olarak, $E$ sonludur.

*Sınır.* $x \in E$ ve $s \in S$ için $xs \notin E$ olsun. O zaman $f(xs) \notin F$ olur. $f(x)$ ile $f(xs)$ arasındaki uzaklık en çok $L + C$'dir, dolayısıyla $f(xs)$, her $m \geq L + 2C$ tam sayısı için $N_m(F) \setminus F$ kümesindedir. $s$'yi sabit tutarsak $xs$ noktası $x$'i belirler. Lifler ve @lem:amen-thick ile şunu elde ederiz:
$$ |\partial E| \leq |S| \, b_G(LC) \, |N_m(F) \setminus F| \leq |S| \, b_G(LC) \, b_H(m) \, |\partial F| . $$
Bunları birleştirince, $F$'ye bağlı olmayan bir $K$ sabiti ile $|\partial E| / |E| \leq K \, |\partial F| / |F|$ olur. Dolayısıyla $h(G, S) \leq K \, h(H, T)$ olur ve bu, birinci iddiayı ispatlar.

$G$'nin iki üreteç kümesi $S$ ve $S'$ için özdeşlik dönüşümü, iki kelime metriği arasında bir kuazi izometridir (@prop:qiso-first).
:::

Dolayısıyla $G$'nin sonlu indeksli bir $H$ alt grubu ancak ve ancak $G$ amenabl ise amenabldır. Aynısı, $N$ sonlu bir normal alt grup olmak üzere $G$ ve $G/N$ için de geçerlidir (@prop:qiso-first). $\mathbb{Z}^n$'ye kuazi izometrik olan hiçbir grup, rankı $2$ olan bir serbest gruba kuazi izometrik değildir. İspat, gruplar hakkında az şey kullanır: büyüklüğü yalnızca yarıçapa bağlı olan sonlu yuvarlar.

::: proposition prop:amen-growth (Yavaş büyüme)
$\omega$, $G$'nin $S$ için büyüme hızı olsun. O zaman $\omega \geq 1 + h(G, S)/|S|$ olur. Dolayısıyla üstel altı büyümeli, sonlu üreteçli bir grup amenabldır.
:::

::: proof
$B(n)$ yuvarından çıkan bir ayrıt, uzunluğu $n + 1$ olan bir noktada biter. Dolayısıyla @lem:amen-thick, $h = h(G, S)$ olmak üzere $b(n + 1) - b(n) \geq |\partial B(n)| / |S| \geq b(n) \, h/|S|$ verir. Tümevarımla $b(n) \geq (1 + h/|S|)^n$ olur. Büyüme üstel altı ise $\omega = 1$ ve $h = 0$ olur.
:::

Dolayısıyla sonlu üreteçli bütün değişmeli gruplar amenabldır. Heisenberg grubu ve ara büyümeli olan (@thm:grow-intermediate) Grigorchuk grubu $\mathfrak{G}$ de amenabldır. @prop:amen-growth için karşıt önerme yanlıştır: lambacı grubu üstel büyümelidir ve oranı küçük olan kümeler onun yuvarları değildir. $F_2$ için sınır $\omega \geq \frac32$ der, doğru değer ise $\omega = 3$'tür.

::: pitfall
Küçük bir oran, iyi seçilmiş kümelerin bir özelliğidir. $L_2$'de $|\partial B(n)| / |B(n)|$ oranı $0$'a gitmez, çünkü $b(n + 1) - b(n) \leq |\partial B(n)|$ ve $\omega > 1$ olmak üzere $b(n) \geq \omega^n$ olur. Bir grubun amenabl olmadığını göstermek için bütün sonlu kümeleri ele almalısınız.
:::

::: check chk:amen-isoperimetric
1. $S' = S \cup \{ 1 \}$ olsun. $h(G, S')$ ile $h(G, S)$ değerlerini karşılaştırın.
2. $\mathbb{Z} \times \mathbb{Z}/2$ içinde, $(\pm 1, 0)$ ve $(0, 1)$ üreteçleri için $|\partial F| / |F| = \frac1n$ olan sonlu bir $F$ kümesi verin.
3. @thm:amen-invariant için verilen ispat neden $f^{-1}(F)$ ters görüntüsünü değil de $E$ kümesini kullanır?
:::
