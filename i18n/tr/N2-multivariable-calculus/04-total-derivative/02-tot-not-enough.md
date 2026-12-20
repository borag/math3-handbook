---
title: Kısmi türevler neden yetmez
source: content/N2-multivariable-calculus/04-total-derivative/02-tot-not-enough.md
source_hash: "ebd325b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de bir noktada türevi olan fonksiyon o noktada süreklidir (@thm:differentiable-continuous) ve grafiğinin orada bir teğet doğrusu vardır. $\mathbb{R}^n$ içindeki bir türevden de aynısını isteriz. Kısmi türevler bu sınavı geçemez.

::: example ex:tot-bad-function (Süreklilik olmadan kısmi türevler)
$f$ fonksiyonu şöyle tanımlansın:
$$ f(x, y) = \frac{xy}{x^2 + y^2} \quad \text{şu değerler için: } (x, y) \ne (0, 0) , \qquad f(0, 0) = 0 . $$ {#eq:tot-bad-function}
İki eksende de $f$ sıfırdır, bu yüzden @eq:tot-partial içindeki fark bölümlerinin orijinde hepsi sıfırdır. Böylece $f_x(0, 0) = f_y(0, 0) = 0$ olur.

Şimdi orijinden farklı bir noktayı $r > 0$ olmak üzere $(r\cos\theta, r\sin\theta)$ olarak yazın. O zaman şu eşitlik vardır:
$$ f(r\cos\theta, r\sin\theta) = \cos\theta \sin\theta = \tfrac{1}{2}\sin 2\theta . $$
Demek ki $f$, orijinden çıkan her ışın üzerinde sabittir ve değeri ışının açısına bağlıdır. $y = x$ doğrusu üzerinde değer $1/2$'dir, bu yüzden $t \to 0$ iken $f(t, t) \to 1/2 \ne f(0, 0)$ olur ve $f$ orijinde sürekli değildir. @fig:tot-bad-function içindeki resim grafiği gösteriyor.

Bir $\mathbf{u} = (\cos\theta, \sin\theta)$ birim vektörü ve $t \ne 0$ için fark bölümü $f(t\mathbf{u})/t = \sin(2\theta)/(2t)$ olur. $\sin 2\theta \ne 0$ ise bu bölümün limiti yoktur. Demek ki $f$'nin orijinde yönlü türevi yalnızca eksenler boyunca vardır.
:::

::: figure fig:tot-bad-function {fig=n2-bad-function width=0.75}
Yarıçapı 1 olan daire üzerinde $f(x, y) = xy/(x^2 + y^2)$ fonksiyonunun grafiği. Grafik, orijinden çıkan 32 ışın üzerindeki doğru parçalarıyla ve birim çember üzerindeki eğrisiyle çizilmiştir. Orijinden çıkan her ışının üzerinde grafik, $\tfrac{1}{2}\sin 2\theta$ yüksekliğinde yatay bir doğru parçasıdır. Yükseklikler $-1/2$ ile $1/2$ arasında değişir, bu yüzden orijin yakınında $f$, $[-1/2, 1/2]$ içindeki bütün değerleri alır. Eksenler boyunca yükseklik 0'dır ve bu, kısmi türevlerin 0 olmasını verir.
:::

Kısmi türevler $f$'ye yalnızca orijinden geçen iki doğru boyunca bakar. Bu doğruların dışında $f$ her şeyi yapabilir. O hâlde bütün doğrular boyunca yönlü türevleri istemek doğaldır. Sonraki örnek bunun da yetmediğini gösteriyor.

::: example ex:tot-all-directions (Süreklilik olmadan bütün yönlü türevler)
$g$ fonksiyonu şöyle tanımlansın:
$$ g(x, y) = \frac{x^2 y}{x^4 + y^2} \quad \text{şu değerler için: } (x, y) \ne (0, 0) , \qquad g(0, 0) = 0 . $$ {#eq:tot-all-directions}
$\mathbf{u} = (u_1, u_2)$ bir vektör olsun. $u_2 = 0$ ise her $t$ için $g(t\mathbf{u}) = 0$ olur, dolayısıyla $D_{\mathbf{u}} g(0, 0) = 0$ bulunur. $u_2 \ne 0$ ise $t \ne 0$ için şu bulunur:
$$ \frac{g(t\mathbf{u}) - g(0, 0)}{t} = \frac{t^3 u_1^2 u_2}{t \, (t^4 u_1^4 + t^2 u_2^2)} = \frac{u_1^2 u_2}{t^2 u_1^4 + u_2^2} \to \frac{u_1^2}{u_2} \quad (t \to 0) . $$
Demek ki $g$ fonksiyonunun orijinde her vektör boyunca bir yönlü türevi vardır. Orijinden geçen her doğru üzerinde $g$, tek değişkenli türevlenebilir bir fonksiyondur.

Ama $x \ne 0$ olmak üzere $y = x^2$ parabolü üzerinde $g(x, x^2) = x^4/(2x^4) = 1/2$ bulunur. Parabol orijinden geçer, bu yüzden $g$ orijinde sürekli değildir. Parabol, orijinden geçen her doğruyla orijinde ve en çok bir noktada daha kesişir, bu yüzden hiçbir doğru bu sıçramayı fark etmez.
:::

$\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$ dönüşümünün de bir kusuru vardır. $u_2 \ne 0$ için bu dönüşüm $u_1^2/u_2$'dir ve bu, $\mathbf{u}$'nun doğrusal bir fonksiyonu değildir. Örneğin $D_{(1, 1)} g = 1$ ve $D_{(0, 1)} g = 0$ iken $D_{(1, 2)} g = 1/2$'dir. @sec:tot-derivative kısmında, iyi bir türevin yönün doğrusal bir fonksiyonunu verdiğini göreceğiz.

::: pitfall pit:tot-partials-not-enough (Kısmi türevler süreklilik vermez)
$\mathbf{a}$ noktasında kısmi türevlerin var olmasından $f$'nin $\mathbf{a}$'da sürekli olduğu sonucunu çıkarmayın. Küçük $\mathbf{h}$ için $f(\mathbf{a} + \mathbf{h}) \approx f(\mathbf{a}) + \sum_i \partial_i f(\mathbf{a}) h_i$ olduğu sonucunu da çıkarmayın. @ex:tot-bad-function örneğindeki $f$ fonksiyonu için sağ taraf her $\mathbf{h}$ için 0'dır, oysa her $t \ne 0$ için $f(t, t) = 1/2$'dir.
:::

Eksik olan nedir? Her yönlü türev tek bir doğru boyunca bir yaklaşım verir ve yaklaşımın kalitesi her yeni doğruda daha kötü olabilir. Yönü ne olursa olsun, bütün küçük $\mathbf{h}$ için aynı anda iyi olan tek bir yaklaşıma ihtiyacımız var. Bu, sonraki kısımdaki tam türevdir.

::: check chk:tot-not-enough
@ex:tot-all-directions örneğindeki $g$ fonksiyonu için $\mathbf{u} = (1, -1)$ ve $\mathbf{u} = (2, 1)$ olmak üzere $D_{\mathbf{u}} g(0, 0)$ değerlerini hesaplayın. $g$, $y = 0$ doğrusu üzerinde sürekli midir?
:::
