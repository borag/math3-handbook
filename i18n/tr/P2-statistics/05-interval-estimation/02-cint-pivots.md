---
title: Pivotlar
source: content/P2-statistics/05-interval-estimation/02-cint-pivots.md
source_hash: "59fc67e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:cint-uniform-max içindeki aralık, dağılımı $\theta$'ya bağlı olmayan bir nicelikten, yani $\frac{M}{\theta}$'dan çıkmıştı. Kesin aralıkların genel yöntemi budur.

::: definition def:cint-pivot (Pivot)
Veriye ve parametreye bağlı, $P_\theta$ altındaki dağılımı her $\theta \in \Theta$ için aynı ve bilinen bir $Q(X, \theta)$ fonksiyonuna **pivot** denir.
:::

::: lean def:cint-pivot
:::

Pivot bir istatistik değildir, çünkü $\theta$ içerir. $\sigma$ bilinen normal bir örneklem için $\frac{\sqrt n(\bar X_n - \mu)}{\sigma}$, dağılımı $\mathcal N(0, 1)$ olan bir pivottur. $\sigma$ bilinmiyorsa onun yerine $S_n$ koyun: @cor:sdist-t-normal-sample gereğince $\frac{\sqrt n(\bar X_n - \mu)}{S_n}$ her $\mu$ ve $\sigma$ için $t(n - 1)$ dağılımına sahiptir.

::: theorem thm:cint-pivot-interval (Bir pivottan aralıklar)
$Q(X, \theta)$, dağılım fonksiyonu $G$ sürekli olan bir pivot olsun. $\alpha_1 + \alpha_2 = \alpha$ olacak biçimde $\alpha_1, \alpha_2 \ge 0$ olsun ve $a$ ile $b$, $G(a) = \alpha_1$ ve $G(b) = 1 - \alpha_2$ koşulunu sağlayan sayılar olsun. O zaman şu küme, kesin düzeyi $1 - \alpha$ olan bir güven kümesidir:
$$ C(X) = \{\theta \in \Theta : a \le Q(X, \theta) \le b\} $$
Her $x$ için $\theta \mapsto Q(x, \theta)$ sürekli ve kesin monoton ise $C(X)$ bir aralıktır.
:::

::: proof
Her $\theta$ için $\{\theta \in C(X)\}$ ve $\{a \le Q(X, \theta) \le b\}$ olayları aynıdır. $P_\theta$ altında $Q(X, \theta)$ değişkeninin dağılım fonksiyonu $G$'dir ve süreklidir, dolayısıyla $P(Q = a) = 0$ olur ve şu eşitlik elde edilir:
$$ P_\theta(\theta \in C(X)) = G(b) - G(a) = 1 - \alpha_2 - \alpha_1 = 1 - \alpha . $$
$Q(x, \cdot)$ sürekli ve kesin artan ise $a \le Q(x, \theta) \le b$ koşulunu sağlayan $\theta$ kümesi, $Q(x, \theta) = a$ ve $Q(x, \theta) = b$ denklemlerinin çözümleri arasındaki, $\Theta$'ya kırpılmış aralıktır. Azalan bir $Q$ için durum aynıdır, yalnızca uçlar yer değiştirir.
:::

::: lean thm:cint-pivot-interval
:::

Olağan seçim $\alpha_1 = \alpha_2 = \frac\alpha2$, yani eşit kuyruklardır. @fig:cint-pivot, $t$ pivotu için pivotun dağılımından aralığa geçişi gösteriyor.

::: theorem thm:cint-t-interval ($t$ aralığı)
$X_1, \ldots, X_n$, $\mathcal N(\mu, \sigma^2)$ dağılımından bir örneklem olsun; $n \ge 2$ ve iki parametre de bilinmiyor. O zaman şu aralık, $\mu$ için kesin düzeyi $1 - \alpha$ olan bir güven aralığıdır:
$$ \bar X_n \pm t_{n-1, \alpha/2} \frac{S_n}{\sqrt n} $$
:::

