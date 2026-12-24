---
title: Kareler toplamları ve F testi
source: content/P2-statistics/11-analysis-of-variance/02-anova-sums-of-squares.md
source_hash: "84913801"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yanıtın genel ortalamadan sapmasının iki parçası vardır: grup ortalamasının genel ortalamadan sapması ve yanıtın kendi grup ortalamasından sapması. @fig:anova-opening bu iki parçayı bir parsel için gösteriyor. Bütün birimler üzerinde kare alıp toplamak üç kareler toplamı verir ve ikisinin toplamı üçüncüyü verir.

## Ayrışım

::: definition def:anova-sums-of-squares (Kareler toplamları)
Tek yönlü bir düzenin verileri için toplam, gruplar arası ve gruplar içi kareler toplamları şunlardır:
$$ \operatorname{SST} = \sum_{i,j} (Y_{ij} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSB} = \sum_i n_i (\overline{Y}_{i\cdot} - \overline{Y}_{\cdot\cdot})^2 , \qquad \operatorname{SSW} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot})^2 . $$
:::

::: lean def:anova-sums-of-squares
:::

$\operatorname{SSB}$ değerine **gruplar arası kareler toplamı** (between-group sum of squares) denir: grup ortalamaları birbirinden uzak olduğunda büyür. $\operatorname{SSW}$ değerine **gruplar içi kareler toplamı** (within-group sum of squares) denir: grupların içindeki dağılımı ölçer ve $\frac{\operatorname{SSW}}{N - k}$, $k$ örneklem varyansını $n_i - 1$ ağırlıklarıyla birleştirir.

::: theorem thm:anova-decomposition (Kareler toplamlarının ayrışımı)
Herhangi $y_{ij}$ sayıları için $\operatorname{SST} = \operatorname{SSB} + \operatorname{SSW}$.
:::

::: proof
$y_{ij} - \overline{y}_{\cdot\cdot} = (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) + (y_{ij} - \overline{y}_{i\cdot})$ yazın ve karesini alın:
$$ \operatorname{SST} = \sum_{i,j}(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2 + \sum_{i,j}(y_{ij} - \overline{y}_{i\cdot})^2 + 2\sum_i (\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}) \sum_j (y_{ij} - \overline{y}_{i\cdot}) . $$
Terimi $j$'ye bağlı olmadığı için birinci toplam $\operatorname{SSB}$'dir. İkincisi $\operatorname{SSW}$'dir. Son terimde iç toplam her $i$ için $n_i\overline{y}_{i\cdot} - n_i\overline{y}_{i\cdot} = 0$ olur.
:::

::: lean thm:anova-decomposition
:::

@fig:anova-decomposition, Canan'ın yirmi parselinin her biri için ayrışımı gösteriyor. Alt parçaların kareleri toplamı $\operatorname{SSB} = 85$, üst parçaların kareleri toplamı $\operatorname{SSW} = 48$ eder.

::: figure fig:anova-decomposition {fig=p2-anova-decomposition width=1}
Canan'ın yirmi parselinin her birinin $y_{ij} - \overline{y}_{\cdot\cdot}$ sapması, genel ortalamadan başlayan bir çubuk olarak çizilmiştir. Çubuk, gruplar arasındaki $\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot}$ parçasına (0'dan noktaya kadar) ve grup içindeki $y_{ij} - \overline{y}_{i\cdot}$ parçasına (noktadan çubuğun ucuna kadar) ayrılır. Birinci parça, bir grubun beş parseli için aynıdır.
:::

Bu özdeşliğin geometrik bir anlamı vardır. $N$ yanıtı $\mathbb{R}^N$ içinde bir $\mathbf{y}$ vektörüne koyun. $\mathbf{m}$, her $\overline{y}_{i\cdot}$ grup ortalamasını $i$ grubunun yerlerinde tekrarlayan vektör olsun, $\overline{y}_{\cdot\cdot}\mathbf{1}$ de genel ortalamanın vektörü olsun. O zaman $\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1} = (\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}) + (\mathbf{y} - \mathbf{m})$ olur, iki parça ortogonaldir ve teorem Pisagor teoremidir (@fig:anova-geometry).

