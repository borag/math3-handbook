---
title: Kestiriciler
source: content/P2-statistics/03-point-estimation/02-pest-estimators.md
source_hash: "e93cb1d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fabrika makinelerini yaptığı sırayla $1, 2, \dots, N$ diye numaralandırıyor. Sara numaraları 14, 61, 33, 87 ve 52 olan beş makine görüyor. Fabrika kaç makine yapmıştır? Akla iki cevap geliyor. Numaralar $1, \dots, N$ üzerine eşit biçimde yayılmıştır, bu yüzden ortalamaları ortadaki $\frac{N+1}{2}$ değerine yakın olmalıdır. Ortalama 49.4'tür ve bu, $2 \cdot 49.4 - 1 = 97.8$ sonucunu verir. Ya da en büyük numaradan, 87'den başlayabiliriz. Beş sayı $1, \dots, N$ dizisini parçalara böler ve 87'nin üstündeki boşluk, yaklaşık olarak sayılar arasındaki ortalama boşluk kadar olmalıdır. Bu da $87 + \frac{87}{5} - 1 = 103.4$ sonucunu verir. Sara hangi kurala güvenmelidir? Bunu yanıtlamak için her kurala bir rastgele değişken gibi bakarız ve olabilecek bütün örneklemler üzerinde nasıl davrandığını sorarız.

## Kestiriciler ve yanlılık

::: definition def:pest-estimator (Kestirici)
$\{P_\theta : \theta \in \Theta\}$, $X$ verisi için bir model olsun ve $g(\theta)$ bilmek istediğimiz sayı olsun. $g(\theta)$ için bir **kestirici** (estimator), $g(\theta)$'yı kestirmek için kullanılan bir $T = t(X)$ istatistiğidir. Burada $t$, örnek uzay üzerinde bilinen bir fonksiyondur ve $\theta$'ya bağlı değildir. Gözlenen verideki $t(x)$ değerine kestirim denir.
:::

::: lean def:pest-estimator
:::

Tanım çok az şey ister: $T = 7$ sabiti de bir kestiricidir. Bir kestiricinin kalitesi tanımda yoktur. Kalite, $T$'nin her $P_\theta$ altındaki dağılımından gelir. Bölüm 2 bu dağılıma $T$'nin [[sampling-distribution|örnekleme dağılımı]] der (@def:sdist-sampling-distribution). $\theta$ için bir kestirici çoğunlukla $\hat\theta$ diye yazılır, örneklem büyüklüğü $n$'yi göstermek istediğimizde $\hat\theta_n$ yazılır.

::: definition def:pest-bias (Yanlılık ve yansız kestiriciler)
$T$, her $\theta$ için $E_\theta |T| < \infty$ olan, $g(\theta)$ için bir kestirici olsun. $T$'nin **yanlılığı** (bias) şu fonksiyondur:
$$ b_T(\theta) = E_\theta T - g(\theta) , \qquad \theta \in \Theta . $$
Her $\theta \in \Theta$ için $b_T(\theta) = 0$ ise kestiriciye **yansız** (unbiased) denir.
:::

::: lean def:pest-bias
:::

::: example ex:pest-mean-variance-bias
$X_1, \dots, X_n$, ortalaması $\mu$ ve varyansı $\sigma^2$ olan herhangi bir dağılımdan bir örneklem olsun. [[sample-mean|Örneklem ortalaması]] $\bar X_n$ için @thm:linearity-expectation gereğince $E \bar X_n = \mu$ olur, yani $\mu$ için yansız bir kestiricidir. Varyansı @thm:variance-of-sum gereğince $\frac{\sigma^2}{n}$'dir.

Varyans için $W = \sum_{i=1}^n (X_i - \bar X_n)^2 = \sum_{i=1}^n X_i^2 - n \bar X_n^2$ alın. $E X_i^2 = \sigma^2 + \mu^2$ ve $E \bar X_n^2 = \frac{\sigma^2}{n} + \mu^2$ ile (@prop:variance-formula),
$$ E W = n(\sigma^2 + \mu^2) - n \Big( \frac{\sigma^2}{n} + \mu^2 \Big) = (n - 1) \sigma^2 . $$
Böylece Bölüm 1'deki [[sample-variance|örneklem varyansı]] $S_n^2 = \frac{W}{n-1}$ (@def:desc-sample-variance), $\sigma^2$ için yansızdır. Bölen $n$ olan varyansın, $\hat\sigma_n^2 = \frac{W}{n}$, ortalaması $\frac{n-1}{n} \sigma^2$ ve yanlılığı $-\frac{\sigma^2}{n}$'dir. Ortalamada gereğinden küçüktür. Nedeni, sapmaların $\bar X_n$'den alınması ve $\bar X_n$'nin veriye $\mu$'den daha yakın olmasıdır.
:::

