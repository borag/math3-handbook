---
title: Stone-Čech kompaktlaştırması
source: content/G1-topology/09-tychonoff/05-tych-stone-cech.md
source_hash: "4bef34d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:tcpt-one-point içindeki tek nokta kompaktlaştırması, yerel kompakt bir Hausdorff uzayına olabildiğince az nokta ekler. Bu kısım ise olabildiğince çok nokta ekler. @thm:ury-cube-embedding gereğince tam regüler bir $X$ uzayı bir $[0, 1]^J$ küpünün içinde yer alır. Küp, @thm:tych-tychonoff gereğince kompakttır. Bu yüzden $X$'in küp içindeki kapanışı, $X$'i yoğun bir alt uzay olarak içeren kompakt bir Hausdorff uzayıdır. Bu kapanışın bir evrensel özelliği vardır.

::: definition def:tych-stone-cech (Stone-Čech kompaktlaştırması)
$X$ tam regüler bir uzay olsun. Görüntüsü yoğun olan bir $\iota \colon X \to \beta X$ gömmesiyle birlikte verilen ve aşağıdaki genişleme özelliğine sahip kompakt Hausdorff bir $\beta X$ uzayına $X$'in bir **Stone-Čech kompaktlaştırması** (Stone-Čech compactification) denir. Kompakt Hausdorff bir $K$ uzayına giden her sürekli $f \colon X \to K$ dönüşümü için, $\bar{f} \circ \iota = f$ olacak biçimde tek bir sürekli $\bar{f} \colon \beta X \to K$ dönüşümü vardır.
:::

::: lean def:tych-stone-cech
:::

::: theorem thm:tych-stone-cech (Varlık ve teklik)
Her tam regüler $X$ uzayının bir Stone-Čech kompaktlaştırması vardır. $(\beta X, \iota)$ ve $(\beta' X, \iota')$ bunlardan ikisi ise, $h \circ \iota = \iota'$ olacak biçimde bir $h \colon \beta X \to \beta' X$ homeomorfizması vardır.
:::

::: proof
Önce dönüşümlerin tekliği üzerine bir açıklama. $g_1, g_2 \colon Z \to K$ sürekli olsun ve $K$ bir Hausdorff uzayı olsun. $g_1(z) \ne g_2(z)$ ise, $g_1(z)$ ve $g_2(z)$ noktalarının ayrık açık komşulukları, $z$'yi içeren ve üzerinde $g_1 \ne g_2$ olan bir açık küme verir. Yani $g_1 = g_2$ olan küme kapalıdır. Bu küme yoğunsa $g_1 = g_2$ olur.

Varlık. $J$, $X \to [0, 1]$ sürekli dönüşümlerinin kümesi olsun ve $e \colon X \to [0, 1]^J$, @thm:ury-cube-embedding içindeki $e(x) = (u(x))_{u \in J}$ gömmesi olsun. $\beta X$, $e(X)$'in kapanışı olsun ve $\iota = e$ alalım. Küp @thm:tych-tychonoff gereğince kompakttır ve @prop:tych-hausdorff-product gereğince bir Hausdorff uzayıdır. Dolayısıyla @thm:tcpt-closed-subset gereğince $\beta X$ kompakt bir Hausdorff uzayıdır ve $e(X)$ onda yoğundur.

$f \colon X \to K$ sürekli olsun ve $K$ kompakt Hausdorff olsun. @thm:sax-compact-normal gereğince $K$ normal bir uzaydır, dolayısıyla tam regülerdir. $I$, $K \to [0, 1]$ sürekli dönüşümlerinin kümesi olsun ve $e_K \colon K \to [0, 1]^I$ onun gömmesi olsun. $g \in I$ için $g \circ f$ dönüşümü $J$ içindedir. $\varphi \colon [0, 1]^J \to [0, 1]^I$ dönüşümünü $\varphi(t)_g = t_{g \circ f}$ ile tanımlayın. $\varphi$'nin her koordinatı bir izdüşümdür, bu yüzden $\varphi$, @thm:spq-product-universal gereğince süreklidir. $x \in X$ için $\varphi(e(x)) = (g(f(x)))_{g \in I} = e_K(f(x))$ olur.

$e_K(K)$ kümesi @thm:tcpt-image gereğince kompakttır, dolayısıyla @thm:tcpt-compact-closed gereğince küpte kapalıdır. Bu küme $\varphi(e(X))$'i içerir ve $\varphi$ süreklidir, bu yüzden $\varphi(\beta X)$'i de içerir. $\beta X$ üzerinde $\bar{f} = e_K^{-1} \circ \varphi$ alın. $e_K$ bir gömme olduğundan $\bar{f}$ süreklidir ve $\bar{f}(e(x)) = f(x)$ olur. Baştaki açıklama gereğince $\bar{f}$ tektir.

