---
title: Çözümler
source: content/D3-graph-theory/11-strongly-regular/solutions.md
source_hash: "ccee88a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:srg-definition
1. Evet. $K_{3,3}$ 3-düzenlidir, komşu iki köşe farklı taraflardadır ve ortak komşuları yoktur, komşu olmayan iki köşe aynı taraftadır ve diğer tarafın 3 köşesinin hepsi onların ortak komşusudur. Parametreler $(6, 3, 0, 3)$'tür.
2. @prop:srg-complement $(5, 2, 0, 1)$ verir. Tümleyen, $x \sim x \pm 2$ ile tanımlanan beş köşeli yıldızdır ve bu yine bir 5-döngüdür.
3. $4 \cdot 2 = (n - 5) \cdot 2$, yani $n = 9$. $3 \times 3$ tahtasının kale çizgesi bu parametrelere sahiptir.
:::

::: answer chk:srg-eigenvalues
1. @eq:srg-quadratic denklemi $x^2 - 4 = 0$ olur, yani $r = 2$ ve $s = -2$, $\sqrt\Delta = 4$. Sonra $f = \frac12(15 - 12/4) = 6$ ve $g = 9$. Spektrum $6^1\, 2^6\, (-2)^9$'dur.
2. $C_5$'in komşu olmayan iki köşesinin bir ortak komşusu vardır, bu yüzden $A^2$'nin bu elemanı 1'dir. Sağ tarafta eleman $k \cdot 0 + a \cdot 0 + c \cdot 1 = 1$'dir.
3. $\operatorname{tr} A^2 = 3^2 + 5 \cdot 1^2 + 4 \cdot (-2)^2 = 30$. @eq:gmx-traces gereğince bu sayı $2m$'dir ve Petersen çizgesinin 15 ayrıtı vardır.
:::

::: answer chk:srg-integrality
1. $10 \cdot 5 = 10 \cdot 5$. Burada $2k + (n - 1)(a - c) = 20 - 20 = 0$, yani $f = g$ ve küme, $c = 5$ olan konferans çizgesinin parametre kümesidir.
2. $4 \cdot 2 = 8$ ama $(15 - 5) \cdot 1 = 10$. Küme 2. adımda, yani bağıntıda takılır.
:::

::: answer chk:srg-paley
1. 17 modülünde kareler $1, 2, 4, 8, 9, 13, 15, 16$'dır. $P(17)$ çizgesinin parametreleri $(17, 8, 3, 4)$'tür.
2. 13 modülünde kareler $1, 3, 4, 9, 10, 12$'dir, yani $t = 2$ bir kare değildir. $\{0, 1\}$ ayrıtı $\{0, 2\}$'ye gider ve $2 - 0 = 2$ bir kare değildir, bu yüzden $\{0, 2\}$ bir ayrıt değildir.
3. $m = 6! = 720 \equiv 5 \pmod{13}$ ve $5^2 = 25 \equiv -1$.
:::

::: answer chk:srg-moore
1. $n = 57^2 + 1 = 3250$. Burada $\Delta = 225$ ve $d = 15$, yani $f - g = (57^2 - 114)/15 = 209$ ve $f + g = 3249$. Böylece $f = 1729$ ve $g = 1520$.
2. $k = 4$ için $\Delta = 13$ bir kare değildir ve $k \ne 2$.
3. $P_0$'ın 0 köşesi her $Q_i$'nin 0 köşesine komşudur, $P_1$'in 0 köşesi ise $Q_i$'nin $i$ köşesine komşudur. Başka ortak komşuları yoktur, bu yüzden ortak komşu $Q_0$'ın 0 köşesidir.
:::

