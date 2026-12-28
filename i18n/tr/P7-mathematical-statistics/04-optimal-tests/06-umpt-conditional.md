---
title: t testi ve Fisher'in kesin testi
source: content/P7-mathematical-statistics/04-optimal-tests/06-umpt-conditional.md
source_hash: "389d8fe3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Student'in t testi

$T = t$ verildiğinde dağılım $t$'ye bağlıdır, ama normal veriler için bir değişken değiştirmesi bunu ortadan kaldırır. $X_1, \ldots, X_n$ bağımsız ve dağılımları, iki parametresi de bilinmeyen $N(m, \sigma^2)$ olsun, $n \ge 2$. $\bar X$ ortalama ve $s^2 = \frac{1}{n - 1} \sum_i (X_i - \bar X)^2$ olsun.

::: proposition prop:umpt-t (t testleri en iyidir) {lean="none: Mathlib has no Student law"}
$0 < \alpha < 1$ ve $t_{obs} = \frac{\sqrt n \, (\bar X - m_0)}{s}$ olsun.

1. $t_{obs} > t_{n - 1, \alpha}$ için reddeden test, $m \le m_0$'ın $m > m_0$ karşısında $\alpha$ düzeyinde UMPU testidir.
2. $\lvert t_{obs} \rvert > t_{n - 1, \alpha/2}$ için reddeden test, $m = m_0$'ın $m \ne m_0$ karşısında $\alpha$ düzeyinde UMPU testidir.
:::

::: proof
Bütün verilerden $m_0$'ı çıkarın. Demek ki $m_0 = 0$ olduğunu varsayabiliriz. Verinin yoğunluğunun üssü $\theta U + \zeta T$'dir; burada
$$ U = \sum_i X_i , \quad T = \sum_i X_i^2 , \quad \theta = \frac{m}{\sigma^2} , \quad \zeta = - \frac{1}{2 \sigma^2} , $$
ve $\Omega = \mathbb{R} \times (-\infty, 0)$ açıktır. Hipotezler $\theta \le 0$ ve $\theta = 0$'dır.

$W = U/\sqrt T$ olsun. $\theta = 0$ için $W$'nin dağılımı, bütün veriler pozitif bir sabitle çarpılınca değişmez, bu yüzden $\sigma$'ya bağlı değildir. $T$ istatistiği @thm:smod-full-rank-complete gereğince $\theta = 0$ için yeterli ve tamdır. Basu teoremi (@thm:smod-basu) gereğince $W$ ve $T$, $\theta = 0$ için bağımsızdır. Demek ki $T = t$ verildiğinde $U = W \sqrt t$ değişkeninin, @ex:smod-normal-given-squares içindeki yoğunluk gereğince, simetrik ve atomsuz bir dağılımı vardır.

