---
title: Okları uzatmak
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/03-stretching-arrows.md
source_hash: "304c72c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir araba doğuya 50 km/sa hızla gidiyor. Bir saatte $\mathbf{v}$ hareketini yapar: 50 km doğuya. İki saatte $\mathbf{v} + \mathbf{v}$ hareketini yapar: 100 km doğuya, yani aynı yön, iki katı uzunluk. Bunu $2\mathbf{v}$ diye yazarız. Yarım saatte 25 km doğuya gider ve bunu $\tfrac{1}{2}\mathbf{v}$ diye yazarız. Batıya 50 km/sa hızla giden bir araba bir saatte $-\mathbf{v}$, iki saatte $-2\mathbf{v}$ hareketini yapar. Bir sayı ile bir vektörün çarpımı oku uzatır, negatif bir sayı ise oku ayrıca ters çevirir.

## Bir vektörün katları

::: definition def:multiple-of-vector (Bir vektörün katı)
$\mathbf{v}$ bir vektör ve $t$ bir gerçek sayı olsun. $t = 0$ ya da $\mathbf{v} = \mathbf{0}$ ise $t\mathbf{v} = \mathbf{0}$ olur. Aksi hâlde $t\mathbf{v}$, uzunluğu $|t| \, \lVert \mathbf{v} \rVert$ olan vektördür. Bu vektör $t > 0$ iken $\mathbf{v}$ ile aynı yöne, $t < 0$ iken ters yöne bakar.
:::

::: lean def:multiple-of-vector
:::

