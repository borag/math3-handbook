---
title: "Bileşke"
source: content/T2-algebraic-number-theory/08-quadratic-fields/05-qfld-composition.md
source_hash: "9aa9ab2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İdeal sınıfları çarpılabilir. @thm:qfld-forms gereğince form sınıfları da çarpılabilir. Bunu, idealler olmadan, altı katsayıyla yapabilir miyiz?

## Formül

İki formun @eq:qfld-standard-ideal idealleri için çarpım, @prop:idfn-quadratic-ideals gereğince, yine böyle bir idealin bir katıdır. Yalnızca sayıları bulmamız gerekir.

::: proposition prop:qfld-composition (Formların bileşkesi) {lean="none: the composition of forms rests on the classes of binary quadratic forms, which Mathlib does not have"}
$[a_1, b_1, c_1]$ ve $[a_2, b_2, c_2]$, $a_1, a_2 > 0$ olan, aynı $d$ temel diskriminantlı formlar olsun ve $\mathfrak{a}_1, \mathfrak{a}_2$ bunların @eq:qfld-standard-ideal idealleri olsun. $u, v, w \in \mathbb{Z}$ ile $e = \gcd\bigl(a_1, a_2, \frac{b_1 + b_2}{2}\bigr) = ua_1 + va_2 + w\frac{b_1 + b_2}{2}$ olsun. O zaman şu geçerlidir:
$$ \mathfrak{a}_1\mathfrak{a}_2 = e\Bigl(\mathbb{Z}A + \mathbb{Z}\frac{B + \sqrt d}{2}\Bigr), \qquad A = \frac{a_1a_2}{e^2}, \quad B \equiv \frac1e\Bigl(ua_1b_2 + va_2b_1 + w\frac{b_1b_2 + d}{2}\Bigr) \pmod{2A} . $$ {#eq:qfld-composition}
Demek ki iki sınıfın çarpımı $[A, B, (B^2 - d)/(4A)]$'nın sınıfıdır.
:::

İspat @exr:qfld-composition alıştırmasıdır. Sınıflar üzerindeki bu işleme **formların bileşkesi** (composition of forms) denir. Diskriminantı $d$ olan formların sınıfları onunla **form sınıf grubu**nu (form class group) oluşturur. @thm:qfld-forms gereğince bu grup $\operatorname{Cl}^+(K)$'ye izomorftur. Birim elemanı esas formun sınıfıdır. $[a, b, c]$'nin sınıfının tersi $[a, -b, c]$'nin sınıfıdır.

Formül eski bir özdeşliği içerir. $e = 1$ olduğunu varsayın. $(B + \sqrt d)/2$ sayısı $\mathfrak{a}_1\mathfrak{a}_2$'dedir, dolayısıyla $\mathfrak{a}_1$'de ve $\mathfrak{a}_2$'dedir. Buradan $B \equiv b_1 \pmod{2a_1}$ ve $B \equiv b_2 \pmod{2a_2}$ olur. Demek ki her iki formu da aynı $B$ orta katsayısına kaydırabiliriz. $c = (B^2 - d)/(4a_1a_2)$ ile bunlar $[a_1, B, a_2c]$ ve $[a_2, B, a_1c]$ olur. İki değerin çarpımı $[a_1a_2, B, c]$'nin bir değeridir:
$$ (a_1x_1^2 + Bx_1y_1 + a_2cy_1^2)(a_2x_2^2 + Bx_2y_2 + a_1cy_2^2) = a_1a_2X^2 + BXY + cY^2 , $$ {#eq:qfld-united}
burada $X = x_1x_2 - cy_1y_2$ ve $Y = a_1x_1y_2 + a_2x_2y_1 + By_1y_2$'dir. $a_1 = a_2 = 1$ ve $B = 0$ için bu, iki $x^2 + cy^2$ sayısının çarpımı için özdeşliktir.

::: algorithm alg:qfld-compose (İki sınıfın bileşkesi) {lean="none: the algorithm carries out the composition of binary quadratic forms, which Mathlib does not have"}
Girdi: aynı temel diskriminantlı, ilk katsayıları pozitif iki form. Çıktı: bunların sınıflarının çarpımında, ilk katsayısı pozitif olan bir form.

```go file=examples/T2/quadratic/quadratic.go region=compose
// Compose returns a form in the product of the classes of f and g, two forms
// of the same fundamental discriminant with positive first coefficients.
func Compose(f, g Form) Form {
    d, s := f.Disc(), (f.B+g.B)/2
    r, u, v := gcdext(f.A, g.A)
    e, t, w := gcdext(r, s) // e = tu a1 + tv a2 + w s
    a := f.A / e * (g.A / e)
    b := t*u*f.A*g.B + t*v*g.A*f.B + w*((f.B*g.B+d)/2)
    b = mod(b/e, 2*a)
    return Form{a, b, (b*b - d) / (4 * a)}
}
```
:::

Program $e$'yi genişletilmiş Öklid algoritmasının iki çağrısıyla hesaplar. $d < 0$ için sonuç @alg:qfld-class-number ile indirgenir ve sınıf grubu sonlu bir tablodur.

## Üç tablo

::: example ex:qfld-group-23 (Mertebesi 3 olan bir grup)
$d = -23$ olsun ve $C$, $[2, 1, 3]$'ün sınıfı olsun. $C \cdot C$ için $a_1 = a_2 = 2$ ve $(b_1 + b_2)/2 = 1$'dir, dolayısıyla $u = v = 0$, $w = 1$ ile $e = 1$ olur. O zaman $A = 4$ ve $B \equiv (1 - 23)/2 = -11 \equiv 5 \pmod 8$'dir. Form $[4, 5, 3]$'tür ve şöyle indirgenir:
$$ [4, 5, 3] \sim [4, -3, 2] \sim [2, 3, 4] \sim [2, -1, 3] . $$
Demek ki $C^2 = C^{-1}$'dir ve grup, mertebesi $3$ olan bir devirli gruptur. İdeallerle bu, $\mathfrak{p}_2 = \mathbb{Z}2 + \mathbb{Z}(1 + \sqrt{-23})/2$ olmak üzere $\mathfrak{p}_2^3$'ün esas olduğunu söyler. Gerçekten, $(3 + \sqrt{-23})/2$'nin ve eşleniğinin normu $8$'dir. @fig:qfld-composition, $C^2 = C^{-1}$'i biçimlerin bir eşitliği olarak gösterir.
:::

::: figure fig:qfld-composition {fig=t2-qfld-composition width=0.95}
$d = -23$ için $\mathfrak{p}_2$'nin sınıfının kendisiyle çarpımı. Soldaki resim $\mathfrak{p}_2$'yi tam sayılar kafesinde, ortadaki resim $\mathfrak{p}_2^2$'yi, sağdaki resim ise $\mathfrak{p}_2'$'nü gösterir. $\mathfrak{p}_2^2$'nin hücresi, döndürülmüş ve $\sqrt 2$ çarpanıyla büyütülmüş olarak $\mathfrak{p}_2'$'nün hücresidir.
:::

::: example ex:qfld-group-56 (Mertebesi 4 olan bir devirli grup)
$d = -56$ için indirgenmiş formlar $[1, 0, 14]$, $[2, 0, 7]$ ve $[3, \pm 2, 5]$'tir. $C$, $[3, 2, 5]$'in sınıfı olsun. Şimdi $e = \gcd(3, 3, 2) = 1 = 3 - 2$'dir, dolayısıyla $u = 1$, $v = 0$, $w = -1$ olur. $A = 9$ ve $B \equiv 6 - (4 - 56)/2 = 32 \equiv 14 \pmod{18}$ elde ederiz. $[9, 14, 7]$ formu $[2, 0, 7]$'ye indirgenir. Bu sınıfın mertebesi $2$'dir, çünkü $[2, 0, 7]$ kendisinin karşıtıdır. Demek ki $C$'nin mertebesi $4$'tür ve grup devirlidir.
:::

::: example ex:qfld-group-84 (Mertebesi en çok 2 olan dört sınıf)
$d = -84$ için indirgenmiş formlar $[1, 0, 21]$, $[2, 2, 11]$, $[3, 0, 7]$ ve $[5, 4, 5]$'tir. Bunların her biri, $b = 0$, $a = b$ ya da $a = c$ gereğince karşıtına denktir. Demek ki her sınıfın mertebesi en çok $2$'dir ve grup $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Yalnızca bir olası tablo vardır: birim eleman olmayan iki farklı sınıfın çarpımı üçüncüsüdür. Demek ki $[2, 2, 11] \cdot [3, 0, 7]$, $[5, 4, 5]$'in sınıfıdır.
:::

$-56$ ve $-84$ için grupların mertebeleri aynı, yapıları farklıdır. Mertebesi en çok $2$ olan sınıfların sayısı bir durumda $2$, ötekinde $4$'tür. @sec:qfld-genus kısmında bu sayının yalnızca $d$'yi bölen asalların sayısına bağlı olduğunu göreceğiz.

::: check chk:qfld-composition
1. $[2, 1, 3]$ ve $[2, -1, 3]$'ün sınıflarının çarpımını formülle hesaplayın. $e$ nedir?
2. $d = -47$ için sınıflar $[1, 1, 12]$, $[2, \pm 1, 6]$ ve $[3, \pm 1, 4]$'ün sınıflarıdır. $[2, 1, 6]$'nın sınıfının karesini hesaplayın.
3. $21 = 4^2 + 5 \cdot 1^2$ ve $6 = 1^2 + 5 \cdot 1^2$'den başlayarak, $21 \cdot 6$'yı $x^2 + 5y^2$ biçiminde yazmak için @eq:qfld-united eşitliğini kullanın.
:::
