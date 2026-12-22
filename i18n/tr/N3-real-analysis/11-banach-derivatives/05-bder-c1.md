---
title: Sürekli türevlenebilir dönüşümler
source: content/N3-real-analysis/11-banach-derivatives/05-bder-c1.md
source_hash: "5aa608bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters fonksiyon teoremi yalnızca bir noktadaki türevden fazlasını ister. Noktanın yakınındaki türevin, noktadaki türeve yakın kalmasını ister. Doğal koşul, türevin noktaya sürekli biçimde bağlı olmasıdır.

## $C^1$ sınıfı

$U \subseteq X$ açık olsun ve $f \colon U \to Y$ türevlenebilir olsun. O zaman türev, normlu bir uzaya giden bir $Df \colon U \to L(X, Y)$ dönüşümüdür ve bunun sürekli olup olmadığını sorabiliriz.

::: definition def:bder-c1 ($C^1$ dönüşüm)
$U$ üzerinde türevlenebilir olan ve $Df \colon U \to L(X, Y)$ dönüşümü operatör normuna göre sürekli olan bir $f \colon U \to Y$ dönüşümüne **$C^1$ dönüşüm** ($C^1$ map) denir. Bu durumda $f$ sürekli türevlenebilirdir deriz ve $f \in C^1(U, Y)$ yazarız.
:::

::: lean def:bder-c1
:::

Süreklilik operatör normuna göredir: $x \to a$ iken $\lVert Df(x) - Df(a) \rVert \to 0$ olur. $X = Y = \mathbb{R}$ için tanım, türevi sürekli olan fonksiyonları verir. $X = \mathbb{R}^n$ ve $Y = \mathbb{R}^m$ için operatör normu, Jacobi matrisinin elemanlarının maksimumuna denktir. Bu yüzden $f$, ancak ve ancak kısmi türevleri sürekliyse $C^1$'dir. Önceki kısımlardaki dönüşümler $C^1$'dir.

1. Sınırlı bir doğrusal $A$ dönüşümünün türevi sabit olup $A$'dır.
2. Sınırlı bir çift doğrusal $b$ dönüşümünün türevi @eq:bder-bilinear ile verilir ve $\lVert Db(x, y) - Db(x', y') \rVert \le 2 C \lVert (x - x', y - y') \rVert$ olur.
3. $g \in C^1(\mathbb{R})$ için @prop:bder-superposition önermesindeki süperpozisyon operatörü $\lVert DN(f) - DN(f_1) \rVert \le \lVert g' \circ f - g' \circ f_1 \rVert_\infty$ eşitsizliğini sağlar. $g'$ sınırlı aralıklarda düzgün sürekli olduğundan, bu değer $f_1 \to f$ iken $0$'a yakınsar.
4. @prop:bder-inverse-operators önermesindeki $B \mapsto B^{-1}$ tersleme dönüşümünün $B$ noktasındaki türevi $H \mapsto -B^{-1} H B^{-1}$'dir. $B \mapsto B^{-1}$ sürekli olduğundan bu türev $B$'ye sürekli biçimde bağlıdır.

$Df$ kendisi türevlenebilirse, türevi $D^2 f(a)$, $L(X, L(X, Y))$ içinde yer alır ve $C^k$ sınıfları aynı yolla elde edilir. Bu bölüm yalnızca $C^1$'e ihtiyaç duyar.

## Noktaya sürekli biçimde bağlı Gâteaux türevleri

@sec:bder-gateaux, bir noktadaki Gâteaux türevinin Fréchet türevi olmak zorunda olmadığını gösterdi. Türev bir açık küme üzerinde varsa ve orada sürekliyse, Fréchet türevi olur.

::: proposition prop:bder-gateaux-c1 (Sürekli Gâteaux türevleri)
$f \colon U \to Y$ dönüşümünün her $x \in U$ noktasında bir $G(x) \in L(X, Y)$ Gâteaux türevi olsun ve $G \colon U \to L(X, Y)$ sürekli olsun. O zaman $f$ bir $C^1$ dönüşümdür ve $Df = G$ olur.
:::

::: proof
$a \in U$ ve $\varepsilon > 0$ seçelim. $B(a, \delta) \subseteq U$ olacak ve $x \in B(a, \delta)$ için $\lVert G(x) - G(a) \rVert \le \varepsilon$ olacak biçimde bir $\delta > 0$ alalım. $\lVert h \rVert < \delta$ olsun ve şunu tanımlayalım:
$$ \varphi(t) = f(a + t h) - t \, G(a) h \qquad (0 \le t \le 1) . $$
Her $t$ için, $a + t h$ noktasında $h$ yönündeki Gâteaux türevinin tanımı şunu verir:
$$ \varphi'(t) = \lim_{s \to 0} \frac{f(a + t h + s h) - f(a + t h)}{s} - G(a) h = \big( G(a + t h) - G(a) \big) h . $$
Böylece $\varphi$, $[0, 1]$ üzerinde türevlenebilirdir, dolayısıyla süreklidir ve $\lVert \varphi'(t) \rVert \le \varepsilon \lVert h \rVert$ olur. @lem:bder-mean-value-curve gereğince şu geçerlidir:
$$ \lVert f(a + h) - f(a) - G(a) h \rVert = \lVert \varphi(1) - \varphi(0) \rVert \le \varepsilon \lVert h \rVert . $$
Bu, $A = G(a)$ için @eq:bder-frechet koşuludur. Yani $Df(a) = G(a)$ ve $Df = G$ süreklidir.
:::

