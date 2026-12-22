---
title: "Verilen kutupları olan fonksiyonları saymak"
source: content/G6-riemann-surfaces/06-riemann-roch/01-rroc-examples.md
source_hash: "c2d6dc07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir Riemann yüzeyi üzerinde bir $\infty$ noktasını sabit tutun ve yalnızca orada, mertebesi en çok $n$ olan kutuplara izin verin. Bağımsız fonksiyonların sayısı $n$ ile büyür. Üç örnekte bu sayıyı her $n$ için biliyoruz.

Bu bölümde $X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $K$, $X$ üzerinde bir kanonik bölendir.

## Üç tablo

$\mathbb{P}^1$ üzerinde $L(n \infty)$ uzayı, derecesi en çok $n$ olan polinomlardan oluşur (@prop:divl-sphere-spaces). Bir $\mathbb{C}/\Lambda$ simidi üzerinde $1, \wp, \wp', \dots$ fonksiyonları $L(n [0])$'ı gerer (@prop:divl-torus-spaces). Cinsi $2$ olan bir yüzey olan $y^2 = x^5 - 1$ üzerinde, $j \leq 1$ ve $2i + 5j \leq n$ olan $x^i y^j$ tek terimlileri $L(n \infty)$'un bir tabanını oluşturur (@prop:divl-hyperelliptic-basis). Boyutlar şunlardır.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$ üzerinde $l(n \infty)$, $g = 0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ |
| $\mathbb{C}/\Lambda$ üzerinde $l(n [0])$, $g = 1$ | $1$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| $y^2 = x^5 - 1$ üzerinde $l(n \infty)$, $g = 2$ | $1$ | $1$ | $2$ | $2$ | $3$ | $4$ | $5$ |

Birinci satırda $l(D) - \deg D$ her zaman $1$'dir. İkinci satırda $n = 0$ için $1$, $n \geq 1$ için $0$'dır. Üçüncü satırda $1, 0, 0, -1, -1, -1, -1$'dir. Her satırda $1 - g$ değerine yerleşir. Demek ki topolojiden gelen bir sayı olan cins, fonksiyonlardan okunabilir. Tablolarda $l(D)$ boyutu hiçbir zaman $\deg D + 1 - g$'den küçük değildir ve
$$ l(D) - (\deg D + 1 - g) $$ {#eq:rroc-excess}
fazlalığı üçüncü satırda $2, 1, 1, 0, 0, 0, 0$'dır. Küçük $n$ için büyüktür, büyük $n$ için $0$'dır.

## Derece yetmez

$\mathbb{P}^1$ üzerinde $l(D)$ sayısı yalnızca $\deg D$'ye bağlıdır. Bir simit üzerinde bu, $\deg D \neq 0$ için doğrudur. Cins $2$'de daha çok derece için bozulur.

::: example ex:rroc-degree-two (Cins 2'de derece 2)
$y^2 = x^5 - 1$ üzerinde $Q_0 = (1, 0)$ olsun. $x$ fonksiyonu $L(2 \infty)$'dadır, dolayısıyla $l(2 \infty) = 2$'dir. $l(Q_0 + \infty)$'u hesaplayalım. $x - 1$ fonksiyonunun $Q_0$'da mertebesi $2$ olan bir sıfırı ve $\infty$'da mertebesi $2$ olan bir kutbu vardır. $f \in L(Q_0 + \infty)$ için $f \cdot (x - 1)$ çarpımının $\infty$ dışında kutbu yoktur, $\infty$'da mertebesi en çok $3$ olan bir kutbu ve $Q_0$'da bir sıfırı vardır. Tabloya göre çarpım, $a, b \in \mathbb{C}$ olmak üzere $a + b x$'tir ve $a + b = 0$'dır. Demek ki $f \cdot (x - 1) = b (x - 1)$'dir ve $f = b$ sabittir. O hâlde $2 \infty$ ile $Q_0 + \infty$'un dereceleri aynı olduğu hâlde $l(Q_0 + \infty) = 1$'dir.
:::

Demek ki $l(D)$ için bir formülün, $D$'nin derecesinden fazlasını gören ikinci bir terime ihtiyacı vardır. Tabloda bu terim büyük derece için $0$'dır.

## Riemann'ın sayımı

1857'de Riemann, verilen kutupları olan bir fonksiyondaki sabitleri saydı. $p_1, \dots, p_m$, $X$'in farklı noktaları olsun ve her birinde basit bir kutba izin verin. $\sigma_i$, $p_i$'de çift katlı bir kutbu olan, rezidüsü $0$ olan ve başka kutbu olmayan bir diferansiyel (@thm:hodg-singularities), $\omega_1, \dots, \omega_g$ de $\Omega(X)$'in bir tabanı olsun. $f$'nin kutupları izin verilenlerden fazla değilse, $c_i$ ve $b_j$ sayılarıyla
$$ df = c_1 \sigma_1 + \dots + c_m \sigma_m + b_1 \omega_1 + \dots + b_g \omega_g $$ {#eq:rroc-riemann-count}
olur, çünkü sağ taraf $df$'nin kutuplarıyla seçilebilir ve fark holomorftur. Tersine, sağ taraf ancak ve ancak $2g$ periyodu $0$ ise bir $f$ fonksiyonu için $df$'dir. $c_i$, $b_j$ sabitleri ve integral sabiti $m + g + 1$ sayıdır, periyotlar ise $2g$ doğrusal denklem verir. Demek ki en az
$$ m + g + 1 - 2g = m + 1 - g $$
sabit serbest kalır. Denklemler bağımsız olduğunda sayım kesindir. Bağımsız olmayabilirler ve o zaman daha çok sabit serbesttir. Bağımlı denklemlerin sayısı ikinci terimdir.

Kısım 6.2 bu sayımı her efektif bölen için yapar. Kısım 6.3 ve 6.4 ikinci terimin ne olduğunu belirler. Bu terim $l(K - D)$'dir. Cevap, $X$ üzerindeki her $D$ böleni için geçerli olan
$$ l(D) - l(K - D) = \deg D + 1 - g , $$
Riemann-Roch teoremidir. $y^2 = x^5 - 1$ üzerinde $K = 2 \infty$ alabiliriz (@eq:divl-dx). O zaman $l(K - n \infty) = l((2 - n) \infty)$, $n = 0, 1, 2, 3, 4, \dots$ için $2, 1, 1, 0, 0, \dots$ olur ve bu, fazlalıkların listesidir.

::: check chk:rroc-examples
1. Bir simit üzerinde, $n \geq 0$ olmak üzere $D = n [0]$ için @eq:rroc-excess fazlalığını bulun ve onu $l(-n [0])$ ile karşılaştırın.
2. $y^2 = x^5 - 1$ üzerinde, $y = 0$ olan farklı iki $Q_0, Q_1$ noktası için $l(Q_0 + Q_1) = 1$ olduğunu gösterin. $(x - x(Q_0))(x - x(Q_1))$ ile çarpın.
3. Riemann'ın sayımında $m = 1$ ve $g = 1$ alın. Bir simit üzerinde $2$ periyot denkleminden kaçı bağımsızdır?
:::
