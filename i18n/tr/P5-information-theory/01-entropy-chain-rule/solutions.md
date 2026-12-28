---
title: Çözümler
source: content/P5-information-theory/01-entropy-chain-rule/solutions.md
source_hash: "1212e49b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:entr-opening
1. Olasılıkları $\frac12$, $\frac14$ ve $\frac18$ olan atları bu sırayla sorun. Soru sayıları 1, 2, 3 ve 3'tür ve ortalama $\frac12 + \frac24 + \frac38 + \frac38 = 1.75$ olur. Toplamın terimleri aynıdır, bu yüzden o da 1.75'tir.

2. Her kazanan için kesin olarak 3 soru gerekir, yani ortalama da 3'tür. İlk cevabı $\frac{15}{16}$ olasılıkla “evet”tir. Bu cevabı tahmin etmek kolaydır, bu yüzden soru az şey söyler.

3. Cevap $\frac{15}{16}$ olasılıkla “hayır”dır. Geriye neredeyse her zaman 1 ile 4 arasındaki dört at kalır.
:::

::: answer chk:entr-variables
1. İlk satırı 0.5'e bölün: 1, 2 ve 3'ün olasılıkları 0.6, 0.2 ve 0.2'dir.

2. Yalnız bir dağılım vardır, $x_0$ harfinin olasılığı 1'dir. Değişken her başka $Y$ değişkeninden bağımsızdır, çünkü $\mathbb{P}(X = x_0, Y = y) = \mathbb{P}(Y = y)$.

3. $p(x^n) = 0$ ise kelimenin bir $x^{i-1}$ başlangıcının olasılığı 0 olabilir. O zaman $p(x_i \mid x^{i-1})$ tanımlı değildir.
:::

::: answer chk:entr-entropy
1. $\frac12 \cdot 1 + \frac14 \cdot 2 + \frac18 \cdot 3 + \frac18 \cdot 3 = 1.75$ bit.

2. Sol taraf $\log 2 = 1$'dir. Sağ taraf $\frac12 \log 4 + \frac12 \log 4 = 2$'dir. Desteğin dışındaki iki harf toplamlara girmez, ama $q$'nun toplamının yarısını alır.

3. Değerlerden birinin olasılığı 1'dir.

4. Evet. Hilesiz bir atışın entropisi 1 bittir. Bir değişkenin bin değeri olsun. Bunlardan birinin olasılığı 0.999, diğer her değerin olasılığı $0.001/999$ olsun. Entropi $0.999 \log \frac1{0.999} + 0.001 \log 999000 = 0.0014 + 0.0199 = 0.021$ olur.
:::

::: answer chk:entr-chain-rule
1. $Y$, $X$'in bir fonksiyonudur, bu yüzden $H(Y \mid X) = 0$ ve $H(X, Y) = H(X) = \log 6 = 2.585$ olur. $H(Y) = 1$ olduğundan madde 1, $H(X \mid Y) = 1.585 = \log 3$ verir: $Y$ verildiğinde üç sonuç eşit olasılıklıdır.

2. Evet, madde 1 gereğince, çünkü $H(Y \mid X)$ entropilerin bir ortalamasıdır ve bu yüzden en az 0'dır.

3. O zaman her $i$ için $X_i$, $X_1$'in bir fonksiyonudur ve her $n \ge 1$ için $H(X^n) = 1$ olur. Örnekteki formül bununla uyuşur, çünkü $h(1) = 0$.
:::

::: answer chk:entr-conditioning
1. Sol taraf $H(X \mid Y) = 0$, sağ taraf $H(X) = 1$'dir.

2. Hayır. O zaman $H(X \mid Y)$ ortalaması $H(X)$'ten büyük olurdu, bu da @thm:entr-conditioning ile çelişir.

3. Kare alma, destek üzerinde ancak ve ancak $-1$ ve $1$'den en az biri destekte değilse birebirdir. Yani koşul $p(-1) = 0$ veya $p(1) = 0$ olmasıdır.

4. Hayır. Bağımsız atışların entropisi $1 + 1 = 2$'dir (@cor:entr-subadditivity).
:::

::: answer chk:entr-axioms
1. Tek harfi ve diğer sekiz harfi iki grup olarak alın: $H = 1 + \frac12 \cdot 0 + \frac12 \log 8 = 2.5$.

2. Grupların dağılımı bir harf üzerindeki kesin dağılımdır, grubun içindeki dağılım da öyledir. Yani bu $F$ değeri için $F = F + 1 \cdot F$ olur ve $F = 0$ çıkar.

3. Süreklilik. $(1 - t, t)$ dağılımının değeri $0 < t < 1$ olan her $t$ için $\log 2 = 1$'dir, ama $t = 0$ için değer 0'dır. Gruplama kuralı da sağlanmaz: $(\frac12, \frac14, \frac14)$ için değer $\log 3$'tür, ama iki adım $1 + \frac12$ verir.
:::

::: answer chk:entr-concavity
1. Her iki dağılımın entropisi 0'dır, bu yüzden alt sınır 0, üst sınır $h(\frac14) = 0.811$ olur. Destekler ayrıktır, bu yüzden karışımın entropisi üst sınırdır.

