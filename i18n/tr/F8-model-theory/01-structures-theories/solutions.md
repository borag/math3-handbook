---
title: Çözümler
source: content/F8-model-theory/01-structures-theories/solutions.md
source_hash: "100a72bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mstr-opening
1. $(0, 3)$ ikilisiyle $\nu(x, y)$ formülü. $(3\mathbb{Z}, <)$ içinde $3$ noktası $0$'dan sonraki ilk noktadır, $(\mathbb{Z}, <)$ içinde ise değildir.
2. Evet. $(\mathbb{Q} \setminus \{0\}, <)$ uç noktasız bir yoğun doğrusal sıralamadır. Niceleyici eleme gereğince her formül $\operatorname{DLO}$ içinde niceleyicisiz bir formüle denktir ve böyle bir formülün doğruluk değeri bir yapıda ve onun bir alt yapısında aynıdır. Eksik nokta, bir formülün bulabileceği hiçbir iz bırakmaz.
3. Hayır. İki sıralama da tam olan $\operatorname{DLO}$ teorisinin modelleridir.
:::

::: answer chk:mstr-expansions
1. Hayır, çünkü bir indirgemenin evreni aynıdır. $(\mathbb{Q}, <)$, $(\mathbb{R}, <)$'nin bir alt yapısıdır; indirgeme ise bu $(\mathbb{R}, <)$ sıralamasıdır.
2. Tam olarak bir elemanı olan bütün alt kümeler. $x = c_a$ formülü $\{a\}$'yı tanımlar.
3. Hayır. $c$ sabiti yenidir, dolayısıyla @lem:mstr-new-constants gereğince soru $T \models \forall x \, (x \cdot x = 1)$ sorusuyla aynıdır. Bu cümle üç elemanlı grupta yanlıştır.
:::

::: answer chk:mstr-diagrams
1. Sekiz atomik cümle vardır ve diyagram her birini ya da değillemesini içerir. $c_0 < c_1$, $c_0 = c_0$ ve $c_1 = c_1$'i içerir. $c_1 < c_0$, $c_0 < c_0$, $c_1 < c_1$, $c_0 = c_1$ ve $c_1 = c_0$'ın değillemelerini içerir.
2. $\mathfrak{M}_M$'ye izomorf olan yapılar. Bir $\mathfrak{N}'$ modeli için @prop:mstr-diagram önermesindeki $h$ dönüşümü bir elemanter gömmedir. $\mathfrak{M}$'nin $n$ elemanı varsa $\mathfrak{N}$'nin de $n$ elemanı vardır, çünkü bunu bir cümle söyler. Demek ki $h$ örtendir ve adlara uyan bir izomorfizmadır.
3. $c_a$'nın değeri $a$ ise atomik diyagramın. $\mathbb{R}$ cismi, sabitlerin hiçbir değeri için elemanter diyagramın modeli değildir. Diyagram $\neg \exists x \, (x \cdot x = c_2)$ cümlesini içerir ve $c_2$'nin değerinin $2$ olmasını zorunlu kılar.
:::

::: answer chk:mstr-partial-maps
1. Evet. $x \mapsto x / 2$ izomorfizmasının bir kısıtlamasıdır ve bir izomorfizma bütün formülleri korur.
2. Adım 4'te. $\exists y \, \psi(a, y)$ formülü, $\psi$'nin niceleyicisi olmadığında da, bir niceleyiciyle başlar.
3. Hayır. Böyle bir dönüşüm varsa $\mathfrak{M} \equiv \mathfrak{N}$ olur. Ama bir cümle $\mathfrak{N}$'nin tam olarak $n$ elemanı olduğunu söyler ve bu cümle $\mathfrak{M}$ içinde yanlıştır.
:::

::: answer chk:mstr-chains
1. $\mathfrak{M}_m$'dir, çünkü her $M_i$, $M_m$'nin bir alt kümesidir.
2. Evet. Üç sıralama da yoğundur ve uç noktaları yoktur. Niceleyici eleme gereğince $\operatorname{DLO}$'nun modelleri arasındaki her içerme dönüşümü elemanterdir.
3. Çok sayıda küçük kümenin birleşimi her birinden büyük olabilir. Örneğin $0 < \alpha < \omega_1$ için sözlük sıralamasıyla $\alpha \times \mathbb{Q}$ sıralamaları, $\operatorname{DLO}$'nun sayılabilir modellerinden oluşan bir elemanter zincir oluşturur. $\omega_1 \times \mathbb{Q}$ birleşimi sayılamazdır.
:::

::: answer chk:mstr-sizes
1. $\lvert X_{i + 1} \rvert$ için verilen sınırda. Her formül için bir Skolem fonksiyonu vardır, dolayısıyla bir adım $\lvert \mathcal{L} \rvert \cdot \kappa$ eleman ekleyebilir ve $\lvert \mathcal{L} \rvert \leq \kappa$ ise bu çarpım $\kappa$'dır.
2. Evet, @thm:mstr-downward gereğince, çünkü $\lvert \mathcal{L} \rvert = \aleph_0 \leq \aleph_1 \leq 2^{\aleph_0} = \lvert \mathbb{R} \rvert$.
3. O zaman $\kappa = \lvert M \rvert$ ve $\mathfrak{N} = \mathfrak{M}$ olur, demek ki yeni bir şey söylemez.
:::

