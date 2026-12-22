---
title: Alıştırmalar
source: content/N3-real-analysis/06-connectedness/exercises.md
source_hash: "a3098a3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mcon-which-connected {level=1}
$\mathbb{R}^2$'nin bu alt kümelerinden hangileri bağlantılıdır? Bağlantılı olmayan her küme için bir ayrışım verin, bağlantılı olan her küme için bir gerekçe gösterin.

1. $\{ (x, y) : x^2 - y^2 = 1 \}$ hiperbolü.
2. Kapalı birim disk ile $\{ (x, 0) : 1 \le x \le 2 \}$ doğru parçasının birleşimi.
3. $\{ (x, y) : y = 0 \text{ veya } x \in \mathbb{Q} \}$ kümesi.
4. $\{ (x, y) : xy \ge 0 \}$ kümesi.
5. $x$-ekseni çıkarılmış düzlem.
:::

::: exercise exr:mcon-components-practice {level=1}
Bu kümelerin bileşenlerini bulun ve bileşenlerden hangilerinin küme içinde açık olduğunu söyleyin.

1. $\{ (x, y) \in \mathbb{R}^2 : xy \ne 0 \}$ kümesi.
2. $\mathbb{R}^2$ içindeki $\mathbb{Z} \times \mathbb{R}$ kümesi.
3. $\mathbb{R}$ içindeki $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesi.
4. $\{ x \in \mathbb{R} : \sin(1/x) > 0 \}$ kümesi.
:::

::: exercise exr:mcon-annulus-path {level=1}
$A = \{ x \in \mathbb{R}^2 : 1 < \lVert x \rVert < 2 \}$ olsun.

1. $A$ içinde $(-\tfrac32, 0)$ noktasından $(\tfrac32, 0)$ noktasına giden bir yol yazın.
2. $A$'nın yol bağlantılı olduğunu gösterin: bir ışın boyunca yarıçapı $\tfrac32$ olan çembere gidin, sonra çember boyunca, sonra bir ışın boyunca ilerleyin.
3. $A$'dan $\{ (x, 0) : 1 < x < 2 \}$ doğru parçası çıkarıldığında kümenin hâlâ bağlantılı olduğunu, bu doğru parçası ve $\{ (x, 0) : -2 < x < -1 \}$ doğru parçası birlikte çıkarıldığında ise bağlantılı olmadığını gösterin.
:::

::: exercise exr:mcon-closure-interior {level=2}
1. @prop:mcon-closure önermesini ayrışımlarla yeniden ispatlayın. $U$ ve $V$, $B$'yi ayıran açık kümeler olsun. $A$'nın bunlardan birinde, diyelim $U$'da yer aldığını ve $V$'nin bu durumda $\overline{A}$'nın hiçbir noktasını içermediğini gösterin.
2. $\mathbb{R}^2$ içinde yarıçapı $1$ olan iki kapalı diskin merkezleri $(-1, 0)$ ve $(1, 0)$ olsun. Birleşimlerinin bağlantılı olduğunu, bu birleşimin içinin ise bağlantılı olmadığını gösterin.
3. Bağlantılı bir kümenin sınırının bağlantılı olmak zorunda olmadığını gösterin.
4. $\mathbb{R}$'nin bağlantılı bir alt kümesinin içinin bağlantılı olduğunu gösterin.
:::

::: exercise exr:mcon-countable {level=2}
$X$, $p \ne q$ olan iki noktası bulunan bağlantılı bir metrik uzay olsun.

1. $f(x) = d(x, p)$ fonksiyonunun $[0, d(p, q)]$ içindeki her değeri aldığını gösterin.
2. $X$'in sayılamaz olduğunu çıkarın.
3. Her sayılabilir metrik uzayın tümüyle bağlantısız olduğunu çıkarın.
:::

::: exercise exr:mcon-sphere {level=2}
$n \ge 2$ olsun ve $S = \{ x \in \mathbb{R}^n : \lVert x \rVert = 1 \}$ birim küre olsun.

1. $x \mapsto x / \lVert x \rVert$ dönüşümünün $\mathbb{R}^n \setminus \{ 0 \}$ kümesini $S$ üzerine gönderdiğini gösterin ve @ex:mcon-line-plane örneğinden ve onun son cümlesinden $S$'nin bağlantılı olduğunu çıkarın.
2. $N = (0, \dots, 0, 1)$ olsun. $\sigma(x) = (x_1, \dots, x_{n-1}) / (1 - x_n)$ dönüşümünün $S \setminus \{ N \}$ kümesinden $\mathbb{R}^{n-1}$ üzerine bir homeomorfizma olduğunu gösterin. Tersi $u$'yu $\big( 2u, \lVert u \rVert^2 - 1 \big) / (\lVert u \rVert^2 + 1)$ noktasına gönderir.
3. $S$'nin kesim noktası olmadığını ve $n \ge 3$ olduğunda $S \setminus \{ p \}$ kümesinin $\mathbb{R}$'ye homeomorf olmadığını çıkarın.
:::

::: exercise exr:mcon-product {level=2}
$X$ ve $Y$ bağlantılı olsun ve $X \times Y$ kümesine @def:ms-product-metric tanımındaki $d_1$ çarpım metriğini verin.

