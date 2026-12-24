---
title: "Kesimler"
source: content/G17-geometric-group-theory/05-ends-of-groups/05-gend-cuts.md
source_hash: "32d02eea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birden çok ucu olan bir grubun, ince bir yeri olan bir Cayley çizgesi vardır. En ince yerleri arıyoruz. Bir $A \subseteq V$ kümesi için $A^* = V \setminus A$ olsun ve $\partial A$, bir uç noktası $A$'da, öbürü $A^*$'da olan ayrıtların kümesi olsun. Demek ki $\partial A^* = \partial A$. $V = G$ için bu, @thm:gend-two içindeki gösterimdir.

::: definition def:gend-cut (Kesim)
Bir $X$ çizgesinin bir *kesimi*, $A$ ve $A^*$ sonsuz, $\partial A$ sonlu olacak şekilde bir $A \subseteq V$ kümesidir.
:::

$A$ ve $A^*$ kümelerine kesimin *tarafları* denir. Çoğu şekilde bir kesimi, $\partial A$'nın ayrıtlarını kesen bir çizgi olarak çizeriz.

::: proposition prop:gend-cuts-ends (Kesimler ve uçlar)
Yerel sonlu bir $X$ çizgesinin bir kesimi ancak ve ancak en az iki ucu varsa vardır.
:::

::: proof
Sonlu bir $K$ için $X \setminus K$'nin iki sonsuz bileşeni varsa bunların her biri bir kesimdir, çünkü sınır ayrıtları $K$'de biter. Tersine, $A$ bir kesim olsun ve $K$, $\partial A$'nın ayrıtlarının uç noktalarından oluşan sonlu küme olsun. $X \setminus K$'nin her bileşeni $A$'nın ya da $A^*$'ın içindedir. Yalnızca sonlu sayıda bileşen vardır, bu yüzden her tarafta sonsuz bir bileşen bulunur.
:::

::: definition def:gend-narrow (Dar kesim)
$X$, bir kesimi olan bir çizge olsun ve $k$, $X$'in bütün $A$ kesimleri için $\partial A$'daki ayrıt sayılarının en küçüğü olsun. $|\partial A| = k$ olan bir $A$ kesimine **dar kesim** (narrow cut) denir.
:::

$A$ dar ise $A^*$ da dardır ve $X$'in her $g$ otomorfizması için $gA$ da dardır. $k$ sayısı yalnızca gruba değil, çizgeye de bağlıdır. @fig:gend-narrow bir dar kesimi ve daha geniş bir kesimi gösteriyor.

::: figure fig:gend-narrow {fig=g17-gend-narrow width=0.9}
$\mathbb{Z}$'nin $1$ ve $2$ üreteçleriyle Cayley çizgesi. İçi dolu köşeler $A$'yı, kalın ayrıtlar $\partial A$'yı oluşturur. Dar kesimin üç ayrıtı vardır. Geniş kesim aynı iki ucu ayırır ama beş ayrıtı vardır.
:::

::: example ex:gend-narrow (Bazı grupların dar kesimleri)
**Tam sayılar.** $1$ üreteci için dar kesimler $\{ x \geq n \}$ kümeleri ve tümleyenleridir, burada $k = 1$. $1$ ve $2$ üreteçleri için $A = \{ x \geq n \}$ kümesinin sınır ayrıtları $n - 1$'den $n$'ye, $n - 2$'den $n$'ye ve $n - 1$'den $n + 1$'e giden ayrıtlardır. $k = 3$ olduğunu gösterelim. Her iki yönde sonsuz olan ve ortak ayrıtı olmayan üç yol vardır: $1$'lik adımlarla bütün tam sayılar, $2$'lik adımlarla çift sayılar ve tek sayılar. $A$ bir kesim olsun. Çizgenin iki ucu vardır, biri $A$'da, biri $A^*$'dadır, bu yüzden üç yolun her birinin $\partial A$'da bir ayrıtı vardır. $|\partial A| = 3$ ise $1$'lik adımlı yolun $\partial A$'da tek bir ayrıtı vardır. Demek ki $A$, bir $n$ için $\{ x \geq n \}$ ya da onun tümleyenidir ve başka dar kesim yoktur.

**Merdiven.** $\mathbb{Z} \times \mathbb{Z}/2$ için $(1, 0)$ ve $(0, 1)$ üreteçleriyle Cayley çizgesi bir merdivendir. Merdivenin basamakları tekli ayrıtlardır, çünkü $(0, 1)$'in mertebesi $2$'dir. İki yan kol, ortak ayrıtı olmayan yollardır, bu yüzden $k = 2$ olur ve $\{ (x, i) : x \geq n \}$ bir dar kesimdir. @exr:gend-ladder gereğince diğerlerinin hepsi böyle kümelerin tümleyenleridir.

**Bir serbest çarpım.** $\mathbb{Z}/2 * \mathbb{Z}/3$ için $c$ ve $u$ üreteçleriyle çizge, tekli $c$-ayrıtlarıyla birleştirilen üçgenlerden oluşur (@exr:wmet-triangle-tree). Bir $c$-ayrıtını çıkarmak geriye iki sonsuz bileşen, başka bir ayrıtı çıkarmak ise bir sonsuz bileşen bırakır. Demek ki $k = 1$ ve dar kesimler her $c$-ayrıtının iki tarafıdır.