::: example ex:pest-uniform-max-bias
$(0, \theta)$ üzerindeki düzgün modelde en büyük gözlem $M_n = \max_i X_i$ hiçbir zaman $\theta$'yı aşamaz. Bu yüzden olasılık 1 ile $M_n < \theta$ ve $E_\theta M_n < \theta$ olur: $M_n$ kestiricisi yanlıdır. Dağılım fonksiyonu, $0 \le m \le \theta$ için $P_\theta(M_n \le m) = P_\theta(X_1 \le m)^n = (m/\theta)^n$ olduğundan $M_n$'nin yoğunluğu $\frac{n m^{n-1}}{\theta^n}$'dir ve
$$ E_\theta M_n = \int_0^\theta m \, \frac{n m^{n-1}}{\theta^n} \, dm = \frac{n}{n+1} \theta . $$
Dolayısıyla $\frac{n+1}{n} M_n$ yansızdır.
:::

::: pitfall pit:pest-bias-not-invariant ($\sigma^2$ için yansız olmak $\sigma$ için yansız olmak demek değildir)
$T$, $\theta$ için yansızsa $h(T)$ genel olarak $h(\theta)$ için yansız değildir. Örneklem standart sapması $S_n = \sqrt{S_n^2}$, $\sigma$ için yanlıdır. Karekök içbükeydir, bu yüzden Jensen eşitsizliği (@thm:jensen) $E S_n \le \sqrt{E S_n^2} = \sigma$ verir ve eşitlik yalnızca $S_n$ sabit olduğunda sağlanır. Büyüklüğü 2 olan normal bir örneklem için $S_2 = |X_1 - X_2| / \sqrt 2$ ve $E S_2 = \frac{2\sigma}{\sqrt{2\pi}} \approx 0.80\,\sigma$'dır.
:::

## Hata kareler ortalaması

Yanlılık hatayı ortalamada ölçer, ama küçük bir ortalama hata iki yöndeki büyük hataları gizleyebilir. İkisini de sayan bir ölçüye ihtiyacımız var.

::: definition def:pest-mse (Hata kareler ortalaması)
$g(\theta)$ için bir $T$ kestiricisinin **hata kareler ortalaması** (mean squared error) şu fonksiyondur:
$$ \operatorname{MSE}_T(\theta) = E_\theta \big( T - g(\theta) \big)^2 , \qquad \theta \in \Theta . $$
:::

::: lean def:pest-mse
:::

$T$'nin varyansının karekökü, $T$'nin [[standard-error|standart hatası]]dır. Aşağıdaki teorem hata kareler ortalamasını, yanlılıktan gelen bir parçaya ve varyanstan gelen bir parçaya ayırır.

::: theorem thm:pest-bias-variance (Yanlılık ve varyans)
$E_\theta T^2 < \infty$ ise
$$ \operatorname{MSE}_T(\theta) = \operatorname{Var}_\theta T + b_T(\theta)^2 . $$
:::

::: proof
$\theta$'yı sabitleyin ve $m = E_\theta T$ alın. O zaman $T - g(\theta) = (T - m) + b_T(\theta)$ olur ve $b_T(\theta) = m - g(\theta)$ bir sayıdır. Karesini alın ve ortalamasını alın:
$$ E_\theta (T - g(\theta))^2 = E_\theta (T - m)^2 + 2 b_T(\theta) \, E_\theta (T - m) + b_T(\theta)^2 . $$
$E_\theta(T - m) = 0$ olduğundan ortadaki terim 0'dır. İlk terim $\operatorname{Var}_\theta T$'dir (@def:variance).
:::

::: lean thm:pest-bias-variance
:::

Demek ki bir kestirici iki yolla başarısız olabilir. Değerleri hedeften uzakta toplanabilir ya da merkezlerinin çevresinde geniş biçimde yayılabilir. @fig:pest-bias-variance içindeki resim dört durumu gösterir. Yansız bir kestiricide hata kareler ortalaması varyansa eşittir.

