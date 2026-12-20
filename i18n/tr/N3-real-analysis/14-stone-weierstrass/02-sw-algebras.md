---
title: Fonksiyon cebirleri
source: content/N3-real-analysis/14-stone-weierstrass/02-sw-algebras.md
source_hash: "81169487"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $K$ kompakt bir metrik uzaydır ve $C(K)$, $K$ üzerindeki sürekli gerçek fonksiyonlardan oluşan ve maksimum normu $\lVert f \rVert_\infty$ ile donatılan Banach uzayıdır (@thm:nsp-ck-banach). $[a, b]$ üzerindeki polinomların üç özelliği vardır ve @sec:sw-theorem içindeki ispatlar bu özellikleri kullanır. Polinomların toplamları ve çarpımları polinomdur, sabit katları polinomdur ve $x$ polinomu farklı noktalarda farklı değerler alır. Marshall Stone, $K$ üzerindeki fonksiyonlardan oluşan ve bu özellikleri taşıyan hangi kümelerin $C(K)$ içinde yoğun olduğunu sordu.

## C(K)'nin alt cebirleri

::: definition def:sw-subalgebra (Fonksiyon cebiri)
$A \subseteq C(K)$ kümesi $C(K)$'nin bir doğrusal alt uzayı ise ve her $f, g \in A$ için $fg \in A$ ise, $A$'ya $K$ üzerinde bir **fonksiyon cebiri** (algebra of functions) ya da $C(K)$'nin bir alt cebiri denir.
:::

::: lean def:sw-subalgebra
:::

::: example ex:sw-algebras (Fonksiyon cebirleri)
1. $[a, b]$ üzerinde fonksiyon olarak polinomlar. $[-1, 1]$ üzerinde $p(-x) = p(x)$ koşulunu sağlayan çift polinomlar.
2. $f(0) = 0$ koşulunu sağlayan $f \in C[0, 1]$ fonksiyonları. Sabit terimi olmayan polinomlar.
3. $K$ üzerindeki Lipschitz fonksiyonları (@def:mcont-lipschitz). Lipschitz sabitleri $L_f$ ve $L_g$ olan $f$ ve $g$ için şu eşitsizlik geçerlidir:
$$ |f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)| \le \big( \lVert f \rVert_\infty L_g + \lVert g \rVert_\infty L_f \big) d(x, y) . $$
4. $[0, 1]$ üzerinde $\sum_{k=0}^{n} c_k e^{-kx}$ fonksiyonları, çünkü $e^{-jx} e^{-kx} = e^{-(j + k)x}$.
:::

$[-1, 1]$ üzerindeki tek polinomlar bir doğrusal alt uzay oluşturur, ama $x \cdot x = x^2$ tek değildir, bu yüzden bir cebir oluşturmazlar. Fonksiyon cebirlerinin kesişimi bir fonksiyon cebiridir. Bu yüzden her $S \subseteq C(K)$ kümesi için $S$'yi içeren en küçük bir cebir vardır. Bu cebir, $S$'nin sonlu sayıda elemanı cinsinden yazılan sabit terimsiz polinomlardan oluşur.

::: proposition prop:sw-closure-algebra (Bir cebirin kapanışı)
$A$, $C(K)$'nin bir alt cebiri ise, $A$'nın $C(K)$ içindeki kapanışı $\overline A$ da $C(K)$'nin bir alt cebiridir.
:::

::: proof
$f, g \in \overline A$ ve $c \in \mathbb{R}$ olsun ve düzgün olarak $f_n \to f$ ile $g_n \to g$ olacak biçimde $f_n, g_n \in A$ seçelim. O zaman $f_n + g_n \to f + g$ ve $c f_n \to c f$ olur, yani $\overline A$ bir doğrusal alt uzaydır. $\lVert f_n \rVert_\infty$ normları sınırlıdır; örneğin $B$ ile sınırlı olsunlar. O zaman şu eşitsizlik geçerlidir:
$$ \lVert f_n g_n - f g \rVert_\infty \le \lVert f_n \rVert_\infty \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty \le B \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty . $$
Sağ taraf $0$'a yakınsar, yani $fg$, $A$'nın $f_n g_n$ elemanlarının limitidir ve $fg \in \overline A$ olur.
:::

::: lean prop:sw-closure-algebra
:::

## İki gerekli koşul

