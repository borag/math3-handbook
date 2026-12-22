---
title: Dostluk teoremi
source: content/D3-graph-theory/11-strongly-regular/06-srg-friendship.md
source_hash: "461ca406"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi girişteki partiye dönüyoruz. En az iki köşesi olan ve birbirinden farklı herhangi iki köşesinin tek bir ortak komşusu bulunan bir çizgeye **dostluk çizgesi** (friendship graph) denir.

::: definition def:srg-windmill (Yel değirmeni çizgesi)
$m \ge 1$ için, tek bir ortak köşesi (merkezi) olan ve başka ortak köşesi bulunmayan $m$ üçgenden oluşan çizgeye $m$ kanatlı **yel değirmeni çizgesi** (windmill graph) denir. Bu çizgenin $2m + 1$ köşesi vardır.
:::

::: lean def:srg-windmill
:::

Her yel değirmeni bir dostluk çizgesidir (@fig:srg-windmill). Aynı kanadın iki köşesinin ortak komşusu kanadın üçüncü köşesidir. Farklı kanatlardaki iki köşenin ortak komşusu merkezdir. Merkezin ve başka bir $x$ köşesinin ortak komşusu, $x$'in kanadındaki diğer köşedir.

::: figure fig:srg-windmill {fig=d3-srg-windmill width=0.8}
(a) 4 kanatlı yel değirmeni çizgesi. Farklı kanatlardaki $x$ ve $y$ köşelerinin tek ortak komşusu $w$ merkezidir. (b) Aynı çizgeden $w$ silindiğinde: kalan 8 köşe bir mükemmel eşleme oluşturur.
:::

::: theorem thm:srg-friendship (Dostluk teoremi) {lean="none: proved only in the Archive of Mathlib as `Theorems100.friendship_theorem`, which math3-lean does not import; a copy is long"}
Her sonlu dostluk çizgesi bir yel değirmeni çizgesidir.
:::

İspat iki adımdan oluşur. İlk adım bir sayma argümanıdır, ikinci adım ise özdeğerleri kullanır.

::: proposition prop:srg-friendship-regular (Merkezi olmayan dostluk çizgeleri) {lean="none: proved only in the Archive of Mathlib, which math3-lean does not import; a copy is long"}
$G$ sonlu bir dostluk çizgesi olsun. O zaman:

1. $G$'nin 4-döngüsü yoktur;
2. komşu olmayan iki köşenin derecesi aynıdır;
3. hiçbir köşe diğer bütün köşelere komşu değilse $G$ düzenlidir.
:::

