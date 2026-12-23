---
title: İki faktör
source: content/P2-statistics/11-analysis-of-variance/05-anova-two-way.md
source_hash: "da02a62b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minh, on iki parselde iki sulama planını ve üç çeltik çeşidini deniyor. Plan ve çeşitten oluşan altı çiftin her birine iki parsel düşüyor. Üç yanıt istiyor: plan önemli mi, çeşit önemli mi ve en iyi çeşit plana bağlı mı?

## Model

::: definition def:anova-two-way-model (İki yönlü model)
$A$ faktörünün $a$ düzeyi, $B$ faktörünün $b$ düzeyi vardır. $(i, j)$ hücresinde $n$ birim bulunur ve yanıtlar şöyledir:
$$ Y_{ijl} = \mu + \alpha_i + \beta_j + \gamma_{ij} + \varepsilon_{ijl} , \qquad l = 1, \ldots, n , $$
Burada $\varepsilon_{ijl}$ bağımsız ve $\mathcal{N}(0, \sigma^2)$ dağılımlıdır, ayrıca $\sum_i \alpha_i = \sum_j \beta_j = 0$, her $j$ için $\sum_i \gamma_{ij} = 0$, her $i$ için $\sum_j \gamma_{ij} = 0$ olur. Bu modelin analizine **iki yönlü varyans analizi** (two-way analysis of variance) denir. Her hücrede aynı sayıda birim bulunan tasarıma **dengeli tasarım** (balanced design) denir.
:::

::: lean def:anova-two-way-model
:::

$\alpha_i$ ve $\beta_j$ ana etkilerdir. Hücre ortalaması $\mu_{ij} = \mu + \alpha_i + \beta_j + \gamma_{ij}$ olur.

::: definition def:anova-interaction (Etkileşim)
$\gamma_{ij} = \mu_{ij} - \overline{\mu}_{i\cdot} - \overline{\mu}_{\cdot j} + \overline{\mu}_{\cdot\cdot}$ sayısına $(i, j)$ hücresinin **etkileşim etkisi** (interaction) denir. Burada nokta, o indis üzerinden alınan ortalamayı gösterir. En az bir $\gamma_{ij} \ne 0$ ise faktörler etkileşir.
:::

::: lean def:anova-interaction
:::

Etkileşim yoksa çeşit değişikliğinin etkisi her planda aynıdır ve hücre ortalamalarının $j$'ye göre çizgileri paraleldir (@fig:anova-interaction).

::: figure fig:anova-interaction {fig=p2-anova-interaction width=1}
İki faktörlü bir tasarımın hücre ortalamalarının $B$ düzeyine göre çizimi. $A$'nın her düzeyi için bir çizgi vardır. Solda etkileşim yoktur, çizgiler paraleldir. Sağda etkileşim vardır, çizgiler arasındaki açıklık $B$ ile değişir.
:::

## Ayrışım

Hücre ortalaması için $\overline{Y}_{ij\cdot}$, satır ve sütun ortalamaları için $\overline{Y}_{i\cdot\cdot}$ ve $\overline{Y}_{\cdot j\cdot}$, genel ortalama için $\overline{Y}$ yazın. Şunları tanımlayın:
$$ \operatorname{SSA} = bn\sum_i (\overline{Y}_{i\cdot\cdot} - \overline{Y})^2 , \qquad \operatorname{SSB} = an\sum_j (\overline{Y}_{\cdot j\cdot} - \overline{Y})^2 , $$
$$ \operatorname{SSAB} = n\sum_{i,j} (\overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y})^2 , \qquad \operatorname{SSE} = \sum_{i,j,l} (Y_{ijl} - \overline{Y}_{ij\cdot})^2 . $$

::: theorem thm:anova-two-way-decomposition (İki yönlü ayrışım)
Dengeli bir tasarımda $\operatorname{SST} = \operatorname{SSA} + \operatorname{SSB} + \operatorname{SSAB} + \operatorname{SSE}$ olur. Bütün $\alpha_i$ sıfırsa $\frac{\operatorname{SSA}/(a - 1)}{\operatorname{SSE}/(ab(n - 1))} \sim F(a - 1, ab(n - 1))$ olur. Aynısı $B$ için $b - 1$ ile, etkileşim için $(a - 1)(b - 1)$ serbestlik derecesiyle geçerlidir.
:::

