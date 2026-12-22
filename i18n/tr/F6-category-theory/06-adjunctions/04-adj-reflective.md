---
title: Yansıtıcı alt kategoriler
source: content/F6-category-theory/06-adjunctions/04-adj-reflective.md
source_hash: "77f9ae84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:adj-abelianization içinde sağ eşlenik, değişmeli grupların gruplara içerilmesidir. Değişmeli gruplar, $\mathsf{Grp}$ kategorisinin bir [[full-subcategory|tam alt kategorisini]] oluşturur ve sol eşlenik her grubu en iyi biçimde değişmeli yapar. Bu kısım bu türden eşleniklikleri inceler.

::: definition def:adj-reflective (Yansıtıcı alt kategori)
$\mathcal{A}$, bir $\mathcal{C}$ kategorisinin tam alt kategorisi, $I \colon \mathcal{A} \to \mathcal{C}$ de içerme funktörü olsun. $I$'nın bir $R \colon \mathcal{C} \to \mathcal{A}$ sol eşleniği varsa $\mathcal{A}$'ya $\mathcal{C}$ içinde bir **yansıtıcı alt kategori** (reflective subcategory) denir. $R(X)$'e $X$'in $\mathcal{A}$ içindeki yansıması deriz.
:::

::: lean def:adj-reflective
:::

@thm:adj-universal-arrows gereğince, $\mathcal{A}$ ancak ve ancak $\mathcal{C}$'nin her $X$ nesnesi için, $\mathcal{A}$'nın bir nesnesine giden ve şu özelliği olan bir $\eta_X \colon X \to R(X)$ morfizması varsa yansıtıcıdır. Bu özellik şudur: $X$'ten $\mathcal{A}$'nın bir nesnesine giden her morfizma, $\eta_X$ üzerinden tek bir biçimde çarpanlara ayrılır. Sıradaki teorem, yansımanın $\mathcal{A}$'nın nesnelerini değiştirmediğini gösterir. Teorem, sağ eşleniği tam sadık olan her eşleniklik için geçerlidir.

::: theorem thm:adj-reflective (Tam sadık eşlenikler)
$F \dashv G$ bir eşleniklik olsun; $F \colon \mathcal{C} \to \mathcal{D}$, birimi $\eta$ ve kobirimi $\varepsilon$ olsun.

1. $G$ ancak ve ancak her $\varepsilon_Y$ bir izomorfizma ise tam sadıktır.
2. $F$ ancak ve ancak her $\eta_X$ bir izomorfizma ise tam sadıktır.
:::

::: proof
1. $Y$ ve $Y'$, $\mathcal{D}$'nin nesneleri olsun ve $b \colon Y \to Y'$ olsun. Kobirim $\varepsilon_Y = \varphi^{-1}(1_{G(Y)})$ ile verilir. @eq:adj-natural içinde $u = 1$, $h = \varepsilon_Y$ ve $k = b$ alalım:
$$ \varphi(b \circ \varepsilon_Y) = G(b) \circ \varphi(\varepsilon_Y) = G(b) . $$
Demek ki $\mathcal{D}(Y, Y')$'den $\mathcal{C}(G(Y), G(Y'))$'ye giden $b \mapsto G(b)$ fonksiyonu, önce $\varepsilon_Y^\ast \colon b \mapsto b \circ \varepsilon_Y$ fonksiyonu, sonra $\varphi$ birebir örten fonksiyonu uygulanarak elde edilir. Böylece $G$ ancak ve ancak her $Y$ ve $Y'$ için $\varepsilon_Y^\ast \colon \mathcal{D}(Y, Y') \to \mathcal{D}(F(G(Y)), Y')$ birebir örten ise tam sadıktır. $\varepsilon_Y$ bir izomorfizma ise $\varepsilon_Y^{-1}$ ile bileşke almak, $\varepsilon_Y^\ast$ fonksiyonunun tersidir. Tersine, her $\varepsilon_Y^\ast$ birebir örten olsun. $Y' = F(G(Y))$ için $s \circ \varepsilon_Y = 1_{F(G(Y))}$ olacak şekilde bir $s \colon Y \to F(G(Y))$ vardır. O zaman $(\varepsilon_Y \circ s) \circ \varepsilon_Y = \varepsilon_Y = 1_Y \circ \varepsilon_Y$ olur ve $Y' = Y$ için $\varepsilon_Y^\ast$ birebir olduğundan $\varepsilon_Y \circ s = 1_Y$ bulunur. Yani $\varepsilon_Y$, tersi $s$ olan bir izomorfizmadır.
2. $\mathcal{C}$'de $a \colon X \to X'$ olsun. Birim $\eta_{X'} = \varphi(1_{F(X')})$ ile verilir. @eq:adj-natural-inverse içinde $k = 1$, $f = \eta_{X'}$ ve $u = a$ alalım: $\varphi^{-1}(\eta_{X'} \circ a) = F(a)$. Demek ki $a \mapsto F(a)$ fonksiyonu, önce $a \mapsto \eta_{X'} \circ a$ fonksiyonu, sonra $\varphi^{-1}$ birebir örten fonksiyonu uygulanarak elde edilir. Madde 1'deki gibi, bu fonksiyonlar her $X$ ve $X'$ için ancak ve ancak her $\eta_{X'}$ bir izomorfizma ise birebir örtendir.
:::

