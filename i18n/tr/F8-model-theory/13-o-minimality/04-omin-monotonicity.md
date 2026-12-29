---
title: "Tek değişkenli fonksiyonlar"
source: content/F8-model-theory/13-o-minimality/04-omin-monotonicity.md
source_hash: "501adfc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkenli bir polinom fonksiyonu sabittir ya da sonlu sayıda aralık üzerinde sırayla artar ve azalır. $\mathbb{R}$ üzerindeki $x^2$ fonksiyonu bir kesim noktası gerektirir: $0$. Bu kısım, o-minimal bir yapıda tek değişkenli tanımlanabilir her fonksiyonun böyle davrandığını ispatlar. Hiçbir grup işlemi gerekmez. Bu kısımda ve sonraki bütün kısımlarda, başka bir şey söylenmedikçe, $\mathfrak{M}$ o-minimal bir yapıdır.

Bir aralıktan $M$'ye giden bir $f$ fonksiyonu, $x < y$ olması $f(x) < f(y)$ gerektiriyorsa *kesin artan*, $x < y$ olması $f(x) > f(y)$ gerektiriyorsa *kesin azalan*, bu ikisinden biriyse [[strictly-monotone|kesin monoton]]dur.

::: theorem thm:omin-monotonicity (Monotonluk teoremi)
$M_\infty$ içinde $a < b$ olmak üzere $f \colon (a, b) \to M$ tanımlanabilir olsun. O zaman öyle $a = a_0 < a_1 < \dots < a_k = b$ noktaları vardır ki her $(a_{i-1}, a_i)$ aralığında $f$ fonksiyonu sabittir ya da kesin monoton ve süreklidir.
:::

Bu, **monotonluk teoremi**dir (monotonicity theorem). @fig:omin-monotonicity üç kesim noktası olan bir fonksiyon gösterir.

::: figure fig:omin-monotonicity {fig=f8-omin-monotonicity width=0.72}
$(-3, 3)$ üzerinde, kesim noktaları $-1$, $1$ ve $2$ olan yarı cebirsel bir fonksiyonun grafiği. Dört parçada sırasıyla artandır, azalandır, sabittir ve artandır. $-1$'de ve $2$'de sıçramaları vardır. $1$'de süreklidir, ama davranış değiştiğinden kesim noktası gereklidir. Resim kesim noktalarının nasıl bulunduğunu göstermez.
:::

İspatın dört adımı vardır. İlk üçü, verilen her $I \subseteq (a, b)$ aralığının içinde iyi bir aralık bulur. Sonuncusu iyi aralıkları birleştirir. Ters çevrilmiş $(M, >)$ sıralamasının, tanımlanabilir kümeleri aynı olan o-minimal bir yapı verdiğini iki kez kullanırız.

::: lemma lem:omin-injective (Sabit ya da birebir)
Her $I \subseteq (a, b)$ aralığı, üzerinde $f$'nin sabit ya da birebir olduğu bir aralık içerir.
:::

::: proof
$\{x \in I : f(x) = y\}$ kümelerinden en az biri sonsuz ise bir aralık içerir ve orada $f$ sabittir. Bu kümelerin hepsinin sonlu olduğunu varsayalım. O zaman $f(I)$ sonsuzdur ve bir $J$ aralığı içerir. $y \in J$ için $g(y)$, $f(x) = y$ olan en küçük $x \in I$ olsun. O zaman $f(g(y)) = y$'dir, dolayısıyla $g$ birebirdir ve $g(J)$ sonsuzdur. $g(J)$ bir aralık içerir ve $g(J)$ üzerinde $f$ fonksiyonu birebirdir.
:::

::: lemma lem:omin-monotone (Birebir fonksiyonlar)
$f$, $I$ aralığında birebir olsun. O zaman $f$, $I$'nın içerdiği bir aralıkta kesin monotondur.
:::

::: proof
$x \in I$ olsun. @lem:omin-germs gereğince $x$'in sağ yakınındaki bütün $y$'ler için $f(y) > f(x)$'tir ya da bütün bu $y$'ler için $f(y) < f(x)$'tir. Aynısı solda da geçerlidir. Demek ki $I$, her işaret çifti için bir tane olmak üzere dört tanımlanabilir kümenin birleşimidir ve bunlardan en az biri bir aralık içerir. $I$ yerine bu aralığı koyarız. Artık $I$'nın bütün noktalarının davranışı aynıdır. Yeniden $I = (a, b)$ yazarız.

