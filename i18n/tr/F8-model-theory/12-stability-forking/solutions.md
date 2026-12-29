---
title: "Çözümler"
source: content/F8-model-theory/12-stability-forking/solutions.md
source_hash: "a3f9ad1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stbl-opening
1. Uzunlukları $a_1 = b_1$ ile $1$'dir. Uzunluğu $2$ olan bir merdivende köşegendeki sıfırlar $a_1 = b_1$ ve $a_2 = b_2$ der, onun altındaki sıfır da $a_2 = b_1$ der. Demek ki $a_1 = b_2$ olur, ama $a_1$ ve $b_2$ için tablodaki değerin $1$ olması gerekir.
2. Denklem, $x$'in $x_1$, $x_2$ ve $1$ fonksiyonlarıyla, $x_1 y_1 + x_2 y_2 + 1 \cdot (-1) = 0$'dır. Demek ki $N = 3$'tür ve sınır $3$'tür.
3. Köşeler $a_1, a_2, a_3$ ve $b_1, b_2, b_3$'tür. İki sıra arasındaki ayrıtlar $a_1 b_2$, $a_1 b_3$ ve $a_2 b_3$'tür ve sıralar arasında başka ayrıt yoktur. Bir sıranın içindeki ayrıtlar önemli değildir.
:::

::: answer chk:stbl-order-property
1. $\varphi$ formülünün uzunluğu $1$ olan bir merdiveni yoktur, çünkü $a_1$ ve $b_1$ için tablodaki değer $0$ olmak zorundadır. $\neg \varphi$ formülü her zaman yanlıştır. Uzunluğu $1$ olan bir merdiveni vardır, uzunluğu $2$ olan bir merdiveni yoktur, çünkü $a_1$ ve $b_2$ için tablodaki değer $1$ olmak zorundadır.
2. $x = y$ formülünün uzunluğu $3$ olan bir merdiveni yoktur, dolayısıyla 2. madde gereğince $x \neq y$ formülünün uzunluğu $4$ olan bir merdiveni yoktur. Gerçekte, Kısım 12.1'deki birinci sınama sorusu gereğince, uzunluğu $2$ olan bir merdiveni de yoktur. Demek ki bir birimlik kayma yalnızca bir üst sınır verir.
3. $a_i, c_j$, $\varphi(x, f(z))$ için bir merdivense $a_i, f(c_j)$, $\varphi(x, y)$ için aynı uzunlukta bir merdivendir. Demek ki $\varphi(x, y)$ için bir sınır, $\varphi(x, f(z))$ için de bir sınırdır.
:::

::: answer chk:stbl-local-rank
1. $M$'nin her $b$ elemanı için bir tane olmak üzere $5$ tane vardır. Bütün $x \neq b$'lerin kümesinin $M$ içinde çözümü yoktur ve bu küme sonludur, dolayısıyla bir φ-tipi değildir.
2. Dört tane vardır. Bunlar $x < 1$ ya da $1 \leq x < 2$ ya da $2 \leq x < 3$ ya da $x \geq 3$ der. Her biri $x < 1$, $x < 2$, $x < 3$ üç formülü ve bunların değillemeleriyle yazılır.
3. $b \in \mathbb{Q}$ olan hiçbir $x < b$ formülü bu tipin içinde değildir. Demek ki $\delta(y)$, $y \neq y$ olabilir. Teoremin 5. koşulu, her küme üzerindeki her φ-tipinin bir tanımını ister. $\sqrt{2}$'deki kesimin tanımı yoktur.
:::

::: answer chk:stbl-definable-types
1. Bir $m \in M$ elemanının tipi için $y = m$'dir. Yeni bir elemanın tipi için $y \neq y$'dir.
2. Sayılabilir $A$ için sınır $\aleph_0^{\aleph_0} = 2^{\aleph_0}$'dır. $\lvert A \rvert = 2^{\aleph_0}$ için $(2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$'dır. Demek ki tiplerin sayısı iki durumda da en çok $2^{\aleph_0}$'dır.
3. $x_1 = 0$ doğrusu üzerinde $x_1 x_2$ çarpımı her zaman $0$'dır. Demek ki $C$'nin $x_1 x_2 = c$ olan parçası $c = 0$ için $C$'dir, aksi hâlde boştur. Tanım $z = 0$'dır.
:::

