---
title: Çözümler
source: content/P1-probability/11-central-limit-theorem/solutions.md
source_hash: "83561ae1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:clt-statement
1. Burada $\mu = p$ ve $\sigma^2 = p(1 - p)$ olur, bu yüzden $Z_n = \frac{S_n - np}{\sqrt{np(1 - p)}}$.
2. Toplamın ortalaması 200, standart sapması $2\sqrt{100} = 20$'dir. 230 değeri ortalamanın $1.5$ standart sapma üstündedir, bu yüzden olasılık yaklaşık $1 - \Phi(1.5) \approx 0.067$'dir.
3. $\sigma^2 = 0$ ise her $X_i$, 1 olasılıkla $\mu$'ye eşittir, dolayısıyla $S_n - n\mu = 0$ olur ve $\sigma\sqrt n$'ye bölme tanımsızdır. Tanımlanacak bir rastgelelik yoktur.
:::

::: answer chk:clt-distribution
1. $0 \le x < 1$ için $F_n(x) = \frac{\lfloor nx \rfloor}{n}$ ve $|F_n(x) - x| \le \frac1n$'dir. $x < 0$ için iki fonksiyon da 0, $x \ge 1$ için ikisi de 1'dir. Böylece her $x$'te $F_n(x) \to x$ olur ve bu, $U$'nun dağılım fonksiyonudur.
2. Evet. Limit sürekli olduğu için @prop:clt-polya önermesi uygulanır. Doğrudan bakarsak, $|F_n(x) - F(x)| \le \frac1n$ sınırı bütün $x$'ler için aynı anda geçerlidir.
3. Önce $-Z_n \xrightarrow{d} Z$ olur. Gerçekten, $\Phi$ sürekli olduğu için $\mathbb{P}(Z_n < x) \to \Phi(x)$ de geçerlidir ve $\mathbb{P}(-Z_n \le y) = 1 - \mathbb{P}(Z_n < -y) \to 1 - \Phi(-y) = \Phi(y)$ olur. Sonra $a = 2$ ve $b = 3$ ile @prop:clt-affine önermesi $3 - 2Z_n \xrightarrow{d} 3 + 2Z$ sonucunu verir. Bu, ortalaması 3 ve varyansı 4 olan normal bir dağılımdır.
:::

::: answer chk:clt-de-moivre
1. Burada $np = 50$ ve $\sqrt{npq} = 5$ olur, bu yüzden $\mathbb{P}(S = 50) \approx \frac15 \varphi(0) = \frac{1}{5\sqrt{2\pi}} \approx 0.0798$. Kesin değer $\binom{100}{50}2^{-100} \approx 0.0796$'dır.
2. $p = \frac12$ için. Bu mertebede kalan terim $\frac{x^3(q - p)}{6\sqrt{npq}}$'dir ve $q - p = 0$'dır. $p = \frac12$ olan binom dağılımı, normal dağılım gibi ortalamasına göre simetriktir.
3. Gözdeki top sayısı, ortalaması 10 ve standart sapması $\sqrt5 \approx 2.24$ olan binom dağılımına uyar. $10 \pm 1.96 \cdot 2.24 = 10 \pm 4.4$ aralığı 6'dan 14'e kadar olan gözleri verir. Bu gözlerin kesin olasılığı $0.959$'dur.
:::

::: answer chk:clt-mgf-continuity
1. $t \ne 0$ için $M_{Z_n}(t) = \frac{n}{2}\int_{-1/n}^{1/n} e^{tx} \, dx = \frac{\sinh(t/n)}{t/n}$ olur ve bu, 0 sabitinin moment üreten fonksiyonu olan 1'e yakınsar. Böylece $Z_n \xrightarrow{d} 0$.
2. Taban $c_n = -2 + \frac1n \to -2$ olmak üzere $1 + \frac{c_n}{n}$'dir, bu yüzden limit $e^{-2}$'dir.
3. $\mathbb{E}[X^2] = \int_1^\infty 3x^{-2} \, dx = 3$ sonludur. Her $t > 0$ için $x \to \infty$ iken $e^{tx} x^{-4} \to \infty$ olur, bu yüzden $\mathbb{E}[e^{tX}] = \infty$'dur. Moment üreten fonksiyon yalnızca $t \le 0$ için sonludur, 0 çevresindeki bir aralıkta sonlu değildir.
:::

