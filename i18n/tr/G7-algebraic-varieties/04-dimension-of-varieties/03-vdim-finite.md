---
title: "Sonlu morfizmalar"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/03-vdim-finite.md
source_hash: "7ef6c0c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir hiperbolün iki izdüşümü

$X = V(xy - 1)$ hiperbolünün $x$ fonksiyonu ve $x + y$ fonksiyonu vardır. İkisi de lifleri sonlu olan $X \to \mathbb{A}^1$ dönüşümleridir, ama farklı davranırlar (@fig:vdim-finite).

- $x = 0$ üzerinde hiçbir nokta yoktur. $x$, $0$'a giderken $X$'in noktası sonsuza gider.
- $t = x + y$ koyun. $t$ üzerindeki noktalar, $y = t - x$ olmak üzere $x^2 - tx + 1 = 0$'ın $x$ kökleridir. Her $t$ için iki nokta ya da çift katlı tek bir nokta vardır.

::: figure fig:vdim-finite {fig=g7-vdim-finite width=0.95}
$xy = 1$ hiperbolünden bir doğruya iki dönüşüm. Solda: $x + y = t$ doğruları boyunca. Her lif, $x^2 - tx + 1$'in köklerinin kümesidir. Gerçek bir resimde $\lvert t \rvert < 2$ olan lifler boştur, çünkü iki kök gerçek değildir. Sağda: $x = c$ doğruları boyunca. $0$ üzerindeki lif her cisim için boştur.
:::

Fark cebirdedir. $x$ fonksiyonu $k[t]$ üzerinde, başkatsayısı $1$ olan $x^2 - tx + 1 = 0$ denklemini sağlar. Demek ki $k[X] = k[x, 1/x]$, $k[t]$ üzerinde bir modül olarak $1$ ve $x$ ile üretilir. $k[x]$ üzerinde bir modül olarak ise bütün $1/x, 1/x^2, \dots$ kuvvetlerini gerektirir ve sonlu üreteçli değildir.

::: definition def:vdim-finite (Sonlu morfizma) {lean="none: Mathlib has no affine open neighbourhoods of points of quasi-projective varieties, so finite morphisms of varieties have no statement there"}
$\varphi : X \to Y$, kuazi projektif varyetelerin bir morfizması olsun. $Y$'nin her noktasının iki özelliği olan bir $V$ afin açık komşuluğu varsa $\varphi$'ye **sonlu morfizma** (finite morphism) denir. $\varphi^{-1}(V)$ kümesi afindir ve $k[\varphi^{-1}(V)]$ halkası, $\varphi^*$ homomorfizmasıyla $k[V]$ üzerinde bir [[finite-algebra|sonlu cebirdir]].
:::

Sonlu bir cebirin, *modül olarak* sonlu üreteçli bir cebir olduğunu anımsayın (A7, @def:intx-finite-algebra). $V$ tanımdaki gibiyse ve $g \in k[V]$ ise $D(g) \subseteq V$ de böyle bir komşuluktur. Orada $\varphi^{-1}(D(g)) = D(\varphi^*g)$'dir ve modülün $k[V]$ üzerindeki üreteçleri, $g$ paydasına izin verdikten sonra da onu üretir. $k[V]$'nin bir bölüm halkası $1$ ile üretildiğinden izomorfizmalar ve kapalı alt kümelerin içerme dönüşümleri sonludur. Sonlu cebirler ardı ardına konabilir. Sonlu sayıda $b_i$ elemanı $B$'yi $A$ üzerinde bir modül olarak ve sonlu sayıda $c_j$ elemanı $C$'yi $B$ üzerinde bir modül olarak üretiyorsa $b_ic_j$ çarpımları $C$'yi $A$ üzerinde üretir.

::: proposition prop:vdim-finite (Sonlu morfizmaların özellikleri) {lean="none: Mathlib has finite algebras and going up, but no finite morphisms of quasi-projective varieties, so their fibres and images have no statement there"}
$\varphi : X \to Y$ sonlu bir morfizma ve $Z \subseteq X$ kapalı bir alt küme olsun.

