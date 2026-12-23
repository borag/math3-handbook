---
title: Alıştırmalar
source: content/N1-calculus/06-intervals/exercises.md
source_hash: "7511e6bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:int-roots-intervals {level=1}
Her denklemin verilen aralıkta bir çözümü olduğunu gösterin.

1. $[0, 1]$ aralığında $x^3 + x - 1 = 0$. Çözümün içinde bulunduğu, uzunluğu $\tfrac14$ olan bir aralık bulun.
2. $[1, 2]$ aralığında $x^4 = x + 1$.
3. $[1, 2]$ aralığında $x^2 = \sqrt{x + 1}$.
:::

::: exercise exr:int-bisection-steps {level=1}
1. $[0, 1]$ üzerinde $\tau = 10^{-6}$ için @eq:int-bisection-steps kaç ikiye bölme adımı gerektirir? $\tau = 10^{-12}$ için kaç adım gerektirir?
2. $[1, 2]$ aralığında $x^2 - 3$ için @alg:bisection ile dört adımı elle uygulayın. Aralıklar hangi sayıya yaklaşır?
:::

::: exercise exr:int-fixed-check {level=1}
Her dönüşüm için @prop:fixed-point-interval uygulanabilir mi, karar verin ve bütün sabit noktaları bulun.

1. $[0, 1]$ aralığında $f(x) = x^2/2 + \tfrac14$.
2. $[0, 1]$ aralığında $f(x) = 1 - x$.
3. $[0, 1]$ aralığında $f(x) = x^2 + \tfrac12$.
4. $[0, 1]$ aralığında $f(x) = \sqrt x$.
:::

::: exercise exr:int-evt-which {level=1}
Her fonksiyonun verilen kümede bir maksimumu ve bir minimumu olup olmadığına karar verin ve varsa bulun. Biri yoksa @thm:extreme-value içindeki hangi varsayımın sağlanmadığını söyleyin.

1. $[-2, 1]$ aralığında $1 - |x|$.
2. $[0, \infty)$ aralığında $x/(1 + x^2)$. $1 + x^2 \ge 2x$ eşitsizliğini kullanın.
3. $[0, 2]$ aralığında $x - \lfloor x \rfloor$.
4. $[1, \infty)$ aralığında $1/x$.
:::

::: exercise exr:int-odd-degree-bound {level=1}
$p(x) = 2x^3 - 7x + 30$ olsun. @prop:odd-degree-root ispatındaki $M$ değerini hesaplayın ve $p(M)$ ile $p(-M)$ değerlerinin işaretlerini kontrol edin. Sonra bir kök içeren, ardışık iki tam sayı arasındaki bir aralık bulun. İspatın $x^2 + 1$ için nerede bozulduğunu açıklayın.
:::

::: exercise exr:int-onto-coincidence {level=2}
$f, g : [0, 1] \to [0, 1]$ sürekli olsun ve $g$ örten olsun: her $y \in [0, 1]$ sayısı $g$'nin bir değeridir. Bir $c \in [0, 1]$ için $f(c) = g(c)$ olduğunu ispatlayın. $g$ örten olmadığında sonucun geçersiz olabileceğini gösteren bir örnek verin.
:::

::: exercise exr:int-sqrt-uniform {level=2}
1. Bütün $x, y \ge 0$ için $|\sqrt x - \sqrt y| \le \sqrt{|x - y|}$ olduğunu ispatlayın.
2. $\delta = \varepsilon^2$ alarak $\sqrt x$ fonksiyonunun $[0, \infty)$ üzerinde düzgün sürekli olduğunu çıkarın.
3. $|\sqrt x - \sqrt y| \le K|x - y|$ eşitsizliğini bütün $x, y \in [0, 1]$ için sağlayan bir $K$ bulunmadığını ispatlayın.
:::

::: exercise exr:int-bisection-cubic {level=2 compute=true}
$[1, 2]$ aralığında $f(x) = x^3 - x - 1$ için, @sec:int-ivt içindeki `FindRoot` fonksiyonuyla ya da kendi programınızla, $\tau = 10^{-10}$ alarak ikiye bölme yöntemini çalıştırın.

