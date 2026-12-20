---
title: Değişkenlerine ayrılabilir denklemler
source: content/N1-calculus/17-differential-equations/03-ode-separable.md
source_hash: "f0c0dd3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sağ tarafı $x$'in bir fonksiyonu ile $y$'nin bir fonksiyonunun çarpımı olan $y' = g(x)\,h(y)$ denklemine **değişkenlerine ayrılabilir denklem** (separable equation) denir. $y' = ky$, $y' = xy$ ve $y' = y^2$ örnek olarak verilebilir. Yöntemin fikri, $h(y)$'ye bölmek ve iki tarafın integralini almaktır. $h(y_0) \ne 0$ olsun. $H$, $y_0$ civarında $1/h$ fonksiyonunun bir ters türevi, $G$ de $g$ fonksiyonunun bir ters türevi olsun. Bir $y$ çözümü için zincir kuralı şunu verir:
$$ \frac{d}{dx} H\big(y(x)\big) = \frac{y'(x)}{h(y(x))} = g(x) , $$
yani $H(y(x)) = G(x) + C$ olur. Bu denklemi $y(x)$ için çözebilirsek çözümü bulmuş oluruz.

::: proposition prop:ode-separable (Değişkenlerin ayrılması)
$g$, bir $I$ açık aralığında sürekli, $h$ de bir $J$ açık aralığında sürekli olsun. $x_0 \in I$ ve $h(y_0) \ne 0$ olan $y_0 \in J$ alalım. $J_0 \subseteq J$, $y_0$'ı içeren ve üzerinde $h$'nin sıfırı bulunmayan bir açık aralık olsun. Şunları tanımlayalım:
$$ G(x) = \int_{x_0}^x g(t)\,dt, \qquad H(y) = \int_{y_0}^y \frac{dt}{h(t)} \quad (y \in J_0) . $$
$x_0$'ı içeren bir $I_0 \subseteq I$ aralığında tanımlı ve değerleri $J_0$ içinde olan bir $y$ fonksiyonu, ancak ve ancak bütün $x \in I_0$ için $H(y(x)) = G(x)$ ise $y' = g(x)h(y)$, $y(x_0) = y_0$ problemini çözer. $x_0$ etrafında bir açık aralıkta böyle bir çözüm vardır ve her aralıkta bu çözüm tektir.
:::

::: proof
$1/h$ fonksiyonu $J_0$ üzerinde süreklidir ve sıfırı yoktur. Bu yüzden ara değer teoremine (@thm:intermediate-value) göre orada hep aynı işaretlidir. @thm:ftc-first gereğince $H' = 1/h$ olduğundan $H$, $J_0$ üzerinde kesin monotondur ve $H(J_0)$, $H(y_0) = 0$ değerini içeren bir açık aralıktır.

$y$ bir çözümse zincir kuralına göre $(H \circ y)' = y'/h(y) = g = G'$ olur. $H \circ y$ ve $G$ fonksiyonlarının türevleri aynıdır ve $x_0$'da değerleri 0'dır. Bu yüzden @prop:zero-derivative-constant gereğince $I_0$ üzerinde eşittirler. Tersine, $I_0$ üzerinde $H(y(x)) = G(x)$ olsun. O zaman $y = H^{-1} \circ G$ olur. @thm:inverse-derivative gereğince $H^{-1}$ türevlenebilirdir ve türevi $1/H'(H^{-1}(s)) = h(H^{-1}(s))$ olur. Zincir kuralına göre $y' = h(y)\, g$ ve $y(x_0) = H^{-1}(0) = y_0$ bulunur.

$G$ sürekli ve $G(x_0) = 0$ olduğundan, ayrıca $H(J_0)$ kümesi 0 etrafında bir açık aralık olduğundan, $x_0$ etrafındaki bir açık aralıkta her $x$ için $G(x) \in H(J_0)$ olur ve orada $y = H^{-1} \circ G$ bir çözümdür. Her $I_0$ aralığında çözüm $H^{-1} \circ G$ olmak zorundadır, çünkü $H$ bire birdir.
:::

::: lean prop:ode-separable
:::

::: example ex:ode-separable-blowup (y' = y^2 denklemi)
$y' = y^2$, $y(0) = 1$ problemini çözün. $g = 1$ ve $h(y) = y^2$ ile $\int_1^y dt/t^2 = 1 - 1/y$ ve $G(x) = x$ bulunur. Yani $1 - 1/y = x$ ve
$$ y(x) = \frac{1}{1 - x} \qquad (x < 1) . $$
Çözüm $(-\infty, 1)$ üzerinde vardır ve $x \to 1$ iken sonsuza ıraksar. $y(0) = y_0 > 0$ için aynı adımlar $y = y_0/(1 - y_0 x)$ verir. Bu çözüm $x = 1/y_0$ noktasında sona erer: başlangıç ne kadar büyükse son o kadar erken gelir.
:::

::: pitfall pit:ode-lost-solutions (Sıfıra bölmek çözümleri kaybettirir)
Yöntem $h(y)$'ye böler. $h(c) = 0$ ise $y = c$ sabit fonksiyonu bir çözümdür ve yöntemin formülü onu içermez. $y' = y^2$ için $y = 0$ çözümü kaybolur, çünkü $y = 1/(C - x)$ içinde hiçbir $C$ değeri onu vermez. $y' = 3y^{2/3}$ için kayıp daha da kötüdür. Yöntem $y = (x - c)^3$ verir ve sıfır çözümü bu eğrilerle birleştirilebilir. Böylece $y(0) = 0$ olan problemin sonsuz sayıda çözümü olur (@sec:ode-picard).
:::

## Lojistik denklem

Bir nüfus sonsuza kadar $e^{rt}$ gibi büyüyemez: yiyecek tükenir. 1838'de Verhulst, $y$ nüfusu bir $K$ sınırına, yani taşıma kapasitesine yaklaştıkça düşen bir büyüme hızı önerdi. Bu, **lojistik denklem** (logistic equation) denen denklemi verir:
$$ y' = r y \left( 1 - \frac{y}{K} \right), \qquad r, K > 0 . $$ {#eq:ode-logistic}
Küçük $y$ için parantez içindeki çarpan 1'e yakındır ve $y$, $e^{rt}$ gibi büyür. $K$ yakınında çarpan 0'a yakındır ve büyüme durur. $y = 0$ ve $y = K$ sabit fonksiyonları çözümdür.

$0 < y_0 < K$ olsun. Değişkenleri ayırın ve $\dfrac{K}{y(K - y)} = \dfrac1y + \dfrac{1}{K - y}$ kısmi kesirlerini kullanın:
$$ \int \frac{K\,dy}{y(K - y)} = \ln \frac{y}{K - y} = rt + C . $$
$t = 0$ için $C = \ln(y_0/(K - y_0))$ bulunur. $y$ için çözersek şunu elde ederiz:
$$ y(t) = \frac{K}{1 + \left( \dfrac{K}{y_0} - 1 \right) e^{-rt}} . $$ {#eq:ode-logistic-solution}
Doğrudan bir kontrol, @eq:ode-logistic-solution formülünün her $y_0 > 0$ için ($y_0 > K$ için de) ve bütün $t \ge 0$ için problemi çözdüğünü gösterir. $y_0 < K$ için çözüm $K$'ya doğru artar. @eq:ode-logistic gereğince $y'$ hızı $y = K/2$ iken en büyüktür. Bu yüzden eğri, $K/2$'yi geçtiği $t^* = \ln(K/y_0 - 1)/r$ anında en diktir. $y_0 > K$ için çözüm $K$'ya doğru azalır. @fig:ode-logistic beş çözümü gösteriyor.

::: figure fig:ode-logistic {fig=n1-logistic width=0.8}
$r = K = 1$ olan $y' = y(1 - y)$ lojistik denkleminin $y_0 = 0.02, 0.1, 0.5, 1.5, 2$ için çözümleri. Kesikli çizgiler $y = K = 1$ ve $y = K/2$ doğrularıdır. $K$'nın altındaki her çözüm S biçimindedir. Çözüm, $K/2$'yi geçtiği $t^* = \ln(1/y_0 - 1)$ anında en diktir. Örneğin $y_0 = 0.02$ için $t^* = 3.89$'dur.
:::

$r = K = 1$ ve $y_0 = 0.1$ için @eq:ode-logistic-solution formülü $y(4) = 1/(1 + 9e^{-4}) = 0.858486$ verir. @sec:ode-euler kısmında aynı değer Euler yöntemiyle hesaplanır.

::: check chk:ode-separable
1. $y' = e^{-y}$, $y(0) = 0$ problemini çözün. Çözüm hangi aralıkta vardır?
2. $y' = x/y$, $y(0) = 1$ problemini çözün.
3. Bir lojistik nüfusta $r = 0.5$ (yıl başına), $K = 100$ ve $y_0 = 10$. Nüfus 50'ye ne zaman ulaşır?
:::
