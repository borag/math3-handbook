---
title: Görüntüler, birleşimler ve kapanışlar
source: content/N3-real-analysis/06-connectedness/03-mcon-images.md
source_hash: "756beda1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aralıklar, bağlantılı kümelerin ilk örnekleridir. Bu kısımda onlardan daha fazlasını üretiriz. Bunun için üç araç kullanırız: sürekli dönüşümlerin görüntüleri, ortak noktaları olan birleşimler ve kapanışlar. Her ispat, $\{ 0, 1 \}$ kümesine giden dönüşümlerle @prop:mcon-two-values testini kullanır.

## Sürekli görüntüler

::: theorem thm:mcon-image (Bağlantılı kümelerin sürekli görüntüleri)
$f \colon X \to Y$ sürekli olsun ve $A \subseteq X$ bağlantılı bir küme olsun. O zaman $f(A)$ bağlantılı bir kümedir.
:::

::: proof
$g \colon f(A) \to \{ 0, 1 \}$ sürekli bir dönüşüm olsun. $A$ alt uzayından $\{ 0, 1 \}$ kümesine giden $g \circ f$ dönüşümü süreklidir. $A$ bağlantılı olduğu için bu dönüşüm sabittir. $f(A)$ kümesinin her noktası, bir $a \in A$ için $f(a)$ biçimindedir. Bu yüzden $g$, $f(A)$ üzerinde sabittir. Böylece $f(A)$, @prop:mcon-two-values testinden geçer.
:::

::: lean thm:mcon-image
:::

Bir homeomorfizma ve tersi, bağlantılı kümeleri bağlantılı kümelere götürür. Dolayısıyla bağlantılılık, @def:mcont-topological-property anlamında bir topolojik özelliktir. Gerçek değerli bir fonksiyon için bu teorem, @thm:mcon-intervals ile birlikte, bir aralığın görüntüsünün bir aralık olduğunu söyleyen N1 sonucunu verir (@cor:int-image-interval).

::: example ex:mcon-images (Görüntü olarak bağlantılı kümeler)
1. $S = \{ (\cos t, \sin t) : t \in [0, 2\pi] \}$ çemberi, $[0, 2\pi]$ aralığının sürekli bir dönüşümle görüntüsüdür. Bu yüzden bağlantılı bir kümedir.
2. $f$, bir $I$ aralığında sürekli olsun. $\{ (x, f(x)) : x \in I \}$ grafiği, $I$ aralığının $x \mapsto (x, f(x))$ sürekli dönüşümüyle görüntüsüdür. Bu yüzden bağlantılı bir kümedir.
3. $\mathbb{R}^n$ içindeki iki nokta arasındaki $[x, y] = \{ x + t (y - x) : t \in [0, 1] \}$ doğru parçası, $[0, 1]$ aralığının görüntüsüdür. Bu yüzden bağlantılı bir kümedir.
:::

::: example ex:mcon-opposite-points (Çemberin karşıt noktaları)
$f$, $S$ çemberi üzerinde sürekli bir gerçek fonksiyon olsun. Örneğin ekvator boyunca ölçülen sıcaklık olabilir. $f$'nin aynı değeri aldığı, birbirine karşıt iki nokta bulunduğunu gösterelim. $p \in S$ için $g(p) = f(p) - f(-p)$ olsun. O zaman $g$ süreklidir ve $g(-p) = -g(p)$ olur. Bu yüzden $g$, $\ge 0$ olan bir değer ve $\le 0$ olan bir değer alır. $0$ da bu ikisinin arasındadır. @cor:mcon-ivt gereğince $g(p) = 0$ olan bir $p$ vardır. Bu, $f(p) = f(-p)$ demektir.
:::

## Birleşimler

Bağlantılı iki kümenin birleşimi parçalara ayrılabilir. $[0, 1] \cup [2, 3]$ bunu gösterir. İki küme, @fig:mcon-union-common-point içindeki gibi bir noktayı paylaşıyorsa birleşim tek parça kalır.

::: proposition prop:mcon-unions (Bağlantılı kümelerin birleşimleri)
1. $(A_i)_{i \in I}$, ortak bir $p$ noktası olan bağlantılı kümeler olsun. O zaman $\bigcup_{i} A_i$ bağlantılı bir kümedir.
2. $A_0$ bağlantılı olsun ve bağlantılı $A_i$ kümelerinin her biri $A_0$ ile kesişsin. O zaman $A_0 \cup \bigcup_{i} A_i$ bağlantılı bir kümedir.
:::

::: proof
*Madde 1.* $g$, $B = \bigcup_i A_i$ kümesinden $\{ 0, 1 \}$ kümesine giden sürekli bir dönüşüm olsun. Bağlantılı olan her $A_i$ kümesi üzerinde $g$ sabittir ve değeri orada $g(p)$'dir. $B$'nin her noktası bir $A_i$ içinde yer alır. Bu yüzden $g$ sabittir ve @prop:mcon-two-values uygulanır.

