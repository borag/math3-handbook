---
title: Çözümler
source: content/N3-real-analysis/02-open-closed/solutions.md
source_hash: "e3d8ebf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mtop-open-sets
1. $\{x_1 x_2 > 0\}$ kümesi, açık birinci bölgenin ve açık üçüncü bölgenin birleşimidir. Birinci bölgedeki bir $x$ noktasının $\min(x_1, x_2)$ yarıçaplı yuvarı bölgenin içinde kalır, üçüncü bölge için de durum aynıdır. $(1, 0)$ noktası $\{x_1 x_2 \ge 0\}$ kümesindedir ve onun çevresindeki her yuvar, $x_1 x_2 < 0$ olan $(1, -r/2)$ noktasını içerir.
2. Hayır: rasyonel bir sayının çevresindeki her aralık irrasyonel sayılar içerir. Ayrık metrikte her küme açıktır, bu yüzden $\mathbb{Q}$ açıktır.
3. $s = \sup_k |x_k| < 1$ ve $r = 1 - s$ olsun. $d_\infty(x, y) < r/2$ ise her $k$ için $|y_k| \le s + r/2$ olur, dolayısıyla $\sup_k |y_k| < 1$ olur. Yani $B(x, r/2)$ kümenin içinde kalır.
:::

::: answer chk:mtop-convergence
1. Limit $(0, 2)$'dir, çünkü $d_1(x_n, (0, 2)) = 1/n + 1/n^2 \le 2/n$. $N = 200$ seçimi işe yarar.
2. $d_\infty(x_n, 0) = 1/n$ olduğundan $x_n \to 0$ olur. Ayrıca $d_\infty(y_n, 0) = 1/n$ olduğundan $y_n \to 0$ olur.
3. Kısmi toplam $(3^n - 1)/2$'dir ve $|\tfrac{3^n - 1}{2} - (-\tfrac12)|_3 = |\tfrac{3^n}{2}|_3 = 3^{-n}$ olur. Yani limit $-\tfrac12$'dir.
:::

::: answer chk:mtop-closed-sets
1. $\mathbb{Z}$ kapalıdır ve yığılma noktası yoktur. $\{1/n\}$ kümesi kapalı değildir: tek yığılma noktası $0$'dır ve küme bu noktayı içermez. $\{0\} \cup \{1/n\}$ kümesi kapalıdır ve yığılma noktası $0$'dır.
2. $x_n$ çember üzerindeyse ve $x_n \to x$ ise her koordinat yakınsar ve $x_{n,1}^2 + x_{n,2}^2 = 1$ eşitliği limitte $x_1^2 + x_2^2 = 1$ verir.
3. $\ell^\infty$ içinde $x_n \to x$ ise her $k$ için $x_{n,k} \to x_k$ olur ve $\ge 0$ olan sayıların limiti $\ge 0$'dır. @thm:mtop-closed-sequential gereğince küme kapalıdır.
:::

::: answer chk:mtop-closure
1. İç boştur, çünkü $1/n$ çevresindeki her aralık kümenin dışında noktalar içerir. Kapanış $\{0\} \cup \{1/n\}$'dir ve sınır kapanışın kendisidir.
2. İç, delinmiş açık daire olan $0 < x^2 + y^2 < 1$ kümesidir. Kapanış, kapalı daire olan $x^2 + y^2 \le 1$ kümesidir. Sınır, orijinle birlikte $x^2 + y^2 = 1$ çemberidir.
3. Her iki küme de $A$ ve $B$'yi içerir. $\overline{A} \cup \overline{B}$ kümesi kapalıdır ve $A \cup B$'yi içerir, bu yüzden @thm:mtop-closure-limits gereğince $\overline{A \cup B}$'yi içerir. Tersine, $A$ ile kesişen her yuvar $A \cup B$ ile de kesiştiği için $\overline{A} \subseteq \overline{A \cup B}$ olur, $B$ için de aynıdır.
:::