2. $\lambda = \frac12$ ile karışım $(\frac12, \frac12)$ olur ve entropisi 1'dir. @thm:entr-concave gereğince $1 \ge \frac12 h(p) + \frac12 h(1 - p) = h(p)$.

3. İki harf olasılıklarını değiş tokuş eder ve entropi aynı kalır.
:::

::: answer chk:entr-coins
1. Kökün, ilk harfi taşıyan bir yaprağı ve ikinci bir düğümü vardır. Bu düğümün, ikinci harfi taşıyan bir yaprağı ve üçüncü bir düğümü vardır. Üçüncü düğümün yaprakları da son iki harftir. Ortalama derinlik $\frac12 + \frac24 + \frac38 + \frac38 = 1.75$'tir, bu da dağılımın entropisidir.

2. $\frac38$'ün basamakları $\frac24 + \frac38 = \frac78$, $\frac58$'in basamakları $\frac12 + \frac38 = \frac78$ verir. Ortalama 1.75 atıştır, entropi ise 0.954'tür.

3. Kesin eşitsizlik işaretli $p < 2^{-(m-1)}$ sınırı sonsuz yazılış için sağlanmazdı. $p = \frac12 = 0.0111\ldots$ için ilk 1 basamağı $m = 2$ yerindedir ve $p = 2^{-(m-1)}$ olur. Sonsuz yazılış daha büyük ağaçlar da verir: $(\frac12, \frac12)$ dağılımı için ortalama 1 değil 3 atış gerektirir.
:::

## Alıştırmalar

::: solution exr:entr-loaded-die
Tanımdan $H = \frac12 \log 2 + 5 \cdot \frac1{10} \log 10 = \frac12 + \frac12 \cdot 3.322 = 2.161$ bit bulunur.

Gruplama kuralıyla $\{6\}$ ve $\{1, 2, 3, 4, 5\}$ gruplarını alın. Her birinin toplamı $\frac12$'dir ve ikincisi beş harf üzerinde düzgündür. Yani $H = 1 + \frac12 \log 5 = 1 + 1.161 = 2.161$. $\log 6 = 2.585$ olduğundan kayıp 0.424 bittir.
:::

::: solution exr:entr-heads
İki atış için dağılım $(\frac14, \frac12, \frac14)$'dir ve $H(K) = \frac14 \cdot 2 + \frac12 \cdot 1 + \frac14 \cdot 2 = 1.5$ olur.

Üç atış için dağılım $(\frac18, \frac38, \frac38, \frac18)$'dir ve $H(K) = \frac28 \cdot 3 + \frac68 \log \frac83 = 0.75 + 0.75 \cdot 1.415 = 1.811$ olur.

Turaların sayısı, atışların kelimesinin bir fonksiyonudur ve bu fonksiyon birebir değildir: $HT$ ve $TH$ kelimelerinde tura sayısı aynıdır. Bu yüzden @prop:entr-functions gereğince $H(K)$, kelimenin 2 veya 3 olan entropisinden küçüktür.
:::

::: solution exr:entr-function-equality
Küp alma birebirdir, bu yüzden $H(X^3) = H(X) = \log 5 = 2.322$.

Kare 0, 1 ve 4 değerlerini $\frac15$, $\frac25$, $\frac25$ olasılıklarıyla alır. Yani $H(X^2) = \frac15 \log 5 + \frac45 \log \frac52 = 1.522$. @prop:entr-functions gereğince $H(X \mid X^2) = 2.322 - 1.522 = 0.8$. Tanım da aynısını verir: $\frac45$ olasılıkla kare 1 veya 4'tür ve o zaman işaret hilesiz bir bittir.

Eşitlik ancak ve ancak kare alma destek üzerinde birebir ise sağlanır. Yani $1$ ve $-1$'den en çok birinin, $2$ ve $-2$'den de en çok birinin olasılığı pozitiftir.
:::

::: solution exr:entr-sum-pair
$(x, y) \mapsto (x, x + y)$ dönüşümü birebirdir, çünkü $y = (x + y) - x$. Bu yüzden @prop:entr-functions gereğince $H(X, X + Y) = H(X, Y)$ olur ve bağımsızlıktan bu, $H(X) + H(Y)$'dir.

İki zar için $H(X, X + Y) = 2 \log 6 = 5.170$. Zincir kuralı $H(X \mid X + Y) = H(X, X + Y) - H(X + Y) = 5.170 - 3.274 = 1.896$ bit verir.
:::

::: solution exr:entr-submodular
Zincir kuralı gereğince $H(X, Y, Z) - H(Y, Z) = H(X \mid Y, Z)$ ve $H(X, Y) - H(Y) = H(X \mid Y)$ olur. Yani iddia $H(X \mid Y, Z) \le H(X \mid Y)$ eşitsizliğidir, bu da @thm:entr-conditioning içindeki madde 2'dir.

Eşitlik ancak ve ancak $p(y) > 0$ olan her $y$ için $X$ ve $Z$ değişkenleri, $Y = y$ verildiğindeki koşullu dağılım altında bağımsız ise sağlanır.
:::

