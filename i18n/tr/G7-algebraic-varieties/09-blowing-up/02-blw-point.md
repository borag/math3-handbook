---
title: "Düzlemin bir noktasının patlatılması"
source: content/G7-algebraic-varieties/09-blowing-up/02-blw-point.md
source_hash: "b71228e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir nokta ve bir doğrudan oluşan ikililer

$\mathbb{A}^2$'nin orijininden geçen ve $(u, v)$ noktasını içeren doğru için $[u : v]$ yazarız. Bir $(x, y)$ noktası ancak ve ancak $xv = yu$ ise onun üzerindedir.

::: definition def:blw-plane (Düzlemin patlatılması)
Burada nokta $\mathbb{A}^2$'nin $0$ orijinidir; bu **noktanın patlatılması** (blow-up of a point),
$$ B = \{ ((x, y), [u : v]) \in \mathbb{A}^2 \times \mathbb{P}^1 : xv = yu \} $$ {#eq:blw-plane}
kümesi ile $\sigma : B \to \mathbb{A}^2$, $((x, y), [u : v]) \mapsto (x, y)$ morfizmasıdır. $E = \sigma^{-1}(0) = \{ 0 \} \times \mathbb{P}^1$ kümesine patlatmanın **istisnai eğri**si (exceptional curve) denir.
:::

::: lean def:blw-plane
:::

@prop:mrat-product gereğince $B$, $\mathbb{A}^2 \times \mathbb{P}^1$ içinde kapalıdır. $u \ne 0$ ve $v \ne 0$ açık kümeleri onu örter. Birincisinde $u = 1$ alabiliriz. O zaman $y = xv$'dir ve $x$ ile $v = y/x$ serbesttir. $y_1 = v$ yazarız. İkincisinde $v = 1$ ve $x = yu$'dur ve $x_1 = u$ yazarız. Demek ki $B$, $\mathbb{A}^2$'ye izomorf olan iki açık kümenin birleşimidir (@fig:blw-charts). Orada $\sigma$ şudur:
$$ (x, y_1) \mapsto (x, xy_1) \qquad \text{ve} \qquad (x_1, y) \mapsto (x_1y, y) . $$ {#eq:blw-charts}
$E$ eğrisi birinci haritada $x = 0$ doğrusu, ikincide $y = 0$ doğrusudur. Ortak parçada $x_1 = 1/y_1$ ve $y = xy_1$'dir.

::: figure fig:blw-charts {fig=g7-blw-charts width=0.95}
Düzlem ve patlatmasının iki haritası. $E$ eğrisi birinci haritadaki düşey, ikincideki yatay kalın doğrudur. Öteki kalın doğru her resimde $y = 2x$'tir. Düzlemin orijininden geçen doğrular, $E$'yi farklı noktalarda kesen paralel doğrular olur. Birinci haritada $x = 0$ doğrusu, ikincide $y = 0$ doğrusu eksiktir.
:::

::: proposition prop:blw-plane (Düzlemin patlatması) {lean="none: this library has only the bijection of points outside the origin, not the isomorphism, the smoothness and the closure"}
1. $B$ pürüzsüz ve indirgenemez bir yüzeydir.
2. $\sigma$ örtendir ve kısıtlaması bir $B \setminus E \to \mathbb{A}^2 \setminus \{ 0 \}$ izomorfizmasıdır.
3. $E$, $\mathbb{P}^1$'e izomorftur ve $B$, $B \setminus E$'nin $\mathbb{A}^2 \times \mathbb{P}^1$ içindeki kapanışıdır.
:::

::: proof
İki harita $\mathbb{A}^2$'ye izomorftur, dolayısıyla $B$ pürüzsüzdür ve boyutu $2$'dir. Bunlar ortak noktaları olan indirgenemez açık kümelerdir, dolayısıyla birleşimleri $B$ indirgenemezdir. $(x, y) \ne 0$ ise $xv = yu$ olan biricik $[u : v]$, $[x : y]$'dir. $\sigma$'nın $\mathbb{A}^2 \setminus \{ 0 \}$ üzerindeki tersi $q \mapsto (q, [x(q) : y(q)])$ morfizmasıdır. $\sigma(E) = \{ 0 \}$ olduğundan bu, 2. maddeyi verir. İndirgenemez $B$ uzayının boş olmayan açık bir alt kümesi onun içinde yoğundur ve $B$ kapalıdır.
:::

$\mathbb{R}$ üzerinde $B$'yi çizebiliriz. Bir doğruyu yatay bir düzlemin orijini etrafında döndürün ve aynı zamanda yükseltin. Doğrular burulmuş bir yüzeyi tarar (@fig:blw-surface). Yarım dönüşten sonra doğru yine aynıdır, dolayısıyla resmin üst kenarı ile alt kenarı yapıştırılmalıdır. $E$ yakınında bir Möbius şeridi elde ederiz.

::: figure fig:blw-surface {fig=g7-blw-surface width=0.62}
Düzlemin bir noktada gerçek patlatması. Noktadan geçen her doğru, yönüne ait olan yükseklikte çizilmiştir. Düşey eksen $E$'dir. En yüksek doğru ile en alçak doğru patlatmanın aynı doğrusudur.
:::

## Bir varyetenin bir noktası

$B$'nin $q \ne 0$ olan ikilileri, $q \mapsto [x(q) : y(q)]$ dönüşümünün, yani orijinden izdüşümün grafiğidir. Bu, her varyete için işler.

::: definition def:blw-variety (Bir varyetenin bir noktada patlatılması) {lean="none: Mathlib has no projection from a point and no products of quasi-projective varieties, so the blow-up of a variety at a point has no statement there"}
$X \subseteq \mathbb{P}^n$ bir kuazi projektif varyete, $p \in X$ ve $\pi_p$, $p$'den izdüşüm (@def:vdim-projection) olsun. *$X$'in $p$'deki patlatması*,
$$ \{ (q, \pi_p(q)) : q \in X, \ q \ne p \} \subseteq X \times \mathbb{P}^{n - 1} $$
grafiğinin $X \times \mathbb{P}^{n - 1}$ içindeki $\widetilde{X}$ kapanışıdır; onunla birlikte $\sigma : \widetilde{X} \to X$ birinci izdüşümü alınır. $E = \sigma^{-1}(p)$ kümesi *istisnai kümedir* ve bir eğriyse istisnai eğridir.
:::

$p$'de sıfır olan doğrusal formların başka bir tabanı yalnızca $\mathbb{P}^{n - 1}$'in koordinatlarını değiştirir. Grafik $(X \setminus \{ p \}) \times \mathbb{P}^{n - 1}$ içinde kapalıdır (@prop:mrat-graph). Demek ki $\widetilde{X} \setminus E$'dir ve
$$ \sigma : \widetilde{X} \setminus E \to X \setminus \{ p \} \quad \text{bir izomorfizmadır.} $$ {#eq:blw-outside}
$X$ projektifse $\widetilde{X}$, $X \times \mathbb{P}^{n - 1}$'in kapalı bir alt kümesi olarak projektiftir (@prop:mrat-segre). $X$ indirgenemezse ve bir nokta değilse $\widetilde{X}$ indirgenemezdir ve boyutu aynıdır. $p \in U$ olan bir $U \subseteq X$ açık kümesi için $U$'nun patlatması $\sigma^{-1}(U)$'dur. $p$, koordinatları $x_1, \dots, x_n$ olan bir $\mathbb{A}^n$ afin parçasının orijini olsun. O zaman $\pi_p(q) = [x_1(q) : \dots : x_n(q)]$'dur ve $X = \mathbb{A}^2$ için yine $B$'yi elde ederiz.

Tanım $X$'in gömmesini kullanır. Pürüzsüz bir yüzey üzerinde yalnızca iki fonksiyon önemlidir ve yerel parametrelerin her seçimi aynı sonucu verir.

::: proposition prop:blw-local (Bir yüzeyin pürüzsüz bir noktasının patlatılması) {lean="none: Mathlib has no local parameters at a point of a variety as regular functions, so the local form of the blow-up has no statement there"}
$X$ bir kuazi projektif varyete ve $p$, $X$'in $\dim_p X = 2$ olan pürüzsüz bir noktası olsun. $s, t$, $p$'de yerel parametreler olsun. O zaman $p$'nin öyle bir $U$ açık komşuluğu vardır ki $s$ ve $t$ onun üzerinde regülerdir, biricik ortak sıfırları $p$'dir ve $U$ üzerinde şu izomorfizma vardır:
$$ \sigma^{-1}(U) \;\cong\; U_{s, t} = \{ (q, [a : b]) \in U \times \mathbb{P}^1 : s(q)\,b = t(q)\,a \} . $$ {#eq:blw-local}
Demek ki $E$, $\mathbb{P}^1$'e izomorftur. $E$'nin bütün noktaları $\widetilde{X}$ üzerinde pürüzsüzdür. $(p, [1 : c])$ noktasında $s$ ve $t/s - c$ fonksiyonları yerel parametrelerdir ve orada $E$'nin denklemi $s = 0$'dır.
:::

::: proof
$x_1, \dots, x_n$, orijini $p$ olan afin koordinatlar olsun. Hem $x_i$'ler hem de $s, t$, $\mathfrak{m}_p$ idealini üretir. Demek ki $p$'nin afin açık bir $U$ komşuluğunda
$$ x_i = a_is + b_it , \qquad s = \sum_i c_ix_i , \qquad t = \sum_i d_ix_i $$
olan fonksiyonlar vardır. $A$, satırları $(a_i, b_i)$ olan matris, $D$ de satırları $(c_i)$ ve $(d_i)$ olan matris olsun. İlk denklemleri son ikisine koyun. $s$ ve $t$, $\mathfrak{m}_p^2$ modülünde bağımsız olduğundan $D(p)A(p)$ matrisi birim matristir. Demek ki $A(p)$'nin rankı $2$'dir. $U$'yu, bütün $q \in U$'lar için $A(q)$'nun rankı $2$ olacak ve $U$ indirgenemez olacak biçimde küçültürüz (@prop:tspc-one-component). $s(q) = t(q) = 0$ ise bütün $x_i(q) = 0$'dır, dolayısıyla $q = p$'dir.

*Kapanış.* $U_{s, t}$ kümesi $U \times \mathbb{P}^1$ içinde kapalıdır. $\mathbb{P}^1$'in iki haritasının her birinde, boyutu $3$ olan indirgenemez bir varyete içinde tek bir denklemle verilir. Demek ki bütün bileşenlerinin boyutu en az $2$'dir (@cor:vdim-many-equations). $\{ p \} \times \mathbb{P}^1$ parçasının boyutu $1$'dir ve hiçbir bileşeni içermez. O hâlde $U_{s, t}$, $[a : b] = [s(q) : t(q)]$ olan, $U \setminus \{ p \}$ üzerindeki parçasının kapanışıdır.

*İzomorfizma.* Uzunluğu $2$ olan $w$ ve uzunluğu $n$ olan $v$ sütun vektörleri için, çarpanlar farkıyla, şu dönüşümleri ele alın:
$$ (q, w) \mapsto (q, A(q)w) , \qquad (q, v) \mapsto (q, D(q)v) $$
Birincisi, $A(q)$'nun rankı $2$ olduğundan, $U_{s, t}$ üzerinde bir morfizmadır. $q \ne p$ üzerinde $(s, t)$ vektörünü $(x_1, \dots, x_n)$'ye gönderir. Kapanışla ilgili parça gereğince $U_{s, t}$'yi $\sigma^{-1}(U)$'nun içine götürür. $v = (x_1, \dots, x_n)(q)$ vektörü $v = A(q)D(q)v$'yi sağlar. Bu, $(q, v)$ üzerinde kapalı bir koşuldur, dolayısıyla $\sigma^{-1}(U)$ üzerinde de geçerlidir. O hâlde orada $D(q)v \ne 0$'dır ve ikinci dönüşüm, yine kapanış gereğince, $\sigma^{-1}(U)$'dan $U_{s, t}$'ye bir morfizmadır. İki dönüşüm $U \setminus \{ p \}$ üzerinde birbirinin tersidir, dolayısıyla birbirinin tersidir (@prop:mrat-graph).

*Pürüzsüz noktalar.* $e = (p, [1 : c])$ olsun. $a = 1$ haritasında $U_{s, t}$ kümesi $\{ (q, b) : t(q) = b\,s(q) \} \subseteq U \times \mathbb{A}^1$'dir. $s$, $t$ ve $b - c$ fonksiyonları $e$'deki yerel halkanın maksimal idealini üretir ve $t = bs$'dir. Demek ki onu $s$ ve $b - c$ üretir. $e$'den geçen her bileşenin boyutu en az $2$'dir, dolayısıyla $e$, yerel parametreleri bunlar olan pürüzsüz bir noktadır. $E$ üzerinde $s = 0$'dır. Tersine, $s = 0$ ise $t = 0$ ve $q = p$'dir. $e = (p, [0 : 1])$ için $s$ ile $t$'nin yerlerini değiştirin.
:::

Demek ki $E$ yakınında patlatma, $x$ ve $y$ yerine $s$ ve $t$ ile, düzlemin patlatması gibi görünür. Yüzeylerin $p$ yakınındaki bir izomorfizması, patlatmaların $E$ yakınındaki bir izomorfizmasını verir. $E$'nin bir noktasına $p$'de bir *yön* deriz.

::: corollary cor:blw-smooth-surface (Patlatmalar yinelenebilir) {lean="none: Mathlib has no blow-up of a variety and no smooth projective surfaces, so this corollary has no statement there"}
$X$ pürüzsüz ve indirgenemez bir projektif yüzey ve $p \in X$ olsun. O zaman $\widetilde{X}$ pürüzsüz ve indirgenemez bir projektif yüzeydir. $X$'in her noktasının, $\mathbb{A}^2$'nin açık bir alt kümesine izomorf olan bir komşuluğu varsa $\widetilde{X}$'in de bu özelliği vardır.
:::

::: proof
Birinci iddia, @prop:blw-local ile birlikte @eq:blw-outside'dır. İkinci iddia için $U$, $p$'nin, $\mathbb{A}^2$'nin açık bir alt kümesine, $p$'yi $0$'a gönderen bir izomorfizması olan bir komşuluğu olsun. O zaman $\sigma^{-1}(U)$, $B$'nin açık bir alt kümesine izomorftur ve $B$'nin iki haritası düzlemdir. $E$'nin dışında hiçbir şey değişmez.
:::

$\mathbb{P}^2$'nin her noktası bir afin düzlemin içindedir. Demek ki herhangi bir sayıda patlatmadan sonra her noktanın yakınında hâlâ iki koordinatla ve polinomlarla çalışabiliriz.

::: check chk:blw-point
1. $E$'nin hangi noktası $B$'nin birinci haritasında değildir ve bu nokta düzlemin hangi doğrusuna aittir?
2. $p$, bir $X$ eğrisinin pürüzsüz bir noktası olsun. $\sigma : \widetilde{X} \to X$'in birebir örten olduğunu gösterin.
3. $X = V(xy, xz) \subseteq \mathbb{A}^3$ ve $p = 0$ olsun. $E$ kümesi nedir?
:::
