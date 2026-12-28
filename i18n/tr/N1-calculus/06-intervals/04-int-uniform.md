---
title: Düzgün süreklilik
source: content/N1-calculus/06-intervals/04-int-uniform.md
source_hash: "4ee9a98a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:cont-sqrt içinde $\sqrt x$ fonksiyonunun $a$ noktasındaki sürekliliği için $\delta$ değeri $\varepsilon \sqrt a$ idi ve bu değer 0'a yakın yerlerde küçülür. $[0, 1]$ üzerinde $x^2$ için böyle bir kayıp yoktur. $x, a \in [0, 1]$ için şu eşitsizlik geçerlidir:
$$ |x^2 - a^2| = |x + a|\,|x - a| \le 2|x - a| , $$
dolayısıyla $\delta = \varepsilon/2$ değeri $[0, 1]$ aralığının her $a$ noktasında aynı anda işe yarar. $(0, 1]$ üzerinde $1/x$ için durum farklıdır. $\varepsilon = 0.5$ ile $a$ noktasında işe yarayan en büyük $\delta$ değeri $\varepsilon a^2/(1 + \varepsilon a)$ olur: bu değer $a = 0.5$ için $0.1$, $a = 0.3$ için $0.039$ eder ve $a \to 0$ iken 0'a yakınsar. @fig:int-uniform iki durumu da süreklilik tanımının kutularıyla çiziyor; kutular grafiğin birkaç noktasına yerleştirilmiştir.

::: figure fig:int-uniform {fig=n1-uniform-continuity width=1}
Bir grafiğin üzerinde ortalanmış, yüksekliği $2\varepsilon$ ve genişliği $2\delta$ olan kutular. (a) $[0, 1]$ üzerinde $x^2$ ve $\varepsilon = 0.25$: aynı $\delta = 0.125$ değeri $a = 0.2$, $0.55$ ve $0.9$ noktalarında işe yarar ve grafik her kutudan yan kenarlarından çıkar. (b) $(0, 1]$ üzerinde $1/x$ ve $\varepsilon = 0.5$: işe yarayan en büyük $\delta$ değeri $a = 0.85$ için $0.254$, $a = 0.5$ için $0.1$ ve $a = 0.3$ için $0.039$ olur; tek bir $\delta$ bütün noktalarda işe yaramaz.
:::

Fark, niceleyicilerin sırasındadır. $D$ üzerinde süreklilik şunu söyler: her $a \in D$ ve her $\varepsilon > 0$ için bir $\delta > 0$ vardır, yani $\delta$ değeri $a$'ya bağlı olabilir. Sonraki tanım, noktadan önce seçilen bir $\delta$ ister.

::: definition def:uniformly-continuous (Düzgün süreklilik)
$f : D \to \mathbb{R}$ bir fonksiyon olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $f$ fonksiyonuna $D$ üzerinde **düzgün sürekli** (uniformly continuous) denir:
$$ |f(x) - f(y)| < \varepsilon \quad\text{şu koşulu sağlayan her } x, y \in D \text{ için: } |x - y| < \delta . $$
:::

::: lean def:uniformly-continuous
:::

Düzgün sürekli bir fonksiyon her noktada süreklidir: $y = a$ alın. İlk örnekler, @exr:cont-lipschitz içindeki gibi $|f(x) - f(y)| \le K|x - y|$ biçimindeki sınırlardan gelir; bu durumda $\delta = \varepsilon/K$ işe yarar.

::: example ex:int-uniform (Düzgün sürekli fonksiyonlar)
1. $[0, 1]$ üzerinde $x^2$, yukarıdaki gibi $\delta = \varepsilon/2$ ile. $[-R, R]$ üzerinde aynı akıl yürütme $|x^2 - y^2| \le 2R|x - y|$ ve $\delta = \varepsilon/(2R)$ verir.
2. $\mathbb{R}$ üzerinde $|x|$, $\delta = \varepsilon$ ile, çünkü $\big||x| - |y|\big| \le |x - y|$.
3. $[1, \infty)$ üzerinde $1/x$. $x, y \ge 1$ için $\left|\dfrac1x - \dfrac1y\right| = \dfrac{|x - y|}{xy} \le |x - y|$ olur, dolayısıyla $\delta = \varepsilon$ işe yarar.
:::

Bir fonksiyonun düzgün sürekli olmadığını göstermek için tanımın değilini alın. Öyle bir $\varepsilon > 0$ vardır ki hiçbir $\delta > 0$ işe yaramaz: bazı $x, y \in D$ için $|x - y| < \delta$ ve $|f(x) - f(y)| \ge \varepsilon$ olur. $\delta = 1/n$ alınca bu, iki diziyle yapılan bir teste dönüşür.

::: proposition prop:int-not-uniform (Düzgün sürekliliğin bozulduğunu gösteren iki dizi)
$f : D \to \mathbb{R}$ fonksiyonu $D$ üzerinde ancak ve ancak bir $\varepsilon > 0$ ile $D$ içinde $x_n - y_n \to 0$ ve her $n$ için $|f(x_n) - f(y_n)| \ge \varepsilon$ koşullarını sağlayan $(x_n)$ ve $(y_n)$ dizileri varsa düzgün sürekli değildir.
:::

