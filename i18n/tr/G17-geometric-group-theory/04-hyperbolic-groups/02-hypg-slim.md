---
title: İnce üçgenler
source: content/G17-geometric-group-theory/04-hyperbolic-groups/02-hypg-slim.md
source_hash: "9851c5d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$r \geq 0$ için bir $A$ kümesinin $r$-komşuluğu $N_r(A) = \{ p : d(p, A) \leq r \}$ kümesidir. Köşeleri $x, y, z$ olan bir jeodezik üçgen, kenarları olan üç jeodezikten, $[x, y]$, $[y, z]$ ve $[z, x]$ jeodeziklerinden oluşur.

::: definition def:hypg-slim (İnce üçgen)
$\delta \geq 0$ olsun. Her kenarı, öbür iki kenarın birleşiminin $\delta$-komşuluğunda bulunan bir jeodezik üçgene, $\delta$ sabitiyle **ince üçgen** (slim triangle) denir.
:::

::: definition def:hypg-hyperbolic (Hiperbolik uzay)
Bütün jeodezik üçgenleri $\delta$ sabitiyle ince olan bir jeodezik metrik uzay $\delta$-hiperboliktir. Uzay bir $\delta \geq 0$ için $\delta$-hiperbolik ise ona **Gromov hiperbolik uzay** (Gromov hyperbolic space) denir.
:::

@prop:hypg-plane gereğince $\mathbb{H}^2$ düzlemi $\delta = \log(1 + \sqrt2)$ ile hiperboliktir. Sınırlı bir uzay, sabit olarak çapı alındığında hiperboliktir. Öklid düzlemi hiperbolik değildir.

::: example ex:hypg-tree (Ağaçlar)
$T$, ayrıtlarının uzunluğu $1$ olan bir ağaç olsun. İki nokta arasında geri dönüşsüz tek bir yol vardır ve tek jeodezik bu yoldur. Bir üçgende $[x, y]$ ve $[x, z]$ yollarının ortak bir ilk parçası $[x, m]$ vardır. $y$'den $m$'ye ve oradan $z$'ye giden yolda geri dönüş yoktur, bu yüzden bu yol $[y, z]$ yoludur. Demek ki her kenar öbür ikisinin birleşiminde bulunur ve $T$, $0$-hiperboliktir.
:::

::: example ex:hypg-lattice (Kafes hiperbolik değildir)
$\mathbb{Z}^2$'nin $(1, 0)$ ve $(0, 1)$ üreteçleri için Cayley çizgesini ve $(0, 0)$, $(2n, 0)$, $(0, 2n)$ köşelerini alın. $(2n, 0)$ noktasından $(0, 2n)$ noktasına giden kenar $(2n, 2n)$ noktasından geçsin. Uzunluğu $4n$'dir, bu da uçlarının uzaklığıdır, bu yüzden bu kenar bir jeodeziktir. Üzerindeki $(n, 2n)$ noktasının düşey eksen üzerindeki kenara uzaklığı $n$, öbür kenara uzaklığı $2n$'dir. Demek ki hiçbir $\delta$ bütün $n$'ler için işe yaramaz.
:::

$\delta$-hiperbolik bir uzayda $n \geq 3$ jeodezik kenarı olan bir çokgenin her kenarı, öbür kenarların birleşiminin $(n - 2)\delta$-komşuluğunda bulunur. Bu, tümevarımla elde edilir: bir köşegen, bu kenarı ve komşularından birini içeren bir üçgeni kesip ayırır. Dörtgenler için sabit $2\delta$'dır.

## Gromov çarpımı

Aynı $o$ noktasından çıkan iki jeodezik ne kadar süre birlikte kalır? Bir ağaçta cevap bir formüldür.

::: definition def:hypg-gromov-product (Gromov çarpımı)
$X$ bir metrik uzay ve $o, y, z \in X$ olsun. $y$ ile $z$'nin $o$ noktasındaki **Gromov çarpımı** (Gromov product) şudur:
$$ (y \mid z)_o = \tfrac12 \bigl( d(o, y) + d(o, z) - d(y, z) \bigr) . $$
:::

Üçgen eşitsizliği gereğince $0 \leq (y \mid z)_o \leq \min(d(o, y), d(o, z))$ ve $(o \mid z)_y + (y \mid z)_o = d(o, y)$ olur. Demek ki her üçgenin, uçları arasındaki üç uzaklık üçgeninkilerle aynı olan bir üçayağı vardır: ayaklarının uzunlukları $(y \mid z)_o$, $(o \mid z)_y$ ve $(o \mid y)_z$ olur (@fig:hypg-product). Bir ağaçta üçgen bu üçayaktır ve $(y \mid z)_o$, $[o, y]$ ile $[o, z]$ jeodeziklerinin ortak parçasının uzunluğudur.

