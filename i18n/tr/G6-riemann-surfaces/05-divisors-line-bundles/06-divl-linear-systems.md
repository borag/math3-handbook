---
title: "Doğrusal sistemler ve projektif uzaya dönüşümler"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/06-divl-linear-systems.md
source_hash: "61cc1a3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki fonksiyon, $f$ ve $1$, $\mathbb{P}^1$'e bir $(f : 1)$ dönüşümü verir. Aynı biçimde $L(D)$'nin bir tabanı bir projektif uzaya bir dönüşüm verir. Bu kısım dönüşümü bölenlerden okur.

## Bir sınıftaki bölenler

::: definition def:divl-linear-system (Tam doğrusal sistem)
$D$, kompakt $X$ Riemann yüzeyi üzerinde bir bölen olsun. Şu kümeye $D$'nin **tam doğrusal sistem**i (complete linear system) denir:
$$ |D| = \{ E \in \operatorname{Div}(X) : E \geq 0 , \ E \sim D \} . $$ {#eq:divl-linear-system}
Her $E \in |D|$ için $E \geq p$ ise bir $p \in X$ noktasına, $|D|$ olan bu **doğrusal sistemin taban noktası** (base point of a linear system) denir. Sistem boş değilse ve taban noktası yoksa taban noktasızdır.
:::

::: lean def:divl-linear-system
:::

$f \in L(D)$, $0$ değilse $\operatorname{div} f + D$ efektiftir ve $D$'ye denktir; $|D|$'nin her elemanı bu biçimdedir. @thm:divl-principal-degree gereğince iki fonksiyon ancak ve ancak birbirinden sabit bir çarpanla ayrılıyorlarsa aynı böleni verir. Demek ki
$$ (L(D) \setminus \{ 0 \})/(\mathbb{C} \setminus \{ 0 \}) \to |D| , \qquad f \mapsto \operatorname{div} f + D , $$ {#eq:divl-projective-system}
birebir örten bir dönüşümdür. Bu, $|D|$'yi boyutu $l(D) - 1$ olan bir projektif uzay yapar ve $l(D) = 0$ ise $|D|$ boştur. Bir $|D|$'nin projektif bir alt uzayına **bölenlerin doğrusal sistemi** (linear system of divisors) denir. Yalnızca tam olanları kullanırız.

$\operatorname{div} f + D$ böleni ancak ve ancak $f \in L(D - p)$ ise en az $p$'dir. Demek ki $p$ ancak ve ancak $L(D - p) = L(D)$ ise $|D|$'nin bir taban noktasıdır. @thm:divl-dimension-bound teoreminin 3. maddesi gereğince $|D|$ ancak ve ancak şu iki koşul, ikincisi her $p \in X$ için olmak üzere, sağlanıyorsa taban noktasızdır:
$$ l(D) \geq 1 \quad \text{ve} \quad l(D - p) = l(D) - 1 \text{, her nokta için: } p \in X . $$ {#eq:divl-base-point-free}
Örneğin $y^2 = x^5 - 1$ üzerinde @eq:divl-genus-two-dimensions gereğince $L(3 \infty) = L(2 \infty)$'dur, dolayısıyla $\infty$, $|3 \infty|$'un bir taban noktasıdır. Bir simit üzerinde $|[0]|$'ın yalnız bir elemanı, $[0]$ noktası vardır ve bu nokta bir taban noktasıdır. $n \geq 2$ için $|n [0]|$ sistemi taban noktasızdır, çünkü @prop:divl-torus-spaces gereğince $l(n [0] - p) = n - 1$'dir.

## Bir doğrusal sistemin dönüşümü

$\mathbb{P}^n$ uzayı, homojen koordinatları $(X_0 : \dots : X_n)$ olan, $\mathbb{C}^{n + 1}$'de $0$'dan geçen doğruların kümesidir. Bu, G5'in $\mathbb{C}P^n$'sidir. Bir $\varphi \colon X \to \mathbb{P}^n$ dönüşümü, her noktanın yakınında, ortak sıfırı olmayan holomorf $F_j$ fonksiyonlarıyla $(F_0 : \dots : F_n)$ ise holomorftur. $F_k(p) \neq 0$ olan bir $k$ indisi için $F_j/F_k$ oranlarından birinin bir haritada $p$'de sıfırdan farklı bir türevi varsa $p$'de bir daldırmadır. Birebir ve her yerde daldırma olan holomorf bir dönüşüm bir gömmedir.

::: theorem thm:divl-linear-system-map (Bir doğrusal sistemin dönüşümü) {lean="none: Mathlib has no complex manifold structure on projective space"}
$D$, kompakt $X$ Riemann yüzeyi üzerinde $l(D) = n + 1 \geq 1$ olan bir bölen ve $f_0, \dots, f_n$, $L(D)$'nin bir tabanı olsun.

1. Hiçbir $f_j$'nin kutbu ve $f_j$'lerin ortak sıfırı olmayan her $p$ noktasında $\varphi_D(p) = (f_0(p) : \dots : f_n(p))$ olan tam olarak bir holomorf $\varphi_D \colon X \to \mathbb{P}^n$ dönüşümü vardır.
2. $L(D)$'nin başka bir tabanı $A \circ \varphi_D$ dönüşümünü verir; burada $A$, $\mathbb{C}^{n + 1}$'in $\mathbb{P}^n$ üzerine etkiyen tersinir bir doğrusal dönüşümüdür.
3. $\varphi_D(X)$ görüntüsü hiçbir hiperdüzlemin içinde değildir. $|D|$'nin taban noktasız olduğunu varsayalım, $a \in \mathbb{C}^{n + 1}$ sıfırdan farklı olsun ve $H$, $\sum_j a_j X_j = 0$ hiperdüzlemi olsun. O zaman $\varphi_D^{-1}(H)$, şu bölenin noktalarının kümesidir:
$$ \operatorname{div} \Big( \sum_j a_j f_j \Big) + D \in |D| . $$ {#eq:divl-hyperplane-divisor}
:::

::: proof
1. $p \in X$ olsun, $z$, $p$ merkezli bir harita olsun ve $m$, $\operatorname{ord}_p f_j$ mertebelerinin en küçüğü olsun. $F_j = z^{-m} f_j$ fonksiyonları $p$ yakınında holomorftur ve en az biri $p$'de $0$ değildir. $p$ yakınındaki $q \neq p$ için $F_j(q)$ ve $f_j(q)$ sayıları birbirinden ortak $z(q)^{-m}$ çarpanıyla ayrılır. Demek ki $(F_0 : \dots : F_n)$, $p$ yakınında holomorftur ve istenen değerleri alır. Böyle iki dönüşüm sonlu bir kümenin dışında uyuşur, dolayısıyla süreklilik gereğince uyuşurlar.
2. Başka bir taban, tersinir bir $A$ matrisiyle $f_j' = \sum_k A_{jk} f_k$'dir. Demek ki iki taraf sonlu bir kümenin dışında uyuşur ve ikisi de süreklidir.
3. $f = \sum_j a_j f_j$ olsun; $f_j$'ler bağımsız olduğundan bu $0$ değildir. Görüntü $H$ içinde olsaydı $f$ sonlu bir kümenin dışında sıfır olurdu. Şimdi $|D|$ taban noktasız olsun. $p \in X$ için hiçbir $f_j$'nin $p$'deki mertebesi $- D(p)$'den küçük değildir ve bir $f_j$'nin mertebesi tam olarak $- D(p)$'dir, çünkü aksi hâlde $L(D) = L(D - p)$ olurdu. Demek ki adım 1'de $m = - D(p)$'dir. $\varphi_D(p)$ noktası ancak ve ancak $z^{D(p)} f$, $p$'de sıfır olursa $H$ içindedir. Bu, $\operatorname{ord}_p f + D(p) > 0$ olduğunu söyler.
:::

$p$, $|D|$'nin bir taban noktası ise $L(D - p) = L(D)$ ve $\varphi_{D - p} = \varphi_D$'dir. Demek ki taban noktaları, dönüşüm değişmeden $D$'den çıkarılabilir.

## Örnekler

::: example ex:divl-rational-normal-curve (Rasyonel normal eğriler)
$\mathbb{P}^1$ üzerinde $n \geq 1$ olmak üzere $L(n \infty)$'un $1, z, \dots, z^n$ tabanı şunu verir:
$$ \varphi(z) = (1 : z : z^2 : \dots : z^n) , \qquad \varphi(\infty) = (0 : \dots : 0 : 1) , $$ {#eq:divl-rational-normal-curve}
çünkü $\infty$ yakınında dönüşüm, $w = 1/z$ ile $(w^n : \dots : w : 1)$'dir. İlk iki koordinatın oranı $z$, son ikisinin $\infty$'daki oranı $w$'dir. Demek ki $\varphi$ bir gömmedir. Görüntü, derecesi $n$ olan *rasyonel normal eğri*dir: bir hiperdüzlem onunla, derecesi en çok $n$ olan bir polinomun $n$ sıfırında kesişir; burada eksik sıfırlar $\infty$'dadır. $n = 2$ için bu, $X_0 X_2 = X_1^2$ koniğidir, $n = 3$ için ise $\mathbb{P}^3$'teki *burulmuş kübik*tir (@fig:divl-twisted-cubic).
:::

::: figure fig:divl-twisted-cubic {fig=g6-divl-twisted-cubic width=0.62}
$-1 \leq t \leq 1$ için burulmuş kübiğin gerçek $(t, t^2, t^3)$ noktaları ve bunların alttaki düzleme $(t, t^2)$ izdüşümü, yani bir parabol yayı. Eğrinin işaretli üç noktasından geçen düzlem onunla başka hiçbir noktada kesişmez.
:::

::: example ex:divl-genus-two-map (Cins 2)
$X$, $y^2 = x^5 - 1$ yüzeyi olsun. $L(2 \infty)$'un $1, x$ tabanı $(1 : x)$'i verir ve bu, $(t : 1)$ gösterimimizde $1/x$ fonksiyonudur. Demek ki $\varphi_{2 \infty}$, koordinatların sırası farkıyla, derecesi $2$ olan $x \colon X \to \mathbb{P}^1$ fonksiyonudur. Birebir değildir, çünkü $x(P) = x(\sigma(P))$'dir. $|2 \infty|$'daki bölenler $P + \sigma(P)$ lifleridir. $\infty$, $|3 \infty|$'un bir taban noktası olduğundan $|3 \infty|$ sistemi aynı dönüşümü verir. $L(4 \infty)$'un $1, x, x^2$ tabanı $X$'in bir konik üzerine, yine ikiye bir olan bir dönüşümünü verir. $|5 \infty|$ ile $y$ fonksiyonu devreye girer ve $(1 : x : x^2 : y)$, $X$'in $\mathbb{P}^3$'e bir gömmesidir. Afin kısımda $x$ ve $y$ koordinatlardır ve bunlardan biri bir haritadır. $\infty$'da dönüşüm $(1/y : x/y : x^2/y : 1)$'dir; burada $x^2/y$'nin mertebesi $-4 + 5 = 1$'dir, dolayısıyla dönüşüm orada bir daldırmadır. Başka hiçbir nokta $(0 : 0 : 0 : 1)$'e gitmez.
:::

## Bir kübik eğri olarak simit

::: proposition prop:divl-torus-cubic (Simit pürüzsüz bir düzlem kübiğidir) {lean="none: this library has not stated the embedding of the torus as a cubic curve yet"}
$X = \mathbb{C}/\Lambda$ olsun ve $g_2, g_3$, $\Lambda$'nın değişmezleri olsun. $L(3 [0])$'ın $\wp, \wp', 1$ tabanı şu dönüşümü verir:
$$ \varphi(z) = (\wp(z) : \wp'(z) : 1) , \qquad \varphi(0) = (0 : 1 : 0) . $$ {#eq:divl-torus-cubic}
Bu, $X$'in $\mathbb{P}^2$'ye bir gömmesidir. Görüntüsü şu pürüzsüz projektif düzlem eğrisidir:
$$ E : \quad Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3 , $$ {#eq:divl-cubic}
ve $\varphi \colon X \to E$ biholomorftur.
:::

::: proof
*Dönüşüm.* @prop:divl-torus-spaces gereğince üç fonksiyon bir taban oluşturur ve $[0]$'ın dışında dönüşüm @eq:divl-torus-cubic dönüşümüdür. $0$ yakınında $\wp = z^{-2} + \cdots$ ve $\wp' = - 2 z^{-3} + \cdots$'dır. Demek ki
$$ \varphi(z) = \Big( \frac{\wp}{\wp'} : 1 : \frac{1}{\wp'} \Big) , \qquad \frac{\wp}{\wp'} = - \frac{z}{2} + \cdots , \quad \frac{1}{\wp'} = - \frac{z^3}{2} + \cdots . $$ {#eq:divl-cubic-at-zero}
Bu, $\varphi(0) = (0 : 1 : 0)$ verir.

*Birebirdir ve görüntüsü $E$'dir.* $E$'nin $Z = 1$ olan noktaları, $y^2 = 4x^3 - g_2 x - g_3$ afin eğrisinin noktalarıdır. $Z = 0$ için denklem $X = 0$ verir, dolayısıyla $(0 : 1 : 0)$, $E$'nin biricik öteki noktasıdır. @prop:ell-torus-curve gereğince $\varphi$, $X$'ten $E$ üzerine birebir örten bir dönüşümdür.

*Daldırmadır.* $[0]$'da $\wp/\wp'$ oranının türevi @eq:divl-cubic-at-zero gereğince $- \frac{1}{2}$'dir. $z \notin \Lambda$'da $\wp'(z) \neq 0$ ya da $\wp''(z) \neq 0$ olması gerekir. @prop:ell-distinct-roots gereğince $\wp'$'nün sıfırları olan yarım periyotlar basit sıfırlardır. Demek ki orada $\wp'' \neq 0$'dır.

*Pürüzsüzlük.* $F = Y^2 Z - 4 X^3 + g_2 X Z^2 + g_3 Z^3$ olsun. $(0 : 1 : 0)$'da $F_Z = Y^2 = 1$'dir. $Z = 1$ ve $F_X = F_Y = 0$ olan bir noktada $y = 0$ ve $12 x^2 = g_2$ olurdu, dolayısıyla $x$, $4x^3 - g_2 x - g_3$'ün katlı bir kökü olurdu. @prop:ell-distinct-roots gereğince bu polinomun kökleri birbirinden farklıdır. Demek ki $E$ pürüzsüzdür. $X$'in görüntüsü olarak bağlantılıdır, dolayısıyla @thm:rsurf-projective-curve gereğince kompakt bir Riemann yüzeyidir. $E$ üzerinde her noktanın yakınında koordinatların oranlarından biri bir haritadır. Demek ki $\varphi \colon X \to E$ holomorftur ve @thm:rsurf-local-normal-form gereğince birebir örten holomorf bir dönüşümün tersi holomorftur.
:::

Burada hiperdüzlemler doğrulardır. @thm:divl-linear-system-map teoreminin 3. maddesi gereğince $\alpha X + \beta Y + \gamma Z = 0$ doğrusu $E$ ile, yinelemelere izin verilerek, efektif bir $[a] + [b] + [c] \sim 3 [0]$ böleninin üç noktasında kesişir. @prop:divl-torus-classes gereğince bu, $a + b + c = 0$ olduğunu söyler. Demek ki $E$'nin üç noktası ancak ve ancak simit üzerindeki toplamları $0$ ise aynı doğru üzerindedir (@fig:divl-cubic). Bu, N5'teki grup yasasının kiriş inşasıdır; şimdi bir doğrusal sistemden okunmuştur. $(0 : 1 : 0)$'dan geçen, $Z = 0$'dan başka bir doğru düşeydir ve bu, $c = 0$, $b = -a$ durumudur. $Z = 0$ doğrusu $a = b = c = 0$ durumudur.

::: figure fig:divl-cubic {fig=g6-divl-cubic width=0.62}
$Z = 1$ haritasında $y^2 = 4x^3 - 4x$ kübiğinin gerçek noktaları. Düz çizilmiş doğru onunla, simidin $a + b + c = 0$ olan üç $a$, $b$, $c$ noktasının görüntülerinde kesişir. Kesikli düşey doğru onunla $c$ ve $-c$'nin görüntülerinde ve sonsuzdaki $(0 : 1 : 0)$ noktasında, yani $0$'ın görüntüsünde kesişir.
:::

::: check chk:divl-linear-systems
1. $\mathbb{P}^1$ üzerinde $|2 \infty|$'u bir projektif uzay olarak betimleyin ve $z$ polinomunun onun içindeki bölenini bulun.
2. Bir simit üzerinde $p \neq q$ olsun. $|[p] - [q]|$'nun boş olduğunu gösterin.
3. $E$'nin teğet doğrusunun $E$ ile bu noktada $3$ katlılığıyla kesiştiği simit noktalarını bulun.
:::
