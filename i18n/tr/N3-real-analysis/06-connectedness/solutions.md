---
title: Çözümler
source: content/N3-real-analysis/06-connectedness/solutions.md
source_hash: "a999fb93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcon-connected
1. Küme $(-\infty, -1) \cup (1, \infty)$ kümesidir. $(-\infty, 0)$ ve $(0, \infty)$ açık kümeleri onu ayırır.
2. $(\tfrac34, 2)$ ve $(-\infty, \tfrac34)$ açık kümeleri $\{ 1/n : n \ge 1 \}$ kümesini ayırır: birincisi $1$'i, ikincisi diğer noktaları içerir. Aynı iki küme, $0$ eklenmiş kümeyi de ayırır, bu yüzden o da bağlantılı değildir.
3. Hayır. $A = \{ 0, 2 \}$, $U = (-1, \tfrac32)$ ve $V = (\tfrac12, 3)$ olsun. Bu açık kümeler $A$'yı ayırır ve $A$'nın hiçbir noktasını içermeyen $(\tfrac12, \tfrac32)$ aralığında kesişir.
:::

::: answer chk:mcon-intervals
1. $\{ 0 \}$ kümesi bir aralıktır, bu yüzden bağlantılıdır. Diğer üçü aralık değildir, bu yüzden bağlantılı değildir. Örneğin $(-\infty, 0)$ ve $(0, \infty)$ kümeleri $\mathbb{R} \setminus \mathbb{Q}$ kümesini ayırır.
2. $a$ ve $b$ noktaları $I$ aralığında yer alır, bu yüzden $[a, b] \subseteq I$ ve $a \le s \le b$ olur.
3. $[0, 1]$ aralığı @thm:mcon-intervals gereğince bağlantılıdır ve $0$, $f(0) = -1$ ile $f(1) = 1$ arasında yer alır.
:::

::: answer chk:mcon-images
1. Parabol, $\mathbb{R}$'nin $x \mapsto (x, x^2)$ altındaki görüntüsüdür; eksen ise $x \mapsto (x, 0)$ altındaki görüntüsüdür. İkisi de @thm:mcon-image gereğince bağlantılıdır ve $(0, 0)$ noktasını paylaşır. Bu yüzden birleşim @prop:mcon-unions gereğince bağlantılıdır.
2. $(0, 1) \cup (1, 2)$ kümesi bağlantılı değildir: $(-\infty, 1)$ ve $(1, \infty)$ onu ayırır. $(0, 1) \cup [1, 2)$ kümesi bağlantılıdır. $(0, 1]$ kümesi @prop:mcon-closure gereğince bağlantılıdır ve $[1, 2)$ ile $1$ noktasını paylaşır.
3. Görüntü, $\mathbb{R}$'nin bağlantılı bir alt kümesidir, yani bir aralıktır. İki tam sayı $m < n$ içerseydi, tam sayı olmayan $m + \tfrac12$ sayısını da içerirdi. Bu yüzden görüntü tek bir noktadır.
:::

::: answer chk:mcon-components
1. Küme, $k\pi$ ($k \in \mathbb{Z}$) noktaları çıkarılmış $\mathbb{R}$'dir. Bileşenleri $(k\pi, (k+1)\pi)$ açık aralıklarıdır.
2. $\mathbb{Z}$'nin bileşenleri onun noktalarıdır. $\mathbb{R} \setminus \mathbb{Z}$'nin bileşenleri $(k, k + 1)$ aralıklarıdır.
3. Komşular arasındaki boşluklar $1$, $2$ ve $4$'tür ve doğru üzerinde bir zincir komşuları kullanabilir. $\varepsilon = 1.5$ için sınıflar $\{ 0, 1 \}$, $\{ 3 \}$ ve $\{ 7 \}$'dir. $\varepsilon = 2.5$ için $\{ 0, 1, 3 \}$ ve $\{ 7 \}$'dir. $\varepsilon = 5$ için tek bir sınıf vardır.
:::

