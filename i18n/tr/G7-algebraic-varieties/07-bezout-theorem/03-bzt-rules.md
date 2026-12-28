---
title: "Yedi kural"
source: content/G7-algebraic-varieties/07-bezout-theorem/03-bzt-rules.md
source_hash: "b7ab1bca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kurallar

Tek terimlilerden oluşan bir taban bulmak için biraz şans gerekir. Sonraki teorem şansın yerine kurallar koyar: bunlar her kesişim sayısını iki denklemin katsayılarından hesaplar.

::: theorem thm:bzt-rules (Kesişim sayısının kuralları) {lean="none: this library has only rules 4 and 7, not the other rules and the uniqueness"}
$f$, $g$, $h$, $k[x, y]$ içinde sıfırdan farklı polinomlar ve $p \in \mathbb{A}^2$ olsun.

1. $f$ ve $g$'nin $p$'de sıfır olan ortak bir çarpanı varsa $i_p(f, g) = \infty$'dur. Değilse $i_p(f, g)$, $\ge 0$ olan bir tam sayıdır.
2. Ancak ve ancak $f(p) \ne 0$ ya da $g(p) \ne 0$ ise $i_p(f, g) = 0$ olur.
3. $T$, $\mathbb{A}^2$'nin bir afin koordinat değişikliğiyse $i_p(f \circ T, g \circ T) = i_{T(p)}(f, g)$'dir.
4. $i_p(f, g) = i_p(g, f)$.
5. $i_{(0, 0)}(x, y) = 1$.
6. $i_p(f, gh) = i_p(f, g) + i_p(f, h)$; burada $\infty$ içeren bir toplam $\infty$'dur.
7. $g + af \ne 0$ olan her $a \in k[x, y]$ için $i_p(f, g + af) = i_p(f, g)$.

Bütün $p$, $f$, $g$'lere, yedi kural geçerli olacak biçimde bir sayı ya da $\infty$ atamanın yalnızca bir yolu vardır.
:::

::: proof
Önce kuralları kontrol eder, sonra onlarla hesap yaparız.

*Kurallar geçerlidir.* 1. ve 2. kurallar @prop:bzt-finite önermesidir. 3. kural geçerlidir, çünkü $T$ yerel halkaların bir izomorfizmasını verir. 4. ve 7. kurallarda iki taraftaki idealler eşittir. 5. kuralda bölüm halkası $\mathcal{O}/(x, y) = k$'dir.

