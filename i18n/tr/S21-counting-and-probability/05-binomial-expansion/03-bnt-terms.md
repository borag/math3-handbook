---
title: "Açılımın bir terimi"
source: content/S21-counting-and-probability/05-binomial-expansion/03-bnt-terms.md
source_hash: "91641513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(2x - 3)^8$ açılımının 9 terimi vardır. Çoğu zaman bunlardan yalnızca birine ihtiyacımız olur, örneğin $x^5$ içeren terime. Diğer sekiz terimi yazmamız gerekmez.

## Genel terim

::: definition def:bnt-general (Genel terim)
$(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$ açılımında
$$ \binom{n}{k} a^{n-k} b^k, \qquad 0 \le k \le n, $$
terimine **açılımın genel terimi** denir. $k = 0, 1, 2, \dots, n$ için bu terim, açılımın bütün terimlerini soldan sağa verir.
:::

Bir terimi bulmak için sorudaki binom için genel terimi yazın, $x$'in kuvvetlerini bir araya getirin ve istediğiniz kuvveti veren $k$ değerini bulun.

::: example ex:bnt-coefficient ($(2x - 3)^8$ içindeki $x^5$'in katsayısı)
$a = 2x$ ve $b = -3$ alın. Genel terim şudur:
$$ \binom{8}{k} (2x)^{8-k} (-3)^k = \binom{8}{k} 2^{8-k} (-3)^k x^{8-k}. $$
$8 - k = 5$ olduğunda $x$'in kuvveti 5 olur, yani $k = 3$ olur. Terim $\binom{8}{3} \cdot 2^5 \cdot (-3)^3 x^5 = 56 \cdot 32 \cdot (-27) x^5 = -48\,384 x^5$ olur. Katsayı $-48\,384$'tür.
:::

::: example ex:bnt-constant ($x$ içermeyen terim)
$\left(x^2 - \frac{1}{x}\right)^9$ açılımında $x$ içermeyen terimi bulun. $a = x^2$ ve $b = -\frac{1}{x} = -x^{-1}$ alın. Genel terim şudur:
$$ \binom{9}{k} (x^2)^{9-k} (-x^{-1})^k = (-1)^k \binom{9}{k} x^{18 - 2k - k} = (-1)^k \binom{9}{k} x^{18 - 3k}. $$
$18 - 3k = 0$ olduğunda terimde $x$ kalmaz, yani $k = 6$ olur. Terim $(-1)^6 \binom{9}{6} = 84$'tür. Aynı yöntem, açılımda $x^1$ içeren terim olmadığını gösterir: $18 - 3k = 1$ denkleminin $k$ için doğal sayı çözümü yoktur.
:::

::: pitfall pit:bnt-off-by-one (Dördüncü terimde $k = 3$ olur)
Terimler $k = 0$ ile başlar. Yani birinci terimde $k = 0$, dördüncü terimde $k = 3$ olur. Örneğin $(x + 2)^7$ açılımının dördüncü terimi $\binom{7}{3} x^4 \cdot 2^3 = 280x^4$'tür, $\binom{7}{4} x^3 \cdot 2^4 = 560x^3$ değil. Buradaki ikinci cevap beşinci terimdir.
:::

## İlk terimlerle tahmin

$b$ küçük olduğunda $b^k$ kuvvetleri çabuk küçülür ve açılımın ilk terimleri iyi bir tahmin verir.

::: example ex:bnt-estimate ($1.02^{10}$ için tahmin)
$1.02 = 1 + 0.02$ yazın ve @cor:bnt-special sonucunu kullanın:
$$ 1.02^{10} = 1 + \binom{10}{1} 0.02 + \binom{10}{2} 0.02^2 + \binom{10}{3} 0.02^3 + \dots = 1 + 0.2 + 0.018 + 0.00096 + \dots $$
İlk dört terim $1.21896$ verir. Sonraki terim $\binom{10}{4} 0.02^4 = 210 \cdot 0.00000016 \approx 0.00003$'tür ve ondan sonraki terimler daha da küçüktür. Böylece $1.02^{10} \approx 1.2190$ olur (on binde birler basamağına yuvarlanmış). Hesap makinesi $1.218994\dots$ verir. Bu, S18'deki gibi $\%2$ faizle 10 yıl büyüyen bir paranın büyümesidir: para $\%20$ değil, yaklaşık $\%22$ artar.
:::

## Katsayıların en büyük olduğu yer

@fig:bnt-row-ten, Pascal üçgeninin 10. satırını çiziyor. Katsayılar ortaya kadar artar, sonra simetrik olarak azalır. Kısa bir hesap bunu açıklar ve bir satırı hızlı yazmanın yolunu da verir.

::: figure fig:bnt-row-ten {fig=s21-bnt-row-ten width=0.85}
$(a + b)^{10}$ açılımının $\binom{10}{k}$ katsayıları sütunlar olarak. Katsayılar 1'den ortadaki $\binom{10}{5} = 252$ değerine kadar artar ve yeniden azalır. İki yarı birbirinin simetriğidir, çünkü $\binom{10}{k} = \binom{10}{10 - k}$.
:::

::: proposition prop:bnt-rise (Bir katsayıdan sonrakine)
$0 \le k \le n - 1$ için şu eşitlik geçerlidir:
$$ \binom{n}{k+1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}. $$
Bu yüzden $n$. satırdaki sayılar $k < \frac{n - 1}{2}$ iken artar, ondan sonra azalır. $n$ çiftse $n$. satırın en büyük sayısı $\binom{n}{n/2}$ olur. $n$ tekse ortadaki iki sayı, yani $\binom{n}{(n-1)/2}$ ve $\binom{n}{(n+1)/2}$ eşittir ve en büyük sayılar onlardır.
:::

::: proof
Bölüm 3'teki formülle şunu buluruz:
$$ \binom{n}{k+1} = \frac{n!}{(k + 1)!\,(n - k - 1)!} = \frac{n!}{k!\,(n - k)!} \cdot \frac{n - k}{k + 1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}, $$
çünkü $(k + 1)! = k! \,(k + 1)$ ve $(n - k)! = (n - k - 1)! \,(n - k)$ olur. $\frac{n - k}{k + 1}$ çarpanı, $n - k > k + 1$ olduğunda, yani $k < \frac{n - 1}{2}$ iken 1'den büyüktür. $k = \frac{n - 1}{2}$ iken 1'e eşittir ve bu yalnızca $n$ tek sayı iken olur. $k > \frac{n - 1}{2}$ iken 1'den küçüktür.
:::

Bu önermeyle 10. satırı soldan başlayarak her adımda bir çarpma ve bir bölmeyle yazabiliriz:
$$ 1, \quad 1 \cdot \tfrac{10}{1} = 10, \quad 10 \cdot \tfrac{9}{2} = 45, \quad 45 \cdot \tfrac{8}{3} = 120, \quad 120 \cdot \tfrac{7}{4} = 210, \quad 210 \cdot \tfrac{6}{5} = 252, $$
gerisini simetriyle buluruz.

::: check chk:bnt-terms
1. $(x + 3)^6$ içindeki $x^3$'ün katsayısını ve $(1 - 2x)^7$ içindeki $x^2$'nin katsayısını bulun.
2. $(a - b)^9$ açılımının beşinci terimini bulun.
3. $\left(x + \frac{2}{x}\right)^6$ açılımında $x$ içermeyen terimi bulun.
4. İlk üç terimle $1.01^{6}$ değerini on binde birler basamağına yuvarlayarak tahmin edin.
5. @prop:bnt-rise ile Pascal üçgeninin 8. satırını 1'den başlayarak yazın.
:::