1. Adım sayısını @eq:int-bisection-steps ile tahmin edin ve programla karşılaştırın.
2. Son aralığı ve orta noktasını verin ve orta noktanın hatası için ispatlanmış sınırı yazın.
3. $x < 1$ için $f(x) < 0$ olduğunu ve $f$'nin $[1, \infty)$ üzerinde kesin artan olduğunu ispatlayın. Programın tek gerçek kökü bulduğunu çıkarın.
4. Programın neden $\tau = 10^{-17}$ değerine ulaşamadığını açıklayın. 1 ile 2 arasında ardışık `float64` sayıları arasındaki uzaklık $2^{-52} \approx 2.2 \times 10^{-16}$'dır.
:::

::: exercise exr:int-uniform-sequences {level=2}
Her fonksiyonun verilen kümede düzgün sürekli olup olmadığına karar verin. Her $\varepsilon$ için bir $\delta$ verin ya da @prop:int-not-uniform içindeki gibi iki dizi verin.

1. $[-2, 2]$ aralığında $x^3$.
2. $(0, 1]$ aralığında $1/x^2$.
3. $[0, \infty)$ aralığında $x/(1 + x)$.
4. $\mathbb{R}$ üzerinde $1/(1 + x^2)$.
:::

::: exercise exr:int-images {level=2}
1. $(0, 1)$ üzerinde görüntüsü $[0, 1]$ olan bir sürekli fonksiyon ve görüntüsü $(0, 1]$ olan bir sürekli fonksiyon bulun.
2. $(0, 1)$ üzerinde görüntüsü $\mathbb{R}$ olan bir sürekli fonksiyon bulun.
3. $[0, 1]$ üzerinde hiçbir sürekli fonksiyonun görüntüsünün $(0, 1)$ ya da $\mathbb{R}$ olamayacağını açıklayın.
:::

::: exercise exr:int-uniform-pieces {level=2}
1. $f$, $[a, b]$ ve $[b, c]$ aralıklarının her birinde düzgün sürekli olsun. $f$'nin $[a, c]$ aralığında düzgün sürekli olduğunu ispatlayın.
2. $f$, $[0, \infty)$ üzerinde sürekli ve $[1, \infty)$ üzerinde düzgün sürekli olsun. $f$'nin $[0, \infty)$ üzerinde düzgün sürekli olduğunu ispatlayın.
3. Madde 2'yi kullanarak $\sqrt x$ fonksiyonunun $[0, \infty)$ üzerinde düzgün sürekli olduğunun ikinci bir ispatını verin.
:::

::: exercise exr:int-injective-path {level=3}
Bu alıştırma @prop:int-injective-monotone için ikinci bir ispat verir. $f$, bir $I$ aralığında sürekli ve birebir olsun ve $x < x'$ ile $y < y'$, $I$ içindeki noktalar olsun. $t \in [0, 1]$ için şunu tanımlayın:
$$ g(t) = f\big((1 - t)x' + t y'\big) - f\big((1 - t)x + t y\big) . $$

1. $g$'nin $[0, 1]$ üzerinde sürekli olduğunu ve hiçbir zaman 0 olmadığını ispatlayın.
2. $f(x') - f(x)$ ile $f(y') - f(y)$ farklarının aynı işarete sahip olduğunu çıkarın.
3. $f$'nin kesin monoton olduğu sonucuna varın.
:::

::: exercise exr:int-exactly-twice {level=3}
Her gerçek değeri tam iki kez alan sürekli bir $f : \mathbb{R} \to \mathbb{R}$ fonksiyonu olmadığını ispatlayın. Her değeri tam üç kez alan bir sürekli fonksiyon var mıdır?
:::

::: exercise exr:int-periodic {level=3}
$f : \mathbb{R} \to \mathbb{R}$ sürekli olsun ve bütün $x$ için $f(x + 1) = f(x)$ olsun. $f$'nin sınırlı olduğunu, $\mathbb{R}$ üzerinde bir maksimumu ve bir minimumu bulunduğunu ve $\mathbb{R}$ üzerinde düzgün sürekli olduğunu ispatlayın.
:::