*Durum 1: solda daha küçük, sağda daha büyük.* $x \in I$ olsun ve $s$, $(x, q)$ üzerinde $f > f(x)$ olan bütün $q \in (x, b)$'lerin en küçük üst sınırı olsun. $s < b$ olduğunu varsayalım. $s$'nin yakınındaki $y < s$ için $f(x) < f(y) < f(s)$'dir. $s$'nin yakınındaki $y > s$ için $f(y) > f(s) > f(x)$'tir. Demek ki $q > s$ olan bir $(x, q)$ üzerinde $f > f(x)$ olur; bu bir çelişkidir. Böylece $s = b$'dir ve $I$ içindeki bütün $y > x$'ler için $f(y) > f(x)$ olur. Demek ki $f$, $I$ üzerinde kesin artandır.

*Durum 2: solda daha büyük, sağda daha küçük.* Değerlerin sırasını ters çevirin. Durum 1 gereğince $f$ fonksiyonu $I$ üzerinde kesin azalandır.

*Durum 3: iki yanda da daha büyük.* Demek ki $f$'nin $I$'nın her noktasında kesin bir yerel minimumu vardır. Bunun olanaksız olduğunu gösteririz.

$B$, bütün $y \in (x, b)$'ler için $f(y) > f(x)$ olan bütün $x \in I$'ların kümesi olsun. $B$ bir $(c, b)$ aralığı içeriyorsa $f$ onun üzerinde kesin artandır ve noktalarının solunda daha küçük değerler vardır; bu bir çelişkidir. Demek ki $B$, bir $(c, b)$ ile kesişmez. $I$ yerine onu koyarız ve artık $B = \emptyset$'tir.

$x \in I$ olsun. $b$'nin yakınındaki bütün $y$'ler için $f(y) < f(x)$ olduğunu öne sürüyoruz. Aksi hâlde $b$'nin yakınındaki bütün $y$'ler için $f(y) > f(x)$'tir. $d \geq x$, $(d, b)$ üzerinde $f > f(x)$ olan en küçük eleman olsun. $d = x$ ise $x \in B$'dir. $d > x$ ve $f(d) < f(x)$ ise $d \in B$'dir. $d > x$ ve $f(d) > f(x)$ ise $d$'nin sol yakınında $f > f(d) > f(x)$'tir ve $d$, bu türden en küçük eleman değildir. Durumların hiçbiri mümkün değildir, dolayısıyla iddia geçerlidir.

Şimdi $\beta(x) \geq x$, $(\beta(x), b)$ üzerinde $f < f(x)$ olan en küçük eleman olsun. $x$'in sağ yakınında $f > f(x)$ olduğundan $\beta(x) > x$'tir. $f(\beta(x)) > f(x)$ olsaydı $\beta(x)$'in sağ yakınında da $f > f(x)$ olurdu; bu yanlıştır. Demek ki $f(\beta(x)) < f(x)$'tir. $\beta(x)$'in seçimi gereğince, $\beta(x)$'in sol yakınında $f < f(x)$ olması yanlıştır, dolayısıyla orada $f > f(x)$'tir. O hâlde $v = \beta(x)$ şu özelliği taşır:

$$ \text{öyle } c < v < d \text{ noktaları } I \text{ içinde vardır ki } f(y) > f(z) \text{ olur, şunlar için: bütün } y \in (c, v) \text{ ve bütün } z \in (v, d) . \qquad (1) $$

(1)'i sağlayan bütün $v \in I$'ların kümesi tanımlanabilirdir ve her $x \in I$'nın üstünde elemanları vardır. Demek ki bir $(c, b)$ aralığı içerir. $I$ yerine onu koyarız. O zaman $I$'nın bütün noktaları (1) özelliğini taşır ve kesin yerel minimumdur.

Kesin yerel minimum olma özelliği $I$'nın sırasını ters çevirirsek değişmez. Demek ki buraya kadarki akıl yürütme, ters sıra için, her $v \in I'$ ayna özelliğini taşıyacak biçimde bir $I' \subseteq I$ aralığı verir: bütün $z \in (v, d)$ ve $y \in (c, v)$ için $f(z) > f(y)$ olan $c < v < d$ vardır. Bu, (1) ile çelişir.

*Durum 4: iki yanda da daha küçük.* Değerlerin sırasını ters çevirin ve Durum 3'ü kullanın.
:::