::: answer chk:srg-friendship
1. $w$ merkez olsun ve kanatlar $w x_1 y_1$ ile $w x_2 y_2$ olsun. $\{x_1, y_1\}$ ve $\{x_2, y_2\}$ çiftlerinin ortak komşusu $w$'dir. $\{x_1, x_2\}$, $\{x_1, y_2\}$, $\{y_1, x_2\}$ ve $\{y_1, y_2\}$ çiftlerinin, yani dört çiftin ortak komşusu $w$'dir. $w$'yi içeren dört çiftin ortak komşusu kanadın üçüncü köşesidir. Toplam 10 çift eder.
2. @thm:srg-friendship gereğince çizge $2m + 1 = 9$ köşeli bir yel değirmeni çizgesidir, yani $m = 4$ ve $3m = 12$ ayrıtı vardır.
3. $C_4$ bir 4-döngüdür, bu yüzden @prop:srg-friendship-regular önermesinin 1. maddesi bozulur. Karşılıklı köşelerinin iki ortak komşusu, komşu köşelerinin ise hiç ortak komşusu yoktur.
:::

## Alıştırmalar

::: solution exr:srg-check-parameters
$C_6$ güçlü düzenli değildir: uzaklığı 2 olan köşelerin bir ortak komşusu vardır, karşılıklı köşelerin ise yoktur. $Q_3$ de değildir: uzaklığı 2 olan köşelerin iki ortak komşusu vardır, karşılıklı köşelerin ise yoktur. $K_{4,4}$ çizgesinin parametreleri $(8, 4, 0, 4)$'tür. $K_{3,3}$ çizgesinin ayrıt çizgesi $3 \times 3$ tahtasının kale çizgesidir (@exr:srg-rook-line-graph) ve parametreleri $(9, 4, 1, 2)$'dir.
:::

::: solution exr:srg-degree-two
Bağlantılı 2-düzenli bir çizge bir $C_n$ döngüsüdür. $C_3$ tam çizgedir. $C_4$'ün parametreleri $(4, 2, 0, 2)$, $C_5$'in parametreleri $(5, 2, 0, 1)$'dir. $n \ge 6$ için uzaklığı 2 olan köşelerin bir ortak komşusu, uzaklığı 3 olan köşelerin ise hiç ortak komşusu yoktur. Cevap $C_4$ ve $C_5$'tir.
:::

::: solution exr:srg-squares-29
Kareler $1, 4, 5, 6, 7, 9, 13, 16, 20, 22, 23, 24, 25, 28$'dir. @thm:srg-paley gereğince $P(29)$ çizgesinin parametreleri $(29, 14, 6, 7)$'dir. @eq:srg-quadratic denklemi $x^2 + x - 7 = 0$ olur, yani özdeğerler bir kez $14$ ve her biri 14 kez $\frac12(-1 \pm \sqrt{29})$'dur. `Parameters(Paley(29))` bu parametreleri verir.
:::

::: solution exr:srg-rook-line-graph
Satırlar $K_{m,m}$'nin bir tarafı, sütunlar öbür tarafı olsun. $(i, j)$ karesini, $i$ satırından $j$ sütununa giden ayrıta götürün. İki kare ancak ve ancak ayrıtları bir uç köşeyi paylaşıyorsa aynı satırda ya da aynı sütundadır. Yani bu dönüşüm, ayrıt çizgesine bir izomorfizmadır. Tanım gereği $T(m)$, $K_m$'nin ayrıt çizgesidir.
:::

