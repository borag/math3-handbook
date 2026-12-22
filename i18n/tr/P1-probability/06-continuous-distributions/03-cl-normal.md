---
title: Normal dağılım
source: content/P1-probability/06-continuous-distributions/03-cl-normal.md
source_hash: "e27dfa8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir haritacı bir açıyı on kez ölçer ve birbirinden azıcık farklı on sayı elde eder. Hatalar birçok küçük nedenden gelir. Çoğu hata küçüktür, büyük hatalar nadirdir ve pozitif ve negatif hatalar eşit olasılıklıdır. 1809'da Carl Friedrich Gauss, hangi hata yasası altında ölçümlerin ortalamasının en iyi kestirim olduğunu sordu [@gauss1809]. Cevabı, $e^{-x^2 / (2\sigma^2)}$ ile orantılı bir yoğunluktu: çan eğrisi. Bölüm 11, bu dağılımın neden bu kadar sık ortaya çıktığını açıklar.

## Tanım

::: definition def:normal-law (Normal dağılım)
$\mu \in \mathbb{R}$ ve $\sigma > 0$ olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in parametreleri $\mu$ ve $\sigma^2$ olan **normal dağılım**ı (normal distribution) vardır denir:
$$ f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp\Big( -\frac{(x - \mu)^2}{2 \sigma^2} \Big) , \qquad x \in \mathbb{R} . $$ {#eq:cl-normal-density}
Bunu $X \sim \mathcal{N}(\mu, \sigma^2)$ diye yazarız. $\mathcal{N}(0, 1)$ dağılımına **standart normal dağılım** (standard normal distribution) denir; yoğunluğu şudur:
$$ \varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} . $$
:::

::: lean def:normal-law
:::

Normal dağılıma Gauss dağılımı da denir. $Z$ harfi çoğu kez standart normal bir değişkenin yerine geçer. Analiz dersinde $\varphi$, has olmayan bir integralin örneği olarak karşımıza çıkmıştı (@ex:tech-normal-density).