::: answer chk:clt-mgf-proof
1. Bağımsızlık 2. adımda kullanılır: toplamın moment üreten fonksiyonu, moment üreten fonksiyonların çarpımıdır. Dağılımların aynı olması ise çarpımı tek bir $M_Y$ fonksiyonunun kuvveti olarak yazmak için kullanılır.
2. $\cosh s = 1 + \frac{s^2}{2} + \frac{s^4}{24} + \cdots$. $s = \frac{t}{\sqrt n}$ ile $\cosh\frac{t}{\sqrt n} = 1 + \frac{c_n}{n}$ olur, burada $c_n = \frac{t^2}{2} + \frac{t^4}{24n} + \cdots \to \frac{t^2}{2}$'dir. @lem:clt-exp-limit lemması $e^{t^2/2}$ limitini verir.
3. @lem:clt-exp-limit lemması için $c_n \to \frac{t^2}{2}$ gerekir. $\rho$ yalnızca sınırlıysa $c_n$ başka bir sayıya yakınsayabilir ya da limiti olmayabilir ve kuvvetin limiti $e^{t^2/2}$'den farklı olabilir.
:::

::: answer chk:clt-general
1. Varyans $3 - \frac94 = \frac34$ ile sonlu olduğundan @thm:clt teoremi uygulanır. Dağılımın 0 yakınında moment üreten fonksiyonu olmadığı için @thm:clt-mgf teoremi uygulanmaz.
2. $s_n^2 = \sum_{k=1}^n k^2 \approx \frac{n^3}{3}$ ve $\sum_{k=1}^n \mathbb{E}|X_k|^3 = \sum k^3 \approx \frac{n^4}{4}$'tür. $\delta = 1$ için Lyapunov koşulundaki oran yaklaşık $\frac{n^4/4}{(n^3/3)^{3/2}} = \frac{3^{3/2}}{4\sqrt n} \to 0$ olur, dolayısıyla koşul sağlanır.
3. Burada $s_n = 1$'dir ve @eq:clt-lindeberg içindeki toplam, sabit pozitif bir sayı olan $\mathbb{E}[X_1^2 \, \mathbf{1}\{|X_1| > \varepsilon\}]$'dir. Koşul sağlanmaz. Ama $\frac{S_n}{s_n} = X_1$ tam olarak normaldir. Lindeberg koşulu teorem için yeterlidir, gerekli değildir.
:::

::: answer chk:clt-uses
1. Ortalama 50, standart sapma 5'tir. Düzeltme olmadan $\Phi(\frac{40 - 50}{5}) = \Phi(-2) \approx 0.0228$. Düzeltmeyle $\Phi(\frac{40.5 - 50}{5}) = \Phi(-1.9) \approx 0.0287$. Kesin değer $0.0284$'tür.
2. $12.3 \pm 1.96 \cdot \frac{2.0}{\sqrt{400}} = 12.3 \pm 0.196$, yani aralık $[12.10, 12.50]$'dir.
3. $1.96 \cdot \frac{1}{2\sqrt n} \le 0.01$ koşulu $n \ge 98^2 = 9604$ verir.
:::

::: answer chk:clt-berry-esseen
1. $\rho = \mathbb{E}|U - \frac12|^3 = 2\int_0^{1/2} x^3 \, dx = \frac{1}{32}$ ve $\sigma^3 = 12^{-3/2}$'dir. Böylece $\frac{\rho}{\sigma^3} = \frac{12^{3/2}}{32} \approx 1.299$.
2. $n > 47.48^2 \approx 2254.4$ olduğunda sınır $\frac{0.4748}{\sqrt n} < 0.01$ olur, yani $n \ge 2255$.
3. $Z_n$'nin dağılım fonksiyonu $x_0$ noktasında $J$ kadar sıçrasın. $x_0$'ın biraz solundaki noktalarda fonksiyon $F_n(x_0-)$'a yakındır, $x_0$'da ise $F_n(x_0-) + J$'dir. $\Phi$ sürekli olduğu için $x_0$ yakınında tek bir $\Phi(x_0)$ sayısına yakındır. Bu sayı, $F_n(x_0-)$'dan ya da $F_n(x_0-) + J$'den en az $\frac J2$ kadar farklıdır.
:::