Teklik. $\beta X$'in özelliğini $\iota'$ için, $\beta' X$'in özelliğini $\iota$ için uygulayın. Bu, $h \circ \iota = \iota'$ ve $k \circ \iota' = \iota$ olacak biçimde sürekli $h \colon \beta X \to \beta' X$ ve $k \colon \beta' X \to \beta X$ dönüşümlerini verir. O zaman $k \circ h$ ile birim dönüşüm yoğun $\iota(X)$ kümesi üzerinde çakışır, dolayısıyla açıklama gereğince $k \circ h$ birim dönüşümdür. Aynı biçimde $h \circ k$ birim dönüşümdür ve $h$ bir homeomorfizmadır.
:::

::: lean thm:tych-stone-cech
:::

E. Čech, $\beta X$'i 1937'de bu yolla, bir küpteki kapanış olarak kurdu [@cech1937]. Aynı yıl M. H. Stone onu kapalı kümeler ve Boole cebirleriyle çalışan farklı bir yöntemle buldu [@stone1937].

## Doğal sayılar üzerindeki ultrafiltrelerin uzayı

Ayrık bir uzay için Stone-Čech kompaktlaştırmasının somut bir biçimi vardır. Bunu $\mathbb{N}$ için yapıyoruz. $\beta \mathbb{N}$, $\mathbb{N}$ üzerindeki bütün ultrafiltrelerin kümesi olsun. $A \subseteq \mathbb{N}$ için $\hat{A} = \{ \mathcal{U} \in \beta \mathbb{N} : A \in \mathcal{U} \}$ alın. $n \in \mathbb{N}$ için $\iota(n)$, $n$'yi içeren kümelerin oluşturduğu esas ultrafiltre olsun.

::: theorem thm:tych-beta-n (Doğal sayılar üzerindeki ultrafiltreler)
1. $\hat{A}$ kümeleri $\beta \mathbb{N}$ üzerinde bir topolojinin bir tabanını oluşturur ve her $\hat{A}$ hem açık hem kapalıdır.
2. Bu topolojiyle $\beta \mathbb{N}$ kompakt bir Hausdorff uzayıdır ve $\iota$, ayrık $\mathbb{N}$ uzayının yoğun görüntülü bir gömmesidir.
3. $f \colon \mathbb{N} \to K$, kompakt Hausdorff bir $K$ uzayına giden bir dönüşüm olsun. $\mathcal{U} \in \beta \mathbb{N}$ için $\bar{f}(\mathcal{U})$, görüntü ultrafiltresi $f(\mathcal{U})$'nun limiti olsun. O zaman $\bar{f}$ süreklidir ve $\bar{f} \circ \iota = f$ olur.

Dolayısıyla $(\beta \mathbb{N}, \iota)$, $\mathbb{N}$'nin Stone-Čech kompaktlaştırmasıdır.
:::

::: proof
1. Bir ultrafiltre $A \cap B$'yi ancak ve ancak hem $A$'yı hem $B$'yi içeriyorsa içerir, bu yüzden $\hat{A} \cap \hat{B} = \widehat{A \cap B}$ olur. Ayrıca $\hat{\mathbb{N}} = \beta \mathbb{N}$ olur. Demek ki $\hat{A}$ kümeleri bir taban oluşturur. Her ultrafiltre $A$ ve $\mathbb{N} \setminus A$ kümelerinden tek birini içerir, bu yüzden $\hat{A}$'nın tümleyeni açık $\widehat{\mathbb{N} \setminus A}$ kümesidir.

