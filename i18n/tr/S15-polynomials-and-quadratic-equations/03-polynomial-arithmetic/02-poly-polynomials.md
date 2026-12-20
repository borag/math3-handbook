---
title: Polinomlar
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/02-poly-polynomials.md
source_hash: "f6105e73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki kutuya dönelim. Kutunun hacmi $V = x(30 - 2x)(20 - 2x)$ cm³'tür ve Kısım 4'te bu çarpımın $4x^3 - 100x^2 + 600x$ olduğunu ispatlayacağız. İkinci biçim üç [[monomial|tek terimli]]nin toplamıdır. Her $x$ kesimi için hacmi iki biçimden biriyle hesaplayabiliriz. Tablo, 0'dan 10'a kadar doğal sayı olan $x$ değerleri için hacimleri verir.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $V$ | 0 | 504 | 832 | 1008 | 1056 | 1000 | 864 | 672 | 448 | 216 | 0 |

Hacim 0'dan başlayarak artar, $x = 4$ yakınında en yüksek değerine ulaşır ve $x = 10$'da yeniden 0'a düşer. @fig:poly-volume tablodaki noktaları ve bu noktalardan geçen eğriyi gösterir. En iyi kesim 4 cm'den biraz azdır: $x = 3.9$ için hacim yaklaşık $1056.3$ cm³'tür, yani $1056$'dan biraz fazladır. En iyi kesimi tam olarak bulmak için analiz gerekir; analiz sonraki bir ciltte gelir. İkinci dereceden polinomlar için Bölüm 10 en büyük değeri yalnızca cebirle bulur.

::: figure fig:poly-volume {fig=s15-poly-volume width=0.85}
Kutunun $0 \le x \le 10$ için hacmi $V = 4x^3 - 100x^2 + 600x$. Noktalar tablodaki değerlerdir. En yüksek nokta $x = 4$'tedir ve eğrinin tepesi bunun biraz solunda, $x = 3.9$ yakınındadır.
:::

## Polinomlar

::: definition def:poly-polynomial (Polinom)
$x$ harfi cinsinden bir **polinom**, $x$ cinsinden tek terimlilerin toplamıdır. Bu tek terimliler polinomun *terimleri*dir. Tek başına bir tek terimli, bir terimi olan bir polinomdur.
:::

Yani $4x^3 - 100x^2 + 600x$, $x^2 + 1$, $\frac{1}{2}x - 3$, $5x^4$ ve 7 sayısı polinomlardır. $x^2 - 3x$ gibi bir fark da bir toplamdır: $x^2 - 3x = x^2 + (-3x)$. Bu yüzden bir terimin önündeki işaret o terime aittir. $x^2 - 3x + 2$ polinomunun terimleri $x^2$, $-3x$ ve $2$'dir.

::: example ex:poly-not-polynomial
Bu ifadeler polinom değildir.

(a) $x^2 + \dfrac{1}{x}$. $\frac{1}{x} = x^{-1}$ terimi bir tek terimli değildir.

(b) $\sqrt{x} + 1$. $\sqrt{x}$ terimi bir tek terimli değildir (@ex:poly-not-monomial).

Ama $\frac{x^2 + 2x}{3} = \frac{1}{3}x^2 + \frac{2}{3}x$ bir polinomdur. Bir sayıya bölmek, bir sayıyla çarpmaktır. Yalnızca paydada harf bulunmasına izin verilmez.
:::

@fig:poly-tiles bir polinomu karolarla gösterir. Kenarı $x$ olan büyük bir karenin alanı $x^2$, kenarları $x$ ve 1 olan uzun bir karonun alanı $x$, küçük bir karenin alanı 1'dir. İki büyük kare, üç uzun karo ve bir küçük kare $2x^2 + 3x + 1$ polinomunu gösterir.

::: figure fig:poly-tiles {fig=s15-poly-tiles width=0.8}
$2x^2 + 3x + 1$ polinomu için karolar: $x$'e $x$ iki kare, $x$'e 1 üç karo ve 1'e 1 bir kare. Aynı türden karolar benzer terimleri gösterir.
:::

## Standart biçim, derece ve baş katsayı

Bir polinom birkaç biçimde yazılabilir. $3x + x^2 - x + 4$ ve $x^2 + 2x + 4$ biçimleri her $x$ için eşittir ama ikincisi daha kısa ve okuması daha kolaydır. Bu yüzden tek bir biçim üzerinde anlaşırız.