::: answer chk:stbl-heirs
1. $d_p(x = y)$ tanımı $y \neq y$'dir. Demek ki mirasçı, bütün $c \in M \cup \{b\}$ için $x \neq c$'yi içerir. Niceleyici eleme gereğince onu bu formüller belirler. İçindeki her formül sonlu sayıda $x \neq c$ formülünden çıkar. Sonsuz $M$ kümesi bunların bir çözümünü içerir, dolayısıyla mirasçı bir komirasçıdır.
2. @lem:stbl-harrington lemmasının kullanıldığı adımdır. Bu lemmanın ispatı bir merdiven kurar ve onu yalnızca $\varphi$'nin kararlılığı yasaklar. Mirasçının biçimi yalnızca $p$'nin tanımlanabilir olmasını gerektirir.
3. $\varphi(x, y)$ bir $\mathcal{L}(M)$-formülü ve $b$, $B$ içinde olmak üzere $\varphi(x, b) \in q'$ olsun. Bu aynı zamanda bir $\mathcal{L}(N)$-formülüdür, dolayısıyla $N$ içindeki bir $b'$ için $\varphi(x, b') \in q$ olur. $q$, $p$'nin bir mirasçısı olduğundan $M$ içinde $\varphi(x, b'') \in p$ olan bir $b''$ vardır. Ayrıca $p \subseteq q \subseteq q'$'dür.
:::

::: answer chk:stbl-forking
1. $\mathbb{U}$ içinde $A$ modülüne göre doğrusal bağımsız $b_0 = b, b_1, b_2, \dots$ vektörlerini alın. $\mathbb{U}$ küçük bir küme üzerindeki her tipi gerçeklediğinden bunlar vardır. Niceleyici eleme gereğince bir sıralının $A$ üzerindeki tipini, sağladığı $A$ üzerindeki doğrusal denklemler belirler. Farklı $b_i$'lerden oluşan bir sıralı yalnızca bütün katsayıları $0$ olan denklemleri sağlar. Demek ki dizi $A$ üzerinde ayırt edilemezdir. Hiçbir $x$ onun iki terimine birden eşit değildir.
2. Hayır. $(b_i)$, $\emptyset$ üzerinde ayırt edilemez olsun. $b_0, b_1, b_2$'den ikisi aynı sınıftadır. Demek ki bir $i < j$ ikilisi için, dolayısıyla her ikili için $b_i \mathrel{E} b_j$ doğrudur. Bütün $b_i$'ler tek bir sınıftadır ve $b_0$ ortak bir çözümdür.
3. $A$ üzerinde ayırt edilemez olan bir dizi $A_0$ üzerinde de ayırt edilemezdir, çünkü her $\mathcal{L}(A_0)$-formülü bir $\mathcal{L}(A)$-formülüdür. Demek ki aynı dizi, $\varphi(x, b)$'nin $A_0$ üzerinde bölündüğünü gösterir.
:::

::: answer chk:stbl-independence
1. Önce $a$ tek bir eleman olsun. $x = a$ formülü $\operatorname{tp}(a / Ma)$ içindedir. Bu tip bir komirasçıdır, dolayısıyla formülün $M$ içinde bir çözümü vardır. Demek ki $a \in M$'dir. Bir sıralı için akıl yürütme aynıdır.
2. $k(a, b) = k(b, c)$ cisminin $k$ üzerindeki aşkınlık derecesi $2$'dir. $k(a)$'nın derecesi $2$ ve $k(b)$'nin derecesi $1$'dir. $2 \neq 2 + 1$ olduğundan $a$ sıralısı $b$'den bağımsız değildir. $c$ için sayılar $2 = 1 + 1$'dir, dolayısıyla $c$, $b$'den bağımsızdır.
3. $d_p \varphi$ ve $d_q \varphi$ formülleri $N$ içindeki sıralılarda uyuşur. $\mathfrak{N}$ bir elemanter alt yapı olduğundan $\mathbb{U}$ içinde denktirler. Ayrıca $a \mathrel{\perp\!\!\!\perp}_N B$ yalnızca bir $\mathfrak{N}$ modeli için tanımlıdır.
:::

::: answer chk:stbl-map
1. @ex:morr-stable-examples gereğince, ω-kararlı teorilerin bölgesindedir.
2. Aile tek elemanlı kümelerden oluşur. Bir $\{a\}$ kümesi parçalanır: $\{a\}$, $\{a\}$'yı keser ve $b \neq a$ olan $\{b\}$ boş kümeyi keser. İki elemanlı bir küme parçalanmaz, çünkü ailenin hiçbir üyesi ikisini birden içermez.
3. $\varphi(\mathfrak{M}, b_1) \subsetneq \dots \subsetneq \varphi(\mathfrak{M}, b_n)$ ise tümleyenler $\neg \varphi(\mathfrak{M}, b_n) \subsetneq \dots \subsetneq \neg \varphi(\mathfrak{M}, b_1)$'i sağlar. Demek ki $b_n, \dots, b_1$, $\neg \varphi$ için bir zincirdir.
:::

::: answer chk:stbl-graphs
1. $U$ kümesinin $20$ köşesi vardır. Bir $v \in U$ köşesinin $U$ içinde $9$ komşusu vardır ve $U$'nun öbür $11$ elemanı komşu değildir. $U$'nun dışındaki bir köşenin $U$ içinde komşusu yoktur. Demek ki $U$ ancak ve ancak $9 < 20 \varepsilon$ ise, yani $\frac{9}{20} < \varepsilon < \frac{1}{2}$ için $\varepsilon$-iyidir.
2. $\varepsilon \lvert A \rvert$ sayısı en çok $1$'dir, dolayısıyla tanımdaki iki sayıdan biri $0$'dır. Her köşe ya $A$'nın bütün elemanlarına bağlıdır ya da hiçbirine bağlı değildir. $A$'nın bir elemanı kendisine bağlı değildir, dolayısıyla hiçbirine bağlı değildir. Demek ki $A$'nın içinde ayrıt yoktur.
3. İspattaki ağacın yüksekliği tam olarak $h$'dir ve her adım bir $\varepsilon$ çarpanına mal olur. Demek ki $h$, $\varepsilon^{h-1} \lvert A \rvert$ büyüklüğünü verir. Sonlu bir çizgenin bu türden sonsuz bir ağacı hiçbir zaman yoktur ve bu olgu hiçbir sayı vermez.
:::

## Alıştırmalar

::: solution exr:stbl-four-integers
$b_1, a_1, b_2, a_2, b_3, a_3, b_4, a_4 = 1, 2, 3, 4, 5, 6, 7, 8$ alın. O zaman $a_i = 2i < 2j - 1 = b_j$ ancak ve ancak $i < j$ ise geçerlidir.

Her merdivende $a_i < b_i$ yanlıştır, dolayısıyla $b_i \leq a_i$'dir. $a_i < b_{i+1}$ ise doğrudur. Bütün $i$'ler için bu iki ifade zincirin kendisidir.
:::

::: solution exr:stbl-divides
$i, j = 1, \dots, n$ için $a_i = 2^i$ ve $b_j = 2^{j-1}$ olsun. O zaman $a_i$, $b_j$'yi ancak ve ancak $i \leq j - 1$ ise, yani ancak ve ancak $i < j$ ise böler. Bu, her $n$ için uzunluğu $n$ olan bir merdivendir.
:::

::: solution exr:stbl-class-types
Bir φ-tipi, $b \in A$ olan bir $x \mathrel{E} b$ içeriyorsa, $b' \in A$ için $x \mathrel{E} b'$'yü ancak ve ancak $b' \mathrel{E} b$ ise içerir. Demek ki $A$ ile kesişen her sınıf için bir φ-tipi vardır. Bir φ-tipi daha, bütün $b \in A$ için $\neg \, x \mathrel{E} b$'yi içerir. Sonsuz sayıda sınıf olduğundan, bu formüllerden alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır. Demek ki $\lvert S_\varphi(A) \rvert$, $A$ ile kesişen sınıfların sayısının bir fazlasıdır. Bu, ancak ve ancak $A$ yalnızca sonlu sayıda sınıfla kesişiyorsa sonludur; örneğin $A$ tek bir sınıfsa.
:::

::: solution exr:stbl-half-graph

| | $b_1$ | $b_2$ | $b_3$ |
|---|---|---|---|
| $a_1$ | $0$ | $1$ | $1$ |
| $a_2$ | $0$ | $0$ | $1$ |
| $a_3$ | $0$ | $0$ | $0$ |

$b_1 \colon x_2 = 2$, $b_2 \colon x_2 = x_1$ ve $b_3 \colon x_2 = 0$ doğrularını ve $a_1 = (0, 0)$, $a_2 = (1, 0)$ ve $a_3 = (0, 1)$ noktalarını alın. $a_1$ noktası $b_2$ ve $b_3$'ün üzerindedir, $a_2$ noktası yalnızca $b_3$'ün üzerindedir ve $a_3$ doğruların hiçbirinin üzerinde değildir.
:::

::: solution exr:stbl-two-equations
Bir merdiven sonlu sayıda eleman kullanır. Bunların yerine farklı rasyonel sayılar koyun. Formül şunu söyler:
$$ (x_1 - y_1)(x_2 - y_2) = x_1 x_2 - y_2 x_1 - y_1 x_2 + y_1 y_2 = 0 . $$
$x$'in fonksiyonları $x_1 x_2$, $x_1$, $x_2$ ve $1$'dir. @prop:stbl-polynomial gereğince bir merdivenin uzunluğu en çok $4$'tür. Bu uzunluk ortaya çıkar:

| | $b_1 = (8, 8)$ | $b_2 = (7, 1)$ | $b_3 = (1, 1)$ | $b_4 = (0, 0)$ |
|---|---|---|---|---|
| $a_1 = (0, 1)$ | $0$ | $1$ | $1$ | $1$ |
| $a_2 = (1, 0)$ | $0$ | $0$ | $1$ | $1$ |
| $a_3 = (0, 5)$ | $0$ | $0$ | $0$ | $1$ |
| $a_4 = (9, 9)$ | $0$ | $0$ | $0$ | $0$ |

$0, 1, 5, 7, 8, 9$ altı sayısı geçer. Herhangi bir sonsuz kümede bunların yerine altı farklı eleman alın.
:::

::: solution exr:stbl-parameters
1. $x$ nesnesini ve $(y, z)$ parametresini alın; $a_i$ ve $(b_j, c_j)$'nin uzunluğu $3$ olan bir merdiven oluşturduğunu varsayalım. O zaman $a_1 = b_2$, $a_1 = b_3$ ve $a_2 = b_3$'tür, dolayısıyla $a_2 = b_2$ olur. $a_1$ ve $(b_2, c_2)$ için tablodaki değer $1$ olduğundan ayrıca $b_2 < c_2$'dir. Demek ki $a_2$ ve $(b_2, c_2)$ için tablodaki değer de $1$'dir; bu bir çelişkidir. Demek ki $\varphi$ kararlıdır. Şimdi $(x, y)$ nesnesini ve $z$ parametresini alın. O zaman $i = 1, \dots, n$ için $(i, i)$ ile $1, \dots, n$ bir merdiven oluşturur, çünkü $\varphi(i, i, j)$, $i < j$ der.
2. $\psi(x, (y, z))$, $x < z$ olsun. Sıralama özelliği taşır. Sabit bir $c$ için $\psi(x, y, c)$ formülü yalnızca nesne üzerindeki $x < c$ koşuludur, dolayısıyla uzunluğu $2$ olan bir merdiveni yoktur. Tek tek $c$'ler için olan sınırlar, $c$'nin değişebileceğini görmez.
:::

::: solution exr:stbl-omega-stable
$\varphi(x, y)$ sıralama özelliği taşısın. @lem:stbl-staircases gereğince $T$'nin bir modelinde $r \in \mathbb{R}$ için öyle $a_r, b_r$ sıralıları vardır ki $\varphi(a_r, b_s)$ ancak ve ancak $r < s$ ise doğrudur. $A$, $q \in \mathbb{Q}$ olan $b_q$'ların bileşenlerinin kümesi olsun. Sayılabilirdir. $r < s$ için $r < q < s$ olan bir $q \in \mathbb{Q}$ seçin. O zaman $\varphi(a_r, b_q)$ doğrudur ve $\varphi(a_s, b_q)$ yanlıştır. Demek ki $a_r$'lerin $A$ üzerinde $2^{\aleph_0}$ farklı tipi vardır. $\kappa = \aleph_0$ için @lem:morr-stable-tuples gereğince $T$ teorisi ω-kararlı değildir.
:::

::: solution exr:stbl-dense-types
@prop:mtyp-cuts gereğince $S_1(\mathbb{Q})$ içindeki bir tip ya bir $q$ rasyonel sayısının tipidir ya da bir kesimle verilir. Kesim, bir $q$ rasyonel sayısının hemen üstünde ya da hemen altında, bütün rasyonel sayıların üstünde, hepsinin altında ya da irrasyonel bir sayıda olabilir.

| $p$ tipi | $d_p(x < y)$ |
|---|---|
| $x = q$ | $q < y$ |
| $x$, $q$'nun hemen üstünde | $q < y$ |
| $x$, $q$'nun hemen altında | $q < y \vee q = y$ |
| $x$, $\mathbb{Q}$'nun üstünde | $y \neq y$ |
| $x$, $\mathbb{Q}$'nun altında | $y = y$ |

$x = q$ için $d_p(x = y)$ tanımı $y = q$'dur, öbür durumlarda ise $y \neq y$'dir. Şimdi $\varphi(x, y_1, \dots, y_m)$ herhangi bir formül olsun. @thm:dfn-dlo-qe gereğince $x < y_i$, $x = y_i$ formüllerinin ve $y_i$'ler üzerindeki koşulların bir Boole birleşimidir. $p$ tam olduğundan, tanımların aynı birleşimi $\varphi$ için $p$'yi tanımlar. Demek ki bu tiplerin hepsi tanımlanabilirdir.

$p$, irrasyonel bir $\alpha$ sayısındaki bir kesimin tipi olsun. Bir $d_p(x < y)$ formülü $\{b \in \mathbb{Q} : b > \alpha\}$'yı tanımlardı. Eleme gereğince $\mathbb{Q}$'nun tanımlanabilir bir alt kümesi, noktaların ve uçları $\mathbb{Q} \cup \{-\infty, \infty\}$ içinde olan aralıkların sonlu bir birleşimidir. Küme bu biçimde değildir. Demek ki $p$ tanımlanabilir değildir.
:::

::: solution exr:stbl-each-order
$\chi(x_1, \dots, x_n)$ bir $\mathcal{L}(A)$-formülü ve $1 \leq k < n$ olsun. $\chi'$, $\chi$'de $x_k$ ile $x_{k+1}$'in yerleri değiştirilerek elde edilen formül olsun.

*İddia.* $\chi$, dizinin artan sıradaki terimleri için doğruysa $\chi'$ de doğrudur. Böyle olmadığını varsayalım. O zaman $\chi$ artan terimler için doğrudur ve $k$ ile $k + 1$ yerlerindeki terimlerin yerleri değiştirilirse yanlıştır. $N \geq 1$ olsun. $I$ sıralaması sonsuzdur, dolayısıyla şu indisleri seçebiliriz:
$$ l_1 < \dots < l_{k-1} < m_1 < m_2 < \dots < m_{2N} < r_1 < \dots < r_{n-k-1} . $$
$\psi(u, v)$, ilk yerlerde $c_{l_1}, \dots, c_{l_{k-1}}$, $k$ ve $k+1$ yerlerinde $u$ ve $v$, son yerlerde $c_{r_1}, \dots, c_{r_{n-k-1}}$ olmak üzere $\chi$ olsun. $m_1, \dots, m_{2N}$ listesinden farklı $m, m'$ indisleri için $\psi(c_m, c_{m'})$ formülü ancak ve ancak $m < m'$ ise doğrudur. $i, j \leq N$ için $a_i = c_{m_{2i}}$ ve $b_j = c_{m_{2j-1}}$ olsun. O zaman $\psi(a_i, b_j)$ ancak ve ancak $2i < 2j - 1$ ise, yani ancak ve ancak $i < j$ ise doğrudur. Bu, öbür değişkenleri parametrelerle doldurulmuş bir formül için uzunluğu $N$ olan bir merdivendir. Demek ki nesnesi $x_k$ ve parametreleri öbür bütün değişkenler olmak üzere $\chi$'nin her uzunlukta merdiveni vardır. Bu, $T$'nin kararlılığıyla çelişir.