::: figure fig:pest-bias-variance {fig=p2-pest-bias-variance width=1}
$\theta = 0$ için bir kestiricinin dört örnekleme yoğunluğu. Her biri, yanlılığı $b$ ve standart sapması $s$ olan bir normal dağılımdır. $s^2 + b^2$ hata kareler ortalaması, $b = 0$, $s = 0.3$ için 0.09; $b = 0.8$, $s = 0.3$ için 0.73; $b = 0$, $s = 0.8$ için 0.64; $b = 0.8$, $s = 0.8$ için 1.28'dir.
:::

## Yanlılığa karşı varyans: normal bir varyansı kestirmek

Normal bir örneklemde $W = \sum_i (X_i - \bar X_n)^2$ değişkeninin dağılımı bilinir. Bölüm 2, $W / \sigma^2$ değişkeninin $n - 1$ serbestlik dereceli [[chi-squared-distribution|ki-kare dağılımına]] sahip olduğunu ispatlar (@thm:sdist-normal-sample). Bu, şekil parametresi $\frac{n-1}{2}$ ve hız parametresi $\frac12$ olan gama dağılımıdır, bu yüzden @thm:gamma-mean-variance gereğince $E W = (n - 1)\sigma^2$ ve $\operatorname{Var} W = 2(n - 1)\sigma^4$ olur.

::: proposition prop:pest-s2-mse (Normal bir varyansın kestiricileri)
$X_1, \dots, X_n$, $n \ge 2$ olan normal bir örneklem olsun ve $d > 0$ için $V_d = W / d$ alın. O zaman
$$ \operatorname{MSE}_{V_d}(\sigma^2) = \frac{2(n - 1) + (n - 1 - d)^2}{d^2} \, \sigma^4 . $$
Özel olarak $S_n^2 = V_{n-1}$'in hata kareler ortalaması $\frac{2\sigma^4}{n-1}$'dir. $\hat\sigma_n^2 = V_n$'in hata kareler ortalaması ise daha küçük olan $\frac{2n - 1}{n^2} \sigma^4$'tür. Bütün $V_d$ içinde en küçük hata kareler ortalaması $d = n + 1$ için $\frac{2\sigma^4}{n+1}$'dir.
:::

::: proof
$V_d$'nin varyansı $\frac{2(n-1)\sigma^4}{d^2}$, yanlılığı $\frac{(n-1)\sigma^2}{d} - \sigma^2 = \frac{(n - 1 - d)\sigma^2}{d}$'dir. Varyansı ve yanlılığın karesini toplayın (@thm:pest-bias-variance). Minimum için $u = \frac1d$ alın. Hata kareler ortalamasının $\sigma^4$'e oranı şudur:
$$ 2(n - 1)u^2 + \big( (n - 1)u - 1 \big)^2 = (n^2 - 1) u^2 - 2(n - 1) u + 1 , $$
bu, $u$ cinsinden ikinci dereceden bir ifadedir ve minimumu $u = \frac{n-1}{n^2 - 1} = \frac{1}{n+1}$ noktasındadır. Oradaki değeri $1 - \frac{n-1}{n+1} = \frac{2}{n+1}$'dir. Son olarak $\frac{2n-1}{n^2} < \frac{2}{n-1}$ olur, çünkü $(2n - 1)(n - 1) = 2n^2 - 3n + 1 < 2n^2$.
:::

::: lean prop:pest-s2-mse
:::

$n = 5$ ve $\sigma^2 = 4$ ile örneklem varyansının hata kareler ortalaması $\frac{2 \cdot 16}{4} = 8$, $\hat\sigma_5^2$'nin ise $\frac{9 \cdot 16}{25} = 5.76$'dır. Yanlı kestirici yaklaşık $\%28$ daha iyidir. Biraz yanlılığı kabul eder ve karşılığında varyansı $\big(\frac{n-1}{n}\big)^2$ çarpanıyla düşer. @fig:pest-s2-mse içindeki resim, $n = 2$'den 20'ye kadar üç hatayı gösterir.

::: figure fig:pest-s2-mse {fig=p2-pest-s2-mse width=0.75}
Büyüklüğü $n = 2, \dots, 20$ olan normal örneklemlerde $\sigma^2 = 1$ için $W/(n-1)$, $W/n$ ve $W/(n+1)$ kestiricilerinin hata kareler ortalamaları. Her $n$ için üçünün en iyisi $n + 1$ bölenidir, yansız bölen $n - 1$ ise en kötüsüdür.
:::

## Seri numarası problemi

