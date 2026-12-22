---
title: Çözümler
source: content/N1-calculus/09-taylor/solutions.md
source_hash: "b3d463fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tay-polynomial
1. $f(x) = x^3 - 2x$ ve $h = x - 2$ olsun. O zaman $f(2) = 4$, $f'(2) = 3 \cdot 4 - 2 = 10$, $f''(2) = 12$ ve $f''' = 6$ olur. Böylece $T_3 = 4 + 10h + 6h^2 + h^3$ bulunur ve bu, @ex:tay-polynomials gereğince $f$'nin kendisidir.
2. $1/x$ fonksiyonunun 1 noktasındaki türevleri $1$, $-1$ ve $2$'dir. Böylece $T_2(x) = 1 - (x - 1) + (x - 1)^2$ olur.
3. $\cos$ için $T_4(x) = 1 - x^2/2 + x^4/24$. $1/(1 - x)$ için $T_4(x) = 1 + x + x^2 + x^3 + x^4$.
:::

::: answer chk:tay-remainder
1. Burada $f''(t) = 2/(1 - t)^3$ olduğundan @eq:tay-lagrange, 0 ile $x$ arasında bir $\xi$ için $R_1(x) = x^2/(1 - \xi)^3$ verir. Tam kalan $x^2/(1 - x)$'tir. Dolayısıyla $(1 - \xi)^3 = 1 - x$ ve $\xi = 1 - \sqrt[3]{1 - x}$ olur.
2. $T_3 = T_4$ olduğundan $n = 4$ ile @cor:tay-bound kullanılabilir. Beşinci türev $\cos$'tür ve $|\cos| \le 1$'dir. Böylece hata $[-1, 1]$ üzerinde en çok $|x|^5/120 \le 1/120$ olur.
3. O zaman $f^{(n+1)} = 0$, dolayısıyla $R_n = 0$ ve $f = T_n$ olur. Bu, @ex:tay-polynomials ile uyumludur.
:::

::: answer chk:tay-bounds
1. $3/(n+1)! < 10^{-12}$ olmalı. $n = 14$ için sınır $2.3 \times 10^{-12}$, $n = 15$ için $1.4 \times 10^{-13}$'tür. Demek ki $n = 15$.
2. $T_1(0.02) = 1.01$. İkinci türev $-\tfrac14 (1 + t)^{-3/2}$'dir ve $t \ge 0$ için mutlak değeri en çok $\tfrac14$'dir. Böylece hata en çok $\tfrac18 (0.02)^2 = 5 \times 10^{-5}$ olur ve $\sqrt{1.02} < 1.01$ bulunur. Gerçek değer $1.0099505\ldots$'tir.
3. En çok $10^5/120 > 833$ hata verir. Bu doğrudur ama işe yaramaz, çünkü $|\sin 10| \le 1$ ve $T_3(10) = 10 - 1000/6 < -156$'dır. $T_3$ polinomu yalnızca 0 yakınında iyi bir yaklaşımdır.
:::

::: answer chk:tay-extrema
1. $f'(x) = 4x^3 - 4x = 4x(x - 1)(x + 1)$ ve $f''(x) = 12x^2 - 4$. $f''(0) = -4$ olduğundan 0'da yerel maksimum vardır. $f''(\pm 1) = 8$ olduğundan $-1$ ve 1'de yerel minimum vardır.
2. $\cos 0 = 1$, $\cos'(0) = -\sin 0 = 0$ ve $\cos''(0) = -1 \ne 0$. Demek ki temas mertebesi 1'dir.
3. Örneğin @fig:tay-second-derivative-test içindeki gibi $-x^4$.
:::

::: answer chk:tay-little-o
1. İkisi de evet. $|x^2 \sin(1/x)| \le x^2$ olduğundan $x$'e oranı en çok $|x|$'tir ve bu 0'a yakınsar; $x^2$'ye oranı ise 1 ile sınırlıdır.
2. $(1 + x)^2/(1 - x) = (1 + 2x + x^2)\big(1 + x + x^2 + o(x^2)\big) = 1 + 3x + 4x^2 + o(x^2)$. Böylece $T_2 = 1 + 3x + 4x^2$.
3. $1/(1 - x) - 1 - x = x^2/(1 - x)$ olduğundan oran $1/(1 - x)$'tir ve limit 1'dir.
:::

