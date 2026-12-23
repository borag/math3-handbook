---
title: 1 dereceli formlar
source: content/N2-multivariable-calculus/16-differential-forms/02-df-one-forms.md
source_hash: "164bfaa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $U$, $\mathbb{R}^n$ içinde bir açık kümedir ve koordinatları $x_1, \dots, x_n$'dir. Düzlemde ve uzayda $x, y, z$ de yazarız. Bir vektör alanı $U$ üzerinde her noktada bir vektör verir. 1 dereceli bir form ise her noktada, bir vektörü bir sayıya götüren doğrusal bir fonksiyon verir.

## Tanım

::: definition def:differential-1-form (Diferansiyel 1-form)
$U$ üzerinde bir **1-form**, şu biçimde bir ifadedir:
$$ \omega = a_1 \, dx_1 + a_2 \, dx_2 + \dots + a_n \, dx_n , $$
burada $a_1, \dots, a_n$ katsayıları $U$ üzerinde fonksiyonlardır. Katsayıları $C^k$ sınıfından ise form da $C^k$ sınıfındandır. Bir $\mathbf{x} \in U$ noktasında form, bir $\mathbf{v} \in \mathbb{R}^n$ vektörünü şu sayıya götürür:
$$ \omega(\mathbf{x})(\mathbf{v}) = a_1(\mathbf{x}) \, v_1 + a_2(\mathbf{x}) \, v_2 + \dots + a_n(\mathbf{x}) \, v_n . $$ {#eq:df-one-form-value}
:::

::: lean def:differential-1-form
:::

Özel olarak $dx_i(\mathbf{v}) = v_i$ olur: $dx_i$ formu bir vektörü onun $i$. koordinatına götürür. Her noktada $\omega(\mathbf{x})$, $\mathbb{R}^n$ üzerinde doğrusal bir fonksiyondur, yani bir satır vektörüdür. Bir vektör alanı ise bir sütun vektörü verir.

İlk örnek bir fonksiyonun diferansiyelidir. $f$, $U$ üzerinde $C^1$ sınıfından olsun. Onun [diferansiyel]{.idx}i şu 1-formdur:
$$ df = \frac{\partial f}{\partial x_1} \, dx_1 + \dots + \frac{\partial f}{\partial x_n} \, dx_n . $$ {#eq:df-differential}
@def:total-derivative gereğince $df(\mathbf{x})(\mathbf{v}) = Df(\mathbf{x}) \, \mathbf{v}$ olur. Bu, $f$'nin $\mathbf{x}$ noktasında $\mathbf{v}$ yönündeki değişim hızıdır. $f(\mathbf{x}) = x_i$ koordinat fonksiyonu için formül $d(x_i) = dx_i$ verir. Yani $dx_i$ sembolü $i$. koordinatın diferansiyelidir ve gösterim tutarlıdır.

## Bir resim

Düzlemde $\mathbf{v} \mapsto \omega(\mathbf{x})(\mathbf{v})$ doğrusal fonksiyonunun düzey doğruları paraleldir. $\mathbf{x}$ noktasında fonksiyonun $0, \pm 1, \pm 2, \dots$ değerlerini aldığı doğruları çizin. O zaman bir $\mathbf{v}$ vektöründeki değer, yaklaşık olarak $\mathbf{v}$'nin kestiği doğruların işaretiyle sayılan sayısıdır. @fig:df-one-form-levels bunu $2 \, dx + dy$ formu için ve $f(x, y) = x^2 + y^2$ fonksiyonunun diferansiyeli için gösteriyor. $df$ için noktalardaki kısa yığınlar birleşerek $f$'nin düzey eğrilerini oluşturur ve $df$'nin bir eğri boyunca integrali, eğrinin kestiği düzey eğrilerini sayar.

::: figure fig:df-one-form-levels {fig=n2-one-form-levels width=0.95}
(a) $2 \, dx + dy$ 1-formu bir noktada, $\mathbf{v} \mapsto 2 v_1 + v_2$ fonksiyonunun $-2, \dots, 3$ değerlerindeki düzey doğruları olarak çizilmiştir. $\mathbf{v} = (1, 1)$ vektörü üç doğruyu keser ve $(2 \, dx + dy)(\mathbf{v}) = 3$ olur. (b) $f(x, y) = x^2 + y^2$ fonksiyonunun diferansiyeli, $f = 1, 2, \dots, 8$ düzey çemberleri olarak çizilmiştir. $f = 1$'den $f = 8$'e giden eğri yedi çemberi keser ve $df$'nin onun boyunca integrali $8 - 1 = 7$'dir.
:::

## 1-formların eğrisel integralleri

1-form, bir eğri boyunca integralini aldığımız nesnedir.

::: definition def:df-line-integral-form (Bir 1-formun bir eğri boyunca integrali)
$\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$, $U$ üzerinde sürekli bir 1-form ve $\boldsymbol{\gamma} \colon [a, b] \to U$ parçalı pürüzsüz bir eğri olsun. $\omega$'nın $\boldsymbol{\gamma}$ boyunca integrali şudur:
$$ \int_{\boldsymbol{\gamma}} \omega = \int_a^b \omega(\boldsymbol{\gamma}(t))\big( \boldsymbol{\gamma}'(t) \big) \, dt = \int_a^b \sum_{i=1}^{n} a_i(\boldsymbol{\gamma}(t)) \, \gamma_i'(t) \, dt , $$ {#eq:df-line-integral}
burada, @def:line-integral-vector içindeki gibi, pürüzsüz parçalar üzerinden toplam alınır.
:::

::: lean def:df-line-integral-form
:::

@eq:df-line-integral ile @eq:li-vector denklemini karşılaştırın. $\mathbf{F} = (a_1, \dots, a_n)$ ise $\int_{\boldsymbol{\gamma}} \omega = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ olur. Demek ki Bölüm 12'deki $\int P \, dx + Q \, dy$ gösterimi bir 1-formun integraliydi. Her $\mathbf{F}$ vektör alanı $F_1 \, dx_1 + \dots + F_n \, dx_n$ 1-formunu verir; bu, $\mathbf{F}$'nin iş formudur. Gradyan teoremi şimdi şöyle okunur:
$$ \int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:df-gradient-theorem}
Alanlar ve 1-formlar aynı sayıları taşıyorsa neden ikisine de ihtiyaç var? Alan, ok olarak çizdiğimiz şeydir; form ise integralini aldığımız şeydir. Koordinatları değiştirdiğimizde ikisi farklı davranır: bir formun katsayıları, @sec:df-pullback kısmında $dx_i$'nin yaptığı gibi, Jacobi matrisinin satırlarıyla değişir. $\mathbb{R}^n$ üzerindeki iç çarpım birini ötekine dönüştürür; bir form ise iç çarpıma gerek duymaz.

::: example ex:df-one-form (Bir 1-form ve integrali)
$\mathbb{R}^2$ üzerinde $\omega = y \, dx + x \, dy$ olsun. $(1, 2)$ noktasında ve $\mathbf{v} = (3, -1)$ vektöründe bu form $2 \cdot 3 + 1 \cdot (-1) = 5$ verir. $0 \le t \le 1$ için $\boldsymbol{\gamma}(t) = (t, t^2)$ boyunca $\boldsymbol{\gamma}'(t) = (1, 2t)$ olur ve
$$ \int_{\boldsymbol{\gamma}} \omega = \int_0^1 \big( t^2 \cdot 1 + t \cdot 2t \big) \, dt = 1 . $$
Burada $\omega = d(xy)$ ve gradyan teoremi aynı sayıyı verir: $xy$, $(1, 1)$ noktasında 1, $(0, 0)$ noktasında 0'dır. $\eta = -y \, dx + x \, dy$ formu bir fonksiyonun diferansiyeli değildir: onun $(\cos t, \sin t)$, $0 \le t \le 2\pi$, birim çemberi boyunca integrali $\int_0^{2\pi} (\sin^2 t + \cos^2 t) \, dt = 2\pi$'dir, 0 değil.
:::

::: check chk:df-one-forms
1. $\omega = x \, dy - y \, dx$ formunun $(1, 1)$ noktasında $(2, 3)$ vektöründeki değerini hesaplayın.
2. $f(x, y, z) = x e^{yz}$ için $df$'yi hesaplayın.
3. $\int_{\boldsymbol{\gamma}} z \, dx + x \, dy + y \, dz$ integralini, $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$ helisi boyunca hesaplayın.
:::
