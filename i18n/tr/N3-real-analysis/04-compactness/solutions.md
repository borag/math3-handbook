---
title: Çözümler
source: content/N3-real-analysis/04-compactness/solutions.md
source_hash: "504572a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cpt-covers
1. $n \ge 1$ için $(-1, n)$ aralıkları $[0, \infty)$ kümesini örter. Bunlardan sonlu sayıda tanesinin birleşimi $(-1, N)$ olur ve bu birleşim $N$'yi içermez. $n \ge 2$ için $(1/n, 1)$ aralıkları $(0, 1)$ kümesini örter. Bunlardan sonlu sayıda tanesinin birleşimi $(1/N, 1)$ olur ve bu birleşim $1/(2N)$'yi içermez.
2. $L$ kümesi @prop:cpt-closed-bounded gereğince kapalıdır. Bu yüzden $K \cap L$, $X$ içinde kapalı bir kümedir ve kompakt $K$ kümesinin içinde yer alır. @prop:cpt-closed-subset gereğince bu küme kompakttır.
3. Hayır. $1/n$ noktaları, kümede olmayan $0$'a yakınsar. Bu yüzden küme kapalı değildir ve @prop:cpt-closed-bounded gereğince kompakt da değildir. $1$ noktası, $1/1$ olarak zaten kümededir. $0$ noktası eklenince küme kompakt olur. Bir açık örtüde $0$'ı içeren bir $U$ üyesi ve $1$'i içeren bir $V$ üyesi vardır. O zaman $U$, yeterince büyük her $n$ için $1/n$'yi içerir ve $V$, yeterince büyük her $n$ için $1 + 1/n$'yi içerir. Sonlu sayıda başka üye kalan noktaları örter.
:::

::: answer chk:cpt-sequential
1. $x_n = n$ dizisinin yakınsak bir alt dizisi yoktur, çünkü bir alt dizinin terimleri ikişer ikişer en az $1$ uzaklıktadır. $\mathbb{Z}$ içindeki bir dizi yalnızca belli bir yerden itibaren sabit olduğunda yakınsar. Yani $\mathbb{Z}$ içindeki bir dizinin, ancak ve ancak bir değeri sonsuz kez alıyorsa yakınsak bir alt dizisi vardır.
2. Terimler birim çember üzerindedir. Birim çember $\mathbb{R}^2$ içinde kapalı ve sınırlıdır. @prop:cpt-rm-sequential gereğince bir alt dizi çemberin bir noktasına yakınsar. Çember kapalı olduğu için limit çember üzerindedir (@thm:mtop-closed-sequential).
3. Yakınsak bir alt dizi bir Cauchy dizisidir, bu yüzden yeterince büyük indisli iki terimi arasındaki uzaklık $\delta$'dan küçüktür. Oysa dizinin terimleri ikişer ikişer en az $\delta$ uzaklıktadır. Bu yüzden bu mümkün değildir.
:::

::: answer chk:cpt-totally-bounded
1. $d_\infty$ için $B(s, \tfrac14)$ yuvarı, kenarı $\tfrac12$ olan açık bir karedir. Her koordinatta $0.2$, $0.5$ ve $0.8$ merkezli, uzunluğu $\tfrac12$ olan açık aralıklar $[0, 1]$'i örter. Bu yüzden $a, b \in \{0.2, 0.5, 0.8\}$ olan $9$ tane $(a, b)$ noktası bir $\tfrac14$-ağı oluşturur. Daha az nokta yetmez: $i, j \in \{0, 1, 2\}$ için $(i/2, j/2)$ biçimindeki $9$ nokta ikişer ikişer en az $\tfrac12$ uzaklıktadır, bu yüzden yarıçapı $\tfrac14$ olan hiçbir yuvar bunlardan ikisini içermez. Dolayısıyla $N([0, 1]^2, \tfrac14) = 9$.
2. $A$ tümüyle sınırlı ve $\varepsilon > 0$ olsun. $A$'nın sonlu bir $(\varepsilon/2)$-ağı olan $S$'yi alın. $A$'nın kapanışındaki her $y$ noktası için $d(y, a) < \varepsilon/2$ olan bir $a \in A$ vardır ve $a$ için $d(a, s) < \varepsilon/2$ olan bir $s \in S$ vardır. Böylece $d(y, s) < \varepsilon$ olur ve $S$, kapanışın sonlu bir $\varepsilon$-ağıdır.
3. $n \mapsto 2^{-n}$ dönüşümü, bu uzaydan $\mathbb{R}$ içindeki $2^k$, $k \in \mathbb{Z}$, kuvvetlerinin kümesi üzerine bir izometridir. $k \ge 1$ olmak üzere $n = -k$ için $d(n, 0) = 2^k - 1$ bulunur. Bu yüzden uzay sınırlı değildir ve tümüyle sınırlı da değildir. $\{ n \ge 0 \}$ parçası tümüyle sınırlıdır, çünkü görüntüsü $[0, 1]$ içindedir.
:::

