---
title: Çözümler
source: content/D7-extremal-combinatorics/04-regularity-lemma/solutions.md
source_hash: "18fdf30c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:szrl-opening
1. $20^3 \cdot 0.5^3 = 1000$.
2. Gruplar iki kopya olduğunda köşegendeki iki eleman $\frac{20 \cdot 19}{400} = 0.95$, öbür ikisi 0'dır. Bir grup olduğunda yalnız bir eleman vardır: $\frac{40 \cdot 19}{1600} = 0.475$. Bu değer matrisin bütünü için doğru, dört bloğun her biri için yanlıştır.
3. Hayır. $(v, v)$ hücreleri beyazdır, çünkü bir çizgede ilmek yoktur. $s$ köşeli bir grup için eleman en çok $\frac{s(s-1)}{s^2} = 1 - \frac{1}{s}$ olur.
:::

::: answer chk:szrl-regular-pairs
1. $d(A, B) = \frac{4}{16} = \frac{1}{4}$. Bir $ab$ ayrıtı için $X = \{a\}$ ve $Y = \{b\}$ olsun. Her iki küme de köşelerin dörtte birini içerir ve $d(X, Y) = 1$ ile $\frac{1}{4}$ arasındaki fark $\frac{3}{4} > \frac{1}{4}$ olur.
2. $\lvert A_i \rvert \, \lvert B_j \rvert \, d(A_i, B_j) = e(A_i, B_j)$ eşitliği vardır. Bütün $i$ ve $j$ üzerinden toplam $e(A, B)$ olur, çünkü her $(a, b)$ ikilisi tek bir $A_i \times B_j$ çarpımında bulunur. $\lvert A \rvert \, \lvert B \rvert$ ile bölün.
3. Burada $(d - \varepsilon) \lvert Y \rvert = 0.55 \cdot 200 = 110$ ve $\lvert Y \rvert \ge 0.05 \cdot 1000 = 50$ olur. @lem:szrl-degrees gereğince 50'den az köşenin $Y$ içinde 110'dan az komşusu vardır. 40 köşeli bir küme fazla küçüktür ve lemma hiçbir şey söylemez.
:::

::: answer chk:szrl-energy
1. Dört ağırlığın hepsi $\frac{1}{4}$'tür, bu yüzden enerji $\frac{1}{4} (0.04 + 0.36 + 0.36 + 0.04) = 0.2$ olur. Çizgenin yoğunluğu $0.4$'tür ve bir parçanın enerjisi $0.16$'dır.
2. Bir tanıkta $X = V_i$ ya da $Y = V_j$ olabilir. O zaman $V_i \setminus X$ ve $V_j \setminus Y$ kümelerinden biri boştur ve yalnızca iki blok vardır. İkisi birden olamaz, çünkü $d(V_i, V_j)$ kendisinden farklı değildir.
3. $A = B = V$ için @eq:szrl-energy-pair gereğince $q(\mathcal{P}) - d(V, V)^2$ farkı, $(d(V_i, V_j) - d(V, V))^2$ çarpanını taşıyan terimlerin toplamıdır. Bu fark ancak ve ancak, $i = j$ de içinde olmak üzere bütün $d(V_i, V_j)$ yoğunlukları $d(V, V)$'ye eşitse 0'dır.
:::

::: answer chk:szrl-regularity
1. En çok $\varepsilon^{-5} = 10^5$ adım.
2. Her bölüntünün enerjisi en çok yoğunlukların ağırlıklı ortalaması kadardır, bu da $d(V, V) = \frac{1}{2}$'dir. Bir parçalı bölüntünün enerjisi $\frac{1}{4}$'tür. O hâlde $s \varepsilon^5 \le \frac{1}{2} - \frac{1}{4}$ olur.
3. Bütün parçaların $\frac{n}{200}$ köşesi vardır, bu yüzden $\beta = 0.005$ olur. Her ikilinin ağırlığı $\frac{1}{k^2}$'dir, bu yüzden bölüntü $0.01$-düzenlidir. @prop:szrl-cleaning gereğince pay en çok $0.005 + 0.01 + 0.05 = 0.065$, yani $\%6.5$ olur.
:::

::: answer chk:szrl-bounds
1. $k_1 = 2 \cdot 2^3 = 16$ ve $k_2 = 16 \cdot 2^{17} = 2^{21} = 2\,097\,152$.
2. $n + (n - 1) + \dots + 1 = \frac{n(n+1)}{2}$ ayrıt vardır, bu yüzden yoğunluk $\frac{n+1}{2n}$'dir. Limit $\frac{1}{2}$'dir.
3. Çizgenin 48 köşesi, her parçanın 4 köşesi vardır. Bir parça ikilisinin ağırlığı $\left( \frac{4}{48} \right)^2 = \frac{1}{144}$'tür, bu yüzden 12 sıralı ikilinin ağırlığı $\frac{12}{144} = \frac{1}{12}$ olur.
:::

::: answer chk:szrl-weak
1. $4^4 = 256$ parça ve 4 dikdörtgen.
2. $X_i = V_i \cap X$ ve $Y_j = V_j \cap Y$ olsun. $\varepsilon$-düzenli bir $(V_i, V_j)$ ikilisi için $e(X_i, Y_j)$ ve $d(V_i, V_j) \lvert X_i \rvert \lvert Y_j \rvert$ sayıları arasındaki fark en çok $\varepsilon \lvert V_i \rvert \lvert V_j \rvert$ olur. Büyük kümeler için bu, tanımın kendisidir. $\lvert X_i \rvert < \varepsilon \lvert V_i \rvert$ ya da $\lvert Y_j \rvert < \varepsilon \lvert V_j \rvert$ ise her iki sayı da 0 ile $\lvert X_i \rvert \lvert Y_j \rvert \le \varepsilon \lvert V_i \rvert \lvert V_j \rvert$ arasındadır. Bu hataların toplamı en çok $\varepsilon n^2$'dir. Öbür ikililerin her birinin hatası en çok $\lvert V_i \rvert \lvert V_j \rvert$'dir, bunların hepsi birlikte en çok $\varepsilon n^2$ eder.
3. $X = Y = V$ için toplam $\sum_{i,j} d(V_i, V_j) \lvert V_i \rvert \lvert V_j \rvert = \sum_{i, j} e(V_i, V_j) = e(V, V)$ olur.
:::

