---
title: "Çözümler"
source: content/D4-probabilistic-method/02-alterations/solutions.md
source_hash: "f9634b1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:altr-opening
1. $X = 0$ olan bir boyama yalnızca beklenen değer küçük olduğunda vardır. $\mathbb{E}[X] \ge 1$ olduğunda böyle bir boyama olmayabilir, ama $X \le \mathbb{E}[X]$ olan bir boyama her zaman vardır ve onarım adımı onun kötü kümeleriyle ilgilenir.
2. Çıkarılan köşe iki kümenin ortak bir köşesiyse bir köşe. Program birinci kümenin bir köşesini çıkarır ve bu köşe ikinci kümede de varsa ikinci küme için hiçbir şey çıkarmaz. En kötü durumda iki köşe çıkarır.
3. $n = 6, 7, 8$ için değerler $5.53$, $5.91$ ve $5.81$'dir, dolayısıyla $n = 7$ en iyisidir. Sınır $R(4, 4) > 5.9$, dolayısıyla $R(4, 4) \ge 6$'dır. Gerçek değer 18'dir.
:::

::: answer chk:altr-independent
1. En çok 1 olması gereken $p = 1/d$ seçiminde.
2. Burada $d = 6$'dır. Teorem $\alpha \ge 1000/12$, dolayısıyla $\alpha \ge 84$ verir. Caro ve Wei $\alpha \ge 1000/7$, dolayısıyla $\alpha \ge 143$ verir.
3. Ortak köşeyi çıkarmak iki ayrıtı da yok eder. İspat her ayrıt için bir çıkarma sayar, bu yüzden $Y$'den az köşe çıkarabilir ve sınır yine geçerlidir.
:::

::: answer chk:altr-girth
1. $K_5$'te uzunluğu 4 olan bir döngü 5 köşenin 4'ünü kullanır ve 4 köşe üzerinde 3 döngü vardır. Demek ki $5 \cdot 3 = 15$ döngü vardır. $p = 1$ ile @eq:altr-cycles-mean $(5)_4 / 8 = 120 / 8 = 15$ verir.
2. Örnek yalnızca ayrıtları sayar ve döngü başına bir ayrıt çıkarmak, bir köşeyi bütün ayrıtlarıyla çıkarmaktan ucuzdur. D3'ün ispatı $\alpha(G') < a$ koşulunu ister ve $G$'nin bağımsız kümelerini yalnızca üretilmiş bir alt çizge bağımsız tutar.
3. @lem:vcol-random-pairs lemmasını kullanan adım. Lemma, birbirinden farklı $\ell$ ikiliden oluşan bir $F$ kümesi ister; olasılık bu yüzden $p^\ell$'dir.
:::

::: answer chk:altr-dominating
1. Burada $\delta = 2$'dir, dolayısıyla sınır $30 (1 + \ln 3)/3 \approx 21.0$ ve $\gamma(C_{30}) \le 20$'dir. Gerçek değer 10, bunun yarısıdır.
2. $Y$'nin bir köşesi $X$ tarafından baskılanmaz. Baskın bir kümeden köşe çıkarmak bazı köşeleri baskılanmamış bırakabilir, oysa köşe eklemek kümeyi baskın tutar.
3. Baskılanmamış bir $w$ köşesi olduğu sürece $v = w$ seçimi için $c(w) \ge 1$'dir. Bu yüzden açgözlü seçim için $c(v) \ge 1$'dir ve bu seçim en az bir yeni köşe baskılar.
:::

::: answer chk:altr-crossing
1. $K_{3,3}$ için sınır $9 - 18 + 6 = -3$, Petersen çizgesi için $15 - 30 + 6 = -9$'dur. Demek ki iki çizgenin ikisi de düzlemsel olmadığı hâlde sınır hiçbir şey söylemez. Kısa döngüsü olmayan çizgeler @exr:altr-crossing-bipartite alıştırmasındaki daha güçlü sınırı gerektirir.
2. İki yerde. Bir kesişmenin birbirinden farklı dört ucu vardır; bu $p^4$ olasılığını verir. Ayrıca $H$'nin çizimi iyidir, dolayısıyla kesişme sayısı en az $\operatorname{cr}(H)$'dir.
3. Bütün ikililer alınırsa bir doğru üzerindeki ayrıtlar örtüşür, dolayısıyla çizim iyi olmaz. Ardışık noktalar $m = I(P, L) - \lvert L \rvert$ sayısını ve yalnızca ortak uçlarda buluşan doğru parçalarını verir.
:::