$\chi$ ve $\neg \chi$ için iddia gereğince $\chi$ ve $\chi'$ formüllerinin artan terimler üzerindeki doğruluk değeri aynıdır. $n$ farklı terimin herhangi bir sıralanışı, artan sıralanıştan komşuların yerlerini değiştirerek elde edilir. Demek ki $\chi$'nin doğruluğu sıraya bağlı değildir ve dizi $A$ üzerinde her sırada ayırt edilemezdir.
:::

::: solution exr:stbl-interval
1. $(b_i)$ herhangi bir dizi olsun. En küçük eleman olmadığından, sonlu sayıda $x < b_i$ koşulunun ortak bir çözümü vardır. $\mathbb{U}$ modeli doygundur, dolayısıyla bütün koşulların birlikte bir çözümü vardır. Demek ki $x < b$ hiçbir zaman bölünmez.
2. $c \leq e \leq b$ olan bir $e \in A$ alın ve $(c_i, b_i)$, $(c_0, b_0) = (c, b)$ olmak üzere $A$ üzerinde ayırt edilemez olsun. Bütün ikililerin $A$ üzerindeki tipi aynıdır. $c < e < b$ ise bütün $i$'ler için $c_i < e < b_i$'dir ve $e$ ortak bir çözümdür. $e = c$ ise bütün $i$'ler için $c_i = c$ ve $c < b_i$'dir. Sonlu sayıda $b_i$'nin bir en küçüğü vardır, dolayısıyla sonlu sayıda aralığın ortak bir noktası vardır. Doygunluk gereğince hepsinin ortak bir noktası vardır. $e = b$ durumu benzerdir. Demek ki formül $A$ üzerinde bölünmez.

   Şimdi $A$'nın hiçbir elemanı $c$ ile $b$ arasında olmasın ve bunlardan birine eşit olmasın. Demek ki her $e \in A$ ya $c$'den küçüktür ya da $b$'den büyüktür. Doygunluk gereğince, hepsi $e > b$ olan her $e \in A$'dan küçük olmak üzere $c_0 = c < b_0 = b < c_1 < b_1 < c_2 < \cdots$ seçebiliriz. @thm:dfn-dlo-qe gereğince bir sıralının $A$ üzerindeki tipi yalnızca bileşenlerinin sırasına ve $A$'ya göre yerlerine bağlıdır. Demek ki $(c_i, b_i)$ dizisi $A$ üzerinde ayırt edilemezdir. Aralıklar ayrıktır, dolayısıyla ortak çözüm yoktur ve formül $A$ üzerinde bölünür.