::: answer chk:szrl-quasirandom
1. $\hom(K_2, G) = 2m$ ve $\hom(K_3, G) = 6t$.
2. Üçü de sağlanmaz. Köşe sayısı $N = 2n$ olsun. (a) için $X = Y$ bir taraf olsun: $e(X, Y) = 0$ ve $\frac{1}{2} n^2 = \frac{N^2}{8}$ olur. (c) için, aynı taraftaki iki köşenin $n$ ortak komşusu vardır, farklı taraflardaki iki köşenin ise hiç ortak komşusu yoktur. Bu yüzden $\hom(C_4, K_{n,n}) = 2n^2 \cdot n^2 = \frac{N^4}{8}$ olur, ama (c) $\frac{N^4}{16}$ ister. (e) için, en küçük özdeğer $-n = -\frac{N}{2}$'dir.
3. Bütün derecelerin toplamında: $\sum_w d(w) = 2e(G_n) = pn^2 + o(n^2)$. Bu eşitlik olmadan (d) yalnızca derecelerin karelerinin toplamını verir.
:::

::: answer chk:szrl-computing
1. Burada $d = \frac{1}{k}$ ve $d^2 b = \frac{1}{k}$ olur. $u = v$ olan $k$ terim $1 - \frac{1}{k}$, öbür $k(k-1)$ terim $\frac{1}{k}$'dir. O hâlde $\sigma(A, B) = (k - 1) + (k - 1) = 2(k-1)$ olur.
2. $\frac{\varepsilon^5}{4} \ge 0.02$ için, yani $\varepsilon \ge 0.08^{1/5} \approx 0.603$ için.
3. Düzenlilik iki kümenin sırasına bağlı değildir, çünkü $d(X, Y) = d(Y, X)$ olur. Bu yüzden testi geçen bir ikili her iki sırada da düzenlidir. $(X, Y)$, $(V_i, V_j)$ için bir tanıksa $(Y, X)$ de $(V_j, V_i)$ için bir tanıktır ve enerjideki büyüme aynıdır.
:::

## Alıştırmalar

::: solution exr:szrl-three-densities
Her köşenin 3 komşusu vardır, bu yüzden $d(V, V) = \frac{24}{64} = \frac{3}{8}$ olur. $A$ ile $B$ arasında $15$, $26$, $37$, $48$ (fark 4), $45$ ve $18$ (8 modunda fark $\pm 1$) ayrıtları vardır. O hâlde $d(A, B) = \frac{6}{16} = \frac{3}{8}$ olur. $15$, $18$, $45$, $48$ ikililerinin dördü de ayrıttır, bu yüzden $d(\{1, 4\}, \{5, 8\}) = 1$ olur.

İki küçük küme $A$'nın ve $B$'nin köşelerinin yarısını içerir ve yoğunluklar arasındaki fark $\frac{5}{8}$'dir. Bu yüzden büyüklükler için $\varepsilon \le \frac{1}{2}$, fark için $\varepsilon < \frac{5}{8}$ gerekir. Bu ikili, bütün $\varepsilon \le \frac{1}{2}$ değerleri için bir tanıktır.
:::

::: solution exr:szrl-complement
1. Ayrık $X$ ve $Y$ için $\lvert X \rvert \lvert Y \rvert$ ikilinin her biri iki çizgenin yalnız birinde ayrıttır. Bu yüzden tümleyendeki yoğunluk $\bar d(X, Y) = 1 - d(X, Y)$ olur. O zaman bütün $X \subseteq A$ ve $Y \subseteq B$ için $\lvert \bar d(X, Y) - \bar d(A, B) \rvert = \lvert d(X, Y) - d(A, B) \rvert$ olur ve aynı kümelerin test edilmesi gerekir.
2. $V = \{1, 2\}$ olsun ve $G$'nin hiç ayrıtı olmasın. Bütün yoğunluklar 0'dır, bu yüzden $(V, V)$ her $\varepsilon > 0$ için $\varepsilon$-düzenlidir. Tümleyen $K_2$'dir ve $d(V, V) = \frac{2}{4} = \frac{1}{2}$ olur. $X = Y = \{1\}$ için yoğunluk 0'dır. O hâlde $(V, V)$ tümleyende hiçbir $\varepsilon < \frac{1}{2}$ için $\varepsilon$-düzenli değildir. Bunun nedeni, $(v, v)$ ikililerinin iki çizgenin hiçbirinde ayrıt olmamasıdır.
:::

::: solution exr:szrl-single-vertices
Her ağırlık $\frac{1}{n^2}$'dir ve her yoğunluk bir ayrıt için 1, öbür durumda 0'dır. Ayrıt olan $2m$ sıralı ikili vardır, bu yüzden enerji $\frac{2m}{n^2}$ olur. Tek köşelerden oluşan bölüntü her bölüntünün bir inceltmesidir, bu yüzden @lem:szrl-energy-pair gereğince hiçbir enerji bundan büyük değildir.

4-döngü için $\frac{2m}{n^2} = \frac{8}{16} = \frac{1}{2}$ olur. Bir parçanın yoğunluğu $\frac{1}{2}$, enerjisi $\frac{1}{4}$'tür. Karşılıklı köşelerden oluşan iki ikili için yoğunluklar $0, 1, 1, 0$ ve enerji $\frac{1}{4} \cdot 2 = \frac{1}{2}$ olur. Tek köşelerin enerjisi de $\frac{1}{2}$'dir.
:::

::: solution exr:szrl-sparse-pair
$X \subseteq A$ ve $Y \subseteq B$ kümeleri $\lvert X \rvert \ge \varepsilon \lvert A \rvert$ ve $\lvert Y \rvert \ge \varepsilon \lvert B \rvert$ koşullarını sağlasın. O zaman şu geçerlidir:
$$ 0 \le d(X, Y) \le \frac{e(A, B)}{\lvert X \rvert \, \lvert Y \rvert} \le \frac{d(A, B)}{\varepsilon^2} \le \varepsilon . $$
Ayrıca $0 \le d(A, B) \le \varepsilon^3 \le \varepsilon$ olur. $[0, \varepsilon]$ içindeki iki sayı arasındaki fark en çok $\varepsilon$'dur.

$d(A, B) \ge 1 - \varepsilon^3$ için ayrıt olmayan $(x, y)$ ikililerini sayın. Bunların payı $(A, B)$ için $1 - d(A, B) \le \varepsilon^3$, $(X, Y)$ için $1 - d(X, Y)$'dir. Aynı argüman her iki payın da $[0, \varepsilon]$ içinde olduğunu gösterir.
:::