2. $\mathcal{U} \ne \mathcal{V}$ ise, $\mathcal{U}$ içinde olup $\mathcal{V}$ içinde olmayan bir $A$ vardır, dolayısıyla $\mathbb{N} \setminus A \in \mathcal{V}$ olur. Ayrık $\hat{A}$ ve $\widehat{\mathbb{N} \setminus A}$ açık kümeleri $\mathcal{U}$ ile $\mathcal{V}$'yi ayırır. Kompaktlık için, $\mathcal{U}$'yu Cantor küpü $\{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$ içindeki gösterge fonksiyonu $\chi_{\mathcal{U}}$'ya gönderin. Bu dönüşüm birebirdir. $\mathcal{P}(\mathbb{N})$ üzerinde bir $\chi$ fonksiyonu, ancak ve ancak $\chi(\varnothing) = 0$ ise ve her $A$ ile $B$ için $\chi(A \cap B) = \min(\chi(A), \chi(B))$ ve $\chi(A) + \chi(\mathbb{N} \setminus A) = 1$ ise bir ultrafiltrenin gösterge fonksiyonudur. Her koşul sonlu sayıda koordinatı ilgilendirir, bu yüzden kapalı bir küme üzerinde sağlanır. Böylece $\beta \mathbb{N}$'nin görüntüsü kapalıdır ve @thm:tych-cantor-cube ile @thm:tcpt-closed-subset gereğince kompakttır. Küpün $\chi(A) = 1$ ve $\chi(A) = 0$ alt taban açık kümeleri, görüntüyle $\hat{A}$ ve $\widehat{\mathbb{N} \setminus A}$ kümelerinin görüntülerinde kesişir. Yani dönüşüm, görüntüsü üzerine bir homeomorfizmadır ve $\beta \mathbb{N}$ kompakttır. Sonra, $\widehat{\{ n \}} = \{ \iota(n) \}$ olduğundan $\iota(n)$ noktaları yalıtılmış noktalardır ve $\iota$, ayrık $\mathbb{N}$ uzayının bir gömmesidir. Boş olmayan bir $\hat{A}$ için $A \ne \varnothing$ olur ve $\hat{A}$, her $a \in A$ için $\iota(a)$'yı içerir. Dolayısıyla $\iota(\mathbb{N})$ yoğundur.

3. $f(\mathcal{U})$ görüntüsü, @prop:fil-image-ultrafilter gereğince $K$ üzerinde bir ultrafiltredir. @thm:fil-compact-ultrafilters gereğince yakınsar ve $K$ bir Hausdorff uzayı olduğundan limiti tektir. Böylece $\bar{f}$ iyi tanımlıdır. $\iota(n)$'nin görüntüsü, $f(n)$ noktasındaki esas ultrafiltredir ve $f(n)$'ye yakınsar. $\bar{f}$'nin sürekliliği @exr:tych-beta-n-extension alıştırmasına bırakılmıştır.

Ayrık $\mathbb{N}$ uzayından çıkan her dönüşüm süreklidir, bu yüzden 2. ve 3. maddeler @def:tych-stone-cech içindeki özelliği verir. $\bar{f}$'nin tekliği, @thm:tych-stone-cech ispatındaki açıklamadan çıkar.
:::

@fig:tych-beta-n içindeki resim, çift sayılar için $\hat{A}$ temel açık kümesini gösteriyor. Esas ultrafiltreler azdır: yalnızca sayılabilir sayıdadırlar. $\beta \mathbb{N}$'nin diğer her noktası serbest bir ultrafiltredir ve bunların varlığı ultrafiltre lemmasını (@thm:club-ultrafilter-exists) gerektirir. Bunlar çoktur.

::: proposition prop:tych-beta-n-size ($\beta \mathbb{N}$'nin büyüklüğü)
$\beta \mathbb{N}$ uzayının $2^{\mathfrak{c}}$ noktası vardır; burada $\mathfrak{c}$, $\mathbb{R}$'nin kardinalitesidir.
:::

Üst sınır kolaydır, çünkü bir ultrafiltre $\mathcal{P}(\mathbb{N})$'nin bir alt kümesidir ve $\mathcal{P}(\mathcal{P}(\mathbb{N}))$'nin $2^{\mathfrak{c}}$ elemanı vardır. Alt sınırı ispatlamıyoruz; Engelking bir ispat verir [@engelking1989].

::: figure fig:tych-beta-n {fig=g1-tych-beta-n width=0.9}
$\beta \mathbb{N}$ uzayı. $\iota(0), \iota(1), \dots$ noktaları bir doğru üzerinde yer alır ve yalıtılmış noktalardır; serbest ultrafiltreler sağdaki kapalı kümeyi oluşturur. $A$ çift sayılar olmak üzere $\hat{A}$ kümesi boyalıdır. Bu küme, $n$ çift sayı olan $\iota(n)$ noktalarını ve $A$'yı içeren serbest ultrafiltreleri içerir. Tümleyeni, yani tek sayılar için olan küme de açıktır.
:::

Gerçek sayıların sınırlı bir $(x_n)$ dizisi, $\mathbb{N}$'den kompakt bir aralığa giden bir dönüşümdür. 3. madde gereğince $\beta \mathbb{N}$'ye genişler. Genişlemenin serbest bir $\mathcal{U}$ ultrafiltresindeki değeri, $(x_n)$'nin $\mathcal{U}$ boyunca bir limitidir ve her sınırlı dizi için vardır. Bu tür limitler, her sınırlı diziye, yakınsak dizilerde olağan limitle çakışan bir limit atamanın bir yolunu verir.

::: check chk:tych-stone-cech
1. Kompakt Hausdorff bir $X$ uzayının Stone-Čech kompaktlaştırması nedir?
2. Sonlu $A = \{ 0, 1, 2 \}$ kümesi için $\hat{A}$ kümesi sonlu mudur?
3. $x_n = (-1)^n$ olsun ve $\mathcal{U}$, çift sayıları içeren serbest bir ultrafiltre olsun. $\bar{x}(\mathcal{U})$ nedir?
:::