::: answer chk:cpt-equivalence
1. İspat $\mathbb{R}$'nin kompakt olduğunu varsayar ve bu varsayım yanlıştır. $x_n = n$ için her $y \in \mathbb{R}$ noktasının, en çok iki terim içeren $B(y, 1)$ yuvarı vardır. Bu yuvarlar $\mathbb{R}$'yi örter. Sonlu bir alt örtü yalnızca sonlu sayıda terim içerirdi, bu yüzden böyle bir alt örtü yoktur.
2. $\tfrac16$ sayısı. $x \le \tfrac12$ için $[0, 1]$ içindeki $B(x, \tfrac16)$ yuvarı $[0, \tfrac23)$ içindedir. $x \ge \tfrac12$ için $(\tfrac13, 1]$ içindedir. Daha büyük bir sayı olmaz, çünkü $\tfrac12$ merkezli ve yarıçapı $\tfrac16$'den büyük bir yuvar $\tfrac13$ ve $\tfrac23$ noktalarını içerir.
3. $\ell^2$ uzayının kapalı birim yuvarı tam ve sınırlıdır, ama @ex:cpt-l2-ball-not-tb gereğince kompakt değildir. Ayrık metrikli $\mathbb{N}$ kümesi başka bir örnektir. $(0, 1)$ aralığı tümüyle sınırlıdır ve kompakt değildir, çünkü tam değildir.
:::

::: answer chk:cpt-heine-borel
1. $d_1$ için $\mathbb{R}^5$ uzayının kapalı birim yuvarı kapalı ve sınırlıdır, bu yüzden kompakttır. $1 \le d_2(x, 0) < 2$ halkası, kendi noktalarının limiti olan $d_2(x, 0) = 2$ noktalarını içermez, bu yüzden kapalı değildir ve kompakt değildir. Grafik sınırlıdır, ama $|y| \le 1$ olan $(0, y)$ noktaları grafiğin noktalarının limitidir ve grafik üzerinde değildir. Bu yüzden grafik kapalı değildir ve kompakt değildir.
2. Küme $\ell^2$ içinde kapalıdır, çünkü limitler $|x_n| \le 2^{-n}$ eşitsizliklerini korur, tıpkı @prop:cpt-hilbert-cube önermesinin ispatındaki gibi. Tümüyle sınırlılık için @prop:cpt-hilbert-cube önermesinin ispatı, $\sum_{n > N} 1/n^2$ yerine $\sum_{n > N} 4^{-n}$ ile çalışır. @cor:cpt-closed-totally-bounded gereğince küme kompakttır.
3. Cantor kesişim teoremi (@thm:cmpl-cantor-intersection), çapları $0$'a yakınsayan, iç içe, boş olmayan kapalı kümeler ister. Açık küplerle kesişim boş olabilir, $(0, 1/n)$ aralıkları bunu gösterir.
:::

::: answer chk:cpt-products
1. $F_{n+1}$ kümesinin bir noktasında $x_1 = \dots = x_{n+1} = 0$ olur, bu yüzden nokta $F_n$ içindedir. Her $F_n$ kümesi $0$'ı ve $e^{(n+1)}$'i içerir. Kesişimin bir noktasının bütün terimleri $0$'dır, bu yüzden kesişim $\{0\}$'dır.
2. $e^{(k)}$ noktalarından herhangi ikisi arasındaki uzaklık $\sqrt 2$'dir. Bu yüzden yarıçapı $\tfrac12$ olan bir yuvar bunlardan en çok birini içerir ve $G_n$ içindeki farklı noktalardan oluşan hiçbir dizi yakınsamaz. Yani $G_n$'nin kendi dışında yığılma noktası yoktur ve kapalıdır. Her $G_n$ birim yuvarın içindedir, $G_{n+1} \subseteq G_n$ ve $e^{(k)} \notin G_{k+1}$ olduğundan kesişim boştur. $G_n$ kümeleri kompakt olmadığı için bu, @cor:cpt-nested-compact ile çelişmez.
3. $0, 0, 0, \dots$ ile $1, 1, 1, \dots$ arasındaki uzaklık $\sum_{n \ge 1} 2^{-n} = 1$'dir. Yalnızca $n$'inci yerde farklı olan iki dizi arasındaki uzaklık $2^{-n}$'dir.
:::

::: answer chk:cpt-cantor-set
1. $\tfrac14 = 0.020202\dots_3$ sayısı $C$ içindedir. $\tfrac{3}{10} = 0.02200220\dots_3$ sayısı $C$ içindedir. $3$ ile çarpmanın $0.9, 2.7, 2.1, 0.3$ adımları bunu gösterir. $\tfrac59$ sayısı çıkarılan $(\tfrac13, \tfrac23)$ aralığındadır, bu yüzden $C$ içinde değildir. $\tfrac79 = 0.20222\dots_3$ sayısı $C$ içindedir ve $C_2$'nin $[\tfrac23, \tfrac79]$ aralığının sağ ucudur.
2. $a_k \in \{0, 2\}$ olmak üzere $x = \sum_k a_k 3^{-k}$ ise, $\sum_k 2 \cdot 3^{-k} = 1$ olduğundan $1 - x = \sum_k (2 - a_k) 3^{-k}$ olur. $2 - a_k$ basamakları yine $\{0, 2\}$ içindedir. Bu yüzden @prop:cpt-cantor-digits gereğince $x \in C$ ise $1 - x \in C$ olur. Karşıtı, bunu $1 - x$'e uygulayarak çıkar.
3. $C_{10}$ aşamasında uzunluğu $3^{-10}$ olan $2^{10} = 1024$ aralık vardır. Toplam uzunluk $(2/3)^{10} = 1024/59049 \approx 0.0173$'tür.
:::