::: figure fig:anova-geometry {fig=p2-anova-geometry width=0.7}
Merkezlenmiş $\mathbf{y} - \overline{y}_{\cdot\cdot}\mathbf{1}$ veri vektörü, onun bir düzlem olarak çizilen işlem uzayı üzerindeki $\mathbf{m} - \overline{y}_{\cdot\cdot}\mathbf{1}$ izdüşümü ve dik açıyla duran $\mathbf{y} - \mathbf{m}$ artığı. Uzunlukların kareleri $\operatorname{SST}$, $\operatorname{SSB}$ ve $\operatorname{SSW}$'dir.
:::

## ANOVA tablosu ve F testi

::: definition def:anova-mean-square (Kareler ortalamaları ve F istatistiği)
$\operatorname{MSB} = \frac{\operatorname{SSB}}{k - 1}$ niceliğine gruplar arası **kareler ortalaması** (mean square), $\operatorname{MSW} = \frac{\operatorname{SSW}}{N - k}$ niceliğine de gruplar içi kareler ortalaması denir. $F = \frac{\operatorname{MSB}}{\operatorname{MSW}}$ oranına $F$ istatistiği denir.
:::

::: lean def:anova-mean-square
:::

Her kareler ortalaması, bir kareler toplamının kendi serbestlik derecesine bölünmesidir. $k$ grup ortalaması vardır ve bunlar genel ortalamaya tek bir doğrusal bağıntıyla bağlıdır, bu yüzden $\operatorname{SSB}$'nin $k - 1$ serbestlik derecesi vardır. Her gruptaki $n_i$ sapmanın toplamı 0'dır, bu yüzden $\operatorname{SSW}$'nin $\sum_i (n_i - 1) = N - k$ serbestlik derecesi vardır. Serbestlik dereceleri de toplamlar gibi birbirine eklenir: $(k - 1) + (N - k) = N - 1$. Her değişim kaynağı için kareler toplamını, serbestlik derecesini, kareler ortalamasını ve $F$ istatistiğini listeleyen tabloya **ANOVA tablosu** (ANOVA table) denir.

::: theorem thm:anova-f-null (F istatistiğinin dağılımı)
@def:anova-one-way-model modelini varsayın ve $1 < k < N$ olsun. O zaman şunlar doğrudur:

1. $\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$ ve $\operatorname{SSW}$, $\overline{Y}_{1\cdot}, \ldots, \overline{Y}_{k\cdot}$ grup ortalamalarından bağımsızdır;
2. $H_0$ altında $\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$ ve $F \sim F(k - 1, N - k)$ olur.
:::

::: proof
$\mathbf{Y}$ yanıtların vektörü, $\boldsymbol{\mu}$ onun ortalaması ve $\mathbf{Z} = \frac{1}{\sigma}(\mathbf{Y} - \boldsymbol{\mu})$, $\mathbb{R}^N$ içinde standart bir normal vektör olsun. $V_T$, $k$ grubun gösterge vektörlerinin gerdiği, boyutu $k$ olan işlem uzayı olsun. $V_0$, $V_T$ içinde yer alan $\mathbf{1}$ doğrusu olsun. $P_T$ ve $P_0$, $V_T$ ve $V_0$ üzerine izdüşüm matrisleri olsun.

$\mathbf{y}$'nin $V_T$ üzerine izdüşümü grup ortalamalarının $\mathbf{m}$ vektörüdür, çünkü $\mathbf{y} - \mathbf{m}$ her göstergeye ortogonaldir: elemanlarının her grup içindeki toplamı 0'dır. Aynı biçimde $P_0\mathbf{y} = \overline{y}_{\cdot\cdot}\mathbf{1}$ olur. Böylece $\operatorname{SSW} = \lVert (I - P_T)\mathbf{Y} \rVert^2$ ve $\operatorname{SSB} = \lVert (P_T - P_0)\mathbf{Y} \rVert^2$ olur. $P_T - P_0$ matrisi, boyutu $k - 1$ olan $L = V_T \cap V_0^\perp$ üzerine izdüşümdür.

