---
title: Entropi sınırları
source: content/P5-information-theory/05-source-coding/04-srcd-bounds.md
source_hash: "81ce6d61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, dağılımı $p$ olan rastgele bir harf olsun. Uzunlukları $\ell_x$ olan bir kodun ortalama uzunluğu şudur:
$$ L = \mathbb{E}[\ell_X] = \sum_x p(x) \, \ell_x . $$
Kraft koşulu altında en küçük $L$'yi arıyoruz. @ex:entr-no-fewer içinde bir soru yöntemi, iki basamaklı bir koddu. Aynı ispat bütün kodlar için işe yarar.

::: theorem thm:srcd-entropy-bound (Ortalama uzunluğun sınırları) {lean="none: not in Mathlib"}
$X$'in sonlu ya da sayılabilir bir $\mathcal{X}$ alfabesi üzerindeki dağılımı $p$ olsun ve kodların $D$ basamağı olsun.

1. $\mathcal{X}$ için tek türlü çözülebilen her kodda $L \ge H_D(X)$'tir. $H(X) < \infty$ ise eşitlik, ancak ve ancak bütün $x \in \mathcal{X}$ için $p(x) = D^{-\ell_x}$ ise geçerlidir.
2. En az iki harfin olasılığı pozitif ve $H(X) < \infty$ olsun. O zaman olasılığı pozitif olan harfler için $L < H_D(X) + 1$ olan bir önek kodu vardır.
3. Yalnızca bir harfin olasılığı pozitifse $H_D(X) = 0$'dır ve en küçük $L$, 1'dir.
:::

::: proof
*Madde 1.* $q(x) = D^{-\ell_x}$ olsun. @thm:srcd-mcmillan gereğince $\sum_x q(x) \le 1$'dir. Gibbs eşitsizliği (@lem:entr-gibbs) şunu verir:
$$ H(X) \le \sum_x p(x) \log \frac1{q(x)} = \sum_x p(x) \, \ell_x \log D = L \log D . $$
$\log D$'ye bölün. $H(X) = \infty$ için bu, $L = \infty$ der. $H(X) < \infty$ için eşitlik, ancak ve ancak alfabenin tamamında $q = p$ ise geçerlidir.

