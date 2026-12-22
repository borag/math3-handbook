---
title: Örnek çekmek
source: content/P1-probability/06-continuous-distributions/06-cl-sampling.md
source_hash: "3606a9bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yardım hattı ne sıklıkla aşırı yüklenir? Bir program hattı birçok kez simüle edebilir. Bunun için bu bölümdeki dağılımlardan örneklere ihtiyaç duyar. Bir bilgisayar, $\operatorname{Unif}(0, 1)$ dağılımından bağımsız örnekler gibi davranan sayılar üretir ve Bölüm 13 bunu nasıl yaptığını inceler. Burada daha basit bir soru soruyoruz: düzgün sayıları verilen bir dağılımın örneklerine nasıl dönüştürürüz?

## Ters çevirme

Bölüm 3'teki kantil dönüşümü bu soruyu her dağılım için yanıtlar. $F$ bir dağılım fonksiyonu ve $U \sim \operatorname{Unif}(0, 1)$ ise $F^{-1}(U)$ değişkeninin dağılım fonksiyonu $F$'dir (@thm:quantile-transform). $F$, bir $(c, d)$ aralığında sürekli ve kesin artan, solunda $F = 0$ ve sağında $F = 1$ ise $(0, 1)$ üzerindeki $F^{-1}$ kantil fonksiyonu, $F$'nin $(c, d)$ üzerindeki olağan [[inverse-function]]udur. Dolayısıyla $F(x) = u$ denkleminin bir formülle çözümü varsa dağılımdan örnek çekmek kolaydır.

| dağılım | $F(x)$ | örnek $F^{-1}(U)$ |
|---|---|---|
| $\operatorname{Unif}(a, b)$ | $(x - a)/(b - a)$ | $a + (b - a) U$ |
| $\operatorname{Exp}(\lambda)$ | $1 - e^{-\lambda x}$ | $-\ln(1 - U)/\lambda$ |
| $\operatorname{Cauchy}(x_0, \gamma)$ | $\frac12 + \frac1\pi \arctan\big( (x - x_0)/\gamma \big)$ | $x_0 + \gamma \tan\big( \pi (U - \frac12) \big)$ |
| $\operatorname{Beta}(\alpha, 1)$ | $x^\alpha$ | $U^{1/\alpha}$ |
| $\mathcal{N}(0, 1)$ | $\Phi(x)$ | $\Phi^{-1}(U)$, bir programla |

Üstel dağılımın örneği $-\ln(U)/\lambda$ diye de yazılabilir, çünkü $1 - U$ ile $U$ aynı dağılıma sahiptir (@prop:cl-uniform-facts). @ex:rv-exponential-from-uniform içindeki biçim budur. Cauchy örneği, $\pi(U - \frac12)$ açısıyla @prop:cl-cauchy-tangent içindeki deniz feneridir.

::: example ex:cl-sample-exponential (Çözümlü bir örnek: üç bekleme)
Bir program $0.12$, $0.65$ ve $0.97$ düzgün sayılarını çekiyor. Bunları $\operatorname{Exp}(2)$ ve standart Cauchy dağılımının örneklerine dönüştürün.

$-\ln(1 - u)/2$ ile $-\ln(0.88)/2 \approx 0.064$, $-\ln(0.35)/2 \approx 0.525$ ve $-\ln(0.03)/2 \approx 1.753$ buluruz. $\tan(\pi(u - \frac12))$ ile $\tan(-0.38\pi) \approx -2.53$, $\tan(0.15\pi) \approx 0.51$ ve $\tan(0.47\pi) \approx 10.58$ buluruz. $F^{-1}$ dönüşümü artan olduğu için örneklerin sırası düzgün sayıların sırasıyla aynıdır.
:::

## Normal dağılım için ters çevirme

Normal dağılımda $\Phi^{-1}$ için bir formül yoktur, ama bir program $\Phi(x) = u$ denklemini sayısal olarak çözebilir. $\Phi$ sürekli ve kesin artan olduğundan ikiye bölme yöntemi işe yarar. $\Phi(\ell) < u < \Phi(r)$ olacak şekilde bir $[\ell, r]$ aralığıyla başlayın. Orta nokta $m$'ye bakın, işaret değişiminin olduğu yarıyı tutun ve tekrarlayın. `examples/P1/normalcdf` paketindeki `Quantile` fonksiyonu bunu @eq:cl-phi-erf içindeki referans değerle yapar.

