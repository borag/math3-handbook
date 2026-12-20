---
title: Monte Carlo kestirimleri ve hataları
source: content/P1-probability/13-simulation/06-sim-monte-carlo.md
source_hash: "72c002db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir simülasyon çoğunlukla bir sayıyla biter: bir ortalama, bir olasılık, bir integral. Bölüm 10 bu tür sayıları örneklem ortalamalarıyla kestirdi ve sınırlı değişkenler için Hoeffding eşitsizliğinden bir hata çubuğu verdi (@alg:monte-carlo). Bölüm 11 merkezî limit teoreminden daha keskin bir hata çubuğu verdi (@ex:clt-monte-carlo). Bu kısım ikisini bir Monte Carlo kestiriminin standart hatası olarak bir araya getirir, sonra aynı sayıda örnekle hatayı küçültmenin iki yolunu gösterir.

## Kestirici ve hatası

::: definition def:monte-carlo-estimator (Monte Carlo kestiricisi)
$X_1, X_2, \dots$, $X$'in dağılımına sahip bağımsız değişkenler olsun ve $h$, $\mathbb{E}[h(X)^2] < \infty$ koşulunu sağlayan bir fonksiyon olsun. $\theta = \mathbb{E}[h(X)]$ için $n$ örnekten elde edilen **Monte Carlo kestiricisi** (Monte Carlo estimator) şudur:
$$ \hat\theta_n = \frac1n \sum_{k=1}^{n} h(X_k) . $$
$s_n^2 = \frac{1}{n - 1} \sum_{k=1}^{n} \big( h(X_k) - \hat\theta_n \big)^2$ örneklem varyansıyla, $s_n / \sqrt n$ sayısı kestirimin [standart hatası]{.idx} olur.
:::

Kestirici birçok durumu kapsar. Bir $\mathbb{P}(X \in A)$ olasılığı, $h = \mathbf{1}_A$ fonksiyonunun ortalamasıdır. Bir $\int_0^1 h(u) \, du$ integrali, düzgün bir $U$ için $\mathbb{E}[h(U)]$ değeridir. Bir simülasyonun hesapladığı bir nicelik alın, örneğin bir saat sonraki kuyruk uzunluğu. Ortalaması $\mathbb{E}[h(U_1, U_2, \dots)]$ olur. Burada $h$, simülasyonu çektiği düzgün sayılar üzerinde çalıştırır.

::: theorem thm:monte-carlo-error (Bir Monte Carlo kestiriminin hatası)
$\hat\theta_n$, $\theta = \mathbb{E}[h(X)]$ için Monte Carlo kestiricisi olsun ve $\sigma^2 = \operatorname{Var}(h(X))$ olsun. O zaman:

1. $\mathbb{E}[\hat\theta_n] = \theta$ ve $\operatorname{Var}(\hat\theta_n) = \sigma^2 / n$.
2. $n \to \infty$ iken hemen hemen kesin olarak $\hat\theta_n \to \theta$ olur.
3. $\sigma > 0$ ise her $z > 0$ için şu yakınsama geçerlidir:
$$ \mathbb{P}\Big( |\hat\theta_n - \theta| \le z \frac{\sigma}{\sqrt n} \Big) \to 2\Phi(z) - 1 \quad \text{şu durumda: } n \to \infty . $$
:::

::: proof
$Y_k = h(X_k)$ değişkenleri, $h(X)$'in dağılımına sahip bağımsız değişkenlerdir (@prop:jd-functions-independent); ortalamaları $\theta$, varyansları $\sigma^2$'dir. Madde 1, beklenen değerin doğrusallığından ve bağımsız değişkenler için @thm:variance-of-sum sonucundan gelir: $\operatorname{Var}(\hat\theta_n) = \frac{1}{n^2} \cdot n \sigma^2$. Madde 2, $Y_k$ için güçlü büyük sayılar yasasıdır (@thm:strong-law). Madde 3 için: standartlaştırılmış toplam $Z_n = \sqrt n (\hat\theta_n - \theta) / \sigma$, @thm:clt gereğince dağılımda $\mathcal N(0, 1)$'e yakınsar. $\Phi$ sürekli olduğu için $\mathbb{P}(-z \le Z_n \le z) \to \Phi(z) - \Phi(-z) = 2\Phi(z) - 1$.
:::

Uygulamada $\sigma$ bilinmez ve program onun yerine $s_n$ kullanır. O zaman $\hat\theta_n \pm 1.96 \, s_n / \sqrt n$ aralığının asimptotik düzeyi $0.95$ olur; @def:confidence-interval tanımı ve ardındaki not bunu söyler. Bir Monte Carlo kestiriminin hata çubuğu budur: kestirimi standart hatasıyla birlikte verin, okuyucu aralığı kendisi kurar.

Teoremden üç sonuç çıkar ve bunlar simülasyon uygulamasını belirler.