::: lean thm:adj-reflective
:::

Yansıtıcı bir alt kategori için @thm:adj-reflective şunu söyler: $\mathcal{A}$'nın her $A$ nesnesi için $\varepsilon_A \colon R(I(A)) \to A$ kobirimi bir izomorfizmadır. İkinci üçgen özdeşliği gereğince $I(\varepsilon_A) \circ \eta_{A} = 1_A$ olur, bu yüzden $\eta_A$ da bir izomorfizmadır. Zaten $\mathcal{A}$ içinde olan bir nesne, kendi yansımasıdır.

## Cebirde ve topolojide dört yansıma

Değişmeli gruplar, $\mathsf{Grp}$ kategorisinin yansıtıcı bir alt kategorisini oluşturur; yansıma $G \mapsto G^{\mathrm{ab}}$, birim ise $\pi_G$'dir. @prop:adj-abelianization içinde kobirim bir izomorfizmadır, tıpkı @thm:adj-reflective teoreminin öngördüğü gibi.

Burulmasız değişmeli gruplar, $\mathsf{Ab}$ kategorisinin yansıtıcı bir alt kategorisini oluşturur. $T(A)$, bir $A$ değişmeli grubunun [[torsion-subgroup|burulma alt grubu]] olsun; yani sonlu mertebeli elemanların kümesi. $A/T(A)$ bölüm grubu burulmasızdır: $n \ge 1$ için $n(a + T(A)) = 0$ ise $na$ sonlu bir $m$ mertebesine sahiptir, dolayısıyla $mn a = 0$ olur ve $a \in T(A)$ bulunur. Burulmasız bir gruba giden $f \colon A \to B$ homomorfizması, sonlu mertebeli bir elemanı sonlu mertebeli bir elemana, yani $0$'a gönderir. Böylece $f$, $T(A)$ üzerinde sıfırdır ve $A \to A/T(A)$ bölüm dönüşümü üzerinden tek bir biçimde çarpanlara ayrılır. Örneğin $\mathbb{Z} \oplus \mathbb{Z}/6$ grubunun yansıması $\mathbb{Z}$'dir.

Hausdorff uzayları, $\mathsf{Top}$ kategorisinin yansıtıcı bir alt kategorisi olan $\mathsf{Haus}$'u oluşturur. Yansıma, bir [[hausdorff-space|Hausdorff uzayına]] giden hiçbir sürekli dönüşümün ayıramadığı noktaları özdeşleştirir.

::: proposition prop:adj-hausdorff (Hausdorff yansıması)
$X$ bir topolojik uzay olsun ve $E$, $X/{\sim}$ bölüm uzayı bir Hausdorff uzayı olacak şekilde $X$ üzerindeki ${\sim}$ denklik bağıntılarının kümesi olsun. $R$, $E$ içindeki bütün bağıntıların kesişimi olsun ve $q \colon X \to X/R$ bölüm dönüşümü olsun. O zaman $X/R$ bir Hausdorff uzayıdır ve bir $H$ Hausdorff uzayına giden her sürekli $f \colon X \to H$ dönüşümü, tek bir sürekli $\bar f \colon X/R \to H$ dönüşümü için $\bar f \circ q$ biçimindedir.
:::