::: proof
$T = \frac{\sqrt n(\bar X_n - \mu)}{S_n}$ pivotu her $(\mu, \sigma)$ için $t(n - 1)$ dağılımına sahiptir (@cor:sdist-t-normal-sample) ve dağılım fonksiyonu süreklidir. $a = -t_{n-1,\alpha/2}$ ve $b = t_{n-1,\alpha/2}$ alın; dağılım simetriktir, bu yüzden iki kuyruğun kütlesi de $\frac\alpha2$'dir. $\mu \mapsto T$ dönüşümü kesin azalandır ve $-t_{n-1,\alpha/2} \le T \le t_{n-1,\alpha/2}$ koşulu $\bar X_n - t_{n-1,\alpha/2} \frac{S_n}{\sqrt n} \le \mu \le \bar X_n + t_{n-1,\alpha/2} \frac{S_n}{\sqrt n}$ ile aynıdır. Düzeyi @thm:cint-pivot-interval verir.
:::

::: lean thm:cint-t-interval
:::

Bu aralığa **t aralığı** (t interval) denir. $t_{n-1, \alpha/2}$ noktası $z_{\alpha/2}$'den büyüktür; fazladan genişlik, $\sigma$'nın kestirilmesinin bedelidir. $\alpha = 0.05$ için $t_{9, 0.025} = 2.262$, $t_{29, 0.025} = 2.045$ ve limit $z_{0.025} = 1.960$'tır.

::: example ex:cint-drug-one (Birinci ilaç)
Uyku verisinin (@ex:desc-sleep-pairs) ilk sütununda $n = 10$, $\bar x = 0.75$ ve $s^2 = 3.201$ vardır; yani $s = 1.789$ ve standart hata $\frac{s}{\sqrt{10}} = 0.566$'dır. $t_{9,0.025} = 2.262$ ile, ortalama ek uyku için $\%95$'lik aralık şudur:
$$ 0.75 \pm 2.262 \cdot 0.566 = 0.75 \pm 1.280 = [-0.53, 2.03] . $$
Aralık 0'ı içerir: veri, birinci ilacın uykuyu artırdığını göstermiyor.
:::

::: figure fig:cint-pivot {fig=p2-cint-pivot width=1}
Bir pivottan aralığa geçiş. Üstte: $-2.262$ ile $2.262$ arasında 0.95 merkezî alanı olan $t(9)$ yoğunluğu. Altta: $\frac{0.75 - \mu}{0.566}$ pivotunun bu aralığa düştüğü $\mu$ değerleri, yani @ex:cint-drug-one içindeki $[-0.53, 2.03]$ aralığı.
:::

## Bir varyans ve bir hız

::: proposition prop:cint-variance-interval (Normal bir varyans için aralık)
$\mathcal N(\mu, \sigma^2)$ dağılımından $n \ge 2$ büyüklüğünde bir örneklem için şu aralık, $\sigma^2$ için kesin düzeyi $1 - \alpha$ olan bir güven aralığıdır:
$$ \Bigl[ \frac{(n-1) S_n^2}{\chi^2_{n-1, \alpha/2}}, \; \frac{(n-1) S_n^2}{\chi^2_{n-1, 1 - \alpha/2}} \Bigr] $$
Uçlarının karekökleri $\sigma$ için bir aralık verir.
:::

::: proof
@thm:sdist-normal-sample gereğince $Q = \frac{(n-1) S_n^2}{\sigma^2}$ her $(\mu, \sigma)$ için $\chi^2(n - 1)$ dağılımına sahiptir; dolayısıyla dağılım fonksiyonu sürekli olan bir pivottur. $Q$, $\sigma^2$'nın azalan fonksiyonudur ve $\chi^2_{n-1,1-\alpha/2} \le Q \le \chi^2_{n-1,\alpha/2}$ koşulu aralığı verir. $\sigma^2 \mapsto \sigma$ dönüşümü artandır, bu yüzden $\sigma^2$ ve $\sigma$ için olaylar aynıdır.
:::

::: lean prop:cint-variance-interval
:::

::: example ex:cint-sleep-variance (Uyku kazançlarının yayılımı)
On uyku farkı için $s^2 = 1.513$'tür. $\chi^2_{9, 0.025} = 19.023$ ve $\chi^2_{9, 0.975} = 2.700$ ile $\sigma^2$ için aralık şudur:
$$ \Bigl[ \frac{9 \cdot 1.513}{19.023}, \frac{9 \cdot 1.513}{2.700} \Bigr] = [0.716, 5.042] , $$
$\sigma$ için aralık da $[0.846, 2.245]$ saattir. Aralık $s = 1.230$ çevresinde simetrik değildir, çünkü [[chi-squared-distribution|ki-kare dağılımı]] çarpıktır (@fig:cint-chi-squared). On değerle veri, $\sigma$'yı ancak yaklaşık 2.7 katlık bir çarpan içinde belirler.
:::