- Hata $1/\sqrt n$ gibi azalır. Doğru bir basamak daha için 100 kat örnek gerekir.
- Sabit, tek bir örneğin $\sigma$ standart sapmasıdır. Hatayı yarıya indirmek için dört kat örnek alabilir ya da aynı ortalamaya ve yarı standart sapmaya sahip bir değişken bulabilirsiniz.
- Hız boyuta bağlı değildir. $d$ boyutta $n$ noktalı bir ızgara üzerindeki Riemann toplamının hatası, pürüzsüz bir fonksiyon için $n^{-1/d}$ mertebesindedir; Monte Carlo ise $n^{-1/2}$ hızını korur. 1 boyutta Monte Carlo yamuk kuralına yenilir. 10 boyutta kazanır.

`examples/P1/sampling` içindeki `MonteCarlo` ve `estimate` fonksiyonları kestirimi ve standart hatasını hesaplar.

::: example ex:sim-mc-exp (Çözümlü bir örnek: e^U'nun ortalaması)
$\theta = \mathbb{E}[e^U] = \int_0^1 e^u \, du = e - 1 \approx 1.718282$ değerini kestirin. Tek bir örneğin varyansı şudur:
$$ \sigma^2 = \mathbb{E}[e^{2U}] - (e - 1)^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.242036 , $$
yani $\sigma \approx 0.49197$ olur. Paketin testi şunu verir:

| $n$ | kestirim | standart hata $s_n / \sqrt n$ | $\sigma / \sqrt n$ | hata |
|---:|---:|---:|---:|---:|
| $10^2$ | $1.69760$ | $0.05101$ | $0.04920$ | $-0.02068$ |
| $10^3$ | $1.74727$ | $0.01541$ | $0.01556$ | $0.02899$ |
| $10^4$ | $1.70776$ | $0.00487$ | $0.00492$ | $-0.01053$ |
| $10^5$ | $1.71917$ | $0.00156$ | $0.00156$ | $0.00088$ |
| $10^6$ | $1.71887$ | $0.00049$ | $0.00049$ | $0.00058$ |

Standart hata, $n = 100$ için bile $\sigma / \sqrt n$ değerini yakından izler. Hatalar standart hata büyüklüğündedir, bazen iki katıdır; $n = 10^3$ ve $n = 10^4$ için böyledir: normal bir değişken $0.046$ olasılıkla $2$ standart sapmanın ötesine düşer.
:::

## Kaç örnek gerekir

Uzun bir çalıştırmadan önce kısa bir çalıştırma $\sigma$ için bir kestirim verir. Yüzde 95'lik bir aralığın yarı genişliği $\varepsilon$'a ulaşmak için $1.96 \, \sigma / \sqrt n = \varepsilon$ denklemini çözün:
$$ n = \Big( \frac{1.96 \, \sigma}{\varepsilon} \Big)^2 . $$
$p = 10^{-6}$ olasılığı için $\sigma \approx 10^{-3}$ olur ve yüzde 10'luk bir göreli hata ($\varepsilon = 10^{-7}$) için $3.84 \cdot 10^8$ örnek gerekir. Bunların çoğu hiçbir şey göstermez. Nadir olaylar için aşağıdaki yöntemler ya da @exr:sim-importance alıştırmasındaki yöntem gerekir.

## Antitetik değişkenler

$\sigma$ sabiti, varyans azaltma yöntemlerinin hedefidir. İlk yöntem düzgün sayıları iki kez kullanır. $U$ düzgünse $1 - U$ da düzgündür (@prop:cl-uniform-facts). Böylece $h(U)$ ve $h(1 - U)$ aynı $\theta$ ortalamasına sahiptir ve bunların şu ortalamasının ortalaması da $\theta$'dır:
$$ A = \frac{h(U) + h(1 - U)}{2} . $$
İki terim bağımlıdır. $h$ artan olduğunda büyük bir $h(U)$ ile küçük bir $h(1 - U)$ birlikte gelir ve hatalar kısmen birbirini götürür.

::: proposition prop:sim-antithetic (Antitetik çiftler)
$U$, $(0, 1)$ üzerinde düzgün olsun, $h$ fonksiyonu $\mathbb{E}[h(U)^2] < \infty$ koşulunu sağlasın, $\sigma^2 = \operatorname{Var}(h(U))$ olsun ve $\rho$, $h(U)$ ile $h(1 - U)$'nun korelasyonu olsun. O zaman şu eşitlik vardır:
$$ \operatorname{Var}(A) = \frac{\sigma^2}{2} (1 + \rho) . $$
$h$ monotonsa $\rho \le 0$ olur, dolayısıyla $\operatorname{Var}(A) \le \frac{\sigma^2}{2}$.
:::

::: proof
$h(U)$ ve $h(1 - U)$ aynı dağılıma sahiptir, bu yüzden varyansları aynı $\sigma^2$'dir. @thm:variance-of-sum gereğince şu eşitlik vardır:
$$ \operatorname{Var}(A) = \frac14 \big( \sigma^2 + \sigma^2 + 2 \rho \sigma^2 \big) = \frac{\sigma^2}{2} (1 + \rho) . $$
Monoton bir $h$ için $\rho \le 0$ olduğunun ispatını @exr:sim-antithetic-monotone alıştırmasına bırakıyoruz.
:::

Bir çift, $h$'nin iki hesabına mal olur. Adil karşılaştırma, varyansı $\frac{\sigma^2}{2}$ olan iki bağımsız örneğin ortalamasıyladır. Böylece antitetik çiftler varyansı $1 + \rho$ çarpanıyla azaltır ve tam olarak $\rho < 0$ olduğunda işe yarar. Monotonluktan uzak bir $h$ fonksiyonu için yöntem kaybettirebilir: $h(u) = (u - \frac12)^2$ için $h(1 - u) = h(u)$ ve $\rho = 1$ olur.

$h(u) = e^u$ için $h(U) h(1 - U) = e$ çarpımı bir sabittir. Dolayısıyla şu değerler bulunur:
$$ \operatorname{Cov}\big(e^U, e^{1-U}\big) = e - (e - 1)^2 \approx -0.234211 , \qquad \rho \approx \frac{-0.234211}{0.242036} \approx -0.968 . $$
Bir çiftin varyansı $\frac{0.242036}{2} \cdot 0.0323 \approx 0.00391$ olur; iki bağımsız örnek için bu değer $0.121018$'dir, yani yaklaşık 31 kat fark vardır. $h$'nin $10^5$ hesabıyla paketin testi, antitetik çiftlerde standart hatayı $0.000279$, düz Monte Carlo'da $0.001557$ bulur; varyans oranı $31.1$'dir.

## Kontrol değişkenleri

İkinci yöntem, ortalaması bilinen bir değişken kullanır. $c(X)$ böyle bir değişken olsun ve bilinen ortalaması $\mu_c = \mathbb{E}[c(X)]$ olsun. Her $b$ sayısı için şu değişkenin ortalaması $\theta$'dır:
$$ h(X) - b \big( c(X) - \mu_c \big) $$
@prop:jd-covariance-rules gereğince bu değişkenin varyansı şudur:
$$ v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c) , $$
burada $h$ ve $c$, $h(X)$ ve $c(X)$ yerine yazılmıştır. $b$ cinsinden bu ikinci dereceden ifade en küçük değerini şu noktada alır:
$$ b^* = \frac{\operatorname{Cov}(h, c)}{\operatorname{Var}(c)} , \qquad v(b^*) = \sigma^2 \big( 1 - \rho_{hc}^2 \big) , $$ {#eq:sim-control}
burada $\rho_{hc}$, $h(X)$ ile $c(X)$'in korelasyonudur (@exr:sim-control-optimal). $h$ ile güçlü korelasyonlu bir kontrol değişkeni, hangi yönde olursa olsun, varyansın çoğunu giderir. Program $b^*$'ı bilmez ve onu örneklem kovaryansı ile örneklem varyansıyla kestirir. Paketin `Control` fonksiyonu böyle yapar.

$h(u) = e^u$ için $c(u) = u$ alın; $\mu_c = \frac12$ ve $\operatorname{Var}(c) = \frac1{12}$ olur. O zaman $\operatorname{Cov}(e^U, U) = \mathbb{E}[U e^U] - \frac{e - 1}{2} = 1 - \frac{e-1}{2} \approx 0.140859$, dolayısıyla $b^* \approx 1.690$ ve $\rho_{hc}^2 \approx 0.9837$ bulunur. Varyans $1 / (1 - 0.9837) \approx 61$ çarpanıyla düşer. Test, aynı $10^5$ örnekten kestirilen $b$ ile standart hatayı $0.000198$ ve oranı $61.7$ bulur.

::: pitfall pit:sim-dependent-error (Bağımlı örneklerden standart hata)
$s_n / \sqrt n$ standart hatası bağımsız örnekleri varsayar. Bir antitetik çiftin iki değeri bağımlıdır, bu yüzden program standart hatayı $n$ değerden değil, `Antithetic` fonksiyonunun yaptığı gibi $n/2$ çift ortalamasından hesaplamalıdır. Aynısı @sec:sim-metropolis kısmındaki bir Markov zincirinin durumları için de geçerlidir; orada hata $s_n / \sqrt n$ değerinin birçok katı olabilir.
:::

::: check chk:sim-monte-carlo
1. $10^4$ örnekli bir çalıştırma $\hat\theta = 3.2$ ve $s = 2$ verir. Yüzde 95'lik bir aralık verin. Kaç örnek $0.01$ yarı genişlik verir?
2. $\int_0^1 \sqrt{u} \, du$ integralini antitetik çiftlerle kestirin. Varyans, bağımsız örneklere göre daha küçük mü? Neden?
3. $h(u) = e^u$ için $c(u) = u$ kontrolü varyansın yüzde 98'ini giderir. $c(u) = 1 - u$ kontrolü varyansın kaçta kaçını giderir?
:::
