---
title: Uygulamada hata sınırları
source: content/N1-calculus/09-taylor/03-tay-bounds.md
source_hash: "ec852bf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@cor:tay-bound, bir Taylor polinomunu garantili hatası olan bir hesaplamaya dönüştürür. İki şeye ihtiyacımız var: $a$ ile $x$ arasında $f^{(n+1)}$ için bir $M$ sınırı ve $T_n(x)$'in aritmetiği. Bu kısım üç örnek verir.

::: example ex:tay-e-digits ($e$'nin basamakları)
$s_n = \sum_{k=0}^{n} 1/k!$ olsun. $x = 1$ ile @ex:tay-exp-remainder gereğince öyle bir $\xi \in (0, 1)$ vardır ki
$$ e - s_n = \frac{\exp(\xi)}{(n+1)!} . $$
$\exp$'in monotonluğu ve @eq:cpl-e-bounds gereğince $1 < \exp(\xi) < e < 3$ olduğundan şunu elde ederiz:
$$ \frac{1}{(n+1)!} < e - s_n < \frac{3}{(n+1)!} . $$ {#eq:tay-e-error}
Tablo $s_n$ değerlerini ve üst sınırı gösteriyor. $n = 10$ için sınır $10^{-7}$'den küçüktür, bu yüzden $e = 2.7182818\ldots$ değeri yedi doğru ondalık basamakla bilinir.

| $n$ | $s_n$ | $3/(n+1)!$ |
|---|---|---|
| 5 | 2.716666666666667 | $4.2 \times 10^{-3}$ |
| 10 | 2.718281801146385 | $7.5 \times 10^{-8}$ |
| 15 | 2.718281828458994 | $1.4 \times 10^{-13}$ |
| 20 | 2.718281828459045 | $5.9 \times 10^{-20}$ |

@eq:tay-e-error içindeki alt sınır, her $n$ için $e \ne s_n$ olduğunu gösterir. @exr:tay-e-irrational bunu $e$'nin irrasyonel olduğunun ispatına dönüştürür.
:::

::: example ex:tay-sqrt (Elle bir karekök)
$\sqrt{1.1}$ değerini hesaplamak için $f(x) = \sqrt{1 + x}$ alın ve @ex:tay-polynomials içinden $T_2(x) = 1 + x/2 - x^2/8$ polinomunu kullanın. O zaman $T_2(0.1) = 1 + 0.05 - 0.00125 = 1.04875$ olur. Üçüncü türev $f'''(t) = \tfrac38 (1 + t)^{-5/2}$ ifadesidir ve $t \ge 0$ için en çok $\tfrac38$'tür. $n = 2$ ile @cor:tay-bound gereğince şu eşitsizlik geçerlidir:
$$ 0 < \sqrt{1.1} - 1.04875 \le \frac{3/8}{3!} (0.1)^3 = \frac{0.001}{16} = 6.25 \times 10^{-5} . $$
$f''' > 0$ olduğundan kalan pozitiftir. Gerçek değer $\sqrt{1.1} = 1.0488088\ldots$ ve gerçek hata $5.88 \times 10^{-5}$'tir, yani sınıra yakındır. @fig:tay-sqrt, daha geniş bir aralıkta $T_1$, $T_2$ ve $T_3$ polinomlarını gösteriyor. Bunlar 0 yakınında iyi, $-1$ yakınında ise kötüdür. Orada $f$'nin türevleri sınırlı değildir.
:::

::: figure fig:tay-sqrt {fig=n1-taylor-sqrt width=0.8}
$\sqrt{1 + x}$ fonksiyonunun $(-1, 3]$ üzerindeki grafiği mürekkeple, 0 noktasındaki Taylor polinomları $T_1$, $T_2$ ve $T_3$ ise renkle çizilmiştir. Polinomlar 0 yakınında fonksiyonla örtüşür. $x = -1$ noktasında fonksiyonun düşey bir teğeti vardır ve hiçbir polinom orada onu izleyemez.
:::

Kalanın işareti çoğu zaman büyüklüğü kadar işe yarar. $\sqrt{1 + x}$ için $f'' < 0$ olduğundan $R_1$ kalanı negatiftir. Bu, $x > -1$ için $\sqrt{1 + x} \le 1 + x/2$ eşitsizliğini verir: grafik, her içbükey fonksiyonda olduğu gibi teğet doğrusunun altında kalır.

::: example ex:tay-sin-band (Sinüsün çevresinde bir şerit)
0 noktasında $\sin$ için $T_3 = T_4$ olduğundan 4. mertebeden kalanı kullanabiliriz. Beşinci türev $\cos$ fonksiyonudur ve $|\cos| \le 1$ olduğundan $n = 4$ ile @cor:tay-bound şunu verir:
$$ \Big| \sin x - \Big(x - \frac{x^3}{6}\Big) \Big| \le \frac{|x|^5}{120} \quad \text{şu gerçek sayıların her biri için: } x . $$ {#eq:tay-sin-band}
Yani $\sin$ fonksiyonunun grafiği, @fig:tay-remainder-band içindeki gibi $T_3(x) - |x|^5/120$ ile $T_3(x) + |x|^5/120$ arasındaki şeridin içinde kalır. Şerit 0 yakınında dar, 0'dan uzakta geniştir. $x = 1$ için bu, $\sin 1 = 0.8333\ldots$ değerini en çok $1/120 < 0.0084$ hatayla verir. Gerçek değer $\sin 1 = 0.84147\ldots$'dir.
:::

::: figure fig:tay-remainder-band {fig=n1-remainder-band width=0.8}
$\sin$ fonksiyonunun grafiği mürekkeple, $T_3(x) - |x|^5/120$ ile $T_3(x) + |x|^5/120$ arasındaki gölgeli şeridin içinde çizilmiştir. Kesikli eğri $T_3$'tür. Şerit, hata sınırının küçük olduğu 0 yakınında dardır.
:::

@cor:tay-bound içindeki sınır, yalnızca $|f^{(n+1)}|$ değeri $M$ yakınında kaldığında keskindir. $f^{(n+1)}$ aralığın büyük bölümünde $M$'den çok daha küçükse, gerçek hata sınırdan küçüktür.

::: check chk:tay-bounds
1. @eq:tay-e-error içinde hatanın $10^{-12}$'den küçük olması için $n$ ne kadar büyük olmalıdır?
2. $\sqrt{1 + x}$ fonksiyonunun 0 noktasındaki $T_1$ polinomunu kullanarak $\sqrt{1.02}$ değerini tahmin edin ve hatayı sınırlayın.
3. @eq:tay-sin-band, $x = 10$ için ne verir? Bu neden işe yaramaz?
:::