::: definition def:poly-standard-form (Standart biçim)
$x$ cinsinden bir polinomun $x$'in her kuvveti için en çok bir terimi varsa, katsayısı 0 olan terimi yoksa ve terimleri $x$'in azalan kuvvetleri sırasıyla dizilmişse polinom **standart biçim**dedir. Yani standart biçimdeki bir polinom şöyle yazılır:
$$ a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0, $$
burada $a_n \ne 0$'dır. Öteki $a_{n-1}, \ldots, a_0$ katsayılarından bazıları 0 olabilir; o zaman bu terimler yazılmaz.
:::

Bir polinomu standart biçime getirmek için benzer terimleri toplayın, katsayısı 0 olan terimleri atın ve terimleri sıraya koyun. $a_n, \ldots, a_0$ içindeki küçük sayılar birer etikettir: $a_k$ sayısı $x^k$ teriminin katsayısıdır.

::: example ex:poly-standard-form
(a) $3x + x^2 - x + 4 = x^2 + (3 - 1)x + 4 = x^2 + 2x + 4$.

(b) $5 - 2x^3 + 7x - x^2 + 2x^3 = -x^2 + 7x + 5$. $-2x^3$ ve $2x^3$ terimlerinin toplamı 0'dır, bu yüzden standart biçimde $x^3$ yoktur.

(c) $x^4 - 1$ standart biçimdedir. $x^3$, $x^2$ ve $x$ terimlerinin katsayıları 0'dır, bu yüzden bu terimleri yazmayız.

(d) $2x - x^2$ standart biçimde değildir, çünkü kuvvetler azalan sırada değildir. Standart biçimi $-x^2 + 2x$'tir.
:::

::: definition def:poly-degree (Polinomun derecesi)
$p$, 0 olmayan bir polinom olsun. $p$'yi $a_n \ne 0$ olmak üzere $a_nx^n + \cdots + a_1x + a_0$ standart biçiminde yazın. Bu **polinomun derecesi** $n$'dir, yani terimlerindeki en büyük üstür. $a_nx^n$ terimi *baş terim*, $a_n$ sayısı **baş katsayı**, $a_0$ ise *sabit terim*dir. 0 polinomunun derecesi yoktur.
:::

$V = 4x^3 - 100x^2 + 600x$ için derece 3, baş terim $4x^3$, baş katsayı 4 ve sabit terim 0'dır. $-x^2 + 7x + 5$ için derece 2 ve baş katsayı $-1$'dir.

::: pitfall pit:poly-degree-first
Dereceyi ancak polinomu standart biçimde yazdıktan sonra bulun. $x^3 + 2x - x^3$ polinomunun derecesi 3 gibi görünür ama standart biçimi $2x$'tir, yani derecesi 1'dir. $(x + 1) - (x - 1)$ polinomu 2 sayısıdır, yani derecesi 0'dır.
:::

Küçük dereceli polinomların adları vardır. Derecesi 0 olan polinom, 0 olmayan bir sayıdır, yani bir *sabit*tir. Derecesi 1 olan $ax + b$ polinomu ($a \ne 0$) *birinci dereceden*dir. Derecesi 3 olan polinom *üçüncü dereceden*dir. Bu kitabın asıl konusu 2. derecedir.

::: definition def:poly-quadratic (İkinci dereceden polinom)
$x$ cinsinden **ikinci dereceden polinom**, derecesi 2 olan bir polinomdur. Standart biçimde şöyle yazılır:
$$ ax^2 + bx + c, \qquad a \ne 0. $$
:::

Yani $x^2$, $2x^2 - 3x + 1$, $-x^2 + 4$ ve $\frac{1}{2}x^2 + x$ ikinci dereceden polinomlardır. $0x^2 + 3x + 1 = 3x + 1$ polinomu ikinci dereceden değildir: birinci derecedendir. Tanımda $a \ne 0$ koşulunun bulunmasının nedeni budur. İngilizcede ikinci dereceden polinoma “quadratic” denir. Bu sözcük, “kare” anlamına gelen Latince quadratus sözcüğünden gelir, çünkü $x^2$ kenarı $x$ olan bir karenin alanıdır.

::: example ex:poly-names
| Polinom | Standart biçim | Derece | Baş katsayı | Sabit terim | Ad |
| --- | --- | --- | --- | --- | --- |
| $5 - 2x$ | $-2x + 5$ | 1 | $-2$ | 5 | birinci dereceden |
| $x(x + 3)$ | $x^2 + 3x$ | 2 | 1 | 0 | ikinci dereceden |
| $3 - x^2 + x^3$ | $x^3 - x^2 + 3$ | 3 | 1 | 3 | üçüncü dereceden |
| $\frac{1}{2}$ | $\frac{1}{2}$ | 0 | $\frac{1}{2}$ | $\frac{1}{2}$ | sabit |

