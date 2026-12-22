---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/exercises.md
source_hash: "1644710f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cyfd-norm-seven {level=1}
$1 - \zeta_7$'nin normunun $7$ olduğunu ve $7$'nin bir birim ile $(1 - \zeta_7)^6$'nın çarpımı olduğunu gösterin.
:::

::: exercise exr:cyfd-disc-fifteen {level=1}
$\mathbb{Q}(\zeta_{15})$'in diskriminantının $1\,265\,625$ olduğunu, bir kez @eq:cyfd-discriminant ile, bir kez de @eq:nrmd-composite ile gösterin. Hangi asallar dallanır?
:::

::: exercise exr:cyfd-split-five {level=1}
$2$ ve $11$, $\mathbb{Q}(\zeta_5)$'te nasıl parçalanır? Üstlerindeki asalların normlarını ve $11$'in üstündeki her asal için bir üreteç verin.
:::

::: exercise exr:cyfd-forty-nine {level=1}
$1 + 2^7 \equiv 3^7 \pmod{49}$ olduğunu gösterin. Bu, $p = 7$ için birinci durumun $49$ modülündeki bir denklikle ispatlanması hakkında ne söyler?
:::

::: exercise exr:cyfd-one-plus-zeta {level=2}
$n > 1$ tek sayı olsun. $1 + \zeta_n$'nin $\mathbb{Z}[\zeta_n]$'nin bir birimi olduğunu gösterin. Onu $\zeta_n$'nin bir kuvveti ile gerçek bir sayının çarpımı olarak yazın. Hangi çift $n$'ler için $1 + \zeta_n$ bir birim değildir?
:::

::: exercise exr:cyfd-one-minus-zeta {level=2}
$n > 1$, bir asalın kuvveti olmayan bir tam sayı olsun. $1 - \zeta_n$'nin bir birim olduğunu gösterin.
:::

::: exercise exr:cyfd-discriminant {level=2}
@prop:cyfd-discriminant önermesini ispatlayın.

1. $q = p^k > 2$ ve $m = \varphi(q)$ olsun. Diskriminantın mutlak değerinin $q^m/p^{q/p}$ olduğunu göstermek için $q\zeta_q^{q-1} = \Phi_q'(\zeta_q)(\zeta_q^{q/p} - 1)$ eşitliğini kullanın.
2. Formülü bütün $n \geq 3$ için, asal çarpanların sayısı üzerinden tümevarımla ispatlayın.
:::

::: exercise exr:cyfd-small-units {level=2}
$x \in \mathbb{Z}[\zeta_5]$ için $T(x) = \sum_{a=1}^{4}\lvert\sigma_a(x)\rvert^2$ olsun. Bu, $x$'in büyüklüğünü dört gömmenin hepsinde birlikte ölçer.

1. $x \neq 0$ için $T(x) \geq 4$ olduğunu gösterin.
2. $T(u) < 14$ olan bütün $u$ birimlerini bulun. Kaç tanedir?
:::

::: exercise exr:cyfd-eleven {level=2}
$x, y, z$ tam sayılar olsun.

1. $x^5 + y^5 = z^5$ eşitliğinin $11 \mid xyz$ olmasını gerektirdiğini gösterin.
2. $x^7 + y^7 = z^7$ eşitliğinin $29 \mid xyz$ olmasını gerektirdiğini gösterin.
:::

::: exercise exr:cyfd-b32 {level=2}
$B_{32}$'nin payı $-7\,709\,321\,041\,217$'dir ve şunlar geçerlidir:
$$ B_{14} = \tfrac76, \quad B_{16} = -\tfrac{3617}{510}, \quad B_{18} = \tfrac{43867}{798}, \quad B_{20} = -\tfrac{174611}{330} . $$

1. $37$'nin düzensiz olduğunu gösterin.
2. $17$, $19$ ve $23$'ün düzenli olduğunu gösterin.
3. $B_{36}$ neden $p = 37$ için olan listede değildir?
:::

::: exercise exr:cyfd-euclidean-five {level=3}
@prop:cyfd-euclidean önermesini $p = 5$ için ispatlayın. $x_i$ rasyonel sayılarıyla $x = \sum_{i=0}^{4}x_i\zeta_5^i$ olsun ve $T(x) = \sum_{a=1}^{4}\lvert\sigma_a(x)\rvert^2$ olsun.

1. $T(x) = \sum_{i < j}(x_i - x_j)^2$ olduğunu gösterin.
2. $x_i$'lerin, hepsi uzunluğu $\frac45$ olan bir aralıkta olacak biçimde, tam sayılar kadar değiştirilebileceğini gösterin.
3. O zaman $T(x) \leq \frac{96}{25}$ ve $\lvert\operatorname{N}(x)\rvert < 1$ olduğunu gösterin ve ispatı tamamlayın.
:::

::: exercise exr:cyfd-jacobi {level=3}
@prop:cyfd-jacobi önermesini ispatlayın. (c) ve (d) için iki Gauss toplamını çarpın ve $s + t$ toplamı aynı olan $\chi(s)\psi(t)\zeta_p^{s+t}$ terimlerini bir araya toplayın.
:::