*Kural 6.* $p$'deki yerel halka için $\mathcal{O}$ yazın. İndirgenemez bir polinom ancak ve ancak $g$'yi ya da $h$'yi bölüyorsa $gh$'yi böler. Demek ki kural 1 gereğince sol taraf ancak ve ancak sağ taraf sonsuzsa sonsuzdur. Şimdi $f$ ve $gh$'nin $p$'de sıfır olan ortak bir çarpanı olmasın. Şu dizinin tam olduğunu gösteririz:
$$ 0 \longrightarrow \mathcal{O}/(f, h) \xrightarrow{\ g\ } \mathcal{O}/(f, gh) \longrightarrow \mathcal{O}/(f, g) \longrightarrow 0 $$ {#eq:bzt-additive}
O zaman boyutlar toplanır. İkinci dönüşüm örtendir ve çekirdeğini $g$'nin sınıfı üretir; bu da birinci dönüşümün görüntüsüdür. Birinci dönüşümün birebir olduğunu göstermeliyiz. $u, a, b \in \mathcal{O}$ ile $gu = af + bgh$ olsun. $\mathcal{O}$'nun bir tersinir elemanı olan ortak bir paydayla çarptıktan sonra bunlar polinomdur. $c$, $f$ ve $g$'nin bir en büyük ortak böleni, $f = cf_1$ ve $g = cg_1$ olsun. O zaman $g_1(u - bh) = af_1$'dir, dolayısıyla $f_1$, $u - bh$'yi böler. Bu nedenle $u \in (f_1, h)\mathcal{O}$'dur. Burada $c(p) \ne 0$'dır, dolayısıyla $c$ bir tersinir elemandır ve $(f_1, h)\mathcal{O} = (f, h)\mathcal{O}$'dur.

*Kurallar sayıyı verir.* Kuralların $i_p(f, g)$'yi tanım olmadan belirlediğini gösteririz. $f$ ve $g$'nin $p$'den geçen ortak bir çarpanı varsa bu, kural 1'dir. Değilse $n = i_p(f, g)$ sayısı sonludur ve $n$ üzerinde tümevarım kullanırız. Kural 3 gereğince $p$ orijin olsun. $n = 0$ ise kural 2 karar verir. $n \ge 1$ olsun. O zaman $f$ ve $g$ orijinde sıfırdır.

*Adım 1.* $f(x, 0)$ ve $g(x, 0)$'ın ikisinin de sıfırdan farklı ve derecelerinin $r$ ve $s$ olduğunu varsayın. Kural 4 gereğince $r \le s$ olsun. $c \in k$ ile, $f(x, 0)$ ve $g(x, 0)$'ın baş terimleri birbirini götürecek biçimde, $g$'den bir $cx^{s - r}f$ katını çıkarın. $f$, $g$'yi bölmediğinden yeni polinom $0$ değildir. Kural 7 gereğince sayı aynıdır. Derecelerin toplamı azalır ya da yeni polinomun $y = 0$'a kısıtlaması $0$'dır. Demek ki sonlu sayıda adımdan sonra bir kısıtlama $0$'dır.

*Adım 2.* Kural 4 gereğince $f(x, 0) = 0$ olsun, yani $f = yf_1$. $y$ ortak bir çarpan olmadığından $g(x, 0) \ne 0$'dır. 4. ve 6. kurallar gereğince
$$ i_p(f, g) = i_p(y, g) + i_p(f_1, g) . $$
$q(0) \ne 0$ ile $g(x, 0) = x^mq(x)$ olsun. $g$ orijinde sıfır olduğundan burada $m \ge 1$'dir. $g - g(x, 0)$ farkı $y$'nin bir katıdır. Demek ki 7, 6, 4, 5 ve 2 numaralı kurallar gereğince
$$ i_p(y, g) = i_p(y, x^mq) = m\,i_p(y, x) + i_p(y, q) = m . $$
$i_p(f_1, g) = n - m$ sayısı $n$'den küçüktür ve tümevarım gereğince kurallar onu belirler.
:::

İspat bir algoritmadır ve @sec:bzt-computing onu bir programa dönüştürür. @ex:bzt-cusp-node örneğinde kural 7, $i_0(f, x^2)$'yi ve kural 6, $2\,i_0(y^2 - x^3, x) = 2\,i_0(y^2, x) = 4$'ü verir. @fig:bzt-stairs içinde sağdaki merdiven için şunu elde ederiz:
$$ i_0(y^2 - x^3, x^2y) = 4 + i_0(x^3, y) = 4 + 3 = 7 . $$

## Pürüzsüz noktalar ve katlılıklar

$F$'nin pürüzsüz bir noktasında sayı, bildiğimiz bir mertebedir.

::: proposition prop:bzt-order (Pürüzsüz bir noktadaki sayı) {lean="none: Mathlib has no local ring of a plane curve at a smooth point as a discrete valuation ring, so the comparison of i_p(F, G) with the order of G has no statement there"}
$F$ ve $G$ sıfırdan farklı formlar, $p$, $F$ eğrisinin pürüzsüz bir noktası ve $F_1$, $F$'nin $p$'den geçen bileşeni olsun.

1. $F_1$, $G$'yi bölmüyorsa $i_p(F, G) = \operatorname{ord}_p(G)$, yani $G$ formunun $V(F_1)$ üzerinde $p$'deki mertebesidir.
2. $F_1$, $G$'yi bölüyorsa $i_p(F, G) = \infty$'dur.
:::

$F$ eğrisinin $p$'yi içermeyen başka bileşenleri, katlı bileşenleri de, olabilir. $F$'nin katlı çarpanı yoksa 1'deki mertebe, @def:pcrv-order tanımındaki, $V(F)$ üzerinde $p$'deki mertebedir.

::: proof
Madde 2, @prop:bzt-finite önermesinin içindedir. Madde 1 için bir afin parçaya geçin ve $f_1$ ve $g$, $F_1$ ve $G$'nin denklemleri olsun. $F$'nin öteki indirgenemez çarpanları $p$'de sıfır olmaz ve $F_1$ katlı değildir (@prop:pcrv-simple). Demek ki $(F, G)_p = (f_1, g)\mathcal{O}_p$'dir. $V = \mathcal{O}_p/(f_1)$ halkası, $V(F_1)$'in $p$'deki yerel halkasıdır (@prop:pcrv-local-ring) ve bir ayrık değerleme halkasıdır (@thm:pcrv-dvr). $t$ bir yerel üreteç ve $n = \operatorname{ord}_p(G)$ olsun. O zaman bir $u$ tersinir elemanıyla $g = ut^n$'dir. Demek ki $\mathcal{O}_p/(f_1, g) = V/(t^n)$'dir. Her $t^iV/t^{i + 1}V$, $k$ kalan sınıfı cismine izomorf olduğundan bunun boyutu $n$'dir.
:::

$p$ iki eğri üzerinde de tekilse katlılıklar bir alt sınır verir.

::: proposition prop:bzt-multiplicities (Katlılıklar ve kesişim sayısı) {lean="none: Mathlib has no multiplicities of plane curves together with intersection numbers in the local ring, so this inequality and its case of equality have no statement there"}
$F$ ve $G$ sıfırdan farklı formlar ve $p \in \mathbb{P}^2$ olsun. O zaman
$$ i_p(F, G) \ge m_p(F)\,m_p(G) . $$
Eşitlik ancak ve ancak $F$ ve $G$'nin $p$'de ortak teğet doğrusu yoksa geçerlidir.
:::

Katlı çarpanlara izin verilir ve $p$ iki eğrinin birden üzerinde değilse iki taraf da $0$'dır. @exr:bzt-multiplicities ispatı adım adım yaptırır. $\mathcal{O}_p/(F, G)_p$'yi, derecesi $m_p(F) + m_p(G)$'den küçük olan polinomlarla karşılaştırır. Özel olarak $i_p(F, G) = 1$, $p$'nin iki eğri üzerinde de pürüzsüz olması ve orada iki farklı teğet doğrunun bulunması demektir.

::: example ex:bzt-fourteen (Üç katlı bir nokta ve katlılığı dört olan bir nokta)
$\operatorname{char} k \ne 2, 5$ olsun ve orijinde şunları alın:
$$ f = (x^2 + y^2)^2 + 3x^2y - y^3 , \qquad g = (x^2 + y^2)^3 - 4x^2y^2 . $$
Katlılıklar $3$ ve $4$'tür ve $y = 0$ ikisinin de bir teğetidir. Demek ki sayı $12$'den büyüktür. Kural 7, $g - (x^2 + y^2)f = yh$ verir; burada
$$ h = y^4 - 2x^2y^2 - 3x^4 - 4x^2y , \qquad h + 3f = yq , \quad q = 5x^2 - 3y^2 + 4x^2y + 4y^3 . $$
$f(x, 0) = x^4$ olduğundan $i_0(f, y) = 4$'tür. Demek ki
$$ i_0(f, g) = i_0(f, y) + i_0(f, y) + i_0(f, q) = 4 + 4 + i_0(f, q) . $$
$f$ ve $q$'nun en düşük dereceli kısımları $y(3x^2 - y^2)$ ve $5x^2 - 3y^2$'dir. Bunların $\mathbb{P}^1$'de ortak sıfırı yoktur: $y = 0$ için ikincisi $5x^2$'dir, $y^2 = 3x^2$ için $-4x^2$'dir. Demek ki $i_0(f, q) = 3 \cdot 2 = 6$ ve $i_0(f, g) = 14$'tür. Fulton bu örneği kitabının Bölüm 3'ünde hesaplar [@fulton1969].
:::

::: check chk:bzt-rules
1. $i_0(y^2 - x^3, y - x)$'i kurallarla hesaplayın ve @prop:bzt-multiplicities ile karşılaştırın.
2. $f = x + y^2$ ve $g = y + x^3$ için $i_0(f, g) = 1$ olduğunu kurallarla gösterin.
3. $p$, $F$'nin ve $G$'nin pürüzsüz bir noktası olsun. Ne zaman $i_p(F, G) \ge 2$'dir?
4. $(x^2, xy, y^2)$ ideali orijinde boyutu $3$ olan bir bölüm halkası verir. Bu neden $m_0(f) = m_0(g) = 2$ olan iki $f$ ve $g$ eğrisinin kesişim sayısı değildir?
:::
