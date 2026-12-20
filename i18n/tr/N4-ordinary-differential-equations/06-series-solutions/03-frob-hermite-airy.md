---
title: Hermite ve Airy denklemleri
source: content/N4-ordinary-differential-equations/06-series-solutions/03-frob-hermite-airy.md
source_hash: "f6ce2396"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Polinom katsayılı iki denklem daha, bir seri çözümün yapabileceği iki şeyi gösterir. Hermite denkleminde seri, Legendre denkleminde olduğu gibi, bir parametrenin özel değerleri için sonlanır. Airy denkleminde seri hiçbir zaman sonlanmaz ve çözümler $t = 0$ noktasında karakter değiştirir.

## Hermite denklemi

$\mu$ gerçek bir parametre olmak üzere şu denkleme **Hermite denklemi** (Hermite's equation) denir:
$$ y'' - 2t y' + 2\mu y = 0 $$ {#eq:frob-hermite}
Katsayıları polinom olduğundan, @thm:frob-analytic gereğince her çözüm, $\mathbb{R}$ üzerinde her yerde Taylor serisinin toplamıdır. Terimler $t^k$ katsayısına $(k + 2)(k + 1) a_{k+2}$, $-2k a_k$ ve $2\mu a_k$ katkılarını verir, bu yüzden şu bağıntı çıkar:
$$ a_{k+2} = \frac{2(k - \mu)}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-hermite-recurrence}
Yine bir çift ve bir tek çözüm vardır. $\mu = n$ negatif olmayan bir tam sayı ise, çiftliği $n$'ninkiyle aynı olan seri $n$ derecesinde durur. Baş katsayısı $2^n$ olan polinom çözüm, Hermite polinomu $H_n$'dir:
$$ H_0 = 1 , \quad H_1 = 2t , \quad H_2 = 4t^2 - 2 , \quad H_3 = 8t^3 - 12 t , \quad H_4 = 16 t^4 - 48 t^2 + 12 . $$
Bu polinomların Rodrigues türünden bir formülü vardır: $H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$. Ayrıca $\mathbb{R}$ üzerinde $e^{-t^2}$ ağırlığına göre ortogonaldirler. Bunlar @exr:frob-hermite-recurrence ve @exr:frob-hermite-orthogonal alıştırmalarında ispatlanır.