:::

::: solution exr:stbl-vectors
$W = M + \langle b \rangle$ olsun ve $a'$, $a$ sıralısının, $M + \langle a \rangle$'nın $M$ modülüne göre bir tabanı olan bir parçası olsun. $K$ içindeki bir $\lambda$ sıralısı için $\sum \lambda_i x_i$ birleşimini $\lambda \cdot x$ ile gösterin. $\dim(a / W) = \dim(a / M)$ denklemi, $a'$'nün $W$ modülüne göre bağımsız olduğunu söyler.

$a \mathrel{\perp\!\!\!\perp}_M b$ olsun ve $a'$'nün $W$ modülüne göre bağımlı olduğunu varsayalım. O zaman $\lambda \neq 0$ ve $m \in M$ ile $\lambda \cdot a' = m + \mu \cdot b$ olur. $\lambda \cdot x' = m + \mu \cdot b$ formülü $\operatorname{tp}(a / Mb)$ içindedir. Bu tip bir komirasçıdır, dolayısıyla $M$ içinde bir çözüm vardır. Demek ki $m + \mu \cdot b \in M$ ve $\lambda \cdot a' \in M$ olur. Ama $a'$, $M$ modülüne göre bağımsızdır; bu bir çelişkidir.

Tersine, $a'$, $W$ modülüne göre bağımsız olsun. $e$, $\operatorname{tp}(a / M)$'nin $Mb$ üzerindeki mirasçısını gerçeklesin ve $e'$, $e$'nin $a'$'ye karşılık gelen parçası olsun. Birinci kısım gereğince $e'$, $W$ modülüne göre bağımsızdır. $a$ ve $e$'nin $W$ üzerindeki tipinin aynı olduğunu gösteririz. Eleme gereğince $w \in W$ olan $\lambda \cdot x = w$ denklemlerini karşılaştırmak yeterlidir. $a$'nın her bileşeni, $a'$'nün bir birleşimi ile $M$'nin bir elemanının toplamıdır. $a$ ve $e$'nin $M$ üzerindeki tipi aynı olduğundan, aynısı, aynı katsayılarla ve $M$'nin aynı elemanlarıyla, $e$ ve $e'$ için de doğrudur. Demek ki denklem, iki sıralı için de $w' \in W$ olmak üzere $\lambda' \cdot x' = w'$ olur. $\lambda' \neq 0$ ise $a'$ için de $e'$ için de yanlıştır. $\lambda' = 0$ ise yalnızca $w'$ üzerinde bir koşuldur. Demek ki $\operatorname{tp}(a / Mb) = \operatorname{tp}(e / Mb)$ mirasçıdır.
:::

