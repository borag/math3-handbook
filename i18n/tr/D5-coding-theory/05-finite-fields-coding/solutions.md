---
title: "Çözümler"
source: content/D5-coding-theory/05-finite-fields-coding/solutions.md
source_hash: "9ca06309"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ffc-opening
1. $\mathbb{F}_2$ üzerinde bunlar, $\mathbb{F}_4$'ün $\mathbb{F}_2$ dışındaki iki elemanı, yani $\alpha^5$ ve $\alpha^{10}$'dur. $\mathbb{F}_4$ üzerinde ise $\mathbb{F}_4$'ün dışındaki 12 elemandır.
2. Bir cisimde sıfırdan farklı her elemanın bir tersi vardır. 256 modülünde 2 sayısının tersi yoktur, çünkü 2, 256'yı böler.
3. $\varphi(255) = 128$.
:::

::: answer chk:ffc-primitive
1. $\varphi(15)/4 = 2$ tane vardır: $x^4 + x + 1$ ve $x^4 + x^3 + 1$. $x^4 + x^3 + x^2 + x + 1$ polinomu indirgenemezdir ve ilkel değildir, çünkü $x^5 - 1$'i böler.
2. $i = 4$ için, çünkü $g^4 = -1$'dir.
3. $1$ ve $x$ durumlarının periyodu 2'dir, çünkü $x^2 = 1$'dir. $1 + x$ durumunun periyodu 1'dir, çünkü $x(1 + x) = x + 1$'dir.
:::

::: answer chk:ffc-cyclotomic
1. $\mathbb{F}_2$ üzerinde dereceler 1 ve 4'tür. $\mathbb{F}_4$ üzerinde 1, 2 ve 2'dir, çünkü 4'ün 5 modülündeki mertebesi 2'dir. $\mathbb{F}_{11}$ üzerinde beşi de 1'dir, çünkü $11 \equiv 1 \pmod 5$'tir.
2. Ancak ve ancak $q \equiv 1 \pmod n$ ise. 1'in yan kümesinin büyüklüğü yalnızca bu durumda 1'dir ve o zaman bütün yan kümelerinki de 1'dir.
:::

::: answer chk:ffc-trace
1. $\mathbb{F}_2$ üzerinde $2^7 = 128$, $\mathbb{F}_{16}$ üzerinde $16$.
2. @thm:ffc-trace-functionals teoremindeki teklik gereğince yalnızca $a = 0$ için.
3. $\operatorname{Tr}(1) = 1 + 1 = 2$ ve $\operatorname{Tr}(i) = i + i^3 = i - i = 0$.
:::

::: answer chk:ffc-fourier
1. Burada $\alpha = 1$ ve $V = v$'dir.
2. Birincisi, @thm:ffc-fourier-inverse teoreminin ispatındaki toplam gereğince, $(n, 0, \dots, 0)$'dır. İkincisi $(1, 1, \dots, 1)$'dir.
3. 5'in 15 modülündeki yan kümesi $\{5, 10\}$'dur. Demek ki $V_5 = V_{20} = V_{10}^2 = V_5^4$'tür ve $V_5$, $\mathbb{F}_4$'tedir. Ama $\alpha^4 \ne \alpha$'dır.
:::

::: answer chk:ffc-polynomials
1. $\deg t_4 = 10 - \deg r_3 = 6$.
2. Ancak ve ancak $f$'nin $\mathbb{F}_q$'da kökü yoksa.
:::

::: answer chk:ffc-package
1. $2 \cdot 3 + 1 = 7$.
2. `Of` ilkel bir polinom seçer ve AES'in polinomu ilkel değildir.
:::

## Alıştırmalar

::: solution exr:ffc-log-f8
| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $g^k$ | $1$ | $g$ | $g^2$ | $g + 1$ | $g^2 + g$ | $g^2 + g + 1$ | $g^2 + 1$ |

Çarpım $g^{6 + 4} = g^{10} = g^3 = g + 1$'dir. $g + 1 = g^3$'ün tersi $g^4 = g^2 + g$'dir.
:::

::: solution exr:ffc-cosets-nine
Yan kümeler $\{0\}$, $\{1, 2, 4, 8, 7, 5\}$ ve $\{3, 6\}$'dır. Demek ki çarpanların dereceleri 1, 6 ve 2'dir. $\alpha^3$ ve $\alpha^6$ elemanları, $x^2 + x + 1$'in $\mathbb{F}_4$'teki iki köküdür. $x^9 - 1 = (x^3 - 1)(x^6 + x^3 + 1)$'den şunu elde ederiz:
$$ x^9 - 1 = (x + 1)(x^2 + x + 1)(x^6 + x^3 + 1) . $$
2'nin 9 modülündeki mertebesi 6'dır, dolayısıyla en küçük cisim $\mathbb{F}_{64}$'tür.
:::