::: proof
$E$ içindeki bir ${\sim}$ için $X \to X/{\sim}$ bölüm dönüşümü $R$'nin her sınıfında sabittir, bu yüzden $q$ üzerinden sürekli bir $X/R \to X/{\sim}$ dönüşümüyle çarpanlara ayrılır (G1, @thm:spq-quotient-universal). Bu dönüşümler birlikte sürekli bir $j \colon X/R \to \prod_{\sim \in E} X/{\sim}$ dönüşümü verir (@thm:spq-product-universal). $j$ birebirdir: $R$'nin iki sınıfının görüntüsü aynıysa bunların noktaları $E$ içindeki her ${\sim}$ ile ilişkilidir, dolayısıyla $R$ ile de ilişkilidir. Hausdorff uzaylarının çarpımı bir Hausdorff uzayıdır. Bir Hausdorff uzayına giden birebir ve sürekli bir dönüşümü olan bir uzay da Hausdorff uzayıdır, çünkü ayrık açık kümelerin ters görüntüleri ayrık açık kümelerdir. Demek ki $X/R$ bir Hausdorff uzayıdır.

$f \colon X \to H$ sürekli olsun ve $f(x) = f(x')$ olduğunda $x \sim_f x'$ diyelim. @thm:spq-quotient-universal gereğince $f$, birebir ve sürekli bir $X/{\sim_f} \to H$ dönüşümü indükler. Bu yüzden $X/{\sim_f}$ bir Hausdorff uzayıdır ve ${\sim_f}$, $E$ içindedir. Böylece $R \subseteq {\sim_f}$ olur ve $f$, $R$'nin her sınıfında sabittir. @thm:spq-quotient-universal bir kez daha uygulanırsa, tek bir sürekli $\bar f$ için $f = \bar f \circ q$ bulunur.
:::

::: lean prop:adj-hausdorff
:::

Dördüncü yansıma, G1'deki Stone-Čech kompaktlaştırmasıdır. $\mathsf{CHaus}$, $\mathsf{Top}$'un kompakt Hausdorff uzaylarından oluşan tam alt kategorisi olsun. G1, tam regüler bir $X$ uzayı için $\beta X$'i kurar, ama bu inşa her uzay için işler.

::: proposition prop:adj-stone-cech (Kompakt Hausdorff uzayları yansıtıcıdır)
$X$ bir topolojik uzay olsun, $J$ sürekli $X \to [0, 1]$ dönüşümlerinin kümesi olsun ve $e \colon X \to [0, 1]^J$, $e(x) = (u(x))_{u \in J}$ dönüşümü olsun. $\beta X$, $e(X)$'in kapanışı olsun. O zaman $\beta X$ bir kompakt Hausdorff uzayıdır ve bir $K$ kompakt Hausdorff uzayına giden her sürekli $f \colon X \to K$ dönüşümü, tek bir sürekli $\bar f \colon \beta X \to K$ dönüşümü için $\bar f \circ e$ biçimindedir. Yani $\mathsf{CHaus}$, $\mathsf{Top}$'un yansıtıcı bir alt kategorisidir.
:::

::: proof
@thm:tych-stone-cech ispatının varlık kısmını bu $X$ için okuyun. O ispat, $X$'in tam regülerliğini yalnızca $e$'nin bir gömme olduğunu göstermek için kullanır. Geri kalanlar, yani $\beta X$'in kompaktlığı, $\bar f = e_K^{-1} \circ \varphi$ inşası ve $e(X)$'in yoğunluğundan gelen teklik, her $X$ uzayı için geçerlidir. Demek ki $(\beta X, e)$, $X$'ten $\mathsf{CHaus} \to \mathsf{Top}$ içerme funktörüne giden bir evrensel oktur ve @thm:adj-universal-arrows sol eşlenik $\beta$'yı verir.
:::

::: lean prop:adj-stone-cech
:::

$X$ tam regüler olduğunda $e$ bir gömmedir ve $\beta X$, G1'deki [[stone-cech-compactification|Stone-Čech kompaktlaştırmasıdır]]. $X$ tam regüler değilse $e$ birimi noktaları özdeşleştirebilir. @fig:adj-stone-cech içindeki resim, uç durum olarak sonlu bir uzayı gösterir. Sonlu bir Hausdorff uzayı ayrıktır ve ayrık bir uzaya giden sürekli bir dönüşüm her [[top-component|bileşen]] üzerinde sabittir (G1, @thm:tcon-image). Sonlu bir uzayın sonlu sayıda bileşeni vardır, bunların her biri kapalıdır, dolayısıyla açıktır da. Bu yüzden $X$'ten bir kompakt Hausdorff uzayına giden bir fonksiyon ancak ve ancak bileşenler üzerinde sabit ise süreklidir ve sonlu bir uzayın yansıması, bileşenlerinin ayrık kümesidir.

::: figure fig:adj-stone-cech {fig=f6-adj-stone-cech width=0.85}
$X \to \beta X$ evrensel dönüşümü ve bir dönüşümün kompakt Hausdorff uzayına genişletilmesi. Sol: $\eta \colon X \to \beta X$ birimi, $X$'ten bir $K$ kompakt Hausdorff uzayına giden sürekli bir $f$ dönüşümü ve $\bar f \circ \eta = f$ olan tek sürekli $\bar f \colon \beta X \to K$ dönüşümü (kesikli). Sağ: sonlu bir uzayın yansıması. Sonlu bir Hausdorff uzayı ayrıktır, bu yüzden $\beta X$, $X$'in bağlantılı bileşenlerinin kümesidir ve $\eta$ bir noktayı bileşenine gönderir. Burada $X$'in noktaları $1$, $2$, $3$, $4$'tür ve açık kümeleri $\{1\}$, $\{1, 2\}$, $\{3\}$ ve $\{3, 4\}$ tarafından üretilir. Program en çok $3$ noktalı topolojileri listeler ve Hausdorff olanların ayrık olduğunu kontrol eder. Sonra $3$ noktalı $29$ topolojinin her birini ve resimdeki $X$ uzayını alır. Her biri için, en çok $3$ noktalı ayrık bir $K$ uzayına giden sürekli dönüşümlerin $k \circ \eta$ biçimindeki dönüşümler olduğunu ve her birinin bileşenlerden $K$'ye giden tek bir $k$ fonksiyonuyla elde edildiğini kontrol eder.
:::

Bu örneklerde yansıma, $X$'in bir bölüm uzayıdır ya da $X$'in bir görüntüsünün kapanışıdır. Bu tipiktir: bir yansımanın birimi, elemanları özdeşleştirerek ya da limitler ekleyerek bir özelliği zorlar.

## Yansıtıcı olmayan bir alt kategori

Cisimler, $\mathsf{CRing}$ kategorisinin tam alt kategorisi $\mathsf{Field}$'i oluşturur, çünkü cisimler arasındaki bir halka homomorfizması bir cisim homomorfizmasıdır. Bu alt kategori yansıtıcı değildir. $\mathbb{Z}$'nin bir yansıması, bir $K$ cismi ve bir $\mathbb{Z} \to K$ homomorfizması olurdu; bir cisme giden her $\mathbb{Z} \to L$ homomorfizması bunun üzerinden çarpanlara ayrılırdı. $\mathbb{Z}$, $\mathsf{CRing}$ içinde başlangıç nesnesi olduğundan, böyle bir $K$'den her cisme giden tek bir homomorfizma olurdu. @sec:adj-free kısmında olduğu gibi $K$'den hem $\mathbb{F}_2$'ye hem de $\mathbb{Q}$'ya birer homomorfizma olurdu ve bu mümkün değildir. Bir $D$ tamlık bölgesi için kesirler cismi, morfizmaları birebir homomorfizmalar olan farklı türden bir yansımadır (@exr:adj-fractions).

::: check chk:adj-reflective
1. $\mathbb{Z}/4 \oplus \mathbb{Z}^2 \oplus \mathbb{Q}/\mathbb{Z}$ grubunun burulmasız değişmeli gruplardaki yansımasını hesaplayın.
2. $X = \{1, 2\}$ olsun ve açık kümeleri $\varnothing$, $\{1\}$ ve $X$ olsun. $X$'in Hausdorff yansımasını ve $X$'ten $3$ noktalı bir ayrık uzaya giden sürekli dönüşümlerin sayısını hesaplayın.
3. @prop:adj-discrete-indiscrete içindeki $D \dashv U$ eşlenikliğinde $D$ tam sadık mıdır? $U$ tam sadık mıdır? @thm:adj-reflective teoremini kullanın.
:::
