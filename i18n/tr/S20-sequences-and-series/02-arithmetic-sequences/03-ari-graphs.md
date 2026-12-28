---
title: "Aritmetik diziler ve doğrular"
source: content/S20-sequences-and-series/02-arithmetic-sequences/03-ari-graphs.md
source_hash: "3d496a49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir diziyi noktalar olarak çizdiniz: $a_n$ terimi $(n, a_n)$ noktasıdır. $a_n = 3n + 5$ olan $8, 11, 14, 17, \dots$ dizisi @fig:ari-line içindeki noktaları verir. Noktalar bir doğru üzerinde durur.

::: figure fig:ari-line {fig=s20-ari-line width=0.72}
$a_n = 3n + 5$ dizisinin $(n, a_n)$ noktaları. Noktalar $y = 3x + 5$ doğrusu üzerinde durur. Sağa doğru her 1 birimlik adım 3 birim yukarı çıkar, bu yüzden eğim ortak fark olan 3'tür. Doğru, düşey ekseni $a_1 - d = 5$ noktasında keser.
:::

## Noktalar bir doğru üzerindedir

Önceki kısımdaki $a_n = dn + (a_1 - d)$ genel kuralı, $d \ne 0$ ise $n$ cinsinden birinci dereceden bir ifadedir. Sonraki teorem, bir dizinin ancak ve ancak kuralı doğrusal ($pn + q$ biçiminde) ise aritmetik olduğunu söyler.

::: theorem thm:ari-linear (Aritmetik diziler doğrusaldır)
$a_1, a_2, \dots$ dizisi, ancak ve ancak her $n \ge 1$ için şu eşitliği sağlayan $p$ ve $q$ sayıları varsa aritmetiktir:
$$ a_n = pn + q \quad \text{koşul: } n \ge 1. $$
Bu durumda $p = d$ ortak farktır ve $q = a_1 - d$'dir.
:::

::: proof
Dizinin ortak farkı $d$ olan aritmetik bir dizi olduğunu varsayalım. @prop:ari-nth gereğince $a_n = a_1 + (n - 1)d = dn + (a_1 - d)$ olur. Yani $p = d$ ve $q = a_1 - d$ işe yarar.

Şimdi her $n$ için $a_n = pn + q$ olduğunu varsayalım. O zaman her $n$ için şu eşitlik geçerlidir:
$$ a_{n+1} - a_n = p(n + 1) + q - (pn + q) = p $$
Demek ki dizi aritmetiktir ve ortak farkı $p$'dir. Son olarak $a_1 = p + q$ olduğundan $q = a_1 - p = a_1 - d$ bulunur.
:::

Böylece bir aritmetik dizi, S14'teki $f(x) = dx + (a_1 - d)$ [[linear-function|doğrusal fonksiyonunun]] yalnızca $x = 1, 2, 3, \dots$ pozitif tam sayılarında kullanılmış hâlidir. Noktaları $f$ fonksiyonunun grafiği üzerinde durur. Bu grafik, [[slope-of-line|eğimi]] $d$ olan bir doğrudur. Sağa doğru 1 birimlik adım 1 birim yatay değişimdir ve düşey değişim $a_{n+1} - a_n = d$'dir.

::: pitfall pit:ari-dots (Dizi noktalardır, doğru değil)
Noktalardan geçen doğru diziyi görmemize yardım eder ama dizinin noktalar arasında terimi yoktur. @fig:ari-line içinde doğru $(2.5, 12.5)$ noktasından geçer, ama $a_{2.5}$ diye bir terim yoktur. $3n + 5 = 13$ gibi bir denklemi çözüp $n = \frac83$ bulduğumuzda cevap “terim yok” demektir, “$\frac83$. terim” demek değildir.
:::

## Yukarı, aşağı ya da yatay

