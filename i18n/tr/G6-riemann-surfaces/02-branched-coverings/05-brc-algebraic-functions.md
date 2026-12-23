---
title: "Cebirsel bir fonksiyonun Riemann yüzeyi"
source: content/G6-riemann-surfaces/02-branched-coverings/05-brc-algebraic-functions.md
source_hash: "cf4f4068"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $F(x, y) = 0$ denklemi $y$'yi $x$'in çok değerli bir fonksiyonu yapar. N5 fonksiyon elemanlarını yollar boyunca devam ettirdi ve sonucu düzlemin üzerinde bir yüzey olarak resmetti (@sec:gz-monodromy). Bu kısım cebirsel bir fonksiyon için bu yüzeyi kurar ve onu, üzerinde $x$ ve $y$'nin meromorf olduğu kompakt bir Riemann yüzeyine kapatır. Sonra pürüzsüz bir düzlem eğrisinin bağlantılı olduğunu gösterir ve cinsini bulur.

## İyi noktaların üzerindeki örtü

$n \ge 1$ ve $a_0 \ne 0$ olmak üzere
$$ F(x, y) = a_0(x) y^n + a_1(x) y^{n-1} + \dots + a_n(x) $$ {#eq:brc-algebraic}
$\mathbb{C}[x, y]$ içinde indirgenemez olsun. O zaman $F$, $\mathbb{C}[x]$ üzerinde $y$'nin bir polinomu olarak ilkeldir, bu yüzden $\mathbb{C}(x)[y]$ içinde indirgenemezdir (@prop:pring-irreducible-over-fraction-field). $F_y$ türevi $0$ değildir ve $y$'ye göre derecesi daha küçüktür, bu yüzden $F$ ile $F_y$'nin $\mathbb{C}(x)[y]$ içinde ortak çarpanı yoktur. $\mathbb{C}(x)[y]$'deki Öklid algoritmasıyla (@prop:ufd-pid-bezout), paydalar yok edildikten sonra, bazı $A, B \in \mathbb{C}[x, y]$ ve sıfırdan farklı bir $D \in \mathbb{C}[x]$ için
$$ A F + B F_y = D(x) $$ {#eq:brc-discriminant}
olur; burada $D$, diskriminantın rolünü oynar. $S$, $a_0$'ın sıfırlarının ve $F(x_0, y)$ ile $F_y(x_0, y)$'nin ortak bir kökünün olduğu $x_0$ noktalarının kümesi olsun. @eq:brc-discriminant gereğince böyle bir $x_0$, $D$'nin bir sıfırıdır, dolayısıyla $S$ sonludur. $x_0 \notin S$ için $F(x_0, y)$ polinomunun derecesi $n$'dir ve $n$ basit kökü vardır.

$X_0$, $F(x, y) = 0$ ve $x \notin S$ olan $(x, y) \in \mathbb{C}^2$ noktalarının kümesi olsun. $X_0$ üzerinde $F_y \ne 0$ olduğundan bu, @thm:rsurf-affine-curve teoremindeki gibi, her noktanın yakınında $x$ haritasıyla bir Riemann yüzeyidir. $F(x_0, y)$'nin her $y_j$ kökünün yakınında kapalı fonksiyon teoremi, $x_0$'ın çevresindeki bir $\Delta$ diski üzerinde $y_j(x_0) = y_j$ olan holomorf bir $y_j(x)$ fonksiyonu verir. Küçük $\Delta$ için $n$ tane $y_j(x)$ değeri, her $x \in \Delta$ için $F(x, y)$'nin birbirinden farklı kökleridir, bu yüzden onun bütün kökleridir. Demek ki $x^{-1}(\Delta)$, $y_j$'lerin $n$ grafiğinin ayrık birleşimidir ve $x \colon X_0 \to \mathbb{C} \setminus S$, $n$ yapraklı bir örtü dönüşümüdür.

Her $(y_j, \Delta)$ ikilisi bir fonksiyon elemanıdır (@def:gz-function-element). $X_0$ içindeki bir yol, $\mathbb{C} \setminus S$ içindeki bir yolun üzerindedir ve onun boyunca elemanlar, o yol boyunca bir analitik devam oluşturur (@def:gz-continuation-path). Demek ki @cor:covr-path-lifting sonucundaki yol yükseltmeleri $y$ kökünün devamlarıdır ve monodromi teoremi (@thm:gz-monodromy), homotopik yolların aynı yükseltmesi olduğu ifadesidir.

## Deliklerin doldurulması

$S$'nin bir noktasının ya da $\infty$'un çevresindeki küçük bir delinmiş diskin üzerinde örtü, delinmiş bir diskin örtüleri hakkındaki bir olgu gereğince, $t \mapsto t^k$ örtülerinin bir birleşimidir.

$D^\ast = \{ 0 < |w| < \delta \}$ delinmiş diskinin temel grubu $\mathbb{Z}$'dir ve $\mathbb{Z}$'nin indeksi $k$ olan yalnız bir alt grubu vardır: $k \mathbb{Z}$. $\{ 0 < |t| < \delta^{1/k} \}$'dan $D^\ast$'a giden $t \mapsto t^k$ dönüşümü, @ex:covr-sheets-examples örneğindeki gibi, $k$ yapraklı bağlantılı bir örtüdür. @thm:covr-classification gereğince $D^\ast$'ın $k$ yapraklı her bağlantılı örtüsü buna izomorftur. Örtü holomorf bir yerel homeomorfizmaysa $t$ izomorfizması holomorftur, çünkü yerel olarak $t$, $w^{1/k}$'nin bir dalı ile örtü dönüşümünün bileşkesidir.

::: theorem thm:brc-algebraic-function (Cebirsel bir fonksiyonun yüzeyi) {lean="none: Mathlib does not build a compact Riemann surface by gluing discs over the branch points and over infinity"}
$F$, @eq:brc-algebraic içindeki gibi ve indirgenemez olsun. $X_0$'ı tümleyeni sonlu bir açık küme olarak içeren kompakt bir $X$ Riemann yüzeyi vardır; öyle ki $x$ ve $y$, $X$ üzerinde, $F(x, y) = 0$ olan meromorf fonksiyonlara genişler. $x \colon X \to \mathbb{P}^1$ fonksiyonunun derecesi $n$'dir ve dal noktaları $S \cup \{ \infty \}$ içindedir.
:::

::: proof
*Bağlantılılık.* $X_1$, $X_0$'ın bir bileşeni olsun. Açık ve kapalıdır, bu yüzden $x$, bir $k$ yaprak sayısıyla bir $X_1 \to \mathbb{C} \setminus S$ örtüsüne kısıtlanır (@lem:covr-sheets-constant). $c_1, \dots, c_k$, $X_1$ içinde $x$'in üzerindeki $k$ tane $y$ değerinin temel simetrik fonksiyonları olsun. Bunlar $\mathbb{C} \setminus S$ üzerinde holomorftur, çünkü yerel olarak $y_j$ fonksiyonlarından $k$ tanesinin polinomlarıdır. $F(x, y)$'nin $|y| \ge 1$ olan bir kökü, @eq:brc-algebraic içindeki polinomu $a_0 y^{n-1}$'e bölmekten, $|y| \le \sum_{i \ge 1} |a_i(x) / a_0(x)|$ eşitsizliğini sağlar. Demek ki her kök, $s \in S$ yakınında en çok $|x - s|^{-1}$'in bir kuvveti gibi, $\infty$ yakınında ise en çok $|x|$'in bir kuvveti gibi büyür; $c_j$'ler de öyle. $(x - s)^N c_j$'ye uygulanan @thm:laur-riemann-removable gereğince $c_j$'ler $\mathbb{P}^1$ üzerinde meromorftur, bu yüzden rasyoneldir (@thm:laur-rational). $\mathbb{C}(x)[y]$'deki $P = y^k - c_1 y^{k-1} + \dots \pm c_k$ polinomunun her $x \notin S$ için birbirinden farklı $k$ kökü vardır ve bunların hepsi $F$'nin kökleridir. Demek ki $F$'nin $P$'ye bölümünden kalan sıfırdır ve $\mathbb{C}(x)[y]$ içinde $P$, $F$'yi böler. $F$ orada indirgenemez olduğundan $k = n$ ve $X_1 = X_0$ olur.

*Yeni noktalardaki haritalar.* $s \in S \cup \{ \infty \}$ olsun, $w = x - s$ ya da $s = \infty$ ise $w = 1/x$ olsun ve $D^\ast$, $S$'nin hiçbir noktasını içermeyen bir $0 < |w| < \delta$ delinmiş diski olsun. $D^\ast$'ın $X_0$ içindeki ters görüntüsü $n$ yapraklı bir örtüdür, bu yüzden yaprak sayıları $k_1, \dots, k_r$ ve $k_1 + \dots + k_r = n$ olan sonlu sayıda bileşeni vardır. O olgu gereğince her bileşenin, $w = t^{k_i}$ ve $0 < |t| < \delta^{1/k_i}$ olan holomorf bir $t$ koordinatı vardır. Her bileşene $t = 0$'da, $t$ haritasıyla tek bir nokta ekleyin. Bunu her $s$ için yapın. Elde edilen $X$'in holomorf bir atlası vardır, çünkü yeni haritalar $t = 0$'ın dışında eskileriyle uyuşur. Hausdorff'tur: sürekli $x$ dönüşümü, $x$ değerleri farklı olan noktaları ayırır; aynı $s$'nin üzerindeki iki yeni nokta da ayrık bileşenlerdedir.

*Kompaktlık.* $\mathbb{P}^1$'den $S \cup \{ \infty \}$'un noktalarının çevresindeki açık diskleri çıkarın ve kalana $K$ deyin. O zaman $K$, her biri düzgün örtülen bir diskin içinde olan sonlu sayıda kapalı diskle örtülür, bu yüzden $x^{-1}(K)$, kapalı disklerin sonlu bir birleşimidir ve kompakttır. $X$'in geri kalanı sonlu sayıda $|t| \le r$ kapalı diskinin içindedir. Demek ki $X$ kompakttır ve $X_0$ onun içinde yoğun olduğundan bağlantılıdır.

*Fonksiyonlar.* Yeni bir noktadaki $t$ haritasında $x = s + t^{k_i}$'dir ya da $s = \infty$ ise $x = t^{-k_i}$'dir, bu yüzden $x$, $e = k_i$ ile meromorftur. Köklerin sınırı, $t = 0$ yakınında bazı $C$ ve $M$ için $|y| \le C |t|^{-M}$ verir, bu yüzden $t^M y$ sınırlıdır ve $y$'nin $t = 0$'da en fazla bir kutbu vardır (@thm:laur-riemann-removable). $F(x, y)$ meromorf fonksiyonu yoğun $X_0$ kümesi üzerinde sıfır olur, bu yüzden $0$'dır. $\mathbb{C} \setminus S$ üzerinde $x$'in liflerinin $e = 1$ olan $n$ noktası vardır, dolayısıyla $\deg x = n$'dir.
:::

::: definition def:brc-algebraic-function (Cebirsel bir fonksiyonun Riemann yüzeyi) {lean="none: the definition uses the surface that the theorem on algebraic functions builds, which Mathlib does not have"}
@thm:brc-algebraic-function teoremindeki $X$ yüzeyine, $x$ ve $y$ fonksiyonlarıyla birlikte, $F(x, y) = 0$ ile tanımlanan, $x$'in fonksiyonu $y$'nin Riemann yüzeyi, yani bir **cebirsel fonksiyonun Riemann yüzeyi** (Riemann surface of an algebraic function) denir.
:::

$x$ ve $y$'yi koruyan bir biholomorf dönüşüm farkıyla biriciktir. Bu, N5, Bölüm 12'nin sözünü yerine getirir. $y^2 = x^5 - 1$'in yüzeyi, $S$ beşinci dereceden beş birim kökten oluşmak ve $\infty$'un üzerinde yalnız bir nokta bulunmak üzere, Kısım 2.1'in yüzeyidir.

## Puiseux serileri

Yeni bir noktanın yakınında $t$ haritası $t^{k} = x - s$ eşitliğini sağlar ve $y$, $t$'nin, sonlu sayıda negatif terimi olan bir Laurent serisidir. $t = (x - s)^{1/k}$ yazmak
$$ y = \sum_{j \ge -M} c_j \, (x - s)^{j/k} , $$ {#eq:brc-puiseux}
verir; bu bir Puiseux serisidir. $(x - s)^{1/k}$ kökünün $k$ seçimi, bu bileşen üzerinde $s$ yakınındaki $k$ tane $y$ değerini verir ve $s$'nin çevresindeki bir ilmek, @prop:brc-monodromy-product önermesinin 1. maddesinin söylediği gibi, bunları bir $k$-devirle permüte eder.

::: example ex:brc-cusp ($y^3 = x^2$ eğrisi)
$F = y^3 - x^2$ için $a_0$ katsayısı $1$'dir ve yalnızca $(0, 0)$'da $F = F_y = 0$ olur, dolayısıyla $S = \{ 0 \}$'dır. $x = 0$'ın çevresindeki bir ilmek $x^{2/3}$'ü $e^{4 \pi i / 3}$ ile çarpar, bu yüzden $y$'nin üç değerini bir $3$-devirle permüte eder (@fig:brc-puiseux) ve delinmiş bir diskin ters görüntüsü bağlantılıdır. Demek ki $X$'in $0$'ın üzerinde, $t = x^{1/3}$ haritasıyla yalnız bir noktası vardır ve orada $y = t^2$'dir. Aynı biçimde $X$'in $\infty$'un üzerinde $e = 3$ olan yalnız bir noktası vardır. @eq:brc-riemann-hurwitz gereğince $2g - 2 = 3(-2) + 2 + 2$, dolayısıyla $g = 0$ olur. Gerçekten de $t \mapsto (t^3, t^2)$, $\mathbb{P}^1$'i $X$ üzerine gönderir ve biholomorftur. Afin eğri orijinde tekildir ve yeni nokta sivri noktayı çözer.
:::

::: figure fig:brc-puiseux {fig=g6-brc-puiseux width=0.7}
$y = x^{2/3}$'ün $|x| = 1$ çemberinin üzerindeki üç dalı: üç değerin, $x$'in $0$'dan $2 \pi$'ye giden $\theta$ açısına göre çizilmiş sanal kısımları. Her dal bir sonrakinin başladığı yerde biter, bu yüzden $x$'in bir turu onları devirli olarak permüte eder.
:::

## Düzlem eğrileri

::: proposition prop:brc-plane-curve-genus (Bir düzlem eğrisinin cinsi) {lean="none: the proof needs the Riemann-Hurwitz formula and the genus of a compact surface, which Mathlib does not have"}
Derecesi $d \ge 1$ olan pürüzsüz bir $C \subset \mathbb{P}^2$ düzlem eğrisi bağlantılıdır ve cinsi $(d - 1)(d - 2)/2$'dir.
:::

::: proof
$F$, $C$'nin homojen polinomu olsun. Doğrusal bir koordinat değişimi $\mathbb{P}^2$'nin bir otomorfizmasıdır ve $C$'yi biholomorf olarak aynı dereceli pürüzsüz bir düzlem eğrisi üzerine gönderir. Demek ki bir $O \notin C$ noktasını $(0 : 1 : 0)$ alabiliriz; o zaman $y^d$'nin $F(0, 1, 0)$ katsayısı $0$ değildir. $O \notin C$ olduğundan $\pi(x : y : z) = (x : z)$ dönüşümü $C$ üzerinde tanımlıdır ve Kısım 2.1'deki gibi holomorftur.

*Bağlantılılık.* @exr:rsurf-irreducible gereğince $F$ indirgenemezdir. $F(0, 1, 0) \ne 0$ olduğundan $z$, $F$'yi bölmez, bu yüzden $f(x, y) = F(x, y, 1)$ indirgenemezdir ve $y$'ye göre derecesi $d$, başkatsayısı sabittir. @thm:brc-algebraic-function ispatının bağlantılılık adımı gereğince $C$'nin $\mathbb{C} \setminus S$ üzerindeki noktaları bağlantılı bir $X_0$ kümesi oluşturur. $C$'nin geri kalanı $\pi$'nin sonlu sayıda sonlu lifidir ve $C$'nin yalıtılmış noktası yoktur. Demek ki $X_0$ yoğundur ve $C$ bağlantılıdır.

*Yerel biçim.* $z = 1$ haritasında $p = (x_0, y_0)$, $C$ üzerinde olsun. $f_y(p) \ne 0$ olan yerde $x$ bir haritadır ve $e_p = 1$'dir. $f_y(p) = 0$ olan yerde pürüzsüzlük $f_x(p) \ne 0$ verir, bu yüzden $y$ bir haritadır ve $e_p = \operatorname{ord}_{y_0} \varphi$ olmak üzere $x = x_0 + \varphi(y)$'dir. $f(x_0 + \varphi(y), y) = 0$'ın türevini almak, $C$ üzerinde, $p$ yakınında şunu verir:
$$ f_y = -f_x \, \varphi'(y) \quad \text{üzerinde: } C \text{, yakınında: } p . $$ {#eq:brc-polar}
Demek ki iki durumda da $f_y$'nin, $C$ üzerinde bir fonksiyon olarak, $p$'de $e_p - 1$ mertebeli bir sıfırı vardır. Özel olarak $p$, ancak ve ancak $y_0$, $f(x_0, t)$'nin basit bir kökü ise dallanma noktası değildir. $x = 1$ haritası, $x$'in yerine $z$ ile aynısını verir.

*Sayma.* $\pi$'nin sonlu sayıda dal noktası olduğundan, $x, z$ koordinatlarını $(1 : 0)$ bir dal noktası olmayacak biçimde değiştirebiliriz. O zaman $t$'nin $d$ dereceli bir polinomu olan $F(1, t, 0)$'ın $d$ basit kökü vardır, bu yüzden $(1 : 0)$'ın üzerindeki lifin $d$ noktası vardır ve $\deg \pi = d$'dir. Bunların her birinde $F_y \ne 0$'dır ve $z$, basit bir sıfırı olan bir haritadır. $G = F_y(x, y, z) / z^{d - 1}$ fonksiyonu $C$ üzerinde meromorftur. $z \ne 0$ olan yerde $f_y$'ye eşittir ve $(1 : 0)$'ın üzerindeki $d$ noktanın her birinde $d - 1$ mertebeli bir kutbu vardır. Demek ki $G$'nin $d(d - 1)$ kutbu vardır. $d \ge 2$ için sabit değildir, bu yüzden Kısım 2.2 gereğince o kadar sıfırı vardır; $d = 1$ için sıfırdan farklı bir sabittir, sıfırı ve kutbu yoktur. Bütün dallanma noktaları $z \ne 0$ olan yerde olduğundan $\sum_p (e_p - 1) = d(d - 1)$ verirler. Şimdi @eq:brc-riemann-hurwitz, $2g - 2 = -2d + d(d - 1)$ verir. @exr:brc-plane-curve ayrıntıları ister.
:::

$C_d$ Fermat eğrisi için Kısım 2.1, $n = d$'yi ve $e = d$ olan $d$ dallanma noktasını buldu, dolayısıyla, önermenin söylediği gibi, $2g - 2 = d(-2) + d(d - 1)$'dir. Kübiğin cinsi $1$, kuartiğin cinsi $3$'tür; @prop:rsurf-fermat-klein-smooth içindeki $x^3 y + y^3 z + z^3 x = 0$ Klein kuartiğinin cinsi de öyle. Hiçbir düzlem derecesi $2$ cinsini vermediğinden $y^2 = x^5 - 1$'in yüzeyi pürüzsüz bir düzlem eğrisi değildir.

::: check chk:brc-algebraic-functions
1. $F = y^2 - x(x - 1)$ için $S$'yi ve yüzeyin $\infty$'un üzerindeki noktalarını bulun.
2. $F = y^2 - x^2$ neden dışlanır? İnşa onun için ne verir?
3. $y^2 = x^3$'ün köklerinin $x = 0$ yakınındaki Puiseux serisini ve $y^2 = x^5 - 1$'in bir kökünün $x = 1$ yakınındaki serisinin ilk iki terimini yazın.
:::