::: proof
$Y_{ijl} - \overline{Y} = r_i + c_j + g_{ij} + e_{ijl}$ yazın. Burada $r_i = \overline{Y}_{i\cdot\cdot} - \overline{Y}$, $c_j = \overline{Y}_{\cdot j\cdot} - \overline{Y}$, $g_{ij} = \overline{Y}_{ij\cdot} - \overline{Y}_{i\cdot\cdot} - \overline{Y}_{\cdot j\cdot} + \overline{Y}$ ve $e_{ijl} = Y_{ijl} - \overline{Y}_{ij\cdot}$ olur. $\mathbb{R}^{abn}$ içindeki vektörler olarak bu dört parça ortogonaldir. Örneğin $\sum_{i,j,l} r_ic_j = n(\sum_i r_i)(\sum_j c_j) = 0$ olur, çünkü tasarım dengelidir ve $\sum_i r_i = 0$'dır. Ayrıca $\sum_{i,j,l} r_ig_{ij} = n\sum_i r_i\sum_j g_{ij} = 0$ olur, çünkü $g$'nin her satırının toplamı 0'dır. $e$ parçasının her hücredeki toplamı 0'dır, diğer üçü ise hücreler üzerinde sabittir. Uzunlukların kareleri dört kareler toplamıdır ve Pisagor teoremi toplamı verir.

Dört parça, $\mathbf{Y}$'nin dört ortogonal alt uzaya izdüşümleridir. Boyutları, toplam koşulları altında serbest kalan değerlerin sayısıdır: $a - 1$, $b - 1$, $(a - 1)(b - 1)$ ve $ab(n - 1)$. Bütün $\alpha_i = 0$ ise ortalama vektörünün satır uzayına izdüşümü sıfırdır. O zaman @thm:sdist-projection-chi-squared, $\frac{\mathbf{Y} - \mathbb{E}\mathbf{Y}}{\sigma}$ için uygulanınca $\frac{\operatorname{SSA}}{\sigma^2}$ ve $\frac{\operatorname{SSE}}{\sigma^2}$ değerlerini bağımsız $\chi^2(a - 1)$ ve $\chi^2(ab(n - 1))$ yapar. Oran, @def:sdist-f içindeki dağılıma sahiptir. $B$ ve etkileşim durumları aynıdır.
:::

::: lean thm:anova-two-way-decomposition
:::

::: algorithm alg:anova-two-way (İki yönlü tablo)
1. Hücre, satır, sütun ve genel ortalamaları hesaplayın.
2. $\operatorname{SSA}$, $\operatorname{SSB}$, $\operatorname{SSAB}$ ve $\operatorname{SSE}$ değerlerini yukarıdaki gibi, kontrol olarak da $\operatorname{SST}$ değerini hesaplayın.
3. Her birini kendi serbestlik derecesine bölerek kareler ortalamalarını bulun.
4. $A$, $B$ ve $AB$ kareler ortalamalarını $\operatorname{MSE}$'ye bölün ve $F$ dağılımının üst kuyruğunu bulun.
:::

```go file=examples/P2/anova/anova.go region=twoway
var ssa, ssb, ssab, sse, sst float64
for i := range y {
    ssa += float64(b*n) * (row[i] - grand) * (row[i] - grand)
    for j := range y[i] {
        g := cell[i][j] - row[i] - col[j] + grand
        ssab += float64(n) * g * g
        for _, v := range y[i][j] {
            sse += (v - cell[i][j]) * (v - cell[i][j])
            sst += (v - grand) * (v - grand)
        }
    }
}
for j := range col {
    ssb += float64(a*n) * (col[j] - grand) * (col[j] - grand)
}
```

::: example ex:anova-minh (Sulama ve çeşit)
Minh'in hektar başına ton cinsinden verimleri, 1, 2, 3 numaralı çeşitler için plan 1'de $(6, 8)$, $(9, 11)$, $(7, 9)$, plan 2'de $(10, 12)$, $(14, 12)$, $(15, 17)$'dir. Hücre ortalamaları $7, 10, 8$ ve $11, 13, 16$'dır. Plan ortalamaları 8.33 ve 13.33, çeşit ortalamaları 9, 11.5 ve 12'dir ve $\overline{Y} = 10.83$ olur.

| kaynak | SS | sd | MS | F | p |
|---|---|---|---|---|---|
| plan | 75 | 1 | 75 | 37.5 | 0.0009 |
| çeşit | 20.67 | 2 | 10.33 | 5.17 | 0.050 |
| etkileşim | 14 | 2 | 7 | 3.5 | 0.098 |
| hata | 12 | 6 | 2 | | |
| toplam | 121.67 | 11 | | | |