::: answer chk:mtop-dense
1. Evet: $x < y$ için $x/\sqrt 2$ ile $y/\sqrt 2$ arasında bir $q \ne 0$ rasyonel sayısı vardır ve $q \sqrt 2$, $(x, y)$ içinde bir irrasyonel sayıdır. Evet: $x < y$ için $2^{-k} < y - x$ olacak şekilde $k$ seçin; bir $m/2^k$ katı $(x, y)$ içinde yer alır.
2. $x \in \ell^1$ için $(x_1, \dots, x_N, 0, \dots)$ kesilmiş dizisinin $x$'e $d_1$ uzaklığı $\sum_{k > N} |x_k|$'dir ve bu 0'a yakınsar. $\ell^\infty$ içinde $(1, 1, 1, \dots)$ dizisi, sonlu sayıda sıfırdan farklı terimi olan her diziye en az 1 uzaklıktadır.
3. Hayır. $n$ tam sayısı için $\tfrac12 - n = \tfrac{1 - 2n}{2}$ olur ve $1 - 2n$ tek sayı olduğundan $|\tfrac12 - n|_2 = 2$ olur. $B(\tfrac12, 1)$ yuvarı hiçbir tam sayı içermez.
:::

::: answer chk:mtop-equivalent
1. $\mathbb{R}^3$ içinde $d_1 \le 3\, d_\infty$ olduğundan $s = r/3$ işe yarar.
2. Hayır. 2-adik metrikte $2^n \to 0$ olur, olağan metrikte ise $2^n$'nin limiti yoktur. @prop:mtop-equivalent-same-open gereğince bu metrikler denk değildir.
3. $x \mapsto x^3$ dönüşümü $\mathbb{R}$'nin kesin artan bir birebir örten dönüşümüdür, süreklidir ve tersi de süreklidir. Yani ancak ve ancak $x_n^3 \to x^3$ ise $x_n \to x$ olur ve @prop:mtop-equivalent-same-open önermesinin 3. maddesi uygulanır. $|x^3 - y^3|/|x - y| = x^2 + xy + y^2$ oranı $(0, \infty)$ içindeki bütün değerleri alır, dolayısıyla metriklerin hiçbiri ötekinin sabit bir katından küçük ya da ona eşit değildir.
:::

::: answer chk:mtop-subspaces
1. Evet, çünkü $(0, 1] = [-1, 1] \cap (0, 2)$ açık bir kümenin izidir. $[0, 1]$ içinde bu $[0, 1] \cap (0, 2)$ olur, yani açıktır. $(0, 2)$ içinde ise $(0, 2) \cap [0, 1]$ olur, yani kapalıdır.
2. $1/n$ noktasının $\tfrac{1}{n} - \tfrac{1}{n+1}$ yarıçaplı yuvarı alt uzayla yalnızca $1/n$ noktasında kesişir. $0$ çevresindeki her yuvar büyük $n$ için $1/n$'yi içerir, bu yüzden $\{0\}$ açık değildir.
3. Açık kümeler, $U$ kümesi $\mathbb{R}$ içinde açıkken $\{ (x, 0) : x \in U \}$ biçimindeki kümelerdir, çünkü $B((x, 0), r)$ yuvarının eksenle kesişimi, $x$ çevresindeki $r$ yarıçaplı aralıktır.
:::

## Alıştırmalar