*Madde 2.* Şimdi olasılığı pozitif olan her harf için $0 < p(x) < 1$'dir. Şunu alın:
$$ \ell_x = \Big\lceil \log_D \frac1{p(x)} \Big\rceil \ge 1 . $$ {#eq:srcd-shannon}
O zaman $D^{-\ell_x} \le p(x)$'tir, bu yüzden Kraft toplamı en çok 1'dir. @thm:srcd-kraft gereğince uzunlukları bunlar olan bir önek kodu vardır. $\ell_x < \log_D \frac1{p(x)} + 1$'dir ve $p$ üzerinden ortalama $L < H_D(X) + 1$ verir.

*Madde 3.* Entropi $1 \cdot \log 1 = 0$'dır. Bir kod kelimesi boş değildir, bu yüzden $L \ge 1$'dir ve tek basamaklı bir kelime için $L = 1$ olur.
:::

Uzunlukları @eq:srcd-shannon ile verilen koda, $p$ dağılımının **Shannon kodu** (Shannon code) denir. Bir harf, $\log_D(1/p(x))$ şaşkınlığının istediği sayının yukarı yuvarlanmışı kadar basamak alır. Kaybın tamamı yuvarlamadan gelir.

Madde 1'de olasılığı 0 olan bir harf de sayılır. Kod kelimesinin ortalamaya hiçbir maliyeti yoktur, ama Kraft toplamının bir parçasını alır. Demek ki böyle bir harfi olan bir kodda eşitlik hiçbir zaman geçerli değildir. $D = 2$ için eşitlik, $\frac12, \frac14, \frac18, \frac18$ gibi olasılıklar gerektirir.

::: example ex:srcd-ten (On harf)
On harfin olasılıkları 0.24, 0.18, 0.14, 0.11, 0.09, 0.08, 0.06, 0.05, 0.03 ve 0.02'dir. Entropi 3.015'tir. Shannon kodunun uzunlukları 3, 3, 3, 4, 4, 4, 5, 5, 6, 6, ortalaması 3.65'tir. Kraft toplamı $\frac{21}{32}$'dir, bu yüzden birçok kelime boşta kalır. Sonraki kısımdaki bir en iyi kodun ortalaması 3.05'tir. @fig:srcd-lengths uzunlukları karşılaştırıyor.
:::

::: figure fig:srcd-lengths {fig=p5-srcd-lengths width=1.0}
On harf için Shannon kodunun (sütunlar) ve Huffman kodunun (noktalar) uzunlukları. Çizgi $\log(1/p(x))$'i gösterir. Shannon kodu hiçbir zaman çizginin altına inmez. Huffman kodu on harfin yedisinde iner ve ortalaması daha küçüktür: 3.65'e karşı 3.05.
:::

## Yanlış bir dağılımın maliyeti

Bir kod bir $q$ dağılımı için yapılmıştır, ama harflerin dağılımı $p$'dir. Bölüm 2'deki ıraksama, bir bit farkıyla, harf başına bedeldir.

::: proposition prop:srcd-wrong-law (Yanlış bir dağılım için kod) {lean="none: not in Mathlib"}
$\mathcal{X}$ sonlu, $p$ ve $q$, $\mathcal{X}$ üzerinde dağılımlar olsun ve bütün $x$'ler için $0 < q(x) < 1$ olsun. $\ell_x = \lceil \log(1/q(x)) \rceil$ uzunlukları iki basamaklı bir önek koduna aittir. $X$'in dağılımı $p$ ise ortalama uzunluk şunu sağlar:
$$ H(X) + D(p \,\Vert\, q) \le L < H(X) + D(p \,\Vert\, q) + 1 . $$
:::

::: proof
$q(x) < 1$ olduğundan her $\ell_x$ en az 1'dir. $2^{-\ell_x} \le q(x)$ olduğundan Kraft toplamı en çok 1'dir ve kod vardır. $\log \frac1{q(x)} \le \ell_x < \log \frac1{q(x)} + 1$ eşitsizliğinde $p$ üzerinden ortalama alın. @eq:mutu-cross gereğince $\log(1/q(X))$'in beklenen değeri $H(X) + D(p \,\Vert\, q)$'dur.
:::

Örneğin @ex:srcd-ten içindeki on harf gerçekte eşit olasılıklı olsun. Entropileri $\log 10 = 3.322$'dir. Yanlış dağılımın Shannon koduyla ortalama uzunluk $\frac1{10}(3 + 3 + 3 + 4 + 4 + 4 + 5 + 5 + 6 + 6) = 4.3$'tür. Düzgün dağılımın örnekteki dağılıma göre ıraksaması 0.354'tür, bu yüzden sınırlar 3.676 ve 4.676'dır.

## Harf blokları

Entropi küçükse harf başına bir bit yüksek bir bedeldir. $n$ harflik bloklar için bir kod, yuvarlamanın bedelini blok başına bir kez öder.

::: corollary cor:srcd-blocks (Bloklar için kodlar) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ sonlu alfabeli ve entropi oranı $\overline H$ olan durağan bir kaynak olsun. $L_n$, $X^n$ kelimeleri için iki basamaklı, tek türlü çözülebilen bir kodun en küçük ortalama uzunluğu olsun. O zaman
$$ H(X^n) \le L_n \le H(X^n) + 1 , $$
ve $\frac1n L_n \to \overline H$ olur. Bloklar için hiçbir kodun harf başına maliyeti $\overline H$'den az değildir.
:::

::: proof
$X^n$ kelimesi, olasılığı pozitif olan kelimelerden oluşan sonlu alfabeden rastgele bir harftir. Alt sınır, @thm:srcd-entropy-bound teoreminin 1. maddesidir. İki kelimenin olasılığı pozitifse 2. madde $L_n < H(X^n) + 1$ verir. Böyle yalnızca bir kelime varsa 3. madde gereğince $L_n = 1 = H(X^n) + 1$'dir. $n$'ye bölün. @thm:aepr-rate-exists teoreminin 2. maddesi gereğince $\frac1n H(X^n)$, $\overline H$'ye yakınsar ve en az $\overline H$'dir.
:::

Olasılığı 0 olan kelimelerin kod kelimesine ihtiyacı yoktur, çünkü hiçbir zaman gelmezler. Aynı dağılımlı bağımsız harfler için $\overline H = H(X_1)$'dir ve $\frac1n L_n$, $H(X_1)$ ile $H(X_1) + \frac1n$ arasındadır.

::: example ex:srcd-blocks (Olasılığı 0.1 olan bir madenî para)
Bir atışın entropisi $h(0.1) = 0.469$'dur. Tek tek atışlar için bir kod her biri için bir bit gerektirir, çünkü bir kod kelimesi boş değildir. Çiftler için 00, 01, 10, 11'e 1, 2, 3, 3 uzunluklarını verin. Ortalama $0.81 + 0.18 + 0.27 + 0.03 = 1.29$'dur, yani atış başına 0.645'tir. 3, 4 ve 8 atışlık bloklar için en iyi kodlar atış başına 0.533, 0.493 ve 0.476 bit gerektirir. @fig:srcd-blocks ilk on değeri gösteriyor. Maliyet her adımda düşmez: $n = 6$ için 0.470, $n = 7$ için olan 0.474'ten küçüktür.
:::

::: figure fig:srcd-blocks {fig=p5-srcd-blocks width=0.9}
Olasılığı 0.1 olan bir madenî paranın $n$ atışlık blokları için atış başına en küçük maliyet. Kesikli çizgi: 0.469 entropisi. İnce eğri: sonucun $0.469 + \frac1n$ üst sınırı.
:::

Zorluk, bütün blokların listesidir. $n = 100$ için $2^{100}$ kelime vardır ve hiçbir makine bunların kodunu tutamaz. @sec:srcd-arithmetic, bir bloğun kod kelimesini bu liste olmadan bulur.

## Tek tek metinler

Entropi sınırı ortalamalar hakkındadır. Bir kod çoğu metin için iyi olup bunun bedelini birkaç uzun kelimeyle ödeyebilir mi? Sonraki teorem hayır der. $\log(1/p(x))$ sayısı, her bir harf ya da metin için neredeyse bir alt sınırdır.

::: theorem thm:srcd-competitive (Tek tek kelimelerin uzunlukları) {lean="none: not in Mathlib"}
1. $X$'in sonlu ya da sayılabilir bir alfabe üzerindeki dağılımı $p$ olsun ve $\ell_x$, iki basamaklı, tek türlü çözülebilen bir kodun uzunlukları olsun. Her gerçek $c > 0$ için
$$ \mathbb{P}\Big( \ell_X \le \log \frac1{p(X)} - c \Big) \le 2^{-c} . $$
2. $X_1, X_2, \ldots$ sonlu bir alfabeden rastgele harfler olsun ve her $n$ için $n$ uzunluğundaki kelimelerin tek türlü çözülebilen bir kodu $X^n$'ye $\ell^{(n)}(X^n)$ uzunluğunu versin. 1 olasılıkla, sonlu sayıda $n$ dışında bütün $n$'ler için
$$ \ell^{(n)}(X^n) > \log \frac1{p(X^n)} - 2 \log n . $$
:::

::: proof
*Madde 1.* $A$, $p(x) > 0$ ve $\ell_x \le \log \frac1{p(x)} - c$ olan bütün $x$'lerin kümesi olsun. $x \in A$ için $p(x) \le 2^{-c} \, 2^{-\ell_x}$'tir. $p(x) = 0$ olan harfler 0 olasılıkla gelir. Demek ki olasılık için
$$ \sum_{x \in A} p(x) \le 2^{-c} \sum_{x \in A} 2^{-\ell_x} \le 2^{-c} , $$
eşitsizlikleri @thm:srcd-mcmillan gereğince geçerlidir.

*Madde 2.* $n \ge 2$ olsun ve $B_n$, eşitsizliğin yanlış olması olayı olsun. $X^n$ harfi ve $c = 2 \log n$ için madde 1, $\mathbb{P}(B_n) \le n^{-2}$ verir. Bu sayıların toplamı sonludur. @thm:borel-cantelli-first gereğince, 1 olasılıkla yalnızca sonlu sayıda $B_n$ gerçekleşir.
:::

Madde 2 kaynak için hiçbir koşul gerektirmez. Dağılımı $p$ olan bağımsız harfler için 1 olasılıkla $\frac1n \log \frac1{p(X^n)} \to H(p)$ olur (@thm:aepr-iid). Demek ki her kod dizisi için 1 olasılıkla $\liminf_{n \to \infty} \frac1n \ell^{(n)}(X^n) \ge H(p)$ olur. Harf başına bit sayısı limitte $H(p)$'nin altına düşmez. $X^n$'nin Shannon kodu bu değere ulaşır, çünkü uzunluğu $\log \frac1{p(X^n)}$'yi bir bitten daha az aşar.

Madde 1, Shannon kodunu başka herhangi bir kodla da karşılaştırır. Öteki kod $k$ bit ya da daha fazla kısa olsun. Shannon kodunun $\log(1/p(x)) + 1$'den az biti vardır, bu yüzden bu, en çok $2^{1-k}$ olasılıkla gerçekleşir. 10 bitlik bir kazancın olasılığı 0.002'nin altındadır.

::: check chk:srcd-bounds
1. Bir harfin olasılığı $2^{-0.1}$'dir. Shannon kodu ona kaç bit verir ve harfin $L - H$ kaybındaki payı ne kadardır?
2. Uzunluğu 2 olan dört kelimeli kod, dört harf üzerindeki hangi dağılımlar için $L = H$ sağlar?
3. Bir arkadaşınız, programının 1000 bitlik her dosyayı en az bir bit kısalttığını söylüyor. Kraft eşitsizliği ne der?
:::