::: answer chk:mstr-vaught
1. $\aleph_2 > \aleph_0$ olduğundan $T_{\mathbb{Q}}$'nun bir modeli vardır. $\lvert \mathbb{R} \rvert = \aleph_2$ ise @prop:mstr-spectra önermesinin 3. maddesinde $\alpha = 2$ olur ve $T_{\mathbb{R}}$'nin $\aleph_2$ büyüklüğünde $\aleph_0 + 2 = \aleph_0$ modeli vardır.
2. Madde 2, $K = \mathbb{F}_2$ için. Böyle bir grupta $x + y + x + y = 0$ eşitliği $x + y = y + x$ verir, dolayısıyla grup $\mathbb{F}_2$ üzerinde bir vektör uzayıdır. $0$ ve $1$ skalerleriyle çarpmalar $+$ ile tanımlanabilir, demek ki iki teorinin modelleri dil seçimi farkıyla aynıdır.
3. $\kappa \geq \lvert \mathcal{L}_K \rvert = \aleph_1$ koşulu sağlanmaz. Gerçekte $T_K$'nin $\aleph_0$ büyüklüğünde hiçbir modeli yoktur.
:::

::: answer chk:mstr-closure
1. Bütün $\mathbb{Q}$. $0$ ve $1$ sayıları parametresiz tanımlanabilirdir. $q \geq 1$ olmak üzere $p / q$ sayısı, $x$'in $q$ kopyasının toplamının $p$ olduğu tek $x$'tir. Negatif $p$ için bunu $q x + \lvert p \rvert = 0$ denklemi olarak yazın. $2$ parametresine ihtiyaç yoktur.
2. Bütün $\mathbb{Z}$. @ex:mstr-named-zero gereğince her tam sayı $0$'dan tanımlanabilirdir.
3. $b$'yi sabit bırakır, çünkü değer olarak geriye kalan tek nokta $b$'dir. $A = M \setminus \{b\}$'nin bütün noktalarının sabit bırakılmasını istersek, $b \notin \operatorname{acl}(A)$ olduğu hâlde hiçbir otomorfizma $b$'yi yerinden oynatmaz. Bu yüzden örnek yalnızca sonlu bir $A_0$ kümesini sabit bırakır ve sonlu karakteri kullanır.
:::

::: answer chk:mstr-imaginaries
1. Tek değişkenler için $x = y$ formülü. Sınıfları $\{a\}$ kümeleridir ve $\pi_E$, $M$'den $P_E$ üzerine birebir örten bir dönüşümdür.
2. Altı, çünkü $(25 - 1) / 4 = 6$. Kodlar $(1, 0)$, $(1, 1)$, $(1, 2)$, $(1, 3)$, $(1, 4)$ ve $(0, 1)$'dir.
3. $x \mapsto -x$ dönüşümü, $\{v, -v\}$'yi kendi üzerine götüren bir otomorfizmadır. Demek ki bir kodun her $u$ elemanını sabit bırakır ve $u = -u$, $\mathbb{F}_3$ üzerinde $u = 0$ verir. Geriye yalnızca boş sıralı ve sıfırlardan oluşan sıralılar kalır. Ama her otomorfizma bu sıralıları sabit bırakır ve en az bir otomorfizma $v$'yi, $v$'den ve $-v$'den farklı bir vektöre götürür. Demek ki kod yoktur.
:::

## Alıştırmalar

::: solution exr:mstr-named-successor
@ex:mstr-even-integers örneğindeki $\nu(x, y)$ formülü $(\mathbb{Z}, <)$ içinde $y = S(x)$ grafiğini tanımlar. $\varphi$, $S$ sembolünün bulunduğu bir formül olsun. Niceleyiciler ekleyerek onu, $S$'nin yalnızca $S(x) = y$ biçimindeki atomik formüllerde geçtiği bir biçime getirebiliriz. Örneğin $S(S(x)) < z$, $\exists u \, \exists v \, (S(x) = u \wedge S(u) = v \wedge v < z)$ olur. Şimdi her $S(x) = y$'nin yerine $\nu(x, y)$ koyun. Yeni formülün serbest değişkenleri aynıdır ve aynı kümeyi tanımlar. Demek ki $(\mathbb{Z}, <, S)$ içinde tanımlanabilen bir küme $(\mathbb{Z}, <)$ içinde aynı parametrelerle tanımlanabilir. Karşıtı her zenginleştirme için geçerlidir.
:::

::: solution exr:mstr-even-group
İki çift sayının toplamı çifttir, dolayısıyla $(2\mathbb{Z}, +)$ bir alt yapıdır. $x \mapsto x / 2$ dönüşümü $(\mathbb{Z}, +)$ üzerine bir izomorfizmadır, demek ki yapılar denktir. $\exists y \, (y + y = x)$ formülü $(\mathbb{Z}, +)$ içinde $x = 2$ için, $y = 1$ ile, doğrudur. $y + y$'nin 4'ün bir katı olduğu $(2\mathbb{Z}, +)$ içinde ise $x = 2$ için yanlıştır.
:::