::: proof (@thm:omin-monotonicity teoreminin ispatı)
İki lemma gereğince her $I \subseteq (a, b)$ aralığı, üzerinde $f$'nin sabit ya da kesin monoton olduğu bir $I'$ aralığı içerir. $f$'nin $I'$ üzerinde kesin artan olduğunu varsayalım. $f(I')$ kümesi sonsuzdur, dolayısıyla bir aralık içerir ve $I'$ içinde $(f(u), f(v)) \subseteq f(I')$ olacak biçimde $u < v$ alırız. O zaman $f$, $(u, v)$'den $(f(u), f(v))$'ye artan, birebir örten bir dönüşümdür. Topoloji sıralamadan gelir, dolayısıyla $f$, $(u, v)$ üzerinde süreklidir. Azalan durum aynıdır.

$x \in (a, b)$ noktasının çevresinde, üzerinde $f$'nin sabit, ya da kesin artan ve sürekli, ya da kesin azalan ve sürekli olduğu bir aralık varsa $x$'e *iyi* deyin. İyi noktaların kümesi tanımlanabilirdir, çünkü bu koşullar $M$ üzerindeki niceleyicilerle yazılabilir. Tümleyeninin hiçbir aralık içermediğini gördük. Demek ki yalnızca sonlu sayıda nokta iyi değildir. Bunlar $a_1 < \dots < a_{k-1}$ kesim noktalarıdır.

$J = (a_{i-1}, a_i)$ olsun. İyi noktaların üç türü $J$'nin üç tanımlanabilir açık alt kümesini verir. Bunlar ayrıktır ve $J$ bunların birleşimidir. $J$ tanımlanabilir anlamda bağlantılı olduğundan $J$'nin bütün noktaları aynı türdendir. $f$, $J$ üzerinde yerel sabitse $x \in J$ için $\{y \in J : f(y) = f(x)\}$ kümesi $J$ içinde açık ve kapalıdır, dolayısıyla $J$'dir. $f$ her noktanın yakınında kesin artansa @lem:omin-monotone ispatındaki Durum 1, onun $J$ üzerinde kesin artan olduğunu gösterir. Azalan durum aynıdır. Her noktanın yakınında sürekli olan bir fonksiyon süreklidir.
:::

::: corollary cor:omin-limits (Uçlardaki limitler)
$f \colon (a, b) \to M$ tanımlanabilir olsun. O zaman $f(x)$'in $x \to a$ ve $x \to b$ için limitleri $M_\infty$ içinde vardır.
:::

::: proof
Bir $(c, b)$ aralığında fonksiyon sabit ya da kesin monotondur. Kesin artan olduğunu varsayalım. Değerlerinin bir üst sınırı varsa $s$ onların en küçük üst sınırı (@prop:omin-supremum), aksi hâlde $s = \infty$ olsun. Her $u < s$ için $u$'nun üstünde bir $f(x)$ değeri vardır ve o zaman bütün $y \in (x, b)$ için $u < f(y) \leq s$ olur. Demek ki $f(y) \to s$'dir. Öbür durumlar aynıdır.
:::

::: remark rem:omin-continuous-curve (Eğriler sürekli olur)
$\gamma \colon (0, \infty) \to M^n$ tanımlanabilir bir dönüşüm olsun; örneğin @cor:omin-curve-selection sonucundaki dönüşüm. Teoremi $n$ koordinatın her biri için kullanın. $\gamma$'nın $(0, \varepsilon)$ üzerinde sürekli olduğu ve her koordinatın orada sabit ya da kesin monoton olduğu bir $\varepsilon > 0$ vardır. Demek ki sıralı bir grubun o-minimal bir zenginleştirmesinde, tanımlanabilir bir $X$ kümesinin kapanışındaki her nokta, $X$ içinde sürekli ve tanımlanabilir bir eğrinin limitidir.
:::

::: example ex:omin-dirichlet (Teoremin yasakladıkları)
$\mathbb{R}$ üzerinde, rasyonel sayılarda $1$, irrasyonel sayılarda $0$ değerini alan fonksiyon hiçbir o-minimal yapıda tanımlanabilir değildir, çünkü sıfırlarının kümesi hiçbir aralık içermez ve sonsuzdur. Aynısı, sonsuz sayıda sıçraması olan kesin artan bir fonksiyon için de geçerlidir: bir sıçramada sürekli değildir.
:::

::: check chk:omin-monotonicity

1. $\mathbb{R}$ üzerinde $f(x) = \lvert x^2 - 1 \rvert$ için kesim noktalarını bulun.
2. @lem:omin-monotone ispatı $f$'nin birebir olduğunu nerede kullanır?
3. $f \colon (0, 1) \to (0, 1)$ tanımlanabilir olsun. $x \to 0$ için $f(x)$'in limitinin $M$ içinde var olduğunu gösterin.
:::
