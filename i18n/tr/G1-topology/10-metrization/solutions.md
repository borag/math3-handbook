---
title: Çözümler
source: content/G1-topology/10-metrization/solutions.md
source_hash: "76dd473c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:metz-question
1. Evet. Bir $T_1$ uzayında her nokta kapalıdır, bu yüzden sonlu bir $T_1$ uzayında her küme, kapalı noktaların sonlu bir birleşimidir ve kapalıdır. O hâlde her küme açıktır ve uzay ayrıktır. $x \ne y$ için $d(x, y) = 1$ olan ayrık metrik uyumludur.
2. Hayır. Ayrılabilir bir metriklenebilir uzay, @prop:metz-necessary gereğince ikinci sayılabilirdir.
3. Evet. Alt uzay, @prop:sax-products gereğince regülerdir ve birinci sayılabilirdir; $q$ noktasında $[q, q + 2^{-n}) \cap \mathbb{Q}$ tabanı vardır. Bu sayılabilir komşuluk tabanlarının sayılabilir çoklukta nokta üzerindeki birleşimi sayılabilir bir tabandır, bu yüzden @thm:metz-urysohn uygulanır.
:::

::: answer chk:metz-urysohn
1. @lem:metz-embedding içinde $F$'nin birebir olması: $X \setminus \{ y \}$ kümesi açık olmalıdır.
2. Orijin merkezli $1$ yarıçaplı $B$ ve $2$ yarıçaplı $B'$ diskleri iyi bir ikili oluşturur. $g(x) = \min(1, \max(0, 2 - |x|))$ fonksiyonu $\overline{B}$ üzerinde $1$, $B'$ dışında $0$'dır ve iki çember arasında doğrusal olarak azalır.
3. Sorgenfrey doğrusu ikinci sayılabilir değildir (@prop:sax-sorgenfrey). Metrik uzaylar dışında sayılabilir yoğun bir küme sayılabilir bir taban vermez.
:::

::: answer chk:metz-products
1. Noktalar yalnızca $1$ koordinatında farklıdır, bu yüzden $D(x, y) = 2^{-1} = 1/2$ olur.
2. Bu sınır olmazsa seri ıraksayabilir: $\mathbb{R}^{\mathbb{N}}$ içinde $x = 0$ ve $y_n = 4^n$ alın. $1$ sınırı ispattaki serinin kuyruğunu da denetler.
3. Evet. Tek noktalı bir uzaydır ve tek metriği vardır.
:::

::: answer chk:metz-paracompact
1. $\mathbb{R}$ içinde değil: $0$'ın her komşuluğu bütün aralıklarla kesişir. $\mathbb{R} \setminus \{ 0 \}$ içinde kümeler $(-1/n, 1/n) \setminus \{ 0 \}$'dır ve $x$'in $|x|/2$ yarıçaplı komşuluğu $n$ için olan kümeyle yalnızca $1/n > |x|/2$ iken kesişir. Dolayısıyla aile orada yerel sonludur.
2. Evet. Bir noktayı merkez alan $1$ yarıçaplı disk yalnızca merkezleri $2$'den küçük uzaklıkta olan disklerle kesişir ve $\mathbb{Z}^2$ içinde böyle sonlu sayıda merkez vardır.
3. \(b) maddesi, $\beta \ne \gamma$ olan iki indis için, bir indisin merkezinin öbürünün kümesi dışında kalmasını ister. Sıralamayla, sonraki $\gamma$ indisinin $c'$ merkezi $U_\beta$ içinde değildir, çünkü $\gamma$ onun en küçük indisidir.
:::

::: answer chk:metz-nagata-smirnov
1. Ayrık değildir: bir noktanın her komşuluğu sonsuz sayıda tek elemanlı kümeyle kesişir. σ-yerel sonlu da değildir. Tek elemanlı kümelerden oluşan yerel sonlu bir aile, her $[-k, k]$ kompakt aralığıyla sonlu sayıda noktada kesişir, bu yüzden sayılabilirdir. Bu tür ailelerin sayılabilir bir birleşimi sayılabilirdir, $\mathbb{R}$ ise değildir.
2. Bütün tek elemanlı kümelerin ailesi. Her noktanın $\{ x \}$ komşuluğu vardır ve bu komşuluk tek bir tek elemanlı kümeyle kesişir, bu yüzden aile ayrıktır, dolayısıyla yerel sonludur. Bir tabandır.
3. Hausdorff özelliği. İki orijinin ayrık komşulukları yoktur.
:::