::: solution exr:szrl-slicing-constants
1. $d(A, B) = \rho^2 = \frac{1}{64} = \varepsilon^3$. @exr:szrl-sparse-pair gereğince ikili $\frac{1}{4}$-düzenlidir.
2. $A_0$, $A'$'nın köşelerinin $\frac{1}{8} \cdot 2 = \frac{1}{4}$ kadarını içerir ve $B_0$, $B'$'nün dörtte birini içerir. O hâlde $d(A', B') = \frac{1}{16}$ olur. $(A_0, B_0)$ ikilisinin yoğunluğu 1'dir ve ikili $\varepsilon = \frac{1}{4}$ için yeterince büyüktür. $1 - \frac{1}{16} > \frac{1}{4}$ olduğundan bu ikili bir tanıktır. $\alpha = \frac{1}{2}$ ile lemma yalnızca $(A', B')$ ikilisinin $\frac{1}{2}$-düzenli olduğunu garanti eder. Demek ki parametrenin kötüleşmesi gerekir.
3. $\rho = \varepsilon^{3/2} = s^{-3}$ olsun ve $\lvert A \rvert = \lvert B \rvert$, $\rho \lvert A \rvert$ ve $\alpha \lvert A \rvert$ tam sayı olacak şekilde bir sayı olsun. Yoğunluk $\rho^2 = \varepsilon^3$'tür, bu yüzden $(A, B)$ $\varepsilon$-düzenlidir. $A' \supseteq A_0$ ve $B' \supseteq B_0$ kümelerinin payı $\alpha$ olsun. O zaman $A_0$'ın $A'$ içindeki payı $t = \frac{\rho}{\alpha} = \frac{\varepsilon^{3/2}}{\alpha} \le \sqrt{\varepsilon} \le \frac{1}{2}$ olur ve aynısı $B'$ içindeki $B_0$ için de geçerlidir. Yoğunluklar $d(A_0, B_0) = 1$ ve $d(A', B') = t^2$'dir. Aralarındaki fark $1 - t^2 \ge \frac{3}{4} > t$ olur. O hâlde $(A', B')$ $t$-düzenli değildir. Lemmadaki $\varepsilon' = \frac{\varepsilon}{\alpha}$ sayısının yerine $\frac{\varepsilon^{3/2}}{\alpha}$ konamaz.
:::

::: solution exr:szrl-random-pair
1. $X \subseteq A$ ve $Y \subseteq B$ kümelerinin her birinin en az $\varepsilon k$ köşesi olsun. O zaman $d(X, Y)$, değerleri 0 ve 1, beklenen değeri $p$ olan $N = \lvert X \rvert \lvert Y \rvert \ge \varepsilon^2 k^2$ bağımsız rastgele değişkenin ortalamasıdır. @thm:hoeffding gereğince şu geçerlidir:
$$ P \Big( \lvert d(X, Y) - p \rvert > \frac{\varepsilon}{2} \Big) \le 2 \exp \Big( -2N \cdot \frac{\varepsilon^2}{4} \Big) \le 2 e^{-\varepsilon^4 k^2/2} . $$
En çok $2^k \cdot 2^k = 4^k$ tane $(X, Y)$ ikilisi vardır ve $(A, B)$ bunlardan biridir. Bu yüzden en az $1 - 2 \cdot 4^k e^{-\varepsilon^4 k^2/2}$ olasılıkla bütün bu yoğunluklar $p - \frac{\varepsilon}{2}$ ile $p + \frac{\varepsilon}{2}$ arasındadır. O zaman bunların herhangi ikisi arasındaki fark en çok $\varepsilon$ olur ve $(A, B)$ $\varepsilon$-düzenlidir.
2. Burada $\frac{\varepsilon^4 k^2}{2} = \frac{10^{-4} \cdot 7.84 \cdot 10^8}{2} = 39\,200$ ve $k \log 4 < 28\,000 \cdot 1.3863 < 38\,817$ olur. Başarısızlık olasılığı en çok $2 e^{-383}$'tür, bu da $0.01$'den çok daha küçüktür.
:::

::: solution exr:szrl-variance
1. $(u, v)$ ikilisi $w_{ij} = \lvert V_i \rvert \lvert V_j \rvert / n^2$ olasılıkla $V_i \times V_j$ içindedir. O hâlde @eq:szrl-density-mean gereğince $\mathbb{E}[Z_{\mathcal{P}}] = \sum_{i,j} w_{ij} \, d(V_i, V_j) = d(V, V)$ ve $\mathbb{E}[Z_{\mathcal{P}}^2] = q(\mathcal{P})$ olur. Varyans $\mathbb{E}[Z^2] - \mathbb{E}[Z]^2$'dir.
2. @eq:szrl-energy-pair eşitliğini $n^2$ ile bölün ve $\mathcal{P}$'nin bütün parça ikilileri üzerinden toplayın. Sonuç $q(\mathcal{Q}) = q(\mathcal{P}) + \mathbb{E}[(Z_{\mathcal{Q}} - Z_{\mathcal{P}})^2]$ olur. Her iki taraftan $d(V, V)^2$ çıkarın ve madde 1'i kullanın.
3. $\frac{2m}{n^2} = d(V, V) = \mathbb{E}[Z_{\mathcal{P}}]$ olduğundan $\frac{2m}{n^2} - q(\mathcal{P}) = \mathbb{E}[Z_{\mathcal{P}} (1 - Z_{\mathcal{P}})]$ olur. $Z_{\mathcal{P}}$'nin bütün değerleri $[0, 1]$ içindedir, bu yüzden bu ifade ancak ve ancak her $d(V_i, V_j)$ yoğunluğu 0 ya da 1 ise 0'dır. $d(V_i, V_i)$ yoğunluğu 1'den küçüktür, çünkü $(v, v)$ ikilileri ayrıt değildir. O hâlde parçaların içinde ayrıt yoktur ve iki farklı parça arasında ya bütün ayrıtlar vardır ya da hiç ayrıt yoktur. $G$ çizgesi, parçaların kümesi üzerindeki bir çizgede her köşenin yerine bir bağımsız küme konarak elde edilir.
:::

