---
title: Doğrusal dönüşüm olarak türev
source: content/N3-real-analysis/11-banach-derivatives/01-bder-frechet.md
source_hash: "d4dbb404"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, $f$ fonksiyonunun $a$ noktasındaki türevini $(f(a + h) - f(a))/h$ fark bölümlerinin limiti olarak tanımlamıştı (@def:derivative). Normlu bir uzayda bir $h$ vektörüne bölemeyiz. Bu yüzden @prop:linear-approximation önermesindeki denk biçimi kullanırız: $f'(a)$ sayısı $h \mapsto f'(a) h$ doğrusal dönüşümünü verir ve
$$ f(a + h) = f(a) + f'(a) h + o(h) \qquad \text{şu durumda: } h \to 0 . $$
Bu biçim normlu uzaylar arasındaki dönüşümler için anlamlıdır. Bu bölümde $X$, $Y$ ve $Z$ gerçek normlu uzaylardır. $L(X, Y)$, operatör normuyla (@def:nsp-operator-norm) birlikte $X \to Y$ sınırlı doğrusal dönüşümlerinin normlu uzayıdır.

## Tanım

::: definition def:bder-frechet (Fréchet türevi)
$U \subseteq X$ açık olsun, $f \colon U \to Y$ olsun ve $a \in U$ olsun. Aşağıdaki koşulu sağlayan bir $A \in L(X, Y)$ sınırlı doğrusal dönüşümü varsa $f$ dönüşümü $a$ noktasında türevlenebilirdir:
$$ \lim_{h \to 0} \frac{\lVert f(a + h) - f(a) - A h \rVert}{\lVert h \rVert} = 0 . $$ {#eq:bder-frechet}
Bu durumda $A$, $f$ dönüşümünün $a$ noktasındaki **Fréchet türevi** (Fréchet derivative) olur ve $Df(a) = A$ yazarız. $f$ dönüşümü $U$ kümesinin her noktasında türevlenebilirse $U$ üzerinde türevlenebilirdir.
:::

::: lean def:bder-frechet
:::

Limit, $X$ içinde $a + h \in U$ olan $h \ne 0$ vektörleri üzerinden alınır ve $U$ kümesi $a$ merkezli bir yuvar içerir. Sözle söylersek, $r(h) = f(a + h) - f(a) - A h$ kalanı, $\lVert h \rVert < \delta$ için $\lVert r(h) \rVert \le \varepsilon \lVert h \rVert$ koşulunu sağlar. Yani her $\varepsilon > 0$ için kalanın grafiği, $h = 0$ yakınında eğimi $\varepsilon$ olan koninin içinde kalır. @fig:bder-remainder içindeki resim bunu sinüs için gösterir.

::: figure fig:bder-remainder {fig=n3-bder-remainder width=0.6}
Sinüsün $a = 1$ noktasındaki $r(h) = \sin(1 + h) - \sin 1 - h \cos 1$ kalanı ve $\varepsilon = 0.4$ ile $0.2$ için $|y| \le \varepsilon |h|$ konileri. Kalan, daha geniş koniden $h = 0.85$ noktasında, daha dar koniden $h = 0.44$ ve $h = -0.55$ noktalarında çıkar. Her koni, ne kadar dar olursa olsun, grafiği $0$ yakınında içerir.
:::

$X = Y = \mathbb{R}$ için sınırlı doğrusal dönüşümler $h \mapsto c h$ dönüşümleridir ve @eq:bder-frechet, $f'(a) = c$ olduğunu söyler. $X = \mathbb{R}^n$ ve $Y = \mathbb{R}^m$ için her doğrusal dönüşüm sınırlıdır ve bütün normlar denktir (@cor:nsp-finite-dim). O zaman tanım, N2'deki tam türevdir ve $Df(a)$ dönüşümünün matrisi Jacobi matrisidir. Sonsuz boyutta iki şey değişir. Bir doğrusal dönüşüm sınırlı olmak zorunda değildir, bu yüzden tanım sınırlı bir dönüşüm ister. Ayrıca bir uzaydaki iki norm denk olmak zorunda değildir. Bir dönüşüm bir norm için türevlenebilir, başka bir norm için türevlenebilir olmayabilir. @exr:bder-superposition-l1 alıştırması bunu gösterir. Denk normlar aynı türevleri verir, çünkü @eq:bder-frechet içindeki oranı sınırlı çarpanlarla değiştirirler.

::: proposition prop:bder-unique (Türev tektir)
$f \colon U \to Y$ dönüşümü $a \in U$ noktasında türevlenebilir olsun. O zaman @eq:bder-frechet içindeki $A$ dönüşümü tektir ve $f$ dönüşümü $a$ noktasında süreklidir.
:::

::: proof
$A$ ve $B$ dönüşümlerinin ikisi de @eq:bder-frechet koşulunu sağlasın. Üçgen eşitsizliğine göre şu geçerlidir:
$$ \lVert (A - B) h \rVert \le \lVert f(a + h) - f(a) - A h \rVert + \lVert f(a + h) - f(a) - B h \rVert , $$
dolayısıyla $h \to 0$ iken $\lVert (A - B) h \rVert / \lVert h \rVert \to 0$ olur. $v \ne 0$ seçin ve küçük $t > 0$ için $h = t v$ alın. Oran her $t$ için $\lVert (A - B) v \rVert / \lVert v \rVert$ değerine eşittir, bu yüzden $0$ olur ve $Av = Bv$ bulunur. Süreklilik için $\lVert f(a + h) - f(a) \rVert \le \lVert A \rVert \, \lVert h \rVert + \lVert r(h) \rVert$ sınırı $h$ ile birlikte $0$'a yakınsar.
:::

::: lean prop:bder-unique
:::

İspat, $U$ kümesinin açık olduğunu kullanır: küçük $t$ için $a + tv$ noktaları $U$ içindedir. Aynı akıl yürütme, $\lVert A h \rVert / \lVert h \rVert \to 0$ olan sınırlı bir doğrusal $A$ dönüşümünün sıfır olduğunu gösterir.

## Doğrusal ve çift doğrusal dönüşümler

İlk örneklerin kalanlarını kesin olarak hesaplayabiliriz. $X \times Y$ çarpımında $\lVert (x, y) \rVert = \max(\lVert x \rVert, \lVert y \rVert)$ normunu kullanırız. $b \colon X \times Y \to Z$ dönüşümü, her değişkende doğrusalsa ve $\lVert b(x, y) \rVert \le C \lVert x \rVert \, \lVert y \rVert$ olacak bir $C$ sabiti varsa sınırlı çift doğrusal dönüşümdür.

::: example ex:bder-linear-bilinear (Doğrusal ve çift doğrusal dönüşümler)
1. Sabit bir dönüşümün her noktada türevi $0$'dır.
2. $A \in L(X, Y)$ dönüşümü için her $a$ noktasında $DA(a) = A$ olur, çünkü $A(a + h) - A a - A h = 0$. Örneğin $f \mapsto \int_0^1 f$ integrali, $C[0, 1]$ üzerinde kendi türevidir.
3. Sınırlı bir çift doğrusal $b$ dönüşümünün türevi şudur:
$$ Db(x, y)(h, k) = b(h, y) + b(x, k) . $$ {#eq:bder-bilinear}
Çift doğrusallık $b(x + h, y + k) - b(x, y) - b(h, y) - b(x, k) = b(h, k)$ eşitliğini verir ve $\lVert b(h, k) \rVert \le C \lVert (h, k) \rVert^2$ olur. @eq:bder-bilinear içindeki dönüşüm $(h, k)$ değişkenine göre doğrusaldır ve $C (\lVert x \rVert + \lVert y \rVert) \, \lVert (h, k) \rVert$ ile sınırlıdır.
4. Sınırlı çift doğrusal dönüşümlere örnekler: $C[0, 1]$ üzerindeki $(f, g) \mapsto fg$ çarpımı ($C = 1$ ile), $\mathbb{R}^n$ üzerindeki standart iç çarpım ve $L(Y, Z) \times L(X, Y)$ kümesinden $L(X, Z)$ kümesine giden $(S, T) \mapsto ST$ bileşkesi (@thm:nsp-bounded-continuous gereğince $C = 1$ ile).
:::

Fonksiyonların çarpımı için @eq:bder-bilinear, $D(fg) = (Df) g + f (Dg)$ çarpım kuralının yeni bir biçimidir. Operatörlerin bileşkesi için, $(S, T) \mapsto ST$ dönüşümünün türevinin $(H, K) \mapsto HT + SK$ olduğunu söyler. Operatörlerin çarpımı değişmeli olmak zorunda olmadığı için çarpanların sırası önemlidir.

## Bir operatörün tersi

$A \in L(X, Y)$ operatörü, birebir örten ise ve tersi sınırlı ise tersinirdir. Tersinir operatörlerin kümesini $\operatorname{GL}(X, Y)$ ile gösterelim. $X = Y = \mathbb{R}$ için bunlar $a \ne 0$ sayılarıdır ve $a \mapsto 1/a$ dönüşümünün türevi $h \mapsto -h/a^2$ olur. Aynı formül operatörler için de geçerlidir, çarpanlar iki yanda yer alır.

::: proposition prop:bder-inverse-operators (Ters operatörler)
$X$ ve $Y$ Banach uzayları olsun, $A \in \operatorname{GL}(X, Y)$ olsun ve $\beta = \lVert A^{-1} \rVert$ olsun.

1. $\lVert B - A \rVert < 1/\beta$ olan her $B \in L(X, Y)$ tersinirdir ve $\lVert B^{-1} \rVert \le \beta / (1 - \beta \lVert B - A \rVert)$ olur. Yani $\operatorname{GL}(X, Y)$ kümesi $L(X, Y)$ içinde açıktır.
2. $\operatorname{GL}(X, Y)$ üzerinde $\operatorname{inv}(B) = B^{-1}$ dönüşümü $A$ noktasında türevlenebilirdir ve türevi şudur:
$$ D \operatorname{inv}(A) H = -A^{-1} H A^{-1} \qquad \text{şu değerler için: } H \in L(X, Y) . $$ {#eq:bder-inverse-derivative}
3. $\operatorname{inv}$ dönüşümü süreklidir.
:::

::: proof
1. $T = A^{-1}(A - B) \in L(X)$ olsun. O zaman $B = A(I - T)$ ve $\lVert T \rVert \le \beta \lVert A - B \rVert < 1$ olur. @prop:cmap-neumann gereğince $I - T$ operatörünün sınırlı bir tersi vardır ve normu en çok $1/(1 - \lVert T \rVert)$ olur. Böylece $B$ operatörünün sınırlı tersi $(I - T)^{-1} A^{-1}$ olur ve normu en çok $\beta/(1 - \beta \lVert B - A \rVert)$ olur.

2. $\lVert H \rVert \le 1/(2\beta)$ olsun ve $B = A + H$ alalım. Madde 1 gereğince $B$ tersinirdir ve $\lVert B^{-1} \rVert \le 2\beta$ olur. $B^{-1} - A^{-1} = B^{-1}(A - B) A^{-1} = -B^{-1} H A^{-1}$ eşitliğinden şunu buluruz:
$$ B^{-1} - A^{-1} + A^{-1} H A^{-1} = (A^{-1} - B^{-1}) H A^{-1} = B^{-1} H A^{-1} H A^{-1} . $$
Sağ yanın normu en çok $2\beta \cdot \beta^2 \lVert H \rVert^2$ olur ve bu $o(\lVert H \rVert)$ demektir. $H \mapsto -A^{-1} H A^{-1}$ dönüşümü doğrusaldır ve normu en çok $\beta^2$ olur.

3. Madde 2'deki $\lVert B^{-1} - A^{-1} \rVert \le 2\beta^2 \lVert H \rVert$ sınırı $A$ noktasında sürekliliği verir. Madde 3 ayrıca madde 2'den ve @prop:bder-unique önermesinden de çıkar.
:::

::: lean prop:bder-inverse-operators
:::

$X = Y = \mathbb{R}^n$ için önerme, tersinir matrislerin açık bir küme oluşturduğunu ve $B^{-1}$ matrisinin elemanlarının $B$ matrisinin elemanlarına pürüzsüz biçimde bağlı olduğunu söyler. Cramer kuralı aynı sonucu determinantla verir, ama determinant sonsuz boyutta yoktur.

::: check chk:bder-frechet
1. Öklid normlu $\mathbb{R}^n$ üzerinde $f(x) = \lVert x \rVert^2$ dönüşümü için $Df(a) h = 2 a \cdot h$ olduğunu gösterin.
2. $X = C[0, 1]$ olsun ve $\delta(f) = f(\tfrac12)$ olsun. $D\delta(f)$ türevini bulun.
3. $A \mapsto A^{-1}$ dönüşümünün $A = I$ noktasındaki türevini $H$ yönünde hesaplayın ve sonucu $(I + H)^{-1} = I - H + H^2 - \cdots$ Neumann serisiyle karşılaştırın.
:::