::: exercise exr:cyfd-quadratic-subfield {level=3}
Bu alıştırmada Gauss toplamlarını kullanmayın.

1. $p$ tek sayı olan bir asal olsun. $\mathbb{Q}(\zeta_p)$'nin tek bir $E$ kuadratik alt cismi olduğunu gösterin. $p^* = (-1)^{(p-1)/2}p$ olmak üzere $E = \mathbb{Q}(\sqrt{p^*})$ olduğunu göstermek için dallanan asalları kullanın.
2. $\mathbb{Q}(\zeta_8)$'in üç kuadratik alt cismini aynı biçimde bulun.
:::

::: exercise exr:cyfd-two-forms {level=3}
$\omega = \zeta_3$ olmak üzere $\mathbb{Z}[\omega]$ halkasını kullanın.

1. Bir $p$ asalının, $x, y$ tam sayılarıyla, ancak ve ancak $p = 3$ ya da $p \equiv 1 \pmod 3$ ise $x^2 + xy + y^2$ biçiminde olduğunu gösterin.
2. Aynı asalların $x^2 + 3y^2$ biçiminde olduğunu gösterin. $\alpha$, $\omega\alpha$, $\omega^2\alpha$ ilişkili elemanlarının üçünden biri $\mathbb{Z}[\sqrt{-3}]$'ün içindedir.
:::

::: exercise exr:cyfd-infinitely-many {level=3}
@thm:cyfd-infinite teoremini ispatlayın. Kummer ölçütünü ve iki teoremi, hepsini ispatsız, kullanabilirsiniz.

- *Von Staudt ve Clausen.* Çift $n \geq 2$ için $B_n$'nin paydası, $p - 1 \mid n$ olan $p$ asallarının çarpımıdır.
- *Kummer denklikleri.* $p \geq 5$ bir asal olsun ve $m, n \geq 2$, $m \equiv n \not\equiv 0 \pmod{p - 1}$ olan çift sayılar olsun. O zaman $p$, $\frac{B_m}{m}$ ve $\frac{B_n}{n}$'nin paydalarını bölmez ve $\frac{B_m}{m} \equiv \frac{B_n}{n} \pmod p$ olur.

1. Çift $n \to \infty$ için $\left\lvert \frac{B_n}{n} \right\rvert$'nin sonsuza ıraksadığını göstermek için N5, @eq:gz-zeta-even eşitliğini kullanın.
2. $p_1, \dots, p_s$ düzensiz asallar olsun. $2(p_1 - 1) \cdots (p_s - 1)$'in $\left\lvert \frac{B_n}{n} \right\rvert > 1$ olan bir $n$ katını seçin ve listede olmayan düzensiz bir asal bulun.
:::

::: exercise exr:cyfd-class-number-one {level=4 source=masleymontgomery1976}
Masley ve Montgomery, $n \not\equiv 2 \pmod 4$ için $\mathbb{Z}[\zeta_n]$ halkasında tek türlü çarpanlamanın tam olarak $n = 1$ için ve şu $29$ değer için geçerli olduğunu ispatladı:
$$ \begin{gathered} 3, 4, 5, 7, 8, 9, 11, 12, 13, 15, 16, 17, 19, 20, 21, 24, 25, 27, 28, 32, \\ 33, 35, 36, 40, 44, 45, 48, 60, 84 . \end{gathered} $$

1. $23 \mid n$ ve $3 \nmid \varphi(n)$ olsun. @prop:cyfd-twenty-three önermesinin yöntemiyle $\mathbb{Z}[\zeta_n]$'de tek türlü çarpanlamanın geçerli olmadığını gösterin.
2. $\mathbb{Z}[\zeta_{47}]$'de tek türlü çarpanlamanın geçerli olmadığını gösterin. $\mathbb{Q}(\sqrt{-47})$'yi ve $\frac{9 + \sqrt{-47}}{2}$ sayısını kullanın.
3. Yöntem $\mathbb{Z}[\zeta_{31}]$ hakkında neden hiçbir şey söylemez?
4. Makaleyi [@masleymontgomery1976] okuyun ve hangi kestirimlerin yalnızca sonlu sayıda $n$ bıraktığını bulun.
:::

::: exercise exr:cyfd-compute-irregular {level=2 compute=true}
$1000$'den küçük bütün düzensiz asalları $k$ indisleriyle birlikte hesaplayın. Kaç tanedir ve hangilerinin birden çok indisi vardır? $0$, $1$, $2$ ve $3$ indisi olan asalların paylarını, ortalaması $\frac12$ olan Poisson dağılımıyla karşılaştırın.
:::

::: exercise exr:cyfd-lean {level=2 lean=true}
$x^3 + y^3 = z^3$ denkleminin $3 \nmid xyz$ olan hiçbir tam sayı çözümü olmadığını Lean'de ispatlayın. `decide`'ın her sınıfın küpünü kontrol edebildiği `ZMod 9` içinde çalışın.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

theorem first_case_three (x y z : ℤ) (h : ¬ (3 : ℤ) ∣ x * y * z) :
    x ^ 3 + y ^ 3 ≠ z ^ 3 := by
  sorry
```
:::