::: solution exr:szrl-unequal-parts
1. İki tek köşeden oluşan bir ikili her $\varepsilon > 0$ için $\varepsilon$-düzenlidir. Öbür sıralı ikililer $W$'yi içerir. Bunların sayısı $1 + 2(k-1) = 2k - 1$'dir. $k \ge \frac{2}{\varepsilon}$ için $2k - 1 < 2k \le \varepsilon k^2$ olur.
2. $w = \lvert W \rvert = n - (k - 1) \ge \frac{3n}{4}$ olsun ve $W_1$ ile $W_2$, $W$'nin iki kopyadaki kısımları olsun. Her kopyanın $\frac{n}{2}$ köşesi vardır, bu yüzden $\lvert W_1 \rvert \ge w - \frac{n}{2} \ge w - \frac{2}{3} w = \frac{w}{3}$ ve aynı yolla $\lvert W_2 \rvert \ge \frac{w}{3}$ olur. $W_1$ ile $W_2$ arasında ayrıt yoktur, bu yüzden $d(W_1, W_2) = 0$ olur. Öte yandan şu geçerlidir:
$$ d(W, W) = \frac{\lvert W_1 \rvert^2 + \lvert W_2 \rvert^2 - w}{w^2} \ge \frac{1}{2} - \frac{1}{w} \ge \frac{1}{2} - \frac{1}{30} = \frac{7}{15} > \frac{1}{3} . $$
O hâlde $(W, W)$ $\frac{1}{3}$-düzenli değildir. Ağırlığı $\frac{w^2}{n^2} \ge \frac{9}{16} > \frac{1}{3}$'tür, bu yüzden $\mathcal{P}$ $\frac{1}{3}$-düzenli değildir.

İkililerin sayısına bakan bir ölçüt, büyük parça hakkında hiçbir şey söylemediği hâlde bu bölüntüyü büyük $k$ için kabul ederdi. Farklı büyüklükte parçalar için ağırlıklar gereklidir. Dengeli bir bölüntüde bütün ikililerin ağırlığı neredeyse aynıdır ve saymak yeterlidir.
:::

::: solution exr:szrl-sparse-graphs
1. $2m \le \varepsilon^3 n^2$ ise $d(V, V) \le \varepsilon^3$ olur. @exr:szrl-sparse-pair gereğince $(V, V)$ ikilisi $\varepsilon$-düzenlidir ve $\{V\}$ bölüntüsünün yalnız bu ikilisi vardır. $m \le n^{1.9}$ için $\frac{2m}{n^2} \le 2 n^{-0.1}$ olur ve $n^{0.1} \ge \frac{2}{\varepsilon^3}$ ise bu en çok $\varepsilon^3$'tür.
2. $n \ge k$ için her parçanın en az $\lfloor \frac{n}{k} \rfloor \ge \frac{n}{2k}$ köşesi vardır. Bu yüzden farklı parçalardan oluşan her ikilinin yoğunluğu en çok şudur:
$$ \frac{m}{(n/2k)^2} \le 4k^2 \, n^{-0.1} . $$
$k$ ve $\delta$ sabit, $n$ büyük olduğunda bu $\delta$'dan küçüktür, bu yüzden indirgenmiş çizgenin ayrıtı yoktur. Lemma bize yalnızca çizgenin az ayrıtı olduğunu söyler, bunu da önceden biliyorduk. $o(n^2)$ ayrıtlı bir çizgenin yapısı yoğunluklarla görülemez.
:::

::: solution exr:szrl-four-cycles
1. $c(u, v)$ ortak komşuların sayısı, $d(w)$ derece olsun. @eq:szrl-hom-c4 ve Cauchy ile Schwarz eşitsizliğinin iki kez kullanılması şunu verir:
$$ \begin{aligned} \hom(C_4, G) = \sum_{u, v} c(u, v)^2 &\ge \frac{1}{n^2} \Big( \sum_{u, v} c(u, v) \Big)^2 = \frac{1}{n^2} \Big( \sum_w d(w)^2 \Big)^2 \\ &\ge \frac{1}{n^2} \Big( \frac{(2m)^2}{n} \Big)^2 = \frac{(d n^2)^4}{n^4} = d^4 n^4 . \end{aligned} $$
2. $\hom(C_4, G)$ ile sayılan ve birebir olmayan bir $u, x, v, y$ dönüşümünde $u = v$ ya da $x = y$ olur, çünkü komşu köşelerin görüntüleri farklıdır. $u = v$ için $u$, $x$ ve $y$'nin her biri için en çok $n$ seçenek, yani en çok $n^3$ dönüşüm vardır. Aynısı $x = y$ için de geçerlidir. O hâlde en az $d^4 n^4 - 2n^3$ dönüşüm birebirdir.
3. Burada $d = \frac{5000}{10^4} = \frac{1}{2}$ olur. En az $\frac{10^8}{16} - 2 \cdot 10^6 = 4\,250\,000$ etiketli 4-döngü vardır. Her 4-döngü 8 kez sayılır, bu yüzden bunlardan en az $531\,250$ tane vardır. $K_{50,50}$ içinde bir 4-döngü, her tarafta iki köşe ile verilir. Bunların sayısı $\binom{50}{2}^2 = 1225^2 = 1\,500\,625$'tir.
:::

::: solution exr:szrl-paley-17
1. Sıfırdan farklı kareler $1, 2, 4, 8, 9, 13, 15, 16$'dır. Derece 8'dir. @thm:srg-paley gereğince komşu köşelerin $\frac{17 - 5}{4} = 3$ ortak komşusu, öbür ikililerin $\frac{17 - 1}{4} = 4$ ortak komşusu vardır. $u$'yu sabit tutalım: bir $v = u$ köşesi, 8 komşu ve 8 başka köşe vardır. O hâlde $\hom(C_4, P(17)) = 17 \cdot (8^2 + 8 \cdot 3^2 + 8 \cdot 4^2) = 17 \cdot 264 = 4488$ olur.
2. Özdeğerler, bir kez $8$ ve her biri sekiz kez olmak üzere $\frac{-1 \pm \sqrt{17}}{2}$'dir. Son ikisinin kareleri $\frac{9 \mp \sqrt{17}}{2}$'dir ve dördüncü kuvvetlerinin toplamı $\frac{2(81 + 17)}{4} = 49$ olur. Bütün dördüncü kuvvetlerin toplamı $8^4 + 8 \cdot 49 = 4096 + 392 = 4488$'dir.
3. Özdeğerler, bir kez $\frac{n-1}{2}$ ve her birinin katlılığı $\frac{n-1}{2}$ olmak üzere $\frac{-1 \pm \sqrt{n}}{2}$'dir. Son ikisinin kareleri $\frac{n + 1 \mp 2 \sqrt{n}}{4}$'tür ve dördüncü kuvvetlerinin toplamı şudur:
$$ \frac{2 \big( (n+1)^2 + 4n \big)}{16} = \frac{n^2 + 6n + 1}{8} . $$
$\frac{n-1}{2}$ ile çarpın ve $\left( \frac{n-1}{2} \right)^4$ ekleyin. $n = 17$ için bu $4096 + \frac{16 \cdot 392}{16} = 4488$ eder.
4. $\frac{17 \cdot 8}{2} = 68$ ayrıt vardır, her ayrıt 3 üçgende bulunur ve her üçgenin 3 ayrıtı vardır. O hâlde 68 üçgen vardır. (b) ile bulunan sayı $\frac{4913}{48} \approx 102$'dir. Bu küçük $n$ için $o(n^3)$ hatası hâlâ büyüktür. $P(n)$'nin üçgenlerinin kesin sayısı $\frac{1}{3} \cdot \frac{n(n-1)}{4} \cdot \frac{n-5}{4} = \frac{n(n-1)(n-5)}{48}$'dir ve bunun $\frac{n^3}{48}$ sayısına oranı 1'e yakınsar.
:::