## Alıştırmalar

::: solution exr:metz-which
1. Metriklenebilir değil: $\mathbb{R}$ üzerindeki sonlu tümleyenler topolojisinde boş olmayan herhangi iki açık küme kesişir, bu yüzden uzay Hausdorff değildir.
2. Metriklenebilir, ayrık metrikle.
3. Metriklenebilir, $\mathbb{R}$'nin alt uzayı olarak (@ex:metz-first).
4. Metriklenebilir değil: $\omega_1$ noktasında birinci sayılabilir değildir (@ex:metz-not-metrizable).
5. Metriklenebilir, @ex:metz-products içindeki $D$ metriğiyle.
:::

::: solution exr:metz-intervals
1. Yerel sonlu. $(x - 1/2, x + 1/2)$ komşuluğu $[n, n + 1]$ aralığıyla yalnızca $x - 3/2 < n < x + 1/2$ iken kesişir ve bu en çok iki $n$ tam sayısı için doğrudur.
2. Yerel sonlu değil. Her $x$ noktası, $n > |x|$ olan bütün $n$ için $(-n, n)$ içindedir.
3. $\mathbb{R}$ içinde yerel sonlu değil, çünkü $0$'ın her komşuluğu sonsuz sayıda $1/n$ noktası içerir. $\mathbb{R} \setminus \{ 0 \}$ içinde yerel sonludur: $x$'in $|x|/2$ yarıçaplı komşuluğu $1/n$ noktasını yalnızca $1/n > |x|/2$ iken içerir.
:::

::: solution exr:metz-cantor-metric
$x$ ve $y$, $0, \dots, k + 1$ koordinatlarında eşitse $D(x, y) \le \sum_{n \ge k + 2} 2^{-n} = 2^{-k-1} \le 2^{-k}$ olur. $n \le k$ olan bir koordinatta farklılarsa $D(x, y) \ge 2^{-n} \ge 2^{-k}$ olur. Dolayısıyla $D(x, y) < 2^{-k}$ olması $0, \dots, k$ koordinatlarında eşitliği gerektirir. O zaman $B_D(x, 2^{-k})$ yuvarı, $x$ ile $0, \dots, k + 1$ koordinatlarında eşit olan noktaların temel açık kümesini içerir ve $x$ ile $0, \dots, k$ koordinatlarında eşit olan noktaların temel açık kümesi içinde kalır.
:::

::: solution exr:metz-compact
$X$ kompakt Hausdorff olsun. $X$ ikinci sayılabilir ise @thm:sax-compact-normal gereğince normaldir, dolayısıyla regülerdir ve @thm:metz-urysohn onun metriklenebilir olduğunu gösterir. $X$ metriklenebilir ise kompakt bir metrik uzaydır, bu yüzden @prop:cpt-separable gereğince ayrılabilirdir ve @prop:metz-necessary gereğince ikinci sayılabilirdir.
:::

::: solution exr:metz-manifold
Bir $X$ manifoldu Hausdorff ve ikinci sayılabilirdir, bu yüzden @thm:metz-urysohn gereğince regüler olduğunu göstermek yeterlidir. Bir Hausdorff uzayı $T_1$ uzayıdır. $W$ açık ve $x \in W$ olsun. $x \in U$ olan bir $h \colon U \to h(U)$ haritası alın. $h(U \cap W)$ kümesi $\mathbb{R}^n$ içinde açıktır, bu yüzden $h(x)$ etrafında kapalı bir $\overline{B}$ yuvarı içerir. $K = h^{-1}(\overline{B})$ kümesi kompakttır, bu yüzden @thm:tcpt-compact-closed gereğince $X$ içinde kapalıdır. $B$ açık yuvarı için $V = h^{-1}(B)$ kümesi $U$ içinde açıktır, dolayısıyla $X$ içinde açıktır. O zaman $x \in V \subseteq \overline{V} \subseteq K \subseteq W$ olur ve @prop:sax-regular-nbhd gereğince $X$ regülerdir.
:::