Bu görevde bir gerçek sayıya **skaler** denir, çünkü okun ölçeğini değiştirir. $t\mathbf{v}$ vektörü, $\mathbf{v}$ vektörünün bir [[scalar-multiple>|skaler katıdır]]. @fig:multiples içindeki resim bir vektörün bazı katlarını gösteriyor. Tanım şu uzunluk kuralını verir:
$$ \lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert, $$ {#eq:length-of-multiple}
Bu kural her durumda geçerlidir, $t = 0$ ya da $\mathbf{v} = \mathbf{0}$ iken de.

::: figure fig:multiples {fig=s23-multiples width=0.5}
Tek bir $\mathbf{v}$ vektörünün katları. Her biri noktalı doğru üzerindeki bir noktadan çizilmiştir. Pozitif bir skaler $\mathbf{v}$ vektörünün yönünü korur, negatif bir skaler onu ters çevirir ve uzunluk $|t|$ ile çarpılır.
:::

İki kat, bildiklerinizle bağlantılıdır. $2\mathbf{v}$ katı $\mathbf{v} + \mathbf{v}$ vektörüdür: $\mathbf{v}$ oklarından ikisi uç uca eklenince aynı doğru üzerinde durur, aynı yöne bakar ve birlikte iki katı uzunluktadır. $(-1)\mathbf{v}$ katı $\mathbf{v}$ ile aynı uzunluktadır ve ters yöne bakar, yani @def:opposite-vector ile tanımlanan ters vektör $-\mathbf{v}$ vektörüdür.

Uzunluğu 1 olan bir kat işe yarar: $\mathbf{v} \ne \mathbf{0}$ ise $\frac{1}{\lVert \mathbf{v} \rVert}\mathbf{v}$ vektörü $\mathbf{v}$ ile aynı yöne bakar ve uzunluğu $\frac{1}{\lVert \mathbf{v} \rVert} \lVert \mathbf{v} \rVert = 1$ olur. Uzunluğu 1 olan bir vektöre [[unit-vector>]] denir. Birim vektör bir yön verir, başka bir şey vermez.

::: definition def:parallel-vectors (Paralel vektörler)
Sıfır olmayan $\mathbf{u}$ ve $\mathbf{v}$ vektörleri, bir $t$ gerçek sayısı için $\mathbf{v} = t\mathbf{u}$ ise **paralel**dir.
:::

::: lean def:parallel-vectors
:::

$\mathbf{v} \ne \mathbf{0}$ olduğundan $t$ sayısı $0$ değildir, bu yüzden $\mathbf{u} = \frac{1}{t}\mathbf{v}$ de olur. İki paralel vektörün okları paralel doğrular üzerinde ya da tek bir doğru üzerinde durur. Sıfır vektörünün hiçbir şeye paralel olduğunu söylemeyiz. Bazı kitaplar onun her vektöre paralel olduğunu söyler. Bu kitapta “paralel olmayan iki vektör” derken, sıfırdan farklı ve paralel olmayan iki vektörü kastediyoruz.

## Katlar için kurallar

Aşağıdaki kurallar, katlarla sayılarla yaptığınız gibi hesap yapmanızı sağlar.

::: proposition prop:multiple-rules (Katlar için kurallar)
$\mathbf{u}$ ve $\mathbf{v}$ vektör, $s$ ve $t$ gerçek sayı olsun. O zaman

(a) $(s + t)\mathbf{v} = s\mathbf{v} + t\mathbf{v}$;

(b) $s(t\mathbf{v}) = (st)\mathbf{v}$;

(c) $t(\mathbf{u} + \mathbf{v}) = t\mathbf{u} + t\mathbf{v}$;

(d) $1\mathbf{v} = \mathbf{v}$, $(-1)\mathbf{v} = -\mathbf{v}$ ve $0\mathbf{v} = \mathbf{0}$.
:::

::: proof
Plan: (a) ve (b) maddelerinde bütün vektörler $\mathbf{v}$ vektörünün katlarıdır, yani tek bir doğru üzerinde işlem görürler ve bir sayı doğrusu onları sayıların toplamlarına ve çarpımlarına çevirir. (c) için benzer üçgenleri kullanırız.

\(d) maddesi tanımdan ve yukarıdaki açıklamadan çıkar. (a) ve (b) için $\mathbf{v} \ne \mathbf{0}$ olsun ($\mathbf{v} = \mathbf{0}$ ise iki taraf da $\mathbf{0}$ olur). $\mathbf{v}$ vektörünü bir $O$ noktasından çizin ve bu okun doğrusu üzerine bir sayı doğrusu koyun: $O$ noktası $0$'da, okun ucu $1$'de, uzunluk birimi $\lVert \mathbf{v} \rVert$ olsun. Tanıma göre $t\mathbf{v}$, $O$ noktasını $t$ noktasına ve doğrunun her $x$ noktasını $x + t$ noktasına taşır. O zaman $s\mathbf{v} + t\mathbf{v}$, $O$ noktasını önce $s$ noktasına, sonra $s + t$ noktasına taşır; $(s + t)\mathbf{v}$ de bunu yapar. Bu, (a) maddesini ispatlar. (b) maddesinde $t\mathbf{v}$, $0$ noktasından $t$ noktasına giden oktur. Onu $s$ ile uzatmak $0$ noktasından $st$ noktasına giden oku verir ve bu ok $(st)\mathbf{v}$ vektörüdür.

\(c) için önce $t > 0$ olsun. $\mathbf{u} = \overrightarrow{OA}$ ve $\mathbf{v} = \overrightarrow{AB}$ çizin, böylece $\mathbf{u} + \mathbf{v} = \overrightarrow{OB}$ olur. $A'$ ve $B'$, $\overrightarrow{OA'} = t\mathbf{u}$ ve $\overrightarrow{OB'} = t\overrightarrow{OB}$ olan noktalar olsun. $O$, $A$ ve $B$ tek bir doğru üzerinde değilse, $OAB$ ve $OA'B'$ üçgenlerinin $O$ noktasındaki açıları aynıdır ve $O$ noktasındaki kenarları $t$ oranındadır. Yani bu üçgenler benzerdir, $A'B'$ kenarı $AB$ kenarına paraleldir, aynı yöne bakar ve uzunluğu $t$ katıdır. Bu $\overrightarrow{A'B'} = t\mathbf{v}$ demektir, dolayısıyla $t\mathbf{u} + t\mathbf{v} = \overrightarrow{OA'} + \overrightarrow{A'B'} = \overrightarrow{OB'} = t(\mathbf{u} + \mathbf{v})$ olur. $O$, $A$ ve $B$ tek bir doğru üzerindeyse, (a) maddesindeki gibi bu doğru üzerinde bir sayı doğrusu kullanın: $O$ noktasından $t$ ile uzatmak bütün sayıları $t$ ile çarpar ve $t(a + b) = ta + tb$ olur. $t = 0$ için iki taraf da $\mathbf{0}$ olur. $t < 0$ için $t = -r$ yazın, $r > 0$ olsun. (b) ve (d) maddelerine göre her $\mathbf{w}$ vektörü için $t\mathbf{w} = -(r\mathbf{w})$ olur, dolayısıyla $t(\mathbf{u} + \mathbf{v}) = -(r\mathbf{u} + r\mathbf{v})$ olur. $-(r\mathbf{u}) - (r\mathbf{v})$ vektörü $r\mathbf{u} + r\mathbf{v}$ vektörüne eklenince $\mathbf{0}$ verir, yani bu vektör $-(r\mathbf{u} + r\mathbf{v})$ ters vektörüdür ve $t\mathbf{u} + t\mathbf{v}$ vektörüne eşittir.
:::

::: lean prop:multiple-rules
:::

Bu kurallar ve toplama kurallarıyla, bilinmeyen bir sayı için denklem çözdüğünüz gibi bilinmeyen bir vektör için denklem çözebilirsiniz.

::: example ex:solve-for-vector
$3(\mathbf{x} - \mathbf{u}) = \mathbf{x} + \mathbf{v}$ eşitliğini sağlayan $\mathbf{x}$ vektörünü bulun. Sol tarafı (c) ile açın: $3\mathbf{x} - 3\mathbf{u} = \mathbf{x} + \mathbf{v}$. İki tarafa $3\mathbf{u} - \mathbf{x}$ ekleyin: $2\mathbf{x} = 3\mathbf{u} + \mathbf{v}$. $\tfrac{1}{2}$ ile çarpın ve (b) maddesini kullanın: $\mathbf{x} = \tfrac{3}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}$. Kontrol edin: $3(\tfrac{1}{2}\mathbf{u} + \tfrac{1}{2}\mathbf{v}) = \tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$ ve $\mathbf{x} + \mathbf{v}$ de $\tfrac{3}{2}\mathbf{u} + \tfrac{3}{2}\mathbf{v}$ olur.
:::