::: solution exr:mtop-open-closed-practice
1. $(0, 1]$ ne açıktır ne kapalıdır: 1 çevresindeki hiçbir aralık onun içinde kalmaz ve $0$ onun noktalarının limitidir. $\mathbb{Z}$ kapalıdır, açık değildir. $\{1/n\}$ ne açıktır ne kapalıdır, çünkü yığılma noktası $0$'ı içermez. İrrasyonel sayılar kümesi ne açıktır ne kapalıdır, çünkü her aralık hem rasyonel hem irrasyonel sayılar içerir.
2. $\{xy > 1\}$ açıktır, çünkü sürekli bir fonksiyonun 1'i aştığı kümedir; doğrudan da, $xy > 1$ ise yeterince yakın noktalarda çarpım 1'in üstünde kalır. Düşey çapı çıkarılmış daire, $\{x^2 + y^2 \le 1, x \ne 0\}$, ne açıktır ne kapalıdır: $(1, 0)$ onun içindedir ve yakınında dışında kalan noktalar vardır, $(0, \tfrac12)$ ise onun noktalarının limitidir. $\mathbb{Q} \times \mathbb{Q}$ ne açıktır ne kapalıdır.
3. $\{x_1 > 0\}$ açıktır: $x$ çevresindeki $x_1$ yarıçaplı yuvar onun içinde kalır. $\{x_k > 0 \text{ her } k \text{ için}\}$ ne açıktır ne kapalıdır. $x_k = 1/k$ ile @ex:mtop-open-sets içindeki gibi açık değildir. $\tfrac1n (1, 1, \dots) \to 0$ olduğundan kapalı da değildir.
:::

::: solution exr:mtop-linf-limits
1. $d_\infty(x_n, 0) = 1/n$ olduğundan $x_n \to 0$ olur.
2. Limit $x = (1, \tfrac12, \tfrac13, \dots)$'dir, çünkü $d_\infty(x_n, x) = \tfrac{1}{n+1}$.
3. Bir limit $(1, 1, 1, \dots)$ dizisinin koordinatlarına sahip olurdu, ama $d_\infty(x_n, (1, 1, \dots)) = 1$'dir. Yani limit yoktur.
4. $\ell^1$ içindeki bir limit aynı zamanda her koordinatın limiti olurdu, yani $(1, \tfrac12, \tfrac13, \dots)$ olurdu ve bu dizi $\ell^1$ içinde değildir. Yani dizinin $\ell^1$ içinde limiti yoktur.
:::

::: solution exr:mtop-closure-practice
1. İç $\emptyset$, kapanış $[0, 1]$, sınır $[0, 1]$.
2. $y - x^2$ fonksiyonu süreklidir, bu yüzden iç kümenin kendisidir, kapanış $\{y \le x^2\}$'dir ve sınır $y = x^2$ parabolüdür.
3. Her $1/m = \tfrac{1}{2m} + \tfrac{1}{2m}$ sayısı $A$ içindedir. Yığılma noktaları $1/m$ sayıları ve $0$'dır, bu yüzden kapanış $A \cup \{0\}$'dır. $A$ sayılabilir olduğundan iç boştur ve sınır $A \cup \{0\}$'dır.
4. Her küme hem açık hem kapalıdır, bu yüzden $\operatorname{int} A = \overline{A} = A$ ve $\partial A = \emptyset$.
:::

::: solution exr:mtop-boundary-closed
1. @thm:mtop-closure-limits teoreminin 4. maddesi gereğince $X \setminus \operatorname{int} A = \overline{X \setminus A}$ olur. Yani $\partial A = \overline{A} \setminus \operatorname{int} A = \overline{A} \cap \overline{X \setminus A}$, kapalı kümelerin kesişimidir. Formül $A$ için de $X \setminus A$ için de aynıdır.
2. $A$ hem açık hem kapalıysa $\overline{A} = A = \operatorname{int} A$ olur, bu yüzden $\partial A = \emptyset$. $\partial A = \emptyset$ ise $\overline{A} \subseteq \operatorname{int} A \subseteq A \subseteq \overline{A}$ olur, yani üçü de eşittir.
3. Bir yuvar $A$ içinde kalıyorsa nokta $\operatorname{int} A$ içindedir, bir yuvar $A$ ile kesişmiyorsa $\operatorname{int}(X \setminus A)$ içindedir, ikisi de olmuyorsa $\partial A$ içindedir.
4. $A = \mathbb{Q}$ için $\partial A = \mathbb{R}$ ve $\partial \mathbb{R} = \emptyset$.
:::