::: solution exr:mstr-additive-reduct
1. $q \geq 1$ olmak üzere $\lambda = p / q$ olsun. Önce $p \geq 0$ olsun. Bir $n \geq 1$ sayısı için $n x$, $n$ tane $x$ harfiyle $x + \dots + x$ terimi olsun. $\mathbb{Q}$ üzerinde bir vektör uzayında ancak ve ancak $q w = p v$ ise $w = \lambda v$ olur. $p \geq 1$ için bu, terimler arasında bir denklemdir. $p = 0$ için $w + w = w$ formülü $w = 0$ olduğunu söyler. $p < 0$ için, bir $\exists u$ niceleyicisiyle, $q w + \lvert p \rvert v = u$ ve $u + u = u$ yazın.
2. Karmaşık eşlenik alma $\sigma$, $(\mathbb{C}, +)$'nın bir otomorfizmasıdır. $X = \{(v, iv) : v \in \mathbb{C}\}$ grafiği parametresiz tanımlanabilseydi $\sigma$, $X$'i kendi üzerine götürürdü (@thm:dfn-automorphism). Ama $\sigma$, $(1, i) \in X$'i $(1, -i)$'ye gönderir ve bu ikili $X$ içinde değildir.
:::

::: solution exr:mstr-closure-of-one
$(\mathbb{N}, S)$ içinde iki kapanış da $\mathbb{N}$'dir. $0$ sayısı $S(x) = 1$ olan tek $x$'tir ve her $n \geq 1$, bir $S(\cdots S(1) \cdots)$ teriminin değeridir. Demek ki $\mathbb{N} \subseteq \operatorname{dcl}(\{1\}) \subseteq \operatorname{acl}(\{1\})$ olur.

$(\mathbb{Q}, <)$ içinde iki kapanış da $\{1\}$'dir. $b \neq 1$ olsun. Önce $b > 1$ olsun. Her $t > 0$ rasyonel sayısı için, $x > 1$ iken $x \mapsto 1 + t(x - 1)$ ve $x \leq 1$ iken $x \mapsto x$ olan dönüşüm, $1$'i sabit bırakan bir otomorfizmadır. $b$'yi $1 + t(b - 1)$'e gönderir ve bu sayılar $1$'in üstündeki bütün rasyonel sayılardır. Demek ki $\{1\}$ üzerinde tanımlanabilen ve $b$'yi içeren bir küme sonsuzdur ve $b \notin \operatorname{acl}(\{1\})$ olur. $b < 1$ durumu, sıralama ters çevrilerek, aynıdır.
:::

::: solution exr:mstr-uncountable-language
$\mathcal{L}$'nin her $r \in \mathbb{R}$ için bir $c_r$ sabiti olsun ve başka sembolü olmasın; $T$ de $r \neq s$ için $c_r \neq c_s$ cümlelerinin kümesi olsun. $c_r$'nin değerinin $r$ olduğu $\mathbb{R}$ kümesi bir modeldir. Her modelde sabitlerin değerleri birbirinden farklıdır, dolayısıyla modelin en az $2^{\aleph_0}$ elemanı vardır ve model sayılabilir değildir. Sonuç yalnızca $\kappa \geq \lvert \mathcal{L} \rvert$ büyüklükleri hakkındadır. Burada $\lvert \mathcal{L} \rvert = 2^{\aleph_0}$ olur, demek ki sonuç sayılabilir modeller hakkında hiçbir şey söylemez.
:::

::: solution exr:mstr-union-groups
1. $G$, gruplardan oluşan $(G_i)_{i \in I}$ zincirinin birleşimi olsun. $G_i \subseteq G_j$ ise $G_i$, $G_j$'nin bir alt grubudur: $G_i$'nin $e$ birim elemanı $e \cdot e = e$ eşitliğini sağlar ve $G_j$'nin birim elemanı, $G_j$'nin bu özelliği taşıyan tek elemanıdır. Demek ki bütün $G_i$'lerin birim elemanı aynı $1$ elemanıdır. $G$'nin üç $a$, $b$, $c$ elemanı bir $G_i$ içinde yer alır. Orada $(ab)c = a(bc)$ ve $a1 = 1a = a$ geçerlidir ve $a$'nın bir tersi vardır. $G$ içindeki çarpımlar $G_i$ içindekilerdir, dolayısıyla aynısı $G$ içinde de doğrudur.
2. $U_n$, $z^{2^n} = 1$ olan $z$ karmaşık sayılarının grubu olsun. $2^n$ elemanı vardır ve $U_n \subseteq U_{n + 1}$ olur. Birleşim sonsuzdur. Birleşimi sonsuz olan bir sonlu gruplar zinciri hiçbir zaman elemanter değildir. Öyle olsaydı @thm:mstr-elementary-chain gereğince her $G_i$ birleşimin bir elemanter alt yapısı olurdu. Ama bir cümle tam olarak $\lvert G_i \rvert$ eleman olduğunu söyler.
:::

::: solution exr:mstr-sum-of-orders
$N$ sıralaması $\operatorname{DLO}$'nun bir modelidir. Bir kopyanın iki noktası arasında bu kopyanın bir noktası vardır. Birinci kopyadaki $q$ ile ikinci kopyadaki $r$ arasında birincinin $q + 1$ noktası bulunur. $N$'nin en küçük noktası $\mathbb{Q}$'nun en küçük noktası, en büyük noktası da $\mathbb{R}$'nin en büyük noktası olurdu. Demek ki uç nokta yoktur.