::: answer chk:mcon-paths
1. Her noktayı $(-1, 0)$'a birleştirin. $y > 0$ olan bir $(x, y)$ noktası bir doğru parçasıyla birleştirilir ve bu parçanın $(-1, 0)$ dışındaki bütün noktalarının ikinci koordinatı pozitiftir. $y < 0$ durumu aynıdır. $x < 0$ olan bir $(x, 0)$ noktası negatif eksenin bir doğru parçasıyla birleştirilir.
2. $\mathbb{Q}^2$ kümesi yol bağlantılı değildir. İçindeki bir $\gamma = (x, y)$ yolu için $x$'in görüntüsü, $\mathbb{Q}$ içinde kalan bir $\mathbb{R}$ aralığıdır, yani bir noktadır; aynısı $y$ için de geçerlidir. Bu yüzden her yol sabittir. İkinci küme yol bağlantılıdır. Noktalarının her biri, $q$ rasyonel olmak üzere $\{ q \} \times \mathbb{R}$ ya da $\mathbb{R} \times \{ q \}$ doğrusu üzerindedir. Böyle bir doğru iki eksenden birini keser ve eksenler $(0, 0)$ noktasında kesişir.
3. $\gamma^{-1}(J)$ kümesi kapalıdır ve boş değildir, bu yüzden supremumu olan $t_0$'ı içerir.
:::

::: answer chk:mcon-uses
1. L'nin iki ucu dışındaki her noktası, köşe dahil, bir kesim noktasıdır. E'de yalnızca orta çizginin dik çizgiyle buluştuğu nokta üç bileşen bırakır.
2. $t \in (-1, 0)$ noktasını $(0, -t)$'ye, $t \in [0, 1)$ noktasını $(t, 0)$'a gönderen dönüşüm, $(-1, 1)$'den $L$ üzerine bir homeomorfizmadır ve $(-1, 1)$, $(0, 1)$ ile homeomorftur. Bu yüzden $L$, $(0, 1)$ ile homeomorftur. $L$'nin her noktası bir kesim noktasıdır, oysa $0$, $[0, 1)$ için bir kesim noktası değildir. Bu yüzden @prop:mcon-cut-points gereğince $L$, $[0, 1)$ ile homeomorf değildir.
3. İkisinde de yoktur. $(0, 1)$'in $x \mapsto x/2$ dönüşümünün sabit noktası yoktur, $\mathbb{R}$'nin $x \mapsto x + 1$ dönüşümünün de yoktur.
:::

## Alıştırmalar

::: solution exr:mcon-which-connected
1. Bağlantılı değil. Hiperbol üzerinde $x^2 = 1 + y^2 \ge 1$ olduğundan $x \ne 0$'dır ve $x > 0$ ile $x < 0$ yarı düzlemleri onu ayırır.
2. Bağlantılı. @sec:mcon-images kısmında gösterildiği gibi disk ve doğru parçası bağlantılıdır ve $(1, 0)$ noktasını paylaşır.
3. Bağlantılı. $x$ ekseni bağlantılıdır ve $q \in \mathbb{Q}$ için her $\{ q \} \times \mathbb{R}$ doğrusu bağlantılıdır ve eksenle kesişir. @prop:mcon-unions önermesinin 2. maddesi uygulanır.
4. Bağlantılı. Küme, $[0, \infty)^2$ ve $(-\infty, 0]^2$ kapalı çeyrek düzlemlerinin birleşimidir. Her biri, herhangi iki noktası arasındaki doğru parçasını içerir, bu yüzden yol bağlantılıdır ve bağlantılıdır. İkisi $(0, 0)$ noktasını paylaşır.
5. Bağlantılı değil. $y > 0$ ve $y < 0$ yarı düzlemleri onu ayırır.
:::