**Serbest grup.** $F_2$'nin çizgesi bir ağaçtır ve her ayrıt onu iki sonsuz tarafa ayırır. Demek ki $k = 1$ ve her ayrıt iki dar kesim verir.
:::

Bir dar kesimin gereksiz parçaları yoktur.

::: proposition prop:gend-connected-sides (Bağlantılı taraflar)
$A$, bir $X$ çizgesinin dar kesimi olsun. O hâlde $A$'nın herhangi iki köşesi $A$'nın içindeki bir yolla birleştirilir ve aynısı $A^*$ için de geçerlidir.
:::

::: proof
$\partial A$'nın ayrıtlarını çıkaralım. O zaman $A$, $D_1, D_2, \dots$ bileşenlerine ayrılır ve $\partial A$, $\partial D_i$ kümelerinin ayrık birleşimidir. Her $\partial D_i$ en az bir ayrıt içerir, çünkü $X$ bağlantılıdır. Demek ki yalnızca sonlu sayıda bileşen vardır ve bunlardan biri, diyelim $D_1$, sonsuzdur. $D_1$'in tümleyeni $A^*$'ı içerir, bu yüzden sonsuzdur ve $D_1$ bir kesimdir. İkinci bir bileşen olsaydı $|\partial D_1| < |\partial A|$ olurdu ve $A$ dar olmazdı. $A^*$ da dar olduğundan o da bağlantılıdır.
:::

Demek ki bir dar kesim, taraf seçimi farkıyla, sınırı tarafından belirlenir: $\partial A$'nın ayrıtları olmadan çizgenin bileşenleri yalnızca $A$ ve $A^*$ olmak üzere iki tanedir. Sonraki ispat kesimlerin dar olduğunu kullanmaz ama her iki tarafın bağlantılı olmasını gerektirir.

::: lemma lem:gend-finitely-many (Bir ayrıttan geçen sonlu sayıda kesim)
$X$ bir çizge, $e$, $X$'in bir ayrıtı ve $k \geq 1$ olsun. $e \in \partial A$ ve $|\partial A| = k$ olan, $A$ ve $A^*$'ın bağlantılı olduğu yalnızca sonlu sayıda $A \subseteq V$ kümesi vardır. Demek ki $X$'in her ayrıtı, yalnızca sonlu sayıda $A$ dar kesimi için $\partial A$'nın içindedir.
:::

::: proof
Bütün çizgeler için aynı anda, $k$ üzerinde tümevarım kullanırız. $k = 1$ için $\partial A = \{ e \}$ olur ve bu, taraf seçimi farkıyla $A$'yı belirler. $k \geq 2$ olsun ve $A$, lemmadaki gibi bir küme olsun. Bağlantılı $A$ ve $A^*$ kümeleri arasında $e$'den başka bir ayrıt daha vardır. Demek ki $X$'ten $e$ ayrıtını çıkararak elde ettiğimiz $X'$ çizgesi bağlantılıdır. Bu, $X$ ve $e$ için doğru değilse böyle bir $A$ yoktur.

$X'$ içinde, $e$'nin iki uç noktası arasında bir $\pi$ yolu seçelim. Uç noktalardan biri $A$'da, öbürü $A^*$'dadır, bu yüzden $\pi$, $\partial A$'nın bir $e'$ ayrıtını içerir ve $e' \neq e$ olur. $X'$ çizgesinde $A$ kümesinin sınırı $k - 1$ ayrıtlı $\partial A \setminus \{ e \}$ kümesidir, bu sınır $e'$ ayrıtını içerir ve her iki taraf hâlâ bağlantılıdır, çünkü $e$ bir tarafın içinde değildir. Tümevarım gereğince $X'$'nün her $e'$ ayrıtı için böyle yalnızca sonlu sayıda $A$ vardır. $\pi$ yolu $A$'dan önce seçilmiştir ve yalnızca sonlu sayıda ayrıtı vardır. Demek ki yalnızca sonlu sayıda $A$ vardır.
:::

İspat aynı zamanda bir programdır: yolu izleyin ve ayrıtlarının her birini deneyin. Bunu Kısım 5.8'de kullanırız. Taraflar üzerindeki koşul olmadan lemma yanlıştır. Merdivende $n \leq -2$ olmak üzere $A_n = \{ (x, i) : x \geq 0 \} \cup \{ (n, 0) \}$ alalım. Bu kümelerin hepsinin $5$ sınır ayrıtı vardır ve bunlardan ikisi $x = -1$ ile $x = 0$ arasındaki ayrıtlardır.

::: check chk:gend-cuts
1. $\{ x \geq 0 \} \cup \{ -2 \}$, $1$ ve $2$ üreteçleriyle $\mathbb{Z}$'nin bir kesimi midir? Kaç sınır ayrıtı vardır?
2. $(1, 0)$ ve $(0, 1)$ üreteçleriyle $\mathbb{Z} \times \mathbb{Z}/5$ için $k$ kaçtır?
3. $F_2$'nin hangi dar kesimlerinin sınırı $1$'den $a$'ya giden ayrıtı içerir?
:::