$\varphi(x)$ bir formül olsun. @thm:dfn-dlo-qe gereğince $\operatorname{DLO}$'nun bütün modellerinde $\varphi(x)$'e denk olan niceleyicisiz bir $\varphi'(x)$ formülü vardır. (Bir $\varphi$ cümlesi için $\operatorname{DLO}$'nun tam olduğunu kullanın.) $\mathbb{Q}$, $\mathbb{R}$ ve $N$ sıralamaları böyle modellerdir. $a$ birinci kopyada bir sıralı olsun. Kopya bir alt yapı olduğundan $\varphi'(a)$ formülünün doğruluk değeri kopyada ve $N$'de aynıdır. Demek ki $\varphi(a)$'nın doğruluk değeri kopyada ve $N$'de aynıdır. Aynı akıl yürütme ikinci kopya için de işler.
:::

::: solution exr:mstr-same-size
*Adım 1.* $a \in M$ için $c_a$ adlarını ve bir $c$ sabiti daha ekleyin. *Adım 2.* $\Sigma$, $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$ ile $a \in M$ için bütün $c \neq c_a$ cümlelerinden oluşsun. *Adım 3.* $\Sigma$'nın sonlu bir parçası $c \neq c_a$ cümlelerinin yalnızca sonlu sayıda tanesini içerir. *Adım 4.* $c$'ye bu sonlu sayıda $a$'dan farklı bir değer verilirse $\mathfrak{M}_M$ yapısı bu parçanın bir modelidir. Böyle bir değer vardır, çünkü $M$ sonsuzdur.

Kompaktlık ve @prop:mstr-diagram gereğince $\mathfrak{M}$'nin, $c$'nin değeri olan bir $e \notin M$ elemanı bulunan bir $\mathfrak{N}_1$ elemanter genişlemesi vardır. $X = M \cup \{e\}$ ve $\kappa = \lvert M \rvert$ olsun. O zaman $\lvert X \rvert + \lvert \mathcal{L} \rvert = \kappa \leq \lvert N_1 \rvert$ olur. @thm:mstr-downward gereğince $X \subseteq N$ olan, $\kappa$ büyüklüğünde bir $\mathfrak{N} \preccurlyeq \mathfrak{N}_1$ vardır. $\mathfrak{M} \preccurlyeq \mathfrak{N}_1$, $\mathfrak{N} \preccurlyeq \mathfrak{N}_1$ ve $\mathfrak{M} \subseteq \mathfrak{N}$ olmasından $\mathfrak{M} \preccurlyeq \mathfrak{N}$ elde ederiz (@prop:lsk-elementary-chain).

$\mathfrak{M}$'nin tam olarak $n$ elemanı varsa bunu bir cümle söyler. Bu cümle her elemanter genişlemede doğrudur, demek ki bir genişlemenin yeni elemanı yoktur.
:::

::: solution exr:mstr-one-bijection
$(M, f)$ bir model olsun. $f$ ya da tersiyle atılan sonlu sayıda adım bir noktadan öbürüne götürüyorsa iki noktaya denk diyelim. Her sınıf iki yönde de sonsuzdur, çünkü hiçbir $f(\cdots f(x) \cdots)$, $x$'e eşit değildir. Demek ki $f$ ile birlikte bir sınıf $(\mathbb{Z}, S)$'ye izomorftur. Bir model $\delta \geq 1$ tane böyle zincirin birleşimidir ve tersine her böyle birleşim bir modeldir. $\delta$'sı aynı olan iki model izomorftur; bir izomorfizma da zincirleri zincirlere götürür, dolayısıyla $\delta$'yı model belirler. Modelin büyüklüğü $\aleph_0 \cdot \delta = \max(\aleph_0, \delta)$'dır.

$\aleph_0$ büyüklüğü $\delta = 1, 2, 3, \dots$ ve $\delta = \aleph_0$'a karşılık gelir, demek ki $I(T, \aleph_0) = \aleph_0$ olur. Sayılamaz bir $\kappa$ büyüklüğü yalnızca $\delta = \kappa$'ya karşılık gelir, demek ki $I(T, \kappa) = 1$ olur. $T$'nin modelleri vardır, hepsi sonsuzdur ve dil sayılabilirdir. @thm:mstr-vaught gereğince, $\kappa = \aleph_1$ ile, $T$ tamdır.
:::

::: solution exr:mstr-two-classes
Bir modeli iki sınıfının $\lambda$ ve $\mu$ büyüklükleri belirler. İki model arasında ancak ve ancak büyüklük ikilileri sıra farkıyla uyuşuyorsa bir izomorfizma vardır. Modelin büyüklüğü $\max(\lambda, \mu)$'dür. $\aleph_\alpha$ büyüklüğü için bir sınıfın büyüklüğü $\aleph_\alpha$, öbürününki de $\beta \leq \alpha$ olan bir $\aleph_\beta$'dır. Demek ki $I(T, \aleph_\alpha)$, $\beta \leq \alpha$ ordinallerinin sayısıdır. Bu sayı sonlu $\alpha$ için $\alpha + 1$, sonsuz $\alpha$ için $\lvert \alpha \rvert$'dır.

Özel olarak $I(T, \aleph_0) = 1$ olur. $T$'nin sonlu modeli yoktur ve dili sayılabilirdir, dolayısıyla @thm:mstr-vaught gereğince tamdır.
:::

::: solution exr:mstr-finite-dcl
$b \in \operatorname{dcl}(A)$ ise $\{b\}$, $A$ üzerinde tanımlanabilirdir ve $A$'nın her elemanını sabit bırakan bir otomorfizma $\{b\}$'yi kendi üzerine götürür (@thm:dfn-automorphism).