## Alıştırmalar

::: solution exr:clt-normal-binomial
Ortalama 50, standart sapma 5'tir. Düzeltme olmadan $\mathbb{P}(S \ge 60) \approx 1 - \Phi(2) = 0.02275$. Düzeltmeyle $1 - \Phi\big(\frac{59.5 - 50}{5}\big) = 1 - \Phi(1.9) = 0.02872$. Hatalar $0.0057$ ve $0.0003$'tür, yani düzeltme hatayı yirmide birine indirir.
:::

::: solution exr:clt-normal-poisson
Ortalama 100, standart sapma 10'dur. Düzeltmeyle $\mathbb{P}(X \le 90) \approx \Phi\big(\frac{90.5 - 100}{10}\big) = \Phi(-0.95) = 0.1711$. Düzeltme olmadan $\Phi(-1) = 0.1587$. Kesin değer $0.1714$'tür. Ortalaması 100 olan bir Poisson değişkeninin dağılımı, ortalaması 1 olan 100 bağımsız Poisson değişkeninin toplamının dağılımıdır. Bunların varyansı sonlu olduğundan @thm:clt teoremi uygulanır. @ex:clt-poisson-normal örneği aynı sonucu moment üreten fonksiyon yoluyla verir.
:::

::: solution exr:clt-standardize
1. $\mathbb{E}[\overline{U}] = \frac12$ ve $\operatorname{Var}(\overline{U}) = \frac{1}{12 \cdot 50} = \frac{1}{600}$'dür, bu yüzden standart sapma $\frac{1}{\sqrt{600}} \approx 0.0408$'dir.
2. $Z_{50} = \sqrt{600}\,(\overline{U} - \frac12)$.
3. $\mathbb{P}(\overline{U} > 0.55) = \mathbb{P}(Z_{50} > 0.05\sqrt{600}) \approx 1 - \Phi(1.225) \approx 0.110$.
:::

::: solution exr:clt-dice-sum
Toplamın ortalaması 350, standart sapması $\sqrt{100 \cdot 35/12} \approx 17.08$'dir. Düzeltmeyle $\mathbb{P}(S \le 330) \approx \Phi\big(\frac{330.5 - 350}{17.08}\big) = \Phi(-1.142) \approx 0.1268$ bulunur, kesin değer $0.12695$'tir. Üstteki $\%1$ için $1 - \Phi(z) = 0.01$ koşulu $z = 2.326$ verir. Sonra $\mathbb{P}(S \ge c + 1) \approx 1 - \Phi\big(\frac{c + 0.5 - 350}{17.08}\big) = 0.01$ koşulu $c + 0.5 \approx 389.7$ verir, yani $c \approx 389$.
:::

::: solution exr:clt-uniform-twelve
1. $\mathbb{E}[W] = 12 \cdot \frac12 - 6 = 0$ ve @thm:variance-of-sum gereğince $\operatorname{Var}(W) = 12 \cdot \frac{1}{12} = 1$.
2. $W = \frac{1}{\sqrt{12}}(Y_1 + \cdots + Y_{12})$ olur, burada $Y_i$ bağımsızdır, ortalamaları 0 ve varyansları 1'dir. $\mathbb{E}[(Y_1 + \cdots + Y_{12})^4]$ içinde yalnızca $Y_i^4$ ve $Y_i^2 Y_j^2$ terimlerinin ortalaması 0'dan farklıdır. Birinci türden 12, ikinci türden $3 \cdot 12 \cdot 11$ terim vardır. Böylece $\mathbb{E}[W^4] = \frac{12 \cdot \frac95 + 396}{144} = 2.9$ olur, 3'ten biraz azdır. $W$'nin kuyrukları normal kuyruklardan daha hafiftir.
3. Her zaman $|W| \le 6$ olduğundan $\mathbb{P}(|W| > 6) = 0$'dır. Normal dağılım $2 \cdot 10^{-9}$ verir. Merkez için $W$ iyidir ama uzak kuyrukları yoktur. $W$ ile yapılan nadir olaylar simülasyonu bunları hiç görmez. Bölüm 13 kesin yöntemleri verir.
:::

