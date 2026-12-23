---
title: Norm ve uzaklık
source: content/N2-multivariable-calculus/01-rn/02-rn-norm.md
source_hash: "fa8c4907"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(4, 6)$ noktası, düzlemdeki $(1, 2)$ noktasından ne kadar uzaktadır? Aralarındaki vektör $(3, 4)$'tür ve Pisagor teoremine göre uzaklık $\sqrt{3^2 + 4^2} = 5$ olur. Uzayda Pisagor'u iki kez uygulamak, ayrıtları $a$, $b$ ve $c$ olan bir kutunun köşegeninin uzunluğunu verir: $\sqrt{a^2 + b^2 + c^2}$. $\mathbb{R}^n$ için elimizde bir resim yoktur ve aynı formülü tanım olarak alırız.

::: definition def:euclidean-norm (Öklid normu)
$\mathbb{R}^n$ içindeki bir $\mathbf{x}$ vektörünün **Öklid normu** (Euclidean norm) şu sayıdır:
$$ \lVert \mathbf{x} \rVert = \sqrt{\mathbf{x} \cdot \mathbf{x}} = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2} . $$
:::

::: lean def:euclidean-norm
:::

Bu, A1'deki uzunluğun (@def:length) ikinci bir adıdır. Norm sözcüğünü kullanırız, çünkü @sec:rn-other-norms başka normlarla karşılaşır ve Öklid normu iç çarpımdan gelen normdur. $n = 1$ için bu, $\sqrt{x^2} = |x|$ olur, yani N1'deki mutlak değer. @prop:length-rules gereğince, $\lVert \mathbf{x} \rVert \ge 0$ olur ve eşitlik yalnızca $\mathbf{x} = \mathbf{0}$ için geçerlidir. Her $c$ sayısı için de $\lVert c\mathbf{x} \rVert = |c| \, \lVert \mathbf{x} \rVert$ olur.

## Cauchy-Schwarz eşitsizliği

A1, $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ eşitsizliğini bir izdüşümle ispatlamıştı (@thm:cauchy-schwarz). @fig:rn-cauchy-schwarz içindeki resim bunu hatırlatıyor. Koordinatlarla yazıldığında bu, sayıların toplamları arasında bir eşitsizliktir ve gerçek sayılar için yalnızca $2ab \le a^2 + b^2$ eşitsizliğini kullanan bir ispatı vardır. Bu eşitsizlik doğrudur, çünkü $a^2 + b^2 - 2ab = (a - b)^2 \ge 0$.

::: figure fig:rn-cauchy-schwarz {fig=n2-cauchy-schwarz width=0.7}
$\mathbf{y}$ vektörünün $\mathbf{x}$ doğrusu üzerindeki izdüşümü $\mathbf{p}$ vektörüdür ve uzunluğu $|\mathbf{x} \cdot \mathbf{y}| / \lVert \mathbf{x} \rVert$ olur. $\mathbf{p}$ ve $\mathbf{y} - \mathbf{p}$ vektörleri dik açıyla kesişir, bu yüzden $\mathbf{p}$, $\mathbf{y}$'den uzun değildir. Bu, Cauchy-Schwarz eşitsizliğidir ve $\mathbf{y}$ doğrunun üzerinde olduğunda eşitlik sağlanır.
:::