$x(x + 3)$ için standart biçimi bulmakta dağılma özelliğini kullandık. Kısım 4 herhangi iki polinomun nasıl çarpılacağını gösterir.
:::

## Bir polinomun değerleri

Bir polinoma çoğu zaman $p$ gibi bir ad verir ve harfini göstermek için $p(x)$ yazarız. Bir $r$ sayısı için $p(r)$ sayısı, $p$'nin $r$'deki *değer*idir: her $x$'in yerine $r$ koyun ve hesaplayın. $p(x) = x^2 - 3x + 2$ için,
$$ p(0) = 2, \quad p(1) = 1 - 3 + 2 = 0, \quad p(-2) = 4 + 6 + 2 = 12, \quad p\!\left(\tfrac{1}{2}\right) = \tfrac{1}{4} - \tfrac{3}{2} + 2 = \tfrac{3}{4}. $$
Sabit terim her zaman 0'daki değerdir: $p(0) = a_0$, çünkü öteki her terimin bir $x$ çarpanı vardır.

Uzun bir polinomun değerini hesaplamanın hızlı bir yolu vardır. Terimlerden $x$'i tekrar tekrar dışarı alın:
$$ 4x^3 - 100x^2 + 600x = \left((4x - 100)x + 600\right)x. $$
$V(3)$'ü bulmak için 4 ile başlayın, 3 ile çarpıp $-100$ ekleyin, 3 ile çarpıp 600 ekleyin ve 3 ile çarpın:
$$ 4 \cdot 3 - 100 = -88, \quad -88 \cdot 3 + 600 = 336, \quad 336 \cdot 3 = 1008. $$
Bunun için yalnızca üç çarpma gerekir. Bu yola Horner şeması denir. Bilgisayarlar yüksek dereceli polinomlar için bu yöntemi kullanır.

::: example ex:poly-value
$p(x) = 2x^3 - 5x^2 + x - 4$ olsun. $p(3)$'ü $\left((2x - 5)x + 1\right)x - 4$ iç içe biçimiyle bulmak için:
$$ 2 \cdot 3 - 5 = 1, \quad 1 \cdot 3 + 1 = 4, \quad 4 \cdot 3 - 4 = 8. $$
Yani $p(3) = 8$. Olağan yol da aynı sonucu verir: $54 - 45 + 3 - 4 = 8$.
:::

::: pitfall pit:poly-negative-value
Bir polinomda negatif bir sayıyı yerine koyarken parantez kullanın. $p(x) = x^2 - 3x + 2$ ve $x = -2$ için $p(-2) = (-2)^2 - 3(-2) + 2 = 4 + 6 + 2 = 12$ yazın. Parantez olmadan $-2^2$, $-(2^2) = -4$ demektir ve burada yanlıştır.
:::

## Eşit polinomlar

Standart biçimdeki iki polinomun katsayıları aynıysa her sayıda değerleri de aynıdır. Peki tersi doğru mu? İki polinomun her sayıda değerleri aynıysa katsayıları da aynı mıdır?

Doğrusal polinomlar için cevap evettir. $ax + b$ ve $cx + d$ polinomlarının her $x$ için aynı değeri aldığını varsayın. $x = 0$ için $b = d$ buluruz. $x = 1$ için $a + b = c + d$ buluruz ve böylece $a = c$ olur. Bölüm 6'da ikinci dereceden bir denklemin en çok iki kökü olduğunu ispatlayacağız. Buradan cevabın ikinci dereceden polinomlar için de evet olduğu çıkar (@exr:poly-equal-quadratic). Cevap bütün polinomlar için evettir, ama genel durumu bu kitapta ispatlamıyoruz.

Yani katsayıları karşılaştırabiliriz. Her $x$ için $ax^2 + bx + c = 2x^2 - 5$ ise $a = 2$, $b = 0$ ve $c = -5$'tir.

::: check chk:poly-polynomials
1. $4 - x + 3x^2 - 2x^2 + x$ ifadesini standart biçimde yazın. Derecesini, baş katsayısını ve sabit terimini verin.
2. $\frac{x^2 - 4}{2}$ bir polinom mudur? $\frac{2}{x^2 - 4}$ bir polinom mudur?
3. Hangi $k$ sayıları için $(k - 1)x^2 + 3x - 2$ ikinci dereceden bir polinomdur?
4. $p(x) = x^3 - 2x + 5$ olsun. $p(0)$, $p(2)$ ve $p(-1)$'i bulun.
:::