::: solution exr:szrl-wrong-eigenvalues
1. Her derece $\frac{n}{2} - 1$'dir, bu yüzden $2e(G_n) = \frac{n^2}{2} - n$ olur.

(a) sağlanmaz: $X$ ve $Y$ iki kopyanın köşe kümeleri olsun. O zaman $e(X, Y) = 0$ ve $p \lvert X \rvert \lvert Y \rvert = \frac{n^2}{8}$ olur.

(d) sağlanmaz: farklı kopyalardaki iki köşenin ortak komşusu yoktur. Böyle $\frac{n^2}{2}$ sıralı ikili vardır ve her birinin katkısı $\frac{n}{4}$'tür. O hâlde toplam en az $\frac{n^3}{8}$'dir.

(e) sağlanmaz: $K_s$'nin özdeğerleri bir kez $s - 1$ ve $-1$'dir. O hâlde $\lambda_1 = \lambda_2 = \frac{n}{2} - 1$ olur. (e)'nin ilk koşulu sağlanır, ama $\lambda_2$ $o(n)$ değildir.

(c) sağlanmaz: dördüncü kuvvetlerin toplamı $2 \left( \frac{n}{2} - 1 \right)^4 + (n - 2) = \frac{n^4}{8} + o(n^4)$'tür ve (c) $\frac{n^4}{16}$ ister.

2. $s = \frac{n}{3}$ olsun. Her parça üzerinde sabit olan, değerleri $x_1, x_2, x_3$ olan özvektörler arıyoruz. Parça 1'in bir köşesinde matris $s (x_2 + x_3)$ verir. $x = (1, 1, 1)$ için özdeğer $2s = \frac{2n}{3}$'tür. $x_1 + x_2 + x_3 = 0$ olan sıfırdan farklı her $x$ için özdeğer $-s = -\frac{n}{3}$'tür ve bu vektörlerin boyutu 2'dir. Öbür $n - 3$ özdeğer 0'dır; bunların vektörlerinin her parça üzerindeki toplamı 0'dır. O hâlde $n > 3$ için $\lambda_2 = 0$ olur. Yoğunluk doğrudur, çünkü $2 e(T_n) = n \cdot \frac{2n}{3}$ olur. Ama bir $X = Y$ parçası için $e(X, Y) = 0$ ve $\frac{2}{3} \lvert X \rvert \lvert Y \rvert = \frac{2 n^2}{27}$ olur. O hâlde çizgeler kuazi rastgele değildir. (e)'de mutlak değerler önemlidir ve $\lvert \lambda_n \rvert = \frac{n}{3}$ $o(n)$ değildir. Dördüncü kuvvetlerin toplamı $\frac{16 + 1 + 1}{81} n^4$'tür, bu da (c)'deki $\frac{16}{81} n^4$ değerinden büyüktür.
:::

::: solution exr:szrl-compute-energy
`Hidden` fonksiyonunun ikinci sonucundan gizli grupların listesini oluşturun ve enerjisini hesaplayın. Sonra bütün köşeleri içeren bir parçadan oluşan listeyle başlayın ve her `Greedy` çağrısından önce parça sayısını ve enerjiyi yazdırın.

1. Yoğunluk $0.4257$'dir ve gizli grupların enerjisi $0.2653$'tür. Adımlar şunları verir:

| adım | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| parça | 1 | 4 | 5 | 7 | 9 | 11 | 13 |
| enerji | 0.1812 | 0.2164 | 0.2360 | 0.2521 | 0.2551 | 0.2608 | 0.2641 |

Üç adımdan sonra enerji, olası büyümenin yüzde $\frac{0.2521 - 0.1812}{0.2653 - 0.1812} \approx 84$ kadarına ulaşmıştır. O anda en büyük dört parçanın 60, 56, 56 ve 34 köşesi vardır.

2. Olasılığı $0.5$ olan bir grup için yoğunluk $0.5032$'dir ve enerjiler şunlardır:

| adım | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| parça | 1 | 4 | 6 | 8 | 10 | 12 | 14 |
| enerji | 0.2532 | 0.2550 | 0.2559 | 0.2566 | 0.2575 | 0.2582 | 0.2589 |

Enerji, ilk adımdan başlayarak her adımda $0.002$'den az büyür. Madde 1'de ilk adım $0.035$ verir. Program yine de kesecek bir şey bulur, çünkü $\eta = 0.02$, 240 köşeli rastgele bir çizge için biraz fazla küçüktür. $(V, V)$ ikilisi için $\sigma(V, V) / n^3$ oranı $0.0240$'tır. $\eta = 0.03$ ile ikili testi geçer ve bölüntü bir parçada kalır.
:::

::: solution exr:szrl-lean-energy
Mathlib, `P.energy G` değerini *farklı* parçalardan oluşan sıralı ikililer üzerinden $d(A, B)^2$ toplamının parça sayısının karesine bölümü olarak tanımlar. Bu yüzden $(V_i, V_i)$ ikilileri eksiktir ve bütün ikililerin ağırlığı aynıdır. Bu, dengeli bölüntülere uyar. Sınır `Finpartition.energy_le_one` ile verilir.

Metindeki enerji için her kareyi üstten 1 ile sınırlar ve ağırlıkları toplarız.