::: solution exr:mcon-components-practice
1. Dört açık çeyrek düzlem. Her $Q$ çeyrek düzlemi bağlantılıdır, çünkü herhangi iki noktası arasındaki doğru parçasını içerir. Her $Q$ açıktır, diğer üçünün birleşimi de açıktır, bu yüzden $Q$ küme içinde hem açık hem kapalıdır. $Q$ ile kesişen bağlantılı bir küme $Q$ içinde yer alır. Bu yüzden bileşenler çeyrek düzlemlerdir ve açıktır.
2. $\{ k \} \times \mathbb{R}$ doğruları. Her biri bağlantılıdır ve her biri kümenin $(k - \tfrac12, k + \tfrac12) \times \mathbb{R}$ açık şeridiyle kesişimidir, bu yüzden küme içinde hem açık hem kapalıdır. Bileşenler doğrulardır ve açıktır.
3. Tek noktalar, çünkü küme sayılabilirdir (@exr:mcon-countable) ya da içindeki bağlantılı her alt küme bir aralıktır. $1/n$ noktaları yalıtılmıştır, bu yüzden bileşenleri açıktır. $\{ 0 \}$ bileşeni açık değildir.
4. Küme $\mathbb{R}$ içinde açıktır, bu yüzden @ex:mcon-open-line örneği gereğince bileşenleri açık aralıklardır. $x > 0$ için koşul, bir $k \ge 0$ için $1/x \in (2k\pi, (2k+1)\pi)$ demektir. Bu, $(1/\pi, \infty)$ aralığını ve $k \ge 1$ için $\big( 1/((2k+1)\pi), 1/(2k\pi) \big)$ aralıklarını verir. $x < 0$ için $j \ge 1$ olmak üzere $\big( -1/((2j-1)\pi), -1/(2j\pi) \big)$ aralıklarını verir.
:::

::: solution exr:mcon-annulus-path
1. $\gamma(t) = \tfrac32 \big( \cos(\pi(1 - t)), \sin(\pi(1 - t)) \big)$ yolu, yarıçapı $\tfrac32$ olan çemberin üst yarısı boyunca ilerler.
2. $x \in A$ için, $x$ noktasından $\tfrac32 x / \lVert x \rVert$ noktasına giden doğru parçası bir ışın üzerindedir ve noktalarının normları $\lVert x \rVert$ ile $\tfrac32$ arasındadır, bu yüzden $A$ içinde kalır. Yarıçapı $\tfrac32$ olan çemberin iki noktası, çemberin bir yayıyla birleştirilir. Art arda üç yol, $A$'nın herhangi iki noktasını birleştirir.
3. İlk doğru parçası olmadan $A$, $(1, 2) \times (0, 2\pi)$ kümesinin $(r, \theta) \mapsto (r \cos \theta, r \sin \theta)$ altındaki görüntüsüdür. Bu küme herhangi iki noktası arasındaki doğru parçasını içerir, bu yüzden bağlantılıdır ve görüntüsü de öyledir. İki doğru parçası da çıkarılırsa, $A$'nın $x$ ekseni üzerindeki bütün noktaları kalktığı için $y > 0$ ve $y < 0$ yarı düzlemleri kümeyi ayırır.
:::

::: solution exr:mcon-closure-interior
1. $U$ ve $V$ kümeleri $A$'yı ayırmaz, bu yüzden $A$ bunlardan birinde, diyelim $U$'da yer alır. O zaman $A \cap V = \emptyset$ olur, çünkü $A \subseteq B$'dir ve $B$'nin hiçbir noktası iki kümede birden değildir. $b \in B \cap V$ alın. $V$ açık olduğundan $b$ çevresinde bir yuvar $V$ içinde kalır ve $b \in \overline{A}$ olduğundan bu yuvar $A$ ile kesişir. Bu, $A \cap V = \emptyset$ ile çelişir.
2. Diskler bağlantılıdır ve $(0, 0)$ noktasını paylaşır, bu yüzden birleşimleri bağlantılıdır. $(0, 0)$ noktası iç nokta değildir: $y \ne 0$ olan $(0, y)$ noktaları iki merkezden de $\sqrt{1 + y^2} > 1$ uzaklıktadır. Bu yüzden iç, iki açık diskin birleşimidir; bunlar ayrıktır ve açıktır, ve onu ayırırlar.
3. $[0, 1]$ aralığı bağlantılıdır ve sınırı olan $\{ 0, 1 \}$ bağlantılı değildir.
4. $\mathbb{R}$'nin bağlantılı bir alt kümesi bir aralıktır. Uçları $a < b$ olan bir aralığın içi, sonsuz uçlar için olağan kabulle $(a, b)$'dir ve bir noktanın içi boştur. İkisi de bağlantılıdır.
:::

