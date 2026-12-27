---
title: Homomorfizmalar ve kapalı alt gruplar
source: content/G4-manifolds/12-lie-groups/05-lgp-closed-subgroups.md
source_hash: "4072ef4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$ determinant dönüşümü pürüzsüz ve çarpımsaldır, $I$ noktasındaki türevi de izdir (@sec:sie-level-sets). $S^1$'den $SO(2)$ üzerine giden $e^{i\theta} \mapsto R_\theta$ dönüşümü de pürüzsüz ve çarpımsaldır. Bu türden dönüşümler bu bölümün bütün yapısını kendileriyle taşır ve bu kısım bunun nasıl olduğunu gösterir. Sonra @sec:lgp-matrix-groups kısmında açık kalan bir soruyu yanıtlar: $\mathrm{GL}_n(\mathbb{R})$'nin hangi alt grupları altmanifolddur.

::: definition def:lgp-homomorphism (Lie grubu homomorfizması)
Lie grupları arasında, her $g, h \in G$ için $F(gh) = F(g) F(h)$ koşulunu sağlayan pürüzsüz bir $F \colon G \to H$ dönüşümüne **Lie grubu homomorfizması** (Lie group homomorphism) denir. $F$ aynı zamanda bir difeomorfizma ise $F$'ye Lie gruplarının bir izomorfizması denir.
:::

::: lean def:lgp-homomorphism
:::

Tek parametreli bir alt grup, bir $\mathbb{R} \to G$ Lie grubu homomorfizmasıdır. $\mathbb{R} \to S^1$, $t \mapsto e^{it}$ dönüşümü, $S^1$ üzerine giden ve çekirdeği $2\pi\mathbb{Z}$ olan bir homomorfizmadır. Her $g \in G$ için $C_g(h) = g h g^{-1}$ eşlemesi, $G$'nin kendi üzerine bir izomorfizmasıdır.

::: theorem thm:lgp-homomorphism (Homomorfizmalar ve türevleri) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
$F \colon G \to H$ bir Lie grubu homomorfizması olsun ve $\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$ olsun.

1. Her $v \in \mathfrak{g}$ için $F(\exp v) = \exp\big( \varphi(v) \big)$ olur.
2. $\varphi$ bir Lie cebiri homomorfizmasıdır: $\varphi([v, w]) = [\varphi(v), \varphi(w)]$.
3. $G$ bağlantılı ise $F$, $\varphi$ tarafından belirlenir.
:::

::: proof
1. $t \mapsto F(\exp tv)$ eğrisi, iki homomorfizmanın bileşkesi olarak $H$'nin tek parametreli bir alt grubudur. $0$ noktasındaki hızı $dF_e(v) = \varphi(v)$'dir. @thm:lgp-exponential gereğince bu eğri $t \mapsto \exp\big( t\varphi(v) \big)$ eğrisidir. $t = 1$ alın.
2. $F$ bir homomorfizma olduğundan $F \circ L_g = L_{F(g)} \circ F$ olur. $e$ noktasında türev alıp $v$'ye uygulayın:
$$ dF_g \big( v^L(g) \big) = d(L_{F(g)})_e \, \varphi(v) = \varphi(v)^L\big( F(g) \big) . $$
Demek ki $v^L$ alanı $\varphi(v)^L$ ile, $w^L$ alanı da $\varphi(w)^L$ ile $F$-ilişkilidir. @thm:vff-bracket-jacobi teoreminin 4. maddesi gereğince, $[v^L, w^L] = [v, w]^L$ alanı $[\varphi(v)^L, \varphi(w)^L] = [\varphi(v), \varphi(w)]^L$ ile $F$-ilişkilidir. $e$ noktasında hesaplayın: $\varphi([v, w]) = [\varphi(v), \varphi(w)]$.
3. $F_1$ ve $F_2$, $e$ noktasında aynı türeve sahip homomorfizmalar olsun. 1. maddeye göre bunlar $\exp(\mathfrak{g})$ üzerinde ve dolayısıyla onun ürettiği alt grupta aynıdır. @lem:lgp-generated gereğince bu alt grup $G$'dir.
:::