## Alıştırmalar

::: solution exr:cpt-which-compact
1. $[0, 1] \cup [2, 3]$ kümesi kapalı ve sınırlıdır, bu yüzden @thm:cpt-heine-borel gereğince kompakttır. $\mathbb{Q} \cap [0, 1]$ kümesi kapalı değildir ve $[0, \infty)$ sınırlı değildir. $\{ (-1)^n + 1/n \}$ kümesinde çift $n$ için $1 + 1/n$, tek $n$ için $-1 + 1/n$ noktaları vardır ve bunlar $1$'e ve $-1$'e yakınsar. Bu limitler kümede değildir, bu yüzden küme kapalı değildir ve kompakt değildir.
2. Birim çember, yay ve kapalı üçgen kapalı ve sınırlıdır, bu yüzden kompakttır. Açık disk kapalı değildir. $xy \ge 1$ kümesi kapalıdır ve $(n, 1/n)$ noktalarını içerdiği için sınırlı değildir. Bu iki küme kompakt değildir.
3. Bir $S$ kümesini içeren kompakt bir küme kapalıdır, bu yüzden $S$'nin kapanışını içerir. $S$ sınırlı ise kapanışı kapalı ve sınırlıdır, yani $S$'yi içeren en küçük kompakt kümedir. Bu, $\mathbb{Q} \cap [0, 1]$ için $[0, 1]$'i verir. $\{ (-1)^n + 1/n \}$ için $\pm 1$ noktaları eklenmiş kümeyi verir. $[0, \infty)$ aralığını içeren kompakt küme yoktur.
:::

::: solution exr:cpt-finite-subcover
1. Her $x \in [0, \tfrac12)$ noktası $(-1, \tfrac12)$ içindedir ve her $x \in [\tfrac12, 1]$ noktası $(\tfrac13, 2)$ içindedir. Yani $(-1, \tfrac12)$ ve $(\tfrac13, 2)$ kümeleri $[0, 1]$'i zaten örter.
2. Her $x \in [0, 1)$ için yeterince büyük $n$ için $x < 1 - 1/n$ olur. Kümeler $n$ ile büyür, bu yüzden bunlardan sonlu sayıda tanesinin birleşimi $(-1, 1 - 1/N)$ olur ve bu birleşim $[0, 1)$'in $1 - 1/N$ noktasını içermez.
3. Merkezi $x_j$ olan aralık $[x_j, x_{j+1})$'i içerir, çünkü $x_{j+1} = x_j + r(x_j)$. Bu yüzden $j < J$ için aralıklar $[0, x_J)$'i örter ve $J$ için aralık $x_J$'yi içerir. $r(x) \ge 0.06$ olduğundan her adım en az $0.06$'dır ve $x_j \ge 0.06j$ olur. $x_{j+1} = 1.08 x_j + 0.06$ özyinelemesi $x_j = 0.75 (1.08^j - 1)$ verir. Böylece $x_{10} + r(x_{10}) = x_{11} \approx 0.9987 < 1$ ve $x_{11} + r(x_{11}) \approx 1.1386 > 1$ olur. En küçük $J$ değeri $11$'dir ve $j = 0, \dots, 11$ için on iki aralık, @fig:cpt-opening içindeki renkli aralıklardır.
:::

::: solution exr:cpt-ternary-quarter
1. $3$ ile çarpmak, $\tfrac14 \to \tfrac34$ dönüşümünü $0$ basamağıyla, $\tfrac34 \to \tfrac94$ dönüşümünü $2$ basamağı ve $\tfrac14$ kalanıyla verir. Yani $\tfrac14 = 0.020202\dots_3$ ve $\tfrac34 = 0.202020\dots_3$. İkisinde de yalnızca $0$ ve $2$ basamakları vardır, bu yüzden @prop:cpt-cantor-digits gereğince ikisi de $C$ içindedir.
2. $C_n$ aralıklarının uzunluğu $3^{-n}$'dir ve $n$ üzerinden tümevarımla uçları $3^{-n}$'nin katlarıdır. $k/3^n$ ucunun üçlü gösterimi sonludur. $\tfrac14$ sayısının üçlü gösterimi sıfırlarla ya da ikilerle bitmez, bu yüzden $k/3^n$ biçiminde değildir ve bir uç değildir.
:::