::: solution exr:mcon-countable
1. $f$ fonksiyonu süreklidir, bu yüzden $f(X)$ kümesi @thm:mcon-image gereğince bağlantılıdır ve @thm:mcon-intervals gereğince bir aralıktır. $f(p) = 0$ ve $f(q) = d(p, q)$ değerlerini içerir, bu yüzden $[0, d(p, q)]$ aralığını içerir.
2. Sayılabilir bir kümenin görüntüsü sayılabilirdir, oysa $[0, d(p, q)]$ sayılamazdır.
3. İki noktalı bir bileşen, iki noktalı sayılabilir bir bağlantılı uzay olurdu.
:::

::: solution exr:mcon-sphere
1. Dönüşüm süreklidir ve $S$'nin her noktasını sabit bırakır, bu yüzden $\mathbb{R}^n \setminus \{ 0 \}$ kümesini $S$ üzerine gönderir. $n \ge 2$ için $\mathbb{R}^n \setminus \{ 0 \}$ uzayı @ex:mcon-line-plane örneği gereğince bağlantılıdır, bu yüzden $S$ de @thm:mcon-image gereğince bağlantılıdır.
2. $S \setminus \{ N \}$ üzerinde $x_n < 1$'dir, bu yüzden $\sigma$ süreklidir. Verilen dönüşüme $\tau(u)$ diyelim. Kısa bir hesap $\lVert \tau(u) \rVert = 1$ verir ve $\tau(u)$'nun son koordinatı $1$'den küçüktür. O zaman $\sigma(\tau(u)) = u$ olur, çünkü $1 - (\lVert u \rVert^2 - 1)/(\lVert u \rVert^2 + 1) = 2/(\lVert u \rVert^2 + 1)$'dir. Tersine, $x \in S \setminus \{ N \}$ ve $u = \sigma(x)$ için, $\sum_{i < n} x_i^2 = 1 - x_n^2$ bağıntısı $\lVert u \rVert^2 + 1 = 2/(1 - x_n)$ verir. Buradan $\tau(u) = x$ çıkar. İki dönüşüm de süreklidir.
3. $\mathbb{R}^n$'nin, $p$ noktasını $N$'ye gönderen bir ortogonal dönüşümü $S$'yi $S$ üzerine gönderir ve bir izometridir. Bu yüzden $S \setminus \{ p \}$, $S \setminus \{ N \}$ ile ve bağlantılı olan $\mathbb{R}^{n-1}$ ile homeomorftur. Bu yüzden $S$'nin kesim noktası yoktur. $n \ge 3$ için $\mathbb{R}^{n-1}$ uzayının @ex:mcon-line-plane örneği gereğince kesim noktası yoktur, oysa $\mathbb{R}$'nin her noktası bir kesim noktasıdır.
:::