::: solution exr:clt-monte-carlo-samples
1. $\mathbb{E}[e^U] = e - 1$ ve $\mathbb{E}[e^{2U}] = \frac{e^2 - 1}{2}$'dir, bu yüzden $\operatorname{Var}(e^U) = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.2420$ ve $\sigma \approx 0.492$.
2. $1.96 \cdot \frac{0.492}{\sqrt n} \le 0.001$ koşulu yaklaşık $n \ge 930\,000$ verir.
3. Hoeffding, $2e^{-2n\varepsilon^2/(e - 1)^2} \le 0.05$ ister, yani $n \ge \frac{(e - 1)^2 \ln 40}{2 \cdot 10^{-6}} \approx 5.45$ milyon. Bu, neredeyse 6 katıdır.
:::

::: solution exr:clt-poll-small-p
$p(1 - p)$ fonksiyonu $[0, \frac12]$ üzerinde artandır, bu yüzden $p \le 0.1$ için $p(1 - p) \le 0.09$'dur. $1.96\sqrt{0.09/n} \le 0.03$ koşulu $n \ge \frac{1.96^2 \cdot 0.09}{0.0009} = 384.2$ verir, yani 385 kişi yeterlidir. $p \le 0.1$ bilgisi olmadan @ex:clt-poll örneğindeki ankette 1068 kişi gerekiyordu. $p$ hakkında biraz bilgi, örneklemin neredeyse üçte ikisini kazandırır.
:::

::: solution exr:clt-sample-sd
Kareyi açın: $\sum_i (X_i - \overline{X}_n)^2 = \sum_i X_i^2 - 2\overline{X}_n \sum_i X_i + n\overline{X}_n^2 = \sum_i X_i^2 - n\overline{X}_n^2$. Formülü elde etmek için $n - 1$'e bölün. $X_i^2$ değişkenleri bağımsız ve aynı dağılımlıdır, ortalamaları $\sigma^2 + \mu^2$ ile sonludur, bu yüzden güçlü yasaya göre $\frac1n\sum X_i^2 \to \sigma^2 + \mu^2$ hemen hemen kesin olarak geçerlidir. Ayrıca $\overline{X}_n \to \mu$ hemen hemen kesin olarak geçerlidir. İkisi de olasılığı 0 olan bir olayın dışında geçerlidir, çünkü böyle iki olayın birleşiminin olasılığı 0'dır. Orada $s_n^2 \to 1 \cdot (\sigma^2 + \mu^2 - \mu^2) = \sigma^2$ olur ve karekök sürekli olduğu için $s_n \to \sigma$.
:::

::: solution exr:clt-maximum-uniform
$x \ge 0$ ve $n > x$ için $\mathbb{P}(n(1 - M_n) > x) = \mathbb{P}(M_n < 1 - \frac xn) = (1 - \frac xn)^n \to e^{-x}$ olur; bunu @prop:elem-exp-limit önermesi verir. Böylece $x \ge 0$ için $\mathbb{P}(n(1 - M_n) \le x) \to 1 - e^{-x}$ olur ve $x < 0$ için iki taraf da 0'dır. Bu, ortalaması 1 olan üstel dağılımdır. $n = 1000$ için $\mathbb{P}(M_{1000} < 0.999) = \mathbb{P}(1000(1 - M_{1000}) > 1) \approx e^{-1} \approx 0.368$. Kesin değer $0.999^{1000} \approx 0.3677$'dir.
:::