::: solution exr:cpt-union
1. $K_1, \dots, K_n$ kompakt olsun ve $\mathcal{U}$ bunların birleşiminin bir açık örtüsü olsun. $\mathcal{U}$ her $K_j$'yi örter, bu yüzden sonlu sayıda üye $K_j$'yi örter. Bu sonlu sayıda üye birlikte birleşimi örter.
2. $K$ kesişim ve $K_0$ ailenin bir üyesi olsun. Her üye @prop:cpt-closed-bounded gereğince kapalıdır, bu yüzden $K$, $X$ içinde $K_0$'ın içinde yer alan kapalı bir kümedir ve @prop:cpt-closed-subset gereğince kompakttır.
3. $n \in \mathbb{N}$ için $[n, n + 1]$ kümeleri kompakttır ve birleşimleri $[0, \infty)$ sınırlı değildir. $\{1/n\}$ kümeleri kompakttır ve birleşimleri kapalı değildir.
4. $K \cap F$ kümesi $X$ içinde kapalıdır ve $K$'nin içindedir, bu yüzden @prop:cpt-closed-subset gereğince kompakttır.
:::

::: solution exr:cpt-separable
1. $X$ tümüyle sınırlı olsun. @prop:cpt-net-inside gereğince her $n$ için $X$'in noktalarından oluşan sonlu bir $(1/n)$-ağı olan $S_n$'yi seçin. $S_n$ kümelerinin birleşimi olan $S$ sayılabilirdir. $1/n < r$ için her $B(x, r)$ yuvarı $S_n$'nin bir noktasını içerir, bu yüzden $S$ yoğundur.
2. Rasyonel sayılar $\mathbb{R}$'nin sayılabilir yoğun bir kümesidir. Tam sayılar ikişer ikişer en az $1$ uzaklıktadır, bu yüzden yarıçapı $\tfrac12$ olan bir yuvar bunlardan en çok birini içerir ve böyle yuvarlardan oluşan hiçbir sonlu aile $\mathbb{R}$'yi örtmez.
3. Her $E \subseteq \mathbb{N}$ için $\chi_E$, $E$ içindeki yerlerde $1$, başka yerlerde $0$ terimi olan dizi olsun. Bu dizi $\ell^\infty$ uzayının birim yuvarı içindedir. $E \ne F$ için bir yer birinde vardır ve ötekinde yoktur, bu yüzden $d_\infty(\chi_E, \chi_F) = 1$. Sayılamaz sayıda $E$ kümesi vardır. Yarıçapı $\tfrac12$ olan bir yuvar en çok bir $\chi_E$ içerir, bu yüzden böyle yuvarlardan oluşan hiçbir sonlu aile birim yuvarı örtmez.
:::

::: solution exr:cpt-cantor-uncountable
1. @prop:cpt-cantor-digits gereğince $\varphi$, $\{0, 1\}^{\mathbb{N}}$ kümesinden $C$ üzerine bir birebir örten dönüşümdür. @thm:cantor-diagonal gereğince $\{0, 1\}^{\mathbb{N}}$ sayılamazdır, bu yüzden $C$ sayılamazdır.
2. $C_n$ aşamasında $2^{n+1}$ uç vardır ve sayılabilir sayıda sonlu kümenin birleşimi sayılabilirdir. Sayılamaz $C$ kümesinin sayılabilir bir alt kümesi, $C$'nin sayılamaz sayıda noktasını dışarıda bırakır. Bir örnek, @exr:cpt-ternary-quarter gereğince, $\tfrac14$ sayısıdır.
:::

::: solution exr:cpt-l1-ball
1. Birim vektörler $B$ içindedir ve $m \ne n$ için $d_1(e^{(m)}, e^{(n)}) = 2$. Hiçbir alt dizi Cauchy dizisi değildir, bu yüzden $B$ dizisel kompakt değildir ve @thm:cpt-sequential-equivalence gereğince kompakt değildir.
2. $x \in \ell^1$ için terimler $0$'a yakınsar, bu yüzden $\max_k |x_k|$ vardır. Bu değer $\tfrac12$'den küçükse, $|y_k - x_k| \le d_1(y, x)$ olduğundan $B(x, \tfrac12 - \max_k |x_k|)$ yuvarı $U_0$ içindedir. Bu yüzden $U_0$ açıktır. $U_n$ kümesi, tek bir $n$ terimi için aynı sınırla açıktır. $B$ içinde $U_0$ dışında kalan bir $x$ noktasında bir $k$ için $|x_k| \ge \tfrac12 > \tfrac13$ olur, bu yüzden nokta $U_k$ içindedir. Sonlu bir alt aile, bir $n$ için $U_0, U_1, \dots, U_n$ arasındadır ve $e^{(n+1)}$ bu kümelerin hiçbirinde değildir.
3. $K$ bu küme olsun. $K$ kapalıdır, çünkü $\ell^1$ içindeki bir limit terim terim de bir limittir ve limitler $|x_n| \le 2^{-n}$ eşitsizliklerini korur. $\ell^1$ uzayı tamdır (@exr:cmpl-l1-complete), bu yüzden @cor:cpt-closed-totally-bounded gereğince $K$'nin tümüyle sınırlı olduğunu göstermek yeter. $\varepsilon > 0$ verilsin ve $2^{-N} < \varepsilon/2$ olacak biçimde $N$ seçin. $x \in K$ için $\sum_{n > N} |x_n|$ kuyruğu en çok $\sum_{n > N} 2^{-n} = 2^{-N}$'dir. $K$'nin noktalarının ilk $N$ terime kısaltılmışları, $d_1$ ile $\mathbb{R}^N$ içinde sınırlı bir küme oluşturur. Bunun sonlu bir $(\varepsilon/2)$-ağı, @prop:cpt-hilbert-cube önermesinin ispatındaki gibi $K$'nin sonlu bir $\varepsilon$-ağıdır.
:::