## Tek bir doğru üzerindeki noktalar

Katlar bir doğrunun noktalarını tarif eder. @fig:collinear içindeki resim fikri gösteriyor: $A$ noktasından $AB$ doğrusu boyunca giden oklar $\overrightarrow{AB}$ vektörünün katlarıdır, $A$ noktasından doğrunun dışındaki bir noktaya giden ok ise değildir.

::: proposition prop:collinear-points (Bir doğru üzerindeki noktalar)
$A$ ve $B$ farklı noktalar olsun. $C$ noktası, ancak ve ancak bir $t$ gerçek sayısı için $\overrightarrow{AC} = t\overrightarrow{AB}$ ise $AB$ doğrusu üzerindedir. Bu durumda $t$ sayısı tektir.
:::

::: proof
$AB$ doğrusu üzerine, $A$ noktası $0$'da ve $B$ noktası $1$'de olacak şekilde bir sayı doğrusu koyun. O zaman $\overrightarrow{AB}$, $0$'dan $1$'e giden oktur. $C$ doğru üzerindeyse sayısı $t$ olsun. $0$'dan $t$'ye giden okun uzunluğu $|t|$ birimdir, bu da $|t| \, \lVert \overrightarrow{AB} \rVert$ eder. Ok $t > 0$ iken $\overrightarrow{AB}$ ile aynı yöne, $t < 0$ iken ters yöne bakar. Yani $\overrightarrow{AC} = t\overrightarrow{AB}$ olur. Tersine, $\overrightarrow{AC} = t\overrightarrow{AB}$ ise, $t\overrightarrow{AB}$ okunun $A$ noktasından çizilen ucu sayı doğrusunun $t$ noktasındadır ve @prop:arrow-from-any-point gereğince bu uç $C$ noktasıdır. Yani $C$ doğru üzerindedir. $t$ sayısı tektir, çünkü farklı sayılar doğrunun farklı noktalarını verir.
:::