::: answer chk:altr-codes
1. $V(10, 2) = 1 + 10 + 45 = 56$. Sınır $512 / 56 \approx 9.1$'dir, dolayısıyla en az 10 kelimeli bir kod vardır.
2. Bir ayrıtın iki ucunun ikisi birden bir bağımsız kümede olamadığı gibi, yakın bir ikilinin iki kelimesi de birlikte kodda olamaz. En küçük uzaklığı $d$ olan bir kod, yakın ikililer çizgesinin bir bağımsız kümesidir.
3. $d = 1$ için $V = 1$ ve $q = 1$'dir. Demek ki $S$ bütün kelimeleri içerir, hiçbir ikili yakın değildir ve ispat $2^n$ kelime verir. En iyi kod $\{0, 1\}^n$ küpünün tamamıdır.
:::

::: answer chk:altr-limits
1. $\mathbb{E}[J] \le n^{-a}$ sınırında. $n e^{-p(a - 1)/2}$ tabanını en çok $1/n$ yapar.
2. Kalan çizge üretilmiş bir alt çizgedir. İki köşesi onda ancak ve ancak rastgele çizgede komşu ise komşudur.
3. $k = 1000$ için $k / \ln k \approx 144.8$'dir. O zaman $(k / \ln k)^{3/2} \approx 1742$ ve $(k / \ln k)^2 \approx 20\,957$ olur; ikincisi birincinin yaklaşık 12 katıdır.
:::

## Alıştırmalar

::: solution exr:altr-ramsey-k6
$n = 17, \dots, 22$ için değerler $16.24$, $16.87$, $17.34$, $17.63$, $17.69$ ve $17.45$'tir. En büyüğü $n = 21$'dedir ve $R(6, 6) > 17.69$, dolayısıyla $R(6, 6) \ge 18$ olur. $\binom{n}{6} 2^{-14}$ beklenen değeri $n = 17$ için $0.76$, $n = 18$ için $1.13$'tür. Demek ki birinci moment yöntemi $R(6, 6) > 17$ verir; bu aynı sınırdır. Erdős'ün sınırı $R(6, 6) > 8$ verir. $k = 6$ için silme hiçbir şey kazandırmaz. Kazancı, @ex:altr-ramsey-k10 örneğindeki $k = 10$ gibi daha büyük $k$ için ortaya çıkar.
:::

::: solution exr:altr-dominating-cubic
Sınır, $n$'nin $(1 + \ln 4)/4 \approx 0.597$ kesridir. Petersen çizgesinde $n = 10$ ve $\delta = \Delta = 3$'tür, dolayısıyla $\gamma \le 5.97$, yani $\gamma \le 5$, ve $\gamma \ge 10/4$, yani $\gamma \ge 3$ olur. Köşeleri $\{1, \dots, 5\}$'in 2 elemanlı alt kümeleri olarak alın; ayrık olanlar komşudur. $D = \{12, 13, 23\}$ kümesi baskındır. $D$'nin üç ikilisinin hepsiyle kesişen bir köşe $\{1, 2, 3\}$'ün iki elemanını içerir, dolayısıyla $D$'dedir. Başka her köşe $D$'nin bir ikilisinden ayrıktır. Demek ki $\gamma = 3$.
:::

::: solution exr:altr-crossing-k6
$K_6$ için sınır $15 - 18 + 6 = 3$'tür. @fig:altr-crossing (b) içindeki çizimin 3 kesişmesi vardır, dolayısıyla $\operatorname{cr}(K_6) = 3$. $K_7$ için sınır $21 - 21 + 6 = 6$'dır, oysa $H(7) = \tfrac{1}{4} \cdot 3 \cdot 3 \cdot 2 \cdot 2 = 9$'dur ve bu, $K_7$'nin kesişme sayısıdır.
:::