::: proof
$f$ düzgün sürekli değilse değillemedeki $\varepsilon$ sayısını alın ve $\delta = 1/n$ için $|x_n - y_n| < 1/n$ ve $|f(x_n) - f(y_n)| \ge \varepsilon$ olan $x_n, y_n$ değerlerini seçin. Tersine, böyle diziler ve herhangi bir $\delta > 0$ verilsin. Bazı $n$ için $|x_n - y_n| < \delta$ ve $|f(x_n) - f(y_n)| \ge \varepsilon$ olur, dolayısıyla bu $\delta$ işe yaramaz.
:::

::: lean prop:int-not-uniform
:::

::: example ex:int-not-uniform (Düzgün sürekli olmayan fonksiyonlar)
1. $(0, 1]$ üzerinde $1/x$. $x_n = 1/n$ ve $y_n = 1/(n + 1)$ alın. O zaman $x_n - y_n \to 0$ ve her $n$ için $|f(x_n) - f(y_n)| = 1$ olur.
2. $\mathbb{R}$ üzerinde $x^2$. $x_n = n + 1/n$ ve $y_n = n$ alın. O zaman $x_n - y_n = 1/n \to 0$ ve $x_n^2 - y_n^2 = 2 + 1/n^2 \ge 2$ olur. Grafik giderek dikleşir, bu yüzden sabit bir $\delta$ uzaklarda işe yaramaz.
:::

İki aksaklık da tanım kümesinden kaynaklanır. İlk tanım kümesi kapalı değildir, ikincisi sınırlı değildir. Kapalı ve sınırlı bir aralıkta süreklilik yeterlidir.

::: theorem thm:heine-cantor (Heine-Cantor teoremi)
$f$ fonksiyonu $[a, b]$ üzerinde sürekli olsun. O zaman $f$ fonksiyonu $[a, b]$ üzerinde düzgün süreklidir.
:::

::: proof
Öyle olmadığını varsayın. @prop:int-not-uniform gereğince bir $\varepsilon > 0$ ile $[a, b]$ içinde, $x_n - y_n \to 0$ ve $|f(x_n) - f(y_n)| \ge \varepsilon$ olan $(x_n)$, $(y_n)$ dizileri vardır. @thm:bolzano-weierstrass gereğince bir $(x_{n_k})$ alt dizisinin bir $c$ limiti vardır ve @prop:limit-preserves-le gereğince $c \in [a, b]$ olur. O zaman $y_{n_k} = x_{n_k} - (x_{n_k} - y_{n_k}) \to c - 0 = c$ olur. @cor:cont-sequential gereğince hem $f(x_{n_k})$ hem de $f(y_{n_k})$, $f(c)$'ye yakınsar, dolayısıyla farkları 0'a yakınsar. Bu, $|f(x_{n_k}) - f(y_{n_k})| \ge \varepsilon$ ile çelişir.
:::

::: lean thm:heine-cantor
:::

Örneğin, @ex:cont-sqrt içindeki $\delta = \varepsilon\sqrt a$ tersini düşündürse de $\sqrt x$ fonksiyonu $[0, 1]$ üzerinde düzgün süreklidir. O $\delta$ yalnızca bir seçimdi, en büyüğü değildi; 0'ın yakınında $\delta = \varepsilon^2$ seçimi bütün noktalar için işe yarar (@exr:int-sqrt-uniform). Teorem $\delta$ için bir formül vermez, ama bir güvence verir. $f$ fonksiyonu $[a, b]$ üzerinde sürekliyse ve adımı $\delta$ olan bir ızgara üzerinde bir değer tablosu verilmişse, $f$'nin her değeri, en yakın ızgara noktasındaki değerden $\varepsilon$'dan az uzaktadır. Bölüm 10 bu güvenceyi, sürekli fonksiyonların integrallerinin olduğunu ispatlamak için kullanır.

::: pitfall pit:int-uniform-pieces
Bir tanım kümesinin her parçasında düzgün süreklilik, sonsuz sayıda parçanın birleşiminde düzgün süreklilik vermez. $x^2$ fonksiyonu her $[-R, R]$ üzerinde düzgün süreklidir ama bu aralıkların birleşimi olan $\mathbb{R}$ üzerinde değildir: $\delta = \varepsilon/(2R)$ değeri $R$ büyüdükçe küçülür. İki parça için, parçalar ortak bir ucu olan kapalı aralıklarsa bu ifade doğrudur (@exr:int-uniform-pieces).
:::

::: check chk:int-uniform
1. $[-1, 1]$ üzerinde $x^3$ için $\varepsilon = 0.03$ iken işe yarayan bir $\delta$ verin.
2. İki dizi kullanarak $x^3$ fonksiyonunun $\mathbb{R}$ üzerinde düzgün sürekli olmadığını gösterin.
3. $1/x$ fonksiyonu $[0.01, 1]$ üzerinde düzgün sürekli midir? Bir gerekçe ve $\varepsilon = 1$ için bir $\delta$ verin.
:::