1. Her $x \in X$ ve $y \in Y$ için $X \times \{ y \}$ ve $\{ x \} \times Y$ kümelerinin bağlantılı olduğunu gösterin.
2. $y_0 \in Y$ seçin. $T_x = (X \times \{ y_0 \}) \cup (\{ x \} \times Y)$ kümesinin bağlantılı olduğunu ve $T_x$ kümelerinin birleşiminin $X \times Y$ olduğunu gösterin. $X \times Y$'nin bağlantılı olduğunu çıkarın.
3. $X \times Y$ bağlantılı ve boş değilse $X$ ve $Y$'nin bağlantılı olduğunu gösterin.
4. $\mathbb{R}^n$'nin bağlantılı olduğunun ikinci bir ispatını verin.
:::

::: exercise exr:mcon-discrete-values {level=2}
$X$ bağlantılı bir metrik uzay olsun.

1. Her noktasının, $f$'nin sabit olduğu bir yuvarı varsa $f \colon X \to \mathbb{R}$ fonksiyonuna yerel sabit deyin. $X$ üzerindeki yerel sabit bir fonksiyonun sabit olduğunu gösterin.
2. $f, g \colon X \to \mathbb{R}$ sürekli olsun, $f^2 = g^2$ olsun ve $g$'nin sıfırı olmasın. $f = g$ veya $f = -g$ olduğunu gösterin.
3. $f^2 = g^2$ olan ama ne $f = g$ ne de $f = -g$ olan sürekli $f, g \colon \mathbb{R} \to \mathbb{R}$ fonksiyonları bulun.
:::

::: exercise exr:mcon-lean {level=2 lean=true}
Bu olguları Mathlib ile Lean 4'te yazın ve her birini kütüphanenin bir lemmasıyla ispatlayın. Mathlib, ayrışımı olmayan bir kümeye önbağlantılı (preconnected), ayrıca boş da değilse bağlantılı der.

1. Sürekli bir $f \colon \mathbb{R} \to \mathbb{R}$ altında $[a, b]$'nin görüntüsü önbağlantılıdır (`IsPreconnected`).
2. Önbağlantılı bir uzayda @cor:mcon-ivt sonucundaki ara değer teoremi.
3. Yol bağlantılı bir küme bağlantılıdır (@thm:mcon-path-connected).
:::

::: lean exr:mcon-lean
:::

::: exercise exr:mcon-comb {level=3}
$K = ([0, 1] \times \{ 0 \}) \cup \bigcup_{n \ge 1} (\{ 1/n \} \times [0, 1])$ olsun. Bu küme, tabanı ve dişleri olan bir taraktır. $C = K \cup \{ (0, 1) \}$ olsun.

1. $K$'nin yol bağlantılı, $C$'nin bağlantılı olduğunu gösterin.
2. $\gamma$, $C$ içinde $\gamma(0) = (0, 1)$ olan bir yol olsun ve $T = \{ t : \gamma(t) = (0, 1) \}$ olsun. $T$'nin kapalı olduğunu gösterin.
3. $t_0 \in T$ olsun. $\lvert t - t_0 \rvert < \delta$ olduğunda $\gamma(t)$'nin $(0, 1)$ merkezli yarıçapı $\tfrac12$ olan yuvarda yer alacağı bir $\delta > 0$ seçin. @prop:mcon-constant önermesini kullanarak $\gamma$'nın birinci koordinatının $t_0$ yakınında sabit olduğunu gösterin. $T$'nin $[0, 1]$ içinde açık olduğunu çıkarın.
4. $C$'nin yol bağlantılı olmadığını çıkarın.
:::

::: exercise exr:mcon-injections {level=3}
1. $S$ çemberinden $\mathbb{R}$'ye sürekli bir birebir dönüşüm olmadığını gösterin. @thm:mcont-compact-bijection teoremini ve @ex:mcon-intervals-circle örneğini kullanın.
2. $\mathbb{R}^2$'den $\mathbb{R}$'ye sürekli bir birebir dönüşüm olmadığını gösterin.
3. $I$ bir aralık ve $f \colon I \to \mathbb{R}$ sürekli bir birebir dönüşüm olsun. $f$'nin kesin monoton olduğunu gösterin. Değilse $I$ içinde $f(p) > f(q)$ olan $p < q$ ve $f(r) < f(s)$ olan $r < s$ vardır. $x(t) = (1 - t) p + t r$ ve $y(t) = (1 - t) q + t s$ için $[0, 1]$ üzerindeki $f(y(t)) - f(x(t))$ fonksiyonuna @cor:mcon-ivt uygulayın.
:::

::: exercise exr:mcon-letters {level=3}
Büyük harfleri @fig:mcon-letters içindeki gibi, düz çizgilerle ve yuvarlak yaylarla, tırnaksız çizin. K harfinde iki eğik çizgi dik çizgiyle tek bir noktada buluşur.