$d$'nin işareti, @fig:ari-signs içindeki gibi, noktaların nasıl hareket ettiğini söyler. $d > 0$ ise $a_{n+1} = a_n + d > a_n$ olur, yani her terim kendinden öncekinden büyüktür. $d < 0$ ise her terim kendinden öncekinden küçüktür. $d = 0$ ise bütün terimler eşittir.

::: figure fig:ari-signs {fig=s20-ari-signs width=1}
Üç aritmetik dizi. (a) $d = 2$ ile noktalar yukarı çıkar. (b) $d = 0$ ile aynı yükseklikte kalır. (c) $d = -1.5$ ile aşağı iner.
:::

$d > 0$ olan bir dizi yalnızca yukarı çıkmakla kalmaz. Ne kadar büyük olursa olsun her sayıyı aşar.

::: proposition prop:ari-unbounded (Tavan yoktur)
$a_1, a_2, \dots$, $d > 0$ olan bir aritmetik dizi ve $M$ herhangi bir sayı olsun. O zaman $n > 1 + \frac{M - a_1}{d}$ olan her doğal sayı $n$ için $a_n > M$ olur.
:::

::: proof
$n > 1 + \frac{M - a_1}{d}$ ise $n - 1 > \frac{M - a_1}{d}$ olur. $d > 0$ ile çarparız ve eşitsizliğin yönü değişmez: $(n - 1)d > M - a_1$. Böylece $a_n = a_1 + (n - 1)d > M$ olur.
:::

Örneğin $3, 7, 11, \dots$ dizisinin terimleri $n > 1 + \frac{1\,000\,000 - 3}{4} = 250\,000.25$ olduğunda, yani $n = 250\,001$'den itibaren bir milyonu aşar. Aynı biçimde $d < 0$ olan bir dizi her sayının altına düşer. Bu bilgi, sonsuz sayıda terimi topladığımız Bölüm 10'da yeniden karşımıza çıkar.

## İki dizi ne zaman kesişir?

İki aritmetik dizi, noktalardan oluşan iki doğrudur. Eğimleri aynı değilse doğruları bir noktada kesişir. Bu nokta, yalnızca birinci koordinatı bir doğal sayı olduğunda bir konum verir.

::: example ex:ari-meet (Canan ve Minh para biriktiriyor)
Canan'ın 200 lirası var ve her hafta 15 lira biriktiriyor. Minh'in 90 lirası var ve her hafta 35 lira biriktiriyor. $n$ hafta sonra Canan'ın $C_n = 200 + 15n$, Minh'in $M_n = 90 + 35n$ lirası olur. Minh'in parası Canan'ınkinden ilk ne zaman fazla olur?

Minh'in parası $90 + 35n > 200 + 15n$ olduğunda, yani $20n > 110$, yani $n > 5.5$ olduğunda fazladır. @fig:ari-meet içinde de görüldüğü gibi, ilk tam hafta $n = 6$'dır. O zaman Minh'in 300 lirası, Canan'ın 290 lirası olur. 5. haftadan sonra Canan'ın parası hâlâ fazladır: 275 liraya karşı 265 lira.
:::

::: figure fig:ari-meet {fig=s20-ari-meet width=0.72}
Canan'ın (eğimi küçük olan doğru) ve Minh'in (eğimi büyük olan doğru) $n$ hafta sonraki parası. Kesikli doğrular $n = 5.5$ noktasında birbirini keser ve bu bir hafta değildir. 5. haftada Canan önde, 6. haftada Minh öndedir.
:::

::: check chk:ari-graphs
1. $a_n = 7 + 4(n - 1)$ ifadesini $pn + q$ biçiminde yazın. Noktalarından geçen doğrunun eğimi kaçtır?
2. Bir dizinin genel terimi $a_n = 12 - 0.5n$'dir. Bu dizi aritmetik midir? Yukarı mı çıkar, aşağı mı iner?
3. $5, 9, 13, \dots$ dizisinin hangi terimleri 1000'den büyüktür?
4. $a_n = n^2 + 1$ dizisi aritmetik midir? @thm:ari-linear teoremini kullanın ya da farkları hesaplayın.
:::