::: solution exr:altr-codes-15
$V(15, 4) = 1 + 15 + 105 + 455 + 1365 = 1941$. Silme sınırı $2^{14} / 1941 \approx 8.4$, dolayısıyla 9 kelimedir; açgözlü sınır $2^{15} / 1941 \approx 16.9$, dolayısıyla 17 kelimedir. $t = 2$ ile Hamming sınırı $2^{15} / V(15, 2) = 32\,768 / 121 \approx 270.8$, dolayısıyla en çok 270 kelimedir. Uzunluğu 15 ve $d = 5$ olan ikili BCH kodunun 128 kelimesi vardır.
:::

::: solution exr:altr-independent-p
1. İspattaki $S$, $X$ ve $Y$ ile $\mathbb{E}[X - Y] = np - mp^2$. $X - Y$'nin en az beklenen değer kadar olduğu bir sonuç vardır ve içteki her ayrıtın bir ucunu silmek en az $X - Y$ köşeli bir bağımsız küme bırakır.
2. $n - 2mp$ türevi $p = n/(2m)$'de sıfırdır; bu $n^2/(2m) - n^2/(4m) = n^2/(4m)$ verir. $m = nd/2$ ile bu $n/(2d)$'dir.
3. En iyi $p$, $[0, 1]$'de olmalıdır ve $n/(2m) \le 1$ ancak ve ancak $m \ge n/2$ ise sağlanır.
:::

::: solution exr:altr-hypergraph-independent
Her köşeyi $p$ olasılıkla $S$'ye koyun. $X = \lvert S \rvert$ olsun ve $Y$, $S$'nin içindeki ayrıtların sayısı olsun. Bir ayrıt $p^3$ olasılıkla $S$'nin içindedir, dolayısıyla $\mathbb{E}[X - Y] = np - mp^3$. $p = \sqrt{n/(3m)}$ alın; $m \ge n/3$ olduğundan bu en çok 1'dir. O zaman $mp^3 = mp \cdot n/(3m) = np/3$ ve $\mathbb{E}[X - Y] = \tfrac{2}{3} np$ olur. $X - Y \ge \tfrac{2}{3} np$ olan bir sonuç sabitleyin ve $S$'nin içindeki her ayrıttan bir köşe çıkarın. Kalan küme hiç ayrıt içermez ve en az $\tfrac{2}{3} n \sqrt{n/(3m)}$ köşesi vardır.
:::

::: solution exr:altr-short-cycles-count
1. 4 köşeli $\binom{n}{4}$ küme vardır ve her biri, 6 ikilisi de ayrıt olduğunda bir $K_4$ kopyası oluşturur; bunun olasılığı @lem:vcol-random-pairs gereğince $p^6$'dır.
2. 1'den geçen, uzunluğu $\ell$ olan bir döngü, birbirinden farklı köşelerden oluşan $(1, v_2, \dots, v_\ell)$ dizilerinden gelir. Bunlardan $(n - 1)^{\underline{\ell - 1}}$ tane vardır ve her döngü, her yön için bir tane olmak üzere iki diziden gelir. Her döngü $p^\ell$ olasılıkla bulunur.
3. Toplam $n (n - 1)^{\underline{\ell - 1}} p^\ell / 2 = n^{\underline{\ell}} \, p^\ell / 2$'dir. Her döngünün $\ell$ köşesi vardır, bu yüzden köşeler üzerinden toplam her döngüyü $\ell$ kez sayar. $\ell$'ye bölmek @eq:altr-cycles-mean ifadesini verir.
:::

::: solution exr:altr-greedy-steps
1. $t$ adımdan sonra kümenin $t$ köşesi vardır ve sonraki her adım, baskılanmamış $u_t$ köşenin en az birini baskılar. Demek ki bundan sonra en çok $u_t$ adım gelir.
2. Bu, @prop:altr-greedy-dominating önermesinin ispatındaki $u_{i + 1} \le u_i (1 - (\delta + 1)/n)$ eşitsizliğinin $t$ kez kullanılmasıdır.
3. $t = 21, 22, 23$ için değerler $31.94$, $31.85$ ve $31.86$'dır, dolayısıyla $t = 22$ en iyisidir ve açgözlü kümenin en çok 31 köşesi vardır. @thm:altr-dominating $10 (1 + \ln 10) \approx 33.0$ verir. $(1 - (\delta + 1)/n)^t$ içeren sınır, üstel fonksiyon içerenden biraz daha iyidir.
:::