::: proposition prop:rn-cauchy-schwarz-sums (Toplamlar için Cauchy-Schwarz eşitsizliği)
$x_1, \dots, x_n$ ve $y_1, \dots, y_n$ gerçek sayılar olsun. O zaman
$$ \Big| \sum_{i=1}^{n} x_i y_i \Big| \le \sum_{i=1}^{n} |x_i y_i| \le \Big( \sum_{i=1}^{n} x_i^2 \Big)^{1/2} \Big( \sum_{i=1}^{n} y_i^2 \Big)^{1/2} . $$ {#eq:rn-cauchy-schwarz}
Vektör biçiminde, $\mathbb{R}^n$ içindeki her $\mathbf{x}$ ve $\mathbf{y}$ için $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ olur.
:::

::: proof
İlk eşitsizlik, N1'deki üçgen eşitsizliğinin (@thm:reals-triangle) $n - 1$ kez uygulanmasıdır. İkincisi için, $\mathbf{x} = \mathbf{0}$ ya da $\mathbf{y} = \mathbf{0}$ ise iki taraf da 0'dır. Değilse $\mathbf{u} = \mathbf{x} / \lVert \mathbf{x} \rVert$ ve $\mathbf{v} = \mathbf{y} / \lVert \mathbf{y} \rVert$ alın, böylece $\sum u_i^2 = \sum v_i^2 = 1$ olur. $a = |u_i|$ ve $b = |v_i|$ ile $2ab \le a^2 + b^2$ eşitsizliğinden,
$$ \sum_{i=1}^{n} |u_i v_i| \le \sum_{i=1}^{n} \frac{u_i^2 + v_i^2}{2} = \frac{1 + 1}{2} = 1 . $$
$|x_i y_i| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert \, |u_i v_i|$ olduğundan, $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ ile çarpmak ikinci eşitsizliği verir.
:::

::: lean prop:rn-cauchy-schwarz-sums
:::

İspat, eşitliğin ne zaman sağlandığını da gösterir. $2|u_i||v_i| \le u_i^2 + v_i^2$ adımı yalnızca $|u_i| = |v_i|$ olduğunda eşitliktir. İlk eşitsizlik de yalnızca bütün $x_i y_i$ çarpımları aynı işaretli olduğunda eşitliktir. Birlikte ele alınırsa, sıfırdan farklı vektörler için $|\mathbf{x} \cdot \mathbf{y}| = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$ eşitliği yalnızca $\mathbf{u} = \mathbf{v}$ ya da $\mathbf{u} = -\mathbf{v}$ olduğunda, yani $\mathbf{y}$ vektörü $\mathbf{x}$ vektörünün bir katı olduğunda geçerlidir. Bu, A1 ile uyumludur.

Eşitsizlik gereğince, sıfırdan farklı vektörler için $\mathbf{x} \cdot \mathbf{y} / (\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert)$ oranı $-1$ ile $1$ arasındadır ve A1'deki açı (@def:angle) her $\mathbb{R}^n$ içinde vardır. A1'deki gibi, üçgen eşitsizliği de bundan çıkar (@thm:triangle-inequality):
$$ \lVert \mathbf{x} + \mathbf{y} \rVert^2 = \lVert \mathbf{x} \rVert^2 + 2\, \mathbf{x} \cdot \mathbf{y} + \lVert \mathbf{y} \rVert^2 \le \lVert \mathbf{x} \rVert^2 + 2 \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert + \lVert \mathbf{y} \rVert^2 = \big( \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert \big)^2 , $$
dolayısıyla $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ olur.

::: example ex:rn-cauchy-schwarz-uses (Cauchy-Schwarz eşitsizliğinin iki kullanımı)
1. $a_1, \dots, a_n$ pozitif sayıları için $x_i = \sqrt{a_i}$ ve $y_i = 1/\sqrt{a_i}$ alın. O zaman $\sum x_i y_i = n$ olur ve @eq:rn-cauchy-schwarz, $n^2 \le (a_1 + \dots + a_n)(1/a_1 + \dots + 1/a_n)$ eşitsizliğini verir. $n = 2$, $a_1 = 1$ ve $a_2 = 4$ için bu, $4 \le 5 \cdot \tfrac54$ olur.
2. Her $i$ için $y_i = 1$ alınırsa $|x_1 + \dots + x_n| \le \sqrt n \, \lVert \mathbf{x} \rVert$ bulunur. Yani $n$ sayının ortalaması en çok, karelerinin ortalamasının karekökü kadardır.
:::

## Uzaklık

::: definition def:distance-rn ($\mathbb{R}^n$ içinde uzaklık)
$\mathbb{R}^n$ içindeki iki $\mathbf{x}$ ve $\mathbf{y}$ noktası arasındaki **uzaklık** (distance) şu sayıdır:
$$ d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert = \sqrt{(x_1 - y_1)^2 + \dots + (x_n - y_n)^2} . $$
:::

::: lean def:distance-rn
:::

$n = 1$ için bu, $|x - y|$ olur, yani N1'deki uzaklık. $\mathbb{R}^4$ içindeki $(1, 2, 3, 4)$ ve $(2, 0, 3, 6)$ noktaları için uzaklık $\sqrt{1 + 4 + 0 + 4} = 3$'tür.

::: proposition prop:rn-distance-rules (Uzaklığın kuralları)
$\mathbb{R}^n$ içindeki her $\mathbf{x}$, $\mathbf{y}$ ve $\mathbf{z}$ noktası için:

1. $d(\mathbf{x}, \mathbf{y}) \ge 0$ olur ve $d(\mathbf{x}, \mathbf{y}) = 0$ yalnızca $\mathbf{x} = \mathbf{y}$ olduğunda geçerlidir;
2. $d(\mathbf{x}, \mathbf{y}) = d(\mathbf{y}, \mathbf{x})$;
3. $d(\mathbf{x}, \mathbf{z}) \le d(\mathbf{x}, \mathbf{y}) + d(\mathbf{y}, \mathbf{z})$.
:::

::: proof
Madde 1 ve 2, $\lVert -\mathbf{v} \rVert = \lVert \mathbf{v} \rVert$ eşitliğiyle birlikte normun kurallarından çıkar. Madde 3 için üçgen eşitsizliğini $\mathbf{x} - \mathbf{z} = (\mathbf{x} - \mathbf{y}) + (\mathbf{y} - \mathbf{z})$ üzerine uygulayın.
:::

::: lean prop:rn-distance-rules
:::

Madde 3'e de üçgen eşitsizliği denir: $\mathbf{y}$ üzerinden yapılan bir dolambaç hiçbir zaman doğrudan yoldan kısa değildir. @prop:rn-distance-rules içindeki üç özelliği taşıyan, nokta çiftleri üzerinde tanımlı bir fonksiyona [metrik]{.idx} denir. Sonraki ciltler metriği olan uzayları inceler ve Bölüm 2'nin büyük kısmı bunların her birinde geçerlidir.

Uzaklık koordinatları kontrol altında tutar. $\lVert \mathbf{x} \rVert^2$, $x_i^2$ terimini içeren bir kareler toplamı olduğundan,
$$ |x_i - y_i| \le d(\mathbf{x}, \mathbf{y}) \quad \text{şu değerlerin her biri için: } i . $$ {#eq:rn-coordinate-bound}
Yani iki nokta yakınsa, her koordinat çifti de yakındır. Karşıtı da doğrudur: her $i$ için $|x_i - y_i| \le \delta$ ise $d(\mathbf{x}, \mathbf{y}) \le \sqrt{n\delta^2} = \sqrt n \, \delta$ olur. @sec:rn-other-norms bu iki olguyu normlar arasındaki eşitsizliklere dönüştürür.

::: pitfall
Norm, koordinatların büyüklüklerinin toplamı değildir. $\mathbf{x} = (3, 4)$ için $\lVert \mathbf{x} \rVert = 5$ iken $|3| + |4| = 7$'dir. Aynı biçimde $\lVert \mathbf{x} + \mathbf{y} \rVert$ genel olarak $\lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ değerinden küçüktür: $\mathbf{x} = (1, 0)$ ve $\mathbf{y} = (0, 1)$ için iki taraf $\sqrt 2$ ve $2$ olur.
:::

::: check chk:rn-norm
1. $\lVert (1, -2, 2, 4) \rVert$ değerini ve $(1, 1, 1)$ ile $(3, -1, 0)$ arasındaki uzaklığı hesaplayın.
2. Cauchy-Schwarz eşitsizliğini $\mathbf{x} = (1, 2, 3)$ ve $\mathbf{y} = (4, 5, 6)$ için kontrol edin ve bu $\mathbf{x}$ ile eşitliğin sağlandığı bütün $\mathbf{y}$ vektörlerini bulun.
3. $d(\mathbf{x}, (0, 0)) = d(\mathbf{x}, (2, 0))$ olan $\mathbb{R}^2$ içindeki bütün $\mathbf{x}$ noktalarını bulun.
:::
