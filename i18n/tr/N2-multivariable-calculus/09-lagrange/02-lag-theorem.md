---
title: Lagrange teoremi
source: content/N2-multivariable-calculus/09-lagrange/02-lag-theorem.md
source_hash: "8b3482bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi $\mathbb{R}^n$ içinde tek bir kısıt için $\nabla f = \lambda \nabla g$ kuralını ispatlıyoruz. $\nabla g \ne \mathbf{0}$ olan her noktanın yakınında $g = c$ kısıt kümesi $n - 1$ boyutlu bir yüzeydir ve kapalı fonksiyon teoremi onu bir grafik olarak yazar.

::: theorem thm:lagrange-one-constraint (Lagrange, tek kısıt)
$U$, $\mathbb{R}^n$ içinde bir açık küme olsun, $f$ ve $g$, $U$ üzerinde $C^1$ sınıfından fonksiyonlar olsun, $c$ bir sayı olsun ve $S = \{\mathbf{x} \in U : g(\mathbf{x}) = c\}$ olsun. $f$ fonksiyonunun $S$ üzerinde $\mathbf{a}$ noktasında bir yerel ekstremumu olduğunu ve $\nabla g(\mathbf{a}) \ne \mathbf{0}$ olduğunu varsayalım. O zaman şu eşitliği sağlayan tek bir $\lambda$ sayısı vardır:
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) . $$ {#eq:lag-rule}
:::

::: proof
$\nabla g(\mathbf{a}) \ne \mathbf{0}$ olduğundan, $g$ fonksiyonunun $\mathbf{a}$ noktasındaki bir kısmi türevi sıfırdan farklıdır. Değişkenleri $\partial_n g(\mathbf{a}) \ne 0$ olacak biçimde numaralandırın ve $\mathbf{x} = (\mathbf{u}, v)$ yazın; burada $\mathbf{u}$, $\mathbb{R}^{n-1}$ içinde, $v$ ise $\mathbb{R}$ içindedir. Ayrıca $\mathbf{a} = (\mathbf{b}, a_n)$ yazın.

Kapalı fonksiyon teoremini (@thm:implicit-function) kullanırız. Bu teorem, $\mathbb{R}^{n-1}$ içinde $\mathbf{b}$ noktasını içeren bir $V$ açık kümesi, $\mathbb{R}^n$ içinde $\mathbf{a}$ noktasını içeren bir $W$ açık kümesi ve $\varphi(\mathbf{b}) = a_n$ olan bir $\varphi \colon V \to \mathbb{R}$ $C^1$ fonksiyonu verir. $S \cap W$ kümesinin noktaları tam olarak $\mathbf{u}$ değeri $V$ içinde olan $(\mathbf{u}, \varphi(\mathbf{u}))$ noktalarıdır. $g(\mathbf{u}, \varphi(\mathbf{u})) = c$ eşitliğinin $u_i$'ye göre türevini zincir kuralıyla $\mathbf{u} = \mathbf{b}$ noktasında alın:
$$ \partial_i g(\mathbf{a}) + \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$ {#eq:lag-implicit-slope}

$\mathbf{u}$ değeri $V$ içinde olmak üzere $h(\mathbf{u}) = f(\mathbf{u}, \varphi(\mathbf{u}))$ olsun. $f$ fonksiyonunun $S$ üzerinde bir yerel maksimumunu ele alalım; minimum durumu $-f$ ile aynıdır. $\mathbf{b}$'ye yakın $\mathbf{u}$ için $(\mathbf{u}, \varphi(\mathbf{u}))$ noktası $S$ içindedir ve $\varphi$ sürekli olduğundan $\mathbf{a}$'ya yakındır. Bu yüzden $\mathbf{b}$ yakınında $h(\mathbf{u}) \le f(\mathbf{a}) = h(\mathbf{b})$ olur: $h$ fonksiyonunun, $V$ açık kümesinin $\mathbf{b}$ noktasında bir yerel maksimumu vardır. Fermat kuralına (@thm:fermat-rn) göre $h$'nin $\mathbf{b}$ noktasındaki bütün kısmi türevleri sıfırdır ve zincir kuralından şu elde edilir:
$$ \partial_i f(\mathbf{a}) + \partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$

$\lambda = \partial_n f(\mathbf{a}) / \partial_n g(\mathbf{a})$ olsun. O zaman $\partial_n f(\mathbf{a}) = \lambda \, \partial_n g(\mathbf{a})$ olur. $i < n$ için son gösterilen eşitlik ve @eq:lag-implicit-slope şunu verir:
$$ \partial_i f(\mathbf{a}) = -\partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = -\lambda \, \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = \lambda \, \partial_i g(\mathbf{a}) . $$
Böylece $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ olur. $\nabla g(\mathbf{a}) \ne \mathbf{0}$ olduğundan $\lambda$ sayısı tektir.
:::

::: lean thm:lagrange-one-constraint
:::

::: definition def:lagrange-multiplier (Lagrange çarpanı ve Lagrange fonksiyonu)
@eq:lag-rule eşitliğindeki $\lambda$ sayısına $\mathbf{a}$ noktasının **Lagrange çarpanı** (Lagrange multiplier) denir. $f$ ve $g = c$ kısıtının **Lagrange fonksiyonu** (Lagrange function) şudur:
$$ L(\mathbf{x}, \lambda) = f(\mathbf{x}) - \lambda \big( g(\mathbf{x}) - c \big) , $$
bu, $(\mathbf{x}, \lambda)$ olmak üzere $n + 1$ değişkenli bir fonksiyondur.
:::

::: lean def:lagrange-multiplier
:::

$L$ fonksiyonunun $x_1, \dots, x_n$'ye göre kısmi türevleri $\nabla f - \lambda \nabla g$ vektörünün koordinatlarıdır ve $\lambda$'ya göre kısmi türevi $c - g(\mathbf{x})$'tir. Bu yüzden $L$ fonksiyonunun kritik noktaları tam olarak şu $n + 1$ denklemin çözümleridir:
$$ \nabla f(\mathbf{x}) = \lambda \, \nabla g(\mathbf{x}) , \qquad g(\mathbf{x}) = c . $$ {#eq:lag-system}
Teorem, kısıtlı bir problemi bir bilinmeyen daha ekleme pahasına kısıtsız bir kritik nokta aramasına çevirir.

## Yöntem

Teorem, her uç noktanın sağlaması gereken bir koşul verir; bir noktanın uç nokta olduğunu ispatlamaz. $f$ fonksiyonunun $S$ üzerindeki en büyük ve en küçük değerlerini bulmak için:

1. Uç değerlerin var olduğunu gösterin. $S$ kapalı ve sınırlıysa kompakttır ve @thm:extreme-value-rn gereğince $f$ fonksiyonunun $S$ üzerinde bir en büyük ve bir en küçük değeri vardır.
2. $S$ içinde $\nabla g = \mathbf{0}$ olan noktaları bulun. Teorem orada hiçbir şey söylemez, bu yüzden bu noktalar listede kalır.
3. @eq:lag-system sistemini çözün. Çözümleri diğer adaylardır.
4. $f$ fonksiyonunu bütün adaylarda hesaplayın. En büyük değer maksimum, en küçük değer minimumdur.

::: example ex:lag-circle (Bir çember üzerinde çarpım)
$f(x, y) = xy$ ve $g(x, y) = x^2 + y^2 = 2$ alın. Çember kompakttır, bu yüzden $f$ fonksiyonunun çember üzerinde bir en büyük ve bir en küçük değeri vardır. $\nabla g = (2x, 2y)$ gradyanı yalnızca orijinde sıfırdır ve orijin çember üzerinde değildir. @eq:lag-system sistemi şudur:
$$ y = 2\lambda x , \qquad x = 2\lambda y , \qquad x^2 + y^2 = 2 . $$
Birinci denklemi ikinciye koyun: $x = 4\lambda^2 x$. $x = 0$ ise birinci denklemden $y = 0$ olur ve $(0, 0)$ çember üzerinde değildir. Demek ki $x \ne 0$ ve $\lambda^2 = \tfrac14$ olur. $\lambda = \tfrac12$ için $y = x$ bulunur, yani $2x^2 = 2$ olur ve noktalar $(1, 1)$ ile $(-1, -1)$'dir; orada $f = 1$'dir. $\lambda = -\tfrac12$ için $y = -x$ ve $(1, -1)$ ile $(-1, 1)$ noktaları bulunur; orada $f = -1$'dir. Böylece en büyük değer 1, en küçük değer $-1$'dir; @sec:lag-curve kısmında parametrizasyon da bunu göstermişti.
:::

::: example ex:lag-quartic (Basit bir parametrizasyonu olmayan eğri)
$x^4 + y^4 = 1$ eğrisi üzerinde, orijine olan uzaklıkların karesi olan $f(x, y) = x^2 + y^2$ fonksiyonunun uç değerlerini bulun. Eğri kapalı ve sınırlıdır, çünkü eğri üzerinde $x^4 \le 1$ ve $y^4 \le 1$'dir. $\nabla g = (4x^3, 4y^3)$ gradyanı yalnızca orijinde sıfırdır ve orijin eğri üzerinde değildir. Sistem şudur: $2x = 4\lambda x^3$, $2y = 4\lambda y^3$, $x^4 + y^4 = 1$.

$x = 0$ ise $y^4 = 1$ olur ve noktalar $f = 1$ olan $(0, \pm 1)$ noktalarıdır. $y = 0$ durumu $f = 1$ olan $(\pm 1, 0)$ noktalarını verir. $x \ne 0$ ve $y \ne 0$ ise $x^2 = y^2 = 1/(2\lambda)$ olur. O zaman $2x^4 = 1$ olur, yani $x^2 = y^2 = 1/\sqrt2$ ve $f = \sqrt2 \approx 1.414$ bulunur. $f$ fonksiyonunun en büyük değeri dört $(\pm 2^{-1/4}, \pm 2^{-1/4})$ noktasında aldığı $\sqrt2$'dir, en küçük değeri ise eksenler üzerindeki dört noktada aldığı 1'dir. Eğri, köşeleri yuvarlatılmış bir karedir: köşeleri orijinden $2^{1/4} \approx 1.189$ uzaklıktadır, kenarları ise 1 uzaklıktadır.
:::

::: pitfall pit:lag-degenerate (Kısıtın gradyanının sıfır olması)
Teorem $\nabla g(\mathbf{a}) \ne \mathbf{0}$ koşulunu ister ve yöntemin ikinci adımı bir formalite değildir. @fig:lag-failure ile gösterilen $g(x, y) = y^2 - x^3 = 0$ eğrisi üzerinde $f(x, y) = x$ fonksiyonunu alın. Eğri üzerinde $x^3 = y^2 \ge 0$ olduğundan $x \ge 0$ olur ve $f$ fonksiyonunun en küçük değeri orijinde 0'dır. Ama $\nabla f = (1, 0)$ ve $\nabla g = (-3x^2, 2y)$'dir ve orijinde $\nabla g = \mathbf{0}$'dır. $(1, 0) = \lambda (0, 0)$ denkleminin çözümü yoktur. Gerçekte @eq:lag-system sisteminin hiçbir çözümü yoktur: ikinci denklem $0 = 2\lambda y$, $\lambda = 0$ ya da $y = 0$ verir ve ikisi de $1 = -3\lambda x^2$ birinci denklemini yanlış yapar. İkinci adımı atlayan bir arama, minimum var olduğu hâlde hiçbir minimum bulamaz.
:::

::: figure fig:lag-failure {fig=n2-lagrange-failure width=0.45}
$y^2 = x^3$ eğrisi ve $f(x, y) = x$ fonksiyonunun $x = 0, \tfrac12, 1$ düzey doğruları (kesikli). $f$ fonksiyonunun eğri üzerindeki en küçük değeri, $\nabla g = \mathbf{0}$ olan ve $\nabla f = \lambda \nabla g$ kuralının geçersiz olduğu sivri uçtadır. $(1, 1)$ noktasında gradyanlar paralel değildir ve $f$ orada uç değer almaz.
:::

## Çarpan neyi ölçer

Çarpan, ispat için bir araçtan fazlasıdır. Kısıtın $c$ düzeyi değişsin ve $M(c)$, $f$ fonksiyonunun $g = c$ kümesi üzerindeki en büyük değeri olsun. @ex:lag-circle örneğinde $x^2 + y^2 = c$ çemberi için $xy$ fonksiyonunun en büyük değeri $M(c) = c/2$'dir, yani $M'(c) = \tfrac12$ olur ve bu, bulduğumuz çarpandır. Bu bir rastlantı değildir.

::: proposition prop:lag-multiplier-rate (Değişim hızı olarak çarpan)
$f$ ve $g$, $\mathbb{R}^n$ içindeki bir $U$ açık kümesi üzerinde $C^1$ sınıfından olsun. Bir açık aralıktaki $c$ değerleri için $\mathbf{a}(c)$, $U$ içinde $g(\mathbf{a}(c)) = c$ olan türevlenebilir bir eğri olsun ve her $c$ için $\nabla f(\mathbf{a}(c)) = \lambda(c) \nabla g(\mathbf{a}(c))$ olsun. O zaman
$$ \frac{d}{dc} f(\mathbf{a}(c)) = \lambda(c) . $$
:::

::: proof
Zincir kuralına göre $\frac{d}{dc} f(\mathbf{a}(c)) = \nabla f(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = \lambda(c) \, \nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c)$ olur. $g(\mathbf{a}(c)) = c$ eşitliğinin türevini alın: zincir kuralı $\nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = 1$ verir.
:::

::: lean prop:lag-multiplier-rate
:::

Böylece $\lambda$, kısıt gevşetildiğinde en iyi değerin değişme hızıdır. $f$'nin bir kâr, $g \le c$'nin bir bütçe olduğu iktisatta $\lambda$, bütçenin bir birim artmasının getirdiği değerdir ve gölge fiyat adını alır.

::: check chk:lag-theorem
1. Yöntemi kullanarak $x^2 + 4y^2 = 8$ elipsi üzerinde $f(x, y) = x + 2y$ fonksiyonunun uç değerlerini bulun.
2. Madde 1'de sağ tarafı 8 yerine $c$ alın. En büyük değer olan $M(c)$'yi bulun ve $M'(8)$ değerinin maksimumun çarpanı olduğunu kontrol edin.
:::