Tersine, $b \notin \operatorname{dcl}(A)$ olsun. $M$ sonlu olduğundan $M$'nin yalnızca sonlu sayıda alt kümesi $A$ üzerinde tanımlanabilirdir. $X$, bunlardan $b$'yi içerenlerin kesişimi olsun. $X$, $A$ üzerinde tanımlanabilirdir, dolayısıyla $X \neq \{b\}$ olur. $c \neq b$ olan bir $c \in X$ seçin. $\psi(x)$, $A$ üzerinde $b$ için doğru olan bir formülse $X \subseteq \psi(\mathfrak{M})$ olur, demek ki $\psi$ $c$ için doğrudur. $\psi$ $b$ için yanlışsa $\neg \psi$ ile aynı akıl yürütme $\psi$'nin $c$ için yanlış olduğunu gösterir. Demek ki $A \cup \{b\}$ üzerinde, $A$'nın her elemanını sabit bırakan ve $b$'yi $c$'ye gönderen $f$ dönüşümü, $\mathfrak{M}$'den $\mathfrak{M}$'ye bir kısmi elemanter dönüşümdür. @thm:mstr-extend-map gereğince $\mathfrak{M}$'nin, $\mathfrak{M}$'nin bir $\mathfrak{M}^*$ elemanter genişlemesi içine bir $g$ elemanter gömmesine genişler. $\mathfrak{M}$ sonlu olduğundan $\mathfrak{M}^* = \mathfrak{M}$ olur ve $g$, sonlu bir kümeden kendisine birebir bir dönüşümdür, dolayısıyla örtendir. Demek ki $g$, $A$'nın her elemanını sabit bırakan ve $b$'yi $c$'ye götüren bir otomorfizmadır.
:::

::: solution exr:mstr-order-acl
1. $b \in \operatorname{acl}(A)$ olsun. O zaman $b$, $A$ üzerinde bir $\varphi(x)$ formülünün tam olarak $k$ tane olan çözümlerinden biridir. Sıralama bu $k$ çözümü bir listeye koyar. $b$ bunların $i$ numaralısı olsun. O zaman $\{b\}$'yi şunu söyleyen formül tanımlar: $\varphi(x)$ doğrudur ve $\varphi$'nin $x$'in altında tam olarak $i - 1$ çözümü vardır. Sıralama parametresiz tanımlanabildiği için bu, $A$ üzerinde bir formüldür. Demek ki $b \in \operatorname{dcl}(A)$. Öbür kapsama her zaman geçerlidir.
2. @ex:mstr-closure-field gereğince $\mathbb{C}$ cismi için $i$ sayısı $\operatorname{acl}(\emptyset)$ içindedir ve $\operatorname{dcl}(\emptyset)$ içinde değildir. Madde 1 gereğince, bir doğrusal sıralama parametresiz tanımlanabilirse bu olanaksızdır.
:::

::: solution exr:mstr-finite-models
1. $\lambda_n$, @prop:fol-at-least-n önermesindeki, en az $n$ eleman olduğunu söyleyen cümle ve $T = \{ \lambda_2 \to \lambda_n : n \geq 2 \}$ olsun. $T$'nin modelleri tek elemanlı kümeler ve sonsuz kümelerdir. Her sonsuz $\kappa$ için izomorfizma farkıyla $\kappa$ büyüklüğünde tek bir model vardır. Ama $\lambda_2$ sonsuz modellerde doğru, tek elemanlı modelde yanlıştır. Demek ki $T$ tam değildir.
2. $T' = T \cup \{\lambda_n : n \geq 1\}$ olsun. $T'$'nün modelleri $T$'nin sonsuz modelleridir. $T$'nin $\kappa$ büyüklüğünde bir modeli olduğundan $T'$'nün bir modeli vardır; sonlu modeli ise yoktur. $\kappa$-kategoriktir, çünkü $\kappa$ büyüklüğündeki modelleri $T$'ninkilerle aynıdır. @thm:mstr-vaught gereğince $T'$ tamdır. $\sigma$ bir cümle olsun. O zaman $T' \models \sigma$ ya da $T' \models \neg \sigma$ olur. Birinci durumda $T' \cup \{\neg \sigma\}$'nın modeli yoktur. Kompaktlık gereğince bunun modeli olmayan sonlu bir parçası vardır, dolayısıyla $T \cup \{\lambda_1, \dots, \lambda_n, \neg \sigma\}$'nın modeli olmayacak biçimde bir $n$ vardır. Demek ki $\sigma$, $T$'nin en az $n$ elemanlı bütün modellerinde doğrudur. İkinci durumda aynı akıl yürütme, bir $n$ için $\sigma$'nın bunların hepsinde yanlış olduğunu gösterir.
:::

::: solution exr:mstr-automorphisms-eq
*Bir genişleme vardır.* $\sigma$, $\mathfrak{M}$'nin bir otomorfizması olsun. $a \in M$ için $\hat\sigma(a) = \sigma(a)$ ve sınıflar için $\hat\sigma(a / E) = \sigma(a) / E$ koyun. Bu iyi tanımlı ve birebirdir, çünkü $\varepsilon$'un parametresi yoktur, dolayısıyla $\varepsilon(a, a')$ ancak ve ancak $\varepsilon(\sigma(a), \sigma(a'))$ doğruysa doğrudur. Örtendir, çünkü $a / E = \hat\sigma(\sigma^{-1}(a) / E)$. Her türü kendi üzerine götürür ve gerçek sıralılar üzerinde $\pi_E$'ye uyar. $\sigma$ uyduğu için $\mathcal{L}$'nin sembollerine $M$ üzerinde uyar. Bir fonksiyonun bir argümanı gerçek değilse değer birinci argümandır ve $\hat\sigma$ bu kurala da uyar. $\mathcal{L}$'nin bir bağıntısı böyle argümanlar için ve onların görüntüleri için yanlıştır. Demek ki $\hat\sigma$, $\mathfrak{M}^{\mathrm{eq}}$'nun bir otomorfizmasıdır.