Bir $A$ alt cebiri ne zaman $C(K)$ içinde yoğundur? $K$'nin iki $x \ne y$ noktası için her $f \in A$ fonksiyonunda $f(x) = f(y)$ olduğunu varsayın. $h(x) = h(y)$ koşulunu sağlayan $h$ fonksiyonlarının kümesi $C(K)$ içinde kapalıdır, çünkü düzgün limitler bu eşitliği korur. Bu yüzden bu küme $\overline A$'yı içerir. $h = d(\cdot, x)$ fonksiyonu süreklidir ve $h(x) = 0 \ne h(y)$ olur, yani $h$, $\overline A$ içinde değildir ve $A$ yoğun değildir. Aynı biçimde, bir $x$ noktasında her $f \in A$ için $f(x) = 0$ ise, $\overline A$ yalnızca $x$'te sıfır olan fonksiyonları içerir ve $1$ sabiti $\overline A$ içinde değildir.

::: definition def:sw-separates-points (Noktaları ayırma)
$K$ içindeki her $x \ne y$ için $f(x) \ne f(y)$ olan bir $f \in A$ varsa, $K$ üzerindeki $A$ fonksiyon kümesi **noktaları ayırır** (separates points). Her $x \in K$ için $f(x) \ne 0$ olan bir $f \in A$ varsa, $A$ kümesi $K$'nin hiçbir noktasında sıfır olmaz.
:::

::: lean def:sw-separates-points
:::

Demek ki yoğun bir alt cebir noktaları ayırır ve hiçbir noktada sıfır olmaz. @sec:sw-theorem içindeki Stone-Weierstrass teoremi bunun tersidir. Sabitleri içeren bir cebir hiçbir noktada sıfır olmaz. Birebir olan bir fonksiyonu içeren bir cebir, $[a, b]$ üzerindeki polinomların $x$ ile yaptığı gibi, noktaları ayırır.

Bir cebirin noktaları ayırıp ayırmadığı $K$'ye bağlıdır. @fig:sw-separation içindeki resim çift polinomları gösterir. $[-1, 1]$ üzerinde her biri $a$ ve $-a$ noktalarında aynı değeri alır. $[0, 1]$ üzerinde $x^2$ çift polinomu birebirdir, bu yüzden çift polinomlar orada noktaları ayırır.

::: figure fig:sw-separation {fig=n3-sw-separation width=0.85}
(a) $[-1, 1]$ üzerinde $x^2$ ve $x^4 - x^2 + \frac12$ çift polinomları, bütün çift polinomlar gibi, $-a$ ve $a$ noktalarında eşit değerler alır. Bu iki noktayı ayırmazlar. (b) $[0, 1]$ üzerinde $x^2$ çift polinomu artandır ve herhangi iki $x_1 < x_2$ noktasında farklı değerler alır.
:::

## İki noktada iki değer

İki koşul, her nokta çiftinde her değer çiftini verir.

::: lemma lem:sw-two-points (İki noktada interpolasyon)
$A$, $C(K)$'nin noktaları ayıran ve hiçbir noktada sıfır olmayan bir alt cebiri olsun. $x_1 \ne x_2$, $K$'nin iki noktası ve $c_1, c_2 \in \mathbb{R}$ olsun. O zaman $f(x_1) = c_1$ ve $f(x_2) = c_2$ olan bir $f \in A$ vardır.
:::

::: proof
$g(x_1) \ne g(x_2)$, $h(x_1) \ne 0$ ve $k(x_2) \ne 0$ olacak biçimde $g, h, k \in A$ seçelim. Şunları tanımlayalım:
$$ u = g k - g(x_1) k , \qquad v = g h - g(x_2) h . $$
Bunlar $A$ içindedir, çünkü $A$ çarpımlar ve doğrusal bileşimler altında kapalıdır. $u(x_1) = 0$, $u(x_2) = \big(g(x_2) - g(x_1)\big) k(x_2) \ne 0$, $v(x_2) = 0$ ve $v(x_1) = \big(g(x_1) - g(x_2)\big) h(x_1) \ne 0$ olur. Şu fonksiyon
$$ f = \frac{c_1}{v(x_1)} v + \frac{c_2}{u(x_2)} u $$
$A$ içindedir ve $x_1$'de $c_1$, $x_2$'de $c_2$ değerini alır.
:::

::: lean lem:sw-two-points
:::

İspat, $A$'nın sabitleri içermesini gerektirmez. $[1, 2]$ üzerinde sabit terimsiz polinomlar için, $g = h = k = x$ ile, $u = x^2 - x_1 x$ ve $v = x^2 - x_2 x$ elde edilir.

::: check chk:sw-algebras
1. $x^3$ cinsinden polinomlar $[-1, 1]$'in noktalarını ayırır mı? Sabitleri içermeyen bu cebir hiçbir noktada sıfır olmama koşulunu sağlar mı?
2. $f(0) = f(1)$ koşulunu sağlayan $f \in C[0, 1]$ fonksiyonları bir cebir oluşturur mu? Noktaları ayırırlar mı?
3. @lem:sw-two-points ispatını kullanarak $f(1) = 0$ ve $f(2) = 1$ olan, sabit terimsiz bir $f$ polinomu bulun.
:::
