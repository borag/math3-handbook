---
title: Alıştırmalar
source: content/N1-calculus/07-derivative/exercises.md
source_hash: "7b2a7c11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:der-definition-practice {level=1}
@sec:der-rules içindeki kurallara başvurmadan, @def:derivative ile $f'(a)$ değerini hesaplayın.

1. $f(x) = x^2 + 3x$ fonksiyonu için her $a$ noktasında.
2. $f(x) = 1/(x + 1)$ fonksiyonu için her $a \ne -1$ noktasında.
3. $f(x) = 1/\sqrt x$ fonksiyonu için her $a > 0$ noktasında.
4. $f(x) = x^4$ fonksiyonu için her $a$ noktasında.
:::

::: exercise exr:der-tangent-lines {level=1}
1. $x^3 - x$ fonksiyonunun grafiğine $(1, 0)$ noktasında çizilen teğet doğruyu bulun ve bu doğrunun grafiği kestiği diğer noktayı bulun.
2. $x^2$ fonksiyonunun grafiğinde teğet doğruları $(0, -1)$ noktasından geçen noktaları bulun ve bu teğet doğruları yazın.
:::

::: exercise exr:der-rules-practice {level=1}
Her fonksiyonun türevini tanımlı olduğu kümede alın ve hangi kuralları kullandığınızı söyleyin.

1. $(x^2 + 1)(x^3 - x)$.
2. $\dfrac{1 - x}{1 + x}$.
3. $(-\infty, 1)$ üzerinde $x^2 \sqrt{1 - x}$.
4. $\Big(\dfrac{x + 1}{x - 1}\Big)^3$.
:::

::: exercise exr:der-one-sided {level=1}
1. $f(x) = |x^2 - 1|$ olsun. $f$ hangi noktalarda türevlenebilirdir? $1$ ve $-1$ noktalarındaki tek yönlü türevleri hesaplayın.
2. $x \le 1$ için $g(x) = x^2$ ve $x > 1$ için $g(x) = ax + b$ olsun. $g$ fonksiyonunun 1 noktasında türevlenebilir olduğu $a$ ve $b$ sayılarını bulun.
:::

::: exercise exr:der-higher-practice {level=1}
1. $f(x) = \sqrt{1 + x^2}$ için $f''$ türevini hesaplayın.
2. $(-\tfrac12, \infty)$ üzerinde $f(x) = 1/(2x + 1)$ için $f^{(n)}$ türevini hesaplayın.
3. $p(1) = 2$, $p'(1) = 3$ ve $p''(1) = 4$ olacak şekilde $p(x) = ax^2 + bx + c$ polinomunu bulun.
:::

::: exercise exr:der-integer-powers {level=2}
$m \ge 1$ bir tam sayı olsun. $x \ne 0$ için $(x^{-m})' = -m x^{-m - 1}$ eşitliğini iki yolla ispatlayın.

1. Bölüm kuralı ve @prop:power-rule ile.
2. $u^m - v^m = (u - v)(u^{m - 1} + u^{m - 2} v + \dots + v^{m - 1})$ özdeşliğini kullanarak @def:derivative ile.

Her tam sayı $n$ için ve her $x \ne 0$ noktasında $(x^n)' = n x^{n - 1}$ olduğu sonucunu çıkarın.
:::

::: exercise exr:der-x2-sin {level=2}
$x \ne 0$ için $k(x) = x^2 \sin(1/x)$ ve $k(0) = 0$ olsun. Bölüm 16 $\sin$ ve $\cos$ fonksiyonlarını tanımlar ve $\sin' = \cos$ eşitliğini ispatlar; bunu ve $|\sin t| \le 1$ eşitsizliğini kullanın.

1. $x \ne 0$ için $k'(x)$ türevini hesaplayın. @sec:der-continuity kısmında $k'(0) = 0$ olduğu gösterildi.
2. $k'$ fonksiyonunun 0 noktasında limitinin olmadığını gösterin. $1/(2\pi n)$ ve $1/(2\pi n + \pi)$ noktalarını kullanın.
3. $k$ fonksiyonunun $\mathbb{R}$ üzerinde türevlenebilir olduğunu ama $C^1$ sınıfından olmadığını sonuç olarak çıkarın.
4. 0 noktasında değeri 0 olan $x^3 \sin(1/x)$ fonksiyonunun $\mathbb{R}$ üzerinde $C^1$ sınıfından olduğunu gösterin.
:::