::: answer chk:tay-flat
1. $p_1(u) = 2u^3$ ve $p_2(u) = 2u^3 \cdot 2u^3 - u^2 \cdot 6u^2 = 4u^6 - 6u^4$. Böylece $f''(x) = (4x^{-6} - 6x^{-4}) \exp(-1/x^2)$.
2. Hayır. $\exp(-1/x^2)$ fonksiyonunun 0'daki türevleri 0'dır, dolayısıyla $g$'nin 0'daki Taylor serisi $\exp$'in Taylor serisidir. $x = 1$ için bu seri $e$'ye yakınsar ama $g(1) = e + 1/e$'dir.
3. Burada her $n$ için $R_n(x) = f(x)$'tir ve bu, $x \ne 0$ için sabit bir pozitif sayıdır. Bu yüzden $R_n(x)$ için hiçbir sınır 0'a yakınsayamaz. $f$'nin 0 yakınındaki türevleri $n$ ile o kadar hızlı büyür ki $M/(n+1)!$ 0'a yakınsamaz.
:::

## Alıştırmalar

::: solution exr:tay-polynomial-practice
$h = x - a$ olsun:

1. $x^4$ fonksiyonunun 1'deki türevleri $1, 4, 12, 24$'tür, dolayısıyla $T_3 = 1 + 4h + 6h^2 + 4h^3$.
2. $1/x$ fonksiyonunun 1'deki türevleri $1, -1, 2, -6$'dır, dolayısıyla $T_3 = 1 - h + h^2 - h^3$.
3. $\sqrt x$ fonksiyonunun 4'teki türevleri $2$, $\tfrac14$, $-\tfrac1{32}$ ve $\tfrac{3}{256}$'tür. Böylece $T_3 = 2 + \tfrac14 h - \tfrac1{64} h^2 + \tfrac1{512} h^3$.
4. Tümevarımla $f^{(k)}(x) = (-1)^k (k + 1)!\, (1 + x)^{-k-2}$, dolayısıyla $f^{(k)}(0)/k! = (-1)^k (k + 1)$ ve $T_3 = 1 - 2x + 3x^2 - 4x^3$.
:::

