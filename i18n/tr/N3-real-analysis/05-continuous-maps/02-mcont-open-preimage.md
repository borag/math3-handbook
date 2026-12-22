---
title: Açık kümeler ve süreklilik
source: content/N3-real-analysis/05-continuous-maps/02-mcont-open-preimage.md
source_hash: "3259f123"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f \colon X \to Y$ dönüşümü ve $V \subseteq Y$ kümesi için, $V$'nin ters görüntüsü şu kümedir:
$$ f^{-1}(V) = \{ x \in X : f(x) \in V \} . $$
Bu gösterim, $f$'nin tersi olmasını istemez. Ters görüntüler kümeler üzerindeki işlemlere uyar: birleşimin ters görüntüsü ters görüntülerin birleşimidir, aynısı kesişimler için de geçerlidir ve $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$ olur. Görüntüler birleşimleri korur ama kesişimleri ya da tümleyenleri korumak zorunda değildir.

::: theorem thm:mcont-open-preimage (Açık kümelerle süreklilik)
Metrik uzaylar arasındaki bir $f \colon X \to Y$ dönüşümü için aşağıdakiler denktir.

1. $f$ dönüşümü süreklidir.
2. $Y$'nin her açık kümesi $V$ için $f^{-1}(V)$ ters görüntüsü $X$'te açıktır.
3. $Y$'nin her kapalı kümesi $F$ için $f^{-1}(F)$ ters görüntüsü $X$'te kapalıdır.
:::

::: proof
*(1)'den (2) çıkar.* $V$, $Y$'de açık olsun ve $x \in f^{-1}(V)$ alalım. $f(x) \in V$ ve $V$ açık olduğundan, bir $B(f(x), \varepsilon)$ yuvarı $V$'nin içinde kalır. $x$ noktasındaki süreklilikten, bir $B(x, \delta)$ yuvarının görüntüsü $B(f(x), \varepsilon)$ içindedir, yani $B(x, \delta) \subseteq f^{-1}(V)$ olur. Demek ki $f^{-1}(V)$'nin her noktasının çevresinde, $f^{-1}(V)$ içinde kalan bir yuvar vardır ve küme açıktır.

*(2)'den (1) çıkar.* $x \in X$ ve $\varepsilon > 0$ olsun. $V = B(f(x), \varepsilon)$ yuvarı açıktır, bu yüzden $f^{-1}(V)$, $x$'i içeren açık bir kümedir. Bir $B(x, \delta)$ yuvarı bunun içinde kalır ve bu, $f(B(x, \delta)) \subseteq B(f(x), \varepsilon)$ demektir.

*(2) ile (3) denktir.* Bir küme ancak ve ancak tümleyeni açık ise kapalıdır ve $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$ olur.
:::

::: lean thm:mcont-open-preimage
:::

Teorem, bir kümenin açık ya da kapalı olduğunu görmenin hızlı bir yolunu verir: kümeyi bir ters görüntü olarak yazın. Sürekli bir $g \colon X \to \mathbb{R}$ fonksiyonu ve bir $c$ sayısı için $\{ x : g(x) < c \}$ kümesi, $(-\infty, c)$ açık aralığının ters görüntüsüdür, bu yüzden açıktır. $\{ x : g(x) \le c \}$ ve $\{ x : g(x) = c \}$ kümeleri kapalı kümelerin ters görüntüleridir, bu yüzden kapalıdır. Özellikle, sürekli bir fonksiyonun sıfır kümesi kapalıdır.

::: example ex:mcont-preimage-sets (Eşitsizliklerle verilen kümeler)
1. Birim çember $\{ (x, y) : x^2 + y^2 = 1 \}$ kümesi $\mathbb{R}^2$'de kapalıdır ve $\{ (x, y) : xy > 1 \}$ kümesi açıktır, çünkü $x^2 + y^2$ ve $xy$ süreklidir.
2. Determinantı $0$ olan $2 \times 2$ gerçek matrislerin kümesi $\mathbb{R}^4$'te kapalıdır. Tersinir matrisler açık bir küme oluşturur.
3. $d_\infty$ ile $C[0, 1]$ uzayında, $f(\tfrac12) > 0$ koşulunu sağlayan $f$'lerin kümesi, @ex:mcont-evaluation örneği gereğince açıktır. $d_1$ ile $C[0, 1]$ uzayında aynı küme açık değildir: $f(\tfrac12) > 0$ olsun, $c = f(\tfrac12) + 1$ alalım ve $g_n$, @ex:mcont-evaluation örneğindeki çadır fonksiyonlarının $t = \tfrac12$ çevresindeki biçimi olsun. O zaman $d_1(f - c g_n, f) \le c/n$ olur, bu yüzden $f$ çevresindeki her yuvar bir $f - c g_n$ içerir ve $(f - c g_n)(\tfrac12) = -1$ olur.
:::

@fig:mcont-preimage, düzlemin bir dönüşümü altındaki ters görüntüyü gösteriyor. Dönüşüm karmaşık sayılarla $f(z) = z^2$'dir ve açık $V$ kümesi $1$ çevresindeki bir disktir. Ters görüntüsü iki parçadan oluşur, çünkü $z$ ve $-z$ aynı kareye sahiptir. İki parça da açıktır.