*Başkası yoktur.* $\tau$, $\mathfrak{M}^{\mathrm{eq}}$'nun $\sigma$'yı genişleten bir otomorfizması olsun. O zaman $\tau(a / E) = \tau(\pi_E(a)) = \pi_E(\tau(a)) = \pi_E(\sigma(a)) = \sigma(a) / E$ olur. $\mathfrak{M}^{\mathrm{eq}}$'nun her elemanı gerçektir ya da bir sınıftır, demek ki $\tau = \hat\sigma$ olur.

*Gruplar.* $\mathfrak{M}^{\mathrm{eq}}$'nun bir otomorfizması $P$'yi $P$ üzerine götürür ve $M$'ye kısıtlaması $\mathfrak{M}$'nin bir otomorfizmasıdır. Bu kısıtlama işlemi bir grup homomorfizmasıdır. Yukarıdaki iki parça gereğince örten ve birebirdir.
:::

::: solution exr:mstr-dense-codes
@lem:mstr-codes lemmasındaki testi kullanırız.

1. $a$, birbirinden farklı $k$ elemanı olan bir sıralı $n$-li ve $d = (d_1, \dots, d_k)$ bunların artan sırada listesi olsun. $\psi(x, w)$; $w_1 < \dots < w_k$ olduğunu, her $x_i$'nin bir $w_j$'ye eşit olduğunu ve her $w_j$'nin bir $x_i$'ye eşit olduğunu söylesin. $\psi(x, d)$'nin çözümleri, elemanlarının kümesi $\{d_1, \dots, d_k\}$ olan sıralılardır; bu da $a$'nın sınıfıdır. $\psi(x, w)$ aynı sınıfı tanımlıyorsa $a$ bir çözümdür. Demek ki $w$, $a$'nın elemanlarının artan listesidir ve $w = d$ olur.
2. @prop:dfn-dlo-definable gereğince $X$, noktaların ve aralıkların sonlu bir birleşimidir. $p \in \mathbb{Q}$ çevresindeki her açık aralık $X$'in noktalarını da $X$'in dışındaki noktaları da içeriyorsa $p$'ye $X$'in bir *sınır noktası* deyin. Yalnızca noktalar ve aralıkların uçları sınır noktası olabilir, dolayısıyla bunlardan sonlu sayıda vardır. $d = (d_1, \dots, d_m)$ bunların artan listesi olsun. Sınır noktası bulunmayan bir açık aralıkta $X$ ya bütün noktaları içerir ya da hiçbirini içermez. Yoksa aralıkta, tam olarak biri $X$ içinde olan $u < v$ noktaları bulunur. İlk cümledeki noktalar ve uçlar, $u$'dan $v$'ye aralığı $X$'in değişmediği sonlu sayıda parçaya böler. $X$ bu noktalardan birinde değişir ve bu bir sınır noktasıdır.

   Demek ki $X$'i $d$ ve bir $s$ *örüntüsü* verir. Örüntü, her $d_j$ noktası için ve bu noktaların arasındaki, altındaki ve üstündeki $m + 1$ açık aralığın her biri için onun $X$'e ait olup olmadığını söyler. Her $j$ için örüntü, $d_j$'de ve onun iki yanındaki aralıklarda aynı değildir, çünkü $d_j$ bir sınır noktasıdır. $\psi(w', w)$; $w_1 < \dots < w_m$ olduğunu ve $\varphi(\mathbb{Q}, w')$'nün $w_1, \dots, w_m$ noktaları için örüntüsü $s$ olan küme olduğunu söylesin. $w = d$ için $w'$ çözümleri $\varphi(\mathbb{Q}, w') = X$ olan sıralılardır; bu da $b / E$'dir. $\psi(w', w)$'nin aynı sınıfı tanımladığını varsayalım. O zaman $b$ bir çözümdür, dolayısıyla $X$'in $w$'nin noktaları için örüntüsü $s$'dir. $s$'nin özelliği gereğince her $w_j$, $X$'in bir sınır noktasıdır ve başka hiçbir nokta sınır noktası değildir. Demek ki $w = d$ olur. $m = 0$ ise $X$, $\emptyset$ ya da $\mathbb{Q}$'dur ve boş sıralı bir koddur.
:::

::: solution exr:mstr-sums-of-z
Uzaklık için $\delta$ yazın ve $\infty$ her sayıdan büyük olsun. $x < y < z$ için, $\infty + t = \infty$ olmak üzere, $\delta(x, z) = \delta(x, y) + \delta(y, z)$ olur. Gerçekten de $x$ ve $z$ aynı kopyadaysa $y$ de o kopyadadır.

1. Koşulun komşular için geçerli olduğunu varsayalım ve $i < j$ olsun. O zaman $\delta(a_i, a_j)$, $a_i$'den $a_j$'ye kadar komşuların uzaklıklarının toplamıdır. Bu uzaklıkların hepsi iki yanda uyuşuyorsa toplamlar uyuşur. Uyuşmuyorsa bunlardan en az biri iki yanda da en az $2^n$'dir, dolayısıyla iki toplam da öyledir.