```lean
import Mathlib

open Finset

variable {V : Type*} [DecidableEq V] [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
  (P : Finpartition (univ : Finset V))

/-- The energy of Mathlib is at most 1. -/
example : P.energy G ≤ 1 := P.energy_le_one G

/-- The energy of the text, with the weights `|A| |B| / n²`. -/
def textEnergy : ℚ :=
  ∑ A ∈ P.parts, ∑ B ∈ P.parts,
    (#A * #B / (Fintype.card V : ℚ) ^ 2) * G.edgeDensity A B ^ 2

theorem textEnergy_le_one [Nonempty V] : textEnergy G P ≤ 1 := by
  have hn : (Fintype.card V : ℚ) ≠ 0 := by
    exact_mod_cast Fintype.card_ne_zero
  have hsum : ∑ A ∈ P.parts, (#A : ℚ) = Fintype.card V := by
    rw [← Finset.card_univ]
    exact_mod_cast P.sum_card_parts
  calc textEnergy G P
      ≤ ∑ A ∈ P.parts, ∑ B ∈ P.parts, (#A * #B / (Fintype.card V : ℚ) ^ 2) := by
        refine sum_le_sum fun A _ => sum_le_sum fun B _ => ?_
        refine mul_le_of_le_one_right (by positivity) ?_
        exact pow_le_one₀ (G.edgeDensity_nonneg A B) (G.edgeDensity_le_one A B)
    _ = (∑ A ∈ P.parts, (#A : ℚ)) * (∑ B ∈ P.parts, (#B : ℚ)) /
          (Fintype.card V : ℚ) ^ 2 := by
        rw [sum_mul_sum, sum_div]
        exact sum_congr rfl fun A _ => (sum_div _ _ _).symm
    _ = 1 := by
        rw [hsum]
        field_simp
```
:::

::: solution exr:szrl-several-graphs
1. $q_t$, $G_t$ çizgesi için enerji olsun ve $Q(\mathcal{P}) = q_1(\mathcal{P}) + \dots + q_r(\mathcal{P})$ olsun. O zaman $0 \le Q(\mathcal{P}) \le r$ olur. $\{V\}$ ile başlayın. $\mathcal{P}$ bölüntüsü en az bir $G_t$ için $\varepsilon$-düzenli değilse, bu çizge için @lem:szrl-energy-boost ile verilen inceltmeyi alın. $q_t$ enerjisi $\varepsilon^5$'ten fazla büyür ve @lem:szrl-energy-pair gereğince öbür enerjiler düşmez. O hâlde $Q$ $\varepsilon^5$'ten fazla büyür ve en çok $S = \lfloor r \varepsilon^{-5} \rfloor$ adım vardır. Sonunda bölüntü bütün $G_t$ için $\varepsilon$-düzenlidir. $k_0 = 1$ ve $k_{s+1} = k_s 2^{k_s + 1}$ ile parça sayısı en çok $M(\varepsilon, r) = k_S$ olur. Adım sayısı için sınır, bir çizge için olan sınırın $r$ katıdır.
2. $n = 2\ell$ çift olsun, $V$ kümesi $\ell$ sabit köşe ikilisine bölünmüş olsun ve herhangi iki köşeyi, bütün seçimler bağımsız olmak üzere, $\frac{1}{2}$ olasılıkla birleştirin.

*Bir parçalı bölüntü.* $\eta = \frac{1}{200}$ ile @ex:szrl-random-graph gereğince, 1'e yakınsayan bir olasılıkla bütün $e(X, Y)$ sayılarının $\frac{1}{2} \lvert X \rvert \lvert Y \rvert$ sayısından farkı en çok $\left( \frac{1}{200} + \frac{1}{n} \right) n^2$ olur. $\lvert X \rvert, \lvert Y \rvert \ge \frac{n}{4}$ için $d(X, Y)$ yoğunluğunun $\frac{1}{2}$'den farkı en çok $16 \left( \frac{1}{200} + \frac{1}{n} \right)$, $d(V, V)$'nin farkı ise en çok $\frac{1}{200} + \frac{1}{n}$'dir. Bunların toplamı büyük $n$ için $\frac{17}{200} + \frac{17}{n} < \frac{1}{4}$ olur. O hâlde $\{V\}$ $\frac{1}{4}$-düzenlidir.

*İkililerden oluşan bölüntü.* $A \ne B$ köşe ikililerinden ikisi olsun. $\varepsilon = \frac{1}{4}$ için tek köşeler $X$ ve $Y$ kümeleri olarak yeterince büyüktür. Olası dört ayrıtın hepsi birden var değilse ve hepsi birden eksik değilse, yoğunluğu 0 olan $X$, $Y$ kümeleri ve yoğunluğu 1 olan başkaları vardır. Bu iki yoğunluktan birinin $d(A, B)$'den farkı en az $\frac{1}{2}$'dir. O hâlde $(A, B)$ yalnızca $\frac{2}{16} = \frac{1}{8}$ olasılıkla $\frac{1}{4}$-düzenlidir. $N = \binom{\ell}{2}$, sırasız $\{A, B\}$ ikililerinin sayısı olsun. Düzenli olanların beklenen sayısı $\frac{N}{8}$'dir. Markov eşitsizliği gereğince bunların en az $\frac{N}{2}$ tanesinin düzenli olması olasılığı en çok $\frac{1}{4}$'tür. O hâlde en az $\frac{3}{4}$ olasılıkla bunların $\frac{N}{2}$'den fazlası düzenli değildir. Bunların her iki sıradaki ağırlığı şundan büyüktür:
$$ 2 \cdot \frac{N}{2} \cdot \frac{4}{n^2} = \frac{\ell (\ell - 1)}{2} \cdot \frac{1}{\ell^2} = \frac{1}{2} \Big( 1 - \frac{1}{\ell} \Big) \ge \frac{1}{4} $$
Buradaki son eşitsizlik $\ell \ge 2$ için geçerlidir. Büyük $n$ için her iki olay pozitif bir olasılıkla birlikte gerçekleşir, bu yüzden her iki özelliği de taşıyan bir $G_1$ çizgesi vardır.

$G_2$, aynı köşeler üzerinde hiç ayrıtı olmayan çizge olsun. Her bölüntü $G_2$ için düzenlidir. O hâlde $G_1$ için $\{V\}$ bölüntüsüne ve $G_2$ için ikililerden oluşan bölüntüye izin vardır, ama bunların ortak inceltmesi $G_1$ için $\frac{1}{4}$-düzenli değildir.
:::