::: figure fig:hypg-product {fig=g17-hypg-product width=1.0}
(a) Disk modelinde bir üçgen. İşaretli üç nokta, kenarları uzunlukları Gromov çarpımları olan parçalara böler. (b) Uçları arasındaki uzaklıklar aynı olan üçayak.
:::

::: example ex:hypg-words (Kelimelerin ortak başlangıçları)
$F(a, b)$ serbest grubunda $g = ab^2a$, $h = ab^{-1}a$ ve $k = ab^2b$ olsun; hepsi indirgenmiş kelimedir. Cayley çizgesi bir ağaçtır. Bu yüzden $(g \mid h)_1 = 1$ olur, bu da ortak başlangıç $a$'nın uzunluğudur; $ab^2$ için de $(g \mid k)_1 = 3$ olur. Deneme olarak, $g^{-1}k = a^{-1}b$ eşitliği $\frac12(4 + 4 - 2) = 3$ verir.
:::

::: lemma lem:hypg-product (Çarpımlar ve uzaklıklar)
$X$ $\delta$-hiperbolik ve $o, y, z \in X$ olsun.

1. $(y \mid z)_o \leq d(o, [y, z]) \leq (y \mid z)_o + 2\delta$.
2. $p \in [o, y]$ ve $q \in [o, z]$ noktalarının $o$'ya uzaklığı aynı $t \leq (y \mid z)_o$ sayısı ise $d(p, q) \leq 4\delta$ olur.
:::

::: proof
1. $p \in [y, z]$ olsun. O zaman $d(o, y) \leq d(o, p) + d(p, y)$ ve $d(o, z) \leq d(o, p) + d(p, z)$ olur. Toplam, $(y \mid z)_o \leq d(o, p)$ verir. $[y, z]$ kenarı, $[o, y]$'ye en çok $\delta$ uzaklıktaki ve $[o, z]$'ye en çok $\delta$ uzaklıktaki kapalı parçalarının birleşimidir. Birincisi $y$'yi, ikincisi $z$'yi içerir ve $[y, z]$ bağlantılıdır. Bu yüzden bir $p \in [y, z]$ ile $u \in [o, y]$, $v \in [o, z]$ noktaları için $d(p, u) \leq \delta$ ve $d(p, v) \leq \delta$ olur. Şimdi şunu elde ederiz:
$$ d(y, z) = d(y, p) + d(p, z) \leq d(y, u) + d(v, z) + 2\delta \leq d(o, y) + d(o, z) - 2d(o, p) + 4\delta , $$
çünkü $d(y, u) = d(o, y) - d(o, u)$ ve $d(o, u) \geq d(o, p) - \delta$ olur, $v$ için de aynısı geçerlidir. Demek ki $d(o, p) \leq (y \mid z)_o + 2\delta$ olur.

2. Aynı yolla, bir $p_0 \in [o, y]$ noktası hem bir $q_0 \in [o, z]$ noktasına hem de $[y, z]$'nin bir noktasına en çok $\delta$ uzaklıktadır. $e_1 = d(o, p_0) + d(p_0, z) - d(o, z)$ ve $e_2 = d(y, p_0) + d(p_0, z) - d(y, z)$ diyelim. Her ikisi de $[0, 2\delta]$ aralığındadır ve $2(y \mid z)_o = 2d(o, p_0) - e_1 + e_2$ olur. Demek ki $\lvert d(o, p_0) - (y \mid z)_o \rvert \leq \delta$ olur.

$t > d(o, p_0)$ olsun. O zaman $a = d(p, p_0) = t - d(o, p_0) \leq \delta$ ve $\lvert d(o, q_0) - t \rvert \leq \delta + a$ olur. Demek ki $d(p, q) \leq d(p, p_0) + d(p_0, q_0) + d(q_0, q) \leq a + \delta + \delta + a \leq 4\delta$ olur.

$t \leq d(o, p_0)$ olsun. $o, p_0, q_0$ üçgeninde $p$ noktası, $[o, q_0]$'ın ya da $[p_0, q_0]$'ın bir $u$ noktasına en çok $\delta$ uzaklıktadır. $u \in [o, q_0]$ ise $\lvert d(o, u) - t \rvert \leq \delta$ ve $d(p, q) \leq 2\delta$ olur. $u \in [p_0, q_0]$ ise $a = d(p, p_0)$ ve $b = d(p, q_0)$ olsun. O zaman $a + b \leq 2\delta + d(p_0, q_0) \leq 3\delta$ ve $d(q_0, q) = \lvert d(o, q_0) - t \rvert \leq a + \delta$ olur. Demek ki $d(p, q) \leq b + a + \delta \leq 4\delta$ olur.
:::