::: solution exr:srg-clebsch
1. $u \oplus v$, $u$ ile $v$'nin farklı olduğu yerlerde 1 olan kelime olsun ve $S$, ağırlığı 1 ya da 4 olan beş kelimenin kümesi olsun. O zaman ancak ve ancak $u \oplus v \in S$ ise $u \sim v$ olur. $u$ ile $v$'nin bir ortak komşusu, $s, s' \in S$ için $u \oplus s = v \oplus s'$ biçimindedir, yani $s \oplus s' = u \oplus v$. $S$'nin farklı iki kelimesinin toplamları, her biri tek bir çiftten gelen, ağırlığı 2 olan 6 kelime ve her biri tek bir çiftten gelen, ağırlığı 3 olan 4 kelimedir. Hiçbiri $S$'de değildir, bu yüzden $a = 0$. Komşu olmayan bir çiftte $u \oplus v$ kelimesinin ağırlığı 2 ya da 3'tür. Bu kelime tek bir $\{s, s'\}$ çiftinden gelir ve $u \oplus s$ ile $u \oplus s'$ iki ortak komşusunu verir. Yani $c = 2$ ve çizge 5-düzenlidir.
2. $0000$'ın komşuları $S$'nin kelimeleridir ve $a = 0$ olduğundan aralarında ayrıt yoktur. Diğer 10 kelimenin ağırlığı 2 ya da 3'tür. $i$ ve $j$ yerlerinde 1 olan, ağırlığı 2 olan kelimeye $\{i, j\}$ alt kümesinin, sıfırı $l$ yerinde olan, ağırlığı 3 olan kelimeye $\{l, 5\}$ alt kümesinin adını verin. Ağırlığı 2 olan iki kelime ancak ve ancak bütün yerlerde farklıysa, yani alt kümeler ayrıksa komşudur. Ağırlığı 2 olan $\{i, j\}$ kelimesi ile sıfırı $l$ yerinde olan, ağırlığı 3 olan kelime ancak ve ancak $l \notin \{i, j\}$ ise, yani $\{i, j\}$ ile $\{l, 5\}$ ayrıksa tek bir yerde farklıdır. Ağırlığı 3 olan iki kelime iki yerde farklıdır ve $\{l, 5\}$ ile $\{l', 5\}$ kesişir. Bu, @def:graph-petersen içindeki Petersen çizgesidir.
3. Bir program her iki olguyu da doğrular.
:::

::: solution exr:srg-families-spectra
1. Burada $a - c = m - 4$ ve $k - c = 2m - 4$ ve $x^2 - (m - 4)x - (2m - 4) = (x - (m - 2))(x + 2)$. $f + g = m^2 - 1$ ve $2(m - 1) + f(m - 2) - 2g = 0$ ile $fm = 2m(m - 1)$ buluruz. Yani $f = 2(m - 1)$ ve $g = (m - 1)^2$.
2. Burada $a - c = m - 6$ ve $k - c = 2m - 8$ ve ikinci dereceden polinom $(x - (m - 4))(x + 2)$ olur. $f + g = (m - 2)(m + 1)/2$ ve $2(m - 2) + f(m - 4) - 2g = 0$ ile $f(m - 2) = (m - 2)(m - 1)$ buluruz. Yani $f = m - 1$ ve $g = m(m - 3)/2$.
:::

::: solution exr:srg-disconnected
1. $c > 0$ ise komşu olmayan iki köşenin bir ortak komşusu vardır, bu yüzden her uzaklık en çok 2'dir. $G$ tam çizge olmadığından çap 2'dir. $c = 0$ durumu 2. maddededir.
2. $G$'nin ayrıtları olduğundan $k > 0$ ve @eq:srg-relation $a = k - 1$ verir. $v$ bir köşe ve $w$ onun bir komşusu olsun. O zaman $w$'nin komşuları $v$ ve $N(v)$ içindeki $k - 1$ başka köşedir, yani bütün komşuları $\{v\} \cup N(v)$ içindedir. Böylece $\{v\} \cup N(v)$ bir bileşendir ve bir $K_{k + 1}$'dir. $G$ tam çizge olmadığından en az iki bileşeni vardır, yani bağlantılı değildir.
3. Tümleyen $c' = n - 2k + a$ ile güçlü düzenlidir, bu yüzden 1. madde gereğince ancak ve ancak $n - 2k + a > 0$ ise bağlantılıdır. $c = k$ ise @eq:srg-relation $k - a - 1 = n - k - 1$ verir, yani $c' = 0$. $c' = 0$ ise 2. madde gereğince tümleyen tam çizgelerin birleşimidir, yani $G$ eşit boyutlu parçaları olan bir tam çok parçalı çizgedir. Bir parçanın iki köşesinin $k$ komşusunun hepsi ortaktır, yani $c = k$.
:::

