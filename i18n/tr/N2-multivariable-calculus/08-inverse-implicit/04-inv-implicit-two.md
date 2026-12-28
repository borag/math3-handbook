---
title: Bir değişkenli kapalı fonksiyonlar
source: content/N2-multivariable-calculus/08-inverse-implicit/04-inv-implicit-two.md
source_hash: "4f6bffb3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F(x, y) = 0$ denklemi düzlemde bir eğriyi anlatır. Bu eğri, noktalarından birinin yakınında, ne zaman bir $y = \varphi(x)$ fonksiyonunun grafiği olur? Birkaç denklemde $y$ için çözebilirsiniz. $x^2 y + y^3 = 2$ ya da $y^5 + y = x$ gibi çoğu denklemde elverişli bir formül yoktur, buna rağmen her $x$ tek bir $y$ verir. Bu kısımda iki değişkenli teoremi bir resimle ve ara değer teoremiyle ispatlayacağız. Sonraki kısım genel teoremi ters fonksiyon teoreminden ispatlar.

## Teorem

$F(x, y) = x^2 + y^2 - 1 = 0$ çemberi neyi beklemeniz gerektiğini gösterir. $(0.6, 0.8)$ noktasının yakınında çember, $\varphi(x) = \sqrt{1 - x^2}$ fonksiyonunun grafiğidir. $(1, 0)$ noktasının yakınında ise $x$'in bir fonksiyonunun grafiği değildir: $(1, 0)$ çevresindeki her kutu, bazı $x < 1$ değerlerinin üstünde çemberin iki noktasını içerir, $x > 1$ değerlerinin üstünde ise hiçbir noktasını içermez. $(1, 0)$ noktasında teğet doğru düşeydir ve $F_y = 2y$ kısmi türevi sıfırdır. @fig:inv-implicit-curve içindeki resim iki durumu gösterir.

::: theorem thm:implicit-function-two-variables (İki değişkenli kapalı fonksiyon teoremi)
$U \subseteq \mathbb{R}^2$ açık olsun, $F \colon U \to \mathbb{R}$ fonksiyonu $C^1$ sınıfından olsun ve $(a, b)$, $U$ içinde şu koşulları sağlayan bir nokta olsun:
$$ F(a, b) = 0 \qquad \text{ve} \qquad F_y(a, b) \ne 0 . $$
O zaman $a \in I$ olan açık bir $I$ aralığı, $b \in J$ olan açık bir $J$ aralığı ve $C^1$ sınıfından bir $\varphi \colon I \to J$ fonksiyonu vardır öyle ki $I \times J \subseteq U$ olur ve $I \times J$ içindeki her $(x, y)$ için şu sağlanır:
$$ F(x, y) = 0 \iff y = \varphi(x) . $$
$\varphi$'nin türevi şudur:
$$ \varphi'(x) = -\frac{F_x\big(x, \varphi(x)\big)}{F_y\big(x, \varphi(x)\big)} \quad \text{şu değerlerin her biri için: } x \in I . $$ {#eq:inv-implicit-derivative}
:::

::: lean thm:implicit-function-two-variables
:::

::: figure fig:inv-implicit-curve {fig=n2-implicit-curve width=0.95}
(a) Birim çember. $(0.6, 0.8)$ ya da $(0.6, -0.8)$ çevresindeki küçük bir kutuda çember, $x$'in bir fonksiyonunun grafiğidir. $(1, 0)$ çevresindeki her kutuda değildir, çünkü yay geri döner. (b) @thm:implicit-function-two-variables teoreminin ispatı. Kutu üzerinde $F_y > 0$ olduğundan $F$, her düşey doğru parçası üzerinde artar. Alt kenarda negatif, üst kenarda pozitiftir, bu yüzden her düşey doğru parçasının tek bir noktasında sıfırdır.
:::

::: proof
Gerekirse $F$ yerine $-F$ alarak $F_y(a, b) > 0$ varsayabiliriz.

*Kutu.* $F_y$ sürekli ve $U$ açık olduğundan, $\delta > 0$ ve $K > 0$ vardır öyle ki $Q = [a - \delta, a + \delta] \times [b - K, b + K]$ kapalı kutusu $U$ içinde kalır ve $Q$ üzerinde $F_y > 0$ olur. $Q$'nun her düşey doğru parçası üzerinde $y \mapsto F(x, y)$ fonksiyonunun türevi pozitiftir, dolayısıyla kesin artandır. $F(a, b) = 0$ olduğundan özellikle $F(a, b - K) < 0 < F(a, b + K)$ olur. $x \mapsto F(x, b - K)$ ve $x \mapsto F(x, b + K)$ fonksiyonları süreklidir, bu yüzden $0 < D \le \delta$ olan bir $D$ vardır öyle ki
$$ F(x, b - K) < 0 < F(x, b + K) \quad \text{şu değerler için: } |x - a| < D . $$
$I = (a - D, a + D)$ ve $J = (b - K, b + K)$ alın.