::: solution exr:mcon-product
1. $x \mapsto (x, y)$ dönüşümü, $X$'ten $X \times \{ y \}$ üzerine bir izometridir, çünkü $d_1((x, y), (x', y)) = d(x, x')$'dür. Bu yüzden $X \times \{ y \}$ kümesi @thm:mcon-image gereğince bağlantılıdır ve aynısı $\{ x \} \times Y$ için de geçerlidir.
2. $T_x$'in iki parçası bağlantılıdır ve $(x, y_0)$ noktasını paylaşır, bu yüzden $T_x$ bağlantılıdır. $X$ ya da $Y$ boşsa ispatlanacak bir şey yoktur. Aksi hâlde bir $x_0 \in X$ sabitleyin. Her $T_x$, $(x_0, y_0)$ noktasını içerir ve $(x, y) \in T_x$'tir. Bu yüzden $X \times Y$, ortak noktası olan bağlantılı kümelerin birleşimidir.
3. $(x, y) \mapsto x$ dönüşümü $1$ sabitli bir Lipschitz dönüşümüdür ve $Y$ boş değilken $X \times Y$ kümesini $X$ üzerine gönderir. Bu yüzden $X$ bağlantılıdır ve aynı şekilde $Y$ de bağlantılıdır.
4. Madde 2 ve tümevarımla, $\mathbb{R}^n = \mathbb{R}^{n-1} \times \mathbb{R}$ uzayı $d_1$ çarpım metriği için bağlantılıdır. $d_2 \le d_1 \le \sqrt{n}\, d_2$ olduğundan birim dönüşüm, iki metrik arasında bir homeomorfizmadır ve bağlantılılık topolojik bir özelliktir.
:::

::: solution exr:mcon-discrete-values
1. Her $c$ değeri için $f^{-1}(\{ c \})$ kümesi, her noktası çevresinde bir yuvar içerir, bu yüzden açıktır. Tümleyeni, $c' \ne c$ için $f^{-1}(\{ c' \})$ kümelerinin birleşimidir, bu yüzden o da açıktır. $c = f(x_0)$ için küme boş değildir, bu yüzden @prop:mcon-two-values gereğince $X$'e eşittir.
2. $h = f/g$ fonksiyonu süreklidir ve $h^2 = 1$'dir, bu yüzden değerlerini $\{ -1, 1 \}$ kümesinden alır. $X$'ten iki noktalı bir kümeye sürekli bir dönüşüm, @prop:mcon-two-values gereğince sabittir. Bu yüzden $h = 1$ ya da $h = -1$'dir.
3. $f(x) = x$ ve $g(x) = \lvert x \rvert$ alın.
:::

::: solution exr:mcon-lean
İkinci ifadede $a$ ve $b$ uzayın noktalarıdır ve iddia, $f(a)$ ile $f(b)$ arasındaki her değerin $f$'nin bir değeri olduğunu söyler.

```lean
example (a b : ℝ) (f : ℝ → ℝ) (hf : Continuous f) :
    IsPreconnected (f '' Set.Icc a b) :=
  isPreconnected_Icc.image f hf.continuousOn

example {X : Type*} [TopologicalSpace X] [PreconnectedSpace X] (a b : X) {f : X → ℝ}
    (hf : Continuous f) : Set.Icc (f a) (f b) ⊆ Set.range f :=
  intermediate_value_univ a b hf

example {X : Type*} [TopologicalSpace X] {s : Set X} (h : IsPathConnected s) :
    IsConnected s :=
  h.isConnected
```
:::

