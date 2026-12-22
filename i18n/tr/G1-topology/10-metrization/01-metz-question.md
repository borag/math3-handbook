---
title: Metriklenebilirlik sorusu
source: content/G1-topology/10-metrization/01-metz-question.md
source_hash: "97644cf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir metrikten gelen topolojilerle gelmeyen topolojilerle karşılaştık (@ex:tsp-not-metrizable). Şimdi bu özelliğe bir ad veriyoruz.

::: definition def:metz-metrizable (Metriklenebilir uzay)
$X$ üzerinde açık kümeleri tam olarak $\mathcal{T}$'nin kümeleri olan bir $d$ metriği varsa $(X, \mathcal{T})$ topolojik uzayına **metriklenebilir** (metrizable) denir. Böyle bir metrik $\mathcal{T}$ ile uyumludur.
:::

::: lean def:metz-metrizable
:::

Metriklenebilir bir uzayın uyumlu birçok metriği vardır. $d$ bunlardan biriyse $2d$ ve $\min(d, 1)$ de uyumlu metriklerdir, çünkü açık kümeleri aynıdır. Demek ki metrik fazladan bir yapıdır ve metriklenebilirlik topolojinin bir özelliğidir. Bir homeomorfizma uyumlu bir metriği uyumlu bir metriğe taşır, bu yüzden metriklenebilir bir uzaya homeomorf olan bir uzay da metriklenebilirdir.

::: example ex:metz-first (Metriklenebilir uzaylar)
1. $\mathbb{R}^n$ uzayı, Öklid metriğiyle ya da $\max_i |x_i - y_i|$ metriğiyle metriklenebilirdir.
2. Ayrık bir uzay, her $B(x, 1)$ yuvarının $\{ x \}$ olduğu ayrık metrikle metriklenebilirdir.
3. Metriklenebilir bir $X$ uzayının bir $A$ alt uzayı metriklenebilirdir. $d$, $X$ ile uyumluysa $d$'nin $A$ üzerindeki kısıtlaması $A$ ile uyumludur, çünkü $B_A(a, r) = B(a, r) \cap A$ olur.
4. Çarpım topolojisiyle $[0, 1]^{\mathbb{N}}$ küpü metriklenebilirdir. Bölüm 9'da bu küpün, N3'teki Hilbert küpüne homeomorf olduğunu gösterdik ve Hilbert küpü bir metrik uzaydır.
:::

## Metriklenebilir bir uzay neye benzemelidir

Metrik uzayların yalnızca açık kümelere bağlı olan özellikleri her metriklenebilir uzaya geçer.

::: proposition prop:metz-necessary (Gerekli koşullar)
Metriklenebilir bir $X$ uzayı Hausdorff, normal ve birinci sayılabilirdir. Ayrıca $X$ için şu üç özellik denktir: ikinci sayılabilir olması, ayrılabilir olması, Lindelöf uzayı olması.
:::

::: proof
Uyumlu bir $d$ metriği seçelim. $x \ne y$ için $r = d(x, y)$ alalım. $B(x, r/2)$ ve $B(y, r/2)$ yuvarları ayrıktır, dolayısıyla $X$ Hausdorff'tur. @thm:sax-metric-normal gereğince normaldir. $x$'i içeren her $U$ açık kümesi bir $B(x, r)$ yuvarını içerir, bu yüzden $2^{-n} < r$ olduğunda $B(x, 2^{-n})$ yuvarını da içerir. Böylece $B(x, 2^{-n})$ yuvarları $x$ noktasında sayılabilir bir komşuluk tabanı oluşturur. Son ifade @thm:sax-second-countable teoreminin 2. maddesidir.
:::

::: lean prop:metz-necessary
:::

@prop:metz-necessary önermesindeki her özellik bir test verir. Bunlardan birini sağlamayan bir uzay metriklenebilir değildir. @fig:metz-necessary içindeki resim böyle üç uzayın yerini gösteriyor.

::: figure fig:metz-necessary {fig=g1-metz-necessary width=0.85}
Hausdorff uzayları; içlerinde normal uzaylar ve birinci sayılabilir uzaylar, birbiriyle kesişen iki bölge olarak gösterilmiştir. Metriklenebilir uzaylar iki bölgenin de içindedir. Sorgenfrey doğrusu $\mathbb{R}_\ell$ ikisinin de içindedir ve metriklenebilir değildir. $[0, \omega_1]$ ve $[0, 1]^{\mathbb{R}}$ uzayları normaldir ve birinci sayılabilir değildir, Moore düzlemi ise birinci sayılabilirdir ve normal değildir.
:::

::: example ex:metz-not-metrizable (Metriklenebilir olmayan uzaylar)
1. Sorgenfrey doğrusu ayrılabilirdir ve ikinci sayılabilir değildir (@prop:sax-sorgenfrey). Ayrılabilir metriklenebilir bir uzay ikinci sayılabilirdir, bu yüzden Sorgenfrey doğrusu metriklenebilir değildir. Diğer testleri yine de geçer: normaldir ve birinci sayılabilirdir.
2. Ordinallerin $[0, \omega_1]$ uzayı kompakttır ve Hausdorff'tur, dolayısıyla normaldir. $\omega_1$ noktasında birinci sayılabilir değildir. $W_1, W_2, \dots$ kümelerinin $\omega_1$ noktasının komşulukları olduğunu varsayalım. Her $W_n$, $\gamma_n$ sayılabilir olmak üzere bir $(\gamma_n, \omega_1]$ aralığını içerir. $\gamma_n$ ordinallerinin $\gamma$ supremumu sayılabilirdir, bu yüzden $(\gamma + 1, \omega_1]$, $\omega_1$'in hiçbir $W_n$ kümesini içermeyen bir komşuluğudur.
3. $[0, 1]^{\mathbb{R}}$ çarpımı @thm:tych-tychonoff gereğince kompakttır ve Hausdorff'tur, dolayısıyla normaldir. @exr:sax-rr-not-first alıştırmasındaki argümanla birinci sayılabilir değildir. Kısım 3 bunu her sayılamaz çarpım için ispatlar.
4. Moore düzlemi birinci sayılabilirdir ve normal değildir (@prop:sax-moore-plane).
:::

2\. maddedeki $[0, \omega_1)$ alt uzayı birinci sayılabilirdir ve normaldir, yine de metriklenebilir değildir. Dizisel kompakttır ve kompakt değildir (@prop:tcpt-omega-one). Bir metrik uzayda bu iki özellik @thm:cpt-sequential-equivalence gereğince denktir, bu yüzden hiçbir metrik onun topolojisini vermez.

Demek ki @prop:metz-necessary önermesindeki koşullar yeterli değildir. Sonraki kısımlar yeterli olan koşulları bulur. İlki sayılabilir bir tabandır.

::: check chk:metz-question
1. Sonlu bir $T_1$ uzayı metriklenebilir midir? Uyumlu bir metrik verin.
2. $X$ uzayı birinci sayılabilir ve normaldir, sayılabilir yoğun bir kümesi vardır ve sayılabilir bir tabanı yoktur. $X$ metriklenebilir olabilir mi?
3. Sorgenfrey doğrusunun $\mathbb{Q}$ alt uzayı metriklenebilir midir? (Sayılabilir bir regüler uzay, birinci sayılabilirse sayılabilir bir tabanı vardır.)
:::