Bu, uygulamada işe yarayan bir test verir. Bir dönüşümün $C^1$ olduğunu göstermek için yönlü türevleri hesaplayın, bunların sınırlı bir doğrusal dönüşüm oluşturduğunu kontrol edin ve bu dönüşümün noktaya sürekli biçimde bağlı olduğunu kontrol edin. Kalan için bir sınır gerekmez. $\mathbb{R}^n$ üzerindeki dönüşümler için daha zayıf bir test yeter: N2, sürekli kısmi türevlerin bir $C^1$ dönüşüm verdiğini gösterir.

## Kesin türevler

Ters fonksiyon teoremi, $C^1$ olmanın bir sonucunu kullanır: $Df(a)$ doğrusal dönüşümü, yalnızca $x' = a$ olan çiftler için değil, $a$ yakınındaki bütün nokta çiftleri için $f(x) - f(x')$ farklarına yaklaşır.

::: definition def:bder-strict (Kesin türev)
$f \colon U \to Y$ bir dönüşüm, $a \in U$ ve $A \in L(X, Y)$ olsun. Şu koşul sağlanıyorsa $A$'ya $f$'nin $a$ noktasındaki **kesin türev**i (strict derivative) denir:
$$ \lim_{\substack{x, x' \to a \\ x \ne x'}} \frac{\lVert f(x) - f(x') - A (x - x') \rVert}{\lVert x - x' \rVert} = 0 . $$ {#eq:bder-strict}
Bu durumda $f$, $a$ noktasında kesin türevlenebilirdir deriz.
:::

::: lean def:bder-strict
:::

$x' = a$ alınırsa @eq:bder-strict, @eq:bder-frechet ifadesine dönüşür. Bu yüzden kesin türev bir Fréchet türevidir. Karşıtı geçersizdir. $f(0) = 0$ olan $f(x) = x^2 \sin(1/x)$ fonksiyonunda $|f(x)| \le x^2$ olduğundan $f'(0) = 0$'dır. $x_n = 1/(2\pi n)$ ve $x_n' = 1/(2\pi n + \pi/2)$ alalım. O zaman $f(x_n) = 0$ ve $f(x_n') = x_n'^2$ olur ve
$$ \frac{f(x_n) - f(x_n')}{x_n - x_n'} = -\frac{x_n'^2}{x_n - x_n'} = -\frac{2\pi n}{(2\pi n + \pi/2)(\pi/2)} \to -\frac{2}{\pi} . $$
$0$ yakınındaki kesen eğimleri $f'(0) = 0$'a yakınsamaz, dolayısıyla $f$, $0$ noktasında kesin türevlenebilir değildir. Kesin türev, birebirlik için önemlidir. $x + 2 x^2 \sin(1/x)$ fonksiyonunun $0$ noktasında türevi $1$'dir ama $0$ noktasını içeren hiçbir aralıkta birebir değildir (@exr:bder-strict-needed).

::: proposition prop:bder-c1-strict ($C^1$ dönüşümler kesin türevlenebilirdir)
$f \colon U \to Y$ bir $C^1$ dönüşüm olsun ve $a \in U$ olsun. O zaman $f$, $a$ noktasında kesin türevlenebilirdir ve kesin türevi $Df(a)$'dır. Üstelik her $\varepsilon > 0$ için şu koşulu sağlayan bir $\delta > 0$ vardır:
$$ \lVert f(x) - f(x') \rVert \le (\lVert Df(a) \rVert + \varepsilon) \lVert x - x' \rVert \qquad \text{şu değerler için: } x, x' \in B(a, \delta) . $$
:::

::: proof
$\varepsilon > 0$ olsun. $Df$ sürekli olduğundan, $B(a, \delta) \subseteq U$ olacak ve $z \in B(a, \delta)$ için $\lVert Df(z) - Df(a) \rVert \le \varepsilon$ olacak biçimde bir $\delta > 0$ vardır. Yuvar dışbükey olduğundan, $x, x' \in B(a, \delta)$ için $[x', x]$ doğru parçası yuvarın içinde kalır. Ortalama değer eşitsizliğinin $T = Df(a)$ ile @eq:bder-mean-value biçimi şunu verir:
$$ \lVert f(x) - f(x') - Df(a)(x - x') \rVert \le \varepsilon \lVert x - x' \rVert . $$
Bu, @eq:bder-strict ifadesidir. Üçgen eşitsizliği Lipschitz sınırını verir.
:::

::: lean prop:bder-c1-strict
:::

İspattaki eşitsizlik, ters fonksiyon teoreminin varsayımı kullandığı biçimdir. Mathlib, ters fonksiyon teoremini kesin türevi olan dönüşümler için ifade eder. Bu, $C^1$'den daha zayıf bir varsayımdır.

::: check chk:bder-c1
1. $f(x) = x |x|$ fonksiyonunun $\mathbb{R}$ üzerinde $C^1$ olduğunu gösterin ve $0$ noktasındaki kesin türevini bulun.
2. $C[0, 1]$ üzerinde $F(f) = \int_0^1 f^2$ olsun. $\lVert DF(f) - DF(g) \rVert = 2 \lVert f - g \rVert_1$ olduğunu gösterin.
3. $f$, $a$ noktasında kesin türevlenebilir olsun ve $Df(a) = 0$ olsun. Her $\varepsilon > 0$ için $f$ dönüşümünün $a$ çevresindeki bir yuvarda $\varepsilon$ sabitiyle Lipschitz olduğunu gösterin.
:::