3\. madde, her Lie cebiri homomorfizmasının bir grup homomorfizmasından geldiğini söylemez. $\mathbb{R}$'nin birim dönüşümü, $\mathbb{R} \to S^1$, $t \mapsto e^{it}$ dönüşümünün türevidir. Ama türevi birim dönüşüm olan hiçbir $S^1 \to \mathbb{R}$ homomorfizması yoktur. Kompakt bir grubun $\mathbb{R}$ içindeki görüntüsü kompakt bir alt grup, yani $\{0\}$ olurdu. @sec:lgp-su2-so3 kısmı aynı başarısızlıkla $SO(3)$'te karşılaşır.

İlk sonuç, homomorfizma teoreminin hemen verdiği bir formüldür.

::: proposition prop:lgp-det-exp (Determinant ve iz) {lean="none: Mathlib has the matrix exponential, but not this formula"}
Her $A \in M(n, \mathbb{R})$ için
$$ \det e^A = e^{\operatorname{tr} A} . $$ {#eq:lgp-det-exp}
:::

::: proof
$\det \colon \mathrm{GL}_n(\mathbb{R}) \to \mathrm{GL}_1(\mathbb{R}) = \mathbb{R}^{\times}$ dönüşümü, $d\det_I = \operatorname{tr}$ olan bir Lie grubu homomorfizmasıdır (@sec:sie-level-sets). @prop:lgp-exp-local önermesi $1 \times 1$ matrislere uygulanırsa $\mathbb{R}^{\times}$'nin üstel dönüşümünün olağan $e^x$ olduğu görülür. @thm:lgp-homomorphism teoreminin 1. maddesi $\det e^A = e^{\operatorname{tr} A}$ verir.
:::

Köşegen bir $A$ için formül $\prod e^{a_{ii}} = e^{\sum a_{ii}}$ olur. Üçgensel bir $A$ için $e^A$'nın köşegeni $e^{a_{ii}}$'dir. Yukarıdaki ispat bunların hiçbirine ihtiyaç duymaz. Ayrıca $\exp$ dönüşümünün izi $0$ olan matrisleri $SL(n, \mathbb{R})$ içine gönderdiğini ve $\det e^A > 0$ olduğunu, yani $e^A$'nın her zaman $\mathrm{GL}_n(\mathbb{R})$'nin birim bileşeninde yer aldığını yeniden gösterir.

1\. maddeyi bir matris grubunun $C_g$ eşlemesine uygulayın. Bunun $I$ noktasındaki türevi $X \mapsto gXg^{-1}$ dönüşümüdür ve $\operatorname{Ad}(g)$ adını alır. 1. madde $g e^X g^{-1} = e^{gXg^{-1}}$ der, bu seriden de çıkar. $SO(3)$'te $\operatorname{Ad}(R) \hat{\mathbf{w}} = R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$ olur (@chk:lgp-closed-subgroups). Yani $R \, R(\mathbf{n}, \theta) R^{\mathsf{T}} = R(R\mathbf{n}, \theta)$: bir dönmeyi eşlemek eksenini taşır, açısını korur.

## Kapalı alt grup teoremi

@prop:lgp-dimensions içindeki her matris grubu, denklemlerle kesilmiş, $\mathrm{GL}_n(\mathbb{R})$'nin kapalı bir alt kümesidir ve her biri bir altmanifolddur. Sıradaki teorem, birinci özelliğin ikincisini türevi alınacak hiçbir denklem olmadan kendiliğinden verdiğini söyler. Matris grupları için von Neumann'a [@vonneumann1929], genel durum için Cartan'a [@cartan1930] aittir.

::: theorem thm:lgp-closed-subgroup (Matris gruplarının kapalı alt grupları) {lean="none: Mathlib has no closed subgroup theorem"}
$H$, $\mathrm{GL}_n(\mathbb{R})$'nin kapalı bir alt küme olan bir alt grubu olsun. O zaman $H$ gömülü bir altmanifolddur, yani bir matris Lie grubudur ve Lie cebiri şudur:
$$ \mathfrak{h} = \{ X \in M(n, \mathbb{R}) : e^{tX} \in H \text{, şu değerlerin her biri için: } t \in \mathbb{R} \} . $$ {#eq:lgp-closed-algebra}
:::

Bu teoreme **kapalı alt grup teoremi** (closed subgroup theorem) denir. Herhangi bir Lie grubunun kapalı alt grubu için olan sürümünün ispatı aynıdır, yalnızca $e^X$ yerine @def:lgp-exponential tanımındaki üstel dönüşüm kullanılır. İspatta $\lVert \cdot \rVert$, $M(n, \mathbb{R})$ üzerinde bir normdur ve $\log$, @prop:lgp-exp-local önermesindeki $\mathrm{GL}_n(\mathbb{R})$ içinde $I$ yakınında $\exp$'in tersidir.

::: proof
*Adım 1: $\mathfrak{h}$, $M(n, \mathbb{R})$'nin bir Lie alt cebiridir.* $X \in \mathfrak{h}$ ise her $s$ için $sX \in \mathfrak{h}$ olur. $X, Y \in \mathfrak{h}$ olsun. Büyük $k$ için şu eşitlik geçerlidir:
$$ e^{X/k} e^{Y/k} = \Big( I + \frac{X}{k} + O(k^{-2}) \Big) \Big( I + \frac{Y}{k} + O(k^{-2}) \Big) = I + \frac{X + Y}{k} + O(k^{-2}) , $$
bu ifade $\log$'un tanım kümesindedir ve $\log(e^{X/k} e^{Y/k}) = (X + Y)/k + O(k^{-2})$ elde edilir. Böylece
$$ \big( e^{X/k} e^{Y/k} \big)^k = \exp\big( k \log(e^{X/k} e^{Y/k}) \big) = \exp\big( X + Y + O(k^{-1}) \big) \longrightarrow e^{X + Y} . $$ {#eq:lgp-lie-product}
Sol taraf her $k$ için $H$ içindedir ve $H$ kapalıdır, dolayısıyla $e^{X + Y} \in H$ olur. Aynısı $tX$ ve $tY$ ile yapılırsa $X + Y \in \mathfrak{h}$ çıkar. Demek ki $\mathfrak{h}$ doğrusal bir alt uzaydır ve $M(n, \mathbb{R})$'nin kapalı bir alt kümesidir. Parantez için, $e^{tX} e^{sY} e^{-tX} = e^{s \, e^{tX} Y e^{-tX}}$ her $s$ için $H$ içindedir, dolayısıyla $e^{tX} Y e^{-tX} \in \mathfrak{h}$ olur. O hâlde $\frac{1}{t}\big( e^{tX} Y e^{-tX} - Y \big)$ fark bölümleri $\mathfrak{h}$ içindedir ve $t \to 0$ iken limitleri $XY - YX$ de öyledir.

*Adım 2: $\mathfrak{h}$ dışındaki küçük üstel değerler $H$'yi ıskalar.* $M(n, \mathbb{R}) = \mathfrak{h} \oplus \mathfrak{m}$ olacak şekilde bir $\mathfrak{m}$ tümleyeni seçin. Şunu iddia ediyoruz: öyle bir $\varepsilon > 0$ vardır ki $0 < \lVert Y \rVert < \varepsilon$ olan her $Y \in \mathfrak{m}$ için $e^Y \notin H$ olur. Değilse, $Y_k \in \mathfrak{m}$, $Y_k \ne 0$, $Y_k \to 0$ ve $e^{Y_k} \in H$ olan $Y_k$ vardır. $Y_k / \lVert Y_k \rVert \to Y$ olacak şekilde bir alt diziye geçin. Bu durumda $Y \in \mathfrak{m}$ ve $\lVert Y \rVert = 1$ olur. $t$'yi sabitleyin ve $m_k$, $t / \lVert Y_k \rVert$ sayısının tam kısmı olsun. O zaman $e^{m_k Y_k} = (e^{Y_k})^{m_k} \in H$ olur ve $\big| m_k \lVert Y_k \rVert - t \big| \le \lVert Y_k \rVert$ olduğundan $m_k Y_k \to tY$ olur. $H$ kapalı olduğundan $e^{tY} \in H$ bulunur. Bu her $t$ için geçerlidir, dolayısıyla $Y \in \mathfrak{h} \cap \mathfrak{m} = \{0\}$ olur ve bu $\lVert Y \rVert = 1$ ile çelişir.

*Adım 3: bir dilim haritası.* $\Phi \colon \mathfrak{h} \times \mathfrak{m} \to \mathrm{GL}_n(\mathbb{R})$, $\Phi(X, Y) = e^X e^Y$ olsun. Bunun $(0, 0)$ noktasındaki türevi, $M(n, \mathbb{R})$ üzerine bir izomorfizma olan $(X, Y) \mapsto X + Y$ dönüşümüdür. Ters fonksiyon teoremi gereğince $\Phi$, $(0, 0)$ noktasının bir $U_{\mathfrak{h}} \times U_{\mathfrak{m}}$ komşuluğunu, $I$'yı içeren açık bir $W$ kümesi üzerine difeomorf olarak gönderir ve $U_{\mathfrak{m}}$'yi Adım 2'deki $\varepsilon$ yarıçaplı yuvarın içinde alırız. $X \in U_{\mathfrak{h}}$, $Y \in U_{\mathfrak{m}}$ için $g = e^X e^Y \in W$ olsun. $g \in H$ ise $e^Y = e^{-X} g \in H$ olur, dolayısıyla Adım 2 gereğince $Y = 0$ çıkar. Tersine $e^X \in H$ olur. Böylece şu eşitlik bulunur:
$$ H \cap W = \Phi(U_{\mathfrak{h}} \times \{0\}) . $$
$\mathfrak{h}$ ve $\mathfrak{m}$ tabanlarıyla $\Phi^{-1}$, $H$ için $I$ noktasında bir dilim haritasıdır (@def:sie-slice-chart). $h \in H$ noktasında, $L_h$ sol ötelemesi $\mathrm{GL}_n(\mathbb{R})$'nin $H$'yi $H$ üzerine gönderen bir difeomorfizmasıdır, dolayısıyla $L_h \circ \Phi$ dönüşümü $h$ noktasında bir dilim haritası verir. @thm:sie-slice-chart gereğince $H$ gömülü bir altmanifolddur ve $I$ noktasındaki teğet uzayı, $d\Phi_{(0, 0)}$'nin $\mathfrak{h} \times \{0\}$ üzerindeki görüntüsü, yani $\mathfrak{h}$'dir.
:::

@eq:lgp-lie-product limiti **Lie çarpım formülü** (Lie product formula) olarak bilinir. $X + Y$ boyunca akışın, $X$ ve $Y$ boyunca sırayla alınan kısa akışların limiti olduğunu söyler. Bu, @prop:vff-bracket-gap içindeki akışlar karesiyle aynı fikirdir.

Birkaç sonuç söylemeye değer. $SU(2)$'nin merkezi, bir vektörün $SO(3)$ altındaki sabitleyeni ve verilen bir matrisle değişmeli olan matrislerin grubu kapalı alt gruplardır, dolayısıyla hepsi Lie gruplarıdır.

Kapalılık koşulu atılamaz. $\mathrm{GL}_2(\mathbb{C})$ içindeki $\operatorname{diag}(e^{it}, e^{is})$ köşegen matrisleri olarak görülen $T^2 = S^1 \times S^1$ simidinde, $\{ (e^{it}, e^{i\sqrt{2}t}) : t \in \mathbb{R} \}$ kümesi bir alt gruptur. Bu, @prop:sie-dense-line içindeki yoğun doğrudur: gömülü olmayan, daldırılmış bir altmanifolddur. Kapanışı, daha büyük boyutlu kapalı bir alt grup olan $T^2$'nin tamamıdır. Buna karşılık eğimi $2/3$ olan doğru bir çembere kapanır (@fig:lgp-dense-subgroup).

::: figure fig:lgp-dense-subgroup {fig=g4-lgp-dense-subgroup width=1.0}
$T^2$ simidinin iki tek parametreli alt grubu. (a) Eğim $2/3$: $(e^{3it}, e^{2it})$ eğrisi $t = 2\pi$ sonrasında kapanır, kapalı bir alt gruptur, yani $T^2$ içine gömülü bir çemberdir. (b) Eğim $\sqrt{2}$: $0 \le t \le 40$ için $(e^{it}, e^{i\sqrt{2}t})$ eğrisi hiç kapanmaz ve sonunda $T^2$'nin her noktasına yaklaşır.
:::

## Alt cebirlerden alt gruplar

Kapalı bir alt grubun bir Lie alt cebiri vardır ve @thm:lgp-homomorphism teoreminin 2. maddesi, içerme dönüşümünün parantezleri parantezlere taşıdığını söyler. Karşıtı ise Bölüm 11'deki Frobenius teoreminden geçer; o bölüm bunu önceden haber vermişti.

::: proposition prop:lgp-subalgebra (Alt cebirler alt grupları verir) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
$G$ bir Lie grubu ve $\mathfrak{h} \subseteq \mathfrak{g}$ bir Lie alt cebiri olsun. O zaman $D_g = \{ v^L(g) : v \in \mathfrak{h} \}$ distribüsyonunun $e$ noktasından geçen yaprağı bir $H$ alt grubudur. Bu $H$ aynı zamanda daldırılmış bir altmanifolddur ve Lie cebiri $\mathfrak{h}$ olan bir Lie grubudur.
:::

Bir taslak veriyoruz. $D$ distribüsyonu, $v$ değerleri $\mathfrak{h}$'nin bir tabanında dolaşırken $v^L$ alanlarınca gerilir ve $[v, w] \in \mathfrak{h}$ olmak üzere $[v^L, w^L] = [v, w]^L$ olur, dolayısıyla $D$ involütiftir. @thm:frb-global-frobenius yaprakları verir. Her $L_g$, $D$'yi kendine gönderir, dolayısıyla yaprakları yapraklara gönderir. $h \in H$ için $L_{h^{-1}}$, $H$ yaprağını $h^{-1}h = e$ noktasından geçen bir yaprağa, yani yine $H$'ye gönderir. Böylece her $h \in H$ için $h^{-1}H = H$ olur ve $H$ bir alt gruptur. Yaprak üzerinde grup işlemlerinin pürüzsüzlüğü, Bölüm 11'in ispatlamadığı bir yaprak özelliğine ihtiyaç duyar [@lee2013]. $\mathfrak{h}$'nin $(1, \sqrt{2})$ ile gerildiği $T^2$'de yapraklar @prop:frb-kronecker-leaves içindeki doğrulardır ve $H$ yoğun doğrudur.

::: check chk:lgp-closed-subgroups
1. $R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$ eşitliğinden yola çıkarak $R \in SO(3)$ için $R \hat{\mathbf{w}} R^{\mathsf{T}} = \widehat{R\mathbf{w}}$ olduğunu gösterin.
2. @eq:lgp-closed-algebra eşitliğini kullanarak, $\mathrm{GL}_2(\mathbb{R})$'nin, köşegeninde $1$ olan üst üçgensel matrislerden oluşan kapalı alt grubunun Lie cebirini bulun.
3. $e^{i\theta} \mapsto R_{2\theta}$ dönüşümü $S^1$'den $SO(2)$'ye bir Lie grubu homomorfizması mıdır? $1$ noktasındaki türevi nedir ve çekirdeği nedir?
:::