::: figure fig:mcont-preimage {fig=n3-mcont-preimage width=0.95}
Karmaşık sayılarla yazılan, düzlemin $f(z) = z^2$ dönüşümü. Sağda, $1$ çevresinde yarıçapı $0.8$ olan açık $V$ diski. Solda, onun ters görüntüsü $f^{-1}(V)$, yani $|z^2 - 1| < 0.8$ koşulunu sağlayan $z$'lerin kümesi. İki açık parçadan oluşur: biri $1$ çevresinde, biri $-1$ çevresinde.
:::

Açık kümelerin görüntüleri açık olmak zorunda değildir ve kapalı kümelerin görüntüleri kapalı olmak zorunda değildir. $x \mapsto x^2$ fonksiyonu $(-1, 1)$ açık aralığını $[0, 1)$ üzerine gönderir ve bu küme $\mathbb{R}$'de açık değildir. $x \mapsto e^x$ fonksiyonu kapalı $\mathbb{R}$ kümesini $(0, \infty)$ üzerine gönderir ve bu küme kapalı değildir. Bu yüzden teorem yalnızca ters görüntüler hakkındadır.

## Süreklilik yalnızca açık kümelere bağlıdır

@thm:mcont-open-preimage içindeki (2) ve (3) koşulları metriklerden söz etmez, yalnızca açık ve kapalı kümelerden söz eder. Bu yüzden aynı açık kümelere sahip iki metrik aynı sürekli dönüşümleri verir.

::: corollary cor:mcont-equivalent-metrics (Denk metrikler aynı sürekli dönüşümleri verir)
$d$ ve $d'$, $X$ üzerinde denk metrikler olsun (@def:mtop-equivalent-metrics), $e$ ve $e'$ de $Y$ üzerinde denk metrikler olsun. Bir $f \colon X \to Y$ dönüşümü ancak ve ancak $d'$ ve $e'$ için sürekli ise $d$ ve $e$ için süreklidir. $X$ üzerindeki $d$ ve $d'$ metrikleri ancak ve ancak $(X, d)$ uzayından $(X, d')$ uzayına birim dönüşüm ve onun tersi, ikisi de sürekli ise denktir.
:::

::: proof
İlk iddia, açık kümeler aynı olduğu için @thm:mcont-open-preimage içindeki (2)'den çıkar. İkincisi için, $(X, d)$ uzayından $(X, d')$ uzayına birim dönüşüm ancak ve ancak her $d'$-açık küme, yani kendi ters görüntüsü, $d$-açık ise süreklidir. Ters dönüşümle birlikte, iki metriğin açık kümeleri aynı olur.
:::

Örneğin $\mathbb{R}^m$ üzerindeki $d_1$, $d_2$ ve $d_\infty$ metrikleri aynı sürekli dönüşümleri verir. $C[a, b]$ üzerinde $d_1$ ve $d_\infty$ metrikleri denk değildir. @eq:ms-l1-uniform gereğince, $(C[a, b], d_\infty)$ uzayından $(C[a, b], d_1)$ uzayına birim dönüşüm süreklidir. Tersi sürekli değildir, çünkü bir noktada değerlendirme $d_\infty$ için süreklidir, $d_1$ için değildir.

## Alt uzaylar üzerindeki dönüşümler

$A \subseteq X$ alt uzay metriğini taşısın. Sürekli bir $f \colon X \to Y$ dönüşümünün $A$'ya kısıtlaması süreklidir, çünkü $A$'nın yuvarları, $X$'in yuvarlarının $A$ ile kesişimleridir. Açık kümeler diliyle, açık bir $V$ kümesinin kısıtlama altındaki ters görüntüsü $A \cap f^{-1}(V)$'dir ve bu küme @prop:mtop-relatively-open gereğince $A$'da açıktır.

Bir $f \colon X \to Y$ dönüşümünün $A \subseteq X$ kümesi üzerinde sürekli olması, $A$'ya kısıtlamasının sürekli olması demektir. Bu, $A$'nın her noktasında sürekli olmaktan daha zayıftır. $\mathbb{Q}$ üzerinde $1$, başka yerde $0$ olan fonksiyon, orada sabit olduğu için $\mathbb{Q}$ üzerinde süreklidir ve $\mathbb{R}$'nin hiçbir noktasında sürekli değildir.

::: check chk:mcont-open-preimage
1. $\mathbb{R}^3$'te $x + y + z = 1$ ve $x, y, z \ge 0$ koşullarını sağlayan $(x, y, z)$ noktalarının kümesinin kapalı olduğunu gösterin.
2. $f^{-1}(F)$ sınırlı olmayacak biçimde sürekli bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu ile kapalı ve sınırlı bir $F$ kümesi bulun.
3. $\int_0^1 f > 0$ koşulunu sağlayan $f \in C[0, 1]$ fonksiyonlarının kümesi $d_1$ için açık mıdır? $d_\infty$ için?
:::