::: exercise exr:der-quotient-compute {level=2 compute=true}
$f(x) = x^3$ ve $h = 10^{-1}, 10^{-2}, \dots, 10^{-16}$ için $q(h) = \big(f(1 + h) - f(1)\big)/h$ fark bölümünü `float64` ile hesaplayan ve $|q(h) - 3|$ hatasını yazdıran bir program yazın.

1. Hata hangi $h$ için en küçüktür? Hatanın neden önce azalıp sonra arttığını açıklayın. `float64` ile tek bir işlemin bağıl yuvarlama hatası en çok yaklaşık $1.1 \cdot 10^{-16}$ kadardır.
2. Kesin fark bölümünün hatasının $3h + h^2$ olduğunu ve $f(1 + h) - f(1)$ farkının yuvarlanmasının $10^{-16}/h$ büyüklüğünde bir hata eklediğini gösterin. Hangi $h$, $3h$ ile $10^{-16}/h$ toplamını en küçük yapar?
3. Aynı işlemi simetrik fark bölümü $\big(f(1 + h) - f(1 - h)\big)/(2h)$ ile tekrarlayın. Kesin hatasının $h^2$ olduğunu gösterin ve şimdi en iyi $h$ değerini bulun.
:::

::: exercise exr:der-even-odd {level=2}
1. $f$, $\mathbb{R}$ üzerinde türevlenebilir ve çift olsun: her $x$ için $f(-x) = f(x)$. $f'$ türevinin tek fonksiyon olduğunu ispatlayın. Tek fonksiyonların türevinin çift olduğunu ispatlayın.
2. $f$, $\mathbb{R}$ üzerinde türevlenebilir olsun ve her $x$ için $f(x + p) = f(x)$ olsun. Her $x$ için $f'(x + p) = f'(x)$ olduğunu ispatlayın.
3. $\mathbb{R}$ üzerinde türevi çift olan ama kendisi tek olmayan bir $f$ fonksiyonu verin.
:::

::: exercise exr:der-tangent-pair {level=2}
1. $(1, -3)$ noktasından geçen ve $x^2$ fonksiyonunun grafiğine teğet olan iki doğruyu bulun.
2. $x > 0$ için $1/x$ fonksiyonunun grafiğine çizilen her teğet doğrunun iki eksenle bir üçgen oluşturduğunu ve bu tür her üçgenin alanının 2 olduğunu gösterin.
:::

::: exercise exr:der-inverse-practice {level=2}
$f(x) = x^3 + 3x + 1$ olsun.

1. $f$ fonksiyonunun $\mathbb{R}$ üzerinde kesin artan olduğunu gösterin ve $g$ onun ters fonksiyonu olsun. $g'(5)$ ve $g'(1)$ değerlerini hesaplayın.
2. $f$ iki kez türevlenebilir olsun, $f' \ne 0$ olsun ve $g = f^{-1}$ olsun. $a = g(b)$ için $g''(b) = -f''(a)/f'(a)^3$ olduğunu gösterin. $g''(5)$ değerini hesaplayın.
:::

::: exercise exr:der-caratheodory {level=3}
1. $f$ fonksiyonunun, ancak ve ancak $a$ noktasına yakın her $x$ için $f(x) - f(a) = \varphi(x)(x - a)$ olacak biçimde $a$ noktasında sürekli bir $\varphi$ fonksiyonu varsa $a$ noktasında türevlenebilir olduğunu ispatlayın. O zaman $\varphi(a) = f'(a)$ olduğunu ispatlayın.
2. @thm:chain-rule teoremini bu biçimle ispatlayın. $f \circ g$ için $f(u) - f(b) = \psi(u)(u - b)$ ve $g(x) - g(a) = \varphi(x)(x - a)$ yazın.
3. Çarpım kuralını bu biçimle ispatlayın.
:::