::: solution exr:clt-galton
Paketin `TestBoardHundredRows` testi bunu $(2026, 2)$ tohumuyla yapar.

1. 50 numaralı gözde 7975 top vardır. Bu sayının ortalaması $7958.9$'dur ve yerel biçim $100000 \cdot \frac{\varphi(0)}{5} = 7978.8$ verir. Top sayısının standart sapması yaklaşık $\sqrt{7958.9 \cdot 0.92} \approx 86$'dır, yani sayı gürültünün çok içindedir.
2. Beklenen top sayısı en az 5 olan gözler 31'den 69'a kadar olanlardır, bunlar 39 tanedir. İstatistik $32.23$'tür. Doğru bir tahta için ortalaması yaklaşık 38'dir, yani değer olağandır.
3. $k \le 29$ ve $k \ge 71$ gözlerinin, yani toplam 60 gözün, beklenen top sayısı 1'in altındadır. 0 numaralı gözün olasılığı $2^{-100} \approx 7.9 \cdot 10^{-31}$'dir, bu yüzden ortalama $2^{100} \approx 1.3 \cdot 10^{30}$ top düşürmek gerekir.
:::

::: solution exr:clt-sup-distance
Paketin `TestBernoulliTenth` testi bunu $(2026, 300)$, $(2026, 301)$ ve $(2026, 302)$ tohumlarıyla yapar. Test $D_n = 0.2353$, $0.0822$ ve $0.0284$ buldu, yani $\sqrt n \, D_n = 0.744$, $0.822$ ve $0.897$. Üçü de Berry-Esseen değeri olan $1.298$'in altındadır. $n = 1000$ için kesin uzaklık $\frac{0.841}{\sqrt{1000}} = 0.0266$'dır. 100 000 kopyanın ampirik dağılım fonksiyonu gerçek olandan yaklaşık $0.003$'e kadar sapar ve supremum bu gürültüyü en kötü noktada yakalar. Bu yüzden kestirim biraz fazla büyüktür.
:::

::: solution exr:clt-lean
Alıştırmadaki koşullar Mathlib teoreminin koşullarıdır, bu yüzden ispat tek satırdır:

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' :=
  tendstoInDistribution_inv_sqrt_mul_sum_sub hY hX hindep hident