*Madde 1.* $\theta = 0$ için $P(W > c) = \alpha$ olsun. $U > c \sqrt T$ için reddeden test (a) satırının biçimindedir ve koşulunu sağlar, bu yüzden @thm:umpt-umpu-nuisance gereğince UMPU'dur. Şimdi
$$ t_{obs} = \frac{\sqrt n \, \bar X}{s} = \sqrt{n - 1} \, \frac{W/\sqrt n}{\sqrt{1 - W^2/n}} , $$ {#eq:umpt-t-w}
olur, çünkü $(n - 1) s^2 = T - U^2/n$'dir. Bu, $W \in (-\sqrt n, \sqrt n)$'nin kesin artan bir fonksiyonudur. Demek ki test büyük $t_{obs}$ için reddeder ve büyüklüğü ancak ve ancak kesim noktası $t_{n - 1, \alpha}$ ise $\alpha$'dır.

*Madde 2.* $P(\lvert W \rvert > c') = \alpha$ ile $\lvert U \rvert > c' \sqrt T$ için reddeden test (d) satırının biçimindedir. $T = t$ verildiğinde $U$'nun dağılımı $0$ etrafında simetriktir ve test simetriktir. Demek ki $E_0(U \phi \mid t) = 0 = \alpha E_0(U \mid t)$ olur ve iki koşul da sağlanır. @eq:umpt-t-w gereğince bu, iki yönlü t testidir.
:::

Aynı adımlar varyansı da ele alır. $S = (n - 1) s^2$ kareler toplamı $\bar X$'ten bağımsızdır (@thm:sdist-normal-sample). $U = \sum_i X_i^2 = S + n \bar X^2$ ve $T = \bar X$ olsun. $\bar X$ verildiğinde $U$, $S$ artı bir sabittir ve bu sabitten gelen terimler tablodaki koşullarda birbirini götürür. Demek ki @ex:umpt-variance içindeki yansız test, $r = n - 1$ ile, ortalama bilinmiyorsa UMPU'dur. Buna $\sigma \ge \sigma_0$'ın tek yönlü testi de dahildir.

## İki sayım ve iki oran

$X$ ve $Y$, ortalamaları $a \lambda_1$ ve $b \lambda_2$ olan bağımsız Poisson sayımları olsun; $a, b > 0$ süreleri bilinir. $X + Y = t$ verildiğinde $X$, olasılığı $\frac{a \lambda_1}{a \lambda_1 + b \lambda_2}$ olan binom dağılımlıdır. Demek ki $\lambda_1/\lambda_2$ için UMPU testler, kesim noktaları son kısımlardaki gibi olan binom testleridir.

İki oran için $X$ ve $Y$ bağımsız olsun; $X$, $m$ denemeli ve $p_1$ olasılıklı, $Y$, $n$ denemeli ve $p_2$ olasılıklı binom dağılımlı ve $0 < p_1, p_2 < 1$ olsun. Bahis oranlarının oranı $\frac{p_1 (1 - p_2)}{(1 - p_1) p_2}$'dir.

::: proposition prop:umpt-fisher (İki oran) {lean="none: Mathlib has no hypergeometric law and no optimal tests"}
$0 < \alpha < 1$ ve $\theta$, bahis oranlarının oranının logaritması olsun. $X + Y = t$ verildiğinde $X$'in $\theta = 0$ için dağılımı hipergeometriktir:
$$ P_0(X = x \mid t) = \binom{m}{x} \binom{n}{t - x} \Big/ \binom{m + n}{t} , $$ {#eq:umpt-hypergeometric}
Başka $\theta$'lar için olasılıkları $\binom{m}{x} \binom{n}{t - x} e^{\theta x}$ ile orantılıdır. $X > c(t)$ için reddeden, $X = c(t)$ için ise $\gamma(t)$ olasılıkla reddeden ve $t$ verildiğinde @eq:umpt-hypergeometric altındaki büyüklüğü $\alpha$ olan test, $p_1 \le p_2$'nin $p_1 > p_2$ karşısında $\alpha$ düzeyinde UMPU testidir. (d) satırının koşullarını sağlayan iki kesim noktalı test, $p_1 = p_2$'nin $p_1 \ne p_2$ karşısında UMPU testidir.
:::

::: proof
Ortak olasılıklar $\binom{m}{x} \binom{n}{y} p_1^x (1 - p_1)^{m - x} p_2^y (1 - p_2)^{n - y}$'dir. $\zeta = \ln \frac{p_2}{1 - p_2}$ ile, $x$ ve $y$ içeren çarpanın logaritması, $x$ ve $y$ içermeyen bir terim farkıyla $x (\theta + \zeta) + y \zeta = \theta x + \zeta (x + y)$'dir. Demek ki $U = X$, $T = X + Y$ ve, $(\theta + \zeta, \zeta)$ her değeri aldığından, $\Omega = \mathbb{R}^2$'dir. $t$ verildiğinde $X$'in olasılıkları $\binom{m}{x} \binom{n}{t - x} e^{\theta x}$ ile orantılıdır. $\theta = 0$ için bunların toplamı $\binom{m + n}{t}$'dir ($t$ elemanlı alt kümeleri sayın). $p_1 \le p_2$ hipotezi $\theta \le 0$ demektir. Şimdi @thm:umpt-umpu-nuisance teoremini kullanın.
:::

*Fisher'in kesin testi*, @eq:umpt-hypergeometric dağılımının gözlenen değerden başlayan kuyruğu en çok $\alpha$ ise reddeder. Bu, önermedeki testin çekiliş *olmadan* yapılanıdır. UMPU test değildir: büyüklüğü $\alpha$'dan, gücü UMPU testin gücünden küçüktür.

::: example ex:umpt-table (Yirmide on iki ile yirmide beş)
Bir tedavi $20$ hastadan $12$'sine, kontrol ise $20$ hastadan $5$'ine iyi geliyor. Toplam $17$ başarı verildiğinde, iki olasılık eşitse, birinci grupta $12$ ya da daha çok başarı olma olasılığı $0.0268$'dir (@fig:umpt-fisher). @eq:umpt-hypergeometric dağılımı burada $8.5$ etrafında simetriktir, çünkü gruplar eşit büyüklüktedir. Demek ki iki yönlü p-değeri olağan tanımların her birinde $0.0536$'dır: kuyruğun iki katı ya da gözlemin olasılığından büyük olmayan bütün olasılıkların toplamı.

$p_1 > p_2$ karşısında $0.05$ büyüklüğündeki UMPU test $X \ge 12$ için reddeder, $X = 11$ için ise $0.3165$ olasılıkla reddeder. $p_1 \ne p_2$ karşısındaki ise $X \le 4$ ve $X \ge 13$ için reddeder, $5$ ve $12$ için ise $0.919$ olasılıkla reddeder. Demek ki olağan iki yönlü test burada reddetmez, UMPU test ise $100$ çekilişin $92$'sinde reddeder.
:::

::: figure fig:umpt-fisher {fig=p7-umpt-fisher width=0.8}
İki olasılık eşitse, $20$'şer hasta ve toplam $17$ başarı için birinci gruptaki başarı sayısının dağılımı. Dolu sütunlar $12$'den başlayan değerlerdir ve toplamları $0.0268$'dir. Açık renkli sütunlar $5$'e kadar olan değerlerdir ve toplamları aynıdır.
:::

## Doğal sayıların bedeli

$p_1 = 0.6$, $p_2 = 0.25$ olsun ve test $p_1 > p_2$ karşısında $\alpha = 0.05$ ile yapılsın. Bütün tablolar üzerinden kesin bir toplam gücü verir:

| Her gruptaki hasta | $10$ | $20$ | $40$ |
| --- | --- | --- | --- |
| UMPU test | $0.456$ | $0.729$ | $0.943$ |
| Çekilişsiz Fisher testi | $0.329$ | $0.610$ | $0.909$ |

$20$ hasta için çekilişin değeri $0.12$'dir. Çekiliş hastalar hakkında hiçbir bilgi eklemez. Olağan testin büyüklüğünün $\alpha$'nın ne kadar altında olduğunu gösterir.

::: check chk:umpt-conditional
1. @prop:umpt-t önermesinin ispatı neden $n \ge 2$ gerektirir?
2. $P(X \ge 12) = 0.0268$ ve $P(X = 11) = 0.0734$ değerlerinden, @ex:umpt-table içindeki $0.05$ büyüklüğü için $\gamma$'yı bulun.
3. İki Poisson sayımı için hipotez, eşit sürelerle, $\lambda_1 = 2 \lambda_2$'dir. Buna hangi binom olasılığı karşılık gelir?
:::
