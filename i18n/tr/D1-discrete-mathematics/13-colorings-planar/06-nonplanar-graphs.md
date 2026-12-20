---
title: Düzlemsel olmayan çizgeler
source: content/D1-discrete-mathematics/13-colorings-planar/06-nonplanar-graphs.md
source_hash: "d2cd59c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç evin her birinin üç hizmete, yani suya, gaza ve elektriğe birer hat bağlaması gerekiyor. Bu dokuz hat düzlemde hiç kesişmeden çizilebilir mi? Bu bilmecenin çizgesi $K_{3,3}$ tam iki parçalı çizgesidir ve insanlar bu bilmeceyi bir yüzyıldan uzun süredir deniyor. @fig:k5-k33 içindeki gibi her denemede en az bir kesişme kalır. Hiçbir denemenin başarılı olamayacağını ispatlamak için bütün düzlemsel çizgelerin sahip olduğu bir özelliğe ihtiyacımız var ve Euler formülü bunu verir.

::: figure fig:k5-k33 {fig=d1-k5-k33 width=0.9}
$K_5$ ve $K_{3,3}$ çizgelerinin her biri birer kesişmeyle çizilmiştir, kesişmeler daire içine alınmıştır. (a) $K_5$: bir üçgen, bir köşesi içeride ve bir köşesi aşağıda; bir ayrıt dışarıdan dolanır ve bir ayrıt yine üçgenin bir kenarını kesmek zorundadır. (b) $K_{3,3}$: köşeleri iki parça arasında dönüşümlü olan bir altıgen; bir uzun köşegen içeride, bir tanesi dışarıdan dolanır ve üçüncüsü içerideki köşegeni keser.
:::

## Düzlemsel çizgelerin ayrıt sayısı azdır