::: solution exr:entr-twelve-coins
1. $X$ durum olsun; 24 değer üzerinde düzgündür. İki tartının $R_1$ ve $R_2$ sonuçlarının her biri üç değer alır, ikinci tartı ilk sonuca bağlı olsa da böyledir. Bu yüzden @thm:entr-bounds gereğince $H(R_1, R_2) \le \log 9$ olur. Sonuçlar $X$'i belirliyorsa $X$, $(R_1, R_2)$'nin bir fonksiyonudur ve $\log 24 = H(X) \le \log 9$ olur, bu ise yanlıştır.

2. İlk tartıdan sonra iki tartı kalır. Bunların en çok 9 sonuç ikilisi vardır, bu yüzden her sonuçtan sonra en çok 9 durum kalabilir. İlk tartının farklı büyüklükte grupları karşılaştırdığını ve ağırlık farkının gerçek bir paranın ağırlığından küçük olduğunu varsayalım. O zaman 24 durumun hepsinde daha çok para bulunan taraf aşağı iner. Yani geriye 24 durum kalır, bu da 9'dan fazladır. Demek ki her iki grubun büyüklüğü aynı $k$ sayısıdır. “Sol taraf daha ağır” sonucu $2k$ durum bırakır: solda ağır bir para veya sağda hafif bir para. “Eşit” sonucu, diğer paraların $2(12 - 2k)$ durumunu bırakır. Yani $2k \le 9$ ve $24 - 4k \le 9$ olur. Birincisi $k \le 4$, ikincisi $k \ge 3.75$ verir. Demek ki $k = 4$.

3. Paraları 1'den 12'ye kadar numaralandırın ve şunları karşılaştırın

- birinci: 1, 2, 3, 4 ile 5, 6, 7, 8;
- ikinci: 1, 9, 10, 11 ile 3, 4, 7, 8;
- üçüncü: 4, 7, 11, 12 ile 2, 6, 8, 9.

Sol taraf daha ağırsa $+$, sağ taraf daha ağırsa $-$, eşitse 0 yazın. 1'den 12'ye kadar paralar sırayla, birer birer ağır olursa üç sonuç şunlardır:
$$ {+}{+}0, \; {+}0{-}, \; {+}{-}0, \; {+}{-}{+}, \; {-}00, \; {-}0{-}, \; {-}{-}{+}, \; {-}{-}{-}, \; 0{+}{-}, \; 0{+}0, \; 0{+}{+}, \; 00{+} . $$
Hafif bir para için bütün işaretler tersine döner. 12 kelime ve bunların tersine çevrilmiş 12 kelimesi hep birbirinden farklıdır, bu yüzden sonuçlar parayı belirtir ve onun ağır mı hafif mi olduğunu söyler. Program bu listeyi kontrol eder. Entropi $\log 24 = 4.585$ bittir ve üç tartı en çok $3 \log 3 = 4.755$ verebilir. Yani israfa neredeyse hiç yer yoktur.
:::

::: solution exr:entr-given-mean
$a = \frac{\mu}{1 + \mu}$ olsun, yani $0 < a < 1$, ve $k = 0, 1, 2, \ldots$ için $q(k) = (1 - a) a^k$ olsun. Geometrik seri gereğince bu bir dağılımdır. @lem:entr-gibbs gereğince
$$ H(X) \le \sum_k p(k) \Big( \log \frac1{1 - a} + k \log \frac1a \Big) = \log \frac1{1 - a} + \mu \log \frac1a . $$
Burada $\frac1{1 - a} = 1 + \mu$ ve $\frac1a = \frac{1 + \mu}\mu$'dür. Yani sağ taraf, iddia edildiği gibi, $\log(1 + \mu) + \mu \log(1 + \mu) - \mu \log \mu$ olur. Bu sonludur, dolayısıyla $H(X)$ sonludur ve eşitlik ancak ve ancak $p = q$ ise sağlanır. $q$'nun ortalaması $\frac{a}{1 - a} = \mu$'dür, bu yüzden $q$ izin verilen dağılımlardan biridir.

$\mu = 1$ için sınır 2 bittir ve $q(k) = 2^{-k-1}$, hilesiz bir paranın ilk turasından önceki yazıların sayısının dağılımıdır.
:::

::: solution exr:entr-sum
$Y = y$ verildiğinde $X + Y$ değişkeni $X + y$'dir. Bağımsızlıktan, $Y = y$ verildiğinde $X$'in koşullu dağılımı $X$'in dağılımıdır ve $y$ eklemek yalnızca harflerin adlarını değiştirir. Bu yüzden $p(y) > 0$ olan her $y$ için $H(X + Y \mid Y = y) = H(X)$ ve $H(X + Y \mid Y) = H(X)$ olur. @thm:entr-conditioning gereğince $H(X + Y) \ge H(X + Y \mid Y) = H(X)$. $H(X + Y) \ge H(Y)$ elde etmek için $X$ ile $Y$'nin yerlerini değiştirin.

$X$, $\{0, 1\}$ kümesinden hilesiz bir seçim olsun ve $Y = -X$ olsun. O zaman $H(X) = H(Y) = 1$ olur, ama $X + Y = 0$ kesindir, bu yüzden $H(X + Y) = 0$.
:::