*Fonksiyon.* $x \in I$ olsun. $y \mapsto F(x, y)$ fonksiyonu $[b - K, b + K]$ üzerinde süreklidir, altta negatif, üstte pozitiftir. Ara değer teoremine (@thm:intermediate-value) göre $J$ içinde bir sıfırı vardır ve kesin artan olduğu için yalnızca bir sıfırı vardır. Bu sıfıra $\varphi(x)$ deyin. O zaman $I \times J$ içinde $F = 0$ olan noktalar tam olarak $(x, \varphi(x))$ noktalarıdır.

*Süreklilik.* $x_0 \in I$ olsun ve $\varepsilon > 0$, $[\varphi(x_0) - \varepsilon, \varphi(x_0) + \varepsilon] \subseteq J$ olacak kadar küçük olsun. $F(x_0, \cdot)$ kesin artan ve sıfırı $\varphi(x_0)$ olduğundan
$$ F\big(x_0, \varphi(x_0) - \varepsilon\big) < 0 < F\big(x_0, \varphi(x_0) + \varepsilon\big) . $$
$F$, $x$'e göre sürekli olduğundan aynı iki eşitsizlik, $I$ içindeki, $x_0$'a yakın her $x$ için de sağlanır. Bu $x$'ler için $F(x, \cdot)$ fonksiyonunun sıfırı $\varphi(x)$, $\varphi(x_0) - \varepsilon$ ile $\varphi(x_0) + \varepsilon$ arasında kalır. Demek ki $\varphi$, $x_0$'da süreklidir.

*Türev.* $x$ ve $x + h$, $I$ içinde olsun, $h \ne 0$ olsun ve $k = \varphi(x + h) - \varphi(x)$ alın. $I \times J$ kutusu dışbükeydir, bu yüzden $(x, \varphi(x))$ noktasından $(x + h, \varphi(x) + k)$ noktasına giden doğru parçası onun içinde kalır. İki uç da $F$'nin sıfırlarıdır. Çok değişkenli ortalama değer teoremine (@prop:chain-mvt-scalar) göre doğru parçası üzerinde bir $\mathbf{c}$ noktası vardır öyle ki
$$ 0 = F\big(x + h, \varphi(x) + k\big) - F\big(x, \varphi(x)\big) = F_x(\mathbf{c}) \, h + F_y(\mathbf{c}) \, k . $$
Yani $k/h = -F_x(\mathbf{c})/F_y(\mathbf{c})$. $h \to 0$ iken $\varphi$ sürekli olduğundan $k \to 0$ olur, dolayısıyla $\mathbf{c} \to (x, \varphi(x))$ olur. Kısmi türevler süreklidir ve kutuda $F_y \ne 0$ olduğundan $k/h$, @eq:inv-implicit-derivative ifadesinin sağ tarafına yakınsar. Bu sağ taraf $x$'in sürekli bir fonksiyonudur, bu yüzden $\varphi$, $C^1$ sınıfındandır.
:::

$\varphi$ fonksiyonu, $F(x, y) = 0$ denkleminin $(a, b)$ yakınında tanımladığı **kapalı fonksiyon**dur (implicit function). Teorem ona bir formül vermez ama türevini $F$ cinsinden verir. $\varphi$'nin türevlenebilir olduğunu bildikten sonra @eq:inv-implicit-derivative formülünü teorem olmadan da bulabilirsiniz. $F(x, \varphi(x)) = 0$ özdeşliğinin türevini, @eq:chain-implicit eşitliğindeki gibi zincir kuralıyla alın:
$$ F_x\big(x, \varphi(x)\big) + F_y\big(x, \varphi(x)\big) \, \varphi'(x) = 0 . $$
Teorem, $\varphi$'nin var olduğunu ve türevlenebilir olduğunu garanti eder, bu yüzden bu hesap geçerlidir.

$x$ ile $y$'nin rolleri değişebilir. $F_x(a, b) \ne 0$ ise değişkenlerin yeri değiştirilmiş aynı teorem, $(a, b)$ yakınında eğrinin bir $x = \psi(y)$ fonksiyonunun grafiği olduğunu söyler. Yani $\nabla F \ne \mathbf{0}$ olan bir noktanın yakınında sıfır kümesi, $x$'in bir fonksiyonunun ya da $y$'nin bir fonksiyonunun grafiğidir.

## Örnekler

