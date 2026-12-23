---
title: "Denk biçimler"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/02-anrh-equivalents.md
source_hash: "a501f226"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asal çarpanlarının sayısı çift sayı olan her karesiz $n \le x$ için $+1$, tek sayı olan her biri için $-1$ ekleyin. Toplam, @def:anpt-mertens-function ile tanımlanan $M(x)$ [[mertens-function|Mertens fonksiyonu]]dur. Örneğin $M(10) = -1$'dir.

| $x$ | $M(x)$ | $n \le x$ için en büyük $\lvert M(n) \rvert$ | $\sqrt x$ |
| --- | --- | --- | --- |
| $10^3$ | 2 | 12 | 31.6 |
| $10^4$ | $-23$ | 43 | 100 |
| $10^5$ | $-48$ | 132 | 316.2 |
| $10^6$ | 212 | 368 | 1000 |

@fig:anrh-mertens içindeki resimde $\frac{M(x)}{\sqrt x}$ oranı $-1$ ile $1$ arasında kalır. Riemann hipotezi, $M(x)$'in büyüklüğü üzerine bir önermedir.

::: figure fig:anrh-mertens {fig=t3-anrh-mertens width=0.95}
$1 \le x \le 10^6$ için, logaritmik bir eksende $\frac{M(x)}{\sqrt x}$ oranı. Kesikli doğrular $1$ ve $-1$'dedir.
:::

## Hipotez altında zetanın logaritması

Yönlerden biri için, kritik doğrunun sağında $\frac1\zeta$ için bir sınır gerekir. Araç, üç çember için bir dışbükeylik teoremidir.