::: solution exr:entr-determined
1. $H(Y \mid X)$, negatif olmayan $p(x) H(Y \mid X = x)$ terimlerinin toplamıdır. Bu toplam ancak ve ancak $p(x) > 0$ olan her $x$ için $H(Y \mid X = x) = 0$ ise 0'dır. @thm:entr-bounds gereğince bu, $X = x$ verildiğinde $Y$'nin bir $f(x)$ değerinin koşullu olasılığının 1 olması demektir. Bu değerleri ve diğer $x$'lerde $f$ için herhangi bir değer alın. O zaman $\mathbb{P}(Y = f(X)) = \sum_x p(x) \cdot 1 = 1$ olur. Tersine, $\mathbb{P}(Y = f(X)) = 1$ ise $p(x) > 0$ olan her $x$ için $\mathbb{P}(Y = f(x) \mid X = x) = 1$ olur, çünkü aksi hâlde $\sum_x p(x) \, \mathbb{P}(Y = f(x) \mid X = x)$ toplamı 1'in altında kalırdı. Yani her koşullu dağılım bir kesin dağılımdır ve $H(Y \mid X) = 0$.

2. İkili, bir koşul altında da, en az ilk parçası kadar belirsizdir. Bu yüzden zincir kuralının madde 3'ü ve @thm:entr-conditioning içindeki madde 2 gereğince
$$ H(X \mid Z) \le H(X, Y \mid Z) = H(Y \mid Z) + H(X \mid Y, Z) \le H(Y \mid Z) + H(X \mid Y) . $$

3. O zaman $H(X \mid Z) = 0$. Sözle: her biri 1 olasılıkla olmak üzere $X$, $Y$'nin bir fonksiyonu ve $Y$, $Z$'nin bir fonksiyonu ise, $X$ de 1 olasılıkla $Z$'nin bir fonksiyonudur.
:::

::: solution exr:entr-transpositions
1. $\Pi_t$ sıralaması $t$ seçimin bir fonksiyonudur; bu seçimler bağımsızdır ve $\binom n2$ ikili üzerinde düzgündür. Bu yüzden @prop:entr-functions gereğince $H(\Pi_t) \le t \log \binom n2$ olur. Her yer değiştirme permütasyonun işaretini değiştirir. Yani $\Pi_t$, ilk sıralamaya göre çift ve tek permütasyonların iki sınıfından her zaman birindedir ve $n \ge 2$ için her sınıfın $n!/2$ elemanı vardır. @thm:entr-bounds gereğince $H(\Pi_t) \le \log(n!/2)$.

2. Burada $\binom{52}2 = 1326$ ve $\log 1326 = 10.373$, ayrıca $\log(52!/2) - 1 = 225.58 - 2 = 223.58$'dir. Madde 1 gereğince $t \cdot 10.373 > 223.58$ olması gerekir, bu yüzden $t > 21.55$ ve $t \ge 22$ olur. 21 adımdan sonra entropi en çok $21 \cdot 10.373 = 217.83$ bittir. Bu yalnızca bir alt sınırdır ve karıştırmanın düzgün dağılıma yaklaşması için çok daha fazla adım gerekir.

3. $J_i$, adım $i$'de seçilen yer olsun. $n (n - 1) \cdots 2 = n!$ tane $(J_1, \ldots, J_{n-1})$ listesi vardır ve hepsi eşit olasılıklıdır. Farklı iki liste farklı sıralamalar verir. Bunu görmek için listelerin ayrıldığı ilk $i$ adımını alın. Bu adımdan önce desteler aynıdır. Adımdan sonra $i$ yerinde farklı kartlar durur ve sonraki adımlar bu yere dokunmaz. Yani $n!$ sıralamanın her biri tek bir listeden gelir ve sıralama düzgündür. Seçimlerin entropisi $\sum_{i=1}^{n-1} \log(n - i + 1) = \log n!$'dir, bu da sıralamanın entropisiyle aynıdır. Hiçbir seçim israf edilmez.
:::

::: solution exr:entr-doubly-stochastic
1. $r = pM$ ve $\varphi(t) = t \log(1/t)$ olsun. @prop:entr-transfer içindeki madde 1 gereğince $-\varphi$, $[0, 1]$ üzerinde dışbükey bir fonksiyondur. $y$'yi sabit tutalım; $M(x, y)$ sayıları toplamı 1 olan ağırlıklardır, çünkü sütunların toplamı 1'dir. Bu yüzden sonlu toplamlar için Jensen eşitsizliği (@prop:jensen-finite) şunu verir:
$$ \varphi(r(y)) = \varphi\Big( \sum_x M(x, y) p(x) \Big) \ge \sum_x M(x, y) \varphi(p(x)) . $$
$y$ üzerinden toplayın. Satırların toplamı 1 olduğundan $H(r) \ge \sum_x \varphi(p(x)) = H(p)$ olur.

2. $p$, $x$ harfi üzerindeki kesin dağılım olsun. O zaman $pM$, $M(x, \cdot)$ satırıdır ve entropisi $H(p) = 0$'dır. Bu yüzden @thm:entr-bounds gereğince satırın bir elemanı 1, diğerleri 0'dır. Bu her satır için geçerlidir. Her sütunun toplamı 1'dir ve elemanları 0 veya 1'dir, bu yüzden her sütunda 1 olan tek bir eleman vardır.
:::