::: example ex:inv-circle (Çember)
$F(x, y) = x^2 + y^2 - 1$ için $F_x = 2x$ ve $F_y = 2y$ olur. $(0.6, 0.8)$ noktasında $F_y = 1.6 \ne 0$. Teorem, $\varphi(0.6) = 0.8$ olan bir $\varphi$ verir, bu fonksiyon $\sqrt{1 - x^2}$'dir ve
$$ \varphi'(0.6) = -\frac{2 \cdot 0.6}{2 \cdot 0.8} = -0.75 . $$
$\varphi'(x) = -x/\sqrt{1 - x^2}$ formülü aynı değeri verir. $(1, 0)$ noktasında $F_y = 0$ olur ve teorem $y$ için uygulanamaz. Ama $F_x = 2 \ne 0$ olduğundan $(1, 0)$ yakınında çember, $y$'nin bir fonksiyonunun, yani $x = \sqrt{1 - y^2}$ fonksiyonunun grafiğidir. Teorem yalnızca iki kısmi türevin de sıfır olduğu noktalarda iki yönde de bozulur ve çemberin böyle noktası yoktur.
:::

::: example ex:inv-cubic-curve (Formülü olmayan bir eğri)
$F(x, y) = x^2 y + y^3 - 2$ olsun. O zaman
$$ F_x = 2xy, \qquad F_y = x^2 + 3y^2 . $$
$(1, 1)$ noktasında $F = 0$ ve $F_y = 4 \ne 0$. Yani $(1, 1)$ yakınında eğri, $\varphi(1) = 1$ olan $C^1$ sınıfından bir $\varphi$ fonksiyonunun grafiğidir ve
$$ \varphi'(1) = -\frac{F_x(1, 1)}{F_y(1, 1)} = -\frac{2}{4} = -\frac12 . $$
Teğet doğru, @fig:inv-implicit-slope içindeki resimde görüldüğü gibi, $y = 1 - \tfrac12(x - 1)$ doğrusudur ve $\varphi(1.1) \approx 0.95$ tahminini verir. $y^3 + 1.21 y = 2$ üçüncü dereceden denkleminin kökü $0.94824$'tür. Burada $\varphi$ bütün doğru üzerinde tanımlıdır. Her $x$ için $y \mapsto y^3 + x^2 y$ fonksiyonu kesin artandır ve $\pm\infty$'a ıraksar, bu yüzden $2$ değerini tek bir noktada alır. Örneğin $\varphi(0) = 2^{1/3}$.
:::

::: figure fig:inv-implicit-slope {fig=n2-implicit-slope width=0.6}
$x^2 y + y^3 = 2$ eğrisi, bir $\varphi$ kapalı fonksiyonunun grafiği. $(1, 1)$ noktasında $(F_x, F_y) = (2, 4)$ gradyanı eğriye diktir ve teğet doğrunun eğimi $-F_x/F_y = -\tfrac12$'dir.
:::

Resimdeki $\nabla F(1, 1) = (2, 4)$ gradyanı, $(1, -\tfrac12)$ teğet yönüne ortogonaldir. Bu, Bölüm 5'teki gradyanın düzey eğrisine ortogonal olduğu bilgisidir (@prop:chain-gradient-level-set). @eq:inv-implicit-derivative formülü de aynı şeyi söyler: $(1, \varphi'(x))$ teğet yönü $F_x \cdot 1 + F_y \cdot \varphi'(x) = 0$ denklemini sağlar.

::: pitfall pit:inv-vertical-tangent
$F_y(a, b) \ne 0$ koşulu yeterlidir ama gerekli değildir. $(0, 0)$ noktasında $F(x, y) = y^3 - x$ için $F_y = 3y^2 = 0$ olur, ama eğri $\varphi(x) = x^{1/3}$ fonksiyonunun grafiğidir. Bu fonksiyon süreklidir ve $0$'da türevlenebilir değildir. $F(x, y) = (y - x)^2$ için de $F_y(0, 0) = 0$ olur ve sıfır kümesi, türevlenebilir olan $\varphi(x) = x$ fonksiyonunun grafiğidir. $F_y(a, b) = 0$ olduğunda teorem karar vermez. Denklemi elle incelemeniz gerekir. Orijinde $F(x, y) = x^2 - y^2$ için sıfır kümesi $y = \pm x$ doğru çiftidir ve $(0, 0)$ yakınında iki eksenin hiçbiri üzerinde bir grafik değildir.
:::

::: check chk:inv-implicit-two
1. $y^5 + y = x$ denkleminin, $\mathbb{R}$'nin tamamında $y$'yi $x$'in $C^1$ sınıfından bir $\varphi$ fonksiyonu olarak tanımladığını gösterin ve $\varphi(2) = 1$ iken $\varphi'(2)$'yi bulun.
2. $e^{y} + xy = 1$ denklemi $(0, 0)$ noktasında sağlanır. Eğrinin o noktadaki eğimini bulun.
:::