::: solution exr:stbl-integers
1. Aşağıdakiler $\mathbb{Z}$ içinde, dolayısıyla $T'$'nün her modelinde doğrudur. Grup burulmasızdır. $D_m(x)$ ancak ve ancak $m y = x$ olan bir $y$ varsa doğrudur. Her $m \geq 1$ için her eleman, tam olarak bir $r \in \{0, \dots, m - 1\}$ ile $r \cdot 1 + m y$ biçimindedir. $r \cdot 1$ yerine $r$ yazarız.

   $\mathfrak{M}$ ve $\mathfrak{N}$, $T'$'nün, ortak bir $\mathfrak{A}$ alt yapısı olan modelleri olsun. Demek ki $A$, $1$'i içeren bir alt gruptur ve $D_m$'nin $A$ üzerindeki anlamı iki modelde aynıdır. $\varphi(x)$, parametreleri $A$ içinde olan ve $\mathfrak{M}$ içinde bir $d$ çözümü olan, literallerin bir tümel evetlemesi olsun. Atomik formüller, $k \in \mathbb{Z}$ ve $a \in A$ olmak üzere $k x = a$ ve $D_m(k x + a)$'dır. $k = 0$ ise iki modeldeki doğruluk değerleri aynıdır. Demek ki bunların hepsinde $k \neq 0$ olsun.

   *Durum 1: formül bir $k x = a$ denklemi içerir.* O zaman $D_{\lvert k \rvert}(a)$, $\mathfrak{M}$ içinde, dolayısıyla $\mathfrak{N}$ içinde doğrudur. Demek ki $\mathfrak{N}$ içinde $k e = a$ olan bir $e$ vardır. Burulma olmadığından, $l \in \mathbb{Z}$ ve $a' \in A$ için
   $$ l d = a' \iff l a = k a', \qquad D_m(l d + a') \iff D_{\lvert k \rvert m}(l a + k a') . $$
   Aynısı $\mathfrak{N}$ içinde $e$ için geçerlidir. Sağ taraflar $A$'nın elemanlarından söz eder. Demek ki $e$, $d$ ile aynı literalleri sağlar.

   *Durum 2: denklem yoktur.* $m_0$, $D_m$'nin geçtiği bütün $m$'lerin çarpımı olsun, hiç yoksa $1$ olsun. $r$ bir tam sayı olmak üzere $d = r + m_0 y$ olsun. $\varphi$ içindeki her $D_m$ ve $\mathfrak{N}$ içindeki her $z$ için, $\mathfrak{M}$ içindeki $D_m(k d + a)$ da $\mathfrak{N}$ içindeki $D_m(k (r + m_0 z) + a)$ da $D_m(k r + a)$'ya denktir. Demek ki bütün $r + m_0 z$ elemanları bu literalleri sağlar. Öbür literaller $k x \neq a$ koşullarıdır ve her biri en çok bir elemanı dışarıda bırakır. $\mathfrak{N}$ içinde sonsuz sayıda $r + m_0 z$ elemanı vardır, dolayısıyla bunlardan biri bir çözümdür.

   @thm:qelm-test gereğince $T'$ niceleyicileri eler.
