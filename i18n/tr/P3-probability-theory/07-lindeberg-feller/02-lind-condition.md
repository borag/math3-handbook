---
title: Lindeberg koşulu
source: content/P3-probability-theory/07-lindeberg-feller/02-lind-condition.md
source_hash: "b2961197"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal bir limit tek bir terimden gelemez. Bir satırın bir terimi varyansın sabit bir payını koruyorsa, ağır dizide olduğu gibi o terimin dağılımı toplamda görünür kalır. Lindeberg koşulu daha fazlasını söyler: bütün terimlerin büyük değerleri birlikte varyansın yok olan bir payını taşır.

::: definition def:lind-lindeberg (Lindeberg koşulu)
$(X_{n,k})$ bir üçgensel dizi olsun. $\varepsilon > 0$ için Lindeberg toplamı şudur:
$$ L_n(\varepsilon) = \sum_{k=1}^{k_n} \mathbb{E}\big[ X_{n,k}^2 \, \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\} \big] . $$
Her $\varepsilon > 0$ için $n \to \infty$ iken $L_n(\varepsilon) \to 0$ ise dizinin **Lindeberg koşulu**nu (Lindeberg's condition) sağladığı söylenir.
:::

@eq:lind-sequence-array dizisi için $\lvert X_{n,k} \rvert > \varepsilon$ ifadesi $\lvert Y_k - \mu_k \rvert > \varepsilon s_n$ demektir ve $L_n(\varepsilon)$, P1'deki @eq:clt-lindeberg toplamıdır. $\sum_k \sigma_{n,k}^2 = 1$ olduğundan $L_n(\varepsilon)$ toplamı, varyansın $\varepsilon$'un üstündeki değerlerden gelen payıdır. Toplam $[0, 1]$ aralığındadır ve $\varepsilon$ büyüdükçe azalır.

::: algorithm alg:lind-lindeberg (Kesikli dağılımlar için Lindeberg toplamı)
Girdi: her biri sonlu sayıda değer alan $Y_1, \ldots, Y_n$ değişkenlerinin dağılımları. Ortalamaları $\mu_k$ ve toplam varyansı $s_n^2$ hesaplayın. Sonra $\lvert y - \mu_k \rvert > \varepsilon s_n$ olan değerler üzerinden $\mathbb{P}(Y_k = y)(y - \mu_k)^2$ terimlerini toplayın ve $s_n^2$'ye bölün.

```go file=examples/P3/clt/clt.go region=lindeberg
means := make([]float64, len(laws))
s2 := 0.0
for i, law := range laws {
    for j, x := range law.Values {
        means[i] += law.Probs[j] * x
    }
    for j, x := range law.Values {
        d := x - means[i]
        s2 += law.Probs[j] * d * d
    }
}
cut, tail := eps*math.Sqrt(s2), 0.0
for i, law := range laws {
    for j, x := range law.Values {
        if d := x - means[i]; math.Abs(d) > cut {
            tail += law.Probs[j] * d * d
        }
    }
}
return tail / s2
```
:::

Go programı @alg:lind-lindeberg algoritmasını dört diziye uygular. $a_k = 1/k$ olan işaretler beşinci durumdur; burada $s_n^2 = \sum_{k \le n} 1/k^2$ toplamı $\pi^2/6$'nın altında kalır.

| $n$ | devirler, $\varepsilon = 0.5$ | devirler, $\varepsilon = 0.2$ | $a_k = k$, $\varepsilon = 0.1$ | $a_k = 1/k$, $\varepsilon = 0.1$ | seyrek değerler, $\varepsilon = 0.1$ |
| --- | --- | --- | --- | --- | --- |
| $10$ | $0.6540$ | $0.9229$ | $0.9974$ | $0.9856$ | $1.0000$ |
| $100$ | $0.4659$ | $0.9133$ | $0.8028$ | $0.9247$ | $0.9900$ |
| $1000$ | $0$ | $0.9458$ | $0$ | $0.9196$ | $0.9970$ |
| $10\,000$ | $0$ | $0.9303$ | $0$ | $0.9191$ | $0.9990$ |

Sütunlar üç biçimde davranır.

- Devirler: ortalanmış her $I_k - 1/k$ terimi $[-1, 1]$ aralığındadır. $\varepsilon s_n \ge 1$ olunca hiçbir değer sayılmaz ve $L_n(\varepsilon) = 0$ olur. $\varepsilon = 0.5$ için $s_n \ge 2$ yeterlidir; bu, $s_n = 2.42$ olan $n = 1000$'de sağlanır. $\varepsilon = 0.2$ için $s_n \ge 5$ gerekir, yani $H_n - \sum 1/k^2 \ge 25$ ve $n$ yaklaşık $2 \cdot 10^{11}$ olur. Koşul sağlanır ama $s_n$, $\sqrt{\log n}$ gibi büyüdüğü için etkisini yavaş gösterir.
- $a_k = k$ olan işaretler: $k$. terim $\pm k / s_n$'dir ve $s_n^2 = n(n + 1)(2n + 1)/6$'dır. $n / s_n \le \varepsilon$ olunca hiçbir terim $\varepsilon$'un üstünde kalmaz. $\varepsilon = 0.1$ için bu, $n \ge 299$ iken sağlanır.
- $a_k = 1/k$ olan işaretler ve seyrek değerler: koşul bozulur. İşaretlerde $L_n(0.1)$, $\sum_{k \le 7} k^{-2} / (\pi^2/6) = 0.9191$ değerine yakınsar, çünkü ilk birkaç terim varyansın çoğunu taşır. Seyrek değerlerde $L_n(0.1)$, $1$'e yakınsar: her varyans $1$'dir, ama bu varyans olasılığı $1/k^2$ olan $\pm k$ değerlerinde toplanmıştır ve bu değerler $\varepsilon \sqrt{n}$'nin çok üstündedir.

@fig:lind-condition içindeki resim, $L_n(\varepsilon)$'u $\varepsilon$'un fonksiyonu olarak çizer.

::: figure fig:lind-condition {fig=p3-lind-condition width=1.0 panels=2}
$0 < \varepsilon \le 1$ için Lindeberg toplamı $L_n(\varepsilon)$. (a) $n = 10^2$, $10^4$ ve $10^6$ için devir dizisi: $L_n$'in $0$'a düştüğü basamak (yaklaşık) $\varepsilon = 1/s_n$ noktasındadır ve yavaşça sola kayar. (b) $n = 10^2$ ve $10^4$ için seyrek değerler; burada $L_n(\varepsilon) = 1 - \lfloor \varepsilon \sqrt{n} \rfloor / n$ toplamı $1$'e yakın kalır.
:::

Kontrolü daha kolay olan iki koşul daha vardır ve bunlar Lindeberg koşulunu gerektirir.

::: definition def:lind-lyapunov (Lyapunov koşulu)
Bir üçgensel dizi için bir $\delta > 0$ ile aşağıdaki yakınsama geçerliyse dizinin **Lyapunov koşulu**nu (Lyapunov's condition) sağladığı söylenir:
$$ \sum_{k=1}^{k_n} \mathbb{E} \lvert X_{n,k} \rvert^{2 + \delta} \to 0 . $$
:::

::: proposition prop:lind-lyapunov-implies (Koşulların sonuçları)
$(X_{n,k})$ bir üçgensel dizi olsun.

1. Lyapunov koşulu Lindeberg koşulunu gerektirir.
2. Lindeberg koşulu Feller koşulunu, yani $\max_k \sigma_{n,k}^2 \to 0$ koşulunu gerektirir.
3. $Y_1, Y_2, \ldots$ aynı dağılıma sahipse ve bu dağılımın varyansı sonlu ve pozitifse @eq:lind-sequence-array dizisi Lindeberg koşulunu sağlar.
4. Bütün $k$ için $\lvert X_{n,k} \rvert \le c_n$ ve $c_n \to 0$ ise dizi Lindeberg koşulunu sağlar.
:::

::: proof
1. $\lvert X_{n,k} \rvert > \varepsilon$ olayında $X_{n,k}^2 \le \lvert X_{n,k} \rvert^{2+\delta} / \varepsilon^\delta$ olur. Böylece $L_n(\varepsilon) \le \varepsilon^{-\delta} \sum_k \mathbb{E} \lvert X_{n,k} \rvert^{2 + \delta} \to 0$.

2. Her $k$ ve her $\varepsilon > 0$ için $\sigma_{n,k}^2$'yi $\lvert X_{n,k} \rvert \le \varepsilon$ olayı ve onun tümleyeni üzerinde ayıralım:
$$ \sigma_{n,k}^2 \le \varepsilon^2 + \mathbb{E}\big[ X_{n,k}^2 \, \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\} \big] \le \varepsilon^2 + L_n(\varepsilon) . $$
Böylece her $\varepsilon > 0$ için $\limsup_n \max_k \sigma_{n,k}^2 \le \varepsilon^2$ olur.

3. $\mu$ ve $v > 0$ ortalama ile varyans olsun. O zaman $s_n^2 = nv$ olur ve şu eşitlik geçerlidir:
$$ L_n(\varepsilon) = \frac{n}{nv} \mathbb{E}\big[ (Y_1 - \mu)^2 \, \mathbf{1}\{\lvert Y_1 - \mu \rvert > \varepsilon \sqrt{nv}\} \big] . $$
İçerideki değişken noktasal olarak $0$'a yakınsar ve integrallenebilir olan $(Y_1 - \mu)^2$ ile sınırlıdır. Baskın yakınsaklık teoremi gereğince $L_n(\varepsilon) \to 0$.

4. $c_n \le \varepsilon$ olunca $L_n(\varepsilon)$'un her terimi $0$ olur.
:::

Önermenin 4. maddesi, $c_n = 1/s_n$ alınarak devirleri ve rekorları kapsar. 2. madde ağır dizide koşulun neden bozulduğunu gösterir: en büyük varyansı $\frac34$'tür. Seyrek değerler Feller koşulunu sağlar, çünkü her pay $1/n$'dir; yine de Lindeberg koşulunu sağlamaz. $\delta = 1$ ile Lyapunov koşulu en çok kullanılandır: $\sum_k \mathbb{E} \lvert X_{n,k} \rvert^3 \to 0$ olmasını ister ve aynı toplam @sec:lind-berry-esseen kısmındaki Berry-Esseen sınırında görünür.

::: example ex:lind-lyapunov-signs (Ağırlıklı işaretler için Lyapunov koşulu)
$a_k = k$ olan işaretler için $\mathbb{E}\lvert X_{n,k} \rvert^3 = k^3 / s_n^3$'tür. $\sum_{k \le n} k^3 = n^2 (n + 1)^2 / 4$ ve $s_n^2 \ge n^3/3$ ile
$$ \sum_{k=1}^{n} \mathbb{E} \lvert X_{n,k} \rvert^3 \le \frac{n^2 (n + 1)^2 / 4}{(n^3/3)^{3/2}} = \frac{3^{3/2}}{4} \cdot \frac{(n + 1)^2}{n^{5/2}} \to 0 . $$
$n = 100$ için toplam $0.1296$'dır ve sınır $0.1325$'tir.
:::

::: check chk:lind-condition
1. Tek terimli bir satır için, yani $X_{n,1} = Z$ standart normal iken $L_n(\varepsilon)$'u hesaplayın. Dizi Lindeberg koşulunu sağlıyor mu? $S_n$ normal dağılıma yakınsıyor mu?
2. Devirler için $s_n \ge 2$ iken $L_n(0.5) = 0$ olduğunu gösterin ve kısa bir programla bu koşulu sağlayan en küçük $n$'yi bulun.
3. $\delta = 2$ ile Lyapunov koşulunun devir dizisi için sağlandığını gösterin.
:::
