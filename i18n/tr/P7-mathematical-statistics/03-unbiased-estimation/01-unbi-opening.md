---
title: Sessiz bir saniyenin olasılığı
source: content/P7-mathematical-statistics/03-unbiased-estimation/01-unbi-opening.md
source_hash: "e898e670"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_1, \ldots, X_{10}$, @eq:smod-counts içindeki sayımlar olsun; bunlar bağımsızdır ve dağılımları ortalaması $\lambda$ olan Poisson dağılımıdır. Toplamları $S = 36$'dır. Bir saniyede hiç parçacık olmama olasılığı $\psi(\lambda) = e^{-\lambda}$'dır.

## Üç kestirim

1. Parçacıksız saniyelerin oranı; ortalaması $e^{-\lambda}$'dır.
2. [[maximum-likelihood-estimator|En çok olabilirlik kestirimi]] $e^{-S/10}$.
3. $0.9^S$ sayısı. Onun da ortalaması $e^{-\lambda}$'dır.

$S$ toplamının dağılımı, ortalaması $10 \lambda$ olan Poisson dağılımıdır; bu yüzden şu geçerlidir:
$$ E_\lambda \, 0.9^S = \sum_{s=0}^\infty 0.9^s \, e^{-10 \lambda} \frac{(10 \lambda)^s}{s!} = e^{-10 \lambda} e^{9 \lambda} = e^{-\lambda} . $$ {#eq:unbi-silent-mean}

Birinci kestirimin varyansı $\frac{1}{10} e^{-\lambda} (1 - e^{-\lambda})$'dır. $0.9^S$'nin varyansı $0.81^S$'nin ortalamasından çıkar; bu ortalama aynı toplamla $e^{-1.9 \lambda}$'dır:
$$ \operatorname{Var}_\lambda 0.9^S = e^{-1.9 \lambda} - e^{-2\lambda} = e^{-2\lambda} ( e^{\lambda/10} - 1 ) . $$ {#eq:unbi-silent-variance}

Tablo, $\lambda = 3.6$ noktasındaki hata kareler ortalamalarını veriyor.

| kestirim | değer | ortalama | hata kareler ortalaması |
| --- | --- | --- | --- |
| sessiz saniyelerin oranı | $0$ | $0.0273$ | $26.6 \cdot 10^{-4}$ |
| $e^{-S/10}$ | $0.0273$ | $0.0325$ | $4.35 \cdot 10^{-4}$ |
| $0.9^S$ | $0.0225$ | $0.0273$ | $3.24 \cdot 10^{-4}$ |

## İki soru

*Daha iyi bir yansız kestirim var mı?* Hayır: @sec:unbi-umvu gereğince hiçbir $\lambda$ için, hiçbir yansız kestirimin varyansı $0.9^S$'ninkinden küçük değildir.

*Bir kestirim ne kadar iyi olabilir?* P2'deki Cramér-Rao alt sınırına göre (@thm:mle-cramer-rao) hiçbir yansız kestirimin varyansı $\frac{\lambda}{10} e^{-2\lambda}$'nın altında değildir. $\lambda = 3.6$ için bu $2.69 \cdot 10^{-4}$'tür; demek ki alt sınır doğrudur, ama hiçbir kestirim ona ulaşmaz. @sec:unbi-hcr kısmında türev kullanmayan bir sınır tam olarak $3.24 \cdot 10^{-4}$ verir.

İki cevap da yanlı olan ikinci kestirimi kapsamaz. Tek bir $\lambda$ noktasındaki hiçbir sınır bütün kestirimler için geçerli değildir: $e^{-3.6}$ sabitinin $\lambda = 3.6$ noktasındaki hatası $0$'dır. @sec:unbi-van-trees kısmında $\lambda$ üzerinden ortalama alıyoruz.

::: check chk:unbi-opening
1. On sayımın toplamı $20$'dir ve ikisi $0$'dır. Üç kestirimi hesaplayın.
2. Hangi $a$ sayıları için $a^S$'nin ortalaması her $\lambda$ için $e^{-2\lambda}$'ya eşittir? Bu kestirim ne zaman işe yarar?
3. Her $\lambda > 0$ için $\frac{\lambda}{10} e^{-2\lambda}$ alt sınırının @eq:unbi-silent-variance varyansından küçük olduğunu gösterin.
:::
