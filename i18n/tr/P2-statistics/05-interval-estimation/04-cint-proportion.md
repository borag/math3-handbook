---
title: Bir oran
source: content/P2-statistics/05-interval-estimation/04-cint-proportion.md
source_hash: "55fd265f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$, $n$ denemeli ve başarı olasılığı $p$ olan binom dağılımına sahip olsun (@def:binomial) ve $\hat p = \frac Xn$ olsun. Veriler kesiklidir, bu yüzden $p$ için, kesin düzeyi her $p$ için $1 - \alpha$ olan bir aralık yoktur. Bu kısım üç aralık verir ve kapsama olasılıklarını karşılaştırır.

## Wald aralığı

$\hat p$ kestiriminin varyansı $\frac{p(1-p)}{n}$'dir. [[standard-error|Standart hata]] ifadesinde $p$ yerine $\hat p$ koyun ve @thm:clt içindeki normal yaklaşımı kullanın:
$$ \hat p \pm z_{\alpha/2} \sqrt{\frac{\hat p (1 - \hat p)}{n}} . $$
Buna $p$ için **Wald aralığı** (Wald interval) denir. P1 ve S22'deki aralık budur ve @sec:cint-wald aynı biçimi her model için verir.

::: example ex:cint-seeds (Minh'in tohumları)
Minh, 20 tohumda 7 çimlenme gördü (@ex:mle-seeds), yani $\hat p = 0.35$. Standart hata $\sqrt{0.35 \cdot 0.65 / 20} = 0.107$'dir ve $\%95$'lik Wald aralığı $0.35 \pm 0.209 = [0.141, 0.559]$ olur.
:::

Wald aralığının iki kusuru vardır. $X = 0$ ya da $X = n$ ise standart hata 0'dır ve aralık tek bir noktadan, yani $\hat p$'den ibaret olur. Ayrıca kapsama olasılığı çoğu zaman $1 - \alpha$'nın çok altındadır. @fig:cint-coverage içindeki resim bunu $n = 30$ için kesin olarak hesaplar. $p = 0.1$'de $\%95$'lik aralık 0.809 olasılıkla kapsar, $p = 0.01$'de ise 0.260 olasılıkla. Brown, Cai ve DasGupta, zayıf kapsamanın büyük $n$ için de düzensiz bir örüntüyle sürdüğünü gösterdi [@brown2001].

## Wilson aralığı

Kusur, kestirilen standart hatadadır. Gerçek standart hatayı koruyun ve verilerin reddetmediği $p$ değerlerini toplayın.

::: definition def:cint-wilson (Wilson skor aralığı)
$1 - \alpha$ düzeyli **Wilson skor aralığı** (Wilson score interval) şu kümedir:
$$ \Bigl\{ p \in [0, 1] : \lvert \hat p - p \rvert \le z_{\alpha/2} \sqrt{\frac{p(1-p)}{n}} \Bigr\} . $$
:::

::: lean def:cint-wilson
:::

Bu küme yaklaşık olarak bir $1 - \alpha$ aralığıdır: sabit her $p$ için $\frac{\hat p - p}{\sqrt{p(1-p)/n}}$ dağılımda $\mathcal N(0, 1)$'e yakınsar. Wald pivotunun aksine bu pivot kestirim gerektirmez.

::: proposition prop:cint-wilson-solves (Wilson sınırları)
$z = z_{\alpha/2}$ yazın. Wilson aralığı, merkezi ve yarı genişliği şunlar olan aralıktır:
$$ c = \frac{\hat p + \frac{z^2}{2n}}{1 + \frac{z^2}{n}}, \qquad h = \frac{z}{1 + \frac{z^2}{n}} \sqrt{\frac{\hat p (1 - \hat p)}{n} + \frac{z^2}{4n^2}} . $$
Aralık $[0, 1]$ içinde yer alır ve hiçbir zaman tek bir nokta olmaz.
:::

::: proof
Eşitsizliğin iki tarafı da negatif değildir, bu yüzden eşitsizlik karesine denktir: $(\hat p - p)^2 \le \frac{z^2}{n} p (1 - p)$. Açıldığında bu şu olur:
$$ q(p) = \Bigl(1 + \frac{z^2}{n}\Bigr) p^2 - \Bigl(2\hat p + \frac{z^2}{n}\Bigr) p + \hat p^2 \le 0 . $$
İkinci dereceden $q$ polinomunun kolları yukarı doğrudur, bu yüzden küme, kökleri arasındaki aralıktır; ikinci derece denkleminin kök formülüne göre kökler $c \pm h$'dir. Kısa bir hesap, diskriminantın $\frac{4z^2}{n}\bigl(\hat p(1 - \hat p) + \frac{z^2}{4n}\bigr) > 0$ olduğunu verir, yani kökler farklıdır. Son olarak $q(0) = \hat p^2 \ge 0$ ve $q(1) = (1 - \hat p)^2 \ge 0$'dır, tepe noktası $c \in (0, 1)$ içindedir, dolayısıyla iki kök de $[0, 1]$ içinde yer alır.
:::

::: lean prop:cint-wilson-solves
:::

$c$ merkezi, $\frac12$'ye doğru çekilmiş $\hat p$'dir. Minh'in tohumları için $z^2 = 3.841$ olduğundan $c = \frac{0.35 + 0.096}{1.192} = 0.374$ ve aralık $[0.181, 0.567]$ olur (@fig:cint-wilson). $n = 10$ denemede $X = 0$ için aralık $[0, 0.278]$'dir. Wald aralığı ise bu durumda $\{0\}$'dır.

::: figure fig:cint-wilson {fig=p2-cint-wilson width=1}
Minh'in tohumları için $q(p) = (\hat p - p)^2 - \frac{z^2}{n} p (1 - p)$ polinomu: $\hat p = 0.35$, $n = 20$, $z = 1.96$. Polinom, 0.181 ve 0.567 kökleri arasında, yani Wilson aralığında negatiftir. Karşılaştırma için Wald aralığı $[0.141, 0.559]$ altta işaretlenmiştir.
:::

Agresti ve Coull, basit bir kuralın $\%95$'lik Wilson aralığına çok benzer davrandığını buldu: iki başarı ve iki başarısızlık ekleyin, sonra Wald formülünü kullanın [@agresti1998]. Minh'in tohumları için bu, $\tilde p = \frac{9}{24} = 0.375$ ve $[0.181, 0.569]$ verir.

## Clopper-Pearson aralığı

Üçüncü aralık, kapsama olasılığı her $p$ için en az $1 - \alpha$ olması anlamında kesindir. Normal yaklaşım yerine binom dağılımının kendisini kullanır.

::: definition def:cint-clopper-pearson (Clopper-Pearson aralığı)
$x$ gözlenen sayı olsun. $p_L(x)$ alt sınırı, $x = 0$ ise 0'dır; değilse $P_p(X \ge x) = \frac\alpha2$ denkleminin $p$ çözümüdür. $p_U(x)$ üst sınırı, $x = n$ ise 1'dir; değilse $P_p(X \le x) = \frac\alpha2$ denkleminin çözümüdür. $[p_L(x), p_U(x)]$ aralığına **Clopper-Pearson aralığı** (Clopper-Pearson interval) denir.
:::

::: lean def:cint-clopper-pearson
:::

Yani $p_L$, $x$ kadar büyük bir sayının hâlâ çok nadir olmadığı en küçük $p$'dir; $p_U$ da öbür yanda aynı şeydir (@fig:cint-clopper). Aşağıdaki ispatın 1. maddesi gereğince çözümler vardır ve tektir. Hesap için, düzgün değişkenlerle @prop:desc-order-statistic-cdf, $P_p(X \ge k) = P(U_{(k)} \le p)$ verir. Burada $U_{(k)}$, parametreleri $k$ ve $n - k + 1$ olan beta dağılımına sahiptir. Bu yüzden $p_L(x)$, o beta dağılımının $\frac\alpha2$ kantilidir ve Bölüm 2'deki eksik beta fonksiyonu onu hesaplar.

::: theorem thm:cint-clopper-pearson-coverage (Clopper-Pearson kapsaması)
Her $p \in [0, 1]$ için $P_p\bigl(p_L(X) \le p \le p_U(X)\bigr) \ge 1 - \alpha$.
:::

::: proof
1. $1 \le k \le n$ olsun ve $g_k(p) = P_p(X \ge k)$ alalım. $(0, 1)$ üzerinde bağımsız düzgün değişkenler $U_1, \ldots, U_n$ alın. O zaman $X_p = \#\{i : U_i \le p\}$, parametreleri $n$ ve $p$ olan binom dağılımına sahiptir ve $p < p'$ için $X_p \le X_{p'}$'dir. Yani $g_k(p) \le g_k(p')$'dir. Eşitsizlik kesindir, çünkü $U_1, \ldots, U_k$ değerleri $(p, p']$ içine, diğerleri $p'$'nin üstüne düştüğünde $X_p < k \le X_{p'}$ olur. Ayrıca $g_k$ bir polinomdur, $g_k(0) = 0$ ve $g_k(1) = 1$'dir. Dolayısıyla $g_k(p) = \frac\alpha2$ denkleminin tek bir çözümü vardır.
2. $p_L(k)$ sınırı $k$ arttıkça azalmaz. Gerçekten, $g_{k+1} \le g_k$ olduğundan $g_{k+1}(p_L(k)) \le \frac\alpha2$ olur ve $g_{k+1}$ artan olduğundan $p_L(k+1) \ge p_L(k)$ çıkar.
3. $p$ sabit olsun. 2. madde gereğince $p_L(k) > p$ olan $k$ değerlerinin kümesi ya boştur ya da bir $k^* \ge 1$ için $\{k^*, \ldots, n\}$'dir. İkinci durumda $g_{k^*}(p) < g_{k^*}(p_L(k^*)) = \frac\alpha2$ olduğundan şu elde edilir:
$$ P_p\bigl(p_L(X) > p\bigr) = P_p(X \ge k^*) = g_{k^*}(p) < \frac\alpha2 . $$
İlk durumda bu olasılık 0'dır. $p$ arttıkça azalan $P_p(X \le k)$ ile aynı argüman $P_p(p_U(X) < p) \le \frac\alpha2$ verir. Birleşim sınırı (@thm:union-bound) gereğince aralık, $p$'yi en çok $\alpha$ olasılıkla ıskalar.
:::

::: lean thm:cint-clopper-pearson-coverage
:::

Minh'in tohumları için aralık $[0.154, 0.592]$'dir ve diğer ikisinden daha geniştir. 10 denemede 0 başarı için aralık $[0, 0.3085]$'dir, çünkü $p = 0.3085$'te $(1 - p)^{10} = 0.025$ olur.

::: figure fig:cint-clopper {fig=p2-cint-clopper width=1}
20 denemede 7 başarı için Clopper-Pearson sınırlarını belirleyen iki binom dağılımı. Solda: $p = 0.154$ altında 7 ya da daha fazlasının olasılığı 0.025'tir (gölgeli). Sağda: $p = 0.592$ altında 7 ya da daha azının olasılığı 0.025'tir.
:::

## Kesin kapsama

Sabit bir $p$ için bu aralıklardan herhangi birinin kapsama olasılığı sonlu bir toplamdır: aralık verilere yalnızca $X$ üzerinden bağlıdır.

::: algorithm alg:cint-coverage (Bir oran için bir aralığın kesin kapsaması)
Girdi: bir $k$ sayısını $C(k)$ aralığına götüren bir yöntem, $n$ deneme sayısı ve $p \in (0, 1)$. Çıktı: $\gamma(p) = P_p(p \in C(X))$.

1. $\gamma = 0$ ve $\pi = (1 - p)^n$ alın; bu, $X = 0$ olasılığıdır.
2. $k = 0, 1, \ldots, n$ için: $p \in C(k)$ ise $\gamma$'ya $\pi$ ekleyin. Sonra $\pi$'yi $\frac{n - k}{k + 1} \cdot \frac{p}{1 - p}$ ile çarpın; bu, $X = k + 1$ olasılığını verir.
3. $\gamma$ değerini döndürün.
:::

`examples/P2/interval` içindeki `Coverage` Go fonksiyonu bu adımları uygular.

```go file=examples/P2/interval/interval.go region=coverage
c := 0.0
pk := math.Pow(1-p, float64(n)) // P(X = 0)
for k := 0; k <= n; k++ {
    if m(k, n, alpha).Contains(p) {
        c += pk
    }
    pk *= float64(n-k) / float64(k+1) * p / (1 - p)
}
```

::: figure fig:cint-coverage {fig=p2-cint-coverage width=1}
$n = 30$ iken $p$ için $\%95$'lik üç aralığın kesin kapsaması; @alg:cint-coverage ile 981 $p$ değerinde hesaplanmıştır. Wald aralığı (vurgu rengi) uçlara yakın yerlerde 0.95'in çok altına düşer ve eksenin tabanı olan 0.7'nin altına iner. Wilson aralığı (koyu) 0.95'e yakın kalır. Clopper-Pearson aralığı (soluk) her zaman 0.95'in üstündedir ve en küçük değeri 0.954'tür.
:::

Kapsama eğrileri sıçrar, çünkü $p$ bir sınırı geçtiğinde bazı $k$ için $p \in C(k)$ durumu değişir. $p \in [0.01, 0.99]$ üzerinde ortalama kapsama, Wald aralığı için 0.889, Wilson aralığı için 0.953 ve Clopper-Pearson aralığı için 0.973'tür. Kesin aralık, güvencesinin bedelini ek genişlikle öder.

::: pitfall pit:cint-wald-proportion (Bir oran için Wald aralığı)
Küçük $n$ için ya da $p$ 0'a veya 1'e yakınsa $\hat p \pm z_{\alpha/2} \sqrt{\hat p (1 - \hat p)/n}$ aralığını kullanmayın. 0 başarıda bu aralık tek bir nokta, yani 0 verir. Sık kullanılan bir kural $n\hat p \ge 5$ ve $n(1 - \hat p) \ge 5$ ister, ama kapsama o zaman bile zayıf olabilir: $n = 30$ ve $p = 0.35$ için 0.911'dir. Wilson aralığı yalnızca bir satır fazlasına mal olur.
:::

::: check chk:cint-proportion
1. 50 denemede 15 başarı için $\%95$'lik Wald ve Wilson aralıklarını verin.
2. Wilson merkezi $c$'nin $\hat p$ ile $\frac12$ arasında olduğunu gösterin.
3. $x = 0$ iken Clopper-Pearson üst sınırı için denklemi yazın ve $n = 20$, $\alpha = 0.05$ için çözün.
:::
