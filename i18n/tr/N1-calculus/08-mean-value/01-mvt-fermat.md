---
title: Yerel ekstremumlar ve Fermat kuralı
source: content/N1-calculus/08-mean-value/01-mvt-fermat.md
source_hash: "d70a541c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarı 12 santimetre olan kare biçimli bir kartonun her köşesinden kenarı $x$ olan bir kare kesin ve dört kanadı yukarı katlayın. Üstü açık kutunun hacmi $0 \le x \le 6$ için $V(x) = x(12 - 2x)^2$ olur. Uç değer teoremine (@thm:extreme-value) göre sürekli $V$ fonksiyonunun $[0, 6]$ aralığında bir en büyük değeri vardır. Bu kısım türevin bu değeri nasıl bulduğunu gösterir: pürüzsüz bir tepenin zirvesinde teğet doğru yataydır.

::: definition def:local-maximum (Yerel maksimum)
$f : D \to \mathbb{R}$ ve $c \in D$ olsun. $|x - c| < \delta$ koşulunu sağlayan her $x \in D$ için $f(x) \le f(c)$ olacak şekilde bir $\delta > 0$ varsa $f$ fonksiyonunun $c$ noktasında bir **yerel maksimum** (local maximum) vardır.
:::

::: lean def:local-maximum
:::

::: definition def:local-minimum (Yerel minimum)
$f : D \to \mathbb{R}$ ve $c \in D$ olsun. $|x - c| < \delta$ koşulunu sağlayan her $x \in D$ için $f(x) \ge f(c)$ olacak şekilde bir $\delta > 0$ varsa $f$ fonksiyonunun $c$ noktasında bir **yerel minimum** (local minimum) vardır.
:::

::: lean def:local-minimum
:::

Yerel ekstremum, bir yerel maksimum ya da bir yerel minimumdur. @def:int-extremum anlamındaki bir maksimum, herhangi bir $\delta$ için yerel maksimumdur. Ona global maksimum da deriz. Yerel bir maksimum global olmak zorunda değildir, @fig:mvt-fermat-rule bunu gösterir.

::: figure fig:mvt-fermat-rule {fig=n1-fermat-rule width=0.8}
$f(x) = x^3 - \tfrac92 x^2 + 6x$ fonksiyonunun $[0, 3]$ aralığındaki grafiği. 1 noktasında yerel maksimumu, 2 noktasında yerel minimumu vardır. Renkli çizilen teğet doğrular bu noktalarda yataydır. Global minimum 0 uç noktasında, global maksimum 3 uç noktasındadır. Bu uç noktalarda teğet doğrular yatay değildir.
:::

::: theorem thm:fermat-extremum (Fermat kuralı)
$f$, $c$ noktasını içeren bir açık aralıkta tanımlı olsun. $f$ fonksiyonunun $c$ noktasında bir yerel ekstremumu varsa ve $f$ fonksiyonu $c$ noktasında türevlenebilir ise $f'(c) = 0$ olur.
:::

::: proof
$f$ fonksiyonunun $c$ noktasında bir yerel maksimumu olsun ve @def:local-maximum içindeki sayı $\delta$ olsun. $\delta$ sayısını, $(c - \delta, c + \delta)$ aralığı açık aralığın içinde kalacak kadar küçük alabiliriz. $0 < h < \delta$ için $f(c + h) - f(c) \le 0$ ve $h > 0$ olduğundan
$$ \frac{f(c + h) - f(c)}{h} \le 0 . $$
$h \to 0^+$ iken fark bölümü $f'(c)$ değerine yakınsar ve limitler zayıf eşitsizlikleri korur, dolayısıyla $f'(c) \le 0$ olur. $-\delta < h < 0$ için pay yine $\le 0$ ama $h < 0$ olduğundan fark bölümü $\ge 0$ olur. $h \to 0^-$ iken bu, $f'(c) \ge 0$ verir. İkisi birlikte $f'(c) = 0$ demektir. $f$ fonksiyonunun yerel minimumunda ise $-f$ fonksiyonunun yerel maksimumu vardır, dolayısıyla $-f'(c) = 0$ olur.
:::