::: solution exr:cpt-discrete
1. Sonlu bir uzay @ex:cpt-first-examples gereğince kompakttır. Ayrık metrikte her tek noktalı $\{x\} = B(x, \tfrac12)$ kümesi açıktır. Bu kümeler $X$'i örter ve bir alt örtü bunların her birini tutmak zorundadır. Bu yüzden sonlu bir alt örtü yalnızca $X$ sonlu ise vardır.
2. Her $x \in K$ için $B(x, r_x) \cap K = \{x\}$ olacak biçimde $r_x > 0$ seçin. Bu yuvarlar $K$'yi örter ve sonlu bir alt örtü $K$'nin yalnızca sonlu sayıda noktasını içerir. $K$'yi örttükleri için $K$ sonludur.
3. Sonsuz bir kompakt metrik uzayın her noktası yalıtılmış olsaydı, 2. madde uzayı sonlu yapardı.
:::

::: solution exr:cpt-compact-lean
Birinci önerme Mathlib'in bir lemmasıdır. İkincisi kompakt bir kümenin iki özelliğini ayrı ayrı alır, üçüncüsü ise $\mathbb{R}$'nin, kapalı sınırlı kümelerin kompakt olduğu bir “proper” uzay olmasını kullanır:

```lean
example : IsCompact (Set.Icc (0 : ℝ) 1) :=
  isCompact_Icc

example {X : Type*} [MetricSpace X] {K : Set X} (hK : IsCompact K) :
    IsClosed K ∧ Bornology.IsBounded K :=
  ⟨hK.isClosed, hK.isBounded⟩

example {K : Set ℝ} (hc : IsClosed K) (hb : Bornology.IsBounded K) :
    IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```
:::

::: solution exr:cpt-lebesgue-fails
1. $\delta > 0$ olsun ve $x < \delta$ olan bir $x \in (0, 1]$ alın. $(0, 1]$ içindeki $B(x, \delta)$ yuvarı $(0, x]$'i içerir. Her $n$ için $(1/n, 2)$ dışında kalan $\min(x, 1/n)$ noktasını içerir, bu yüzden örtünün hiçbir üyesinin içinde değildir.
2. Sınırlı bir aralık $A$'nın yalnızca sonlu sayıda noktasını içerir, bu yüzden $A$'nın yığılma noktası yoktur ve $A$ kapalıdır. $n$ ve $n + 1/n$ çevresinde yarıçapı $1/(3n)$ olan aralıkları alın. Her biri $A$'nın yalnızca bir noktasını içerir, bu yüzden $A$ uzayında bu kümeler tek noktalı kümelerdir. $\delta > 0$ verilsin ve $n > 1/\delta$ seçin. $A$ içindeki $B(n, \delta)$ yuvarı $n$ ve $n + 1/n$'yi içerir, bu yüzden örtünün hiçbir üyesinin içinde değildir.
3. $\mathcal{U}$, $X$'in bir $\delta$ Lebesgue sayısı olan bir açık örtüsü olsun. $X$'in sonlu bir $\delta$-ağı $\{ s_1, \dots, s_m \}$ vardır ve her $B(s_j, \delta)$ yuvarı bir $U_j$ üyesinin içindedir. $U_1, \dots, U_m$ kümeleri $X$'i örter. Bu, @thm:cpt-sequential-equivalence teoreminin ispatındaki “(2)'den (1) çıkar” adımıdır.
:::

