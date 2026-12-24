---
title: Bloklar
source: content/P2-statistics/11-analysis-of-variance/06-anova-blocks.md
source_hash: "0df0e31c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın yirmi parseli tarlanın beş şeridinde yer alıyor ve toprak şeritten şeride değişiyor. Dört gübre şeritlere eşit olmayan biçimde dağılırsa toprak, grup içi varyansa katkı yapar ve karşılaştırmayı yanlı hâle getirebilir. Daha iyisini yapabilir: her gübreyi her şeritte bir kez kullanır ve bir şeridin dört parseline gübreleri rastgele atar.

## Tasarım

::: definition def:anova-block-design (Rastgele blok tasarımı)
Birimlerin, birbirine benzeyen $k$ birimden oluşan $b$ bloğa ayrıldığı ve $k$ işlemin her birinin her bloktaki bir birime, blok içinde rastgele bir sırayla verildiği tasarıma **rastgele blok tasarımı** (randomized block design) denir. Model şudur:
$$ Y_{ij} = \mu + \tau_i + \beta_j + \varepsilon_{ij} , \qquad \textstyle\sum_i \tau_i = \sum_j \beta_j = 0 , $$
burada $j$ bloğundaki $i$ işlemi için $\varepsilon_{ij} \sim \mathcal{N}(0, \sigma^2)$ hataları bağımsızdır.
:::

::: lean def:anova-block-design
:::

Bu, $n = 1$ olan ve etkileşimi bulunmayan iki yönlü modeldir. İşlemlerin ve blokların kareler toplamları $\operatorname{SS}_{\text{tr}} = b\sum_i (\overline{Y}_{i\cdot} - \overline{Y})^2$ ve $\operatorname{SS}_{\text{bl}} = k\sum_j (\overline{Y}_{\cdot j} - \overline{Y})^2$ biçimindedir. Hata, önceden etkileşim olan kısımdır:
$$ \operatorname{SSE} = \sum_{i,j} (Y_{ij} - \overline{Y}_{i\cdot} - \overline{Y}_{\cdot j} + \overline{Y})^2 , $$
bunun serbestlik derecesi $(k - 1)(b - 1)$'dir. @thm:anova-two-way-decomposition ispatı $n = 1$ ile $\operatorname{SST} = \operatorname{SS}_{\text{tr}} + \operatorname{SS}_{\text{bl}} + \operatorname{SSE}$ sonucunu verir. Bu modelde ortalama vektörünün etkileşim uzayında bir bileşeni yoktur, bu yüzden $\frac{\operatorname{SSE}}{\sigma^2} \sim \chi^2((k - 1)(b - 1))$ olur. Bütün $\tau_i = 0$ ise $F = \frac{\operatorname{SS}_{\text{tr}}/(k - 1)}{\operatorname{SSE}/((k - 1)(b - 1))} \sim F(k - 1, (k - 1)(b - 1))$ olur.

```go file=examples/P2/anova/anova.go region=blocks
var sstr, ssbl, sse, sst float64
for i := range y {
    sstr += float64(b) * (tr[i] - grand) * (tr[i] - grand)
    for j, v := range y[i] {
        e := v - tr[i] - bl[j] + grand
        sse += e * e
        sst += (v - grand) * (v - grand)
    }
}
for j := range bl {
    ssbl += float64(k) * (bl[j] - grand) * (bl[j] - grand)
}
```

Blok etkileri hatadan çıkar. Aynı verinin tek yönlü analizi $\operatorname{SS}_{\text{bl}} + \operatorname{SSE}$ toplamını gruplar içi kareler toplamına koyar. Bloklar birbirinden farklıysa $\operatorname{MSE}$ bundan çok daha küçüktür ve test daha güçlüdür. Bedeli, hatanın $b - 1$ serbestlik derecesidir.

