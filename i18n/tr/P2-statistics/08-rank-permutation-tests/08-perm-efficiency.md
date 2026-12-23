---
title: Etkinlik
source: content/P2-statistics/08-rank-permutation-tests/08-perm-efficiency.md
source_hash: "7bed9f4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir rank testi her sürekli dağılım için düzeyini tutar. Veri normal olduğunda güçte ne kaybeder, normal olmadığında ne kazanır? Bu kısım kaybı bir örneklem büyüklükleri oranıyla ölçer ve Wilcoxon testinin $t$ testine karşı kaybının hiçbir zaman büyük olmadığını ispatlar.

## Asimptotik göreli etkinlik

Yoğunluğu $f(x - \theta)$ olan bir tek örneklem problemi alın; burada $f$, 0 etrafında simetriktir ve varyansı $\sigma^2$'dir. $H_0 : \theta = 0$ hipotezini $\theta > 0$ karşısında test edin. $\alpha$ düzeyindeki iki test, aynı alternatifte aynı [[power-function|güç]] için gereksindikleri örneklem büyüklükleriyle karşılaştırılabilir. Sabit bir alternatif için iki güç de 1'e yakınsar; bu yüzden karşılaştırma, $n$ büyüdükçe $H_0$'a yaklaşan alternatifleri kullanır.

::: definition def:perm-are (Asimptotik göreli etkinlik) {lean="none: a limit of the least sample sizes over all levels, powers and sequences of alternatives; the module has no families of tests with their power functions"}
$\alpha$'yı ve bir $\beta \in (\alpha, 1)$ gücünü sabitleyin. $\theta_\nu \to 0$ alternatifleri için, $\alpha$ düzeyindeki 1. ve 2. testlerin $\theta_\nu$ noktasında $\beta$ gücüne ulaştığı en küçük örneklem büyüklükleri $n_1(\nu)$ ve $n_2(\nu)$ olsun. $\frac{n_1(\nu)}{n_2(\nu)}$ oranının limiti varsa ve $\alpha$'ya, $\beta$'ya ve $\theta_\nu$ dizisine bağlı değilse bu limite 2. testin 1. teste göre **asimptotik göreli etkinlik** (asymptotic relative efficiency) değeri denir.
:::

