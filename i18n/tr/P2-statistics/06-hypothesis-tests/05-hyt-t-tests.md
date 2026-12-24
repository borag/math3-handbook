---
title: Normal veriler için testler
source: content/P2-statistics/06-hypothesis-tests/05-hyt-t-tests.md
source_hash: "6a70b839"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

z testi, nadiren bilinen $\sigma$ standart sapmasını ister. Student istatistiği $\sigma$ yerine $S_n$ kullanır ve bunun bedelini normal dağılım yerine $t$ dağılımıyla öder. Bölüm 5'teki her pivot, aynı yolla bir test verir: parametreyi $H_0$ altındaki değerine sabitleyin, pivot da dağılımı bilinen bir istatistik olur.

## Tek örneklem

::: proposition prop:hyt-t-test (Tek örneklem t testi)
$X_1, \ldots, X_n$, $\mathcal N(\mu, \sigma^2)$ dağılımından $n \ge 2$ olan bir [[iid-sample]] olsun ve $T$ şöyle tanımlansın:
$$ T = \frac{\sqrt n (\bar X_n - \mu_0)}{S_n} . $$
$|T| > t_{n-1, \alpha/2}$ olduğunda $H_0 : \mu = \mu_0$ hipotezini reddeden testin büyüklüğü her $\sigma$ için $\alpha$'dır. $T > t_{n-1, \alpha}$ olduğunda $H_0 : \mu \le \mu_0$ hipotezini reddeden test de böyledir.
:::

::: proof
$\mu = \mu_0$ altında $T$, her $\sigma$ için $t(n-1)$ dağılımına sahiptir (@cor:sdist-t-normal-sample), dolayısıyla $P(|T| > t_{n-1, \alpha/2}) = \alpha$ olur. Tek yönlü test ve $\mu < \mu_0$ için $T = T_0 + \frac{\sqrt n (\mu - \mu_0)}{S_n}$ yazın. Burada $T_0 = \frac{\sqrt n (\bar X_n - \mu)}{S_n}$ ifadesi $t(n-1)$ dağılımına sahiptir. İkinci terim negatiftir, bu yüzden $P_\mu(T > t_{n-1,\alpha}) \le P(T_0 > t_{n-1,\alpha}) = \alpha$ olur ve eşitlik $\mu = \mu_0$ noktasında sağlanır.
:::

::: lean prop:hyt-t-test
:::

Buna **t testi** (t test) denir. İki yönlü test için p-değeri, gözlenen $t$ değeri için $2 P(t(n-1) \ge |t|)$ ifadesidir. `examples/P2/hypothesis` içindeki `OneSampleT` fonksiyonu $t$ değerini, serbestlik derecesini ve bu p-değerini döndürür.

::: example ex:hyt-sleep-t (Uyku verileri)
Uyku verilerinin (@ex:desc-sleep-pairs) on farkı şunlardır:
$$ 1.2, \; 2.4, \; 1.3, \; 1.3, \; 0.0, \; 1.0, \; 1.8, \; 0.8, \; 4.6, \; 1.4 , $$
Bunlar için $\bar d = 1.58$ ve $s = 1.230$ bulunur. Eşleştirilmiş bir tasarım farklardan oluşan tek bir örneklem verir ve $\mu = 0$ için t testi buna uygulanır (@prop:cint-paired):
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.230} = 4.062 , $$
Serbestlik derecesi 9'dur. İki yönlü p-değeri $2 P(t(9) \ge 4.062) = 0.0028$, tek yönlü p-değeri 0.0014'tür. 0.05 ve 0.01 düzeylerinin ikisinde de test reddeder: ikinci ilaç uykuyu artırıyor.
:::

`PairedT` fonksiyonu iki sütunu alır, farkları oluşturur ve `OneSampleT` fonksiyonunu çağırır. Uyku verilerinde $t = 4.0621$ ve $p = 0.0028$ döndürür.

## İki örneklem