::: lemma lem:anrh-three-circles (Hadamard'ın üç çember teoremi)
$0 < r_1 < r_2 < r_3$ olsun ve $f$, $|z - a| \le r_3$ diskini içeren bir açık küme üzerinde holomorf olsun. $M_j$, $|f|$'nin $|z - a| = r_j$ çemberi üzerindeki maksimumu olsun. O zaman şu geçerlidir:
$$ M_2 \le M_1^{1 - \lambda} M_3^\lambda , \qquad \lambda = \frac{\log(r_2 / r_1)}{\log(r_3 / r_1)} . $$ {#eq:anrh-three-circles}
:::

::: proof
$a = 0$ olduğunu ve $f$'nin sıfır fonksiyonu olmadığını varsayabiliriz. $p$ ve $q > 0$ tam sayılar olsun. $z^p f(z)^q$ fonksiyonu $r_1 \le |z| \le r_3$ için holomorftur ve en büyük modülünü sınırda alır (@cor:cif-maximum-boundary). $|z| = r_j$ çemberi üzerinde en büyük modül $r_j^p M_j^q$'dur. $\alpha = \frac pq$ ile bu, $r_2^\alpha M_2 \le \max( r_1^\alpha M_1 , \, r_3^\alpha M_3 )$ verir. İki taraf da $\alpha$'ya göre süreklidir, dolayısıyla bu her gerçek $\alpha$ için geçerlidir. $\alpha$'yı, $r_1^\alpha M_1 = r_3^\alpha M_3$ olacak biçimde seçin. O zaman $\big( \frac{r_3}{r_1} \big)^\alpha = \frac{M_1}{M_3}$ ve $M_2 \le M_1 \big( \frac{r_2}{r_1} \big)^{-\alpha} = M_1 \big( \frac{r_3}{r_1} \big)^{-\alpha\lambda} = M_1^{1 - \lambda} M_3^\lambda$'dır.
:::

Riemann hipotezi altında $\zeta$'nın $\sigma > \frac12$, $t > 0$ için sıfırı da kutbu da yoktur. Demek ki $\log \zeta(s)$'nin orada holomorf bir dalı vardır (@cor:cint-log-simply-connected). $\sigma > 1$ için @eq:gz-log-zeta ile verilen dalı alırız.

::: lemma lem:anrh-log-zeta (Hipotez altında zetanın logaritması)
Riemann hipotezini varsayın ve $0 < \delta \le \frac14$ olsun. Öyle $C_\delta$ ve $t_\delta$ sabitleri vardır ki $\sigma \ge \frac12 + 2\delta$ ve $t \ge t_\delta$ için şu geçerlidir:
$$ |\log \zeta(\sigma + it)| \le C_\delta (\log t)^{1 - \delta} . $$ {#eq:anrh-log-zeta}
Dolayısıyla her $\varepsilon > 0$ ve $\sigma_0 > \frac12$ için, $\sigma \ge \sigma_0$ ve $|t| \ge 1$ olduğunda $\zeta(s)$ de $\frac{1}{\zeta(s)}$ de $O_{\varepsilon, \sigma_0}(|t|^\varepsilon)$'dur.
:::

::: proof
*Adım 1: $O(\log t)$ sınırı.* $t \ge 4$ olsun. Merkezi $2 + it$ ve yarıçapı $R = \frac32 - \frac\delta2$ olan disk üzerinde, $\log \zeta$'nın gerçek kısmı olan $\log |\zeta|$ en çok $A \log t$'dir (@cor:anzf-polynomial-growth). Merkezde $|\log \zeta(2 + it)| \le \log \zeta(2) < \frac12$'dir. $r = \frac32 - \delta$ ile alınan @lem:anzr-borel-caratheodory gereğince şunu sağlayan mutlak bir $C$ sabiti vardır:
$$ |\log \zeta(\sigma + it)| \le \frac C\delta \log t \qquad \big( \sigma \ge \tfrac12 + \delta , \ t \ge 4 \big) . $$ {#eq:anrh-log-zeta-first}
$\sigma > 2$ için sol taraf $\frac12$'den küçüktür.

*Adım 2: üç çember.* $\sigma \ge 1 + \delta$ için $|\log \zeta(s)| \le \log \zeta(1 + \delta)$'dır; bu bir sabittir. $\frac12 + 2\delta \le \sigma < 1 + \delta$ olsun. Bir $\sigma_1 > 2$ gerçek sayısı ve $\sigma_1 + it$ çevresinde, yarıçapları $r_1 = \sigma_1 - 1 - \delta$, $r_2 = \sigma_1 - \sigma$ ve $r_3 = \sigma_1 - \frac12 - \delta$ olan çemberler alın. Birinci çember üzerinde gerçek kısımlar en az $1 + \delta$'dır, dolayısıyla $M_1 \le \log \zeta(1 + \delta)$'dır. Üçüncüsü üzerinde en az $\frac12 + \delta$'dır. $t \ge 4 + \sigma_1$ için bu, $M_3 \le \frac C\delta \log 2t$ verir. $\sigma + it$ noktası ikinci çemberin üzerindedir.

*Adım 3: merkez sağa gider.* $\lambda = \frac{\log(1 + (1 + \delta - \sigma)/r_1)}{\log(1 + 1/(2 r_1))}$'dir ve bu, $\sigma$ büyüdükçe azalır. $\sigma_1 \to \infty$ iken $2(1 + \delta - \sigma) \le 1 - 2\delta$'ya yakınsar. Demek ki yalnızca $\delta$'ya bağlı bir $\sigma_1$'i, aralığımızdaki bütün $\sigma$'lar için $\lambda \le 1 - \delta$ olacak biçimde sabitleyebiliriz. @lem:anrh-three-circles gereğince $M_2 \le C_\delta (\log t)^{1 - \delta}$'dır.

*Adım 4: zeta ve çarpımsal tersi.* $\delta \le \frac12 (\sigma_0 - \frac12)$ alın. Büyük $t$ için @eq:anrh-log-zeta sınırı $\varepsilon \log t$'den küçüktür; $\log |\zeta|$ ve $-\log |\zeta|$ de öyledir. $t$'nin sınırlı bir aralığında iki fonksiyon da sınırlıdır. $t < 0$ için $\zeta(\bar s) = \overline{\zeta(s)}$'yi kullanın.
:::

## Möbius fonksiyonu

::: theorem thm:anrh-mobius (Littlewood)
Riemann hipotezi ancak ve ancak her $\varepsilon > 0$ için şu geçerliyse doğrudur:
$$ M(x) = O_\varepsilon( x^{1/2 + \varepsilon} ) \qquad (x \ge 1) . $$ {#eq:anrh-mobius}
:::

::: proof
*Sınırdan hipoteze.* @eq:anrh-mobius sınırının geçerli olduğunu varsayalım ve $\sigma > \frac12$ olsun. @thm:ands-partial-summation gereğince $\sum_{n \le x} \mu(n) n^{-s}$ toplamı $M(x) x^{-s} + s \int_1^x M(u) u^{-s - 1} \, du$'dur. $\varepsilon < \sigma - \frac12$ ile birinci terim $0$'a yakınsar ve integral yakınsar. Demek ki $F(s) = \sum \mu(n) n^{-s}$, $\sigma > \frac12$ için holomorftur (@thm:ands-convergence). $\sigma > 1$ için @eq:ands-mu-lambda gereğince $F(s) \zeta(s) = 1$'dir ve @thm:cif-identity gereğince bu, $\sigma > \frac12$ olan bütün $s \neq 1$'ler için geçerlidir. Demek ki $\zeta$'nın orada sıfırı yoktur. $\rho \mapsto 1 - \rho$ simetrisi gereğince aşikâr olmayan bütün sıfırlar için $\sigma = \frac12$'dir.

*Hipotezden sınıra.* $0 < \varepsilon \le \frac14$ olsun. $x > 2$'nin, tek sayı olan bir tam sayının yarısı olduğunu varsayabiliriz. $\mu(n)$ sayıları için @eq:anxf-perron-clean ile verilen Perron formülünde $b = 1 + \frac{1}{\log x}$ ve $T = x$ alın. İki hata terimi de $O(\log x)$'tir, dolayısıyla şu bulunur:
$$ M(x) = \frac{1}{2\pi i} \int_{b - ix}^{b + ix} \frac{x^s}{s \, \zeta(s)} \, ds + O(\log x) . $$
$\frac1\zeta$'nın $s = 1$'de bir sıfırı olduğundan, hipotez altında içteki fonksiyon $\sigma > \frac12$ için holomorftur. Yolu $\sigma = \frac12 + \varepsilon$'a kaydırın. @lem:anrh-log-zeta gereğince yeni yol üzerinde ve ikisinin arasında $\frac{1}{\zeta(s)} = O_\varepsilon(1 + |t|^\varepsilon)$'dur. Yatay kenarlar $O_\varepsilon(x^\varepsilon)$ verir. Yeni düşey kenar $O_\varepsilon( x^{1/2 + \varepsilon} ( 1 + \int_1^x t^{\varepsilon - 1} dt ) ) = O_\varepsilon(x^{1/2 + 2\varepsilon})$ verir. Bu, $\varepsilon$ yerine $2\varepsilon$ ile @eq:anrh-mobius sınırıdır.
:::

Zor yönü Littlewood 1912'de buldu [@littlewood1912].

## Asallar ve en küçük ortak kat

::: corollary cor:anrh-equivalents (Dört denk önerme)
Aşağıdaki önermeler denktir.

1. Riemann hipotezi.
2. $x \ge 2$ için $\psi(x) = x + O(\sqrt x \log^2 x)$.
3. $x \ge 2$ için $\pi(x) = \operatorname{li}(x) + O(\sqrt x \log x)$.
4. $n \ge 2$ tam sayıları için $\log \operatorname{lcm}(1, 2, \dots, n) = n + O(\sqrt n \log^2 n)$.

Hata terimlerinin yerine, her $\varepsilon > 0$ için, $O_\varepsilon(x^{1/2 + \varepsilon})$ ya da $O_\varepsilon(n^{1/2 + \varepsilon})$ konabilir.
:::

::: proof
@thm:anxf-rh-error, 1'in, 2'nin ve 2'nin zayıf biçiminin denk olduğunu ve bunların 3'ü gerektirdiğini söyler. Şimdi $\pi(x) = \operatorname{li}(x) + E(x)$ ve her $\varepsilon > 0$ için $E(x) = O_\varepsilon(x^{1/2 + \varepsilon})$ olduğunu varsayalım. Kısmi toplama ve kısmi integrasyon şunları verir:
$$ \theta(x) = \pi(x) \log x - \int_2^x \frac{\pi(u)}{u} \, du , \qquad x - 2 = \operatorname{li}(x) \log x - \int_2^x \frac{\operatorname{li}(u)}{u} \, du . $$
Çıkarırız. O zaman $\theta(x) - x + 2 = E(x) \log x - \int_2^x \frac{E(u)}{u} \, du = O_\varepsilon(x^{1/2 + 2\varepsilon})$'dur. @eq:anpt-psi-theta gereğince $\psi(x) - \theta(x) = O(\sqrt x)$ olduğundan bu, 2'nin zayıf biçimidir. $\psi(n) = \log \operatorname{lcm}(1, \dots, n)$ olduğundan (@exr:cheb-lcm) 4. madde, 2. maddenin bir biçimidir. Bunu @exr:anrh-lcm alıştırmasına bırakıyoruz.
:::

## Bölenlerin toplamı için iki eşitsizlik

$\sigma(n)$, $n$'nin bölenlerinin toplamı olsun ve $H_n = \sum_{k \le n} \frac1k$ olsun. Robin 1984'te, Riemann hipotezinin ancak ve ancak şu geçerliyse doğru olduğunu ispatladı:
$$ \sigma(n) < e^\gamma \, n \log\log n \qquad \text{şu değerlerin her biri için: } n > 5040 $$ {#eq:anrh-robin}
[@robin1984]. $10^6$'ya kadar bu eşitsizlik 26 tane $n \ge 3$ sayısı için bozulur ve bunların sonuncuları 2520 ve 5040'tır.

::: example ex:anrh-robin (Son istisna)
$5040 = 2^4 \cdot 3^2 \cdot 5 \cdot 7$ ve $\sigma(5040) = 31 \cdot 13 \cdot 6 \cdot 8 = 19\,344$'tür. @eq:anrh-robin eşitsizliğinin sağ tarafı ise yalnızca 19 237.1'dir.
:::

Lagarias 2002'de istisnasız bir biçim buldu. Riemann hipotezi ancak ve ancak şu geçerliyse doğrudur:
$$ \sigma(n) \le H_n + e^{H_n} \log H_n \qquad \text{şu değerlerin her biri için: } n \ge 1 , $$ {#eq:anrh-lagarias}
ve o zaman eşitlik yalnızca $n = 1$ için geçerlidir [@lagarias2002]. $10^6$'ya kadar hiçbir istisna yoktur.

## Fazla güçlü bir sanı

Mertens, bütün $x > 1$ için $|M(x)| < \sqrt x$ olduğu sanısını ortaya attı. @thm:anrh-mobius gereğince bu, Riemann hipotezini gerektirirdi. Ama Odlyzko ve te Riele 1985'te bunun yanlış olduğunu ispatladı:
$$ \limsup_{x \to \infty} \frac{M(x)}{\sqrt x} > 1.06 , \qquad \liminf_{x \to \infty} \frac{M(x)}{\sqrt x} < -1.009 $$ {#eq:anrh-mertens-false}
[@odlyzkoteriele1985]. İspatları, $|M(x)| \ge \sqrt x$ olan açık bir $x$ vermez.

::: check chk:anrh-equivalents
1. $M(x) = O(\sqrt x)$ neden doğrunun üzerindeki bütün sıfırların basit olmasını gerektirir? Bir sıfırın yakınında $\frac{1}{s \, \zeta(s)} = \int_1^\infty M(x) x^{-s - 1} dx$'e bakın.
2. @thm:anrh-mobius ispatında, @lem:anrh-log-zeta lemmasının yalnızca Adım 1'deki sınırını kullanırsak hangi adım başarısız olur?
3. $\sigma(12)$'yi hesaplayın ve $n = 12$ için @eq:anrh-robin ve @eq:anrh-lagarias eşitsizliklerini test edin.
:::