Sara'nın makinelerine dönelim. Seri numarası modelinde $n$ numara, $1, \dots, N$ içinden geri koymadan çekilir. $M$ görülen en büyük numara, $\bar X$ numaraların ortalaması olsun.

::: proposition prop:pest-uniform-max (Maksimumdan elde edilen kestiriciler) {lean="none: needs the law of the maximum of a sample and of a sample without replacement; the proof is long"}
1. $(0, \theta)$ üzerindeki düzgün modelde $\frac{n+1}{n} M_n$ kestiricisi yansızdır ve hata kareler ortalaması $\frac{\theta^2}{n(n+2)}$'dir. $2 \bar X_n$ yansızdır ve hata kareler ortalaması $\frac{\theta^2}{3n}$'dir.
2. Seri numarası modelinde $(1 + \frac1n) M - 1$ ve $2 \bar X - 1$, $N$ için yansız kestiricilerdir; varyansları şunlardır:
$$ \frac{(N - n)(N + 1)}{n(n + 2)} \qquad \text{ve} \qquad \frac{(N - n)(N + 1)}{3n} . $$
:::

::: proof
1. @ex:pest-uniform-max-bias içindeki $M_n$ yoğunluğu $E_\theta M_n^2 = \frac{n}{n+2} \theta^2$ verir, bu yüzden
$$ \operatorname{Var}_\theta \Big( \frac{n+1}{n} M_n \Big) = \frac{(n+1)^2}{n^2} \cdot \frac{n \theta^2}{n+2} - \theta^2 = \frac{(n+1)^2 - n(n+2)}{n(n+2)} \, \theta^2 = \frac{\theta^2}{n(n+2)} . $$
$(0, \theta)$ üzerindeki düzgün dağılımın ortalaması $\frac\theta2$, varyansı $\frac{\theta^2}{12}$'dir (@prop:cl-uniform-facts), bu yüzden $2\bar X_n$'nin ortalaması $\theta$, varyansı $\frac{4}{n} \cdot \frac{\theta^2}{12} = \frac{\theta^2}{3n}$'dir.

2. $\{M = m\}$ olayı, $m$'nin çekildiği ve öbür $n - 1$ numaranın $1, \dots, m - 1$ içinden geldiği anlamına gelir, bu yüzden $n \le m \le N$ için $P_N(M = m) = \binom{m-1}{n-1} / \binom{N}{n}$ olur. $m \binom{m-1}{n-1} = n \binom{m}{n}$ olduğundan ve $\binom{m}{n}$'nin $m = n, \dots, N$ üzerindeki toplamı Pascal üçgenindeki hokey sopası kuralıyla $\binom{N+1}{n+1}$ olduğundan,
$$ E_N M = \frac{n}{\binom Nn} \sum_{m=n}^N \binom mn = \frac{n \binom{N+1}{n+1}}{\binom Nn} = \frac{n(N+1)}{n+1} . $$
Böylece $(1 + \frac1n) M - 1 = \frac{n+1}{n} M - 1$ kestiricisinin ortalaması $N$'dir. Aynı yolla $m(m+1)\binom{m-1}{n-1} = n(n+1)\binom{m+1}{n+1}$ eşitliği $E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$ verir ve varyans biraz cebirden sonra çıkar (@exr:pest-uniform-multiple). Ortalama için, her numara $1, \dots, N$ üzerinde düzgündür; ortalaması $\frac{N+1}{2}$, varyansı $\frac{N^2 - 1}{12}$'dir. Çekilişler bağımsız değildir, ama her çiftin kovaryansı aynı $c$'dir. $N$ numaranın hepsini çeksek toplamları $\frac{N(N+1)}{2}$ sabiti olurdu, bu yüzden $0 = N \frac{N^2 - 1}{12} + N(N - 1)c$ ve $c = -\frac{N+1}{12}$ bulunur. O zaman $n$ çekiliş için @thm:variance-of-sum, hipergeometrik dağılımda olduğu gibi (@prop:dl-hypergeometric-mean-variance) $\operatorname{Var}(n \bar X) = n \frac{N^2 - 1}{12} + n(n - 1)c = \frac{n(N + 1)(N - n)}{12}$ verir. Böylece $\operatorname{Var}(2\bar X) = \frac{4}{n^2} \cdot \frac{n(N + 1)(N - n)}{12} = \frac{(N - n)(N + 1)}{3n}$ olur.
:::