1. C, I, L, M, N, S, U, V, W ve Z harflerinin $[0, 1]$'e homeomorf olduğunu gösterin.
2. E, F, T ve Y harflerinin birbirine homeomorf olduğunu ve madde 1'deki harflere homeomorf olmadığını gösterin.
3. K ve X harflerinin homeomorf olduğunu gösterin.
4. D ve O harflerinin homeomorf olduğunu ve H harfinin yukarıda adı geçen hiçbir harfe homeomorf olmadığını gösterin.
:::

::: exercise exr:mcon-countable-complement {level=3}
$A \subseteq \mathbb{R}^2$ sayılabilir olsun.

1. $x, y \notin A$ ve $x \ne y$ olsun; $L$, $x$ ve $y$'ye eşit uzaklıktaki noktaların doğrusu olsun. $z \in L$ için $P_z$, $x$'ten $z$'ye, oradan $y$'ye giden çokgensel yol olsun. Her $a \in A$ noktasının en çok iki $z$ noktası için $P_z$ üzerinde olduğunu gösterin.
2. $\mathbb{R}^2 \setminus A$ kümesinin yol bağlantılı olduğunu çıkarın.
3. $\mathbb{R}^2 \setminus \mathbb{Q}^2$ kümesinin bağlantılı, $\mathbb{R} \setminus \mathbb{Q}$ kümesinin ise tümüyle bağlantısız olduğunu çıkarın.
:::

::: exercise exr:mcon-epsilon-chains {level=3}
$K$ kompakt bir metrik uzay olsun.

1. Her $\varepsilon > 0$ için $K$'nin herhangi iki noktasının bir ε-zinciriyle birleştirildiğini varsayın. $K$'nin bağlantılı olduğunu gösterin. $(U, V)$ bir ayrışım ise $U$ ve $V$'nin kompakt olduğunu gösterin ve @cor:mcont-nearest-point sonucunun 3. maddesini kullanın.
2. @prop:mcon-epsilon-chain önermesini kullanarak, $K$'nin ancak ve ancak her $\varepsilon > 0$ için herhangi iki noktası bir ε-zinciriyle birleştiriliyorsa bağlantılı olduğunu çıkarın.
3. $\mathbb{Q} \cap [0, 1]$ ile madde 1'in kompaktlık olmadan geçersiz olduğunu gösterin.
4. Cantor kümesinde, $\varepsilon = \tfrac13$ için hiçbir ε-zincirinin birleştirmediği iki nokta olduğunu gösterin.
:::

::: exercise exr:mcon-sierpinski {level=4 source=sierpinski1918}
Sierpiński 1918'de, kompakt ve bağlantılı bir metrik uzayın, en az iki tane olmaları koşuluyla, sayılabilir çoklukta ayrık ve boş olmayan kapalı kümenin birleşimi olmadığını ispatladı. Bu alıştırmada sonuç $[0, 1]$ için ispatlanır. $[0, 1] = \bigcup_{k \ge 1} F_k$ olsun; $F_k$ kapalı ve ayrık kümeler olsun ve en az ikisi boş olmasın.

1. Yalnızca sonlu sayıda $F_k$ boş değilse ispatlanacak bir şey olmadığını gösterin.
2. $a < b$ ailenin farklı kümelerinde yer alsın ve $k \ge 1$ olsun. $[a, b]$ içinde, ailenin farklı kümelerinde yer alan ve $[a', b'] \cap F_k = \emptyset$ olan $a' < b'$ noktaları olduğunu gösterin. $a \notin F_k$ ise ve $F_k$, $[a, b]$ ile kesişiyorsa $c$, $F_k \cap [a, b]$ kümesinin en küçük noktası olsun, $a \in F_i$ olsun ve $a'$, $F_i \cap [a, c]$ kümesinin en büyük noktası olsun. $b'$ noktasını $(a', c)$ içinden seçin.
3. Madde 2'yi sırayla $k = 1, 2, 3, \dots$ için uygulayın ve hiçbir $F_k$ içinde olmayan bir $[0, 1]$ noktası bulmak için @prop:reals-nested-intervals önermesini kullanın.
4. Sonucun $\mathbb{R}$ için geçerli, $\mathbb{Q}$ için geçersiz olduğunu gösterin.
:::

::: exercise exr:mcon-epsilon-components-compute {level=2 compute=true}
1. @alg:mcon-epsilon-chains için bir program yazın. Cantor yapısının $10$. adımındaki aralıkların $2^{11}$ uç noktası üzerinde kontrol edin; burada $3^{-(j+1)} < \varepsilon \le 3^{-j}$ ve $j < 10$ için sayı $2^j$'dir.
2. Merkezleri $(0, 0)$ ve $(3, 0)$ olan, yarıçapı $1$ olan iki çember alın ve her birinin üzerinde, $0$ açısından başlayan, eşit aralıklı $100$ nokta alın. $\varepsilon = 0.5$ ve $\varepsilon = 1.5$ için ε-bileşenlerinin sayısını bulun ve açıklayın.
3. $n = 100, 1000$ ve $10000$ için birim karenin $n$ rastgele noktasını alın. Tek bir ε-bileşeni olan en küçük $\varepsilon$ değerini bulun. Bu değer $n$ ile nasıl değişir?
:::