2. Simetri gereğince $c \in L \times \mathbb{Z}$ olsun. $c = a_i$ ise $c' = b_i$ alın; sıralılar uzamaz. Sıralılar boşsa herhangi bir $c'$ noktası alın. Öbür durumlarda, madde 1 gereğince, yeni komşulara bakmak yeter.

   - *$c < a_1$.* $\delta(c, a_1) < 2^n$ ise $c'$, $b_1$'in kopyasında $b_1$'in $\delta(c, a_1)$ altındaki nokta olsun. Değilse $c'$, $b_1$'in $2^n$ altında olsun. $c$'nin son $a_i$'nin üstünde olduğu durum aynıdır.
   - *$a_i < c < a_{i + 1}$ ve $\delta(a_i, c) < 2^n$.* $c'$, $b_i$'nin $t = \delta(a_i, c)$ üstünde olsun. $D = \delta(a_i, a_{i + 1})$ ve $D' = \delta(b_i, b_{i + 1})$ olsun. $D = D'$ sonluysa $c' < b_{i + 1}$ olur ve $c$ ile $c'$'nün sonraki noktalara uzaklıklarının ikisi de $D - t$'dir. Değilse $D$ ve $D'$ en az $2^{n + 1}$'dir. Demek ki $c' < b_{i + 1}$ olur ve iki uzaklık da $2^{n + 1} - 2^n = 2^n$'den büyüktür.
   - *$a_i < c < a_{i + 1}$ ve $\delta(c, a_{i + 1}) < 2^n$.* Bu, öbür uçtan aynısıdır.
   - *$a_i < c < a_{i + 1}$ ve iki uzaklık da en az $2^n$.* O zaman $D \geq 2^{n + 1}$ olur. $D = D'$ sonluysa $c'$, $b_i$'nin $\delta(a_i, c)$ üstünde olsun; iki yeni uzaklık da uyuşur. Değilse $D' \geq 2^{n + 1}$ olur. $c'$, $b_i$'nin $2^n$ üstünde olsun. $c'$'den $b_{i + 1}$'e uzaklık $D' - 2^n \geq 2^n$'dir.

3. $a$, $L \times \mathbb{Z}$ içinde artan sırada ve yinelemesiz bir sıralı olsun. $L \subseteq L'$ olduğundan noktalarının $L' \times \mathbb{Z}$ içindeki uzaklıkları aynıdır. Demek ki $a$ ve $a$ her $n$ için $n$-yakındır. $n$ turluk oyunda Kopyalayan madde 2'ye göre cevap verir ve her turdan sonra, $r$ kalan turların sayısı olmak üzere, iki sıralı $r$-yakındır. Sonunda iki sıralının sırası aynıdır, dolayısıyla Kopyalayan kazanır. @thm:dfn-ef gereğince rankı en çok $n$ olan $\varphi(a)$ formüllerinin doğruluk değeri iki sıralamada aynıdır. Her formülün bir rankı vardır. Yinelemeler ve elemanların başka bir sırası yalnızca değişkenleri yeniden adlandırır; boş sıralı da buna dâhildir. Demek ki $L \times \mathbb{Z} \preccurlyeq L' \times \mathbb{Z}$ olur.

4. $\mathbb{Z} + \mathbb{Z}$ sıralaması, iki noktalı bir $L'$ sıralaması için $L' \times \mathbb{Z}$'dir. İki kopya, tek noktalı iki $L$ alt sıralaması için $L \times \mathbb{Z}$'dir. Madde 3 gereğince ikisi de elemanter alt yapıdır. Her biri $(\mathbb{Z}, <)$'ye izomorftur, demek ki $(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$ olur.
:::

::: solution exr:mstr-many-orders
Teori $\operatorname{DLO}$'dur. Cantor teoremi gereğince bir sayılabilir modeli vardır. $S \subseteq \omega_1$ için $L_S$ ipucundaki sıralama olsun.

*$L_S$, $\aleph_1$ büyüklüğünde bir modeldir.* $W$ sıralaması, @prop:mstr-spectra ispatındaki gibi, yoğundur ve uç noktası yoktur; $W^*$ ve $\mathbb{Q}$ da öyledir. $W$'nin en büyük noktası olmadığından $D_\alpha$ içinde $w \in W$ ile $p_\alpha$ arasında noktalar vardır; $W^*$ ve $\mathbb{Q}$'nun en küçük noktası olmadığından $p_\alpha$ ile üstündeki bir nokta arasında da noktalar vardır. $D_\alpha$'nın uç noktası yoktur. Demek ki $D_\alpha$'ları art arda koyan $L_S$ sıralaması yoğundur ve uç noktası yoktur. Büyüklüğü $\aleph_1 \cdot \aleph_1 = \aleph_1$'dir.

*$p_\alpha$ noktalarını bulmak.* $p$'nin altındaki noktalardan oluşan her sayılabilir kümenin yine $p$'nin altında bir üst sınırı varsa $p$ noktasına *soldan uzak* deyin. $W$'nin her sayılabilir alt kümesinin $W$ içinde bir üst sınırı vardır: noktalarının birinci koordinatları bir $\beta < \omega_1$ ile sınırlıdır (@ex:crd-omega-one-limit) ve $(\beta + 1, 0)$ bir üst sınırdır. Daha önceki $D_\beta$'ların noktaları $W$'nin altındadır. Demek ki $p_\alpha$ soldan uzaktır. Başka hiçbir nokta soldan uzak değildir. $p = (\beta, q)$, $W$'nin bir kopyasındaysa $n \geq 1$ için $(\beta, q - 1/n)$ noktalarının $p$'nin altında bir üst sınırı yoktur. Aynısı $\mathbb{Q}$'nun bir kopyasında $q - 1/n$ için ve sıralamanın ters çevrildiği $W^*$'ın bir kopyasında $(\beta, q + 1/n)$ için geçerlidir.