Plan 2, 5 ton daha iyidir. Etkileşim kestirimleri $\pm 0.5$, $\pm 1$ ve $\mp 1.5$'tir: çeşit 3, plan 1'de en kötü, plan 2'de en iyidir. Hücre başına iki parselle etkileşimin $F$ testinin gücü düşüktür ve $p = 0.098$ çizgilerin paralel olduğunu göstermez.
:::

@fig:anova-two-way-table daha büyük bir tabloyu gösteriyor. Orada etkileşim, her hücre ortalamasının satır ve sütunun açıklayamadığı kısmıdır.

::: figure fig:anova-two-way-table {fig=p2-anova-two-way-table width=0.8}
Hücre ortalamalarından oluşan $3 \times 4$ bir tablo; genel ortalama, satır etkileri, sütun etkileri ve etkileşimlere ayrılmıştır. Her hücre ortalaması, kendi yerindeki dört parçanın toplamıdır. Etkileşimlerin her satırdaki ve her sütundaki toplamı 0'dır.
:::

Etkileşim varsa bir ana etki, öbür faktörün düzeyleri üzerinden alınmış bir ortalamadır ve zıt etkileri gizleyebilir. O zaman hücre ortalamalarını ya da bir faktörün düzeylerini öbür faktörün her düzeyinde karşılaştırın.

::: example ex:anova-minh-simple (Planlar, çeşit çeşit)
Minh için iki planı her çeşit içinde karşılaştırın. İki hücre ortalamasının farkının standart hatası 6 serbestlik derecesinde $\sqrt{2\operatorname{MSE}/n} = \sqrt{2 \cdot 2/2} = 1.41$'dir ve $t_{6,0.025} = 2.447$'dir. Plan 2 eksi plan 1 farkları 4, 3 ve 8 tondur; $t = 2.83$, $2.12$ ve $5.66$ olur. Plan 2, çeşit 3 için çok daha iyidir. Çeşit 2 için veriler $\%5$ düzeyinde bir fark göstermez. 5 tonluk ana etki 4, 3 ve 8'in ortalamasıdır ve aralarındaki yayılımı gizler. Böyle üç testi aynı anda yapmak, @sec:anova-contrasts içindeki bir düzeltmeyi gerektirir.
:::

::: pitfall pit:anova-unbalanced (Dengesiz tasarımlar)
İspat eşit hücre büyüklükleri ister. Büyüklükler eşit değilse $r$ ve $c$ parçaları ortogonal olmaz ve $\operatorname{SSA}$, $B$'nin önce uydurulup uydurulmadığına bağlı olur. Yazılımlar o zaman toplamı $\operatorname{SST}$'yi vermeyen ardışık ya da düzeltilmiş kareler toplamları yazdırır. @sec:anova-regression içindeki iç içe modellerin karşılaştırmasını kullanın.
:::

## Daha çok faktör

Aynı plan, dengeli bir tasarımda üç ya da daha çok faktör için de işler. $A$, $B$ ve $C$ faktörlerini $a$, $b$ ve $c$ düzeyinde alın ve hücre başına $n$ birim olsun. Toplam kareler toplamı yedi parçaya ve hataya ayrılır: üç ana etki, iki faktörlü üç etkileşim ve üç faktörün tek etkileşimi. Her parçanın serbestlik derecesi, faktörlerinin $(\text{düzey sayısı} - 1)$ değerlerinin çarpımıdır; örneğin $ABC$ için $(a - 1)(b - 1)(c - 1)$. Her parça, @thm:anova-two-way-decomposition içindeki gibi kendi alt uzayına bir izdüşümün uzunluğunun karesidir ve her $F$, kareler ortalamasını $\operatorname{MSE}$'ye böler. Örneğin $n = 2$ ile iki düzeyli üç faktör 16 birim verir: her biri bir serbestlik derecesindeki yedi parça ve hata için 8. Üç ya da daha çok faktörün etkileşimlerini açıklamak çoğu zaman zordur ve büyük bir etkileşim, hücre ortalamalarına bakmak gerektiğini düşündürür.

::: check chk:anova-two-way
1. $3 \times 4$ bir tasarımda hücre başına $n = 2$ birim vardır. Dört kareler toplamının serbestlik derecelerini verin.
2. $2 \times 2$ bir tablonun hücre ortalamaları $\mu_{11} = 5$, $\mu_{12} = 7$, $\mu_{21} = 6$, $\mu_{22} = 8$ olsun. $\gamma_{11}$ değerini bulun.
3. $n = 1$ olduğunda etkileşim neden test edilemez?
:::