::: solution exr:entr-largest-atom
1. Destekteki her $x$ için $\log(1/p(x)) \ge \log(1/P)$ olur. Sol tarafın ortalaması $H(X)$'tir, bu yüzden $H(X) \ge \log(1/P)$. Eşitlik ancak ve ancak destekteki her $x$ için $p(x) = P$ ise, yani $X$ desteği üzerinde düzgün ise sağlanır.

2. Bir harfe $\frac12$ olasılığını verin ve diğer $\frac12$'i $2^m$ harf arasında eşit olarak paylaştırın. Gruplama kuralı $H(X) = 1 + \frac12 m$ verir ve $m \ge 1$ için $P = \frac12$'dir. $m \ge 2B$ alın. Tahmin, denemelerin yarısında doğrudur, ama $2^{-H(X)}$ istediğimiz kadar küçüktür.
:::

::: solution exr:entr-log-moment
1. $q(k) = \frac1{k(k + 1)} = \frac1k - \frac1{k + 1}$ olsun. Kısmi toplamlar $1 - \frac1{k + 1}$'dir, bu yüzden $q$, $\{1, 2, \ldots\}$ üzerinde bir dağılımdır. $k (k + 1) \le 2 k^2$ olduğundan $\log(1/q(k)) \le 1 + 2 \log k$ olur. @lem:entr-gibbs gereğince
$$ H(X) \le \sum_k p(k) \log \frac1{q(k)} \le 1 + 2 \sum_k p(k) \log k = 1 + 2 \, \mathbb{E}[\log X] . $$

2. @ex:entr-infinite içindeki, $k \ge 2$ için $p(k) = \frac{c}{k (\log k)^2}$ olan ve $H(X) = \infty$ sağlayan dağılımı alın. O zaman
$$ \mathbb{E}[(\log X)^s] = \sum_{k \ge 2} \frac{c}{k (\log k)^{2 - s}} . $$
Terimler azalır, bu yüzden @prop:ser-condensation gereğince seri, $\sum_j c \, j^{-(2 - s)}$ ile birlikte yakınsar. $2 - s > 1$ olduğundan $1 < r < 2 - s$ olan bir $r$ rasyonel sayısı vardır. Terimler en çok $c \, j^{-r}$'dir ve bu seri @prop:p-series gereğince yakınsar.

3. $p$ artmayan ise $1 \ge p(1) + \cdots + p(k) \ge k \, p(k)$ olur, bu yüzden $p(k) > 0$ olduğu her durumda $\log(1/p(k)) \ge \log k$'dir. Ortalamayı alın: $H(X) \ge \mathbb{E}[\log X]$.

Koşul olmadan bu sağlanmayabilir. $j = 1, 2, \ldots$ için $2^{-j}$ olasılıkla $X = 2^{2^j}$ olsun. O zaman $H(X) = \sum j \, 2^{-j} = 2$ olur, ama $\mathbb{E}[\log X] = \sum 2^{-j} \cdot 2^j = \infty$.
:::

::: solution exr:entr-two-letters
1. $(\frac12, \frac12, 0)$ listesini alın. İlk iki sayıyı birleştirince $F(1, 0) + 1 \cdot F(\frac12, \frac12)$ elde ederiz. Sıra önemli değildir, bu yüzden $\frac12$ ile 0'ı da birleştirebiliriz. Bu, $F(\frac12, \frac12) + \frac12 F(1, 0)$ verir. Yani $F(1, 0) = \frac12 F(1, 0)$ ve $F(1, 0) = 0$ olur.

En az 3 sayılı bir listede bir 0 bulunsun. Onu pozitif bir $p_1$ sayısıyla birleştirin: o zaman $F(p_1, 0, p_3, \ldots) = F(p_1, p_3, \ldots) + p_1 F(1, 0) = F(p_1, p_3, \ldots)$ olur. Yani iki sayı kaldığı sürece sıfırlar atılabilir ve $F(1, 0) = 0$, $F(1) = 0$ koymamıza izin verir.

Şimdi, toplamı $s > 0$ olan bir gruptaki harflerin $r$ sayısı üzerinde tümevarımla şunu gösterelim:
$$ F(p_1, \ldots, p_r, p_{r+1}, \ldots, p_m) = F(s, p_{r+1}, \ldots, p_m) + s \, F\Big( \frac{p_1}s, \ldots, \frac{p_r}s \Big) . $$
Burada $m > r$'dir. $r = 1$ durumu $F(1) = 0$ gereğince sağlanır, $r = 2$ ise $m \ge 3$ olduğunda varsayımın kendisidir. $r \ge 3$ olsun. Sayıları $u = p_1 + p_2 > 0$ olacak şekilde sıralayın. Varsayım ve ardından $r - 1$ harfli $u, p_3, \ldots, p_r$ grubu için tümevarım hipotezi şunu verir:
$$ F(p_1, \ldots, p_m) = F(s, p_{r+1}, \ldots, p_m) + s \, F\Big( \frac us, \frac{p_3}s, \ldots, \frac{p_r}s \Big) + u \, F\Big( \frac{p_1}u, \frac{p_2}u \Big) . $$
$(\frac{p_1}s, \ldots, \frac{p_r}s)$ listesi için varsayım, son iki terimin birlikte $s \, F(\frac{p_1}s, \ldots, \frac{p_r}s)$ olduğunu söyler. Formül budur. $m = r$ ise bir grup vardır, $s = 1$'dir ve formül $F(p) = F(1) + F(p)$ olur. Formülü gruplara birbiri ardına uygulayın: bu, toplamı 0 olan bir grubun atıldığı her bölme için gruplama kuralıdır. $m$ gruptaki $mn$ harf üzerindeki düzgün dağılım için, @thm:entr-uniqueness ispatındaki gibi, $A(mn) = A(m) + A(n)$ verir.