::: proof
1. Bir 4-döngünün karşılıklı iki köşesinin iki ortak komşusu olurdu.
2. $u$ ve $v$ komşu olmasın. $x \in N(u)$ için $x \ne v$ olduğundan, $x$ ile $v$'nin tek bir ortak komşusu $\phi(x)$ vardır ve $\phi(x) \in N(v)$ olur (@fig:srg-friendship-proof). $u \notin N(v)$ olduğundan $\phi(x) \ne u$ olur. $x \ne x'$ için $\phi(x) = \phi(x') = y$ olsaydı, $u$ ile $y$'nin $x$ ve $x'$ gibi iki ortak komşusu olurdu, bu ise yanlıştır. Demek ki $\phi$, $N(u)$ kümesinden $N(v)$ kümesine birebir bir fonksiyondur ve $\deg u \le \deg v$ olur. Simetriden dolayı dereceler eşittir.
3. Madde 2 gereğince derece, $\bar G$ tümleyeninin her ayrıtı boyunca sabittir. $\bar G$ bağlantısız olsun; bir $X$ bileşeni ve geri kalan $Y$ olsun. $G$'de $X$'in her köşesi $Y$'nin her köşesine komşudur. İki tarafın da iki köşesi olsaydı $G$ bir 4-döngü içerirdi. Demek ki taraflardan biri tek bir köşedir ve bu köşe diğer bütün köşelere komşudur. Bu yüzden, öyle bir köşe yoksa $\bar G$ bağlantılıdır ve $G$ düzenlidir.
:::

::: figure fig:srg-friendship-proof {fig=d3-srg-friendship-proof width=0.6}
@prop:srg-friendship-regular önermesinin ispatındaki $\phi$ dönüşümü. $u$ ve $v$ köşeleri komşu değildir. $u$'nun her $x$ komşusu, $x$ ile $v$'nin ortak komşusu olan $\phi(x)$ köşesine gider; bu köşe $x$'in altında çizilmiştir. $u$'nun aynı görüntüye sahip iki komşusu, $u$ ile birlikte bir 4-döngü oluştururdu.
:::

::: proof (@thm:srg-friendship teoreminin ispatı)
Önce bir $w$ köşesinin diğer bütün köşelere komşu olduğunu varsayalım. $x \ne w$ olsun. $x$ ile $w$'nin tek bir ortak komşusu vardır ve $w$ dışındaki her köşe $w$'nin komşusudur. Yani $x$'in $w$ dışında tek bir komşusu vardır. Böylece $G - w$ çizgesi bir mükemmel eşlemedir ve $G$, merkezi $w$ olan bir yel değirmenidir.

Şimdi hiçbir köşenin diğer bütün köşelere komşu olmadığını varsayalım. @prop:srg-friendship-regular gereğince $G$, bir $k$ için $k$-düzenlidir. $G$ tam çizge değildir, çünkü $n \ge 3$ için $K_n$'nin diğer bütün köşelere komşu bir köşesi vardır ve $K_2$ bir dostluk çizgesi değildir. Herhangi iki köşenin tek bir ortak komşusu olduğundan $G$, $(n, k, 1, 1)$ parametreleriyle güçlü düzenli çizgedir ve bağlantılıdır. @eq:srg-relation, $k(k - 2) = n - k - 1$ verir, yani $n = k^2 - k + 1$ olur. $k \le 2$ için bu, $n \le 3$ verir. En çok 3 köşesi olan tek dostluk çizgesi $K_3$'tür ve onun diğer bütün köşelere komşu bir köşesi vardır. Demek ki $k \ge 3$ olur.

Burada $a - c = 0$ ve $\Delta = 4(k - 1)$'dir. Parametreler, $a = c - 1$ olan konferans çizgelerinin parametreleri değildir. Bu yüzden @thm:srg-integrality gereğince $m = \sqrt{k - 1}$ bir tam sayıdır ve $r = m$, $s = -m$ olur. @eq:srg-multiplicities gereğince $g - f = 2k/(2m) = (m^2 + 1)/m$ bulunur. Bu bir tam sayıdır, dolayısıyla $m$, $m^2 + 1$'i böler ve bu yüzden 1'i de böler. Böylece $m = 1$ ve $k = 2$ olur, bu da $k \ge 3$ ile çelişir. Demek ki bu durum gerçekleşmez.
:::

`examples/D3/srg` içindeki `Friendship` fonksiyonu dostluk özelliğini test eder. Testler fonksiyonu en çok 7 köşeli bütün etiketli çizgeler üzerinde çalıştırır ve bunlardan 122'si testi geçer. Biri tek köşeli çizgedir; çifti olmadığı için geçer. Diğerleri $1 + 15 + 105$ etiketli yel değirmenidir. 5 köşeli bir yel değirmeninin 15 etiketlemesi vardır: merkez için 5 seçim ve diğer dört köşenin 3 eşlemesi. Aynı şekilde 7 köşeli bir yel değirmeninin $7 \cdot 15 = 105$ etiketlemesi vardır.

Teorem çizgenin sonlu olmasını gerektirir. Yel değirmeni olmayan sonsuz bir dostluk çizgesi vardır (@exr:srg-infinite-friendship). İspatın ikinci adımı özdeğerleri katlılıklarıyla birlikte sayar ve bunun için çizgenin sonlu olması gerekir.

::: check chk:srg-friendship
1. 2 kanatlı yel değirmeni çizgesinin 10 köşe çiftinin her birinin tek bir ortak komşusu olduğunu kontrol edin.
2. Bir dostluk çizgesinin 9 köşesi var. Kaç ayrıtı vardır?
3. $C_4$ çizgesi için ispatın hangi adımı bozulur ve $C_4$ neden bir dostluk çizgesi değildir?
:::
