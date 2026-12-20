---
title: Kuadrikler ve ikinci türev testi
source: content/A2-advanced-linear-algebra/10-forms/05-form-quadrics.md
source_hash: "3fed2d3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Konikler ve kuadrik yüzeyler

$\mathbb{R}^n$ içindeki bir kuadrik, $x^{\mathsf T}Ax + 2b^{\mathsf T}x + c = 0$ denkleminin çözümlerinin kümesidir. Burada $A$ simetriktir ve sıfır değildir. $Ax_0 = -b$ denkleminin bir çözümü varsa, $x = x_0 + y$ kaydırması doğrusal kısmı yok eder ve $k = -c - b^{\mathsf T}x_0$ olmak üzere $y^{\mathsf T}Ay = k$ kalır. Böyle bir kuadriğin merkezi $x_0$'dır. Sonra $y$ üzerinde yapılan doğrusal bir değişiklik formu $y_1^2 + \dots + y_p^2 - y_{p+1}^2 - \dots - y_{p+q}^2$ biçimine getirir. Yani $(p, q)$ imzası ve $k$'nin işareti, şekli bir doğrusal dönüşüm farkıyla belirler.

| İmza | $Q = 1$ | $Q = 0$ | $Q = -1$ |
| --- | --- | --- | --- |
| $(2, 0)$ | elips | bir nokta | boş |
| $(1, 1)$ | hiperbol | kesişen iki doğru | hiperbol |
| $(1, 0)$ | paralel iki doğru | bir doğru | boş |
| $(3, 0)$ | elipsoit | bir nokta | boş |
| $(2, 1)$ | tek kanatlı hiperboloit | koni | iki kanatlı hiperboloit |

$(0, 2)$ imzası, $k$ yerine $-k$ alınarak $(2, 0)$ ile aynı şekilleri verir. Aynısı $(1, 2)$ ve $(2, 1)$ için de geçerlidir. $Ax_0 = -b$ denkleminin çözümü yoksa $A$ tekildir ve kuadrik bir parabol ya da bir paraboloittir (@exr:form-parabola). @fig:form-quadrics içindeki resim, $(2, 1)$ imzalı üç yüzeyi gösterir.

::: figure fig:form-quadrics {fig=a2-form-quadrics width=0.95}
$(2, 1)$ imzalı $x^2 + y^2 - z^2 = k$ kuadrikleri. Solda: $k = 1$, tek kanatlı hiperboloit. Ortada: $k = 0$, izotrop vektörlerin konisi. Sağda: $k = -1$, iki kanatlı hiperboloit. Her yüzey yatay çemberleriyle (renkli) ve $y = 0$ düzlemindeki eğrileriyle (siyah) çizilmiştir.
:::

Ortadaki koni, diğer iki yüzeyi birbirinden ayırır. Koninin içinde $Q < 0$, dışında $Q > 0$ olur. Fizikte, $x^2 + y^2 - t^2$ formuyla bu, ışık konisidir ve onun içindeki vektörler zaman benzeri vektörlerdir.

## İkinci türev testi

$f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonunun ikinci mertebeden kısmi türevleri sürekli olsun ve $a$, $\nabla f(a) = 0$ olan bir kritik nokta olsun. Hesse matrisi $H$, $a$ noktasındaki $\partial^2f/\partial x_i\partial x_j$ kısmi türevlerinin simetrik matrisidir. Taylor teoremi şunu verir:
$$ f(a + h) = f(a) + \tfrac12h^{\mathsf T}Hh + r(h), \qquad r(h)/\lVert h \rVert^2 \to 0 \text{ şu durumda: } h \to 0 . $$ {#eq:form-taylor}
Yani $a$ yakınında fonksiyon, kuadratik formuna benzer ve $H$'nin imzası noktanın türünü belirler.

- İmza $(n, 0)$ ise $a$ kesin bir yerel minimumdur.
- İmza $(0, n)$ ise $a$ kesin bir yerel maksimumdur.
- $n_+ > 0$ ve $n_- > 0$ ise $a$ bir eyer noktasıdır: $f$, $a$'nın her komşuluğunda $f(a)$'nın hem üstünde hem altında değerler alır.
- $H$ dejenere ise ve diğer durumlar geçerli değilse, test cevap vermez.

İlk durum için $\lambda > 0$, $H$'nin en küçük özdeğeri olsun. O zaman $h^{\mathsf T}Hh \ge \lambda\lVert h \rVert^2$ olur ve küçük $h \neq 0$ için $|r(h)| < \frac{\lambda}{4}\lVert h \rVert^2$ olur, dolayısıyla $f(a + h) > f(a)$ olur. Eyer için $u^{\mathsf T}Hu > 0$ olan bir $u$ ve $w^{\mathsf T}Hw < 0$ olan bir $w$ alın. $a + tu$ ve $a + tw$ doğruları boyunca, küçük $t \neq 0$ için fonksiyon sırasıyla artar ve azalır. Son durumda hem $x^4 + y^2$ hem de $-x^4 + y^2$ fonksiyonunun orijinde Hesse matrisi $\operatorname{diag}(0, 2)$'dir, ama birincisinin orada minimumu vardır, ikincisinin yoktur.

::: example ex:form-double-well (Çift kuyu)
$f(x, y) = x^4 - 2x^2 + y^2$ olsun. O zaman $\nabla f = (4x^3 - 4x, 2y)$ olur. Bu, $(0, 0)$ ve $(\pm1, 0)$ noktalarında sıfırdır ve $H = \operatorname{diag}(12x^2 - 4, 2)$'dir. $(\pm1, 0)$ noktalarında Hesse matrisi $\operatorname{diag}(8, 2)$'dir ve imzası $(2, 0)$'dır, bu yüzden iki nokta da $f = -1$ olan minimumlardır. Orijinde matris $\operatorname{diag}(-4, 2)$'dir ve imzası $(1, 1)$'dir, yani orijin bir eyer noktasıdır. @fig:form-hessian içindeki resim seviye eğrilerini gösterir.
:::

::: figure fig:form-hessian {fig=a2-form-hessian width=0.8}
@ex:form-double-well içindeki $f(x, y) = x^4 - 2x^2 + y^2$ fonksiyonunun seviye eğrileri. İki minimumun (renkli noktalar) yakınındaki eğriler, pozitif tanımlı bir formun seviye eğrileri olan elipslere yakındır. Eyer noktasının (siyah nokta) yakınında eğriler, $(1, 1)$ imzalı bir formun hiperbollerine yakındır ve $f = 0$ seviye eğrisi orada kendisini keser.
:::

$n$ değişkende test, $n \times n$ bir matrisin imzasını ister ve @alg:form-inertia onu kesin pivotlarla ve özdeğer kullanmadan verir. Karışık kısmi türevler köşegen dışında elemanlar verir ve o zaman köşegen elemanların işaretleri tek başına hiçbir şeyi belirlemez (@exr:form-mixed-hessian).

::: check chk:form-quadrics
$3x^2 + 2xy + 3y^2 = 1$ koniğini ve $x^2 - y^2 - z^2 = 1$ kuadrik yüzeyini adlandırın.
:::