::: solution exr:metz-two-origins
$q$ bölüm dönüşümü olsun ve $L_i = q(\mathbb{R} \times \{ i \})$ alın. Açık bir $O \subseteq \mathbb{R}$ için $q(O \times \{ i \})$ kümesinin ters görüntüsü $(O \times \{ i \}) \cup ((O \setminus \{ 0 \}) \times \{ 1 - i \})$ olur ve bu açıktır. Yani $q$, $O \times \{ i \}$ kümesini açık bir kümeye gönderir. O zaman $L_i$ açıktır ve $q$'nün $\mathbb{R} \times \{ i \}$ üzerine kısıtlaması $L_i$ üzerine sürekli açık bir birebir örten dönüşümdür, dolayısıyla homeomorfizmadır. Bu yüzden uzay yerel metriklenebilirdir ve her iki kopyadaki rasyonel aralıkların görüntüleri sayılabilir bir taban oluşturur. $q(0, 0)$ ve $q(0, 1)$ orijinlerinin ayrık komşulukları yoktur: komşuluklar $q((-\varepsilon, \varepsilon) \times \{ 0 \})$ ve $q((-\varepsilon', \varepsilon') \times \{ 1 \})$ kümelerini içerir ve ikisi de küçük $\delta > 0$ için $q(\delta, 0)$ noktasını içerir. Dolayısıyla uzay Hausdorff değildir ve metriklenebilir değildir. Bir $T_1$ uzayıdır ve ikinci sayılabilirdir; regüler değildir ve @thm:metz-urysohn içinde sağlanmayan koşul budur.
:::

::: solution exr:metz-sup-metric
Her $\min(d_n, 1)/(n + 1)$ terimi simetriktir ve üçgen eşitsizliğini sağlar; en çok $1$ olan supremumları da öyledir. $D'(x, y) = 0$ ise her $n$ için $x_n = y_n$ olur. Demek ki $D'$ bir metriktir.

$r > 0$ olsun ve $1/(N + 1) < r$ olacak şekilde $N$ seçin. $n < N$ için $d_n(x_n, y_n) < r/2$ ise $n < N$ olan terimler $r/2$'den küçüktür ve $n \ge N$ olan terimler en çok $1/(N + 1)$'dir. Böylece $D'(x, y) \le \max(r/2, 1/(N + 1)) < r$ olur ve $B_{D'}(x, r)$ yuvarı $x$'i içeren bir temel açık küme içerir. Tersine, $x \in \prod_n U_n$ olsun ve sonlu bir $F$ kümesi dışında $U_n = X_n$ olsun. $n \in F$ için $B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$ olacak şekilde $0 < \varepsilon_n < 1$ seçin ve $r$ sayısını $\varepsilon_n / (n + 1)$ sayılarının en küçüğü alın. $D'(x, y) < r$ ise $n \in F$ için $\min(d_n(x_n, y_n), 1) < \varepsilon_n < 1$ olur, dolayısıyla $y_n \in U_n$ olur. İki topoloji, @thm:metz-countable-product ispatındaki gibi eşittir.
:::

::: solution exr:metz-closed-paracompact
$A$, parakompakt bir $X$ uzayında kapalı olsun ve $(O_i \cap A)_i$, $A$'nın $A$ içinde açık kümelerle bir örtüsü olsun; her $O_i$, $X$ içinde açıktır. $O_i$ kümeleri ve $X \setminus A$, $X$'in bir açık örtüsünü oluşturur. $\mathcal{V}$ yerel sonlu bir açık inceltme olsun. $A$ ile kesişen bir $V \in \mathcal{V}$ kümesi $X \setminus A$ içinde değildir, bu yüzden bir $O_i$ içinde yer alır ve $V \cap A \subseteq O_i \cap A$ olur. $A$ ile kesişen $V \in \mathcal{V}$ için $V \cap A$ kümeleri $A$ içinde açıktır ve $A$'yı örter. $X$ içinde $\mathcal{V}$'nin sonlu sayıda kümesiyle kesişen bir komşuluk, $A$ içinde sonlu sayıda $V \cap A$ kümesiyle kesişen bir komşuluk verir. Dolayısıyla bu inceltme yerel sonludur.
:::

