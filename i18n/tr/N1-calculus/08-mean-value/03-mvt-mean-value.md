---
title: Ortalama değer teoremi
source: content/N1-calculus/08-mean-value/03-mvt-mean-value.md
source_hash: "11094fd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rolle teoreminin resmini, iki uç nokta farklı yüksekliklerde olacak biçimde eğin. Yatay teğet, kirişe paralel bir teğete dönüşür. Bu, ortalama değer teoremidir ve ispat eğmeyi geri alır.

::: theorem thm:mean-value (Ortalama değer teoremi)
$f$, $[a, b]$ üzerinde sürekli ve $(a, b)$ üzerinde türevlenebilir olsun, $a < b$ olsun. O zaman öyle bir $c \in (a, b)$ vardır ki
$$ f'(c) = \frac{f(b) - f(a)}{b - a} . $$ {#eq:mvt-mean-value}
:::

::: proof
$m = \big(f(b) - f(a)\big)/(b - a)$ kirişin eğimi olsun ve $\ell(x) = f(a) + m(x - a)$ de $(a, f(a))$ ile $(b, f(b))$ noktalarından geçen doğru olsun. $g = f - \ell$ fonksiyonu $[a, b]$ üzerinde sürekli, $(a, b)$ üzerinde türevlenebilirdir ve $g'(x) = f'(x) - m$ olur. Ayrıca $g(a) = 0$ ve $g(b) = f(b) - f(a) - m(b - a) = 0$ olur. @thm:rolle gereğince $g'(c) = 0$ olan bir $c \in (a, b)$ vardır, yani $f'(c) = m$.
:::

::: lean thm:mean-value
:::

@thm:mean-value için kullanılan ad **ortalama değer teoremi**dir (mean value theorem). Hareket diliyle söyleyelim: $f(t)$, bir arabanın $t$ anındaki konumu olsun. O zaman @eq:mvt-mean-value eşitliğinin sağ tarafı $[a, b]$ üzerindeki ortalama hızdır ve $f'(c)$ arabanın $c$ anındaki hızıdır. Teorem, girişteki soruda aranan anı verir: hızın ortalamaya eşit olduğu anı. @eq:mvt-mean-value eşitliğinin iki biçimi daha işe yarar. Birincisi şudur:
$$ f(b) - f(a) = f'(c)\,(b - a) . $$
İkincisi $b = a + h$ alır ve $0 < \theta < 1$ olmak üzere $c = a + \theta h$ yazar:
$$ f(a + h) = f(a) + f'(a + \theta h)\, h . $$
Bunu @prop:linear-approximation içindeki doğrusal yaklaşımla karşılaştırın. Orada eğim $f'(a)$'dır ve bir hata terimi eklenir. Burada hata terimi yoktur ama eğim, $a$ ile $a + h$ arasında bilinmeyen bir noktada alınır. Bu biçim $h < 0$ için de geçerlidir, çünkü teorem $[a + h, a]$ aralığına uygulanır.

::: example ex:mvt-root-101 (Bir kökün tahmini)
$[100, 101]$ üzerinde $f(x) = \sqrt x$ olsun. Ortalama değer teoremi, şu eşitliği sağlayan bir $c \in (100, 101)$ verir:
$$ \sqrt{101} - 10 = \frac{1}{2\sqrt c} . $$
$10 < \sqrt c < \sqrt{101} < 11$ olduğundan sağ taraf $\tfrac1{22}$ ile $\tfrac1{20}$ arasındadır. Böylece $10.045 < \sqrt{101} < 10.05$ olur. Gerçekte $\sqrt{101} = 10.0498\ldots$ olur. Teorem yalnızca bir tahmin değil, bir sınır verir, çünkü $c$'nin içinde bulunduğu aralığı biliriz.
:::

Cauchy, teoremin iki fonksiyonlu bir biçimini ispatladı. Bir nokta düzlemde hareket etsin ve $t$ anındaki konumu $\big(g(t), f(t)\big)$ olsun. Başlangıçtan sona giden kirişin yönü $\big(g(b) - g(a), f(b) - f(a)\big)$'dir ve $t$ anındaki hız vektörü $\big(g'(t), f'(t)\big)$'dir. Teorem, belli bir anda hız vektörünün kirişe paralel olduğunu söyler. Bunu @fig:mvt-cauchy-mvt içinde görebilirsiniz.

::: theorem thm:cauchy-mean-value (Cauchy ortalama değer teoremi)
$f$ ve $g$, $[a, b]$ üzerinde sürekli ve $(a, b)$ üzerinde türevlenebilir olsun, $a < b$ olsun. O zaman öyle bir $c \in (a, b)$ vardır ki
$$ \big(f(b) - f(a)\big)\, g'(c) = \big(g(b) - g(a)\big)\, f'(c) . $$
Ayrıca her $x \in (a, b)$ için $g'(x) \ne 0$ ise $g(b) \ne g(a)$ olur ve
$$ \frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(c)}{g'(c)} . $$ {#eq:mvt-cauchy}
:::

::: proof
$h(x) = \big(f(b) - f(a)\big) g(x) - \big(g(b) - g(a)\big) f(x)$ olsun. Bu fonksiyon $[a, b]$ üzerinde sürekli, $(a, b)$ üzerinde türevlenebilirdir. Çarpımları açarak şunu buluruz:
$$ h(a) = f(b) g(a) - f(a) g(b) = h(b) . $$
@thm:rolle gereğince $h'(c) = 0$ olan bir $c \in (a, b)$ vardır. Bu, ilk iddiadır. $(a, b)$ üzerinde $g' \ne 0$ ise $g(b) \ne g(a)$ olur, çünkü aksi hâlde @thm:rolle, $g$ fonksiyonuna uygulanınca $g'$ türevinin bir kökünü verirdi. Böylece $g'(c)$'ye ve $g(b) - g(a)$'ya bölebiliriz ve @eq:mvt-cauchy eşitliğini elde ederiz.
:::

::: lean thm:cauchy-mean-value
:::

::: figure fig:mvt-cauchy-mvt {fig=n1-cauchy-mvt width=0.75}
$0 \le t \le 2.5$ için $(0, 0)$ noktasından $(1.25, 2.5)$ noktasına giden $t \mapsto \big(g(t), f(t)\big) = (3t - t^2, t)$ eğrisi ve kirişi. $t = 1.25$ anında $\big(g'(t), f'(t)\big) = (0.5, 1)$ hız vektörü kirişe paraleldir ve oradaki teğet doğru renkli çizilmiştir. Eğri $t = 1.5$ anında geri döner, bu yüzden $g$'nin bir fonksiyonunun grafiği değildir.
:::

$g(x) = x$ için teorem, ortalama değer teoremidir. Teoremi, ortalama değer teoremini $f$'ye ve $g$'ye ayrı ayrı uygulayarak ispatlayamayız: bu, genelde farklı olan iki nokta $c_1$ ve $c_2$ verir ve @exr:mvt-cauchy-practice bir örnek gösterir. Cauchy'nin biçimi, @sec:mvt-lhopital kısmındaki L'Hôpital kuralının aracıdır.

::: check chk:mvt-mean-value
1. $[0, 3]$ üzerinde $x^3$ fonksiyonu için ortalama değer teoreminin verdiği bütün $c$ noktalarını bulun.
2. Ortalama değer teoremini kullanarak $x > 0$ için $\sqrt{1 + x} < 1 + \tfrac x2$ olduğunu ispatlayın.
3. Bir araba 70 dakikada 100 kilometre gidiyor. Belli bir anda hızının saatte 85 kilometrenin üstünde olduğunu ispatlayın.
:::
