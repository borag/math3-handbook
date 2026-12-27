---
title: "Yoğunluklar"
source: content/N16-ergodic-theory/01-measure-preserving/05-mps-density.md
source_hash: "7ba850c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir aralığın dönüşümlerinin çoğu Lebesgue ölçüsünü korumaz. $4x(1 - x)$ lojistik dönüşümü $0$'ın ve $1$'in yakınına, ortaya gönderdiğinden daha çok nokta gönderir. Dönüşümün $\rho \, dm$ ölçüsünü koruduğu bir $\rho$ yoğunluğu bulabilir miyiz? Kütleyi izleyin: bir adım sonra $y$'nin yakınındaki kütle, $y$'nin ters görüntülerinden gelir.

$I \subseteq \mathbb{R}$, sınırlı ya da sınırsız, açık bir aralık olsun. Bu kısımda $T : I \to I$, parça parça monoton ve pürüzsüz olan ölçülebilir bir dönüşümdür. Bu şu demektir: $I$'yı sıfır ölçülü bir küme farkıyla dolduran, sayılabilir çoklukta ayrık $I_1, I_2, \dots$ açık aralıkları vardır ve her $I_j$ üzerinde $T$ dönüşümü $C^1$ sınıfındandır ve $T' \ne 0$'dır. $T$'nin sıfır ölçülü küme üzerindeki değerlerinin hiçbir rolü yoktur. Bir formül orada $I$'nın dışında bir değer verirse onu $I$'nın herhangi bir noktasıyla değiştiririz.