::: solution exr:ffc-trace-f4
$\mathbb{F}_4$'te $\operatorname{Tr}(a) = a + a^2$'dir. $0$ ve $1$ için 0, öteki iki eleman için 1'dir. $\mathbb{F}_8$'de $\operatorname{Tr}(a) = a + a^2 + a^4$'tür. Demek ki $\operatorname{Tr}(1) = 1$ ve $\operatorname{Tr}(g) = g + g^2 + (g^2 + g) = 0$'dır. O zaman $\operatorname{Tr}(g^3) = \operatorname{Tr}(g) + \operatorname{Tr}(1) = 1$'dir. Eşleniklerin izi aynıdır. Demek ki iz, $1, g^3, g^5, g^6$ için 1, $0, g, g^2, g^4$ için 0'dır.
:::

::: solution exr:ffc-primitive-three
Burada $N = 8$'dir ve asal çarpanı yalnızca 2'dir. Demek ki $f$, ancak ve ancak $f$ modülünde $x^8 = 1$ ve $x^4 \ne 1$ ise ilkeldir. Böyle $\varphi(8)/2 = 2$ polinom vardır. $x^2 + x + 2$ modülünde $x^2 = 2x + 1$ ve $x^4 = 4x^2 + 4x + 1 = x^2 + x + 1 = 2$'dir. $x^2 + 2x + 2$ modülünde $x^2 = x + 1$ ve $x^4 = x^2 + 2x + 1 = 2$'dir. İki durumda da $x^8 = 4 = 1$'dir. Demek ki aranan iki polinom bunlardır. Üçüncü indirgenemez polinom olan $x^2 + 1$, $x^4 = 1$ verir.
:::

::: solution exr:ffc-primitive-mersenne
$2^1 - 1$ asal olmadığı için $m \ge 2$'dir. $f$, derecesi $m$ olan indirgenemez bir polinom olsun. $\mathbb{F}_{2^m}$'deki kökleri 0 ya da 1 değildir, dolayısıyla mertebeleri $2^m - 1$ asalını böler ve 1 değildir. Demek ki her kök bir üreteçtir. $m = 11$ için $(2^{11} - 2)/11 = 186$ indirgenemez polinom ve $\varphi(23 \cdot 89)/11 = 22 \cdot 88/11 = 176$ ilkel polinom vardır.
:::

::: solution exr:ffc-coset-count
$s$ kalanlarını $d = n/\gcd(n, s)$'ye göre sınıflandırın. $n$'nin her $d$ böleni için $\varphi(d)$ kalan vardır; bunlar, $t$ ile $d$ aralarında asal olmak üzere, $s = (n/d)t$'lerdir. $q$ ile çarpma $d$'yi değiştirmez. @prop:ffc-coset-degree gereğince bu kalanların her biri, büyüklüğü $e_d$ olan bir yan kümededir. Demek ki $\varphi(d)/e_d$ yan küme oluştururlar.

$n = 63$ için $1, 3, 7, 9, 21, 63$ bölenleri $1/1 + 2/2 + 6/3 + 6/6 + 12/6 + 36/6 = 13$ çarpan verir.
:::

::: solution exr:ffc-trace-kernel
$\lambda(b) = b^q - b$ olsun. Bu dönüşüm $\mathbb{F}_q$-doğrusaldır ve çekirdeği $\mathbb{F}_q$'dur, dolayısıyla görüntüsünün boyutu $m - 1$'dir. $\operatorname{Tr}(b^q) = \operatorname{Tr}(b)$ olduğu için görüntü, izin çekirdeğinin içindedir. Bu çekirdeğin boyutu da $m - 1$'dir, dolayısıyla ikisi eşittir. $q = 2$ için $b$, ancak ve ancak $c = b^2 - b$ ise $x^2 + x + c$'nin bir köküdür.
:::

::: solution exr:ffc-reciprocal
$f$ bir $g$ üretecinin minimal polinomuysa $f^{*}$, derecesi $m$ olan monik bir polinomdur ve bir kökü, yine bir üreteç olan $g^{-1}$'dir. @eq:ffc-minpoly gereğince bu kökün minimal polinomunun derecesi $m$'dir, dolayısıyla minimal polinom $f^{*}$'dır. $(f^{*})^{*} = f$ olduğu için karşıtı da elde edilir.