::: theorem thm:normal-density-integrates (Normal yoğunluğun integrali 1'dir)
Her $\mu \in \mathbb{R}$ ve $\sigma > 0$ için, @eq:cl-normal-density içindeki $f$ fonksiyonu $\int_{-\infty}^{\infty} f(x) \, dx = 1$ eşitliğini sağlar.
:::

::: proof
$f$ fonksiyonu pozitif ve süreklidir. Sınırlı bir aralıkta $x = \mu + \sigma \sqrt 2 \, u$ dönüşümünü yapın (@cor:ftc-linear-substitution). O zaman $(x - \mu)^2 / (2\sigma^2) = u^2$ ve $dx = \sigma \sqrt 2 \, du$ olur, dolayısıyla $a < b$ için şu bulunur:
$$ \int_a^b f(x) \, dx = \frac{\sigma \sqrt 2}{\sigma \sqrt{2\pi}} \int_{a'}^{b'} e^{-u^2} \, du = \frac{1}{\sqrt \pi} \int_{a'}^{b'} e^{-u^2} \, du , $$
Burada $a' = (a - \mu)/(\sigma\sqrt2)$ ve $b' = (b - \mu)/(\sigma\sqrt2)$'dir. $a \to -\infty$ ve $b \to \infty$ iken $a' \to -\infty$ ve $b' \to \infty$ olur. Sağ taraf, Gauss integrali @eq:tech-gaussian (@thm:gaussian-integral) gereğince $\frac{1}{\sqrt\pi} \cdot \sqrt\pi = 1$ değerine yakınsar.
:::

::: lean thm:normal-density-integrates
:::

Demek ki $f$ bir yoğunluktur ve @thm:quantile-transform gereğince bu yoğunluğa sahip bir rastgele değişken vardır. Yoğunluk $\mu$ etrafında simetriktir, en büyük değeri $1/(\sigma\sqrt{2\pi})$'yi $\mu$'de alır ve iki yanda hızla düşer. İkinci türevi $f''(x) = \sigma^{-4} \big( (x - \mu)^2 - \sigma^2 \big) f(x)$ olduğundan eğri, $\mu \pm \sigma$ noktalarında içbükeyden dışbükeye geçer. @fig:cl-normal-family içinde $\mu$ çanı kaydırır, $\sigma$ ise onu daha geniş ve daha alçak yapar.

::: figure fig:cl-normal-family {fig=p1-normal-family width=1}
Normal yoğunluklar. (a) $\mu = -2$, 0 ve 2 için $\mathcal{N}(\mu, 1)$: aynı çan doğru boyunca kaydırılmıştır. (b) $\sigma = \frac12$, 1 ve 2 için $\mathcal{N}(0, \sigma^2)$. Merkezdeki yükseklik $1/(\sigma\sqrt{2\pi})$'dir; küçük $\sigma$ dar ve uzun bir çan, büyük $\sigma$ geniş ve yassı bir çan verir.
:::

Normal dağılıma yakın değişkenlere örnekler:

- dikkatli bir ölçümün hatası;
- büyük bir ülkede rastgele seçilen yetişkin bir kadının boyu;
- 100 zarın gösterdiği sayıların toplamı (Bölüm 11 nedenini açıklar);
- sıvı içindeki küçük bir parçacığın bir süre sonra tek bir eksen boyunca konumu.

Örnek olmayan bir durum: rastgele seçilen bir kişinin geliri. Yoğunluğun sağda uzun bir kuyruğu vardır ve simetrik değildir. @sec:cl-normal-functions kısmındaki log-normal dağılım gelirlere daha iyi uyar.

## Ortalama, varyans ve afin dönüşümler

::: proposition prop:cl-standard-normal-moments (Standart normal dağılımın ortalaması ve varyansı)
$Z \sim \mathcal{N}(0, 1)$ ise $\mathbb{E}[Z] = 0$ ve $\operatorname{Var}(Z) = 1$'dir.
:::

::: proof
Önce, $-\varphi$ fonksiyonunun türevi $z \varphi(z)$ olduğundan $\int_0^b z \varphi(z) \, dz = \frac{1}{\sqrt{2\pi}} \big( 1 - e^{-b^2/2} \big) \to \frac{1}{\sqrt{2\pi}}$ olur. Simetriden $\int_{-\infty}^\infty |z| \varphi(z) \, dz = \frac{2}{\sqrt{2\pi}}$ sonludur, dolayısıyla $Z$'nin bir ortalaması vardır. $z \varphi(z)$ fonksiyonu tektir, bu yüzden $[-b, b]$ üzerindeki integralleri 0'dır ve $\mathbb{E}[Z] = 0$ olur.

İkinci moment için $[-b, b]$ üzerinde $z$ ve $z \varphi(z) = (-\varphi)'(z)$ çarpanlarıyla kısmi integral alın:
$$ \int_{-b}^{b} z^2 \varphi(z) \, dz = \big[ -z \varphi(z) \big]_{-b}^{b} + \int_{-b}^{b} \varphi(z) \, dz = -2b \varphi(b) + \int_{-b}^{b} \varphi(z) \, dz . $$
$b \to \infty$ iken $b \varphi(b) \to 0$ olur, çünkü $b \ge 2$ için $b e^{-b^2/2} \le b e^{-b} \to 0$'dır (@prop:exp-dominates-polynomials). Son integral @thm:normal-density-integrates gereğince 1'e yakınsar. Böylece @thm:lotus gereğince $\mathbb{E}[Z^2] = 1$ ve $\operatorname{Var}(Z) = 1 - 0^2 = 1$ bulunur.
:::

::: lean prop:cl-standard-normal-moments
:::

Her normal dağılım, kaydırılmış ve uzatılmış bir standart normal dağılımdır.

::: theorem thm:normal-affine (Normal değişkenlerin afin dönüşümleri)
$X \sim \mathcal{N}(\mu, \sigma^2)$ olsun; $a \neq 0$ ve $b$ gerçek sayılar olsun. O zaman şu geçerlidir:
$$ aX + b \sim \mathcal{N}(a\mu + b, \, a^2 \sigma^2) . $$
Özellikle $Z = (X - \mu)/\sigma \sim \mathcal{N}(0, 1)$'dir ve $Z \sim \mathcal{N}(0, 1)$ ise $\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$'dir.
:::

::: proof
@thm:density-transform sonucunu $I = \mathbb{R}$ ile uygulayın; burada $X$'in $f$ yoğunluğu süreklidir ve $g(x) = ax + b$ için $g'(x) = a \neq 0$'dır. O zaman $J = \mathbb{R}$, $h(y) = (y - b)/a$ ve $\lvert h'(y) \rvert = 1/\lvert a \rvert$ olur. Böylece $Y = aX + b$ değişkeninin yoğunluğu şudur:
$$ f_Y(y) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{\big( (y - b)/a - \mu \big)^2}{2\sigma^2} \Big) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{(y - a\mu - b)^2}{2 a^2 \sigma^2} \Big) , $$
Çünkü $\big( (y - b)/a - \mu \big)^2 = (y - b - a\mu)^2 / a^2$'dir. Bu, ortalaması $a\mu + b$ ve standart sapması $\lvert a \rvert \sigma$ olan @eq:cl-normal-density yoğunluğudur. İki özel durum $a = 1/\sigma$, $b = -\mu/\sigma$ ve $a = \sigma$, $b = \mu$ durumlarıdır.
:::