::: definition def:mps-transfer (Aktarma operatörü)
$T$'nin **aktarma operatörü** (transfer operator) $\mathcal{L}$, ölçülebilir bir $g : I \to [0, \infty]$ fonksiyonunu ya da integrallenebilir bir $g$ fonksiyonunu şuna gönderir:
$$ \mathcal{L} g(y) = \sum_{Tx = y} \frac{g(x)}{\lvert T'(x) \rvert} , $$ {#eq:mps-transfer}
burada $x$, $y$'nin $\bigcup_j I_j$ içindeki ters görüntülerini dolaşır.
:::

N6, Lebesgue ölçülebilir kümelerin σ-cebiri için $\mathcal{L}$ yazar. N16'da bu, her zaman aktarma operatörüdür.

Dönüşüm $x$'teki kısa bir aralığı $\lvert T'(x) \rvert$ katına uzatır, dolayısıyla aralığın yoğunluğu bu sayıya bölünür.

::: proposition prop:mps-transfer (Aktarma operatörü ve değişmez yoğunluklar)
$f, g, \rho$, $I$ üzerinde, değerleri $[0, \infty)$'da olan ölçülebilir fonksiyonlar olsun.

1. $\int (f \circ T) \, g \, dm = \int f \, \mathcal{L} g \, dm$'dir. Demek ki $\mathcal{L} g$, $g \, dm$ ölçüsünün $T$ altındaki görüntüsünün yoğunluğudur. İşareti herhangi olan integrallenebilir bir $g$ için $\lVert \mathcal{L} g \rVert_1 \le \lVert g \rVert_1$'dir.
2. $T$ dönüşümü, ancak ve ancak hemen her yerde $\mathcal{L} \rho = \rho$ ise $\rho \, dm$ ölçüsünü korur.
:::

::: proof
1. $T : I_j \to T(I_j)$ dönüşümü, açık aralıklar arasında bir $C^1$ difeomorfizmasıdır. $y = Tx$ ile @thm:cvar-change-of-variables gereğince
$$ \int_{I_j} f(Tx) \, g(x) \, dx = \int_{T(I_j)} f(y) \, \frac{g(x_j(y))}{\lvert T'(x_j(y)) \rvert} \, dy , $$
burada $x_j(y)$, $y$'nin $I_j$ içindeki ters görüntüsüdür. Bu eşitlikleri toplayın. Bütün terimler $\ge 0$'dır, dolayısıyla @thm:mct-monotone gereğince sağdaki toplam ile integral yer değiştirir. Formül budur. $f = 1_E$ ile bu, $\int_{T^{-1}E} g \, dm = \int_E \mathcal{L} g \, dm$ olduğunu söyler. $g$ integrallenebilirse $\int \mathcal{L} \lvert g \rvert \, dm = \int \lvert g \rvert \, dm$ sonludur. Demek ki @eq:mps-transfer içindeki toplam hemen hemen her $y$ için mutlak yakınsar ve $\lvert \mathcal{L} g \rvert \le \mathcal{L} \lvert g \rvert$'dir.
2. Madde 1 gereğince $T$, ancak ve ancak her $E \subseteq I$ Borel kümesi için $\int_E \mathcal{L} \rho \, dm = \int_E \rho \, dm$ ise $\rho \, dm$'yi korur. Hemen her yerde $\mathcal{L} \rho = \rho$ ise bu geçerlidir. Tersine, bu her $E$ için geçerli olsun ve $E = \{ y : \mathcal{L}\rho(y) > \rho(y), \ \rho(y) \le n, \ \lvert y \rvert \le n \}$ alın. Sağ taraf sonludur, dolayısıyla $\int_E (\mathcal{L} \rho - \rho) \, dm = 0$'dır ve $E$ sıfır ölçülü bir kümedir. $>$ yerine $<$ konunca da aynısı geçerlidir. $n$ büyüsün.
:::

Madde 2'de $\rho \, dm$ ölçüsü sonsuz olabilir. $\int \rho \, dm = 1$ ise bir sistem elde ederiz.

::: example ex:mps-logistic (İki yolla lojistik dönüşüm)
$(0, 1)$ üzerinde $Tx = 4x(1 - x)$ ve $0 < y < 1$ olsun. $y$'nin ters görüntüleri $x = \frac12 (1 \pm \sqrt{1 - y})$'dir ve ikisinde de $\lvert T'(x) \rvert = 4 \lvert 1 - 2x \rvert = 4 \sqrt{1 - y}$ ve $x(1 - x) = \frac{y}{4}$'tür. $\rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}}$ olsun. O zaman iki ters görüntüde de $\rho(x) = \frac{2}{\pi \sqrt{y}}$'dir. Demek ki $\mathcal{L}\rho(y) = 2 \cdot \frac{2}{\pi \sqrt y} \cdot \frac{1}{4 \sqrt{1 - y}} = \rho(y)$'dir.

İkinci yol formülü açıklar. $x \mapsto 1 - \lvert 1 - 2x \rvert$ [[tent-map|çadır dönüşümü]] $m$'yi korur, çünkü her aralığın ters görüntüsü, uzunlukları onunkinin yarısı olan iki aralıktan oluşur. @prop:orb-tent-logistic gereğince $\psi(x) = \sin^2(\pi x / 2)$ fonksiyonu $\psi \circ \text{çadır} = T \circ \psi$ eşitliğini sağlar. Demek ki $T$, $\psi_* m$'yi korur. $\psi_* m$'nin yoğunluğu, $\psi^{-1}(t) = \frac{2}{\pi} \arcsin \sqrt t$'nin türevidir ve bu $\rho(t)$'dir. @prop:erg-logistic-density önermesine de bakın.
:::

