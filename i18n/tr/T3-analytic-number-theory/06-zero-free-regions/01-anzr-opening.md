---
title: "Bir sıfır ne kadar yaklaşabilir?"
source: content/T3-analytic-number-theory/06-zero-free-regions/01-anzr-opening.md
source_hash: "1344ebbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sıfırın bedeli

$\rho = \beta + i\gamma$, $\zeta(s)$'nin bir sıfırı olsun. Kısım 3.3'e göre $\sigma = 1$ doğrusu üzerindeki bir sıfır, $\psi(x)$'te $x$ ile aynı mertebede bir dalga oluştururdu. $\beta < 1$ olan bir sıfır, büyüklüğü $\frac{x^\beta}{|\rho|}$ olan bir dalga oluşturur ve Bölüm 7 bunu ispatlar. $x$ ana terimiyle karşılaştırıldığında büyüklüğü $\frac{x^{\beta - 1}}{|\rho|}$'dur. Tabloda $x^{\beta - 1}$ çarpanı vardır.

| $\beta$ | $x = 10^6$ | $x = 10^{12}$ | $x = 10^{24}$ |
|---|---|---|---|
| $\frac12$ | $0.001$ | $0.000001$ | $10^{-12}$ |
| $0.9$ | $0.2512$ | $0.0631$ | $0.00398$ |
| $0.99$ | $0.8710$ | $0.7586$ | $0.5754$ |
| $1$ | $1$ | $1$ | $1$ |

$\beta < 1$ olan her bir dalga sonunda söner. Ama sonsuz sayıda sıfır vardır. Gerçek kısımları $1$'e denetimsizce yaklaşıyorsa, sonrasında bütün dalgaların küçük olduğu bir an yoktur. Demek ki $\sigma = 1$ doğrusu üzerine teorem bir asimptotik formül verir, ama hata terimi vermez.

## Bir bölge yeterlidir

$\frac{1}{|\rho|}$ çarpanı yardım eder. Büyük bir yükseklikteki bir sıfır, doğruya yakın olsa bile küçük bir dalga oluşturur. Demek ki sıfırların küçük yüksekliklerde doğrudan uzak durduğunu bilmek yeterlidir ve $|\gamma|$ büyüdükçe daha çok yaklaşmalarına izin verebiliriz.

$c > 0$ olsun ve her sıfır için $\beta \le 1 - \frac{c}{\log|\gamma|}$ olduğunu varsayalım. $|\gamma| \le T$ olan sıfırlar için $x^{\beta - 1}$ çarpanı en çok $x^{-c/\log T} = e^{-c \log x/\log T}$'dir. $T$'nin üstündeki sıfırlar için $\frac{1}{|\rho|} < \frac1T$'dir. İki sınır $\log T = \sqrt{c \log x}$ için eşittir. O zaman ikisi de şudur:
$$ e^{-\sqrt{c \log x}} . $$ {#eq:anzr-error-shape}
Bu hesap, sıfırlar üzerinden toplamı tek bir sıfır gibi ele alır. Bölüm 7 bunu özenle yapar ve biçim aynı kalır. Sonraki tablo, Kısım 6.3'ten bir sabit olan $c = \frac{1}{5.69693}$ için değerleri verir.

| $x$ | $10^{10}$ | $10^{20}$ | $10^{50}$ | $10^{100}$ | $10^{1000}$ |
|---|---|---|---|---|---|
| $e^{-\sqrt{c \log x}}$ | $0.134$ | $0.0582$ | $0.0112$ | $0.00173$ | $1.86 \cdot 10^{-9}$ |
| $x^{-1/2}$ | $10^{-5}$ | $10^{-10}$ | $10^{-25}$ | $10^{-50}$ | $10^{-500}$ |

Hata $0$'a $\frac{1}{\log x}$'in her kuvvetinden hızlı, ama $\frac1x$'in her kuvvetinden yavaş gider. İkinci satır, $\sigma = \frac12$ üzerindeki sıfırların vereceği hatadır.

## Bilinen ve ispatlanan

$\gamma > 0$ olan ilk $100$ sıfır $\gamma = 236.5242$'ye kadar gider ve hepsinin gerçek kısmı $\frac12$'dir. Bütün yükseklikler için ispatlanmış olanın en iyisi, genişliği $0$'a giden ince bir şerittir. $236.5$ yüksekliğinde Kadiri'nin şeridinin genişliği $0.0321$, bizim ispatladığımızınki $0.0000446$'dır.

::: check chk:anzr-opening
1. $x = 10^{12}$'de hangi $\beta$ için $x^{\beta - 1} = \frac1{10}$'dur?
2. Bütün sıfırların $\beta \le 0.99$ koşulunu sağladığını varsayın. @eq:anzr-error-shape yerine $x$'in hangi kuvveti gelir?
3. $\frac12 + 14.1347i$ sıfırını biliyorsanız, $\beta \le 1 - \frac{c}{\log|\gamma|}$ içindeki $c$, $1.4$'ten büyük olabilir mi?
:::