::: lean thm:normal-affine
:::

$X = \mu + \sigma Z$ alındığında, doğrusallık ve @prop:variance-formula gereğince $\mathbb{E}[X] = \mu$ ve $\operatorname{Var}(X) = \sigma^2$ bulunur. Demek ki $\mathcal{N}(\mu, \sigma^2)$ dağılımının parametreleri onun ortalaması ve varyansıdır, $\sigma$ da standart sapmasıdır.

## Dağılım fonksiyonu

::: definition def:standard-normal-cdf (Standart normal dağılım fonksiyonu)
$\mathcal{N}(0, 1)$ dağılımının dağılım fonksiyonu şudur:
$$ \Phi(x) = \int_{-\infty}^{x} \varphi(t) \, dt = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{x} e^{-t^2/2} \, dt , \qquad x \in \mathbb{R} . $$
:::

::: lean def:standard-normal-cdf
:::

$\varphi$ simetrik olduğundan $\Phi(0) = \frac12$ ve $\Phi(-x) = 1 - \Phi(x)$ olur. @thm:normal-affine gereğince her normal olasılık $\Phi$'nin bir değeridir: $X \sim \mathcal{N}(\mu, \sigma^2)$ ise şu eşitlik geçerlidir:
$$ \mathbb{P}(a < X \le b) = \mathbb{P}\Big( \frac{a - \mu}{\sigma} < Z \le \frac{b - \mu}{\sigma} \Big) = \Phi\Big( \frac{b - \mu}{\sigma} \Big) - \Phi\Big( \frac{a - \mu}{\sigma} \Big) . $$ {#eq:cl-normal-standardize}
$\Phi$ fonksiyonunun temel fonksiyonlarla yazılmış bir formülü yoktur. Bu, diferansiyel cebirin bir teoremidir ve biz onu ispatlamıyoruz. Bu yüzden $\Phi$ bir tablodan ya da bir programdan gelir. Yazılımlar çoğu kez $\operatorname{erf}(x) = \frac{2}{\sqrt\pi} \int_0^x e^{-t^2} \, dt$ hata fonksiyonunu verir. $t = u/\sqrt2$ dönüşümü şu bağı verir:
$$ \Phi(x) = \frac12 \Big( 1 + \operatorname{erf}\Big( \frac{x}{\sqrt 2} \Big) \Big) . $$ {#eq:cl-phi-erf}
İşte kısa bir tablo. Negatif $x$ için $\Phi(-x) = 1 - \Phi(x)$ eşitliğini kullanın.

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 | 1.25 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.5000 | 0.5987 | 0.6915 | 0.7734 | 0.8413 | 0.8944 |

| $x$ | 1.5 | 1.645 | 1.96 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.9332 | 0.9500 | 0.9750 | 0.9772 | 0.9938 | 0.9987 |

Tablo, 68, 95 ve 99.7 kuralını verir. $X \sim \mathcal{N}(\mu, \sigma^2)$ ve $k > 0$ için @eq:cl-normal-standardize, $\mathbb{P}(\lvert X - \mu \rvert \le k\sigma) = \Phi(k) - \Phi(-k) = 2\Phi(k) - 1$ sonucunu verir. $k = 1$, 2 ve 3 için bu değerler yaklaşık 0.683, 0.954 ve 0.997'dir (@fig:cl-normal-68-95). Chebyshev eşitsizliği (@thm:chebyshev-inequality) ise $k = 3$ için yalnızca $1 - \frac19 \approx 0.89$ sınırını verir, çünkü varyansı olan her dağılım için geçerlidir.

::: figure fig:cl-normal-68-95 {fig=p1-normal-68-95 width=1}
Ortalamanın bir, iki ve üç standart sapma içindeki alanları taralı olarak normal yoğunluk. (a) $\mathbb{P}(\lvert X - \mu \rvert \le \sigma) \approx 0.683$. (b) $\mathbb{P}(\lvert X - \mu \rvert \le 2\sigma) \approx 0.954$. (c) $\mathbb{P}(\lvert X - \mu \rvert \le 3\sigma) \approx 0.997$.
:::

## Dağılım fonksiyonunu hesaplamak

Bir program $\Phi(x)$ değerini nasıl bulur? $x \ge 0$ için $\Phi(x) = \frac12 + \int_0^x \varphi(t) \, dt$ olur; integral sınırlı bir aralık üzerindedir ve integrand pürüzsüzdür. Simpson kuralı (@def:simpson-rule) onu hesaplar. `examples/P1/normalcdf` paketi bunu yapar. Paketin `Simpson` fonksiyonu $1, 4, 2, 4, \ldots, 2, 4, 1$ ağırlıklarını kullanır.

```go file=examples/P1/normalcdf/normalcdf.go region=simpson
h := (b - a) / float64(n)
s := f(a) + f(b)
for k := 1; k < n; k++ {
    if k%2 == 1 {
        s += 4 * f(a+float64(k)*h) // the odd nodes
    } else {
        s += 2 * f(a+float64(k)*h) // the even nodes inside
    }
}
```

`Phi` fonksiyonu yoğunluğu 0'dan $x$'e kadar integre eder ve negatif $x$ için simetriyi kullanır.

```go file=examples/P1/normalcdf/normalcdf.go region=phi
if x < 0 {
    return 1 - Phi(-x, n) // the symmetry Phi(-x) = 1 - Phi(x)
}
return 0.5 + Simpson(Density, 0, x, n)
```

Go kütüphanesinde hata fonksiyonu vardır ve @eq:cl-phi-erf onu bir referans değere çevirir. Tablo, $[0, x]$ üzerinde $n$ panel için `Phi(x, n)` ile referans değer $\Phi(x)$ arasındaki uzaklığı verir.

| $n$ | $x = 1$ | $x = 2$ | $x = 3$ |
|---|---|---|---|
| 2 | $1.8 \cdot 10^{-4}$ | $3.6 \cdot 10^{-3}$ | $3.8 \cdot 10^{-2}$ |
| 4 | $1.1 \cdot 10^{-5}$ | $4.9 \cdot 10^{-5}$ | $1.7 \cdot 10^{-4}$ |
| 8 | $6.6 \cdot 10^{-7}$ | $2.5 \cdot 10^{-6}$ | $8.6 \cdot 10^{-6}$ |
| 16 | $4.1 \cdot 10^{-8}$ | $1.5 \cdot 10^{-7}$ | $5.5 \cdot 10^{-7}$ |
| 32 | $2.6 \cdot 10^{-9}$ | $9.2 \cdot 10^{-9}$ | $3.4 \cdot 10^{-8}$ |
| 64 | $1.6 \cdot 10^{-10}$ | $5.7 \cdot 10^{-10}$ | $2.1 \cdot 10^{-9}$ |

$n = 8$'den itibaren $n$'nin her ikiye katlanışı hatayı yaklaşık 16'ya böler. Bu, Simpson kuralının hata sınırının öngördüğü $2^4$ çarpanıdır (@thm:simpson-error). Burada $\varphi''''(t) = (t^4 - 6t^2 + 3) \varphi(t)$ olur ve mutlak değerinin en büyük değeri $3\varphi(0) \approx 1.20$'dir. $x = 3$ ve $n = 64$ için sınır $9.6 \cdot 10^{-8}$'dir, gerçek hata ise $2.1 \cdot 10^{-9}$'dur. @exr:cl-normalcdf-compute alıştırması daha fazlasını ister.

::: example ex:cl-heights (Çözümlü bir örnek: boylar)
Bir ülkedeki yetişkin kadınların boyları santimetre cinsinden $\mathcal{N}(165, 7^2)$ dağılımına yakındır. 180 cm'den uzun kadınların oranını ve kadınların $\%90$'ının aşmadığı boyu bulun.

@eq:cl-normal-standardize gereğince $\mathbb{P}(X > 180) = 1 - \Phi\big( \frac{180 - 165}{7} \big) = 1 - \Phi(2.14) \approx 1 - 0.984 = 0.016$ olur. Yani kadınların yaklaşık $\%1.6$'sı 180 cm'den uzundur. İkinci soru için $\Phi\big( \frac{x - 165}{7} \big) = 0.9$ olacak şekilde bir $x$ gerekir. Bir programın tablosu $\Phi(1.2816) \approx 0.9000$ verir, dolayısıyla $x = 165 + 7 \cdot 1.2816 \approx 174.0$ cm bulunur. Gerçek bir nüfus tam olarak normal değildir ve modelin uzak kuyruklarına dikkat etmek gerekir: model, $-10$ cm'lik bir boya çok küçük ama pozitif bir olasılık verir.
:::

::: pitfall pit:cl-variance-or-sd (Varyans mı, standart sapma mı)
$\mathcal{N}(\mu, \sigma^2)$ dağılımında ikinci parametre varyanstır. Yani $\mathcal{N}(0, 4)$ dağılımının standart sapması 4 değil 2'dir ve bu dağılım için $\mathbb{P}(X > 2) = 1 - \Phi(1) \approx 0.16$ olur. Bazı kitaplar ve programlar ikinci parametre olarak $\sigma$'yı kullanır. Mathlib, `gaussianReal μ v` yazar; buradaki `v` varyanstır ve negatif olmayan bir gerçek sayı olmalıdır.
:::

::: check chk:cl-normal
1. $X \sim \mathcal{N}(10, 4)$ olsun. $\mathbb{P}(X \le 13)$, $\mathbb{P}(8 < X \le 12)$ ve $\mathbb{P}(X > 6)$ değerlerini bulun.
2. $Z \sim \mathcal{N}(0, 1)$ olsun. $3 - 2Z$ değişkeninin dağılımını bulun ve $\mathbb{P}(\lvert Z \rvert \le c) = 0.95$ olacak şekilde $c$'yi bulun.
3. $n = 16$ panelli Simpson kuralının $x = 3$ için hatası $5.5 \cdot 10^{-7}$'dir. $n = 128$ için hatayı öngörün ve nedenini söyleyin.
:::