::: lean prop:collinear-points
:::

::: figure fig:collinear {fig=s23-collinear width=0.6}
$AB$ doğrusunun noktaları: $\overrightarrow{AC} = 2.5\,\overrightarrow{AB}$ ve $\overrightarrow{AD} = -\overrightarrow{AB}$. $P$ noktası doğrunun dışındadır ve $\overrightarrow{AP}$, $\overrightarrow{AB}$ vektörünün katı değildir.
:::

$t$ sayısı $C$ noktasının nerede olduğunu söyler. $0 < t < 1$ için $C$ noktası $A$ ile $B$ arasındadır, $t > 1$ için $B$ noktasının ötesindedir, $t < 0$ için $A$ noktasının öbür yanındadır.

::: example ex:three-points-on-a-line
$\overrightarrow{AB} = \mathbf{u} + 2\mathbf{v}$ ve $\overrightarrow{AC} = 3\mathbf{u} + 6\mathbf{v}$ olsun. Katlar için kurallara göre $3\mathbf{u} + 6\mathbf{v} = 3(\mathbf{u} + 2\mathbf{v})$ olur, yani $\overrightarrow{AC} = 3\overrightarrow{AB}$ ve $A$, $B$, $C$ tek bir doğru üzerindedir. $t = 3 > 1$ olduğundan $B$ noktası $A$ ile $C$ arasındadır. $\overrightarrow{BC} = \overrightarrow{AC} - \overrightarrow{AB} = 2\overrightarrow{AB}$ eşitliğinden $BC = 2AB$ buluruz, yani $B$ noktası $AC$ doğru parçasını $1 : 2$ oranında böler.
:::

::: pitfall pit:parallel-both-ways (Paralel, ters yönü de içerir)
Paralel vektörler zıt yönlere bakabilir: $\mathbf{v}$ ve $-3\mathbf{v}$ paraleldir. İki vektörü test etmek için $\mathbf{v} = t\mathbf{u}$ olan bir $t$ sayısı arayın. $t$ sayısının işareti önemli değildir. Eşit vektörler paraleldir ama paralel vektörler yalnızca $t = 1$ iken eşittir.
:::

::: pitfall pit:length-of-multiple (Negatif bir katın uzunluğu)
$t\mathbf{v}$ vektörünün uzunluğu $|t| \, \lVert \mathbf{v} \rVert$ olur, $t \lVert \mathbf{v} \rVert$ değil. $\lVert \mathbf{v} \rVert = 3$ ise $\lVert -2\mathbf{v} \rVert = 6$ olur, $-6$ değil. Uzunluk hiçbir zaman negatif olmaz. Eksi işareti yöndedir.
:::

::: check chk:stretching-arrows
1. $\lVert \mathbf{v} \rVert = 2$ olsun. $\lVert -3\mathbf{v} \rVert$ ve $\lVert \tfrac{1}{4}\mathbf{v} \rVert$ değerlerini bulun.
2. $2\mathbf{u} - 6\mathbf{v}$ ve $-\mathbf{u} + 3\mathbf{v}$ paralel midir ($\mathbf{u}$ ve $\mathbf{v}$ paralel değil)?
3. $2(\mathbf{u} + 3\mathbf{v}) - 3(\mathbf{u} - \mathbf{v})$ ifadesini sadeleştirin.
4. $\overrightarrow{AC} = -2\overrightarrow{AB}$. $C$ nerededir?
:::