::: solution exr:cpt-tb-cauchy-subsequence
1. $A$ tümüyle sınırlı ve $(x_n)$, $A$ içinde bir dizi olsun. @thm:cpt-sequential-equivalence teoreminde (3)'ten (2)'nin çıktığının ispatı yalnızca yarıçapı $1/k$ olan yuvarlarla sonlu örtüleri kullanır ve Cauchy dizisi olan bir alt dizi verir. Tersine, $A$ tümüyle sınırlı olmasın. @prop:cpt-net-inside gereğince bir $\varepsilon > 0$ için $A$'nın noktalarından oluşan sonlu $\varepsilon$-ağı yoktur. @sec:cpt-totally-bounded kısmındaki açgözlü seçim, ikişer ikişer en az $\varepsilon$ uzaklıkta noktalardan oluşan bir dizi verir ve bu dizinin Cauchy alt dizisi yoktur.
2. $X$ tümüyle sınırlı ve $\widehat{X}$ onun tamlaması olsun. $X$, $\widehat{X}$ içinde yoğun olduğundan, @chk:cpt-totally-bounded alıştırmasındaki gibi $X$'in sonlu bir $\varepsilon$-ağı $\widehat{X}$'in sonlu bir $2\varepsilon$-ağıdır. Böylece $\widehat{X}$ tam ve tümüyle sınırlıdır ve @thm:cpt-sequential-equivalence gereğince kompakttır. Tersine, $\widehat{X}$ kompakt ve $\varepsilon > 0$ olsun. $\widehat{X}$'in sonlu bir $(\varepsilon/2)$-ağı, $X$'in yarıçapı $\varepsilon/2$ olan yuvarlarla sonlu bir örtüsünü verir. $X$ ile kesişen her yuvardan $X$'in bir noktasını seçin. Bu noktalar $X$'in sonlu bir $\varepsilon$-ağıdır.
3. $\mathbb{Q} \cap [0, 1]$ kümesi tümüyle sınırlı $[0, 1]$ içindedir, bu yüzden 2. maddenin son adımı gereğince tümüyle sınırlıdır. Tamlaması, tam $\mathbb{R}$ uzayı içindeki kapanışı olan $[0, 1]$'dir.
:::

::: solution exr:cpt-hilbert-diagonal
1. $d_2$ için yakınsama her terimin yakınsamasını verir, çünkü $|x^{(k)}_n - x_n| \le d_2(x^{(k)}, x)$. Tersine, her terim yakınsasın ve $\varepsilon > 0$ olsun. $\sum_{n > N} 1/n^2 < \varepsilon^2/2$ olacak biçimde $N$ seçin. $n > N$ için $x^{(k)}_n$ ve $x_n$ ikisi de $[0, 1/n]$ içindedir, bu yüzden $d_2(x^{(k)}, x)^2$ kuyruğu $\varepsilon^2/2$'den küçüktür. İlk $N$ terim, yeterince büyük $k$ için $\varepsilon^2/2$'den küçük bir katkı verir. Yani yeterince büyük $k$ için $d_2(x^{(k)}, x) < \varepsilon$ olur.
2. @thm:cpt-countable-product gereğince, $[0, 1/n]$ kompakt aralıklarının çarpımı @eq:cpt-product-metric metriği için kompakttır. Bu yüzden $H$'nin her dizisinin, terim terim $H$'nin bir noktasına yakınsayan bir alt dizisi vardır. 1. madde gereğince bu alt dizi $d_2$ için yakınsar. Böylece $H$, $d_2$ için dizisel kompakttır ve @thm:cpt-sequential-equivalence gereğince kompakttır.
3. $e^{(k)}$ birim vektörleri kapalı birim yuvardadır ve her $e^{(k)}_n$ terimi $k \to \infty$ iken $0$'a yakınsar. Ama $d_2(e^{(k)}, 0) = 1$, bu yüzden $d_2$ için $0$'a yakınsamazlar ve başka bir limit de mümkün değildir.
:::

::: solution exr:cpt-l2-tails
1. $\ell^2$ uzayı tamdır, bu yüzden @cor:cpt-closed-totally-bounded gereğince $K$'nin tümüyle sınırlı olduğunu göstermek yeter. $\varepsilon > 0$ olsun ve kuyruk koşulunda $\varepsilon/2$ için $N$ seçin. $K$'nin noktalarının $P(x) = (x_1, \dots, x_N, 0, \dots)$ kısaltmaları $\mathbb{R}^N$ içinde sınırlı bir küme oluşturur. Bunun sonlu bir $(\varepsilon/2)$-ağı vardır ve bu ağ, @prop:cpt-hilbert-cube önermesinin ispatındaki gibi $K$'nin bir $\varepsilon$-ağıdır.
2. $K$ kompakt ve $\varepsilon > 0$ olsun. $K$ tümüyle sınırlıdır, bu yüzden sonlu bir $(\varepsilon/2)$-ağı $s^{(1)}, \dots, s^{(m)}$ vardır. Her $j$ için $\sum_{n > N} (s^{(j)}_n)^2 < \varepsilon^2/4$ olacak biçimde $N$ seçin. $x \in K$ için $d_2(x, s^{(j)}) < \varepsilon/2$ olan $j$'yi alın. Kuyruklar $\ell^2$'nin üçgen eşitsizliğini sağlar, bu yüzden $(\sum_{n > N} x_n^2)^{1/2} < \varepsilon/2 + \varepsilon/2 = \varepsilon$.
3. Küme, @prop:cpt-hilbert-cube önermesinin ispatındaki gibi kapalıdır. $\sum c_n^2$ yakınsıyorsa küme sınırlıdır ve kuyrukları en çok $\sum_{n > N} c_n^2$'dir, bu yüzden 1. madde gereğince kompakttır. $\sum c_n^2$ ıraksıyorsa, $(c_1, \dots, c_N, 0, \dots)$ kısaltmaları kümededir ve uzunlukları sınırsızdır. Bu yüzden küme sınırlı değildir ve kompakt değildir.
:::