::: solution exr:mtop-derived-closed
1. $x$ çevresinde, $x$'ten $A$'nın sonlu sayıdaki noktalarına olan en küçük pozitif uzaklıktan küçük yarıçaplı bir yuvar, $x$ dışında $A$'nın hiçbir noktasını içermez. Yani $A' = \emptyset \subseteq A$ ve $A$ kapalıdır.
2. $x$, $A'$ kümesinin bir yığılma noktası ve $r > 0$ olsun. $B(x, r)$ yuvarı $y \in A'$ noktasını içerir ve $y$ çevresinde $B(x, r)$ içinde kalan bir yuvar @prop:mtop-limit-point-sequence gereğince $A$'nın sonsuz çoklukta noktasını içerir. Yani $x \in A'$ ve $A'$ kendi yığılma noktalarını içerir.
3. İlk formül @thm:mtop-closure-limits teoreminin 1. maddesidir. İkincisi için, $A \cup B$'nin sonsuz çoklukta noktası olan bir yuvarın $A$'dan ya da $B$'den sonsuz çoklukta noktası vardır. $x$, $A' \cup B'$ içinde değilse $x$ çevresinde $A$'nın sonlu sayıda noktasını içeren bir yuvar ve $B$'nin sonlu sayıda noktasını içeren başka bir yuvar vardır, daha küçük yuvar da $A \cup B$'nin sonlu sayıda noktasını içerir.
:::

::: solution exr:mtop-normed-ball-closure
1. Kapanış, kapalı olan $\overline{B}(x, r)$ içinde kalır. $d(x, y) = r$ ise $0 < t < 1$ için $y_t = x + t(y - x)$ noktalarında $d(x, y_t) = t r < r$ ve $d(y_t, y) = (1 - t) r \to 0$ olur. Yani $y$ kapanıştadır. İç için: $d(x, y) = r$ ise $t > 1$ olan $x + t(y - x)$ noktaları $y$'ye yakındır ve $\overline{B}(x, r)$ dışındadır, bu yüzden $y$ bir iç nokta değildir.
2. $|\cdot|_2$ değerleri $0$ ve 2'nin kuvvetleridir, bu yüzden ancak ve ancak $|x|_2 \le \tfrac12$ ise $|x|_2 < 1$ olur. Kapalı yuvarlar kapalıdır, bu yüzden $B(0, 1)$ kapalıdır ve kapanışına eşittir. $1$'i içermez, oysa $1$, $\overline{B}(0, 1)$ içindedir.
3. $d(x, y) \ge r$ olsun. $z \in B(x, r) \cap B(y, r)$ ise ultrametrik kural $d(x, y) \le \max(d(x, z), d(z, y)) < r$ verir ve bu bir çelişkidir. Yani $B(y, r)$, $B(x, r)$ ile kesişmez ve $B(x, r)$'nin tümleyeni açıktır.
:::

::: solution exr:mtop-integers-open
1. $B(n, \tfrac12) \cap \mathbb{Z} = \{n\}$ olduğundan tek noktalı her küme açıktır, bunların her birleşimi de açıktır. O zaman her tümleyen de açıktır. Tam sayıların yakınsak bir dizisinde büyük $n$ için $|x_n - x| < \tfrac12$ olur ve bu yalnızca bir tam sayı bırakır.
2. $n \mapsto 1/n$ fonksiyonu birebirdir, bu yüzden @ex:ms-metric-from-injection gereğince $d$ bir metriktir. $n$ çevresindeki $\tfrac1n - \tfrac{1}{n+1}$ yarıçaplı yuvar $\{n\}$'dir, bu yüzden her küme $\delta$ için olduğu gibi $d$ için de açıktır. Ama $d(n, n+1) \to 0$ iken $\delta(n, n + 1) = 1$'dir.
3. $\{2\} = Y \cap (1, 3)$ açıktır ve $\{2\} = Y \cap [2, 2]$ kapalıdır. Onun $Y$ içindeki tümleyeni $[0, 1)$ de o zaman kapalı ve açıktır.
:::

