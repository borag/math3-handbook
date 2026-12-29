---
title: Hesap yapan ıraksak bir seri
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/01-asxp-opening.md
source_hash: "d1075ad7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir integral ve serisi

$x \ge 0$ için şöyle olsun:
$$ S(x) = \int_0^\infty \frac{e^{-t}}{1 + xt} \, dt . $$ {#eq:asxp-integral}
Bu, @sec:smby-borel kısmının @eq:smby-factorial içinde $1 - x + 2! \, x^2 - 3! \, x^3 + \cdots$ serisine bağladığı sayıdır. Burada integralden başlıyoruz. Geometrik seri şu hesabı akla getirir:
$$ S(x) = \int_0^\infty e^{-t} \big( 1 - xt + x^2 t^2 - \cdots \big) \, dt = 1 - x + 2! \, x^2 - 3! \, x^3 + \cdots , $$ {#eq:asxp-euler-series}
Çünkü $\int_0^\infty e^{-t} t^n \, dt = n!$'dir. İki adım yanlıştır. Geometrik seri yalnızca $t < \frac1x$ için yakınsar, integral ise sonsuza kadar gider. Ayrıca sonuç her $x \ne 0$ için ıraksar, çünkü ardışık iki terimin oranının büyüklüğü olan $(n + 1) |x|$ sonsuza ıraksar.

Kısmi toplamlar ne yapar? İlk $N$ terimin toplamı $s_N(x) = \sum_{n=0}^{N-1} (-1)^n n! \, x^n$ olsun. $x = 0.1$ noktasında integral $S(0.1) = 0.9156333394$'tür ve tablo $s_N - S$ farkını gösterir.

| Terim sayısı $N$ | Toplam $s_N(0.1)$ | Hata $s_N - S$ |
| --- | --- | --- |
| $1$ | $1$ | $8.44 \cdot 10^{-2}$ |
| $2$ | $0.9$ | $-1.56 \cdot 10^{-2}$ |
| $5$ | $0.9164$ | $7.67 \cdot 10^{-4}$ |
| $9$ | $0.91581920$ | $1.86 \cdot 10^{-4}$ |
| $10$ | $0.91545632$ | $-1.77 \cdot 10^{-4}$ |
| $11$ | $0.91581920$ | $1.86 \cdot 10^{-4}$ |
| $15$ | $0.91614811$ | $5.15 \cdot 10^{-4}$ |
| $20$ | $0.90761371$ | $-8.02 \cdot 10^{-3}$ |

İlk terimler yardım eder, sonraki terimler zarar verir. @fig:asxp-terms bütün hikâyeyi logaritmik ölçekte gösteriyor. Hatalar $N = 10$'a kadar azalır, sonra sınırsız olarak büyür.

::: figure fig:asxp-terms {fig=n23-asxp-terms width=0.8}
Noktalar: $N = 1, \dots, 25$ için $|s_N(0.1) - S(0.1)|$ hatası, logaritmik ölçekte. Dolu noktalar: $s_N$ fazla büyüktür. İçi boş noktalar: $s_N$ fazla küçüktür. Eğri: atlanan ilk terimin büyüklüğü olan $N! \cdot 0.1^N$. En iyi terim sayısı $N = 10$'dur.
:::

## Serinin söylediği

Hatanın kesin bir formülü vardır. $u \ne -1$ için sonlu geometrik toplam şudur:
$$ \frac{1}{1 + u} = \sum_{n=0}^{N-1} (-u)^n + \frac{(-u)^N}{1 + u} . $$ {#eq:asxp-geometric}
$u = xt$ koyar, $e^{-t}$ ile çarpar ve integral alırız. $x \ge 0$ ve $N \ge 0$ için bu şunu verir:
$$ S(x) - s_N(x) = (-x)^N \int_0^\infty \frac{t^N e^{-t}}{1 + xt} \, dt , \qquad |S(x) - s_N(x)| \le N! \, x^N . $$ {#eq:asxp-euler-remainder}

Bu sınırı iki biçimde okuyun. Sabit bir $x$ ve $N \to \infty$ için hiçbir şey söylemez, çünkü $N! \, x^N \to \infty$ olur. Ama sabit bir $N$ ve $x \to 0$ için çok şey söyler: hata en çok bir sabit çarpı $x^N$'dir. Yakınsak bir seri, sabit bir $x$ için $N \to \infty$ üzerine bir ifadedir. @eq:asxp-euler-series serisi ise her sabit $N$ için $x \to 0$ üzerine bir ifadedir. Seri $S$'ye bu anlamda aittir ve sonraki kısım bunu bir tanıma dönüştürür.

::: pitfall pit:asxp-more-terms (Daha çok terim daha iyi değildir)
Yakınsak bir seride daha çok terimle istediğiniz doğruluğa ulaşabilirsiniz. Iraksak bir açılım için bu yanlıştır. $x = 0.1$ noktasında hiçbir kısmi toplam $S$'ye $1.77 \cdot 10^{-4}$'ten daha yakın olmaz. Daha çok basamak elde etmek için daha küçük bir $x$ ya da başka bir yöntem gerekir.
:::

::: check chk:asxp-opening
1. $s_4(0.05)$'i elle hesaplayın. @eq:asxp-euler-remainder hata hakkında ne söyler?
2. $N! \cdot 0.2^N$ sınırı hangi $N$ için en küçüktür?
3. $x > 0$ için $S(x) - s_2(x)$ pozitif mi, negatif midir? $S$'yi hesaplamayın.
:::