::: exercise exr:der-leibniz {level=3}
1. $f$ ve $g$ bir açık aralıkta $n$ kez türevlenebilir olsun. Leibniz kuralını
$$ (fg)^{(n)} = \sum_{k=0}^{n} \binom nk f^{(k)} g^{(n - k)} $$
$n$ üzerinden tümevarımla ispatlayın. $\binom nk + \binom n{k-1} = \binom{n+1}k$ eşitliğini kullanın.
2. $n \ge 3$ için $(-\infty, 1)$ üzerinde $x^2/(1 - x)$ fonksiyonunun $n$. türevini hesaplayın.
:::

::: exercise exr:der-symmetric {level=3}
$f$, $a$ noktasında türevlenebilir olsun.

1. $h \to 0$ iken $\big(f(a + h) - f(a - h)\big)/(2h) \to f'(a)$ olduğunu ispatlayın. $|x|$ fonksiyonuyla, bu limitin $f$ fonksiyonunun türevlenebilir olmadığı bir noktada da var olabileceğini gösterin.
2. $x_n < a < y_n$ olsun ve $x_n \to a$, $y_n \to a$ olsun. $\big(f(y_n) - f(x_n)\big)/(y_n - x_n) \to f'(a)$ olduğunu ispatlayın. Bu oranı, $a$ noktasındaki iki fark bölümünün ağırlıklı ortalaması olarak yazın.
3. Madde 2'nin $a < x_n < y_n$ olduğunda geçersiz olabileceğini gösterin. 0 noktasına yakın uygun noktalarda $f(0) = 0$ olan $f(x) = x^2 \sin(1/x)$ fonksiyonunu ve Bölüm 16'daki $\sin$ fonksiyonunu kullanın.
:::

::: exercise exr:der-only-at-zero {level=3}
1. 0 noktasına yakın her $x$ için $|f(x)| \le x^2$ olsun. $f$ fonksiyonunun 0 noktasında türevlenebilir olduğunu ve $f'(0) = 0$ olduğunu ispatlayın.
2. Rasyonel $x$ için $f(x) = x^2$ ve irrasyonel $x$ için $f(x) = 0$ olsun. $f$ fonksiyonunun 0 noktasında türevlenebilir olduğunu ve başka hiçbir noktada türevlenebilir olmadığını ispatlayın.
3. Yalnızca $0$ ve $1$ noktalarında, yani tam bu iki noktada türevlenebilir olan bir fonksiyon verin.
:::

::: exercise exr:der-double-root {level=3}
$p$ bir polinom ve $a$ bir sayı olsun.

1. $p(a) = p'(a) = 0$ eşitliğinin ancak ve ancak bir $q$ polinomu için $p(x) = (x - a)^2 q(x)$ ise sağlandığını ispatlayın.
2. $y = mx + c$ doğrusunun ancak ve ancak $(x - a)^2$ ifadesi $p(x) - mx - c$ ifadesini bölüyorsa $p$ grafiğine $a$ noktasındaki teğet doğru olduğu sonucunu çıkarın.
3. Madde 2'yi kullanarak $x^4 - 2x^3$ fonksiyonunun $x = 1$ noktasındaki teğet doğrusunu türev almadan bulun ve @prop:power-rule ile kontrol edin. $x^4 - 2x^2$ fonksiyonunun grafiğine iki noktada teğet olan doğruyu bulun.
:::

::: exercise exr:der-baire {level=4 source=baire1899}
$f$, bir $I$ açık aralığında türevlenebilir olsun. $f'$ türevinin sürekli olması gerekmez (@exr:der-x2-sin). $I$ içinde $f'$ türevinin sürekli olduğu noktaların $I$ içinde yoğun olduğunu ispatlayın: $I$ içindeki her açık aralık böyle bir nokta içerir. $f'$ türevinin $g_n(x) = n\big(f(x + 1/n) - f(x)\big)$ sürekli fonksiyonlarının limiti olduğunu ve Bölüm 1'deki iç içe aralıklar özelliğini kullanın.
:::