::: solution exr:szrl-equitable-refinement
1. $n \ge k_0$ olsun. Köşeleri, $\mathcal{A}$'nın parçaları art arda gelecek şekilde bir sıraya yazın ve sırayı @lem:szrl-equalize ispatındaki gibi $k_0$ bloğa kesin. $\mathcal{A}$'nın bir parçasının içinde kalmayan bir blok, yeni bir parçanın başladığı en çok $m_0 - 1$ yerden birini içerir. O hâlde böyle blokların sayısı $m_0 \le \varepsilon k_0$ sayısından azdır.
2. $\mathcal{P}_s$, $k = k_s \le n$ parçalı dengeli bir bölüntü olsun ve $\varepsilon k^2$'den fazla sıralı ikilinin $\varepsilon$-düzenli olmadığını varsayalım. @thm:szrl-equitable ispatındaki gibi bunların ağırlığı $\frac{\varepsilon}{4}$'ten fazladır ve @lem:szrl-energy-boost, en çok $k \, 2^{k+1}$ parçalı ve enerjisi $\frac{\varepsilon^5}{4}$'ten fazla büyümüş bir inceltme verir. $\mathcal{Q}$, bunun $\mathcal{A}$ ile ortak inceltmesi olsun. @lem:szrl-energy-pair gereğince enerji düşmez. Parça sayısı en çok $\ell = m_0 \, k \, 2^{k+1}$ olur.
3. $c = \lceil 32 \varepsilon^{-5} \rceil$, $k_{s+1} = c \, m_0 \, k_s \, 2^{k_s + 1}$, $S = \lfloor 8 \varepsilon^{-5} \rfloor$ ve $M = k_S$ olsun. $n \ge M$ olsun. Madde 1'deki bölüntüyle başlayın. $\mathcal{P}_s$'nin $\varepsilon k_s^2$'den fazla düzensiz sıralı ikilisi varsa ve $s < S$ ise, $\mathcal{Q}$'ya $K = k_{s+1} = c \ell \le M \le n$ ile @lem:szrl-equalize sonucunu uygulayın. Yeni $\mathcal{P}_{s+1}$ bölüntüsü dengelidir ve metindeki gibi şu geçerlidir:
$$ q(\mathcal{P}_{s+1}) > q(\mathcal{P}_s) + \frac{\varepsilon^5}{4} - \frac{4}{c} \ge q(\mathcal{P}_s) + \frac{\varepsilon^5}{8} . $$
Lemmanın ispatı gereğince $\mathcal{P}_{s+1}$'in $\ell$'den az parçası $\mathcal{Q}$'nun bir parçasının içinde kalmaz. Öbürlerinin hepsi $\mathcal{A}$'nın parçalarının içindedir. Ayrıca $\ell = \frac{K}{c} \le \frac{\varepsilon^5}{32} K \le \varepsilon K$ olur. O hâlde her $\mathcal{P}_s$ bölüntüsü $\mathcal{A}$ ile ilgili özelliği taşır. Süreç hiçbir $s \le S$ için durmasaydı, $\mathcal{P}_S$'nin enerjisi $S \frac{\varepsilon^5}{8} + \frac{\varepsilon^5}{4} > 1$ değerinden büyük olan bir inceltmesi olurdu, bu ise olanaksızdır. O hâlde süreç en çok $M$ parçayla durur.
:::

::: solution exr:szrl-half-graph-count
1. $\varepsilon = \frac{1}{16}$ olsun. @prop:szrl-half-graph ispatı gereğince şu geçerlidir:
$$ \lvert I \rvert > n - 4 \varepsilon n - k = \frac{3n}{4} - k \ge \frac{3n}{4} - \frac{n}{8} = \frac{5n}{8} , $$
ve aynısı $J$ için de geçerlidir. Her ikisi de $\{1, \dots, n\}$ kümesinin alt kümesidir, bu yüzden $\lvert I \cap J \rvert > \frac{5n}{4} - n = \frac{n}{4}$ olur. Her $x \in I \cap J$ için $P$, $a_x$'in parçası ve $Q$, $b_x$'in parçası olsun. İspat, $(P, Q)$'nun $\frac{1}{16}$-düzenli olmadığını gösterir. Aynı $(P, Q)$ ikilisini veren bütün $x$'ler $a_x \in P$ koşulunu sağlar, bu yüzden bunlardan en çok $\lvert P \rvert$ tane vardır. Bölüntü dengelidir, bu yüzden $\lvert P \rvert \le \frac{2n}{k} + 1 \le \frac{2n}{k} + \frac{n}{8k} = \frac{17n}{8k}$ olur. O hâlde farklı $(P, Q)$ ikililerinin sayısı şundan büyüktür:
$$ \frac{n}{4} \cdot \frac{8k}{17n} = \frac{2k}{17} > \frac{k}{9} . $$
2. $r = \frac{k}{2}$ olsun ve $\{1, \dots, n\}$ kümesini, artan sırada, her birinde $\frac{n}{r}$ sayı olan $r$ tane $T_1, \dots, T_r$ aralığına bölün. $A_i = \{a_x : x \in T_i\}$ ve $B_i = \{b_x : x \in T_i\}$ olsun. Bunlar aynı büyüklükte $k$ parçadır. İki $A_i, A_j$ kümesinden ya da iki $B_i, B_j$ kümesinden oluşan ikililerin ayrıtı yoktur. $i < j$ için $(A_i, B_j)$ ikilisinde bütün ayrıtlar vardır, $i > j$ için hiç ayrıt yoktur. Bütün bu ikililer her $\varepsilon > 0$ için $\varepsilon$-düzenlidir. Geriye $r$ tane $(A_i, B_i)$ ikilisi kalır, her iki sırada bunlar $k$ sıralı ikilidir.
3. Uzunlukları arasındaki fark en çok 1 olan $T_i$ aralıkları alın. Düzensiz sıralı ikililer, $(A_i, B_i)$ ve $(B_i, A_i)$ biçimindeki $k$ ikilinin arasındadır ve büyük $n$ için bunların ağırlığı yaklaşık $k \cdot \frac{1}{k^2} = \frac{1}{k}$'dir. O hâlde $k > \frac{1}{\varepsilon}$ ise ve $n$ büyükse bölüntü $\varepsilon$-düzenlidir. En küçük $k > \frac{1}{\varepsilon}$ çift sayısı en çok $\frac{1}{\varepsilon} + 2$'dir. Bu, @prop:szrl-tower içindeki kuleden çok daha küçüktür. Yarı çizge, düzensiz ikililerin gerekli olduğunu gösterir, ama çok sayıda parçanın gerekli olduğunu göstermez.
:::

::: solution exr:szrl-bipartite
$d_n = d(A_n, B_n) = p + o(1)$ olsun.