*$S$'yi bulmak.* $p$'nin üstündeki noktalardan oluşan her sayılabilir kümenin $p$'nin üstünde bir alt sınırı varsa $p$'ye *sağdan uzak* deyin. $\alpha \in S$ ise $p_\alpha$'nın üstündeki noktalar $W^*$'ın bir kopyasıyla başlar ve sonraki $D_\beta$'lar onun üstündedir. Ters çevrilmiş sıralamada yukarıdaki akıl yürütme gereğince $p_\alpha$ sağdan uzaktır. $\alpha \notin S$ ise $p_\alpha$'nın üstündeki noktalar $\mathbb{Q}$'nun bir kopyasıyla başlar. Bu kopyadaki $-1, -2, -3, \dots$ sayılarının $p_\alpha$'nın üstünde bir alt sınırı yoktur. Demek ki $p_\alpha$ sağdan uzak değildir.

*Farklı kümeler farklı sıralamalar verir.* $h \colon L_S \to L_{S'}$ bir izomorfizma olsun. Soldan uzak noktaları soldan uzak noktaların üzerine götürür. İki sıralamada da bu noktalar, $\omega_1$ sıra tipinde, $p_0 < p_1 < \cdots$ noktalarıdır. $\omega_1$'den kendi üzerine tek izomorfizma birim dönüşümdür, dolayısıyla $h$, $p_\alpha$'yı öbür sıralamanın $p_\alpha$ noktasına götürür. Bir izomorfizma “sağdan uzak” özelliğini korur. Demek ki ancak ve ancak $\alpha \in S'$ ise $\alpha \in S$ olur; yani $S = S'$. $2^{\aleph_1}$ tane $S$ kümesi vardır, dolayısıyla $\aleph_1$ büyüklüğünde en az $2^{\aleph_1}$ model vardır.

*Daha fazlası yoktur.* $\mathcal{L}$ sayılabilir olsun. $\aleph_1$ büyüklüğündeki her yapı, evreni $\omega_1$ olan bir yapıya izomorftur. $n$-li bir bağıntı $\omega_1^n$'nin bir alt kümesidir, dolayısıyla bunlardan $2^{\aleph_1}$ tane vardır. $\omega_1$ üzerinde $n$-li bir fonksiyon $\omega_1^{n + 1}$'in bir alt kümesidir, dolayısıyla en çok $2^{\aleph_1}$ tane vardır; bir sabitin de $\aleph_1$ olanaklı değeri vardır. Dilin en çok $\aleph_0$ sembolü vardır, dolayısıyla evreni bu olan en çok $(2^{\aleph_1})^{\aleph_0} = 2^{\aleph_1 \cdot \aleph_0} = 2^{\aleph_1}$ yapı vardır.
:::

::: solution exr:mstr-lean-chain
```lean
import Mathlib.ModelTheory.ElementarySubstructures

open FirstOrder Language

theorem union_isElementary {L : Language} {M : Type*} [L.Structure M]
    {ι : Type*} [Nonempty ι] (S : ι → L.ElementarySubstructure M)
    (hS : Directed (· ≤ ·) fun i => (S i).toSubstructure) :
    (⨆ i, (S i).toSubstructure).IsElementary := by
  apply Substructure.isElementary_of_exists
  intro n φ x a ha
  choose j hj using fun k => (Substructure.mem_iSup_of_directed hS).1 (x k).2
  obtain ⟨i, hi⟩ := hS.finite_le j
  let y : Fin n → S i := fun k => ⟨x k, hi k (hj k)⟩
  have h : φ.ex.Realize (default : Empty → S i) y := by
    rw [← (S i).subtype.map_boundedFormula, Subsingleton.elim (_ ∘ default) default]
    exact BoundedFormula.realize_ex.2 ⟨a, ha⟩
  obtain ⟨b, hb⟩ := BoundedFormula.realize_ex.1 h
  refine ⟨⟨b, le_iSup (fun i => (S i).toSubstructure) i b.2⟩, ?_⟩
  rw [← (S i).subtype.map_boundedFormula, Subsingleton.elim (_ ∘ default) default,
    Fin.comp_snoc] at hb
  exact hb
```

`choose` ve `obtain` satırları bütün parametreleri içeren bir $\mathfrak{N}_i$ üyesi bulur; `y`, parametrelerin $N_i$ içindeki sıralısıdır. `h` adımı $\exists z \, \varphi(y, z)$'nin $\mathfrak{N}_i$ içinde doğru olduğunu söyler, çünkü bu $\mathfrak{M}$ içinde doğrudur ve $\mathfrak{N}_i \preccurlyeq \mathfrak{M}$ olur. Demek ki $N_i$ içinde bir $b$ tanığı vardır. Son satırlar $\varphi(y, b)$'nin doğruluğunu $\mathfrak{M}$'ye geri taşır ve $b$ birleşimin içindedir.
:::