::: solution exr:altr-crossing-bipartite
1. Bağlantılı bir çizge için @prop:planar-edge-bound yeterlidir. Aksi hâlde $n_1, \dots, n_c$ köşeli $c \ge 2$ bileşen vardır. $n_i \ge 3$ olan bir bileşenin en çok $2 n_i - 4 \le 2 n_i - 2$, $n_i \le 2$ olan bir bileşenin ise $n_i - 1 \le 2 n_i - 2$ ayrıtı vardır. Toplam en çok $2n - 2c \le 2n - 4$'tür.
2. $\operatorname{cr}(G)$ kesişmeli iyi bir çizimin her kesişmesinin bir ayrıtını çıkarın. Kalan $H$ düzlemsel çizgesinin $n$ köşesi vardır ve üçgeni yoktur. 1. madde gereğince en çok $2n - 4$ ayrıtı vardır, dolayısıyla $m - \operatorname{cr}(G) \le 2n - 4$.
3. $K_{3,3}$'te $n = 6$ ve $m = 9$'dur, dolayısıyla $\operatorname{cr} \ge 1$. $K_{4,4}$'te $n = 8$ ve $m = 16$'dır, dolayısıyla $\operatorname{cr} \ge 4$. İki sınır da gerçek değerdir.
:::

::: solution exr:altr-rich-lines
$L$ en az $r$ noktalı doğruların kümesi ve $\ell = \lvert L \rvert$ olsun. O zaman $r \ell \le I(P, L) \le 4 (n \ell)^{2/3} + 4n + \ell$, dolayısıyla $(r - 1) \ell \le 4 (n \ell)^{2/3} + 4n$ olur. $4n \ge 4 (n \ell)^{2/3}$ ise $(r - 1) \ell \le 8n$'dir ve $r - 1 \ge r/2$ olduğundan $\ell \le 16 n / r$ olur. Aksi hâlde $(r - 1) \ell \le 8 (n \ell)^{2/3}$, dolayısıyla $\ell^{1/3} \le 8 n^{2/3} / (r - 1)$ ve $\ell \le 512 n^2 / (r - 1)^3 \le 4096 n^2 / r^3$ olur. İki durumda da $\ell$ en çok toplam kadardır.
:::

::: solution exr:altr-dominating-exact
1. İspatta, $1 - p \le e^{-p}$ adımından önce $\mathbb{E}\lvert Y \rvert \le n (1 - p)^{\delta + 1}$'dir.
2. $n - n (\delta + 1)(1 - p)^\delta$ türevi, $1 - p = (\delta + 1)^{-1/\delta}$ olduğunda sıfırdır. Orada $(1 - p)^{\delta + 1} = (\delta + 1)^{-1} (1 - p)$ olur ve değer $n \bigl( 1 - (1 - p) + (1 - p)/(\delta + 1) \bigr) = n \bigl( 1 - \tfrac{\delta}{\delta + 1} (\delta + 1)^{-1/\delta} \bigr)$'dir.
3. $\delta = 3$ için bu $n (1 - 0.75 \cdot 4^{-1/3}) \approx 0.528 n$'dir; @eq:altr-dominating ise $0.597 n$ verir.
:::

::: solution exr:altr-crossing-best-p
$g(p) = m/p^2 - 3n/p^3$ olsun. O zaman $g'(p) = -2m/p^3 + 9n/p^4$ olur ve bu, $p = 9n/(2m)$'de sıfırdır. $m \ge 9n/2$ olduğunda bu $p$ en çok 1'dir. Orada
$$ g(p) = \frac{4 m^3}{81 n^2} - \frac{3n \cdot 8 m^3}{729 n^3} = \frac{36 m^3 - 24 m^3}{729 n^2} = \frac{4 m^3}{243 n^2} . $$
$4/243 \approx 1/60.75$ sabiti $1/64$'ten biraz büyüktür, ama $m \ge 4n$ yerine $m \ge 4.5 n$ gerektirir.
:::