1. $\varphi$'nin bütün lifleri sonludur.
2. $\varphi(Z)$ görüntüsü $Y$ içinde kapalıdır ve $\varphi : Z \to \varphi(Z)$ sonludur.
3. $\dim \varphi(Z) = \dim Z$.
:::

::: proof
@def:vdim-finite içindeki $V$ kümeleri $Y$'yi örttüğünden 1. ve 2. maddeler bu kümeler üzerinde kontrol edilebilir. Demek ki $X$ ve $Y$ afin ve $B = k[X]$, $A = k[Y]$ üzerinde sonlu bir cebir olsun.

1. $x_1, \dots, x_n$, $B$ $k$-cebirinin üreteçleri olsun. Her $x_i$, $a_j \in A$ olmak üzere bir $x_i^d + a_1x_i^{d - 1} + \dots + a_d = 0$ denklemini sağlar (A7, @prop:intx-tower, $A$'nın $B$ içindeki görüntüsü için). $q$ üzerindeki lifte $a_j$'lerin sabit $a_j(q)$ değerleri vardır. Demek ki her $x_i$ koordinatı orada en çok $d$ değer alır.
2. $I = I_X(Z)$ ve $\mathfrak{a}$ bunun $A$ içindeki ters görüntüsü olsun. O zaman $V(\mathfrak{a})$, $\varphi(Z)$'nin kapanışıdır ve $k[Z] = B/I$, alt halkası olan $A/\mathfrak{a} = k[V(\mathfrak{a})]$ üzerinde sonlu bir cebirdir. $q \in V(\mathfrak{a})$ ve onun $A/\mathfrak{a}$ içindeki $\mathfrak{m}$ maksimal idealini alın. Üstte bulunma teoremi gereğince (A7, @thm:intx-lying-over) $B/I$'nin, $\mathfrak{n} \cap A/\mathfrak{a} = \mathfrak{m}$ olan bir $\mathfrak{n}$ asal ideali vardır ve bu, A7, @prop:intx-field gereğince maksimaldir. Demek ki bir $p \in Z$ noktası için $\mathfrak{n} = \mathfrak{m}_p$ ve $\varphi(p) = q$ olur. Bu nedenle $\varphi(Z) = V(\mathfrak{a})$'dır.
3. Boyutu bir açık örtü hesaplar: @eq:vdim-open-chains gereğince $\dim Z$, $\dim(Z \cap \varphi^{-1}(V))$ sayılarının en büyüğüdür ve aynısı $\varphi(Z)$ ile $V$ kümeleri için geçerlidir. $X$ ve $Y$ afin ve $Z$ boş değilken $A/\mathfrak{a} \subseteq B/I$ bir [[integral-element|tam]] genişlemedir ve böyle halkaların Krull boyutu aynıdır (A7, @cor:intx-dimension).
:::

::: pitfall pit:vdim-finite-fibres (Sonlu lifler yetmez)
Hiperbolün $x$ eksenine izdüşümünün lifleri sonludur, ama $x \ne 0$ olan görüntüsü kapalı değildir. Örten bir dönüşüm istemek de yardım etmez. Hiperbole $(0, 0)$ noktasını ekleyin. $V(xy - 1) \cup \{ (0, 0) \}$ varyetesi $x$ eksenine bir birebir eşlemeyle gider. Kapalı $V(xy - 1)$ alt kümesinin görüntüsü kapalı olmadığından bu dönüşüm sonlu değildir.
:::

## İzdüşümler

::: definition def:vdim-projection (Bir noktadan izdüşüm) {lean="none: Mathlib has no morphisms from open subsets of P^n to P^(n - 1), so the projection from a point has no statement there"}
$p \in \mathbb{P}^n$ olsun ve $p$'de sıfır olan doğrusal formların uzayının bir tabanı olan $L_0, \dots, L_{n - 1}$ doğrusal formlarını seçin. $\pi_p : \mathbb{P}^n \setminus \{ p \} \to \mathbb{P}^{n - 1}$, $x \mapsto [L_0(x) : \dots : L_{n - 1}(x)]$ morfizmasına $p$ noktası için **bir noktadan izdüşüm** (projection from a point) denir.
:::

$p = [0 : \dots : 0 : 1]$ için bu dönüşüm son koordinatı unutur. Görüntüsü $x$'inkiyle aynı olan noktalar, $p$ ve $x$'ten geçen doğrunun $p$ dışındaki noktalarıdır. Başka bir taban alınırsa $\pi_p$, $\mathbb{P}^{n - 1}$'in bir projektif dönüşümüyle bileşkesine dönüşür.

::: theorem thm:vdim-projection (İzdüşümler sonludur) {lean="none: Mathlib has no projection from a point and no finite morphisms of varieties, so the projective Noether normalization has no statement there"}
$X \subseteq \mathbb{P}^n$ projektif bir varyete olsun.

1. $p \notin X$ ise $\pi_p : X \to \mathbb{P}^{n - 1}$ sonlu bir morfizmadır ve görüntüsü, boyutu $X$'inkiyle aynı olan bir projektif varyetedir.
2. $X \ne \emptyset$ ve $r = \dim X$ olsun. $X$ içinde ortak sıfırı olmayan $r + 1$ tane $L_0, \dots, L_r$ doğrusal formu vardır. Böyle formların her seçimi için $[L_0 : \dots : L_r] : X \to \mathbb{P}^r$ dönüşümü sonlu ve örtendir.
:::

::: proof
*1\. madde.* Koordinatları $p = [0 : \dots : 0 : 1]$ olacak biçimde seçin. $X' = \pi_p(X)$ görüntüsü $\mathbb{P}^{n - 1}$ içinde kapalıdır (@cor:mrat-image). $p \notin X$ olduğundan $I(X)$ içindeki bir form $p$'de sıfır olmaz. Bir sabite böldükten sonra bu form şudur:
$$ F = x_n^d + a_1x_n^{d - 1} + \dots + a_d , \qquad a_i \in k[x_0, \dots, x_{n - 1}] \text{ bir form, derecesi } i , $$ {#eq:vdim-monic-form}
burada $d \ge 1$'dir ya da $X$ boştur ve ispatlanacak bir şey yoktur. $j < n$ ve $V = X' \setminus V(x_j)$ olsun. $V$ kümesi afindir ve $V$ üzerindeki fonksiyonlar olarak $k[V] = k[x_0/x_j, \dots, x_{n - 1}/x_j]$'dir. $X \setminus V(x_j)$ ters görüntüsü de afindir ve halkası $k[V]$ üzerinde bir fonksiyon daha ile, $u = x_n/x_j$ ile üretilir. $F = 0$'ı $x_j^d$'ye bölün. Şunu elde ederiz:
$$ u^d + \frac{a_1}{x_j}u^{d - 1} + \dots + \frac{a_d}{x_j^d} = 0 $$
burada katsayılar $k[V]$ içindedir. Demek ki halka $k[V]$ üzerinde bir modül olarak $1, u, \dots, u^{d - 1}$ ile üretilir. $j = 0, \dots, n - 1$ için $V$ kümeleri $X'$'yü örter. Demek ki $X \to X'$ sonludur. Kapalı $X'$ kümesinin $\mathbb{P}^{n - 1}$'e içerme dönüşümü de sonludur, $X \to \mathbb{P}^{n - 1}$ de öyledir: $V$'nin yerine $\mathbb{P}^{n - 1} \setminus V(x_j)$ kümelerini kullanın. @prop:vdim-finite gereğince boyutlar çakışır.

*2\. madde, genel bir adım.* $M_0, \dots, M_s$, $X$ içinde ortak sıfırı olmayan, doğrusal bağımsız doğrusal formlar olsun. $[M_0 : \dots : M_s] : X \to \mathbb{P}^s$'nin sonlu olduğunu ve $r \le s$ olduğunu gösterelim. $M_j$'leri ilk $x_0, \dots, x_s$ koordinatları olarak alın. $s < n$ ise $[0 : \dots : 0 : 1] \notin X$ olur ve bu noktadan izdüşürürüz. İzdüşüm bu koordinatları koruduğundan $X' \subseteq \mathbb{P}^{n - 1}$ görüntüsünün de $x_0 = \dots = x_s = 0$ olan hiçbir noktası yoktur. Demek ki $\mathbb{P}^s$'ye varana kadar bunu yineleyebiliriz. 1\. madde gereğince, $j \le s$ olmak üzere $X \setminus V(x_j)$'nin halkası $X' \setminus V(x_j)$'nin halkası üzerinde sonlu bir cebirdir ve bu böyle sürer. @def:vdim-finite tanımından sonra gördüğümüz gibi sonlu cebirler ardı ardına konabilir, dolayısıyla $X \setminus V(x_j)$'nin halkası $\mathbb{P}^s \setminus V(x_j)$'nin halkası üzerinde sonlu bir cebirdir. Bu nedenle dönüşüm sonludur. @prop:vdim-finite gereğince görüntüsü kapalıdır ve boyutu $r$'dir, dolayısıyla $r \le s$ olur.

*2\. madde, formlar.* $X$ içinde ortak sıfırı olmayan ve $s$'nin olabildiğince küçük olduğu $M_0, \dots, M_s$ doğrusal formlarını seçin. Bunlar doğrusal bağımsızdır. $X$'in $\mathbb{P}^s$ içindeki görüntüsünün bir $q$ noktasını içermediğini varsayın. O zaman $M_j$'lerin $s$ bağımsız doğrusal bileşiminin, $q$'da sıfır olanların, $X$ içinde ortak sıfırı yoktur. Bu, $s$'nin seçimiyle çelişir. Demek ki dönüşüm örtendir ve $s = r$'dir.

*2\. madde, böyle formların hepsi.* $L_0, \dots, L_r$'nin $X$ içinde ortak sıfırı olmasın. Doğrusal bağımlı olsalardı bazılarını atabilirdik ve genel adım $r \le r - 1$ verirdi. Demek ki bağımsızdırlar ve dönüşüm sonludur. Görüntüsü $\mathbb{P}^r$ içinde kapalıdır ve boyutu $r$'dir, dolayısıyla $\mathbb{P}^r$'dir (@exr:vdim-proper-subset).
:::

Teoremin afin biçimi [[noether-normalization|Noether normalleştirmesidir]]: boyutu $r$ olan bir $X \ne \emptyset$ afin varyetesi için, sonlu ve örten bir $X \to \mathbb{A}^r$ morfizması veren, koordinatların doğrusal formları vardır (A7, @thm:nlst-noether-normalization). $x + y$ ile birlikte hiperbol bir örnektir.

## Sonlu lifler ne zaman yeter

Bir projektif varyetenin sonsuzda eksik noktası yoktur. Orada her morfizma için sonlu lifler yeter.

::: proposition prop:vdim-finite-fibres (Bir projektif varyete üzerinde sonlu lifler) {lean="none: Mathlib has no finite morphisms of quasi-projective varieties, so a criterion by finite fibres has no statement there"}
$X$ projektif bir varyete ve $\varphi : X \to Y$, kuazi projektif bir varyeteye giden, bütün lifleri sonlu olan bir morfizma olsun. O zaman $\varphi$ sonlu bir morfizmadır.
:::

::: proof
*Grafik.* $X \subseteq \mathbb{P}^n$ olsun. $\Gamma = \{ (p, \varphi(p)) \}$ grafiği $\mathbb{P}^n \times Y$ içinde kapalıdır ve $X$'e izomorftur, $\varphi$ ise $Y$'ye izdüşüm olur (@prop:mrat-graph). $q \in Y$'yi sabit tutun. Bir hiperdüzlem $q$ üzerindeki sonlu life değmez. Koordinatları, bu hiperdüzlem $x_0 = 0$ olacak biçimde seçin. $\Gamma \cap V(x_0)$ kümesi $\mathbb{P}^n \times Y$ içinde kapalıdır, dolayısıyla $Y$ içindeki görüntüsü kapalıdır (@thm:mrat-complete) ve $q$'yu içermez. $Y$'nin yerine $q$'nun bu görüntünün dışındaki bir afin açık komşuluğunu, $X$'in yerine de ters görüntüyü koyun. Şimdi $x_0$'ın $\Gamma$ üzerinde sıfırı yoktur. Demek ki $\Gamma$, $U_0 \times Y$ içinde kapalıdır; burada $U_0 \cong \mathbb{A}^n$, $x_0 \ne 0$ kümesidir. Bu nedenle $\Gamma$ afindir.

*Dereceli bir halka.* $A = k[Y]$, $J \subseteq A[x_0, \dots, x_n]$, $x$'e göre homojen olan ve $\Gamma$ üzerinde sıfır olan polinomların ürettiği ideal ve $R = A[x_0, \dots, x_n]/J$ olsun. Bu dereceli bir halkadır ve her $R_d$ parçası sonlu üreteçli bir $A$-modüldür. Amaç, $Y$'yi küçültmek ve şu özelliği taşıyan bir $d \ge 1$ bulmaktır: $m$, derecesi $d - 1$ olan bir tek terimli olmak üzere, sonlu sayıdaki $m/x_0^{d - 1}$ fonksiyonu $k[\Gamma]$'yı bir $A$-modül olarak üretir. $M = R/x_0R$ olsun. $\Gamma$ kümesi $J$'nin $\mathbb{P}^n \times Y$ içindeki sıfır kümesidir (@prop:mrat-product). Polinomlarının katsayılarının $q$'daki değerlerini alın. Elde ettiğimiz formların $\mathbb{P}^n$ içinde $x_0$ ile ortak sıfırı yoktur. Projektif Nullstellensatz gereğince (@thm:pvar-nullstellensatz) bunlar $x_0$ ile birlikte, bir $d \ge 1$ derecesinin bütün formlarını üretir. Demek ki $J$ ve $x_0$ modunda, derecesi $d$ olan her form, katsayıları $\mathfrak{m}_q$ içinde olan bir forma eşittir, yani şu geçerlidir:
$$ M_d = \mathfrak{m}_q M_d . $$

*$Y$'yi yeniden küçültmek.* $M_d$'nin $\mathfrak{m}_q$'daki yerelleştirmesine uygulanan Nakayama lemması gereğince (A6, @thm:jrad-nakayama) bu yerelleştirme $0$'dır. $M_d$ sonlu üreteçli olduğundan $f(q) \ne 0$ ve $fM_d = 0$ olan bir $f \in A$ vardır. $Y$'nin yerine $D(f)$'yi koyun, yani her yerde $f$ paydasına izin verin. O zaman $M_d = 0$, dolayısıyla $R_d = x_0R_{d - 1}$ olur. $e \ge d$ için $R_e$ modülü, $R_d$'nin derecesi $e - d$ olan tek terimlilerle çarpımlarıyla üretilir, dolayısıyla $R_e = x_0R_{e - 1}$ de geçerlidir ve tümevarımla şu elde edilir:
$$ R_e = x_0^{e - d + 1}R_{d - 1} \qquad (e \ge d - 1) . $$ {#eq:vdim-graded-step}

*$\Gamma$'nın halkası.* $k[\Gamma]$ cebiri $A$ üzerinde $x_i/x_0$ fonksiyonlarıyla üretilir. Demek ki elemanlarının her biri, $G \in R_e$ olmak üzere $G/x_0^e$'dir ve $e \ge d - 1$ alabiliriz. @eq:vdim-graded-step gereğince bu, $H \in R_{d - 1}$ olmak üzere $H/x_0^{d - 1}$'e eşittir. Bu nedenle $\lvert \alpha \rvert = d - 1$ olan sonlu sayıdaki $x^\alpha/x_0^{d - 1}$ fonksiyonu $k[\Gamma]$'yı bir $A$-modül olarak üretir. Bu, @def:vdim-finite tanımının $q$'nun yakınındaki koşuludur.
:::

::: check chk:vdim-finite
1. $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^3 - t$ dönüşümü sonlu mudur? $t$ hangi monik denklemi sağlar?
2. $V(xz - y^2) \subseteq \mathbb{P}^2$ koniğini $[0 : 1 : 0]$ noktasından izdüşürün. $[s^2 : st : t^2]$ parametrizasyonuyla hangi $\mathbb{P}^1 \to \mathbb{P}^1$ dönüşümünü elde edersiniz ve liflerin kaç noktası vardır?
3. $X$'in bir $p$ noktasından izdüşüm genel olarak neden $X$'in tamamı üzerinde bir morfizma değildir ve @thm:vdim-projection teoreminin ispatı $p \notin X$'i nerede kullanır?
:::