::: solution exr:srg-minus-one
$x^2 \equiv -1$ olsun. O zaman $x \not\equiv 0$ ve Fermat'nın küçük teoremi $x^{p - 1} \equiv 1$ verir. Ama $(p - 1)/2$ tek sayıdır, yani $x^{p - 1} = (x^2)^{(p - 1)/2} \equiv (-1)^{(p - 1)/2} = -1$. Böylece $1 \equiv -1$ olur ve $p$, 2'yi böler. Bu yanlıştır.
:::

::: solution exr:srg-converse
$k$, $\theta$ ve $\eta$ özdeğerler olsun ve $\nu = (k - \theta)(k - \eta)/n$ olsun. @exr:gmx-three-eigenvalues alıştırmasının 2. maddesi $A^2 = (\theta + \eta)A - \theta\eta I + \nu J$ verir. Elemanları karşılaştırın. Komşu iki köşenin $\theta + \eta + \nu$ ortak komşusu, komşu olmayan iki köşenin $\nu$ ortak komşusu vardır. Tam çizgenin iki farklı özdeğeri, ayrıtsız çizgenin bir özdeğeri vardır. Yani $G$ güçlü düzenlidir.
:::

::: solution exr:srg-paley-tournament
1. @exr:srg-minus-one alıştırması ve @prop:srg-squares-mod-p gereğince $-1$ bir kare değildir ve $x \ne y$ için $y - x$ ile $x - y = -(y - x)$ sayılarından tam olarak biri bir karedir. Yani herhangi iki köşe arasında tek bir yay vardır. $x$'in çıkış derecesi, sıfırdan farklı karelerin sayısı olan $(p - 1)/2$'dir.
2. Ötelemeler ve karelerle çarpmalar yayları korur. Her $x \to y$ yayını $0 \to 1$ yayına götürürler, bu yüzden iki uçtan da yay gelen köşelerin $\nu$ sayısı her çift için aynıdır. $x \to z$ ve $y \to z$ yayları olan $(\{x, y\}, z)$ üçlülerini sayın. Her $z$'nin giriş derecesi $(p - 1)/2$'dir, yani $p \binom{(p - 1)/2}{2} = \nu \binom p2$. Bu $\nu = (p - 3)/4$ verir.
:::

::: solution exr:srg-infinite-friendship
$G_i$'nin iki köşesinin $G_i$ içinde en çok bir ortak komşusu olduğunu $i$ üzerinden tümevarımla gösteririz. Bu $C_5$ için doğrudur. $\{x, y\}$ çifti için eklenen yeni bir $z$ köşesi yalnızca $x$ ve $y$'nin ortak komşusudur ve onların hiç ortak komşusu yoktu. $G_i$'nin bir $u$ köşesi ile $z$'nin en çok bir ortak komşusu vardır, çünkü $u$ hem $x$'e hem $y$'ye komşu değildir. İki yeni köşenin çiftleri farklıdır, bu yüzden en çok bir komşu paylaşırlar. $G_i$'nin her çiftinin $G_{i + 1}$ içinde bir ortak komşusu vardır. $G$'nin bir çifti bir $G_i$ içindedir, yani $G$ içinde tek bir ortak komşusu vardır. Çizge sonsuzdur: $C_5$'in beş ayrıtı beş yeni köşe verir ve ayrıtları ayrık olan ikisinin ortak komşusu yoktur, bu yüzden her adım köşe ekler. Bir yel değirmeni çizgesinde 5-döngü yoktur, çünkü merkezden geçen bir döngü tek bir kanatta kalır. Yani $G$ bir yel değirmeni çizgesi değildir.
:::