::: example ex:anova-lan-strips (Canan'ın şeritlere bölünmüş tarlası)
Canan gelecek sezon, beş şeridi blok alarak blok tasarımını kullanıyor. İki analizi karşılaştırmak için aynı yirmi hasadı elde ettiğini varsayalım. Şerit şerit, A gübresi 21, 20, 23, 19, 22; B gübresi 26, 23, 27, 24, 25; C gübresi 24, 21, 23, 20, 22; D gübresi 29, 27, 26, 24, 24 verir. Şerit ortalamaları 25, 22.75, 24.75, 21.75 ve 23.25'tir.

| kaynak | SS | sd | MS | F | p |
|---|---|---|---|---|---|
| gübreler | 85 | 3 | 28.33 | 18.89 | 0.0001 |
| şeritler | 30 | 4 | 7.5 | 5.00 | 0.013 |
| hata | 18 | 12 | 1.5 | | |
| toplam | 133 | 19 | | | |

Gübre kareler toplamı @ex:anova-lan-table içindeki 85 ile aynıdır, çünkü yalnızca grup ortalamalarına bağlıdır. Tek yönlü analizin gruplar içi kareler toplamı olan 48, şeritler için 30'a ve hata için 18'e ayrılır. Hata kareler ortalaması 3'ten 1.5'e düşer ve $F$ 9.44'ten 18.89'a, yani iki katına çıkar. $\%5$ noktası $F_{3,16,0.05} = 3.24$ değerinden $F_{3,12,0.05} = 3.49$ değerine yükselir; bu küçük bir bedeldir.
:::

## Çiftler iki birimlik bloklardır

::: proposition prop:anova-paired-as-block (Eşleştirilmiş t testi bir blok analizidir)
$b$ blokta $k = 2$ işlem için $d_j = Y_{1j} - Y_{2j}$ olsun; ortalaması $\overline{d}$ ve varyansı $s_d^2$ olsun. O zaman blok $F$ istatistiği, @prop:cint-paired içindeki eşleştirilmiş $t$ istatistiğinin karesidir:
$$ F = \Big(\frac{\overline{d}}{s_d/\sqrt b}\Big)^2 . $$
:::

::: proof
$k = 2$ için $\overline{Y}_{1\cdot} - \overline{Y} = \frac{\overline{d}}{2}$ ve $\overline{Y}_{2\cdot} - \overline{Y} = -\frac{\overline{d}}{2}$ olur, bu yüzden $\operatorname{SS}_{\text{tr}} = 2b\frac{\overline{d}^2}{4} = \frac{b\overline{d}^2}{2}$ bulunur. $(1, j)$ biriminin artığı şudur:
$$ Y_{1j} - \tfrac12(Y_{1j} + Y_{2j}) - \overline{Y}_{1\cdot} + \overline{Y} = \tfrac12 d_j - \tfrac12\overline{d} , $$
$(2, j)$ biriminin artığı ise bunun negatifidir. Böylece $\operatorname{SSE} = \frac12\sum_j (d_j - \overline{d})^2 = \frac{(b - 1)s_d^2}{2}$ olur ve serbestlik derecesi $b - 1$'dir. O zaman $F = \frac{b\overline{d}^2/2}{s_d^2/2} = \frac{b\overline{d}^2}{s_d^2}$ olur.
:::

::: lean prop:anova-paired-as-block
:::

::: example ex:anova-sleep-blocks (Student'in uyku verisi)
@ex:desc-sleep-pairs içindeki on hastanın her biri iki ilaç aldı. Her hasta iki birimlik bir bloktur.

| kaynak | SS | sd | MS | F | p |
|---|---|---|---|---|---|
| ilaçlar | 12.48 | 1 | 12.48 | 16.50 | 0.003 |
| hastalar | 58.08 | 9 | 6.45 | 8.53 | |
| hata | 6.81 | 9 | 0.76 | | |
| toplam | 77.37 | 19 | | | |

$F = 16.50 = 4.062^2$ olur; bu, eşleştirilmiş $t$'nin karesidir. Hastaları yok sayan tek yönlü analizde gruplar içi kareler toplamı 18 serbestlik derecesiyle $58.08 + 6.81 = 64.89$'dur ve $F = 3.46$, $p = 0.079$ verir. Hastalar ilaçlardan çok daha fazla farklılık gösterir ve bloklar bu değişimi ortadan kaldırır (@fig:anova-blocks).
:::

::: figure fig:anova-blocks {fig=p2-anova-blocks width=0.9}
Student'in uyku verisi. Solda: iki ilaç altındaki ek uyku saatleri iki grup olarak; gruplar çakışıyor. Sağda: her hastanın iki değeri bir çizgiyle birleştirilmiş; on çizgiden dokuzu yükseliyor, biri yatay.
:::

## Fisher'ın üç ilkesi

Fisher, Rothamsted'deki tarla denemelerini üç ilke etrafında tasarladı [@fisher1935; @krishnan1997]. Tekrarlama, $\sigma^2$ kestirilebilsin diye her işlemi birkaç birime uygular. Rastgeleleştirme, hiçbir gizli neden bir işlemi izlemesin ve bağımsız hataların modeli uygun bir betimleme olsun diye işlemleri birimlere rastlantıyla atar. Yerel kontrol ya da bloklama, benzer birimleri gruplar; böylece bu birimlerin farkları hatadan çıkar. Rastgele blok tasarımı üçünü de kullanır.

## İki değişim kaynağı

Bir tarla iki yönde değişebilir: kuzeyden güneye ve doğudan batıya. Bir Latin karesi ikisini birden kontrol eder. $k$ işlem için tarla $k$ satıra ve $k$ sütuna bölünür ve her işlem her satırda bir kez, her sütunda bir kez görünür. Canan'ın dört gübresi için bir kare şudur:

| | sütun 1 | sütun 2 | sütun 3 | sütun 4 |
|---|---|---|---|---|
| satır 1 | A | B | C | D |
| satır 2 | B | C | D | A |
| satır 3 | C | D | A | B |
| satır 4 | D | A | B | C |

Rastgeleleştirme, 4. mertebeden bütün Latin kareleri arasından rastgele birini seçer, sonra harfleri gübrelere rastgele atar. Model, işlem etkisine bir satır etkisi ve bir sütun etkisi ekler; etkileşim yoktur. Tablonun satırları işlemler, satırlar, sütunlar ve hatadır; serbestlik dereceleri sırasıyla $k - 1$, $k - 1$, $k - 1$ ve $(k - 1)(k - 2)$'dir. $k = 4$ için toplamın 15 serbestlik derecesi $3 + 3 + 3 + 6$ olarak ayrılır. Üç kareler toplamının her biri, @alg:anova-two-way içindeki gibi kendi ortalamalarından hesaplanır, çünkü tasarım her faktör çifti için dengelidir.

::: check chk:anova-blocks
1. Bir tasarımda $b = 6$ blokta $k = 3$ işlem vardır. İşlemlerin, blokların ve hatanın serbestlik derecelerini verin.
2. Uyku verisi için $b = 10$, $\overline{d} = 1.58$ ve $s_d^2 = 1.513$ ile $\frac{b\overline{d}^2}{s_d^2}$ değerini hesaplayın.
3. Bir blok tasarımı, aynı büyüklükteki tek yönlü bir tasarım karşısında ne zaman güç kaybedebilir?
:::