::: solution exr:metz-lean
Her teorem, Mathlib'in bir örneği ya da adı konmuş bir teoremidir. Stone teoremi her metrik uzay için, Dieudonné teoremi her parakompakt Hausdorff uzayı için geçerlidir; bu yüzden tip sınıfı araması onları bulur.

```lean
theorem metz_urysohn (X : Type*) [TopologicalSpace X] [T3Space X]
    [SecondCountableTopology X] : TopologicalSpace.MetrizableSpace X :=
  TopologicalSpace.metrizableSpace_of_t3_secondCountable X

theorem metz_stone (X : Type*) [MetricSpace X] : ParacompactSpace X :=
  inferInstance

theorem metz_dieudonne (X : Type*) [TopologicalSpace X] [ParacompactSpace X]
    [T2Space X] : NormalSpace X :=
  inferInstance

#print axioms metz_urysohn
#print axioms metz_stone
#print axioms metz_dieudonne
```

Son üç satır şunu yazdırır:

```text
'metz_urysohn' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_stone' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_dieudonne' depends on axioms: [propext, Classical.choice, Quot.sound]
```

İspatlar `Classical.choice` kullanır. Rudin'in Stone teoremi ispatı indis kümesinin bir iyi sıralamasını kullanır, dolayısıyla seçim aksiyomunu kullanır.
:::

::: solution exr:metz-partition
1. Her $x$ için $x \in U_i$ olacak şekilde $i$ seçin. Uzay @thm:metz-paracompact-normal gereğince regülerdir, bu yüzden $\overline{W_x} \subseteq U_i$ olan açık bir $W_x \ni x$ vardır. $\mathcal{W}$, $(W_x)$ örtüsünün yerel sonlu bir açık inceltmesi olsun. Her $W \in \mathcal{W}$ için $\overline{W} \subseteq U_{i(W)}$ olacak şekilde bir $i(W)$ indisi seçin ve $V_i$ kümesini $i(W) = i$ olan $W$ kümelerinin birleşimi alın. $V_i$ kümeleri açıktır ve $X$'i örter. $\mathcal{W}$'nin sonlu sayıda kümesiyle kesişen bir komşuluk sonlu sayıda $V_i$ kümesiyle kesişir, bu yüzden $(V_i)$ yerel sonludur. @lem:metz-closure-union gereğince $\overline{V_i}$, $i(W) = i$ olan $\overline{W}$ kümelerinin birleşimidir, dolayısıyla $\overline{V_i} \subseteq U_i$ olur.
2. Adım 1, $\overline{V_i} \subseteq U_i$ olan $(V_i)$ ailesini verir. Bu adımı $(V_i)$'ye uygulamak, $\overline{W_i} \subseteq V_i$ olan yerel sonlu bir açık $(W_i)$ örtüsü verir. @thm:ury-urysohn gereğince $\overline{W_i}$ üzerinde $\psi_i = 1$ ve $V_i$ dışında $\psi_i = 0$ olan sürekli bir $\psi_i \colon X \to [0, 1]$ vardır. O zaman $\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$ olur ve destekler @lem:metz-closure-union gereğince yerel sonlu bir aile oluşturur. Her noktanın yakınında $\psi = \sum_i \psi_i$ sürekli fonksiyonların sonlu bir toplamıdır, bu yüzden $\psi$ süreklidir ve $W_i$ kümeleri $X$'i örttüğü için $\psi \ge 1$ olur. $\varphi_i = \psi_i / \psi$ fonksiyonları, $(U_i)$ örtüsüne bağlı bir birimin ayrışımı oluşturur.
:::

::: solution exr:metz-sigma-compact
$X = C_1 \cup C_2 \cup \dots$ olsun ve her $C_n$ kompakt olsun. Her $x$ noktasının kompakt bir küme içinde kalan açık bir $W_x$ kümesi vardır ve $W_x$'in kapanışı kompakttır. Gerçekten, bir Hausdorff uzayında kompakt bir küme kapalıdır ve kompakt bir kümenin kapalı bir alt kümesi kompakttır. $K_1 = C_1$ alın. $K_n$ verildiğinde, kompakt $K_n \cup C_{n + 1}$ kümesini sonlu sayıda $W_x$ kümesi örter ve $K_{n + 1}$ kümesini bunların kapanışlarının birleşimi alırız. O zaman $K_n$, $K_{n + 1}$ kümesinin içinde (iç noktalarının kümesinde) kalır ve $C_{n + 1} \subseteq K_{n + 1}$ olur, bu yüzden $K_n$ kümeleri $X$'i örter.