Hermite denklemi, kuantum mekaniğindeki harmonik osilatörden gelir. $u = e^{-t^2/2} y$ koyun. O zaman $u' = e^{-t^2/2} (y' - t y)$ ve $u'' = e^{-t^2/2} (y'' - 2t y' + (t^2 - 1) y)$ olur, bu yüzden @eq:frob-hermite şuna dönüşür:
$$ -u'' + t^2 u = (2\mu + 1) \, u . $$ {#eq:frob-oscillator}
Fizik birimlerinde $-u'' + t^2 u$, $t^2$ potansiyelindeki bir parçacığın enerjisidir ve bir durum, $\int u^2 < \infty$ koşulunu sağlayan bir $u$ çözümüdür. $H_n e^{-t^2/2}$ fonksiyonları, $2n + 1$ enerjili bu tür durumlardır. @fig:frob-hermite ilk dördünü gösteriyor.

::: figure fig:frob-hermite {fig=n4-frob-hermite width=0.9}
$n = 0, 1, 2, 3$ için $H_n(t) \, e^{-t^2/2}$ fonksiyonları. Hepsinin karesinin integrali aynı olsun diye $\sqrt{2^n n!}$ ile bölünmüştür. $n$. fonksiyonun $n$ sıfırı vardır. Büyük $|t|$ için hepsi $e^{-t^2/2}$ gibi azalır.
:::

Diğer $\mu$ değerleri için iki seri de sonlanmaz. O zaman @eq:frob-hermite-recurrence içindeki $a_{k+2}/a_k$ oranı, büyük $k$ için $2/k$'ya yakındır. Bu, $e^{t^2} = \sum_m t^{2m}/m!$ serisinde $t^k$ katsayılarının oranıdır. Bu da çözümlerin $e^{t^2}$ gibi, $u$'nun ise $e^{t^2/2}$ gibi büyüdüğünü düşündürür. Bunu kesin hâle getirmek mümkündür. O zaman durum veren tek çözümler polinomlardır ve osilatörün enerjileri tek sayılardır.

## Airy denklemi

Çözümleri bir noktanın bir yanında salınan, öbür yanında büyüyen ya da sönümlenen en basit denklem, **Airy denklemi** (Airy's equation) olarak bilinen $y'' = t y$ denklemidir. Işığı bir kostiğin yakınında, örneğin bir gökkuşağının parlak kenarının yakınında tanımlar ve $Q$'nun basit bir sıfırı yakınında her $y'' = Q(t) y$ denklemi için modeldir. Kısım 1, iki serisini bulmuştu: @eq:frob-airy-series, $y_1(0) = 1$, $y_1'(0) = 0$ olan $y_1$ ve $y_2(0) = 0$, $y_2'(0) = 1$ olan $y_2$.

Uygulamada kullanılan çözümler başka birleşimlerdir. Şunları alın:
$$ c_1 = \frac{3^{-2/3}}{\Gamma(\frac23)} = 0.355028\ldots , \qquad c_2 = \frac{3^{-1/3}}{\Gamma(\frac13)} = 0.258819\ldots , $$
burada $\Gamma$, N1'deki [[gamma-function|gama fonksiyonudur]]. Airy fonksiyonları şunlardır:
$$ \mathrm{Ai} = c_1 y_1 - c_2 y_2 , \qquad \mathrm{Bi} = \sqrt{3} \, ( c_1 y_1 + c_2 y_2 ) . $$ {#eq:frob-ai-bi}
Wronskiyenleri, $\Gamma(\frac13) \Gamma(\frac23) = 2\pi/\sqrt{3}$ yansıma formülü gereğince $W(\mathrm{Ai}, \mathrm{Bi}) = 2\sqrt{3} \, c_1 c_2 = 1/\pi$'dir. Çarpanlar, $+\infty$ yanındaki davranışa göre seçilmiştir: $\mathrm{Ai}$, orada bir çarpan farkıyla sönümlenen çözümdür. $\mathrm{Bi}$ ise $t < 0$ yanında $\mathrm{Ai}$ ile aynı büyüklükte olan büyüyen bir çözümdür.

İki rejim denklemden okunabilir. $t > 0$ için katsayı pozitiftir ve bir çözüm pozitif olduğu yerde dışbükeydir. Bir $t_0 > 0$ noktasında pozitif ve artan olan bir çözüm öyle kalır ve büyür. $t < 0$ için denklem $y'' + |t| y = 0$ olur. Bu, frekansı $\sqrt{|t|}$ olup sola doğru artan bir osilatördür. Sıfırlar birbirine yaklaşır ve genlik azalır.

Kesin biçimler, N23'ün geliştirdiği asimptotik açılımlar teorisinden gelir. $\zeta = \frac23 t^{3/2}$ olmak üzere, $t \to +\infty$ için şu bağıntılar geçerlidir:
$$ \mathrm{Ai}(t) \sim \frac{e^{-\zeta}}{2 \sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(t) \sim \frac{e^{\zeta}}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-plus}
ve
$$ \mathrm{Ai}(-t) \sim \frac{\cos(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(-t) \sim -\frac{\sin(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-minus}
burada $f \sim g$, $f/g \to 1$ demektir; salınan fonksiyonlar için ise farkın $t^{-1/4}$ ile karşılaştırıldığında küçük olduğu anlamına gelir [@olver2026, 9.7]. $\zeta$ üssü $\int_0^t \sqrt{s} \, ds$ integralidir: $y'' = t y$ denklemi her noktanın yakınında $\sqrt{t_0}$ hızıyla $y'' = t_0 y$ gibi davranır ve hızlar yol boyunca toplanır. @fig:frob-airy fonksiyonları bu biçimlerle karşılaştırıyor.

::: figure fig:frob-airy {fig=n4-frob-airy width=0.9}
$-12 \le t \le 2.5$ için $\mathrm{Ai}$ (sürekli çizgi) ve $\mathrm{Bi}$ (kesikli çizgi). $t < 0$ için @eq:frob-airy-minus içindeki $\pm 1/(\sqrt{\pi} \, |t|^{1/4})$ zarfı da ince çizgiyle gösterilmiştir. İki fonksiyon da zarfın içinde salınır ve sırayla ona değer. $t > 0$ için noktalı eğriler @eq:frob-airy-plus biçimleridir. Bu biçimlerin fonksiyonlara oranı $t$ büyüdükçe 1'e yakınsar. $t = 2.5$ noktasında biçimler fonksiyonlara $\%4$ yakınlıktadır.
:::

::: example ex:frob-airy-ratio (Büyüme ne kadar büyüktür)
$t = 2$ noktasında @eq:frob-airy-plus biçimleri $\mathrm{Ai}(2) \approx 0.0360$ ve $\mathrm{Bi}(2) \approx 3.13$ verir. Gerçek değerler $0.0349$ ve $3.30$'dur. $t = 10$ noktasında $\mathrm{Bi}/\mathrm{Ai}$ oranı yaklaşık $2 e^{2\zeta} = 2 e^{42.2}$'dir, yani yaklaşık $4 \cdot 10^{18}$. $y'' = t y$ denklemini $0$'dan $10$'a kadar $\mathrm{Ai}$'nin başlangıç değerleriyle integralini alan bir program, başlangıç değerlerinde $10^{-16}$ büyüklüğünde bir hata yapar ve hata $\mathrm{Bi}$ gibi büyür. Bu durumda hesaplanan çözüme büyüyen kısım egemen olur. Büyük $t$ için $\mathrm{Ai}$'yi hesaplamak için sağdan sola integral alınır; orada $\mathrm{Ai}$ büyüyen çözümdür. Ya da @eq:frob-airy-plus daha fazla terimle kullanılır.
:::

::: check chk:frob-hermite-airy
1. @eq:frob-hermite-recurrence ile $H_4$'ü bulun ve baş katsayısını kontrol edin.
2. $u = e^{-t^2/2}$ fonksiyonunun @eq:frob-oscillator denklemini çözdüğünü kontrol edin ve enerjisini bulun.
3. @eq:frob-airy-minus biçiminin öngördüğü, $\mathrm{Ai}(-t)$ fonksiyonunun ilk sıfırını bulun ve $2.33811$ ile karşılaştırın.
:::