::: solution exr:mcon-comb
1. Taban ve her diş birer doğru parçasıdır, bu yüzden yol bağlantılıdır. Bir dişin noktası, diş boyunca tabana birleştirilir, bu yüzden $K$'nin herhangi iki noktası, bir dişten aşağı inen, tabanda ilerleyen ve başka bir dişten yukarı çıkan bir yolla birleştirilir. $(0, 1)$ noktası, $K$'nin $(1/n, 1)$ noktalarının limitidir, bu yüzden $K \subseteq C \subseteq \overline{K}$ olur ve $C$, @prop:mcon-closure gereğince bağlantılıdır.
2. $T$ kümesi, kapalı $\{ (0, 1) \}$ kümesinin sürekli $\gamma$ dönüşümü altındaki ters görüntüsüdür.
3. $C$'nin, $(0, 1)$ merkezli $\tfrac12$ yarıçaplı $B$ yuvarı içindeki noktaları $(0, 1)$ ve $y > \tfrac12$ olan $(1/n, y)$ noktalarıdır, çünkü taban en az $1$ uzaklıktadır. Bu yüzden $(t_0 - \delta, t_0 + \delta) \cap [0, 1]$ aralığında $\gamma$'nın ilk koordinatı $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesinden değer alır. Bu küme sayılabilirdir, bu yüzden @exr:mcon-countable alıştırması gereğince tümüyle bağlantısızdır. @prop:mcon-constant gereğince ilk koordinat orada sabittir ve $0$'a eşittir. $C \cap B$'nin ilk koordinatı $0$ olan tek noktası $(0, 1)$'dir. Bu yüzden $t_0$ yakınında $\gamma(t) = (0, 1)$ olur ve $T$, $[0, 1]$ içinde açıktır.
4. $T$ kümesi $0$'ı içerir ve bağlantılı $[0, 1]$ uzayında hem açık hem kapalıdır. Bu yüzden $T = [0, 1]$ olur ve $\gamma$ sabittir. $(0, 1)$ noktasını $C$'nin başka bir noktasına birleştiren hiçbir yol yoktur.
:::

::: solution exr:mcon-injections
1. $f \colon S \to \mathbb{R}$ sürekli bir birebir dönüşüm olsun. Çember kompakttır, bu yüzden @thm:mcont-compact-bijection gereğince $f$, $f(S)$ üzerine bir homeomorfizmadır. $f(S)$ kümesi kompakt ve bağlantılıdır, bu yüzden bir $[m, M]$ aralığıdır ve $f$ birebir olduğundan $m < M$'dir. Bu, @ex:mcon-intervals-circle ile çelişir.
2. $\mathbb{R}^2$'den $\mathbb{R}$'ye sürekli bir birebir dönüşümün çembere kısıtlaması da sürekli bir birebir dönüşüm olurdu.
3. $x(t)$ ve $y(t)$ noktaları $I$ içindedir ve $p < q$, $r < s$ olduğundan her $t \in [0, 1]$ için $x(t) < y(t)$'dir. $h(t) = f(y(t)) - f(x(t))$ fonksiyonu süreklidir ve $h(0) = f(q) - f(p) < 0$, $h(1) = f(s) - f(r) > 0$'dır. @cor:mcon-ivt gereğince $h(t) = 0$ olan bir $t$ vardır, yani $f$ iki farklı $x(t)$ ve $y(t)$ noktasında aynı değeri alır. Bu, $f$'nin birebir olmasıyla çelişir.
:::

::: solution exr:mcon-letters
1. Bu harflerin her biri, kendini kesmeyen tek bir kalem çizgisiyle çizilir. Bu yüzden her biri, @exr:mcont-pasting alıştırmasındaki gibi art arda eklenmiş doğru parçalarından ve yaylardan oluşan, $[0, 1]$'in sürekli bir birebir dönüşüm altındaki görüntüsüdür. @thm:mcont-compact-bijection gereğince $[0, 1]$ ile homeomorftur.
2. E, F, T ve Y'nin her biri, yalnızca ortak bir uçta, yani orta çizginin ya da kolların buluştuğu noktada kesişen üç yayın birleşimidir. E'de yaylar orta çizgi, dik çizginin üst yarısıyla üst çizgi ve alt yarısıyla alt çizgidir. Bir harfin her yayını diğerinin bir yayı üzerine, ortak ucu koruyan bir homeomorfizmayla gönderin. Yapıştırılmış dönüşüm, kompakt kümeler arasında sürekli bir birebir örten dönüşümdür, bu yüzden bir homeomorfizmadır. T'nin ortak ucunu çıkarmak üç bileşen bırakır ve $[0, 1]$'in hiçbir noktası bunu yapmaz, bu yüzden T, madde 1'deki harflerle homeomorf değildir.
3. İki harf de yalnızca ortak bir uçta kesişen dört yayın birleşimidir ve madde 2'deki akıl yürütme uygulanır.
4. D ve O ikisi de kendini kesmeyen kapalı eğrilerdir, bu yüzden her biri çemberin sürekli bir birebir dönüşüm altındaki görüntüsüdür ve ikisi de çemberle homeomorftur. H harfinin, çıkarılınca üç bileşen bırakan iki noktası vardır. Madde 2'deki harflerin böyle bir noktası bir tanedir, madde 1, 3 ve 4'tekilerin hiç yoktur; bu yüzden @prop:mcon-cut-points bunların her birini dışarıda bırakır.
:::