$K_0 = K_{-1} = \emptyset$ alın. $\mathcal{U}$ bir açık örtü olsun. $n \ge 1$ için $A_n = K_n \setminus \operatorname{int} K_{n - 1}$ kümesi kompakttır ve $O_n = \operatorname{int} K_{n + 1} \setminus K_{n - 2}$ açık kümesi içinde kalır. $A_n$'yi, $U \in \mathcal{U}$ olan sonlu sayıda $U \cap O_n$ kümesiyle örtün. Bütün $n$ için bu kümelerin hepsi, $\mathcal{U}$'nun bir açık inceltmesini oluşturur ve $X$'i örter, çünkü her nokta, $x \in K_n$ olan en küçük $n$ için $A_n$ içindedir. Her $x$ bir $\operatorname{int} K_m$ içindedir ve bu açık küme $n - 2 \ge m$ iken $O_n$ ile kesişmez. Dolayısıyla yalnızca $n \le m + 1$ için seçilen kümelerle kesişir ve bunlar sonlu tanedir.
:::

::: solution exr:metz-long-line
$L_\alpha$ kümesi $(\alpha + 1, 0)$ noktasının altındaki açık ışındır, bu yüzden $L$ içinde açıktır ve alt uzay topolojisi sıralama topolojisidir. En küçük elemanı $(0, 0)$'dır. En büyük elemanı yoktur ve yoğundur: $(\beta, s)$ noktasının üstünde $(\beta, (1 + s)/2)$ vardır ve $(\beta, s) < (\gamma, t)$ arasında, $\beta = \gamma$ ise $s$ ile $t$'nin orta noktası, $\beta < \gamma$ ise $(\beta, (1 + s)/2)$ vardır. $\beta \le \alpha$ ve $q$ rasyonel olan $(\beta, q)$ noktalarının $D$ kümesi, $\alpha + 1$ sayılabilir olduğu için sayılabilirdir ve aynı argüman herhangi iki nokta arasına $D$'den bir nokta koyar. En küçük üst sınırlar vardır: üst sınırı olan boş olmayan bir $A$ kümesi için, $\gamma$ sayısını $A$'nın noktalarının birinci koordinatlarının supremumu alın. $A$'nın hiçbir noktasının birinci koordinatı $\gamma$ değilse en küçük üst sınır $(\gamma, 0)$'dır. Bazılarının birinci koordinatı $\gamma$ ise en küçük üst sınır, $s$ onların ikinci koordinatlarının supremumu olmak üzere $(\gamma, s)$'dir ya da bu supremum $1$ ise $(\gamma + 1, 0)$'dır; $A$'nın üst sınırı bu durumda $\gamma + 1 \le \alpha$ olmasını sağlar.

$D \setminus \{ (0, 0) \}$ kümesi uç noktaları olmayan sayılabilir yoğun bir sıralamadır ve $\mathbb{Q} \cap (0, 1)$ de öyledir. @thm:dfn-cantor gereğince aralarında bir sıra izomorfizması vardır ve bunu $(0, 0) \mapsto 0$ ile genişleterek $\varphi \colon D \to \mathbb{Q} \cap [0, 1)$ elde ederiz. $\Phi(p) = \sup \{ \varphi(d) : d \in D, d \le p \}$ alın. $D$ ve $\mathbb{Q}$'nun yoğunluğu ve iki taraftaki en küçük üst sınırlar, $\Phi$'yi $L_\alpha$'dan $[0, 1)$ üzerine bir sıra izomorfizması yapar. Bir sıra izomorfizması açık aralıkları açık aralıklara gönderir, dolayısıyla sıralama topolojilerinin bir homeomorfizmasıdır. $L$'nin her $(\beta, s)$ noktası $L_\beta$ içindedir, bu yüzden $L$ yerel metriklenebilirdir.
:::