```go file=examples/P1/normalcdf/normalcdf.go region=quantile
lo, hi := -40.0, 40.0 // PhiErf(lo) < p < PhiErf(hi)
for i := 0; i < 100; i++ {
    mid := (lo + hi) / 2
    if PhiErf(mid) < p {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

100 kez ikiye böldükten sonra aralığın uzunluğu $80 / 2^{100}$ olur ve bu, bir `float64` değerinin duyarlığının çok altındadır. Bu yüzden sonuç yalnızca `PhiErf` fonksiyonunun duyarlığıyla sınırlıdır. Örneğin `Quantile(0.975)`, @sec:cl-normal kısmındaki bilinen $1.96$ değeri olan $1.959963984540054$ sonucunu verir. Paketin `Normal` fonksiyonu `Quantile` fonksiyonunu bir düzgün sayıya uygular. Her normal dağılım standart olandan elde edilir: @thm:normal-affine gereğince $\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$.

İkiye bölme yöntemi yavaştır, çünkü her örnek için hata fonksiyonunu 100 kez hesaplamak gerekir. Gerçek kütüphaneler daha hızlı yöntemler kullanır. 1958'de George Box ve Mervin Muller, iki bağımsız düzgün sayı $U_1$ ve $U_2$'yi iki bağımsız standart normal sayıya dönüştürmenin bir yolunu buldu [@box1958]:
$$ Z_1 = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Z_2 = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
Fikir, @ex:cl-dart örneğindeki ok atışının tersten okunmasıdır. $R^2 = Z_1^2 + Z_2^2$ uzaklık karesinin $\operatorname{Exp}(\frac12)$ olması gerekir ve $-2 \ln U_1$ bu dağılımın bir örneğidir. Noktanın açısı düzgün olmalıdır ve $2\pi U_2$ düzgündür. $Z_1$ ve $Z_2$'nin bağımsız ve normal olduğunun ispatı, Bölüm 7'deki ortak yoğunluklar için değişken değiştirmeyi gerektirir. Bunu Bölüm 13 verir.

## Toplamlar ve başka dönüşümler

Bazı dağılımlardan, başka dağılımlarla ilişkileri sayesinde kolayca örnek çekilir.

- $r$ tam sayı olmak üzere $\operatorname{Gamma}(r, \lambda)$: $r$ bağımsız $\operatorname{Exp}(\lambda)$ örneğinin toplamı, yani $-\ln(U_1 U_2 \cdots U_r)/\lambda$ (toplamın dağılımını Bölüm 7 ispatlar).
- $\chi^2(k)$: @fig:cl-chi-squared içindeki gibi, $k$ bağımsız standart normal örneğin karelerinin toplamı.
- Log-normal dağılım: standart normal bir $Z$ örneği için $e^{\mu + \sigma Z}$.
- $\operatorname{Beta}(k, n + 1 - k)$: $n$ bağımsız düzgün örneğin $k$'inci en küçüğü (@exr:cl-beta-order-statistics).

Diğer dağılımlar için reddetme denen bir yöntem, istenen yoğunluğun üstündeki basit bir yoğunluğun altından noktalar çeker ve istenen yoğunluğun altında kalan noktaları tutar. Luc Devroye (1986) yüzlerce dağılım için bu tür yöntemleri bir araya getirir [@devroye1986] ve Bölüm 13 reddetme yönteminin doğru olduğunu ispatlar.

Örnek olmayan bir durum: yalnızca bir sabit çarpan farkıyla bilinen bir yoğunluktan bu yöntemlerle örnek çekmek zordur. Bölüm 13 bu tür dağılımları Markov zincirleriyle ele alır.

::: pitfall pit:cl-log-zero (Sıfırın logaritması)
Birçok üreteç $[0, 1)$ aralığında sayılar döndürür, bu yüzden küçük bir olasılıkla $U = 0$ olabilir. O zaman $-\ln(U)/\lambda$ değeri $+\infty$ olur ve program ya hata verir ya da yanlış bir değer döndürür. $[0, 1)$ üzerinde güvenli olan $-\ln(1 - U)/\lambda$ ifadesini kullanın ya da `Normal` fonksiyonunun yaptığı gibi $U = 0$ olduğunda yeniden çekin.
:::

::: check chk:cl-sampling
1. Bir düzgün $U$ sayısını $\operatorname{Unif}(-1, 3)$ örneğine dönüştüren bir formül ve $\operatorname{Exp}(\frac12)$ örneğine dönüştüren bir formül verin.
2. $[0, 1]$ üzerindeki $2x$ yoğunluğu $\operatorname{Beta}(2, 1)$ dağılımıdır. Bundan örnek çekmek için bir formül bulun ve $U = 0.25$ için örneği bulun.
3. `Normal` fonksiyonundan $\mathcal{N}(10, 9)$ örneğinin nasıl çekileceğini açıklayın.
:::