::: solution exr:mcon-countable-complement
1. $a$ noktası $x$ ile $z$ arasındaki doğru parçası üzerindeyse $a \ne x$'tir ve $z$, $x$ ile $a$ noktalarından geçen doğru üzerindedir. $x \notin L$ olduğundan bu doğru $L$ değildir, bu yüzden $L$ ile en çok bir noktada kesişir. $z$ ile $y$ arasındaki doğru parçası için de aynısı geçerlidir. Bu yüzden her $a$ için en çok iki $z$ noktası kötüdür.
2. $L$ doğrusu sayılamazdır ve noktalarından yalnızca sayılabilir çokluktakiler bir $a \in A$ için kötüdür. Diğer her $z$ için $P_z$ yolu $A$ ile kesişmez ve $x$'i $y$'ye $\mathbb{R}^2 \setminus A$ içinde birleştirir.
3. $\mathbb{Q}^2$ kümesi sayılabilirdir, bu yüzden madde 2 uygulanır ve @thm:mcon-path-connected bağlantılılığı verir. $\mathbb{R} \setminus \mathbb{Q}$ kümesinin iki noktalı bağlantılı bir alt kümesi, pozitif uzunlukta bir aralık olurdu ve rasyonel sayılar içerirdi.
:::

::: solution exr:mcon-epsilon-chains
1. $U$ ve $V$ kümeleri birbirinin tümleyeni olarak $K$ içinde kapalıdır, bu yüzden @prop:cpt-closed-subset gereğince kompakttır. @cor:mcont-nearest-point sonucunun 3. maddesi gereğince, $u \in U$ ve $v \in V$ için $d(u, v) \ge r$ olan bir $r > 0$ vardır. $U$'nun bir noktasından $V$'nin bir noktasına bir $r$-zinciri alın. Bir adım, $U$'nun bir noktasından $V$'nin bir noktasına gider ve uzunluğu $r$'den küçüktür; bu imkânsızdır.
2. Bir yön madde 1'dir, öbürü @prop:mcon-epsilon-chain önermesidir.
3. Rasyonel $x < y$ ve $m > (y - x)/\varepsilon$ tam sayısı için, $x + k(y - x)/m$ ($k = 0, \dots, m$) noktaları rasyoneldir ve bir ε-zinciri oluşturur. Ama $\mathbb{Q} \cap [0, 1]$ bağlantılı değildir.
4. Cantor kümesi $[0, \tfrac13] \cup [\tfrac23, 1]$ içinde yer alır. $0$'dan $1$'e giden bir zincirin, en çok $\tfrac13$ olan bir noktadan en az $\tfrac23$ olan bir noktaya giden bir adımı vardır. Uzunluğu en az $\tfrac13$'tür, bu yüzden bu bir $\tfrac13$-zinciri değildir.
:::