::: solution exr:mtop-arctan-metric
1. $\arctan$ fonksiyonu birebirdir, bu yüzden @ex:ms-metric-from-injection gereğince $d$ bir metriktir. Süreklidir ve kesin artandır, $(-\pi/2, \pi/2)$ üzerinde sürekli $\tan$ tersine sahiptir. Yani ancak ve ancak $\arctan x_n \to \arctan x$ ise $x_n \to x$ olur ve @prop:mtop-equivalent-same-open önermesinin 3. maddesi uygulanır.
2. Her $x$ ve $y$ için $d(x, y) < \pi$ iken $|x - y|$ sınırsızdır. Yani $|x - y| \le b\, d(x, y)$ eşitsizliği hiçbir $b$ için sağlanmaz.
3. $\arctan n \to \pi/2$ olduğundan $d(m, n) \to 0$ olur. $d$ için $n \to x$ olsaydı $\arctan n \to \arctan x < \pi/2$ olurdu, bu bir çelişkidir.
:::

::: solution exr:mtop-closed-lean
Mathlib'de iki olgu da vardır ve ikincisi, her `n` için geçerli olan `∀ᶠ n in atTop, x n ∈ s` özelliğini ister:

```lean
example {X : Type*} [MetricSpace X] (a : X) (r : ℝ) :
    IsClosed (Metric.closedBall a r) :=
  Metric.isClosed_closedBall

example {X : Type*} [MetricSpace X] {s : Set X} (hs : IsClosed s)
    {x : ℕ → X} {a : X} (hx : ∀ n, x n ∈ s)
    (ha : Filter.Tendsto x Filter.atTop (nhds a)) : a ∈ s :=
  hs.mem_of_tendsto ha (Filter.Eventually.of_forall hx)
```
:::

::: solution exr:mtop-binary-compute
1. Farklı iki kelime bir yerde ayrılır, orada harfler 0 ve 1'dir, bu yüzden en büyük fark 1'dir. Program $2^n (2^n - 1)/2$ çifti kontrol eder, $n = 12$ için yaklaşık $8 \cdot 10^6$.
2. $k$ yerinde $v$ ve $w_k$ farklıdır, bu yüzden $d_\infty(v, w_k) = 1$.
3. $x_1, x_2, \dots$, $\ell^\infty$ içinde noktalar olsun. $x_n$'nin her terimini 0 ve 1'in yakın olanına yuvarlayın ve $v$, yuvarlanmış $x_k$'den $k$ yerinde farklı olsun. O zaman $|v_k - x_{k,k}| \ge \tfrac12$ olur, bu yüzden her $k$ için $x_k \notin B(v, \tfrac12)$. Yani dizi, @thm:mtop-linf-not-separable ispatındaki gibi yuvarlardan biriyle kesişmez.
:::

::: solution exr:mtop-countable-base
1. $U$ açık, $x \in U$ ve $B(x, 2/m) \subseteq U$ olsun. $d(a, x) < 1/m$ olan bir $a \in D$ seçin. O zaman $x \in B(a, 1/m) \subseteq B(x, 2/m) \subseteq U$ olur. Yani $U$, $a \in D$ için $U$ içinde kalan $B(a, 1/m)$ yuvarlarının birleşimidir ve bu sayılabilir bir ailedir.
2. Tabanın boş olmayan her üyesinde bir nokta seçin. Her yuvar tabanın bir üyesini içerir, dolayısıyla seçilmiş bir nokta içerir ve seçilen noktalar sayılabilir yoğun bir küme oluşturur.
3. $X$'in sayılabilir bir tabanının $Y$ üzerindeki izleri, @prop:mtop-relatively-open gereğince $Y$'nin sayılabilir bir tabanını oluşturur ve madde 2 uygulanır.
4. $\mathbb{Q} \times (\mathbb{Q} \setminus \{0\})$ kümesi $\mathbb{R}^2$ içinde yoğundur ve eksenle kesişmez. Yani $X$'in yoğun kümesi $Y$ için bir yoğun küme vermez ve ispat taban üzerinden gider.
:::