::: solution exr:tay-cbrt-bound
1. $f(x) = (1 + x)^{1/3}$ olsun. O zaman $f'(0) = \tfrac13$, $f''(0) = -\tfrac29$ ve $T_2(x) = 1 + x/3 - x^2/9$.
2. $f'''(t) = \tfrac{10}{27} (1 + t)^{-8/3}$ ve bu, $t \ge 0$ için en çok $\tfrac{10}{27}$'dur. Böylece hata en çok $\tfrac{10}{27 \cdot 6} (0.1)^3 = \tfrac{5}{81} \times 10^{-3} < 6.2 \times 10^{-5}$ olur.
3. $T_2(0.1) = 1.0322222\ldots$ ve gerçek hata $5.79 \times 10^{-5}$'tir, yani sınırdan biraz küçüktür.
:::

::: solution exr:tay-second-test-practice
1. $f'(x) = 4x^3 - 12x^2 + 8x = 4x(x - 1)(x - 2)$ ve $f''(x) = 12x^2 - 24x + 8$. Buradan $f''(0) = 8$, $f''(1) = -4$ ve $f''(2) = 8$ bulunur: 0 ve 2'de yerel minimum, 1'de yerel maksimum. Nitekim $f(x) = x^2 (x - 2)^2 \ge 0$'dır.
2. @ex:tay-second-test içindeki gibi: $-1$'de yerel maksimum, 1'de yerel minimum.
3. Tek kritik nokta 0'dır ve $f''(0) = 0$ olduğundan test cevap vermez. Fonksiyon kesin artandır, dolayısıyla 0 bir ekstremum değildir.
4. Yine $f''(0) = 0$ ve test cevap vermez. Burada 0 bir minimumdur, çünkü $x^4 \ge 0$.
:::

::: solution exr:tay-o-practice
1. Doğru: $(x^3 + x^4)/x^2 = x + x^2 \to 0$.
2. Yanlış: $x^2/x^3 = 1/x$, 0 yakınında sınırlı değildir.
3. Doğru: $|x| \le \tfrac12$ için $|1/(1 + x)| \le 2$.
4. Doğru: $|x|^{3/2}/|x| = |x|^{1/2} \to 0$.
5. Genel olarak yanlış. $|x|^{5/2}$ fonksiyonu $o(x^2)$'dir ama $o(x^3)$ değildir. Doğru kural $o(x^2) + o(x^3) = o(x^2)$'dir.
:::

::: solution exr:tay-sin-cubic
1. $\sin$ fonksiyonunun 0'daki Taylor polinomları $T_3 = T_4 = x - x^3/6$ eşitliğini sağlar ve beşinci türev $\cos$'tür, $|\cos| \le 1$. $n = 4$ ile @cor:tay-bound gereğince hata en çok $|x|^5/120 \le 0.5^5/120 = 2.604 \times 10^{-4}$ olur.
2. $T_3(0.5) = 0.4791667$, dolayısıyla gerçek hata $2.589 \times 10^{-4}$'tür. $\cos$ fonksiyonu $[0, 0.5]$ üzerinde 1'e yakın olduğundan sınır yakındır.
3. 4\. dereceden terim 0'dır, dolayısıyla $T_3 = T_4$ ve $R_4$'ü kullanabiliriz. Dördüncü türev için $|\sin| \le 1$ sınırıyla $R_3$ kalanı yalnızca $0.5^4/24 = 2.6 \times 10^{-3}$ verir, yani on kat fazla.
:::

::: solution exr:tay-limits
1. $\sin x = x - x^3/6 + o(x^3)$ olduğundan oran $-\tfrac16 + o(x^3)/x^3 \to -\tfrac16$ olur.
2. $\cos x = 1 - x^2/2 + o(x^2)$ olduğundan limit $\tfrac12$'dir.
3. $\exp(x) = 1 + x + x^2/2 + o(x^2)$ olduğundan limit $\tfrac12$'dir.
4. @exr:tay-cbrt-bound gereğince $\sqrt[3]{1 + x} = 1 + x/3 - x^2/9 + o(x^2)$ olduğundan limit $-\tfrac19$'dir.
:::

::: solution exr:tay-derivatives-from-series
1. $m = 5$ ile @ex:tay-uniqueness gereğince $T_{11} = 1 - x^2 + x^4 - x^6 + x^8 - x^{10}$. $x^{10}$ katsayısı $f^{(10)}(0)/10! = -1$ olduğundan $f^{(10)}(0) = -10! = -3\,628\,800$. $x^{11}$ katsayısı 0'dır, dolayısıyla $f^{(11)}(0) = 0$.
2. Geometrik toplamda $u = x^3$ alırsak $g(x) = x^2 + x^5 + x^8 + x^{11}/(1 - x^3)$ olur. Son terim $o(x^9)$'dur, dolayısıyla @prop:taylor-uniqueness gereğince $T_9 = x^2 + x^5 + x^8$. $x^8$ katsayısı 1 olduğundan $g^{(8)}(0) = 8! = 40\,320$.
:::

::: solution exr:tay-inequalities
1. $n = 1$ ile 0'da @thm:taylor-lagrange gereğince $\exp(x) = 1 + x + \exp(\xi) x^2/2$. Son terim $x \ne 0$ için pozitiftir.
2. 0'da $\cos$ için $n = 1$ ile $\cos x = 1 - \cos(\xi) x^2/2$. $\cos \xi \le 1$ olduğundan bu, en az $1 - x^2/2$'dir.
3. 0'da $\sin$ için $n = 2$ ile $T_2(x) = x$ ve üçüncü türev $-\cos$'tür. Böylece $\sin x = x - \cos(\xi) x^3/6 \ge x - x^3/6$ olur ($x \ge 0$ için), çünkü $\cos \xi \le 1$.
:::

::: solution exr:tay-compute-e
Python ile:

```python
from fractions import Fraction
from math import factorial

n = 0
while Fraction(3, factorial(n + 1)) >= Fraction(1, 10**51):
    n += 1
s = sum(Fraction(1, factorial(k)) for k in range(n + 1))
hi = s + Fraction(3, factorial(n + 1))
digits = lambda q: str(q.numerator * 10**55 // q.denominator)
print(n, digits(s), digits(hi))
```

Döngü $n = 42$'de durur. İki sayı ilk 51 ondalık basamakta uyuşur, dolayısıyla şunu buluruz:
$$ e = 2.71828182845904523536028747135266249775724709369995\ldots $$
Bu 50 ondalık basamak ispatlanmıştır. Madde 4 için: $10^{-50}$'den küçük bir hata, 50. basamaktan sonraki basamaklar $000\ldots$ ya da $999\ldots$'a yakınsa 50. basamağı belirlemez. $n = 41$ ile alt ve üst sınır 50. basamakta farklıdır. Bu yüzden iki sınırın basamakları paylaştığını kontrol etmeliyiz.
:::

::: hint exr:tay-higher-test
@thm:taylor-peano gereğince $f(x) - f(c) = \big(f^{(n)}(c)/n!\big) (x - c)^n + o\big((x - c)^n\big)$. $\delta$'yı, $o\big((x - c)^n\big)$ teriminin mutlak değerce ilk terimin yarısından küçük olacağı biçimde seçin. O zaman $0 < |x - c| < \delta$ için $f(x) - f(c)$, $f^{(n)}(c) (x - c)^n$ ile aynı işarete sahiptir. Madde 4 için: $x^5 - x^4$ fonksiyonunda $f^{(4)}(0) = -24$ olduğundan yerel maksimum vardır; $x^3 + x^5$ fonksiyonunda $f'''(0) = 6$ olduğundan ekstremum yoktur.
:::