::: hint exr:altr-unit-circles
1. $P$'nin en çok iki noktasını içeren çemberleri çıkarın. Bunlar en çok $2 \lvert C \rvert$ geliş verir. Öteki her çember üzerinde ardışık noktaları yaylarla birleştirin; böylece $k$ noktalı bir çember $k$ ayrıt verir. İki noktadan en çok iki birim çember geçer, bu yüzden her ikili en çok iki kez birleştirilir. Her ikilinin bir ayrıtını tutun: ayrıtların en az yarısı kalır ve bunlar bir çizge oluşturur. İki çember en çok iki kez buluşur ve bir noktadan birkaç yay geçebilir, bu yüzden noktaları değil yay ikililerini sayın. Kesişen bir ayrıt ikilisi iki farklı çember üzerindedir ve her çember ikilisi en çok 2 kesişen yay ikilisi verir. Demek ki çizimde en çok $2 \binom{\lvert C \rvert}{2} \le \lvert C \rvert^2$ kesişen ayrıt ikilisi vardır. Çizimin iyi olması gerekmez, ama @def:altr-crossing-number tanımından sonra anılan olgu gereğince $\operatorname{cr}(G)$ en çok bu sayıdır. Kesişme lemmasını @thm:altr-szemeredi-trotter teoreminin ispatındaki gibi uygulayın.
2. $C$ için, merkezleri $P$'nin noktaları olan $n$ birim çemberi alın. Aralarındaki uzaklık 1 olan bir ikili iki geliş verir, dolayısıyla böyle ikililerin sayısı en çok $I(P, C)/2 \le c'' n^{4/3}$'tür.
:::

::: hint exr:altr-r4k
$p = n^{-1/2}$ olsun. $K_4$ kopyalarının beklenen sayısı en çok $n^4 p^6 / 24 = n/24$'tür. $a = \lceil 4 n^{1/2} \ln n \rceil + 1$ ile $p (a - 1)/2 \ge 2 \ln n$ elde ederiz, dolayısıyla bağımsız $a$-kümelerin beklenen sayısı en çok $n^{-a}$'dır. Her $K_4$ kopyasından ve her bağımsız $a$-kümeden bir köşe silin: $n/2$'den çok köşe kalır, dolayısıyla $R(4, a) > n/2$. Sonra $a \approx 4 n^{1/2} \ln n$ bağıntısını @prop:altr-r3k önermesinin ispatındaki gibi ters çevirin; bu $n \ge c (k / \ln k)^2$ verir.
:::

::: hint exr:altr-ajtai-averaging
$N = \binom{n}{s}$ olsun. Bir köşe bu kümelerin $\binom{n - 1}{s - 1}$ tanesinde, bir ayrıt $\binom{n - 2}{s - 2}$ tanesinde, dört ucu birbirinden farklı olduğundan bir kesişme $\binom{n - 4}{s - 4}$ tanesindedir. Demek ki ortalama şunu verir:
$$ \operatorname{cr}(G) \frac{s^{\underline{4}}}{n^{\underline{4}}} \ge m \frac{s^{\underline{2}}}{n^{\underline{2}}} - 3s . $$
$s$'yi $8 n^2 / m$ yakınında alın; bu, $m \ge 8n$ olduğunda 4 ile $n$ arasındadır. $s^{\underline{4}} / n^{\underline{4}} \le (s/n)^4$ ve $s^{\underline{2}} / n^{\underline{2}} \ge \bigl( (s - 1)/n \bigr)^2$ eşitsizliklerini kullanın. $4n \le m < 8n$ durumu $\operatorname{cr}(G) \ge m - 3n$ eşitsizliğinden çıkar, çünkü o zaman $m - 3n \ge m/4 \ge m^3 / (256 n^2)$ olur.
:::