::: solution exr:mtop-open-sets-of-r
1. Birleşimdeki her aralık $x$'i içerir, bu yüzden birleşim bir aralıktır ve açık kümelerin birleşimi olarak açıktır. $I_x$ ve $I_y$ kesişirse $I_x \cup I_y$, $U$ içinde $x$'i içeren açık bir aralıktır, bu yüzden $I_x$ içinde kalır. Aynı şekilde $I_y$ içinde kalır ve $I_x = I_y$ olur.
2. Her aralıkta bir rasyonel sayı seçmek, aralıkların kümesinden sayılabilir olan $\mathbb{Q}$'ya birebir bir fonksiyon verir. $U$'nun her $x$ noktası $I_x$ içindedir, bu yüzden $U$ bunların birleşimidir.
3. Hayır. Açık bir kare, ayrık açık dairelerin birleşimi değildir: en az iki daire gerekirdi ve kare, Bölüm 6'nın gösterdiği gibi boş olmayan iki ayrık açık kümeye ayrılamaz.
:::

::: solution exr:mtop-sequences-c0
1. $x_n \in c_0$ ve $\ell^\infty$ içinde $x_n \to x$ olsun. $\varepsilon$ verildiğinde $d_\infty(x_n, x) < \varepsilon/2$ olacak şekilde $n$ seçin, sonra $k \ge K$ için $|x_{n,k}| < \varepsilon/2$ olacak şekilde $K$ seçin. O zaman $k \ge K$ için $|x_k| < \varepsilon$ olur, yani $x \in c_0$.
2. Sonlu sayıda sıfırdan farklı terimi olan rasyonel sayı dizileri sayılabilir bir küme oluşturur. $x \in c_0$ ve $\varepsilon$ verildiğinde $k > K$ için $|x_k| < \varepsilon$ olacak şekilde $K$ seçin ve $k \le K$ için $x_k$'ye uzaklığı $\varepsilon$'dan az olan rasyonel $q_k$ sayıları seçin. O zaman $d_\infty(x, q) < \varepsilon$ olur.
3. $X$'in alt kümelerinin $\chi_S$ gösterge fonksiyonları ikişer ikişer 1 uzaklıktadır. Sonsuz bir $X$ kümesi $\mathbb{N}$'nin bir kopyasını içerir, bu yüzden @cor:card-power-nat-uncountable gereğince sayılamaz çoklukta alt kümesi vardır. O zaman @thm:mtop-linf-not-separable ispatı işler.
:::

::: solution exr:mtop-cantor-set
1. Her $C_n$ kapalı aralıkların sonlu birleşimidir, bu yüzden kapalıdır ve $C$ kapalı kümelerin kesişimidir. $C_n$ kümesi $3^{-n}$'den uzun hiçbir aralık içermez, bu yüzden $C$ hiçbir aralık içermez.
2. $x \in C$ ve $r > 0$ olsun. $3^{-n} < r$ olacak şekilde $n$ seçin. $x$ noktası $C_n$'nin $3^{-n}$ uzunluğundaki bir aralığındadır ve bu aralığın iki ucu da $C$ içindedir. Bunlardan biri $x$'ten farklıdır ve $B(x, r)$ içindedir.
3. $x$'in üç tabanındaki ilk $n$ basamağı, $x$'i içeren $C_n$ aralığını belirler. Orta üçte birleri çıkarmak, bir yerde 1 basamağı gerektiren sayıları çıkarmaktır. $\{0, 1\}^{\mathbb{N}}$ kümesinden $(b_k)$'yi $\sum 2 b_k 3^{-k}$'ye götüren dönüşüm birebirdir ve görüntüsü $C$'dir, bu yüzden @thm:cantor-diagonal gereğince $C$ sayılamazdır.
:::