*Madde 2.* $A_0$ boşsa hiçbir $A_i$ kümesi yoktur ve ispatlanacak bir şey kalmaz. Değilse $p \in A_0$ alın. Her $i$ için $q_i \in A_0 \cap A_i$ olan bir nokta seçin. Madde 1, ortak nokta olarak $q_i$ ile $A_0 \cup A_i$ kümesinin bağlantılı olduğunu gösterir. Bu kümelerin hepsi $p$ noktasını içerir ve madde 1 onlara yeniden uygulanır.
:::

::: lean prop:mcon-unions
:::

::: figure fig:mcon-union-common-point {fig=n3-mcon-union-common-point width=0.6}
Her biri bağlantılı olan bir $A_1$ doğru parçası, bir $A_2$ çemberi ve bir $A_3$ dalgalı eğrisi, ortak bir $p$ noktasından geçiyor. Birleşimleri bağlantılı bir kümedir.
:::

Birinci madde, $\mathbb{R}^n$ içinde en çok kullandığımız bağlantılı uzayları verir. $0$ noktasından geçen her $\{ t v : t \in \mathbb{R} \}$ doğrusu $\mathbb{R}$'nin görüntüsüdür. Bu yüzden bağlantılı bir kümedir ve hepsi $0$ noktasını içerir. Böylece $\mathbb{R}^n$ bağlantılı bir uzaydır. Aynı biçimde, $\mathbb{R}^n$ içinde merkezi $c$ olan açık ya da kapalı bir yuvar, $c$ noktasından yuvarın noktalarına giden doğru parçalarının birleşimidir. Böyle her doğru parçası yuvarın içinde kalır, çünkü $c + t (x - c)$ noktasının $c$ noktasına uzaklığı $t \lVert x - c \rVert \le \lVert x - c \rVert$ olur. Bu yüzden $\mathbb{R}^n$ içindeki her yuvar bağlantılı bir kümedir.

## Kapanışlar

::: proposition prop:mcon-closure (Bağlantılı bir küme ile kapanışı arasındaki kümeler)
$A$ bağlantılı bir küme olsun ve $A \subseteq B \subseteq \overline{A}$ olsun. O zaman $B$ bağlantılı bir kümedir. Özel olarak $\overline{A}$ bağlantılı bir kümedir.
:::

::: proof
$g \colon B \to \{ 0, 1 \}$ sürekli bir dönüşüm olsun. $A$ boşsa $B$ de boştur. Değilse $g$, $A$ üzerinde sabittir ve değeri bir $v$ olur. Her $b \in B$ noktası $\overline{A}$ içindedir. Bu yüzden @thm:mtop-closure-limits gereğince $a_n \to b$ olan bir $(a_n)$ dizisi $A$ içinde vardır. $g$ sürekli olduğundan $g(b) = \lim g(a_n) = v$ olur. Böylece $g$, $B$ üzerinde sabittir.
:::

::: lean prop:mcon-closure
:::

Bağlantılı bir kümeye yığılma noktaları eklemek onu bağlantılı tutar. $(0, 1)$ aralığı bu yolla $(0, 1]$, $[0, 1)$ ve $[0, 1]$ aralıklarını verir. Daha az uysal bir durum, $0 < x \le 1$ için $\sin(1/x)$ fonksiyonunun $G$ grafiğidir. @ex:mcon-images gereğince bu bir bağlantılı kümedir ve kapanışı da öyledir. @sec:mcon-paths kısmında, bu kapanışta hiçbir sürekli eğrinin birleştirmediği iki nokta bulunduğu gösterilir.

Bağlantılı bir kümenin içi parçalara ayrılabilir. Düzlemde tek bir noktada birbirine değen iki kapalı disk, bağlantılı bir birleşim oluşturur. Ama birleşimin içi, ortak noktası olmayan iki açık diskten oluşur (@exr:mcon-closure-interior).

::: check chk:mcon-images
1. $\{ (x, y) \in \mathbb{R}^2 : y = x^2 \} \cup \{ (x, 0) : x \in \mathbb{R} \}$ kümesinin bir ayrışımı olmadığını gösterin.
2. $(0, 1) \cup (1, 2)$ ile $(0, 1) \cup [1, 2)$ kümelerini karşılaştırın. Hangisi bağlantılıdır? Bağlantılı olan için @prop:mcon-closure ya da @prop:mcon-unions sonucunu kullanın.
3. Bağlantılı bir uzaydan $\mathbb{Z}$ kümesine giden sürekli bir dönüşümün sabit olduğunu gösterin.
:::