::: example ex:mps-gauss (Gauss dönüşümü)
$(0, 1)$ üzerinde $Gx = \frac1x - \lfloor \frac1x \rfloor$ olsun; $Gx = 0$ değerinin yerine başka herhangi bir değer konsun. $(\frac{1}{n+1}, \frac1n)$ üzerindeki kol, $n = 1, 2, \dots$ için $y$'nin $x = \frac{1}{n + y}$ ters görüntüsünü verir ve $\lvert G'(x) \rvert = x^{-2} = (n + y)^2$'dir. $\rho(x) = \frac{1}{\log 2} \cdot \frac{1}{1 + x}$ alın. O zaman
$$ \mathcal{L} \rho(y) = \frac{1}{\log 2} \sum_{n \ge 1} \frac{1}{(n + y)^2} \cdot \frac{n + y}{n + y + 1} = \frac{1}{\log 2} \sum_{n \ge 1} \left( \frac{1}{n + y} - \frac{1}{n + y + 1} \right) = \frac{1}{\log 2} \cdot \frac{1}{1 + y} . $$
Demek ki $\rho$ değişmezdir ve $\int_0^1 \rho \, dm = 1$'dir. Bölüm 6 bu yoğunluğu, sürekli kesirlerin basamaklarını saymak için kullanır.
:::

::: example ex:mps-golden (Altın dönüşüm)
$\varphi = \frac{1 + \sqrt 5}{2}$ olsun, dolayısıyla $\varphi^2 = \varphi + 1$ ve $\frac{1}{\varphi} = \varphi - 1$'dir. $Tx = \varphi x \bmod 1$ dönüşümü $(0, \frac1\varphi)$'yi $(0, 1)$ üzerine, $(\frac1\varphi, 1)$'i $(0, \frac1\varphi)$ üzerine götürür. Birinci aralıkta değeri $a$, ikincide $b$ olan bir yoğunluk arıyoruz. Bir $y < \frac1\varphi$ noktasının her aralıkta bir ters görüntüsü vardır; bir $y > \frac1\varphi$ noktasının ise birinci aralıkta tek bir ters görüntüsü vardır. Demek ki $\mathcal{L}\rho = \rho$, $\frac{a + b}{\varphi} = a$ ve $\frac{a}{\varphi} = b$ olduğunu söyler. İki denklem de $a = \varphi b$ der. Toplam kütle $\frac{a}{\varphi} + b \left( 1 - \frac1\varphi \right) = b \left( 1 + \frac{1}{\varphi^2} \right)$, $1$'dir. Bu şunu verir:
$$ a = \frac{5 + 3 \sqrt 5}{10} = 1.1708\ldots , \qquad b = \frac{5 + \sqrt 5}{10} = 0.7236\ldots . $$ {#eq:mps-golden}
Birinci aralığın ölçüsü $\frac{a}{\varphi} = b = 0.7236\ldots$'dır. Uzunluğu ise yalnızca $\frac1\varphi = 0.6180\ldots$'dır.
:::

@fig:mps-densities, bir yörüngenin histogramının değişmez yoğunluğu izlediğini gösterir. Ergodik bir sistem için Bölüm 3 bunu hemen hemen her yörünge için ispatlar. Bunu lojistik dönüşüme uygular; Bölüm 6 ise Gauss dönüşümünün ergodik olduğunu gösterir. Altın dönüşüm, Rényi'nin burada ispatlamadığımız bir teoremi gereğince ergodiktir [@renyi1957]. Doğru üzerindeki $Tx = x - \frac1x$ Boole dönüşümü $m$ Lebesgue ölçüsünü korur, çünkü $\mathcal{L} 1 = 1$'dir (@exr:mps-boole).

::: figure fig:mps-densities {fig=n16-mps-densities width=1.0}
Üç değişmez yoğunluk (eğriler) ve her dönüşüm için $2 \cdot 10^5$ noktalı tek bir yörüngenin histogramı. Solda: lojistik dönüşüm. Ortada: Gauss dönüşümü. Sağda: altın dönüşüm.
:::

::: check chk:mps-density
1. İkiye katlama dönüşümü için ve $(0, 1)$ üzerindeki $x \mapsto x^2$ için $\mathcal{L}1$'i bulun.
2. $\mathcal{L}\big( (f \circ T) \, g \big) = f \, \mathcal{L}g$ olduğunu gösterin.
3. $\mathcal{L}\rho = \rho$ denkleminin her dönüşüm için $\rho = 0$ çözümü vardır. Bu ne söyler?
:::