::: lean thm:fermat-extremum
:::

İspat $c$ noktasının iki yanındaki noktaları kullanır. $c$ noktasının bir iç nokta olması gerekmesinin nedeni budur. @fig:mvt-fermat-rule içinde 3 uç noktası bir maksimumdur ve $f'(3) = 6$ olur. $f'(c) = 0$ olan bir $c$ noktasına $f$ fonksiyonunun **kritik nokta**sı (critical point) denir. Fermat kuralına göre, açık bir aralıkta türevlenebilir bir fonksiyonun yerel ekstremumları kritik noktaları arasındadır. Bu, $[a, b]$ aralığında sürekli ve $(a, b)$ aralığında türevlenebilir bir $f$ fonksiyonu için bir yöntem verir. Maksimum ve minimum @thm:extreme-value ile vardır. Her biri bir uç noktadadır ya da bir iç noktadadır. İç noktada bir yerel ekstremum olduğundan orada $f' = 0$ olur. Bu yüzden $f$ değerini $a$ noktasında, $b$ noktasında ve $(a, b)$ içindeki kritik noktalarda hesaplar ve değerleri karşılaştırırız.

::: example ex:mvt-box (En büyük kutu)
Yukarıdaki kutu için $V(x) = 4x^3 - 48x^2 + 144x$ ve
$$ V'(x) = 12x^2 - 96x + 144 = 12(x - 2)(x - 6) . $$
$(0, 6)$ içindeki tek kritik nokta 2'dir. Değerler $V(0) = 0$, $V(6) = 0$ ve $V(2) = 2 \cdot 8^2 = 128$ olur. Demek ki en büyük kutunun hacmi $x = 2$ için 128 santimetreküptür.
:::

::: example ex:mvt-closed-interval (Kapalı aralıkta ekstremum değerler)
$[0, 3]$ üzerinde $f(x) = x^3 - \tfrac92 x^2 + 6x$ olsun. Bu, @fig:mvt-fermat-rule içindeki fonksiyondur. O zaman $f'(x) = 3x^2 - 9x + 6 = 3(x - 1)(x - 2)$ olur ve kritik noktalar 1 ile 2'dir. Değerler $f(0) = 0$, $f(1) = 2.5$, $f(2) = 2$ ve $f(3) = 4.5$ olur. En büyük değer 4.5, en küçük değer 0'dır ve ikisi de uç noktalardadır. Kritik noktalar bir yerel maksimum ve bir yerel minimum verir, çünkü $f$ fonksiyonu $[0, 1]$ üzerinde artar, $[1, 2]$ üzerinde azalır ve $[2, 3]$ üzerinde artar. @sec:mvt-consequences bunu $f'$ türevinin işaretinden ispatlar.
:::

::: pitfall pit:mvt-critical-point
Bir kritik nokta yerel ekstremum olmak zorunda değildir ve bir yerel ekstremum kritik nokta olmak zorunda değildir. $x^3$ fonksiyonu için $f'(0) = 0$ olur ama $x < 0$ için $x^3 < 0$, $x > 0$ için $x^3 > 0$ olduğundan 0 ne yerel maksimum ne de yerel minimumdur. $|x|$ fonksiyonunun 0 noktasında bir minimumu vardır ama orada türevi yoktur. Bir aralığın uç noktasındaki bir ekstremumda ise eğim herhangi bir değer olabilir. Uç noktaları ve $f'$ türevinin bulunmadığı noktaları her zaman kontrol edin.
:::

::: check chk:mvt-fermat
1. $x^3 - 3x$ fonksiyonunun $[0, 2]$ aralığındaki en büyük ve en küçük değerini bulun.
2. $x^4 - 2x^2$ fonksiyonunun $\mathbb{R}$ üzerindeki yerel ekstremumlarını bulun. İpucu: $x^4 - 2x^2 + 1 = (x^2 - 1)^2$.
3. $[0, 1]$ aralığında $f(x) = x$ fonksiyonunun 1 noktasında bir maksimumu vardır ama $f'(1) = 1$ olur. Bu neden Fermat kuralıyla çelişmez?
:::
