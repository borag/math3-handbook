---
title: Hesaplama
source: content/P7-mathematical-statistics/12-convolution-theorem/09-cvlm-computing.md
source_hash: "d7dfab60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kestirici etkin midir? Bir simülasyon kanıt sağlar, ama ispat vermez.

@eq:cvlm-hodges-risk kesin riski tek satırlık bir koddur. Kısım 12.1 ve 12.8'deki en büyük değerleri $\mu$ üzerinde bir arama verdi.

```go file=examples/P7/efficiency/efficiency.go region=risk
// CutRisk is the mean of (Z - mu)^2, where Y has the law N(mu, 1),
// Z = Y if |Y| >= c, and Z = 0 if not.
func CutRisk(mu, c float64) float64 {
    zero := Phi(c-mu) - Phi(-c-mu) // the chance of Z = 0
    return 1 + (mu*mu-1)*zero + (c-mu)*Dens(c-mu) + (c+mu)*Dens(c+mu)
}
```

## Skorla bir kontrol

@eq:cvlm-split gereğince düzenli bir kestiricinin biçimi, $\Delta_n$'den bağımsız bir $R$ ile, $S_n \approx \dot\psi I^{-1} \Delta_n + R$'dir. Demek ki $\Delta$ ve $R$ o formüldeki gibi olmak üzere, $L$'nin ikinci momentleri sonlu ve $m = 1$ ise şunlar sağlanır:
$$ E \, S \Delta^{\mathsf T} = \dot\psi , \qquad E \, (S - \dot\psi I^{-1} \Delta)^2 = E R^2 , $$ {#eq:cvlm-check}
Birinci sayı düzenliliği, ikincisi etkinliği sınar. İkisi de yalnızca tek bir parametrede örneklemler gerektirir.

::: algorithm alg:cvlm-efficiency (Bir kestiricinin skorla kontrolü)
Girdi: gerçek değerli bir $T$ kestiricisi, kendisinden çekiliş yapabildiğimiz bir $P_{\theta_0}$ dağılımı, $s$ skoru, $I$ bilgisi, $\psi(\theta_0)$ ve $\dot\psi$ sayıları, $n$ örneklem büyüklüğü ve örneklemlerin sayısı $N$. Çıktı: @eq:cvlm-check içindeki iki ortalamanın standart hatalarıyla birlikte kestirimleri.

1. $j = 1, \ldots, N$ için $P_{\theta_0}$'dan $x_1, \ldots, x_n$'yi çekin. $S_j = \sqrt n \, (T - \psi(\theta_0))$, $\Delta_j = n^{-1/2} \sum_i s(x_i)$ ve $R_j = S_j - \dot\psi I^{-1} \Delta_j$'yi hesaplayın.
2. $S_j \Delta_j^{\mathsf T}$'lerin ve $R_j^2$'lerin ortalamalarını döndürün. Her biri için $N$ örneklem üzerindeki standart sapmasının $\sqrt N$'ye bölümünü de döndürün.
3. Birinci ortalama, hatası cinsinden, $\dot\psi$'den uzaksa $T$ büyük olasılıkla düzenli değildir. $\dot\psi$'ye yakınsa ve ikinci ortalama $\Sigma$'ya göre küçükse kestirici $\theta_0$'da etkin görünür.
:::

```go file=examples/P7/efficiency/efficiency.go region=check
for range reps {
    for i := range x {
        x[i] = draw(rng)
    }
    s := root * rule(x)      // the scaled error
    delta := score(x) / root // the scaled sum of the scores
    r := s - delta/info      // what the score does not explain
    slope += s * delta
    slope2 += s * delta * s * delta
    rest += r * r
    rest2 += r * r * r * r
}
```

Bunu, bir konum ailesinin $\theta_0 = 0$ merkezi için, $n = 100$, $N = 20\,000$ ve sabit bir tohumla çalıştırdık. Lojistik dağılımın skoru $\tanh \frac x2$, bilgisi $\frac13$'tür, dolayısıyla sınır $3$'tür.

| dağılım ve kestirici | $S \Delta$'nın ortalaması | $R^2$'nin ortalaması | $R^2$'nin limiti |
| --- | --- | --- | --- |
| lojistik, ortalama | $0.998 \pm 0.010$ | $0.287 \pm 0.003$ | $\frac{\pi^2}{3} - 3 = 0.290$ |
| lojistik, ortanca | $0.999 \pm 0.011$ | $0.949 \pm 0.010$ | $4 - 3 = 1$ |
| lojistik, ortancadan bir adım | $1.002 \pm 0.010$ | $0.0079 \pm 0.0002$ | $0$ |
| normal, Hodges kestiricisi | $0.015 \pm 0.003$ | $1.006 \pm 0.010$ | $1$ |

İlk üç kural düzenlidir ve yalnızca tek adımlı kestiricinin neredeyse hiç gürültüsü yoktur. Hodges kestiricisi için birinci ortalama $1$'e değil, $0$'a yakındır. İki ortalamasının kesin değerleri $0.019$ ve $0.981$'dir.

Kontrolün gösteremedikleri şunlardır:

- Tek bir $\theta_0$ ve tek bir $n$ içindir. Ortanca için $N = 400\,000$ ile bir çalıştırma $E R^2$ için $0.963 \pm 0.002$ verir; bu, limitinin yaklaşık $\%4$ altındadır.
- Seyrek büyük hatalar ikinci momentleri değiştirebilir, ama limit dağılımını değiştirmez.
- $S \Delta$'nın $\dot\psi$'ye yakın bir ortalaması düzenliliği ispatlamaz.

::: check chk:cvlm-computing
1. Normal bir ortalamanın bir kestiricisi için $S \Delta$'nın ortalaması, $0.01$ hatayla, $0.50$'dir. Bir kestirici tahmin edin.
2. $N$ dört katına çıkarsa kestirimlerin hatası nasıl değişir?
3. Düzenli kestiriciler için $E S^2 = \Sigma + E R^2$'dir. Kontrol için $E S^2$ neden yeterli değildir?
:::