2. Madde 1 ve @prop:stbl-boolean gereğince, $x$ ile $y$'nin değişkenlerindeki her atomik formülün $T'$ içinde kararlı olması yeterlidir. Bir denklem $g(x) = h(y)$ biçimindedir. $D_m(g(x) - h(y))$ formülü, $g(x)$ ve $h(y)$'nin $m$'ye bölümünden kalanların aynı olduğunu söyler. Demek ki ikisi de, $x$'in bir fonksiyonu ile $y$'nin bir fonksiyonunun değerinin aynı olduğunu söyler ve @cor:stbl-first-stable sonucunun ispatındaki gibi, uzunluğu $3$ olan bir merdivenleri yoktur. Demek ki $T'$ kararlıdır. Yalnızca $+$ içeren dildeki bir formül aynı zamanda bir $\mathcal{L}'$-formülüdür ve $\mathbb{Z}$ içindeki merdivenleri aynıdır. Demek ki $(\mathbb{Z}, +)$ teorisi kararlıdır.
3. Asal sayıların bir $P$ kümesi için, $p \in P$ asal sayıları için “$p$, $x$'i böler” ve öbür asal sayılar için “$p$, $x$'i bölmez” formüllerini ele alın. Bunlardan alınan herhangi sonlu sayıda formülün $\mathbb{Z}$ içinde ortak bir çözümü vardır: geçen sonlu sayıda $p \in P$'nin çarpımı. Demek ki bunlar bir $q_P \in S_1(\emptyset)$ tipinin içindedir ve farklı $P$ kümeleri farklı tipler verir. Asal sayıların $2^{\aleph_0}$ kümesi vardır. Sayılabilir bir $A$ kümesi üzerinde sayılabilir sayıda formül vardır, dolayısıyla en çok $2^{\aleph_0}$ tip vardır. $\emptyset$ üzerindeki her tip $A$ üzerinde bir tipe genişler. Demek ki her sayılabilir $A$ için $\lvert S_1(A) \rvert = 2^{\aleph_0}$'dır ve teori ω-kararlı değildir.
:::

::: solution exr:stbl-half-lines
*Yarı doğrular.* $\{0\}$ kümesini $b = 1$ ve $b = 0$ parçalar. $a < a'$ için hiçbir yarı doğru $a'$'yü içerip $a$'yı dışarıda bırakmaz. Demek ki boyut $1$'dir.

*Aralıklar.* $\{1, 2\}$ kümesi parçalanır. $0$'dan $3$'e aralık iki noktayı da, $3$'ten $4$'e aralık boş kümeyi keser. $0$'dan $2$'ye ve $1$'den $3$'e aralıklar birer nokta keser. $a < a' < a''$ için $a$ ve $a''$'yü içeren bir aralık $a'$'yü içerir. Demek ki boyut $2$'dir.

Yarı doğruların boyutu $1$'dir ve her uzunlukta merdiveni vardır. Demek ki sonlu bir VC boyutu merdivenler üzerinde bir sınır vermez.
:::

::: solution exr:stbl-saturated
1. $\kappa$ kardinali @thm:cof-successor-regular gereğince düzenlidir ve $\kappa > \aleph_0$'dır. Demek ki bir $f \colon \mathbb{N} \to \kappa$ fonksiyonunun değerleri bir $\alpha < \kappa$ ile sınırlıdır (@lem:cof-bounded). Her $\alpha < \kappa$ için $\lvert \alpha \rvert \leq 2^{\aleph_0}$'dır, dolayısıyla $\mathbb{N}$'den $\alpha$'ya en çok $(2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} \leq \kappa$ fonksiyon vardır. Demek ki @thm:crd-union-bound gereğince $\kappa^{\aleph_0} \leq \kappa \cdot \kappa = \kappa$ olur.
2. $\mathfrak{M} \models T$'nin büyüklüğü $\kappa$ ise @thm:stbl-stable-theories teoreminin 3. maddesi gereğince $\lvert S_1(M) \rvert \leq \kappa^{\aleph_0} = \kappa$ olur. $\alpha < \kappa$ için, büyüklüğü $\kappa$ olan $\mathfrak{M}_\alpha$ modellerinden bir elemanter zincir tanımlarız. $\mathfrak{M}_0$, büyüklüğü $\kappa$ olan herhangi bir model olsun (@cor:mstr-each-size). @prop:mtyp-realize önermesinin 2. maddesi gereğince $\mathfrak{M}_\alpha$'nın, büyüklüğü $\kappa$ olan ve $S_1(M_\alpha)$ içindeki bütün tipleri gerçekleyen bir $\mathfrak{M}_{\alpha+1}$ elemanter genişlemesi vardır. Bir limitte birleşimi alın (@thm:mstr-elementary-chain). Büyüklüğü $\kappa$'dır, çünkü büyüklüğü $\kappa$ olan en çok $\kappa$ kümenin bir birleşimidir. $\mathfrak{M}$ bütün zincirin birleşimi olsun. Onun büyüklüğü de $\kappa$'dır.

   $\lvert A \rvert < \kappa$ olan bir $A \subseteq M$ ve $p \in S_1(A)$ alın. $A$'nın her elemanı için, o eleman $M_\alpha$ içinde olacak biçimde bir $\alpha$ indisi seçin. Bunlar $\kappa$'dan az sayıda indistir, dolayısıyla bir $\beta < \kappa$ ile sınırlıdır ve $A \subseteq M_\beta$ olur. $\mathfrak{M}$'nin bir elemanter genişlemesi $p$'yi gerçekleyen bir $e$ içerir. $\operatorname{tp}(e / M_\beta)$ tipini $\mathfrak{M}_{\beta+1} \preccurlyeq \mathfrak{M}$ içinde bir $e'$ gerçekler. O zaman $e'$, $\mathfrak{M}$ içinde $p$'yi gerçekler. Demek ki $\mathfrak{M}$ doygundur.