::: proposition prop:hyt-two-sample (İki örneklem t testi)
$X_1, \ldots, X_m$ ve $Y_1, \ldots, Y_n$, sırasıyla $\mathcal N(\mu_1, \sigma^2)$ ve $\mathcal N(\mu_2, \sigma^2)$ dağılımlarından bağımsız örneklemler olsun; $m, n \ge 2$ olsun ve $S_p^2$ [[pooled-variance|birleştirilmiş varyans]] olsun. $H_0 : \mu_1 = \mu_2$ altında
$$ T = \frac{\bar X - \bar Y}{S_p \sqrt{\frac1m + \frac1n}} $$
istatistiği $t(m+n-2)$ dağılımına sahiptir. $|T| > t_{m+n-2, \alpha/2}$ olduğunda reddeden testin büyüklüğü $\alpha$'dır.
:::

::: proof
@thm:cint-two-sample-t teoreminin ispatı, $\frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{S_p \sqrt{1/m + 1/n}}$ ifadesinin tüm $\mu_1$, $\mu_2$ ve $\sigma$ değerleri için $t(m+n-2)$ dağılımına sahip olduğunu gösterir. $H_0$ altında $\mu_1 - \mu_2$ terimi 0'dır.
:::

::: lean prop:hyt-two-sample
:::

Buna **iki örneklem t testi** (two-sample t test) denir. Ayşe'nin pilleri için (@ex:cint-batteries) ortalamalar 19.825 ve 17.580 saattir ve $s_p^2 = \frac{7 \cdot 3.945 + 9 \cdot 1.753}{16} = 2.712$ bulunur. Böylece şu elde edilir:
$$ t = \frac{2.245}{\sqrt{2.712 \cdot (\frac18 + \frac1{10})}} = 2.874 , $$
Serbestlik derecesi 16, p-değeri 0.0110'dur. 0.05 düzeyinde A markası daha uzun dayanır.