İki kestirici de yansızdır, ama $n \ge 2$ için maksimumdan elde edilenin varyansı daha küçüktür, çünkü $n(n + 2) > 3n$. $N = 100$ ve $n = 5$ ile varyanslar $274.1$ ve $639.7$'dir: yani standart hatalar yaklaşık 17 ve 25 makinedir. @fig:pest-serial-numbers içindeki resim iki kesin örnekleme dağılımını gösterir. Sara'nın maksimumdan elde ettiği 103.4 kestirimi daha iyi olandır.

::: figure fig:pest-serial-numbers {fig=p2-pest-serial-numbers width=1}
$n = 5$ seri numarasından $N = 100$ için iki yansız kestiricinin kesin örnekleme dağılımları, sınıf genişliği 10 olan histogramlar olarak. $\frac65 M - 1$ kestiricisinin (renkli) 119'da keskin bir kenarı ve standart hatası 16.6'dır. $2\bar X - 1$ kestiricisi (gri) daha geniştir ve standart hatası 25.3'tür.
:::

## Bir kestiriciyi simülasyonla ölçmek

Çoğu kestiricinin örnekleme dağılımı için bir formül yoktur. O zaman simülasyon yaparız. Sabit bir $\theta$ için $P_\theta$'dan çok sayıda örneklem çeker, her birinde kestirimi hesaplar ve kestirimleri $g(\theta)$ ile karşılaştırırız. Büyük sayılar yasası (@thm:strong-law), ortalamaların yanlılığa ve hata kareler ortalamasına yakınsamasını sağlar.

::: algorithm alg:pest-mse (Monte Carlo ile yanlılık ve hata kareler ortalaması)
Girdi: $P_\theta$ için bir örnekleyici, bir $t$ kestiricisi, $n$ örneklem büyüklüğü, $R$ tekrar sayısı ve $g(\theta)$ gerçek değeri. Çıktı: yanlılığın ve hata kareler ortalamasının, standart hatalarıyla birlikte kestirimleri.

1. $k = 1, \dots, R$ için $P_\theta$'dan $n$ büyüklüğünde bir $x^{(k)}$ örneklemi çekin ve $e_k = t(x^{(k)})$ ile $q_k = (e_k - g(\theta))^2$ değerlerini belirleyin.
2. $e_1, \dots, e_R$ için $\bar e$ ortalamasını ve $v_e$ örneklem varyansını, $q_1, \dots, q_R$ için $\bar q$ ortalamasını ve $v_q$ örneklem varyansını hesaplayın.
3. $\sqrt{v_e / R}$ standart hatalı $\bar e - g(\theta)$ yanlılığını ve $\sqrt{v_q / R}$ standart hatalı $\bar q$ hata kareler ortalamasını döndürün.
:::

`examples/P2/estimate` paketi bunu Go ile yapar. Bir örnekleyici ve bir kestirici birer fonksiyondur ve `MonteCarlo` özeti döndürür.

```go file=examples/P2/estimate/estimate.go region=mse
e := make([]float64, reps)  // the estimates
sq := make([]float64, reps) // the squared errors
for k := range reps {
    e[k] = est(sample(rng, n))
    sq[k] = (e[k] - theta) * (e[k] - theta)
}
m, v := MeanVar(e)
mse, vsq := MeanVar(sq)
r := float64(reps)
return Result{Mean: m, Bias: m - theta, BiasSE: math.Sqrt(v / r), Var: v,
    MSE: mse, MSESE: math.Sqrt(vsq / r)}
```

Standart hatalar, $R$ bağımsız kestirime uygulanan merkezî limit teoreminden (@thm:clt) gelir. Büyüklüğü 5 ve $\sigma^2 = 4$ olan $R = 200\,000$ normal örneklemle program, $S_5^2$ için $7.88 \pm 0.04$, $\hat\sigma_5^2$ için $5.70 \pm 0.02$ hata kareler ortalamasını verir. Burada $\pm$ bir standart hatayı gösterir. Kesin değerler 8 ve 5.76'dır.

::: check chk:pest-estimators
1. $X_1, X_2$, ortalaması $\mu$ olan bir örneklem olsun. $\frac{X_1 + 3X_2}{4}$, $\mu$ için yansız mıdır? Onun mu yoksa $\bar X_2$'nin mi varyansı daha küçüktür?
2. Bir kestiricinin yanlılığı 0.2, standart hatası 0.3'tür. Hata kareler ortalamasını bulun.
3. Sara 23, 9, 41 seri numaralarını görüyor. $N$ için iki yansız kestirimi de hesaplayın.
:::
