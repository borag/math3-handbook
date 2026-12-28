---
title: Onu bulmanın üç yolu
source: content/P7-mathematical-statistics/03-unbiased-estimation/03-unbi-methods.md
source_hash: "7a351e5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$ tam ve yeterliyse, $T$'nin ortalaması doğru olan bir fonksiyonuna ihtiyacımız vardır (@thm:unbi-convex-loss).

## Denklemi çözmek

::: example ex:unbi-bernoulli (Yazı tura atışlarından polinomlar)
$X$, tura olasılığı $p \in (0, 1)$ olan $n$ atıştaki turaların sayısı olsun. Yeterli ve tamdır. Her $\eta$ için
$$ E_p \, \eta(X) = \sum_{x=0}^n \eta(x) \binom{n}{x} p^x (1 - p)^{n - x} $$
$p$'nin derecesi en çok $n$ olan bir polinomudur. Tersine, $m \le n$ için $\binom{X}{m}/\binom{n}{m}$ istatistiğinin ortalaması $p^m$'dir, çünkü bu, $m$ atışlık kümeler içinde yalnızca tura içerenlerin oranıdır. Demek ki $\psi(p)$'nin yansız kestiricisi ancak ve ancak $\psi$ derecesi en çok $n$ olan bir polinom ise vardır.

- $n \ge 2$ ve $p(1 - p) = p - p^2$ için en iyi yansız kestirici $\frac{X}{n} - \frac{X(X - 1)}{n(n - 1)} = \frac{X(n - X)}{n(n - 1)}$'dir. $10$ atışta $7$ turadan sonra bu $\frac{7 \cdot 3}{90} = 0.2333$'tür.
- Bir tura için ortalama bekleme süresi $\frac1p$'nin yansız kestiricisi yoktur: $p \to 0$ iken sınırsızdır, bir polinom ise sınırsız değildir.
:::

::: proposition prop:unbi-tanks (En büyük seri numarası) {lean="none: Mathlib has no complete statistics"}
$1, \ldots, N$ sayılarından tekrarsız olarak $n$ sayılık bir örneklem çekiliyor; $n$ sayıdan oluşan her kümenin olasılığı aynıdır. Burada $n$ bilinir, $N \in \{n, n + 1, \ldots\}$ ise bilinmez. $M$, örneklemdeki en büyük sayı olsun.

1. $M$ yeterli ve tamdır.
2. $( 1 + \frac1n ) M - 1$, $N$'nin en iyi yansız kestiricisidir ve varyansı $\frac{(N - n)(N + 1)}{n(n + 2)}$'dir.
:::

