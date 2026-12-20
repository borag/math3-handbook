---
title: Eşitsizlik kısıtları
source: content/N2-multivariable-calculus/09-lagrange/05-lag-inequality.md
source_hash: "8a03c1c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problemde yalnızca bir bölgenin kenarına değil, bölgenin tamamına izin verilir: en çok $c$ olan bir bütçeyle elde edilen en büyük gelir ya da kapalı bir plaka üzerindeki en yüksek sıcaklık gibi. $D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$ bölgesini alın. $f$ fonksiyonunun $D$ üzerindeki bir uç noktası ya $g < c$ olan bir iç noktadır (orada Bölüm 7 uygulanır ve $\nabla f = \mathbf{0}$ olur) ya da $g = c$ kenarının bir noktasıdır (orada Lagrange teoremi uygulanır). Bir kenar noktasında çarpanın ayrıca bir işareti de vardır.

::: proposition prop:lag-boundary-sign (Çarpanın işareti)
$f$ ve $g$, $\mathbb{R}^n$ içindeki bir $U$ açık kümesinde $C^1$ sınıfından olsun ve $D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$ olsun. $f$ fonksiyonunun $D$ üzerinde, $g(\mathbf{a}) = c$ ve $\nabla g(\mathbf{a}) \ne \mathbf{0}$ olan bir $\mathbf{a}$ noktasında yerel maksimumu olduğunu varsayalım. O zaman $\lambda \ge 0$ olmak üzere $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ olur. $D$ üzerindeki bir yerel minimumda aynısı $\lambda \le 0$ ile geçerlidir.
:::

::: proof
$D$ üzerindeki bir yerel maksimum, daha küçük olan $\{g = c\}$ kümesi üzerinde de yerel maksimumdur, bu yüzden @thm:lagrange-one-constraint $\lambda$ sayısını verir. $\lambda < 0$ olduğunu varsayalım ve $\mathbf{a}$ noktasından $-\nabla g(\mathbf{a})$ boyunca bölgenin içine doğru gidelim: $\mathbf{x}(t) = \mathbf{a} - t \nabla g(\mathbf{a})$, $\psi(t) = g(\mathbf{x}(t))$ ve $\varphi(t) = f(\mathbf{x}(t))$ olsun. Zincir kuralına göre şunlar elde edilir:
$$ \psi'(0) = -\lVert \nabla g(\mathbf{a}) \rVert^2 < 0 , \qquad \varphi'(0) = -\nabla f(\mathbf{a}) \cdot \nabla g(\mathbf{a}) = -\lambda \lVert \nabla g(\mathbf{a}) \rVert^2 > 0 . $$
0'da türevi negatif olan bir fonksiyon, küçük $t > 0$ için 0'daki değerinden küçüktür; türevi pozitif olan ise büyüktür. Bu yüzden küçük $t > 0$ için $g(\mathbf{x}(t)) < c$ olur, yani $\mathbf{x}(t)$ noktası $D$ içindedir, ve $f(\mathbf{x}(t)) > f(\mathbf{a})$ olur. $D$ üzerindeki bir yerel maksimumda bu olamaz, bu yüzden $\lambda \ge 0$ olur. Minimum için $-f$ kullanın.
:::

::: lean prop:lag-boundary-sign
:::

İşaretin açık bir anlamı vardır. $\nabla g$ gradyanı bölgenin dışına doğru yönelir, çünkü $g$ onun yönünde artar. Kenardaki bir maksimumda $f$ bölgenin içine doğru artmamalıdır, bu yüzden $\nabla f$ de bölgenin dışına doğru yönelir ya da sıfırdır.

Kompakt bir bölge için yöntem şöyle olur:

1. $f$ fonksiyonunun içteki, yani $g < c$ olan kritik noktalarını bulun.
2. $\nabla g = \mathbf{0}$ olan kenar noktalarını bulun.
3. Kenar üzerinde Lagrange denklemlerini çözün ve her çözüm için $\lambda$'nın işaretini not edin.
4. Değerleri karşılaştırın. $\lambda$'nın işareti sonucu kontrol etmeye yarar: kenardaki bir maksimumda $\lambda \ge 0$, kenardaki bir minimumda $\lambda \le 0$ olmalıdır.

::: example ex:lag-disc (Daire üzerinde bir fonksiyon)
$f(x, y) = x^2 + 2y^2 - x$ fonksiyonunun $x^2 + y^2 \le 1$ kapalı birim dairesi üzerindeki uç değerlerini bulun.