@eq:ffc-recurrence bağıntısını $u_t$ için çözün. $f_0 u_t = -f_1 u_{t+1} - \dots - f_{m-1} u_{t+m-1} - u_{t+m}$ olur. Demek ki geriye doğru okunan dizi $f^{*}$'ın indirgeme bağıntısını sağlar.

$f = f^{*}$ ise bir $0 \le i < m$ için $g^{-1} = g^{2^i}$'dir. Demek ki $2^m - 1$, $2^i + 1 \le 2^{m-1} + 1$ sayısını böler. $m \ge 3$ için bu olanaksızdır, çünkü $2^{m-1} + 1 < 2^m - 1$'dir. Demek ki ilkel polinomlar $\{f, f^{*}\}$ çiftlerini oluşturur.
:::

::: solution exr:ffc-fourier-product
@thm:ffc-fourier-inverse gereğince $u_i = \frac{1}{n} \sum_k U_k \alpha^{-ik}$'dır. Demek ki $(u_i v_i)$ kelimesinin dönüşümünün bileşeni şudur:
$$ \sum_i u_i v_i \alpha^{ij} = \frac{1}{n} \sum_k U_k \sum_i v_i \alpha^{i(j-k)} = \frac{1}{n} \sum_k U_k V_{j-k} . $$
$V$'nin dönüşümünün $i$'deki bileşeni, indisler $n$ modülünde olmak üzere, $\sum_j V_j \alpha^{ij} = n v_{-i}$'dir.
:::

::: solution exr:ffc-m-sequence
$R = \mathbb{F}_2[x]/(f)$ olsun ve $\lambda \colon R \to \mathbb{F}_2$, $0 \le t < m$ için $\lambda(x^t) = u_t$ olan doğrusal dönüşüm olsun. $\lambda(x^t)$ dizisi de @eq:ffc-recurrence bağıntısını sağlar, dolayısıyla bütün $t$'ler için $\lambda(x^t) = u_t$'dir. $u$, 0 olmadığı için $\lambda \ne 0$'dır. Bir periyotta $x^t$, $R$'nin sıfırdan farklı bütün elemanlarını tarar. $\lambda$'nın çekirdeğinin $2^{m-1}$ elemanı vardır, dolayısıyla $\lambda$ öteki $2^{m-1}$ elemanda 1'dir.
:::