*(a), (b)'yi gerektirir.* Bütün $c(u, v)^2$ değerlerinin toplamı, $u, v \in A_n$, $x, y \in B_n$ olan ve $ux$, $vx$, $uy$ ve $vy$'nin ayrıt olduğu $(u, v, x, y)$ dörtlülerinin sayısıdır. $\delta_n n^2$, (a)'daki en büyük değer olsun. @thm:szrl-quasirandom ispatındaki gibi dört koşulun yerine birbiri ardına $p$ çarpanını koyarız. Öbür iki köşenin değerleri sabitken her değiştirme toplamı en çok $\delta_n n^2$ kadar değiştirir ve bu iki köşe için $n^2$ seçenek vardır. O hâlde toplam en çok $p^4 n^4 + 4 \delta_n n^4$ olur.

*(b), (c)'yi gerektirir.* $y \in B_n$ için $d(y)$ onun derecesi olsun. O zaman şu geçerlidir:
$$ \sum_{u, v} c(u, v) = \sum_{y \in B_n} d(y)^2 \ge \frac{1}{n} \, e(A_n, B_n)^2 = p^2 n^3 + o(n^3) . $$
(b) ile birlikte bundan şu çıkar:
$$ \sum_{u, v} \big( c(u, v) - p^2 n \big)^2 \le p^4 n^4 - 2 p^2 n \cdot p^2 n^3 + p^4 n^4 + o(n^4) = o(n^4) . $$
$n^2$ tane $(u, v)$ ikilisi vardır ve Cauchy ile Schwarz eşitsizliği (c)'yi verir.

*(c), (d)'yi gerektirir.* $\sigma(A_n, B_n) \le \sum_{u, v} \lvert c(u, v) - p^2 n \rvert + n^2 \cdot \lvert p^2 - d_n^2 \rvert \, n = o(n^3)$ olur. O hâlde $0 < \varepsilon \le 1$ olan sabit $\varepsilon$ ve büyük $n$ için bu en çok $\frac{\varepsilon^5}{4} n^3$'tür. @prop:szrl-codegree-test madde 1 gereğince ikili $\varepsilon$-düzenlidir. $\varepsilon > 1$ için her ikili öyledir.

*(d), (a)'yı gerektirir.* $0 < \varepsilon \le 1$ olsun ve $n$, ikili $\varepsilon$-düzenli olacak kadar büyük olsun. $X \subseteq A_n$ ve $Y \subseteq B_n$ olsun. Her iki kümenin de en az $\varepsilon n$ köşesi varsa, $e(X, Y)$ ile $d_n \lvert X \rvert \lvert Y \rvert$ arasındaki fark en çok $\varepsilon \lvert X \rvert \lvert Y \rvert \le \varepsilon n^2$ olur. Kümelerden biri daha küçükse her iki sayı da 0 ile $\varepsilon n^2$ arasındadır. O hâlde (a)'daki değer büyük $n$ için en çok $\varepsilon n^2 + \lvert d_n - p \rvert n^2 \le 2 \varepsilon n^2$ olur. Bu her $\varepsilon$ için geçerlidir, bu yüzden değer $o(n^2)$'dir.
:::

::: solution exr:szrl-common-neighbors
1. Bir $y \in B$ köşesi, $\lvert N(y) \cap A \rvert^2$ sıralı $(u, v)$ ikilisinin ortak komşusudur. Cauchy ile Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \sum_{u, v \in A} c(u, v) = \sum_{y \in B} \lvert N(y) \cap A \rvert^2 \ge \frac{1}{b} \, e(A, B)^2 = \frac{(dab)^2}{b} = d^2 a^2 b . $$
2. $S^+$, bütün $c(u, v) - d^2 b$ sayıları arasından pozitif olanların toplamı, $S^-$ ise negatif olanların mutlak değerlerinin toplamı olsun. $c(u, v) \le (d^2 + \theta) b$ olan ikililerin her birinin $S^+$'ya katkısı en çok $\theta b$'dir. Sayısı en çok $\theta a^2$ olan öbür ikililerin her birinin katkısı en çok $b$'dir. O hâlde $S^+ \le 2 \theta a^2 b$ olur. Madde 1 gereğince $S^- \le S^+$ olur. O hâlde $\sigma(A, B) = S^+ + S^- \le 4 \theta a^2 b = \frac{\varepsilon^5}{4} a^2 b$ olur ve @prop:szrl-codegree-test, $(A, B)$'nin $\varepsilon$-düzenli olduğunu söyler.
3. $u \in A$ için $Y_u = N(u) \cap B$ olsun. $Y = B$ ile @lem:szrl-degrees gereğince $2 \gamma a$'dan az $u$ köşesi $\big\lvert \lvert Y_u \rvert - db \big\rvert \le \gamma b$ eşitsizliğini sağlamaz. Bunlar $2 \gamma a^2$'den az sıralı $(u, v)$ ikilisinde yer alır. Şimdi $u$ bu eşitsizliği sağlasın.

$\lvert Y_u \rvert \ge \gamma b$ olsun. $Y = Y_u$ ile @lem:szrl-degrees gereğince, $2 \gamma a$'dan az sayıda köşe dışında bütün $v$ köşeleri için $c(u, v) = \lvert N(v) \cap Y_u \rvert$ sayısının $d \lvert Y_u \rvert$'dan farkı en çok $\gamma \lvert Y_u \rvert \le \gamma b$ olur. $d \lvert Y_u \rvert$'nun $d^2 b$'den farkı da en çok $d \gamma b \le \gamma b$'dir. O hâlde $\lvert c(u, v) - d^2 b \rvert \le 2 \gamma b$ olur.

$\lvert Y_u \rvert < \gamma b$ olsun. O zaman bütün $v$ için $0 \le c(u, v) \le \lvert Y_u \rvert < \gamma b$ ve $0 \le d^2 b \le db \le \lvert Y_u \rvert + \gamma b < 2 \gamma b$ olur. O hâlde fark bütün $v$ için en çok $2 \gamma b$'dir.

Hepsi birlikte $2 \gamma a^2 + a \cdot 2 \gamma a = 4 \gamma a^2$ sayısından az istisna vardır.

4. $N$, $c(u, v) > (d^2 + \theta) b$ olan sıralı ikililerin sayısı olsun. $N \le \theta a^2$ ise madde 2 gereğince $(A, B)$ $\varepsilon$-düzenlidir. $N > \theta a^2$ olsun ve $(A, B)$'nin $\gamma = \frac{\varepsilon^5}{64} = \frac{\theta}{4}$ ile $\gamma$-düzenli olduğunu varsayalım. Madde 3 gereğince en çok $4 \gamma a^2 = \theta a^2$ ikili için $c(u, v) > d^2 b + 2 \gamma b = \left( d^2 + \frac{\theta}{2} \right) b$ olur. O hâlde $N \le \theta a^2$ olur, bu bir çelişkidir.
:::