2. $n \ge 2$ harf üzerindeki düzgün dağılımın bir harfini bir gruba, diğerlerini ikinci bir gruba koyun: $A(n) = \delta_n + \frac{n - 1}n A(n - 1)$. Yani $n A(n) - (n - 1) A(n - 1) = n \delta_n$. Bu denklemleri toplayın: $n A(n) = \sum_{k=2}^n k \delta_k$.

$t = 0$'daki süreklilikten $\delta_n = F(\frac1n, 1 - \frac1n) \to F(0, 1) = F(1, 0) = 0$ olur. $\varepsilon > 0$ olsun ve $k > k_0$ için $|\delta_k| < \varepsilon$ olsun. O zaman $\frac1{n^2} \sum_{k \le n} k |\delta_k| \le \frac{C}{n^2} + \varepsilon$ olur; burada $C$, $k \le k_0$ üzerinden toplamdır. Yani $\frac1n A(n) = \frac1{n^2} \sum_{k=2}^n k \delta_k \to 0$. Son olarak
$$ A(n) - A(n - 1) = \delta_n - \frac1n A(n - 1) \to 0 . $$

3. $g$ fonksiyonu $g(mn) = g(m) + g(n)$ eşitliğini sağlar ve $A(2) = 1$ olduğundan $g(2) = 0$'dır. $n \ge 2$ için $\varepsilon_n = g(n) - g(n - 1)$ olsun. O zaman $\varepsilon_n \to 0$ olur, çünkü $\log n - \log(n - 1) \to 0$.