::: solution exr:cpt-box-dimension
1. Uzunluğu $s$ olan bir aralık, uzunluğu $t > s$ olan bir aralığın içindedir, bu yüzden $N(t) \le N(s)$. $3^{-n-1} \le s \le 3^{-n}$ için @eq:cpt-cantor-boxes şunu verir:
$$ 2^{n-1} \le N(3^{-n}) \le N(s) \le N(3^{-n-1}) \le 2^{n+1} . $$
Ayrıca $n \log 3 \le \log(1/s) \le (n + 1) \log 3$. Böylece şu elde edilir:
$$ \frac{(n - 1) \log 2}{(n + 1) \log 3} \le \frac{\log N(s)}{\log(1/s)} \le \frac{(n + 1) \log 2}{n \log 3} , $$
ve iki sınır da $n \to \infty$ iken $\log 2 / \log 3$'e yakınsar.
2. Her $D_n$ sonlu sayıda kapalı aralığın birleşimidir, bu yüzden $D$ kapalıdır ve $[0, 1]$ içinde olduğu için kompakttır. $\sigma \mapsto \sum_k 3 \sigma_k 4^{-k}$ dönüşümü $\{0, 1\}^{\mathbb{N}}$ kümesinden $D$ içine birebirdir, bu yüzden $D$ sayılamazdır. $D_n$ aşamasında uzunluğu $4^{-n}$ olan $2^n$ aralık vardır ve aralarındaki boşluklar en az $2 \cdot 4^{-n}$ uzunluğundadır. @eq:cpt-cantor-boxes için kullanılan akıl yürütme $2^{n-1} \le N(4^{-n}) \le 2^n$ verir. 1. maddedeki gibi oran $\log 2 / \log 4 = \tfrac12$'ye yakınsar.
:::

::: solution exr:cpt-cantor-sum
1. $d_k \in \{0, 1, 2\}$ olmak üzere $z = \sum_k d_k 3^{-k}$ yazın. $d_k = (a_k + b_k)/2$ olacak biçimde $a_k, b_k \in \{0, 2\}$ seçin: çiftler $0$ için $(0, 0)$, $1$ için $(0, 2)$, $2$ için $(2, 2)$'dir. $x = \sum_k a_k 3^{-k}$ ve $y = \sum_k b_k 3^{-k}$ alın. O zaman @prop:cpt-cantor-digits gereğince $x, y \in C$ ve $(x + y)/2 = z$.
2. 1\. madde gereğince $z \in [0, 1]$ olan her $2z$ sayısı bir $x + y$ toplamıdır, bu yüzden $[0, 2] \subseteq C + C$. $C \subseteq [0, 1]$ olduğundan $C + C \subseteq [0, 2]$ de doğrudur.
3. $x, y \in C$ için $x - y = x + (1 - y) - 1$ ve @chk:cpt-cantor-set gereğince $1 - y \in C$. Bu yüzden $C - C = (C + C) - 1 = [-1, 1]$.
:::

::: solution exr:cpt-borel-countable
1. Her $J_k$ açıktır, bu yüzden $K_n$, kapalı $[a, b]$ kümesinin kapalı bir tümleyenle kesişimidir. $J_1, \dots, J_n$ aralıkları $[a, b]$ aralığını örtmediği için $K_n$ boş değildir. $n$ büyüdükçe daha çok aralık çıkarıldığından kümeler küçülür.
2. $K_n$ boş değildir ve $a$ ile alttan sınırlıdır, bu yüzden bir $m_n$ infimumu vardır. İnfimum, $K_n$'nin noktalarının bir limitidir ve $K_n$ kapalıdır, bu yüzden $m_n \in K_n$. $K_{n+1} \subseteq K_n$ olduğundan $m_{n+1} \ge m_n$. Dizi $b$ ile sınırlıdır, bu yüzden $\mathbb{R}$'nin tamlığı gereğince bir $m$ sayısına yakınsar. $k \ge n$ için $m_k \in K_k \subseteq K_n$ ve $K_n$ kapalıdır, bu yüzden $m \in K_n$.
3. $m$ noktası $[a, b]$ içindedir, bu yüzden bir $J_k$ içindedir. Ama $m \in K_k$ ve $K_k$, $J_k$'nin hiçbir noktasını içermez. Bu çelişki teoremi ispatlar.
4. $\mathcal{U}$, $[a, b]$ aralığının bir açık örtüsü olsun. $\mathcal{J}$, $\mathcal{U}$'nun bir üyesinin içinde yer alan, uçları rasyonel açık aralıkların ailesi olsun. Her $x \in [a, b]$ noktası bir $U$ üyesinde ve bir $B(x, r) \subseteq U$ yuvarında, dolayısıyla $\mathcal{J}$'nin bir aralığındadır. $\mathcal{J}$ ailesi sayılabilirdir, bu yüzden Borel teoremi gereğince sonlu sayıda aralığı $[a, b]$ aralığını örter. Bunların her biri $\mathcal{U}$'nun bir üyesinin içindedir ve bu sonlu sayıda üye $[a, b]$ aralığını örter.
:::