::: solution exr:ffc-repeated-roots
Karakteristik $p$ iken $x^n - 1 = (x^{n'} - 1)^{p^a}$'dır. $s$, $q$'nun $n'$ modülündeki siklotomik yan kümelerinin sayısı olsun. @thm:ffc-xn-factor gereğince $x^{n'} - 1$, birbirinden farklı $s$ indirgenemez polinomun çarpımıdır, dolayısıyla her biri $x^n - 1$'de tam olarak $p^a$ kez geçer. Tek türlü çarpanlara ayrılış gereğince monik bir bölende her birinin $0$'dan $p^a$'ya kadar bir üssü vardır. Demek ki $(p^a + 1)^s$ bölen vardır. $n = 14 = 2 \cdot 7$ ve $q = 2$ için $s = 3$'tür. Demek ki $x^{14} - 1 = (x + 1)^2 (x^3 + x + 1)^2 (x^3 + x^2 + 1)^2$'dir ve $3^3 = 27$ böleni vardır.
:::

::: solution exr:ffc-dual-power-basis
$0 \le j < m$ için $\alpha_j = \alpha^{q^j}$, $f$'nin kökleri olsun. Bunlar birbirinden farklıdır, dolayısıyla $f'(\alpha_j) = \prod_{l \ne j} (\alpha_j - \alpha_l) \ne 0$'dır. $0 \le k < m$ için şunu ele alın:
$$ P(x) = \sum_{j=0}^{m-1} \frac{\alpha_j^k}{f'(\alpha_j)} \cdot \frac{f(x)}{x - \alpha_j} . $$
Derecesi $m$'den küçüktür ve $\alpha_j$'deki değeri $\alpha_j^k$'dır. @prop:dual-lagrange gereğince $P = x^k$'dır.

$a \mapsto a^{q^j}$ dönüşümü $f$'nin katsayılarını sabit bırakır. Demek ki $b_i$'yi, $f(x)/(x - \alpha_j)$'deki $x^i$'nin katsayısına, $\alpha^k b_i/f'(\alpha)$'yı ise $j$. toplanandaki $x^i$'nin katsayısına gönderir. Demek ki $\operatorname{Tr}(\alpha^k b_i/f'(\alpha))$, $x^k$'daki $x^i$'nin katsayısıdır. $i = k$ için 1, öteki durumlarda 0'dır.

$\mathbb{F}_4$ için $f = x^2 + x + 1$, $f' = 1$ ve $f(x)/(x - \alpha) = x + \alpha + 1$'dir. Dual taban, @ex:ffc-dual-f4 örneğindeki gibi, $\alpha + 1, 1$'dir.
:::

::: solution exr:ffc-idempotents
$V$, $v$'nin $\mathbb{F}_{2^m}$ cismindeki dönüşümü olsun; $m$, 2'nin $n$ modülündeki mertebesidir. @prop:ffc-convolution ve @thm:ffc-fourier-inverse gereğince $v * v = v$, bütün $j$'ler için $V_j^2 = V_j$ demektir, dolayısıyla bütün $V_j$'ler 0 ya da 1'dir. @prop:ffc-conjugate-spectrum gereğince $v$, ancak ve ancak $V_{2j} = V_j^2$ ise $\mathbb{F}_2$ üzerinde bir kelimedir. 0 ve 1 değerleri için bu, $V$'nin her yan küme üzerinde sabit olduğunu söyler. Demek ki $2^s$ seçenek vardır.

Kelimelerin kendileri için: $\mathbb{F}_2$ üzerinde $v(x)^2 = v(x^2)$'dir. Demek ki $v * v = v$, bütün $i$'ler için $v_{2i} = v_i$ olduğunu söyler ve $v$ de yan kümeler üzerinde sabittir. $n = 7$ için bunlar, 1'leri $\{0\}$'da, $\{1, 2, 4\}$'te ve $\{3, 5, 6\}$'da olan kelimelerin 8 toplamıdır.
:::

::: hint exr:ffc-zech-large
1. Karakteristik 2 iken $1 + (1 + g^i) = g^i$ birinci kuralı, $(1 + g^i)^2 = 1 + g^{2i}$ ikinciyi verir. Üçüncüsü için $1 + g^i$'yi $g^i$'ye bölün.
2. $g^{10} = g^4 + 1$ ve $g^8 = g^3 \cdot g^5 = g^5 + g^3 = g^3 + g^2 + 1$'dir. Demek ki $g^{18} = (g^4 + 1)(g^3 + g^2 + 1) = g + 1$'dir. İkiye katlamayla $i \ne 0$ olan 30 kalan, $1, 3, 5, 7, 11, 15$'in altı yan kümesini oluşturur ve her birinde bir değer yeter. $Z(1) = 18$ değeri, 5'in yan kümesinde $Z(18) = 1$'i ve 15'inkinde $Z(30) = 17$'yi verir. O zaman $Z(17) = 30$, 3'ün yan kümesinde, $Z(14) = Z(17) - 17 = 13$, 7'ninkinde ve $Z(13) = 14$, 11'inkindedir. $3 \equiv 2 \cdot 17$ olduğu için $Z(3) = 2 Z(17) = 60 \equiv 29$'dur.
3. `examples/D5/gf` içindeki `TestZechClasses`'ın bulduğu gibi, sınıfların sayıları 4, 8 ve 31'dir.
:::

::: solution exr:ffc-degree-eight
`examples/D5/gf` içindeki `TestDegreeEight`, derecesi 8 olan 256 monik polinomu tarar, `Irreducible` ile indirgenemez olanları tutar ve `OrderOfX` değerlerini sayar. Mertebeler 16 polinom için 255, 8 polinom için 85, 4 polinom için 51 ve 2 polinom için 17'dir. Bu $d$ mertebelerinin her biri için sayı $\varphi(d)/8$'dir, çünkü 2'nin $d$ modülündeki mertebesi 8'dir.
:::

::: solution exr:ffc-lean-pow-card
```lean
import Mathlib.FieldTheory.Finite.Basic

/-- Every element of a finite field with q elements satisfies a ^ q = a. -/
example {K : Type*} [Field K] [Fintype K] (a : K) : a ^ Fintype.card K = a :=
  FiniteField.pow_card a

/-- The same from a ^ (q - 1) = 1 for a ≠ 0. -/
example {K : Type*} [Field K] [Fintype K] (a : K) : a ^ Fintype.card K = a := by
  rcases eq_or_ne a 0 with rfl | ha
  · exact zero_pow Fintype.card_ne_zero
  · have h : Fintype.card K = Fintype.card K - 1 + 1 :=
      (Nat.sub_add_cancel Fintype.card_pos).symm
    rw [h, pow_succ, FiniteField.pow_card_sub_one_eq_one a ha, one_mul]
```
:::