::: solution exr:metz-urysohn-paper
Urysohn uzayın normal olduğunu ve sayılabilir bir tabanı bulunduğunu varsayar. İlkinin kapanışı ikincisinin içinde kalan taban kümesi ikililerini alır. Her ikili için, bir kümede $1$, ötekinin dışında $0$ olan, kendi lemmasındaki fonksiyonu alır. Bunlar @thm:metz-urysohn içindeki iyi ikililerdir. Sayılabilir çoklukta fonksiyon, Hilbert küpüne giden bir dönüşümün koordinatlarıdır ve noktaların kapalı kümelerden ayrılması onu bir gömme yapar. Kısım 2'deki ispatın ilk adımı nedeniyle regülerlik yeterlidir. İkinci sayılabilir bir uzay Lindelöf uzayıdır ve regüler bir Lindelöf uzayı normaldir (@thm:sax-lindelof-normal). Tychonoff bu gözlemi 1926'da yaptı.
:::

::: solution exr:metz-rudin-paper
$n$ sabit olsun ve $\beta \ne \gamma$ alın. @thm:metz-stone ispatının (b) maddesi, $V_{\beta, n}$ kümesinin her noktasının $V_{\gamma, n}$ kümesinin her noktasına $2^{-n}$'den büyük uzaklıkta olduğunu gösterir. $B(x, 2^{-n-1})$ yuvarının iki noktasının uzaklığı $2^{-n}$'den küçüktür, bu yüzden bu yuvar en çok bir $V_{\alpha, n}$ kümesiyle kesişir. Dolayısıyla $\{ V_{\alpha, n} \}_\alpha$ ailesi ayrıktır. Her $m \ge 1$ için kurulumu $1/m$ yarıçaplı yuvarların örtüsüne uygulayın. Bu, $n \ge 1$ için $\{ V^{(m)}_{\alpha, n} \}_\alpha$ ayrık ailelerinin birleşimi olan bir inceltme verir. @prop:metz-metric-basis ispatı yalnızca $m$ için inceltmenin $X$'i örttüğünü ve kümelerinin $1/m$ yarıçaplı yuvarların içinde kaldığını kullanır. Böylece $V^{(m)}_{\alpha, n}$ kümeleri bir taban oluşturur ve bu taban, $m$ ve $n$ ile indislenen sayılabilir çoklukta ayrık ailenin birleşimidir.
:::

::: solution exr:metz-bing-paper
$(F_s)_{s \in S}$, bir metrik uzayda kapalı kümelerin ayrık bir ailesi olsun. Ayrık bir aile yerel sonludur, bu yüzden her $s$ için $t \ne s$ olan $F_t$ kümelerinin birleşimi $G_s$, @lem:metz-closure-union gereğince kapalıdır. Ayrıca $F_s \cap G_s = \emptyset$ olur, çünkü $F_s$'nin bir noktası bir $F_t$ içinde de olsaydı, yalnızca bir kümeyle kesişen bir komşuluğu olmazdı. $x \in F_s$ için $r(x) = d(x, G_s)/3 > 0$ alın, ya da $G_s$ boşsa $r(x) = 1$ alın ve $U_s$ kümesini $x \in F_s$ için $B(x, r(x))$ yuvarlarının birleşimi alın. $s \ne t$ için $y \in U_s \cap U_t$ olduğunu varsayın. O zaman bir $x \in F_s$ için $y \in B(x, r(x))$ ve bir $x' \in F_t$ için $y \in B(x', r(x'))$ olur; $r(x) \ge r(x')$ olsun. O zaman $d(x, x') < 2 r(x)$ olur. Ama $x' \in G_s$ olduğu için $d(x, x') \ge 3 r(x)$ olur ve bu yanlıştır. Dolayısıyla $U_s$ kümeleri birbiriyle kesişmez.

Normallik için $F$ ve $G$ ayrık kapalı kümeler olsun. $\{ F, G \}$ ailesi ayrıktır: $F \cup G$ dışındaki bir noktanın $X \setminus (F \cup G)$ komşuluğu, $F$'nin bir noktasının $X \setminus G$ komşuluğu ve $G$'nin bir noktasının $X \setminus F$ komşuluğu vardır. Bu yüzden $F$'yi ve $G$'yi içeren ayrık açık kümeler vardır.
:::