::: proposition prop:planar-edge-bound (Düzlemsel çizgelerin ayrıt sayısı azdır)
$G$, $v \ge 3$ köşeli ve $e$ ayrıtlı bağlantılı bir düzlemsel çizge olsun. O zaman şu eşitsizlik geçerlidir:
$$ e \le 3v - 6 . $$ {#eq:col-planar-edges}
$G$ üçgen içermiyorsa $e \le 2v - 4$ olur.
:::

::: proof
$G$'yi düzlemde çizin ve çizimin yüz sayısı $f$ olsun. Her yüzün uzunluğu en az 3'tür. Uzunluğu 1 ya da 2 olan bir yüzü bir ilmek ya da uç köşeleri aynı olan iki ayrıt sınırlardı ve basit bir çizgede bunların ikisi de yoktur. Geriye kalan tek durum, 2 köşeli ve tek ayrıtlı çizgedir. Yüzlerin uzunluklarının toplamı $2e$ eder, yani $3f \le 2e$. @thm:euler-formula gereğince $f = 2 - v + e$ olur, dolayısıyla $3(2 - v + e) \le 2e$ elde ederiz ve bu $e \le 3v - 6$ verir.

$G$ üçgen içermiyorsa uzunluğu 3 olan bir yüz, uzunluğu 3 olan bir döngüyle, yani bir üçgenle sınırlanırdı. Bu yüzden her yüzün uzunluğu en az 4'tür ve $4f \le 2e$ olur. $f = 2 - v + e$ ile bu, $4(2 - v + e) \le 2e$ verir, yani $e \le 2v - 4$.
:::

Bu sınıra, her yüzü üçgen olan düzlemsel çizgelerde ulaşılır. $6 = 3 \cdot 4 - 6$ ayrıtlı $K_4$ ile @fig:platonic-graphs içindeki sekizyüzlü ve yirmiyüzlü buna örnektir.

::: corollary cor:col-k5-k33 ($K_5$ ve $K_{3,3}$ düzlemsel değildir)
$K_5$ tam çizgesi ve $K_{3,3}$ tam iki parçalı çizgesi düzlemsel değildir.
:::

::: proof
$K_5$ çizgesi bağlantılıdır ve onun için $v = 5$, $e = 10$ olur. Ama $3v - 6 = 9 < 10$ olduğundan @eq:col-planar-edges sağlanmaz ve $K_5$ düzlemsel değildir. $K_{3,3}$ çizgesi bağlantılıdır ve onun için $v = 6$, $e = 9$ olur; ayrıca üçgen içermez, çünkü iki parçalıdır ve üçgen tek uzunlukta bir döngüdür. Ama $2v - 4 = 8 < 9$ olduğundan $K_{3,3}$ düzlemsel değildir.
:::

Demek ki üç eve de kesişme olmadan hizmet götürülemez.

::: pitfall pit:col-edge-bound-one-way (Ayrıt sınırı düzlemsellik için bir test değildir)
@prop:planar-edge-bound, düzlemsel bir çizgenin ayrıt sayısının az olduğunu söyler. Ayrıt sayısı az olan her çizgenin düzlemsel olduğunu söylemez. $K_{3,3}$ çizgesinin $9 \le 3 \cdot 6 - 6$ ayrıtı vardır ve düzlemsel değildir. Bu sınır bir çizgenin düzlemsel olmadığını ispatlayabilir; bir çizgenin düzlemsel olduğunu asla ispatlayamaz. Bunun için bir çizime ihtiyacınız vardır.
:::

## Derecesi küçük bir köşe

Ayrıt sayısı üzerindeki sınır, en küçük derece için de bir sınır verir ve boyama ispatları buna ihtiyaç duyar.

::: corollary cor:col-degree-five (Derecesi en çok beş olan bir köşe)
En az bir köşesi olan her düzlemsel çizgenin derecesi en çok 5 olan bir köşesi vardır.
:::

::: proof
$H$, çizgenin bir bağlantılı bileşeni olsun. $H$'nin en çok 6 köşesi varsa $H$'nin her köşesinin derecesi en çok 5'tir. Aksi hâlde $H$, $v \ge 7$ köşeli bağlantılı bir düzlemsel çizgedir ve @eq:col-planar-edges gereğince en çok $3v - 6$ ayrıtı vardır. @thm:handshake gereğince $H$ içindeki derecelerin toplamı $2e \le 6v - 12 < 6v$ eder. Bu yüzden $H$ içindeki ortalama derece 6'dan küçüktür ve derecesi en çok 5 olan bir köşe vardır.
:::

## Kuratowski teoremi

Bir çizge düzlemselse alt çizgelerinin her biri de düzlemseldir, çünkü çizgenin bir çizimi alt çizgenin bir çizimini içerir. Bu yüzden $K_5$ ya da $K_{3,3}$ çizgesini alt çizge olarak içeren bir çizge düzlemsel değildir. Daha fazlası da doğrudur. Bir $H$ çizgesinin bir altbölüntüsü, $H$'nin ayrıtlarını iç köşeleri yeni ve birbirinden farklı olan yollarla değiştirir. Bir altbölüntünün çizimi $H$'nin bir çizimini verir: her yolu tek bir yay olarak okuyun. Bu yüzden $K_5$ ya da $K_{3,3}$ çizgesinin bir altbölüntüsünü içeren çizge düzlemsel değildir. 1930'da K. Kuratowski bunların tek engel olduğunu ispatladı [@kuratowski1930].

::: theorem thm:col-kuratowski (Kuratowski teoremi)
Bir çizge ancak ve ancak $K_5$ ya da $K_{3,3}$ çizgesinin bir altbölüntüsü olan bir alt çizgesi yoksa düzlemseldir.
:::

Teoremi ispatlamıyoruz; ispat [@diestel2017, Kısım 4.4] içindedir. Petersen çizgesi düzlemsel değildir, çünkü $K_{3,3}$ çizgesinin bir altbölüntüsü olan bir alt çizgesi vardır. @exr:col-petersen-nonplanar alıştırması sizden sayarak daha kısa bir ispat ister.

## Platon cisimleri

Dışbükey bir cisim bir düzlem çizgesi verir. Cismi bir masanın üzerine koyun ve üst yüzünün hemen üstündeki bir noktadan içine bakın. Köşelerini ve ayrıtlarını bir çizim olarak görürsünüz ve üst yüz dış yüz olur. @fig:platonic-graphs içindeki resim, beş Platon cismini bu biçimde çizilmiş olarak gösteriyor.

::: figure fig:platonic-graphs {fig=d1-platonic-graphs width=1.0}
Düzlem çizgeleri olarak beş Platon cismi. Cismin her yüzü çizimin bir yüzüdür ve dış yüz göze en yakın yüzdür. Her çizimin altında onun için $v - e + f = 2$ Euler formülü yazılıdır.
:::

Bir Platon cisminde her yüz $p$ kenarlı düzgün bir çokgendir ve her köşede $q$ yüz buluşur. Bu yüzden çizge $q$-düzenlidir ve her yüzün uzunluğu $p$'dir. O zaman Euler formülü yalnızca beş $(p, q)$ ikilisine izin verir ve @exr:col-platonic alıştırması bunu ispatlamanızı ister. Tam beş Platon cisminin olmasının nedeni budur.

::: check chk:col-nonplanar
1. @prop:planar-edge-bound ile $K_6$ çizgesinin düzlemsel olmadığını gösterin.
2. Üçgensiz, bağlantılı bir düzlemsel çizgenin 10 köşesi var. En çok kaç ayrıtı olabilir?
3. $K_{2,4}$ çizgesinin 6 köşesi ve 8 ayrıtı var. Düzlemsel midir?
:::