::: figure fig:cint-chi-squared {fig=p2-cint-chi-squared width=1}
Solda: kütlesi 0.025 olan kuyrukları 2.700 ve 19.023 noktalarında kesilmiş $\chi^2(9)$ yoğunluğu. Kesim noktaları 9 olan ortalama çevresinde simetrik değildir. Sağda: uyku farklarından elde edilen $\sigma^2$ için $[0.716, 5.042]$ aralığı; $s^2 = 1.513$ kestirimi sol ucuna yakındır.
:::

Aynı yöntem normal modelin dışında da işler. $X_1, \ldots, X_n$ hızı $\lambda$ olan üstel değişkenlerse $\lambda X_i$ hızı 1 olan üstel değişkendir ve $2\lambda X_i$ değişkeni $\chi^2(2)$ dağılımına sahiptir, çünkü $\chi^2(2)$ ortalaması 2 olan üstel dağılımdır. @prop:sdist-chi-squared-additive gereğince $2 \lambda \sum_i X_i$ pivotu $\chi^2(2n)$ dağılımına sahiptir.

::: example ex:cint-exponential-rate (Canan'ın bekleme süreleri)
Canan'ın Bölüm 4'teki beş bekleme süresinin toplamı $\sum x_i = 6.5$ dakikadır (@ex:mle-exponential-likelihood); en çok olabilirlik kestirimi $\hat\lambda = \frac{5}{6.5} = 0.769$'dur. $\chi^2_{10, 0.975} = 3.247$ ve $\chi^2_{10, 0.025} = 20.483$ ile $3.247 \le 2\lambda \cdot 6.5 \le 20.483$ olayı, dakika başına hız için $\%95$'lik şu aralığı verir:
$$ \Bigl[ \frac{3.247}{13}, \frac{20.483}{13} \Bigr] = [0.250, 1.576] $$
Beş değer, hızı altı kattan fazla bir çarpanla belirsiz bırakır.
:::

## Tek yönlü sınırlar

Bazen yalnızca bir yan önemlidir: bir ilaç en az belli bir miktar uyku eklemelidir, bir parça en az belli bir süre dayanmalıdır. $\alpha$'nın tamamını tek bir kuyruğa koyun. $t$ pivotundan, $P(T \le t_{n-1,\alpha}) = 1 - \alpha$ olduğu için $\bar X_n - t_{n-1,\alpha} \frac{S_n}{\sqrt n}$, $\mu$ için $1 - \alpha$ düzeyinde bir alt güven sınırıdır. Uyku farkları için $t_{9, 0.05} = 1.833$ ile $\%95$'lik alt sınır $1.58 - 1.833 \cdot 0.389 = 0.87$ saattir. Bu değer, iki yönlü aralığın sol ucu olan 0.70'ten yüksektir, çünkü $\%5$'in tamamını tek yana koyar.

::: pitfall pit:cint-normality (Kesin düzeyler modeli gerektirir)
$t$ aralığı ve $\sigma^2$ için aralık, kesin düzeye yalnızca normal veride sahiptir. $n = 10$ olan üstel veri için $200\,000$ örneklemli bir simülasyon, $\%95$'lik $t$ aralığı için 0.900, $\sigma^2$ aralığı için 0.764 kapsama verir. $n = 100$ için $t$ aralığı, merkezî limit teoremi ve [[slutsky-theorem|Slutsky teoremi]] sayesinde 0.942'ye toparlanır. $\sigma^2$ aralığı ise 0.691 ile daha da kötüleşir, çünkü $S_n^2$'nın varyansı dördüncü momente bağlıdır ve ki-kare dağılımı normal olanı varsayar. Bir varyans aralığına güvenmeden önce verinin biçimine bakın.
:::

::: check chk:cint-pivots
1. Büyüklüğü 16 olan normal bir örneklemde $\bar x = 20.3$ ve $s = 2.4$'tür. $\mu$ için $\%95$'lik $t$ aralığını bulun.
2. Normal modelde $\frac{\bar X_n - \mu}{S_n}$'nin bir pivot olduğunu, $\bar X_n - \mu$'nün ise olmadığını gösterin.
3. $\chi^2_{9, 0.90} = 4.168$ ile uyku farklarından $\sigma^2$ için $\%90$'lık üst güven sınırını bulun.
:::