:::

::: solution exr:stbl-tree-height
1. $p + q$ üzerinde tümevarım kullanırız. $p = 1$ ise ya bir düğüm kırmızıdır ve yüksekliği $1$ olan kırmızı bir ağaçtır ya da bütün düğümler mavidir ve yüksekliği $q$ olan bütün ağaç mavidir. $q = 1$ durumu benzerdir. $p, q \geq 2$ olsun ve kök kırmızı olsun. Kökün altındaki iki yarının yüksekliği $p + q - 2 = (p - 1) + q - 1$'dir. Bunlardan birinin yüksekliği $q$ olan mavi bir alt ağacı varsa iş biter. Aksi hâlde ikisinin de yüksekliği $p - 1$ olan kırmızı bir alt ağacı vardır ve bu ikisi kökle birlikte yüksekliği $p$ olan kırmızı bir alt ağaç oluşturur. Kök maviyse renklerin yerlerini değiştirin.
2. Bir φ-ağacının, 1. madde anlamında bir alt ağacı bir φ-ağacıdır. Çünkü alt ağacın her yolu, büyük ağacın bir yolunun parçasıdır ve büyük yolun bir çözümü küçük yolun da bir çözümüdür. Her yol için bir çözümle birlikte bir φ-ağacını sabit tutun. Yüksekliği $h_n = 2^n - 1$ olan bir ağacın, $a_i$'leri çözümler arasında ve $b_i$'leri düğümler arasında olan, uzunluğu $n$ olan bir merdiven verdiğini gösteririz.

   $n = 1$ için ağacın bir $b$ düğümü vardır. $a$, cevabı “hayır” olan çözüm olsun. O zaman $\varphi(a, b)$ yanlıştır ve bu, uzunluğu $1$ olan bir merdivendir.

   İddia $n$ için geçerli olsun ve kökü $b$ olan, yüksekliği $h_{n+1} = 2 h_n + 1$ olan bir φ-ağacı alın. $R$, “hayır” cevabının altındaki yarı olsun. Yüksekliği $2 h_n = h_n + (h_n + 1) - 1$'dir. $a$, $R$'den geçen bir yolun çözümü olsun. $R$ içindeki bir $b_s$ düğümünü, $\varphi(a, b_s)$ doğruysa kırmızıya, aksi hâlde maviye boyayın. Madde 1 gereğince iki durum vardır.

   *Yüksekliği $h_n$ olan kırmızı bir alt ağaç vardır.* Bu, bir $a_1, \dots, a_n$ ve $b_1, \dots, b_n$ merdiveni verir. $a$ ve $b$'yi öne koyun. O zaman $b_j$'ler kırmızı olduğundan bütün $j$'ler için $\varphi(a, b_j)$ doğrudur. Bütün bu çözümler $R$'den geçen yollara ait olduğundan $\varphi(a, b)$ ve $\varphi(a_i, b)$ yanlıştır. Bu, uzunluğu $n + 1$ olan bir merdivendir.

   *Yüksekliği $h_n + 1$ olan mavi bir alt ağaç vardır.* $b'$ onun kökü olsun. Bu alt ağacın, $b'$'ye verilen “evet” cevabının altındaki yarısının yüksekliği $h_n$'dir ve bir $a_1, \dots, a_n$ ve $b_1, \dots, b_n$ merdiveni verir. $a$ ve $b'$'yü sona koyun. O zaman bütün $i$'ler için $\varphi(a_i, b')$ doğrudur. Bu düğümler mavi olduğundan $\varphi(a, b_j)$ ve $\varphi(a, b')$ yanlıştır. Bu yine uzunluğu $n + 1$ olan bir merdivendir.
:::

::: solution exr:stbl-ordered-tuples
Her $n$ için $X$ içinde, verilen sıralamaya göre artan $c_1, \dots, c_n$ seçin. $a_i = c_i$ ve $b_j = (c_j, e)$ olsun. O zaman $\rho(a_i, b_j)$ ancak ve ancak $i < j$ ise doğrudur. Demek ki $z$, $e$'nin yeri olmak üzere, $x$ nesnesi ve $(x', z)$ parametresiyle $\rho$ sıralama özelliği taşır ve $T$ kararlı değildir.