İçeride $\nabla f = (2x - 1, 4y) = \mathbf{0}$ yalnızca $(\tfrac12, 0)$ noktasında sağlanır ve orada $f = -\tfrac14$ olur. Kenar, $\nabla g = (2x, 2y) \ne \mathbf{0}$ olan çemberdir. Kenar üzerindeki denklemler şunlardır:
$$ 2x - 1 = 2\lambda x , \qquad 4y = 2\lambda y , \qquad x^2 + y^2 = 1 . $$
İkincisi $y = 0$ ya da $\lambda = 2$ verir.

- $y = 0$ ise $x = \pm 1$ olur. $(1, 0)$ noktasında birinci denklem $\lambda = \tfrac12$ verir ve $f = 0$ olur. $(-1, 0)$ noktasında $\lambda = \tfrac32$ verir ve orada $f = 2$ olur.
- $\lambda = 2$ ise $2x - 1 = 4x$ olur, yani $x = -\tfrac12$ ve $y = \pm \sqrt3/2$ bulunur; orada $f = \tfrac14 + \tfrac32 + \tfrac12 = \tfrac94$ olur.

Böylece en büyük değer $\tfrac94$'tür ve $(-\tfrac12, \pm\sqrt3/2)$ noktalarında alınır ve önermenin istediği gibi $\lambda = 2 \ge 0$'dır. En küçük değer $-\tfrac14$'tür ve $(\tfrac12, 0)$ iç noktasında alınır. $(1, 0)$ kenar noktası denklemleri sağlar ama $\lambda = \tfrac12 > 0$ olduğu için daire üzerinde bir minimum olamaz: o noktadan dairenin içine doğru gidince $f$ azalır. @fig:lag-disc içindeki resim düzey eğrilerini gösteriyor.
:::

::: figure fig:lag-disc {fig=n2-lagrange-disc width=0.5}
$f(x, y) = x^2 + 2y^2 - x$ fonksiyonunun düzey eğrileri ve birim çember. Daire üzerindeki en küçük değer olan $-\tfrac14$, $(\tfrac12, 0)$ iç noktasında alınır. $f = \tfrac94$ düzey eğrisi, $f$ fonksiyonunun en büyük olduğu iki noktada çembere dışarıdan değer. $f = 0$ düzey eğrisi ise çembere $(1, 0)$ noktasında içeriden değer ve orada çarpan pozitiftir.
:::

## Birkaç eşitsizlik

Planlama ve iktisat problemlerinde $g_1 \le c_1, \dots, g_m \le c_m$ gibi birçok kısıt vardır. Bölgenin verilen bir $\mathbf{a}$ noktasında, $g_i(\mathbf{a}) = c_i$ ise kısıt etkindir, $g_i(\mathbf{a}) < c_i$ ise etkin değildir. $\mathbf{a}$ yakınında etkin olmayan bir kısıt noktaları hiç kısıtlamaz.

::: remark rem:lag-kkt (Karush, Kuhn ve Tucker koşulları)
$f$ fonksiyonunun, $i = 1, \dots, m$ için $g_i \le c_i$ olan bölgede $\mathbf{a}$ noktasında yerel maksimumu olsun ve etkin kısıtların $\mathbf{a}$ noktasındaki gradyanları doğrusal bağımsız olsun. O zaman şu koşulları sağlayan $\lambda_1, \dots, \lambda_m$ sayıları vardır:
$$ \nabla f(\mathbf{a}) = \sum_{i=1}^{m} \lambda_i \nabla g_i(\mathbf{a}) , \qquad \lambda_i \ge 0 , \qquad \lambda_i \big( g_i(\mathbf{a}) - c_i \big) = 0 . $$
Son koşul, etkin olmayan her kısıt için $\lambda_i = 0$ olduğunu söyler. Bunlar **Karush-Kuhn-Tucker koşulları**dır (Karush-Kuhn-Tucker conditions). William Karush bunları 1939 tarihli yüksek lisans tezinde yazdı [@karush1939], Harold Kuhn ve Albert Tucker ise bunları 1951'de yeniden buldu [@kuhn1951]. Bağımsızlık koşulu altında ispat, etkin kısıtlar için @thm:lagrange-several-constraints teoremini, her seferinde bir etkin kısıta uygulanan @prop:lag-boundary-sign önermesindeki akıl yürütmeyle birleştirir. Daha zayıf koşullar doğrusal eşitsizlik sistemleri hakkında sonuçlar ister ve bunlar C4 Optimizasyon cildine aittir.
:::

::: check chk:lag-inequality
1. $f(x, y) = xy$ fonksiyonunun $x^2 + y^2 \le 2$ kapalı dairesi üzerindeki uç değerlerini bulun. Hangi iç nokta adaydır ve ne tür bir noktadır?
2. Madde 1'deki maksimum noktalarında çarpanın işaretini kontrol edin.
:::