Birleştirilmiş test, varyansların eşit olduğunu varsayar. **Welch testi** (Welch's test) bu varsayımı bırakır ve şu istatistiği kullanır:
$$ T_W = \frac{\bar X - \bar Y}{\sqrt{\frac{S_1^2}{m} + \frac{S_2^2}{n}}} , $$
$H_0$ altında bu istatistik, @prop:cint-welch önermesindeki yaklaşık $t_\nu$ dağılımına sahiptir. Piller için $t_W = 2.746$ ve $\nu = 11.71$ bulunur, dolayısıyla p-değeri 0.0181'dir. Bu değer birleştirilmiş testin p-değerinden büyüktür, çünkü Welch testi burada daha az serbestlik derecesi ve daha büyük bir standart hata kullanır. `TwoSampleT` ve `Welch` fonksiyonları iki testi de hesaplar.

## İki varyans

$\sigma_1^2$ ve $\sigma_2^2$ değerlerini karşılaştırmak için $F = \frac{S_1^2}{S_2^2}$ kullanın. $H_0 : \sigma_1 = \sigma_2$ altında bu istatistik $F_{m-1, n-1}$ dağılımına sahiptir (@def:sdist-f), çünkü $\frac{(m-1) S_1^2}{\sigma^2}$ ve $\frac{(n-1) S_2^2}{\sigma^2}$ bağımsız ki-kare değişkenleridir (@thm:sdist-normal-sample). İki yönlü F testi, $F > F_{m-1,n-1,\alpha/2}$ ya da $F < F_{m-1,n-1,1-\alpha/2}$ olduğunda reddeder. Piller için $F = \frac{3.945}{1.753} = 2.251$ ve serbestlik dereceleri $(7, 9)$'dur. Sınırlar 0.207 ve 4.197'dir, iki yönlü p-değeri 0.256'dır: veriler varyanslar arasında bir fark göstermiyor.

Bu, varyansların eşit olduğunu ispatlamaz (@pit:hyt-accept) ve F testi verinin normalliğine duyarlıdır. Birçok istatistikçi en baştan Welch testini kullanır.

## t testinin gücü

$\mu \ne \mu_0$ altında $T$ istatistiği artık $t$ dağılımına sahip değildir. $d = \frac{\mu - \mu_0}{\sigma}$, $\delta = \sqrt n\, d$ ve $k = n - 1$ yazın. O zaman şu olur:
$$ T = \frac{\sqrt n (\bar X_n - \mu_0) / \sigma}{S_n / \sigma} = \frac{Z + \delta}{\sqrt{V / k}} , $$
Burada $Z \sim \mathcal N(0, 1)$ ve $V = \frac{k S_n^2}{\sigma^2} \sim \chi^2(k)$ bağımsızdır. $T$'nin dağılımı, serbestlik derecesi $k$ ve merkezî olmama parametresi $\delta$ olan merkezî olmayan $t$ dağılımıdır. İki yönlü testin gücü $\mu$, $\sigma$ ve $n$'ye yalnızca $d$ ve $n$ aracılığıyla bağlıdır. $V = v$ verildiğinde güç, $c = t_{k, \alpha/2}$ için $P(|Z + \delta| > c \sqrt{v / k})$ olur ve güç, bunun $V$'nin dağılımı üzerinden ortalamasıdır. `examples/P2/hypothesis` içindeki `TPower` fonksiyonu bu integrali Simpson kuralıyla hesaplar.

`TPowerSim` fonksiyonu bunu simülasyonla kontrol eder; 20 000 tekrar ve sabit bir tohumla ikisinin farkı 0.01'i aşmaz. Tablo ve @fig:hyt-t-power, $\alpha = 0.05$ için gücü verir.

| $n$ | $d = 0.5$ | $d = 1$ |
|---|---|---|
| 5 | 0.141 | 0.401 |
| 10 | 0.293 | 0.803 |
| 20 | 0.565 | 0.989 |
| 40 | 0.869 | 1.000 |

::: figure fig:hyt-t-power {fig=p2-hyt-t-power width=1}
Büyüklüğü 0.05 olan iki yönlü t testinin gücü, etki büyüklüğü $d$'ye karşı; $n = 5$, 10, 20 ve 40 için, merkezî olmayan $t$ dağılımından. Kesikli çizgi 0.8 gücünü gösterir; $n = 10$ bu güce $d = 1$ civarında, $n = 40$ ise $d = 0.45$ civarında ulaşır.
:::

$n = 10$ ve $d = 1$ için, $\sigma$ bilindiğinde iki yönlü z testinin gücü $\Phi(\sqrt{10} - 1.96) = 0.885$'tir, t testinin gücü ise 0.803'tür. Aradaki fark, $\sigma$'yı on değerden kestirmenin bedelidir; kırk değerle bu fark küçüktür. Bir çalışmayı planlamak için önemli olan en küçük etkiyi seçin ve 0.8 ya da 0.9 gücü için $n$'yi bulun (@exr:hyt-t-power-compute).

::: pitfall pit:hyt-one-sided-after (Tarafı veriyi gördükten sonra seçmek)
0.05 düzeyindeki tek yönlü test $t > t_{k, 0.05}$ olduğunda reddeder; bu, iki yönlü testin $t_{k, 0.025}$ eşiğinden daha düşük bir çıtadır. Önce $\bar x - \mu_0$ farkının işaretine bakıp sonra o yönde test yaparsak, $|T| > t_{k, 0.05}$ olduğunda reddederiz. Gerçek büyüklük belirtilen düzeyin iki katı olan 0.10'dur. Tarafı veri görülmeden önce, sorudan yola çıkarak seçin ve nedenini söyleyin.
:::

::: check chk:hyt-t-tests
1. Dokuz torba pirincin ortalama kütlesi 996 g ve $s = 6$ g'dır. $t_{8, 0.025} = 2.306$ ile, 0.05 düzeyinde $\mu = 1000$ hipotezini $\mu \ne 1000$ karşısında test edin.
2. Uyku verilerinin eşleştirilmiş t testi neden 9 serbestlik derecesi kullanır, iki sütunun birleştirilmiş testi neden 18 kullanır?
3. İki yönlü t testinin $d$ noktasındaki gücünün $-d$ noktasındaki gücüne eşit olduğunu gösterin.
:::