::: solution exr:srg-hs-girth
`examples/D3/srg` içindeki testler çizgeyi kurar ve parametreleri ile çevreyi kontrol eder. En küçük özdeğer $-3$'tür, bu yüzden oran sınırı $\alpha \le 50 \cdot 3/(7 + 3) = 15$ verir.
:::

::: solution exr:srg-hs-paper
Çap 3 ve çevre 7 için $A$, @eq:srg-matrix eşitliğindeki gibi 3. dereceden bir $F$ polinomuyla $F(A) = J$ denklemini sağlar. $k$ dışındaki özdeğerler üçüncü dereceden bir polinomun kökleridir ve katlılıklar tam sayı olmalıdır. Hoffman ve Singleton bunun her $k \ge 3$ için sağlanmadığını gösterir, yani $k = 2$ ve çizge $C_7$'dir. Yöntem, @thm:srg-hoffman-singleton ispatındaki yöntemin bir özdeğer fazlasıyla uygulanmasıdır.
:::

::: solution exr:srg-bose-paper
Bose'un kullandığı iki sınıflı ilişki şemaları gösteriminde parametreler, bizim $(n, k, a, c)$ parametrelerimiz olan $(n, n_1, p^1_{11}, p^2_{11})$'dir. Bağıntı $n_2 = n - n_1 - 1$ ile $n_1(n_1 - p^1_{11} - 1) = n_2 p^2_{11}$ olur ve @eq:srg-relation ile aynıdır. Bir $(r, k, t)$ kısmi geometrisinde doğruların $k$ noktası vardır, her noktadan $r$ doğru geçer ve bir doğrunun, üzerinde olmayan verilen bir noktayla doğrudaş olan $t$ noktası vardır. Ortak bir doğru üzerinde olduklarında komşu sayılan noktaları, derecesi $r(k - 1)$ olan, $a = (k - 2) + (r - 1)(t - 1)$ ve $c = rt$ olan güçlü düzenli bir çizge oluşturur.
:::

::: solution exr:srg-huneke-paper
1. $p$ modülünde $A^2 \equiv J$. Ayrıca $J^2 = nJ$ ve $n = k(k - 1) + 1 \equiv 1$, yani $j \ge 1$ için $J^j \equiv J$ ve $AJ = kJ \equiv J$. $p = 2$ için $A^2 \equiv J$ hemen görülür. Tek sayı olan $p$ için $A^p = A(A^2)^{(p - 1)/2} \equiv AJ \equiv J$. Sonra $\operatorname{tr} A^p \equiv \operatorname{tr} J = n \equiv 1$.
2. @thm:walks gereğince $\operatorname{tr} A^p$, $v_0 v_1 \cdots v_{p - 1} v_0$ kapalı yürüyüşlerinin sayısıdır. Başlangıç noktasını döndürmek $p$ yürüyüş verir. İki döndürme eşit olsaydı, $p$ asal olduğundan $p$ döndürmenin hepsi eşit olurdu ve bütün $v_i$ eşit olurdu. İlmek yoktur, bu yüzden bu yanlıştır. Yürüyüşler $p$ elemanlı sınıflara ayrılır ve $\operatorname{tr} A^p \equiv 0$.
3. Madde 1 ve madde 2 birlikte $0 \equiv 1 \pmod p$ verir. Yani hiçbir asal $k - 1$'i bölmez ve $k = 2$ olur, bu $k \ge 3$ ile çelişir. İspatın geri kalanı @thm:srg-friendship ispatındaki gibidir.
:::

::: solution exr:srg-ers-paper
$u$'dan $v$'ye uzunluğu 2 olan bir yol bir ortak komşudan geçer. İki ortak komşusu olan iki köşe bir 4-döngü üzerindedir ve bir 4-döngünün iki karşılıklı köşesinin iki ortak komşusu vardır. Yani iki koşul birlikte tam olarak şunu söyler: herhangi iki köşenin tek bir ortak komşusu vardır. Tek bir ortak köşesi olan üçgenler bir yel değirmeni çizgesi oluşturur.
:::