Tersine, $\varphi(x, y)$ sıralama özelliği taşısın. @lem:stbl-staircases gereğince bir modelde $i \in \mathbb{N}$ için, $\varphi(a_i, b_j)$ ancak ve ancak $i < j$ ise doğru olan $a_i, b_i$ sıralıları vardır. $c_i = (a_i, b_i)$ olsun ve $\rho((x, y), (x', y'))$, $\varphi(x, y')$ formülü olsun. O zaman $\rho(c_i, c_j)$ ancak ve ancak $i < j$ ise doğrudur. $i < j$ için $\rho(c_i, c_j)$ formülü doğru ve $\rho(c_i, c_i)$ yanlış olduğundan $c_i$'ler farklıdır. Demek ki $\rho$, $c_i$'lerin sonsuz kümesi üzerinde kesin bir doğrusal sıralama tanımlar.
:::

::: solution exr:stbl-dividing-line
1. Dizi @lem:stbl-staircases gereğince vardır. $\varphi$ formülü bağımsızlık özelliği taşımaz. Demek ki öyle bir $n$ vardır ki bir modeldeki hiçbir $n$ sıralı, her $S \subseteq \{1, \dots, n\}$ için $\Psi_S$'ye karşılık gelen formülün bir çözümünün bulunması özelliğini taşımaz. Özel olarak $a_1, \dots, a_n$ sıralılarının bu özelliği yoktur, dolayısıyla bir $S$ için $\Psi_S$'nin çözümü yoktur. $S = \{1, \dots, m\}$ ise $q = m + \frac{1}{2}$ ile $b_q$ bir çözümdür, çünkü $\varphi(a_i, b_q)$ ancak ve ancak $i < m + \frac{1}{2}$ ise doğrudur.
2. $\Psi_{S_0}$'ın çözümü olmayan bir $S_0$ kümesiyle başlayın. O andaki küme $\{1, \dots, m\}$ biçiminde olmadığı sürece, içinde olmayan ve $r + 1$'i içinde olan bir $r$ vardır. $r + 1$'in yerine $r$'yi koyun. Elemanların toplamı bir azalır, dolayısıyla bu biter ve formülünün bir çözümü olan bir $\{1, \dots, m\}$ kümesiyle biter. Demek ki bir adımda çözümü olmayan bir $S$ kümesini çözümü olan bir $S'$ kümesi izler.
3. Madde 2 gereğince $\theta(y) \wedge \neg \varphi(a_r, y) \wedge \varphi(a_{r+1}, y)$ formülünün çözümü yoktur ve $\theta(y) \wedge \varphi(a_r, y) \wedge \neg \varphi(a_{r+1}, y)$'nin bir çözümü vardır. $\theta$ içindeki parametreler, $i \leq n$ ve $i \neq r, r + 1$ olan $a_i$'lerdir. $r \leq s < t \leq r + 1$ olsun. $1, \dots, r - 1, s, t, r + 2, \dots, n$ indisleri artandır. Dizi ayırt edilemezdir, dolayısıyla $a_r$ ve $a_{r+1}$ yerine $a_s$ ve $a_t$ konduğunda iki ifade de doğru kalır. Birincisi $D_t \subseteq D_s$ der. İkincisi $D_s$'nin en az bir elemanının $D_t$ içinde olmadığını söyler.
4. $\theta(y)$'yi, içindeki $a_i$ sıralıları için $w$ değişkenleriyle $\theta(y, w)$ olarak yazın. $\chi(y, (z, w))$, nesnesi $y$ ve parametresi $(z, w)$ olmak üzere $\theta(y, w) \wedge \varphi(z, y)$ olsun. Her $N$ için $r$ ile $r + 1$ arasında $s_1 > s_2 > \dots > s_N$ rasyonel sayılarını seçin. O zaman $D_{s_1} \subsetneq D_{s_2} \subsetneq \dots \subsetneq D_{s_N}$, $\chi$'nin tanımladığı kümelerden bir zincirdir. Demek ki $\chi$ kesin sıralama özelliği taşır.

$T$ kararlı değilse en az bir $\varphi$ formülü sıralama özelliği taşır. Bu adımlar gereğince ya $\varphi$ bağımsızlık özelliği taşır ya da $T$ kesin sıralama özelliği taşır. @thm:stbl-dividing-line teoreminin öbür yönü @lem:stbl-two-reasons lemmasıdır.
:::

::: solution exr:stbl-lean
İspat, test makinemizde Lean ve Mathlib ile kontrol edildi. İfadeler sonlu kümeler gerektirmez.

```lean
import Mathlib.Data.Fin.Rev

namespace F8

def Staircase {α β : Type*} (r : α → β → Prop) (n : ℕ) : Prop :=
  ∃ (a : Fin n → α) (b : Fin n → β), ∀ i j, r (a i) (b j) ↔ i < j

theorem Staircase.opposite {α β : Type*} {r : α → β → Prop} {n : ℕ}
    (h : Staircase r n) : Staircase (fun y x => r x y) n := by
  obtain ⟨a, b, h⟩ := h
  exact ⟨fun i => b i.rev, fun j => a j.rev, fun i j =>
    (h j.rev i.rev).trans Fin.rev_lt_rev⟩

theorem Staircase.of_not {α β : Type*} {r : α → β → Prop} {n : ℕ}
    (h : Staircase (fun x y => ¬ r x y) (n + 1)) : Staircase r n := by
  obtain ⟨a, b, h⟩ := h
  refine ⟨fun i => a i.rev.castSucc, fun j => b j.rev.succ, fun i j => ?_⟩
  have h₁ := h i.rev.castSucc j.rev.succ
  have h₂ : i.rev.castSucc < j.rev.succ ↔ ¬ i < j := by
    simp only [Fin.lt_def, Fin.val_castSucc, Fin.val_succ, Fin.val_rev]
    omega
  exact not_iff_not.mp (h₁.trans h₂)

end F8
```

Karşıt bağıntının merdiveni iki sırayı da sondan okur. İkinci teoremde `castSucc` son $a_i$'yi, `succ` ilk $b_j$'yi dışarıda bırakır.
:::