0.9'luk bir etkinlik, 2. testin 1. testin yaklaşık $\frac{1}{0.9} = 1.11$ katı gözleme ihtiyaç duyduğu anlamına gelir. Pitman'ın yöntemi onu istatistiklerin ortalamalarından ve varyanslarından hesaplar [@vandervaart1998, Bölüm 14]. Bir testin büyük $T_n$ değerlerinde reddettiğini ve $\theta = 0$ yakınında, $\mu$ türevlenebilir ve $\tau$ sürekli olmak üzere, $\sqrt n \, (T_n - \mu(\theta))/\tau(\theta)$'nın $\theta$'ya göre yeterince düzgün biçimde standart normal dağılıma yakınsadığını varsayın. Testin etkililiği $e = \frac{\mu'(0)^2}{\tau(0)^2}$'dir ve 2. testin 1. teste göre etkinliği $\frac{e_2}{e_1}$'dir. Bu sonucu ispatsız kullanıyoruz.

::: proposition prop:perm-are-sign (İşaret testinin etkinliği) {lean="none: rests on def:perm-are"}
$f$, 0'da sürekli ve $f(0) > 0$ olsun. İşaret testinin [[t-test|$t$ testine]] (@prop:hyt-t-test) göre etkinliği $4 \sigma^2 f(0)^2$'dir. Normal dağılım için bu değer $\frac{2}{\pi} = 0.637$'dir.
:::

::: proof
$t$ testi için $T_n = \bar X$ alın: $\mu(\theta) = \theta$ ve $\tau = \sigma$, dolayısıyla $e_t = \frac{1}{\sigma^2}$. $\sigma$ yerine örneklem standart sapmasını koymak, Slutsky teoremi gereğince limiti değiştirmez (@thm:sdist-slutsky). İşaret testi için $1\{X_i > 0\}$ göstergelerinin ortalaması olan $T_n = \frac Sn$ değerini alın: $\mu(\theta) = P_\theta(X > 0) = \int_{-\theta}^\infty f(x) \, dx$, dolayısıyla $\mu'(0) = f(0)$, ve $\tau(0) = \frac12$. Böylece $e_s = 4 f(0)^2$ olur ve oran $4 \sigma^2 f(0)^2$'dir. Normal dağılım için $f(0) = \frac{1}{\sigma \sqrt{2\pi}}$ değeri $\frac{4}{2\pi}$ verir.
:::

Demek ki normal veri için işaret testi $t$ testinin yaklaşık $\frac{\pi}{2} = 1.57$ katı gözleme ihtiyaç duyar. $\sigma^2 = 2$ ve $f(0) = \frac12$ olan $f(x) = \frac12 e^{-|x|}$ Laplace dağılımı için etkinlik 2'dir.

İşaretli rank testi için aynı yöntem $12 \bigl(\int f^2\bigr)^2$ etkililiğini verir ve $t$ testine göre etkinlik şudur:
$$ e_{W, t}(f) = 12 \, \sigma^2 \Bigl( \int_{-\infty}^\infty f(x)^2 \, dx \Bigr)^2 . $$ {#eq:perm-are-wilcoxon}
Aynı değer, rank toplamı testinin [[two-sample-t-test|iki örneklem t testine]] (@prop:hyt-two-sample) karşı etkinliği için de geçerlidir [@hodges1956]. Normal dağılım için $\int f^2 = \frac{1}{2 \sigma \sqrt \pi}$ olduğundan $e_{W,t} = \frac{3}{\pi} = 0.955$ olur. Laplace dağılımı için bu değer 1.5'tir; [[cauchy-distribution|Cauchy dağılımı]] için ise $t$ testi çöker ve etkinlik sonsuzdur.

## Hodges ve Lehmann sınırı

::: theorem thm:perm-hodges-lehmann-bound (Wilcoxon testinin etkinliği en az 0.864'tür)
Varyansı sonlu ve $\sigma^2 > 0$ olan her $f$ yoğunluğu için şu eşitsizlik geçerlidir:
$$ 12 \, \sigma^2 \Bigl(\int f^2\Bigr)^2 \ge \frac{108}{125} = 0.864 , $$
ve eşitlik, $[-\sqrt5, \sqrt5]$ üzerinde $f(x) = \frac{3}{20\sqrt5} (5 - x^2)$, başka yerlerde 0 olan yoğunluk için sağlanır.
:::

::: proof
$f$'yi ötelemek $\int f^2$'yi de $\sigma^2$'yi de değiştirmez; $f_c(x) = \frac1c f(\frac xc)$ için $\int f_c^2 = \frac1c \int f^2$ olur ve varyans $c^2 \sigma^2$'dir. Bu yüzden sol taraf bu dönüşümler altında değişmez ve $f$'nin ortalamasının 0, varyansının 1 olduğunu varsayabiliriz. O zaman $\int f = 1$ ve $\int x^2 f = 1$ olur.

$a = \frac{3}{20\sqrt5}$, her $x$ için $g(x) = a(5 - x^2)$ ve $h = \max(g, 0)$ olsun; $h$, teoremdeki yoğunluktur. Her $x$ için $(f - h)^2 \ge 0$ eşitsizliği $f^2 \ge 2fh - h^2$ verir; $f \ge 0$ ve $h \ge g$ ise $fh \ge fg$ verir. Dolayısıyla şu bulunur:
$$ \int f^2 \ge 2 \int f g - \int h^2 = 2a(5 - 1) - \int h^2 = \frac{6}{5\sqrt5} - \int h^2 . $$
Doğrudan bir integral hesabı $\int h^2 = a^2 \int_{-\sqrt5}^{\sqrt5} (5 - x^2)^2 \, dx = a^2 \cdot \frac{80\sqrt5}{3} = \frac{3}{5\sqrt5}$ verir. Böylece $\int f^2 \ge \frac{3}{5\sqrt5}$ ve $12 (\int f^2)^2 \ge 12 \cdot \frac{9}{125} = \frac{108}{125}$ olur. $f = h$ için her adım bir eşitliktir ve $h$'nin varyansı 1'dir.
:::

::: lean thm:perm-hodges-lehmann-bound
:::

Hodges ve Lehmann bu sınırı 1956'da ispatladı [@hodges1956]. En kötü durumda Wilcoxon testi $t$ testinin $\frac{125}{108} = 1.16$ katı gözleme ihtiyaç duyar; ağır kuyruklarda ise çok daha azına ihtiyaç duyabilir. İşaret testinin böyle bir tabanı yoktur: düzgün dağılım için $4 \sigma^2 f(0)^2 = \frac13$ olur.

## Simülasyonla güç

Etkinlik, küçük kaydırmalar ve büyük örneklemler için bir limittir. @fig:perm-power içindeki resim $n = 20$ için gücü simülasyonla hesaplıyor. Normal veride $t$ testi ile Wilcoxon testi birbirine yakındır (0.5 kaydırmada güçleri 0.56 ve 0.54) ve işaret testi geride kalır (0.39). Cauchy verisinde sıra tersine döner: 1 kaydırmada $t$ testinin gücü 0.18, Wilcoxon testininki 0.51, işaret testininki 0.62'dir. Cauchy dağılımı için $4 f(0)^2 = \frac{4}{\pi^2}$, Wilcoxon testi için ise $12 (\int f^2)^2 = \frac{3}{\pi^2}$ olur; bu yüzden orada ikisinden daha iyisi işaret testidir.

::: figure fig:perm-power {fig=p2-perm-power width=0.82}
$n = 20$ ve bir $\theta$ kaydırması için 0.05 düzeyindeki iki yönlü tek örneklem testlerinin gücü; her $\theta$ için 2000 örneklemden (tohum 85). Eğriler $t$ testi (düz), Wilcoxon işaretli rank testi (kesikli) ve işaret testidir (noktalı). (a) Normal veri. (b) Cauchy verisi.
:::

Rank testleri veri normal olduğunda az şey kaybettirir ve ağır kuyruklara karşı korur. Bu kısmın sayılarının onlardan yana ortaya koyduğu gerekçe budur.

::: check chk:perm-efficiency
1. 2\. testin 1. teste göre etkinliği 0.637 ise, 1. test 100 gözleme ihtiyaç duyduğunda 2. test yaklaşık kaç gözleme ihtiyaç duyar?
2. Varyansı $\frac{\pi^2}{3}$ olan $f(x) = \frac{e^{-x}}{(1 + e^{-x})^2}$ lojistik yoğunluğu için işaret testinin $t$ testine göre etkinliğini bulun.
3. @thm:perm-hodges-lehmann-bound ispatı neden yalnızca $[-\sqrt5, \sqrt5]$ üzerinde $h = g$ olmasını değil, $h \ge g$ olmasını gerektirir?
:::