::: hint exr:tay-e-irrational
1 için, $k \le n$ iken $n!/k!$ bir tam sayıdır. 2 için @eq:tay-e-error eşitsizliğini $n!$ ile çarpın. 3 için, $q \le n$ olduğundan $n!\, e = n!\, p/q$ bir tam sayıdır. Dolayısıyla $n!(e - s_n)$, $(0, 3/(n + 1))$ aralığında bir tam sayıdır ve $n \ge 2$ için $3/(n + 1) \le 1$'dir.
:::

::: hint exr:tay-log-series
2 için Lagrange biçimi $|R_n(x)| = |x|^{n+1}/\big((n + 1)(1 + \xi)^{n+1}\big) \le 1/(n + 1)$ verir. 3 için $\xi$ noktası $-0.9$ yakınında olabilir ve o zaman sınır yaklaşık $9^{n+1}/(n + 1)$ olur. 4 için Cauchy biçimi, $x < \xi < 0$ olmak üzere $|R_n(x)| = |x| \big((\xi - x)/(1 + \xi)\big)^n/(1 + \xi)$ verir. $(\xi - x)/(1 + \xi) \le |x|$ olduğunu gösterin ve $1 + \xi > 1 + x$ eşitsizliğini kullanın.
:::

::: hint exr:tay-bump
1 için, $x > 0$ iken $g^{(k)}(x) = q_k(1/x) \exp(-1/x)$ olduğunu ($q_k$ polinomlar) tümevarımla gösterin ve $s = 1/x$ ile $\exp(s) > s^m/m!$ eşitsizliğini kullanın. $x < 0$ için bütün türevler 0'dır. 2 için çarpım kuralını ve zincir kuralını kullanın. 3 için payda her yerde pozitiftir, çünkü $x > 0$ ya da $1 - x > 0$. Bölüm kuralını kullanın.
:::

::: hint exr:tay-borel
$H$, @exr:tay-bump içindeki fonksiyon olsun ve $\varphi(x) = H(2 - 2|x|)$ alın. O zaman $\varphi$ pürüzsüzdür, $[-\tfrac12, \tfrac12]$ üzerinde $\varphi = 1$'dir ve $(-1, 1)$ dışında $\varphi = 0$'dır. $f_k(x) = a_k \varphi(\lambda_k x) x^k/k!$ olsun. O zaman $f_k^{(j)}(0)$, $j = k$ için $a_k$, $j \ne k$ için 0'dır. $\lambda_k$'yı, bütün $x$ ve bütün $j < k$ için $|f_k^{(j)}(x)| \le 2^{-k}$ olacak kadar büyük seçin. O zaman $f = \sum_k f_k$ ve türevlerinin serileri düzgün yakınsar. Bölüm 14, $f$'nin pürüzsüz olduğunu ve terim terim türev alabileceğimizi gösterir.
:::