$n \ge 2$ ve $n' = \lfloor n/2 \rfloor$ olsun. $n$ çift ise $g(n) = g(2) + g(n') = g(n')$ olur. $n$ tek ise $g(n) = \varepsilon_n + g(2n') = \varepsilon_n + g(n')$ olur. Bunu sayı 1 olana kadar tekrarlayın; orada $g(1) = 0$'dır. Bu, $n > n' > n'' > \cdots$ sayılarıyla en çok $\log n$ adım sürer. Yani $|g(n)|$, bu farklı $j \ge 2$ sayıları üzerinden $|\varepsilon_j|$ toplamından büyük değildir. $\varepsilon > 0$ olsun ve $j > j_0$ için $|\varepsilon_j| < \varepsilon$ olsun. $j \le j_0$ sayıları en çok $C' = \sum_{2 \le j \le j_0} |\varepsilon_j|$, diğerleri en çok $\varepsilon \log n$ ekler. Yani $|g(n)| \le C' + \varepsilon \log n$ ve $g(n)/\log n \to 0$ olur.

4. $n \ge 2$ olsun. Her $a \ge 1$ için $g(n^a) = a \, g(n)$ ve $\log n^a = a \log n$ olur. Yani $\frac{g(n)}{\log n} = \frac{g(n^a)}{\log n^a}$ ve bu, $a \to \infty$ iken 0'a yaklaşır. Sol taraf $a$'ya bağlı değildir, bu yüzden $g(n) = 0$.

5. Artık $A(n) = \log n$'dir. @thm:entr-uniqueness ispatındaki adım 2 yalnızca gruplama kuralını ve bu formülü kullanır, bu yüzden 0'dan büyük bütün rasyonel olasılıklar için $F(p) = H(p)$ olur. İki harf için, $(0, 1)$ içindeki her rasyonel $t$ için $F(t, 1 - t) = h(t)$ olur ve her iki taraf $[0, 1]$ üzerinde süreklidir. Yani her $t$ için eşittirler. Daha fazla harf için $m$ üzerinde tümevarım kullanın. $m \ge 3$ olsun ve listeyi $s = p_1 + p_2 > 0$ olacak şekilde sıralayın. Varsayım, $F(p_1, \ldots, p_m)$'yi $F$'nin $m - 1$ harf ve 2 harf için değerleriyle yazar ve @prop:entr-grouping aynı formülü $H$ için verir. Yani $F = H$.
:::

::: solution exr:entr-optimal-tree
1. $x$ harfi $\sum_k k \, c_k(x) 2^{-k}$ ekler; bu, onun yaprakları üzerinden toplamdır. $k$'yi, $j < k$ olan $j \ge 0$ sayılarının sayısı olarak yazın ve negatif olmayan terimlerin sırasını değiştirin:
$$ \sum_{k} k \, c_k(x) 2^{-k} = \sum_{j \ge 0} \sum_{k > j} c_k(x) 2^{-k} = \sum_{j \ge 0} t_j(x) . $$

2. $t_j(x) = p(x) - \sum_{k \le j} c_k(x) 2^{-k}$ olur. Son toplam $2^{-j}$'nin bir katıdır ve en çok $p(x)$'tir. Böyle katların en büyüğü $2^{-j} \lfloor 2^j p(x) \rfloor$'dir. Yani $t_j(x) \ge p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor$.

Basamaklar için $2^j \sum_{k \le j} b_k(x) 2^{-k}$ bir doğal sayıdır ve geriye kalan $2^j \sum_{k > j} b_k(x) 2^{-k}$, 1'den küçüktür, çünkü sonlu yazılışın bulunduğu yerde o kullanılır. Yani bu doğal sayı $\lfloor 2^j p(x) \rfloor$'dir ve her $j$ için eşitlik sağlanır.

3. $j$ ve $x$ üzerinden toplayın. Her ağacın ortalama atış sayısı en az $\sum_x \sum_j \big( p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor \big)$'dir ve basamakların bir ağacının ortalaması budur.

Ortalama sonlu olsun. Bir ağaç bu ortalamaya ancak ve ancak bütün $j$ ve $x$ için $\sum_{k \le j} c_k(x) 2^{-k} = \sum_{k \le j} b_k(x) 2^{-k}$ ise ulaşır. $j$ ve $j - 1$ için farkları alın: bu, bütün $k$ ve $x$ için $c_k(x) = b_k(x)$ demektir. Yani en iyi ağaçlar, her 1 basamağı için bir yaprağı olan ağaçlardır. Yalnızca her derinlikteki düğümlerin sırasında farklılık gösterirler.
:::

::: solution exr:entr-unknown-bias
1. Bir turda tura-yazı ve yazı-tura sonuçlarının her ikisinin de olasılığı $p(1 - p)$'dir. Turlar bağımsızdır. Yöntemi bitiren ilk turun, 0 harfiyle tur $i$ olmasının olasılığı $(1 - 2p(1-p))^{i-1} p(1-p)$'dir ve 1 harfi için de aynısı geçerlidir. Yani her $p$ için iki harf eşit olasılıklıdır. Turların sayısı, başarı olasılığı $2p(1 - p) > 0$ ve ortalaması $\frac1{2p(1-p)}$ olan geometrik dağılıma uyar (@prop:dl-geometric-mean-variance). Her turda iki atış vardır, bu yüzden ortalama atış sayısı $\frac1{p(1-p)}$'dir.

2. $n$ kez atın. Yalnız bir tura varsa, numarası turanın yerinin numarası olan harfi verin. Aksi hâlde yeniden başlayın. Bir turalı bir kelimenin olasılığı, turanın yeri ne olursa olsun, $p (1 - p)^{n-1}$'dir. Yani harf düzgündür. Bir tur $n p (1-p)^{n-1} > 0$ olasılıkla başarılı olur, bu yüzden turların sayısı geometriktir ve yöntem 1 olasılıkla biter.

Daha iyi bir biçim bütün kelimeleri kullanır. $K = k$ verildiğinde $N$ atışlık bütün $\binom Nk$ kelime eşit olasılıklıdır. $0 \le r < n$ olmak üzere $\binom Nk = a n + r$ yazın, her harfi bu kelimelerin $a$ tanesine verin ve son $r$ kelime için yeniden başlayın. $N \ge n$ ve $k = 1$ için $a \ge 1$ olur, bu yüzden bir tur pozitif bir olasılıkla başarılı olur.

3. $K = k$ verildiğinde ve kelimenin $2^j$ büyüklüğünde bir blokta olduğu verildiğinde, kelime blokta düzgündür. Bloğun kelimelerini $j$ bitlik $2^j$ kelimeyle numaralandırın. O zaman çıktı, $j$ bitlik bütün kelimeler üzerinde düzgündür. Bu, her $k$ ve $2^j$ büyüklüğündeki her blok için geçerlidir, bu yüzden yalnızca $J = j$ verildiğinde de geçerlidir. $j$ bitlik düzgün bir kelime, $j$ bağımsız hilesiz bitten oluşan bir kelimedir. $j = 0$ için hiçbir şey yazılmaz.

4. *Üst sınır.* $W$ çıktı olsun. Çıktı kendi $J$ uzunluğunu belirler ve $J = j$ verildiğinde $2^j$ kelime üzerinde düzgündür. Yani $H(W \mid J) = \sum_j \mathbb{P}(J = j) \, j = \mathbb{E}[J]$. Çıktı $N$ atışın bir fonksiyonudur, bu yüzden $\mathbb{E}[J] = H(W \mid J) \le H(W) \le H(X^N) = N h(p)$.

*Alt sınır.* $K = k$ olsun ve farklı $j_i$ sayılarıyla $B = \binom Nk = \sum_i 2^{j_i}$ olsun. O zaman $J = j_i$ olmasının olasılığı $2^{j_i}/B$'dir. Olasılığın tersinin logaritması $\log B - j_i$'dir, bu yüzden $K = k$ verildiğinde $J$'nin entropisi $H_k = \log B - \mathbb{E}[J \mid K = k]$ olur.

$H_k \le 2$ olduğunu gösterelim. $m$, $j_i$ sayılarının en büyüğü olsun ve $I = m - J \ge 0$ olsun. $q(i) = 2^{-(i + 1)}$ ile Gibbs eşitsizliği gereğince $H_k \le \mathbb{E}[I \mid K = k] + 1$ olur. $2^{m - i}$ toplamdaki kuvvetlerden biriyse $b_i = 1$, değilse $b_i = 0$ olsun, yani $b_0 = 1$. O zaman
$$ \mathbb{E}[I - 1 \mid K = k] = \frac{2^m}B \sum_{i \ge 0} (i - 1) \, b_i 2^{-i} \le \frac{2^m}B \Big( -1 + \sum_{i \ge 2} (i - 1) 2^{-i} \Big) = 0 , $$
çünkü son toplam, @thm:entr-coins ispatındaki gibi, 1'dir. Yani $\mathbb{E}[I \mid K = k] \le 1$ ve $H_k \le 2$ olur.

Demek ki $\mathbb{E}[J \mid K = k] \ge \log \binom Nk - 2$. $K = k$ verildiğinde $X^N$ kelimesi $\binom Nk$ kelime üzerinde düzgündür, bu yüzden $\log \binom NK$'nin ortalaması $H(X^N \mid K)$'dir. $K$ sayısı, $X^N$'nin en çok $N + 1$ değerli bir fonksiyonudur. @prop:entr-functions ve @thm:entr-bounds gereğince
$$ \mathbb{E}[J] \ge H(X^N \mid K) - 2 = N h(p) - H(K) - 2 \ge N h(p) - \log(N + 1) - 2 . $$

$p = 0.3$ için program, atış başına $N = 2$ ile 0.210, $N = 10$ ile 0.492 ve $N = 50$ ile 0.789 bit bulur; bunlar $h(0.3) = 0.881$'in altındadır.
:::

::: solution exr:entr-text
1. Metinde 1149 harf vardır ve 26 harfin 23'ü geçer. Entropi $H(p) = 4.038$ bittir ve $\log 26 = 4.700$'ün altındadır. İlk 25, 100 ve 400 harf 3.483, 3.936 ve 3.980 verir.

2. İşi `Letters` ve `Sampled` fonksiyonları yapar ve `TestText` testi 4000 tekrarın sonuçlarını yazdırır. $n = 100$ için testin ortalama hatası $-0.164$'tür. Tabloda kesin ortalama hatalar ve testin standart sapmaları vardır:

| $n$ | 25 | 100 | 400 | 1600 |
| --- | --- | --- | --- | --- |
| ortalama hata | $-0.63$ | $-0.17$ | $-0.04$ | $-0.01$ |
| standart sapma | 0.22 | 0.11 | 0.05 | 0.03 |

Tahmin ortalamada fazla küçüktür ve harf sayısını dört katına çıkarmak hatayı yaklaşık dörtte birine indirir. Tek bir tahmin de son satırdaki standart sapma kadar değişir.

3. $\hat p$, $n$ bağımsız harfin sıklıklarının dağılımı olsun. Olası değerleri, $\lambda_r$ olasılıklı sonlu sayıda $r$ dağılımıdır. Her $x$ harfi için $\hat p(x)$'in ortalaması $p(x)$'tir, çünkü $n$ harfin her biri $p(x)$ olasılıkla $x$'tir. Yani $\sum_r \lambda_r r = p$. @thm:entr-concave teoreminin birkaç dağılım için olan biçimi şunu verir:
$$ \mathbb{E}[H(\hat p)] = \sum_r \lambda_r H(r) \le H\Big( \sum_r \lambda_r r \Big) = H(p) . $$
Gerçek bir metnin harfleri bağımsız değildir, bu yüzden madde 2 ve 3, dikkat edilmeden madde 1'e uygulanamaz.
:::

::: solution exr:entr-lean-bound
İspat, $p_i > 0$ olan her harf için $\ln t \le t - 1$ eşitsizliğinde $t = \frac1{n p_i}$ alır ve toplar. $p_i = 0$ için bir terimin sınırı $0 \le \frac1n$'dir.

```lean
example (n : ℕ) (p : Fin n → ℝ) (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log n := by
  have hn : 0 < n := by
    rcases Nat.eq_zero_or_pos n with rfl | h
    · simp at h1
    · exact h
  have hn' : (0 : ℝ) < n := by exact_mod_cast hn
  have key : ∀ i, Real.negMulLog (p i) ≤ p i * Real.log n + ((n : ℝ)⁻¹ - p i) := by
    intro i
    rcases (h0 i).eq_or_lt with h | h
    · rw [← h]
      simp
    · have h2 := Real.log_le_sub_one_of_pos (inv_pos.mpr (mul_pos hn' h))
      rw [Real.log_inv, Real.log_mul hn'.ne' h.ne'] at h2
      have h3 := mul_le_mul_of_nonneg_left h2 h.le
      have h4 : p i * ((↑n * p i)⁻¹ - 1) = (n : ℝ)⁻¹ - p i := by
        field_simp
      rw [h4] at h3
      unfold Real.negMulLog
      linarith
  calc ∑ i, Real.negMulLog (p i)
      ≤ ∑ i, (p i * Real.log n + ((n : ℝ)⁻¹ - p i)) :=
        Finset.sum_le_sum fun i _ => key i
    _ = Real.log n := by
        have hc : ∑ _i : Fin n, (n : ℝ)⁻¹ = 1 := by
          simp [hn'.ne']
        rw [Finset.sum_add_distrib, ← Finset.sum_mul, Finset.sum_sub_distrib, h1, hc]
        ring
```
:::