::: proof
En büyük elemanı $M(x)$ olan bir $x$ kümesinin olasılığı $M(x) \le N$ ise $\binom{N}{n}^{-1}$, değilse $0$'dır. Demek ki @thm:smod-factorization gereğince $M$ yeterlidir. En büyük elemanı $m$ olan $\binom{m - 1}{n - 1}$ küme vardır, bu yüzden şu geçerlidir:
$$ P_N(M = m) = \binom{m - 1}{n - 1} \Big/ \binom{N}{n} , \qquad m = n, \ldots, N . $$ {#eq:unbi-tanks}
Her $N \ge n$ için $E_N g(M) = 0$ olsun. $N = n$ için bu, $g(n) = 0$ demektir. $g(n) = \cdots = g(N - 1) = 0$ ise $E_N g(M) = 0$ eşitliğinde yalnızca $m = N$ terimi kalır ve onun olasılığı pozitiftir. Demek ki $g(N) = 0$ olur ve $M$ tamdır.

Ortalama için $m \binom{m - 1}{n - 1} = n \binom mn$ eşitliğini ve @thm:hockey-stick teoremini kullanın: $E_N M = n \binom{N + 1}{n + 1} / \binom Nn = \frac{n(N + 1)}{n + 1}$. Demek ki kestirici yansızdır ve @thm:unbi-convex-loss gereğince en iyisidir. Aynı yolla $m(m + 1) \binom{m - 1}{n - 1} = n(n + 1) \binom{m + 1}{n + 1}$ eşitliği $E_N M(M + 1) = \frac{n(N + 1)(N + 2)}{n + 2}$ verir. Buradan $\operatorname{Var}_N M = \frac{n(N + 1)(N - n)}{(n + 1)^2 (n + 2)}$ bulunur. Bunu $(1 + \frac1n)^2$ ile çarpın.
:::

$4$ sayının en büyüğü $60$ ise kestirim $60 \cdot \frac54 - 1 = 74$'tür. $N = 74$ için standart sapması $\sqrt{70 \cdot 75/24} = 14.8$'dir (@fig:unbi-tanks). İkinci Dünya Savaşı'nda seri numaralarından böyle kestirimler yapıldı [@ruggles1947].

::: figure fig:unbi-tanks {fig=p7-unbi-tanks width=0.8}
$1, \ldots, 74$ sayılarından çekilen dört sayının en büyüğünün dağılımı. $60$ değeri (kesikli çizgi) bu dağılımın ortalamasıdır ve $74$ kestirimini verir.
:::

## Koşullu ortalama almak

Herhangi bir yansız $\delta$ kestiricisi alın ve $E(\delta \mid T)$'yi hesaplayın. $n$ Poisson sayımı için $\{X_1 = 0\}$ olayının göstergesini alın. $S = s$ verildiğinde her parçacık birinci saniyeye $1 - \frac1n$ olasılıkla düşmez. Demek ki $P(X_1 = 0 \mid S) = (1 - \frac1n)^S$ olur.

::: example ex:unbi-normal-chance (Normal dağılım altında bir olasılık)
$X_1, \ldots, X_n$ bağımsız ve dağılımları $N(\theta, 1)$ olsun, $n \ge 2$. Sabit bir $c$ için $P_\theta(X_1 \le c) = \Phi(c - \theta)$ olasılığını istiyoruz. $\bar X$ ortalaması yeterli ve tamdır. $X_1 - \bar X$ farkının dağılımı $N(0, 1 - \frac1n)$'dir ve fark $\bar X$'ten bağımsızdır. Demek ki
$$ P(X_1 \le c \mid \bar X) = P ( X_1 - \bar X \le c - \bar X \mid \bar X ) = \Phi \Big( \sqrt{\tfrac{n}{n - 1}} \, (c - \bar X) \Big) $$ {#eq:unbi-normal-chance}
en iyi yansız kestiricidir. En çok olabilirlik kestirimi, bu çarpan olmadan, $\Phi(c - \bar X)$'tir.
:::

## Sıfırın bir kestiricisini çıkarmak

Tam bir istatistik olmadan da bilinen bir $U$ için $\delta + aU$'yu daha iyi yapabiliriz. @eq:unbi-parabola gereğince en iyi çarpan $a = -E(\delta U)/E \, U^2$'dir. Bu çarpan sık sık parametreye bağlı değildir. $X$ ve $Y$, $\theta$'nın bağımsız ve yansız ölçümleri, bilinen varyansları da $\sigma^2$ ve $\tau^2$ olsun. O zaman $X - Y$ sıfırı kestirir. En iyi çarpan $-\frac{\sigma^2}{\sigma^2 + \tau^2}$'dir ve
$$ X - \frac{\sigma^2}{\sigma^2 + \tau^2} (X - Y) = \frac{\tau^2 X + \sigma^2 Y}{\sigma^2 + \tau^2} $$
kestiricisinin ağırlıkları $\sigma^{-2}$ ve $\tau^{-2}$ ile orantılıdır.

## İşe yaramayan bir en iyi kestirici

::: example ex:unbi-useless (Üç sessiz saniye)
Bir saniye, dağılımı ortalaması $\lambda$ olan Poisson dağılımı olan tek bir $X$ sayımı verir. Sonraki üç saniyenin sessiz olma olasılığı $e^{-3\lambda}$'yı istiyoruz. Yansız bir $\eta(X)$ kestiricisi her $\lambda > 0$ için $\sum_x \eta(x) \frac{\lambda^x}{x!} = e^{\lambda} e^{-3\lambda} = e^{-2\lambda} = \sum_x (-2)^x \frac{\lambda^x}{x!}$ eşitliğini sağlamalıdır. @ex:unbi-integers içindeki gibi iki kuvvet serisinin katsayıları aynıdır. Demek ki
$$ \eta(X) = (-2)^X $$ {#eq:unbi-useless}
tek yansız kestiricidir, dolayısıyla en iyisidir. $0, 1, 2, 3$ sayımları için bir olasılığın kestirimi olarak $1, -2, 4, -8$ verir.
:::

::: check chk:unbi-methods
1. $10$ atışta $7$ turadan $p^2$'nin en iyi yansız kestirimini bulun. $0.49$ ile karşılaştırın.
2. $4$ sayının en büyüğü $4$'tür. @prop:unbi-tanks içindeki $N$ kestirimi nedir ve gerçek değer buysa kestiricinin varyansı nedir?
3. Toplamı $S$ olan on Poisson sayımı için $e^{-3\lambda}$'nın en iyi yansız kestiricisini bulun. İşe yarar mı?
:::