1. $\boldsymbol{\mu}$ ortalaması $V_T$ içinde yer alır, bu yüzden $(I - P_T)\mathbf{Y} = \sigma(I - P_T)\mathbf{Z}$ olur. $P = P_T$ ile @thm:sdist-projection-chi-squared gereğince $\frac{\operatorname{SSW}}{\sigma^2} = \lVert (I - P_T)\mathbf{Z} \rVert^2 \sim \chi^2(N - k)$ olur ve bu, $P_T\mathbf{Z}$'den bağımsızdır. Grup ortalamaları, $P_T\mathbf{Y} = \boldsymbol{\mu} + \sigma P_T\mathbf{Z}$ vektörünün elemanlarıdır.
2. $H_0$ altında $\boldsymbol{\mu} = \mu\mathbf{1}$ vektörü $V_0$ içinde yer alır, bu yüzden $(P_T - P_0)\mathbf{Y} = \sigma(P_T - P_0)\mathbf{Z}$ olur. Aynı teorem, $L$ üzerine izdüşümle birlikte $\frac{\operatorname{SSB}}{\sigma^2} \sim \chi^2(k - 1)$ verir. Bu, grup ortalamalarının bir fonksiyonudur, bu yüzden madde 1 gereğince $\operatorname{SSW}$'den bağımsızdır. O zaman $F = \frac{(\operatorname{SSB}/\sigma^2)/(k - 1)}{(\operatorname{SSW}/\sigma^2)/(N - k)}$, @def:sdist-f içindeki orandır ve $\sigma$ sadeleşir.
:::

::: lean thm:anova-f-null
:::