::: solution exr:cpt-cantor-image
1. $L$ kompakttır, bu yüzden tümüyle sınırlıdır. @prop:cpt-net-inside gereğince $L$'nin noktalarından oluşan sonlu bir $(\varepsilon/2)$-ağı $s_1, \dots, s_r$ vardır. $L_i = \{ y \in L : d(y, s_i) \le \varepsilon/2 \}$ kümeleri kapalıdır, boş değildir, çapları en çok $\varepsilon$'dur ve $L$'yi örter. $2^m \ge r$ olacak biçimde $m$ seçin ve $2^m$ küme elde etmek için $L_r$'yi tekrarlayın.
2. Aşama aşama ilerleyin. Uzunluğu en çok $n_j$ olan kelimeler için $K_w$ kümelerinin kurulduğunu varsayın. Uzunluğu $n_j$ olan her $w$ kelimesi için, $\varepsilon = 2^{-j}$ ile 1. madde $K_w$'yi $2^{m}$ parçaya böler ve bu kelimelerin hepsi için tek bir $m$ vardır. $K_w$'nin parçalarını, uzunluğu $m$ olan $u$ kelimeleri için $wu$ kelimeleriyle indisleyin. Daha kısa bir $u$ için $K_{wu}$, indisi $wu$ ile başlayan parçaların birleşimi olsun. Bu kümeler kapalıdır, boş değildir ve $K_{wu} = K_{wu0} \cup K_{wu1}$. $n_{j+1} = n_j + m$ alın. Uzunluğu en az $n_{j+1}$ olan kelimelerin kümelerinin çapı en çok $2^{-j}$'dir.
3. $K_{\sigma_1 \dots \sigma_n}$ kümeleri iç içedir, boş değildir, kapalıdır ve çapları $0$'a yakınsar. Kompakt $K$ uzayı tamdır, bu yüzden @thm:cmpl-cantor-intersection gereğince bu kümelerin tek bir $g(\sigma)$ ortak noktası vardır. $y \in K$ olsun. $K_w = K_{w0} \cup K_{w1}$ olduğundan, $\sigma$'nın harfleri her $n$ için $y \in K_{\sigma_1 \dots \sigma_n}$ olacak biçimde birer birer seçilebilir ve o zaman $g(\sigma) = y$. $\sigma$ ve $\tau$ ilk $n$ harfte uyuşuyorsa, $g(\sigma)$ ve $g(\tau)$, $|w| = n$ olan aynı $K_w$ kümesindedir ve $d(g(\sigma), g(\tau)) \le \sup_{|w| = n} \operatorname{diam} K_w$.
4. $g$ örten ve $\varphi$, $C$ üzerine birebir örten olduğundan $f$ örtendir. $C$ içinde $x_k \to x$ olsun. @eq:cpt-cantor-map eşitliğinden sonraki gözlem gereğince, her $n$ için bir $k$'den itibaren $x_k$ ve $x$'in basamakları ilk $n$ yerde uyuşur. 3. madde gereğince bu $k$'ler için $d(f(x_k), f(x)) \le \sup_{|w| = n} \operatorname{diam} K_w$ ve bu sınır $n$ büyürken $0$'a yakınsar. Böylece $f(x_k) \to f(x)$.
:::

::: solution exr:cpt-box-count
1. Her sol ucu, $a$ bir tam sayı olmak üzere $a / 3^m$ biçiminde yazın ve kenarı $3^{-n}$ olan kutuyu, $a$'nın $3^{m-n}$'e tam sayı bölmesinin sonucu olarak hesaplayın. Tam sayı bölmesi, kutuların uçlarında kayan noktalı sayıların yuvarlama hatalarından kaçınır. Bu bölmenin sonucu, $a / 3^m$ sayısının ilk $n$ üçlü basamağını taşır ve bu basamaklar $0$ ya da $2$'dir. Böylece $n = 0, \dots, 10$ için sayımlar $1, 2, 4, \dots, 1024$ olur.
2. $n = 4, \dots, 20$ için sayımlar $10$, $16$, $28$, $42$, $70$, $102$, $154$, $240$, $362$, $570$, $887$, $1334$, $2145$, $3258$, $4952$, $7686$, $11\,281$'dir. En küçük kareler eğimi $0.6295$'tir ve $\log 2 / \log 3 \approx 0.6309$.
3. Kenarı $2^{-2k}$ olan bir kutu, 4 tabanında ilk $k$ basamağı sabitler. Kenarı $2^{-2k-1}$ olan bir kutu, sonraki basamağın $0$'ı $3$'ten ayıran ilk ikili basamağını da sabitler. Bu yüzden sayımlar $2^{\lceil n/2 \rceil}$, yani $4, 8, 8, 16, 16, \dots, 1024, 1024$ olur. $n = 4, \dots, 20$ üzerindeki eğim $0.5$'tir, çünkü tek sayı olan $n$'lerdeki fazladan yarımlar aralığın ortasına göre simetrik durur.
:::