::: solution exr:mcon-sierpinski
1. Yalnızca $F_1, \dots, F_m$ kümelerinin boş olmadığını ve $m \ge 2$ olduğunu varsayın. O zaman $F_1$ kapalıdır ve tümleyeni $F_2 \cup \dots \cup F_m$ kapalıdır. Bu yüzden $F_1$, $[0, 1]$ içinde hem açık hem kapalıdır, boş değildir ve $[0, 1]$'in tamamı değildir. Bu, @thm:mcon-intervals ile çelişir.
2. $F_k$, $[a, b]$ ile kesişmiyorsa $a' = a$ ve $b' = b$ alın. Aksi hâlde $a$ ya da $b$, $F_k$ içinde değildir, çünkü farklı kümelerde yer alırlar; simetriyle $a \notin F_k$ olsun. $F_k \cap [a, b]$ kümesi kapalı ve sınırlıdır, ayrıca boş değildir, bu yüzden bir en küçük noktası $c$ vardır ve $c > a$'dır. $a \in F_i$ olsun, $i \ne k$. $F_i \cap [a, c]$ kümesinin bir en büyük noktası $a'$ vardır ve $c \in F_k$ olduğundan $a' < c$'dir. Herhangi bir $b' \in (a', c)$ alın ve $b' \in F_m$ olsun. O zaman $m \ne i$'dir, çünkü $a'$, $F_i$'nin $[a, c]$ içindeki en büyük noktasıdır. $[a', b']$ aralığı $[a, c)$ içinde yer alır, bu yüzden $F_k$ ile kesişmez.
3. İki farklı kümede yer alan $a_0 < b_0$ alın ve $J_0 = [a_0, b_0]$ olsun. $k = 1, 2, \dots$ için madde 2, $J_k \cap F_k = \emptyset$ olan iç içe kapalı $J_k$ aralıklarını verir. @prop:reals-nested-intervals gereğince bir $x$ noktası her $J_k$ içinde yer alır. O zaman $x$ hiçbir $F_k$ içinde değildir ama $x \in [0, 1]$'dir.
4. Madde 2 ve 3'te yalnızca uçları farklı kümelerde olan bir $[a, b]$ aralığı kullanıldı, bu yüzden aynı ispat $\mathbb{R}$ için de çalışır. $\mathbb{Q}$ uzayı, $q \in \mathbb{Q}$ için sayılabilir çoklukta $\{ q \}$ kapalı kümesinin birleşimidir, bu yüzden sonuç orada geçersizdir. İspatta, iç içe aralıkların ortak noktasının rasyonel olması gerekmez.
:::

::: solution exr:mcon-epsilon-components-compute
1. `examples/N3/components` paketi bunu yapar. Testleri, $\varepsilon$ değeri $3^{-j}$'nin biraz altında ve $3^{-(j+1)}$'in biraz üstünde olmak üzere $j = 0, \dots, 9$ için $2^j$ sayımlarını kontrol eder. Ayrıca birleştir-bul programının, doğru üzerindeki $300$ rastgele nokta için büyük boşlukların sayısıyla uyuştuğunu kontrol eder.
2. Bir çember üzerindeki komşular $2 \sin(\pi/100) \approx 0.063$ aralıklıdır ve iki çember, $(1, 0)$ ve $(2, 0)$ noktalarında $1$ aralıklıdır. $\varepsilon = 0.5$ için her çember tek bir ε-bileşenidir ve hiçbir adım çemberleri birleştirmez, yani $2$ bileşen vardır. $\varepsilon = 1.5$ için $(1, 0)$'dan $(2, 0)$'a giden adım onları birleştirir ve $1$ bileşen vardır. Testler iki sayımı da kontrol eder.
3. En küçük $\varepsilon$, bütün noktalardan geçen en kısa bir ağacın en uzun ayrıtının uzunluğudur. Bunu bulmak için çiftleri uzaklığa göre sıralayın ve tek bir sınıf kalana kadar sınıfları bu sırayla birleştirin. Her boyuttan üç rastgele örneklem için program, $n = 100$ için $0.13$ ile $0.21$ arasında, $n = 1000$ için $0.050$ ile $0.061$ arasında ve $n = 10000$ için $0.018$ ile $0.023$ arasında değerler buldu. Birim karede $n$ noktanın tipik aralığı $1/\sqrt{n}$'dir ve en büyük boşluk biraz daha yavaş küçülür. Değerler, sırasıyla $0.12$, $0.047$ ve $0.017$ olan $\sqrt{\log n / (\pi n)}$ değerine yaklaşır.
:::