$F > F_{k-1,N-k,\alpha}$ olduğunda $H_0$'ı $\alpha$ düzeyinde reddeden teste **F testi** (F test) denir. Bu testin p-değeri, $F' \sim F(k - 1, N - k)$ için $\mathbb{P}(F' \ge F)$'dir. Test tek yönlüdür: ortalamalar arasındaki farklar $\operatorname{SSB}$'yi büyütür, onu küçülten bir şey yoktur. @fig:anova-f-null, $F$'nin simüle edilmiş değerlerini yoğunlukla karşılaştırıyor.

::: figure fig:anova-f-null {fig=p2-anova-f-null width=0.8}
Ortalamaları eşit olan, her biri 5 normal değerden oluşan dört grup için, sabit bir tohumla simüle edilmiş 20 000 $F$ değerinin histogramı ve $F(3, 16)$ yoğunluğu. $F_{3,16,0.05} = 3.239$ değerinin ötesindeki gölgeli kuyruk, simüle edilen değerlerin $\%5.0$'ını içerir.
:::

::: example ex:anova-lan-table (Canan'ın ANOVA tablosu)
Canan'ın verileri için $\operatorname{SSB} = 5\big((-2.5)^2 + 1.5^2 + (-1.5)^2 + 2.5^2\big) = 85$ olur. Dört grubun sapma kareleri toplamları 10, 10, 10 ve 18'dir, bu yüzden $\operatorname{SSW} = 48$ ve $\operatorname{SST} = 133$ olur.

| Kaynak | SS | sd | MS | $F$ |
| --- | --- | --- | --- | --- |
| Gruplar arası | 85 | 3 | 28.33 | 9.44 |
| Gruplar içi | 48 | 16 | 3.00 | |
| Toplam | 133 | 19 | | |

$F = 9.44$ değeri $F_{3,16,0.05} = 3.239$ değerinin çok üzerindedir ve p-değeri 0.0008'dir. Gübreler birbirinden farklıdır. $\sigma$ kestirimi $s = \sqrt{\operatorname{MSW}} = 1.73$ kg'dır.
:::

Tablo, kısa bir algoritmanın çıktısıdır. Verinin üzerinden iki kez geçmek, ortalama yayılıma göre büyük olduğunda basamak kaybettiren $\operatorname{SST} = \sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$ formülünden daha güvenlidir.

::: example ex:anova-cancellation (Kaybolan basamaklar)
Canan'ın yirmi değerinin her birine, sanki bir sayaç onları büyük bir başlangıçtan kaydetmiş gibi, $10^8$ ekleyin. Sapmalar değişmez, bu yüzden $\operatorname{SST} = 133$ olur. Çift duyarlıkta, değerler sırayla toplandığında $\sum y_{ij}^2 - N\overline{y}_{\cdot\cdot}^2$ formülü 128 verir. Karelerin toplamı $2 \cdot 10^{17}$ civarındadır ve orada iki çift duyarlıklı sayı arasındaki aralık 32'dir. $10^8$ yerine $10^9$ alınırsa formül 0 verir. İki geçişli yöntem her iki durumda da 133 verir, çünkü küçük olan sapmaların karesini alır.
:::

::: algorithm alg:anova-one-way (Tek yönlü varyans analizi)
Girdi: $i = 1, \ldots, k$ için $y_{i1}, \ldots, y_{in_i}$ grupları ve bir $\alpha$ düzeyi.

1. $N$'yi, $\overline{y}_{i\cdot}$ grup ortalamalarını ve $\overline{y}_{\cdot\cdot}$ genel ortalamasını hesaplayın.
2. İkinci bir geçişte $n_i(\overline{y}_{i\cdot} - \overline{y}_{\cdot\cdot})^2$ değerini $\operatorname{SSB}$'ye, her $(y_{ij} - \overline{y}_{i\cdot})^2$ değerini $\operatorname{SSW}$'ye ekleyin.
3. $\operatorname{MSB}$, $\operatorname{MSW}$ ve $F$'yi hesaplayın.
4. Tabloyu ve $\mathbb{P}(F' \ge F)$ p-değerini döndürün; $F$'nin dağılım fonksiyonunu @alg:sdist-incomplete-beta içinden alın.
:::

```go file=examples/P2/anova/anova.go region=oneway
// OneWay returns the one-way ANOVA table of k groups, which may differ in
// size: the rows "between", "within" and "total".
func OneWay(groups [][]float64) Table {
    k, n, sum := len(groups), 0, 0.0
    for _, g := range groups {
        n += len(g)
        for _, v := range g {
            sum += v
        }
    }
    grand := sum / float64(n)
    ssb, ssw, sst := 0.0, 0.0, 0.0
    for _, g := range groups {
        m := mean(g)
        ssb += float64(len(g)) * (m - grand) * (m - grand)
        for _, v := range g {
            ssw += (v - m) * (v - m)
            sst += (v - grand) * (v - grand)
        }
    }
    t := Table{{Source: "between", SS: ssb, DF: k - 1}, {Source: "within", SS: ssw, DF: n - k}}
    return finish(t, sst, n-1)
}
```

## İki grup

İki grup olduğunda varyans analizi, iki örneklem $t$ testidir.

::: proposition prop:anova-f-two-groups (F, t'nin karesidir)
$k = 2$ için $F = T^2$ olur; burada $T$, @prop:hyt-two-sample içindeki birleştirilmiş iki örneklem $t$ istatistiğidir. $F$ testi ile iki yönlü $t$ testi aynı p-değerini verir.
:::

::: proof
$k = 2$ ile $\overline{y}_{\cdot\cdot} = \frac{n_1\overline{y}_{1\cdot} + n_2\overline{y}_{2\cdot}}{n_1 + n_2}$ olur, bu yüzden $\overline{y}_{1\cdot} - \overline{y}_{\cdot\cdot} = \frac{n_2}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$ ve $\overline{y}_{2\cdot} - \overline{y}_{\cdot\cdot} = -\frac{n_1}{N}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})$ olur. O zaman şu eşitlik geçerlidir:
$$ \operatorname{SSB} = \frac{n_1n_2^2 + n_2n_1^2}{N^2}(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2 = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{\frac{1}{n_1} + \frac{1}{n_2}} . $$
$\operatorname{MSB} = \operatorname{SSB}$ olur ve $\operatorname{MSW}$, $N - 2$ serbestlik dereceli birleştirilmiş $s_p^2$ varyansıdır. Böylece $F = \frac{(\overline{y}_{1\cdot} - \overline{y}_{2\cdot})^2}{s_p^2(1/n_1 + 1/n_2)} = T^2$ olur. $T \sim t(N - 2)$ ise $T^2 \sim F(1, N - 2)$ olur ve $\mathbb{P}(T^2 \ge t^2) = \mathbb{P}(|T| \ge |t|)$ eşitliği geçerlidir.
:::

::: lean prop:anova-f-two-groups
:::

::: check chk:anova-sums-of-squares
1. 4'erli üç grubun ortalamaları 5, 7 ve 9, örneklem varyansları 2, 3 ve 1'dir. $\operatorname{SSB}$, $\operatorname{SSW}$ ve $F$'yi bulun.
2. Bir çalışmada $k = 4$ grup ve $N = 30$ birim vardır. ANOVA tablosunun üç satırının serbestlik derecelerini bulun.
3. $F$ testi neden yalnızca büyük $F$ değerleri için reddeder?
:::