::: hint exr:altr-distinct-distances
En çok iki noktalı çemberleri çıkarın; bunlar $n(n - 1)$ gelişten en çok $2nt$ tanesini kaybettirir. Öteki her çember üzerinde ardışık noktaları birleştirin. Bir $u, v$ nokta ikilisi, ancak merkez $u v$'nin orta dikmesi üzerindeyse bir çemberin yayıyla birleştirilir. İkili $k$ kereden çok birleştirilmişse orta dikme $k$'den çok merkez içerir. Çok merkezli orta dikmelerin sayısını sınırlamak için @exr:altr-rich-lines alıştırmasını kullanın ve katlılığı yüksek olan ayrıtları silin. Kalanlar, katlılığı en çok $k$ olan ve en az $c n^2$ ayrıtlı bir çizge oluşturur. Her çember ikilisi en çok iki kez buluşur; bu yüzden, @exr:altr-unit-circles alıştırmasındaki gibi yay ikilileri sayılınca, çizimde en çok $2 \binom{nt}{2} \le (nt)^2$ kesişen ayrıt ikilisi vardır ve $\operatorname{cr}$ en çok bu sayıdır. Katlılığı en çok $k$ olan çoklu çizgeler için bir kesişme lemması, $m \ge 4kn$ olduğunda $\operatorname{cr} \ge m^3 / (64 k n^2)$ olduğunu söyler. Burada büyük $n$ için $m \ge c n^2 \ge 4kn$'dir, çünkü $k$, $n$'den çok küçüktür. Bu $n^4 / k \le c \, n^2 t^2$, dolayısıyla $t \ge c \, n / \sqrt{k}$ verir. $k$, $n^{2/5}$ yakınında alınırsa bu $t \ge c \, n^{4/5}$ verir.
:::

::: solution exr:altr-dominating-compute
`rand.NewPCG(2026, 2)` üreteciyle ve her $q$ için bir çizgeyle program şu büyüklükleri verir.

| $q$ | $\delta$ | sınır | rastgele, 20 çalıştırmanın ortalaması | açgözlü |
| --- | --- | --- | --- | --- |
| 0.02 | 2 | 279.8 | 161.8 | 67 |
| 0.05 | 10 | 123.6 | 90.2 | 33 |
| 0.10 | 25 | 65.5 | 53.0 | 20 |
| 0.20 | 58 | 34.4 | 27.9 | 11 |

İspatın söylediği gibi, rastgele yöntemin ortalaması sınırın altında kalır. Açgözlü yöntem çok daha küçük kümeler verir. Sınır yalnızca $\delta$'ya bağlıdır; rastgele bir çizgede ise derecesi düşük birkaç köşe ve derecesi daha yüksek birçok köşe vardır, bu yüzden sınır onun için gevşektir. @fig:altr-dominating-greedy aynı karşılaştırmayı gösteriyor.
:::

::: solution exr:altr-lean-complement
Mathlib'de `G.IsIndepSet s`, `s`'nin birbirinden farklı herhangi iki köşesinin `G`'de komşu olmadığını söyler; `Gᶜ.Adj u v` ise `u ≠ v` olduğunda ve `G.Adj u v` geçerli olmadığında geçerlidir. Demek ki iki özellik her ikili hakkında aynı şeyi söyler. `SimpleGraph.isClique_compl` lemması bunu ifade eder; ikinci ispat tanımları açar.

```lean
import Mathlib.Combinatorics.SimpleGraph.Clique

open SimpleGraph

variable {V : Type*} (G : SimpleGraph V) (s : Set V)

/-- An independent set of `G` is a clique of the complement `Gᶜ`, and back. -/
example : G.IsIndepSet s ↔ Gᶜ.IsClique s :=
  (isClique_compl G).symm

/-- The same fact, from the definitions. -/
example (h : G.IsIndepSet s) : Gᶜ.IsClique s := by
  intro u hu v hv huv
  exact ⟨huv, h hu hv huv⟩
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi. @thm:altr-independent gereğince $G$'nin en az $n/(2d)$ köşeli bir bağımsız kümesi vardır ve bu olgu gereğince bu küme $\overline{G}$'nin bir kliğidir.
:::