::: exercise exr:int-monotone-ivp {level=3}
$f$, bir $I$ aralığında artan olsun ve $f(I)$ görüntüsü bir aralık olsun. $f$'nin $I$ üzerinde sürekli olduğunu ispatlayın. Sonra bunu kullanarak @thm:continuous-inverse içindeki ters fonksiyonun sürekli olduğunun ikinci bir ispatını verin.
:::

::: exercise exr:int-uc-extension {level=3}
$f$, sınırlı bir $(a, b)$ açık aralığında düzgün sürekli olsun.

1. $x_n \to a$ ve $x_n \in (a, b)$ olsun. $(f(x_n))$ dizisinin bir Cauchy dizisi olduğunu, dolayısıyla @thm:cauchy-criterion gereğince yakınsadığını ispatlayın.
2. Limitin bütün bu tür diziler için aynı olduğunu ispatlayın, böylece $\lim_{x \to a^+} f(x)$ limiti vardır. $f$'nin $[a, b]$ üzerinde bir sürekli fonksiyona genişletilebileceğini çıkarın.
3. $(a, b)$ üzerinde sürekli bir fonksiyonun ancak ve ancak $[a, b]$ üzerinde sürekli bir fonksiyona genişletilebiliyorsa düzgün sürekli olduğunu çıkarın. Bunu kullanarak $1/x$ fonksiyonunun $(0, 1)$ üzerinde düzgün sürekli olmadığını bir kez daha gösterin.
:::

::: exercise exr:int-universal-chord {level=4 source=levy1934}
$f$, $[0, 1]$ üzerinde sürekli olsun ve $f(0) = f(1)$ olsun.

1. Her $n \ge 1$ için $f(x + \tfrac1n) = f(x)$ olacak şekilde bir $x \in [0, 1 - \tfrac1n]$ bulunduğunu ispatlayın.
2. $0 < h < 1$ olsun ve $h$, $1/n$ biçiminde olmasın. Bölüm 16'daki $\sin$ ile $f(x) = \sin^2(\pi x/h) - x \sin^2(\pi/h)$ alın. $f(0) = f(1) = 0$ olduğunu ama bütün $x \in [0, 1 - h]$ için $f(x + h) \ne f(x)$ olduğunu ispatlayın.
:::

## Konuşalım

- Bir yürüyüşçü sabah 6'dan akşam 6'ya kadar bir dağ yolunda yukarı çıkıyor. Ertesi gün aynı saatlerde, başka bir hızla aynı yoldan iniyor. Yol üzerinde, iki günde de aynı saatte geçtiği bir nokta olup olmadığını bir arkadaşınızla tartışın ve @thm:intermediate-value için kullanılacak fonksiyonu bulun.
- $D$ üzerinde süreklilik ile $D$ üzerinde düzgün süreklilik aynı sözcükleri başka bir sırayla kullanır. İki tanımı niceleyicilerle yazın ve her birinde hangi seçimin hangi değişkene bağlı olabileceğini tartışın.
- @fig:int-bisection ile, ikiye bölme yönteminin işaret değişiminden başladığında neden her zaman bir kök bulduğunu ve altı doğru ondalık basamak için kaç adım gerektiğini bir arkadaşınıza açıklayın.
- Küçük bir proje: $[2, 3]$ aralığında $x^3 - 2x - 5$ için ikiye bölme yöntemini çalıştıran bir program yazın. Bu, Newton'un Bölüm 13'teki yöntemi için kendi verdiği örneğin denklemidir. $\tau = 10^{-3}, 10^{-6}, 10^{-9}, 10^{-12}$ için adım sayısını yazdırın ve sonuçları @eq:int-bisection-steps ile karşılaştırın. Sonra $(x - 1)^2$ gibi, işaret değiştirmeden eksene değen bir fonksiyon deneyin ve neyin bozulduğunu anlatın.