::: solution exr:mtop-derived-sets
1. $A' = \{0\} \cup \{1/m : m \ge 1\}$, $A^{(2)} = \{0\}$ ve $A^{(3)} = \emptyset$.
2. Bütün $n_i \ge 1$ için $1/n_1 + \dots + 1/n_k$ toplamlarının kümesi. Türev kümesi, $k - 1$ terimli bu tür toplamların kümesi ile 0'dır ve tümevarım $A^{(k)} = \{0\}$ verir.
3. $A_k$, madde 2'deki gibi bir küme olsun ve $[0, \tfrac12]$ içinde kalacak şekilde ölçeklensin; $A = \bigcup_k (k + A_k)$ olsun. O zaman $A^{(j)}$ kümesi $k$ noktasını ancak ve ancak $k \ge j$ ise içerir, bu yüzden her $A^{(j)}$ boş değildir ve hiçbir nokta hepsinde birden yer almaz.
:::

::: solution exr:mtop-cantor-bendixson
1. $x \in F \setminus P$ olsun. $x$ çevresindeki bir aralık $F$ ile sayılabilir bir kümede kesişir ve uçları rasyonel olan daha küçük bir $J$ aralığı $x$'i içerir ve aynısını yapar. Böyle $J$ aralıkları sayılabilir çokluktadır ve $F \setminus P$, sayılabilir $F \cap J$ kümelerinin birleşimi içinde kalır.
2. $F$'nin bir yoğunlaşma noktası $F$'nin bir yığılma noktasıdır, bu yüzden kapalı olan $F$ içindedir. $x$, $P$'nin bir yığılma noktasıysa, $x$ çevresindeki her yuvar $P$'nin bir noktası çevresinde bir yuvar içerir, bu yüzden $F$'nin sayılamaz çoklukta noktası vardır; yani $P$ kapalıdır. $x \in P$ ise ve $B(x, r)$, $P$ ile yalnızca $x$'te kesişseydi, $B(x, r) \cap F$ kümesi $\{x\}$ ile madde 1 gereğince sayılabilir olan $B(x, r) \cap (F \setminus P)$ kümesinin birleşiminde kalırdı, bu bir çelişkidir.
3. $F = P \cup (F \setminus P)$.
:::

::: solution exr:mtop-perfect-uncountable
1. İçi $P$ ile kesişen, uzunluğu en çok 1 olan kapalı bir $I_\emptyset$ aralığıyla başlayın. $I_s$ verildiğinde, içi $P$'nin bir $x$ noktasıyla kesişir ve bu nokta yalıtılmış değildir, bu yüzden iç, $P$'nin iki farklı $y$ ve $z$ noktasını içerir. $I_s$ içinde, $y$ ve $z$'yi içeren ve uzunlukları en çok $2^{-|s| - 1}$ olan ayrık kapalı aralıklar seçin.
2. $\sigma$ boyunca aralıklar iç içe ve kapalıdır, uzunlukları 0'a yakınsar, bu yüzden iç içe aralıklar özelliği (@prop:reals-nested-intervals) gereğince tek bir $f(\sigma)$ noktasında kesişirler. Her biri $P$'nin bir noktasını içerir ve bu noktalar $f(\sigma)$'ya yakınsar, $P$ kapalı olduğundan $f(\sigma) \in P$ olur. $\sigma \ne \tau$ ilk olarak $n$ yerinde ayrılıyorsa $f(\sigma)$ ve $f(\tau)$ ayrık aralıklarda yer alır.
3. Madde 2 ve @thm:cantor-diagonal gereğince $P$ sayılamazdır. Sayılamaz bir kapalı küme, @exr:mtop-cantor-bendixson gereğince mükemmel bir küme ile sayılabilir bir kümenin birleşimidir ve mükemmel parça boş değildir, bu yüzden böyle bir kopya içerir.
:::