```

`Y` limitinin varyansı $\sigma^2$'dir, 1 değildir, bu yüzden $\sigma$'ya bölme yoktur. @thm:clt teoremindeki standartlaştırılmış toplam, ifadedeki dizinin $\frac1\sigma$ katıdır. $a_n = \frac1\sigma$ ve $b_n = 0$ ile @prop:clt-affine gereğince bu toplam, standart normal olan $\frac{Y}{\sigma}$'ya dağılımda yakınsar. `MemLp (X 0) 2 P` koşulu $\mathbb{E}[X_0^2] < \infty$ demektir, yani varyansın sonlu olması.
:::

::: solution exr:clt-berry-esseen-n
Bir zar için $\frac{\rho}{\sigma^3} = 1.280$'dir ve $\frac{0.4748 \cdot 1.280}{\sqrt n} < 0.01$ koşulu $n \ge 3693$ verir. $p = 0.1$ olan Bernoulli dağılımı için oran $2.733$'tür ve $n \ge 16\,843$ olur. Hilesiz madenî para için $\frac{0.399}{\sqrt n} < 0.01$ koşulu $n \ge 1592$ verir, oysa sınır $n \ge 2255$ ister. Para için sınır, $n$ bakımından yalnızca $1.4$ kat savurgandır.
:::

::: hint exr:clt-fixed-point
1. $\frac{W + W'}{\sqrt2}$'nin moment üreten fonksiyonu, @thm:mgf-sum-independent gereğince $M(\frac{t}{\sqrt2})^2$'dir. Özdeşliği $k$ kez uygulayın.
2. @eq:clt-mgf-taylor içindeki gibi $M(s) = 1 + \frac{s^2}{2} + o(s^2)$. $n = 2^k$ ile @lem:clt-exp-limit gereğince $M(\frac{t}{\sqrt n})^n \to e^{t^2/2}$ olur, ama sol taraf her $k$ için $M(t)$'dir. @thm:mgf-uniqueness ve @prop:mgf-normal ile bitirin.
:::

::: hint exr:clt-de-moivre-full
1. $\binom{2m}{m + d} / \binom{2m}{m}$ ifadesini faktöriyellerin bir oranı olarak yazın ve sadeleştirin.
2. $\ln\frac{m - j + 1}{m + j} = \ln\big(1 - \frac{2j - 1}{m + j}\big)$ olur ve bu, $j \le d$ için $-\frac{2j - 1}{m} + O\big(\frac{d^2}{m^2}\big)$'dir. $j = 1, \ldots, d$ üzerinden $2j - 1$ toplamı $d^2$'dir ve $\frac{d^2}{m} = \frac{2d^2}{n}$'dir. Hatalar toplamda 0'a yakınsayan $O(\frac{d^3}{m^2})$ olur.
3. @thm:stirling gereğince $\binom{2m}{m} 4^{-m} \sim \frac{1}{\sqrt{\pi m}}$. İki parçayı birleştirin ve $\frac{2}{\sqrt n}\varphi\big(\frac{2d}{\sqrt n}\big)$ ile karşılaştırın.
:::

::: hint exr:clt-gamma
$(n - 1)! = \frac{n!}{n}$ yazın ve $n!$ için Stirling formülünü kullanın. $x = n + \sqrt n z$ ile $\ln(x^{n-1}e^{-x}) = (n - 1)\ln n + (n - 1)\ln(1 + \frac{z}{\sqrt n}) - n - \sqrt n z$ olur. $\ln(1 + u) = u - \frac{u^2}{2} + O(u^3)$ açılımını kullanın; $\sqrt n$ mertebesindeki terimler sadeleşir ve $-\frac{z^2}{2}$ kalır. Tepe noktası için $(n - 1)\ln x - x$'in türevini 0'a eşitleyin.
:::

::: hint exr:clt-cauchy
1. Standart Cauchy dağılımında $\mathbb{P}(|X| \le 1) = \frac{2}{\pi}\arctan 1 = \frac12$'dir.
2. $\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) = \frac2\pi \arctan\frac{a}{\sqrt n} \to 0$. $W$ limiti var olsaydı, böyle her $a$ için süreklilik noktaları $\pm a$'da $\mathbb{P}(-a < W \le a) = 0$ olurdu, bu da imkânsızdır.
3. $a_n = n$: her $n$ için $\frac{S_n}{n} = \overline{X}_n$ standart Cauchy'dir.
:::

::: hint exr:clt-lindeberg
1. Olay üzerinde $\frac{|X_k - \mu_k|}{\varepsilon s_n} > 1$ olur, bu yüzden $(X_k - \mu_k)^2 \le \frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^{\delta}}$. $k$ üzerinden toplayın ve $s_n^2$'ye bölün.
2. $\sigma_k^2 = \mathbb{E}[(X_k - \mu_k)^2]$ ifadesini $|X_k - \mu_k| \le \varepsilon s_n$ ve $|X_k - \mu_k| > \varepsilon s_n$ olayları üzerinde ayırın. Birinci parça en çok $\varepsilon^2 s_n^2$'dir.
3. $k \le n$ için $|X_k| \le n^a$ ve $s_n^2 = \frac13 \sum_{k \le n} k^{2a} \ge c \, n^{2a+1}$'dir. Böylece $\frac{n^a}{s_n} \to 0$ olur ve göstergeler büyük $n$ için kaybolur.
4. $\frac{\sigma_n^2}{s_n^2} \to \frac34$. $S_n$ toplamı, eşit olasılıklarla $\pm 2 \pm 4 \pm \cdots \pm 2^n$ biçimindeki $2^n$ değeri alır ve bu değerler eşit aralıklıdır. $\frac{S_n}{s_n}$'nin limiti $[-\sqrt3, \sqrt3]$ üzerinde düzgündür, normal değildir.
:::