## Dört noktalı bir koşul

::: proposition prop:hypg-four-points (Dört noktalı koşul)
$X$ bir metrik uzay ve $\eta \geq 0$ olsun. Şu eşitsizliği ele alalım:
$$ (x \mid z)_o \geq \min\bigl( (x \mid y)_o, (y \mid z)_o \bigr) - \eta . $$ {#eq:hypg-four-points}

1. $X$ $\delta$-hiperbolik ise @eq:hypg-four-points eşitsizliği $\eta = 3\delta$ ile bütün $o, x, y, z \in X$ için sağlanır.
2. $X$ jeodezik ise ve @eq:hypg-four-points eşitsizliği $\eta$ ile bütün $o, x, y, z \in X$ için sağlanıyorsa $X$ $4\eta$-hiperboliktir.
:::

::: proof
1. @lem:hypg-product gereğince bir $p \in [x, z]$ için $d(o, p) \leq (x \mid z)_o + 2\delta$ olur. Bu nokta, $[x, y]$'nin ya da $[y, z]$'nin bir $w$ noktasına en çok $\delta$ uzaklıktadır. O zaman $d(o, w) \leq (x \mid z)_o + 3\delta$ olur ve aynı lemma gereğince $d(o, w)$ en az $(x \mid y)_o$ ya da en az $(y \mid z)_o$ kadardır.

2. $p$, bir $x, y, z$ üçgeninin $[x, y]$ kenarı üzerinde olsun. $(y \mid z)_x + (x \mid z)_y = d(x, y)$ olduğundan $d(x, p) \leq (y \mid z)_x$ ya da $d(y, p) \leq (x \mid z)_y$ olur. İki durum birbirine benzer, bu yüzden $t = d(x, p) \leq (y \mid z)_x$ olsun. $q \in [x, z]$ noktasının $x$'e uzaklığı $t$ olsun. O zaman $(p \mid y)_x = t$ ve $(z \mid q)_x = t$ olur. Eşitsizliği $x$ noktasında iki kez kullanırız:
$$ (y \mid q)_x \geq \min\bigl( (y \mid z)_x, t \bigr) - \eta = t - \eta , \qquad (p \mid q)_x \geq \min\bigl( t, (y \mid q)_x \bigr) - \eta \geq t - 2\eta . $$
Ama $(p \mid q)_x = t - \frac12 d(p, q)$ olur. Demek ki $d(p, q) \leq 4\eta$ olur.
:::

Koşulun, taban noktası içermeyen bir biçimi vardır. Çarpımların tanımını @eq:hypg-four-points eşitsizliğinde yerine koyar ve noktaları yeniden adlandırırsak şunu elde ederiz:
$$ d(x, y) + d(z, t) \leq \max\bigl( d(x, z) + d(y, t), \; d(x, t) + d(y, z) \bigr) + 2\eta \qquad \text{bütün noktalar için: } x, y, z, t . $$ {#eq:hypg-four-sums}
Dört nokta iki ikiliye üç yolla ayrılır, bu da üç uzaklık toplamı verir. Demek ki en küçük $\eta$, en büyük toplam ile ikinci en büyük toplam arasındaki olabilecek en büyük farkın yarısıdır. Bir ağaçta en büyük iki toplam her zaman eşittir. Kısım 4.9, sonlu metrik uzaylar için $\eta$'yı hesaplar. Bu bölümde “$\delta$-hiperbolik” her zaman ince üçgenlerle ilgilidir ve o zaman @eq:hypg-four-points eşitsizliği $3\delta$ ile sağlanır.

::: check chk:hypg-slim
1. $\mathbb{Z}^2$'de $(g \mid h)_1$ çarpımını $g = (n, 0)$ ve $h = (0, n)$ için, sonra $g = (n, n)$ ve $h = (n, 0)$ için hesaplayın.
2. $\mathbb{Z}^2$'nin dört noktası $(0, 0), (n, 0), (0, n), (n, n)$ verilsin: @eq:hypg-four-sums eşitsizliğindeki üç toplam nedir ve hangi $\eta$ gerekir?
3. Uzunluğu $1$ olan bir çember hiperbolik midir? Uzunlukları $1, 2, 3, \dots$ olan ve ortak bir noktada birleştirilen çemberler hiperbolik bir uzay mıdır?
:::
