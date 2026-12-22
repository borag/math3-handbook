---
title: "Merkezleme, ölçekleme ve korelasyon"
source: content/C5-data-analysis/01-data-as-matrices/03-dmx-scaling.md
source_hash: "6ba8d22f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört penguen sütununun birimleri farklıdır. @sec:dmx-opening kısmında kütlenin varyansı 643 131 g², gaga derinliğinin varyansı ise 3.90 mm² idi. Bu sayılar karşılaştırılamaz ve temel bileşenler analizinin yaptığı gibi onları toplayan bir yöntem, birimlere bağlı bir sonuç verir.

## Standartlaştırılmış veri

$s_j = \sqrt{s_{jj}}$, $j$ sütununun [[standard-deviation|standart sapması]] olsun ve $D_s = \operatorname{diag}(s_1, \ldots, s_p)$ olsun.

::: definition def:dmx-standardized (Standartlaştırılmış veri)
$X \in \mathbb{R}^{n \times p}$ matrisinin ortalaması $\bar{x}$, sütunlarının standart sapmaları $s_1, \ldots, s_p$ olsun ve bunların hepsi pozitif olsun. **Standartlaştırılmış veri** (standardized data) şu matristir:
$$ Z = X_c D_s^{-1} , \qquad z_{ij} = \frac{x_{ij} - \bar{x}_j}{s_j} . $$
$z_{ij}$ elemanı, $i$ nesnesinin $j$ değişkenindeki z puanıdır.
:::

::: lean def:dmx-standardized
:::

$Z$'nin her sütununun ortalaması 0, varyansı 1'dir ve birimi yoktur. Dosyadaki ilk penguenin yüzgeci 181 mm, kütlesi 3750 g'dır, dolayısıyla z puanları $(181 - 200.92)/14.06 = -1.42$ ve $(3750 - 4201.75)/801.95 = -0.56$'dır.

::: definition def:dmx-correlation-matrix (Örneklem korelasyon matrisi)
$S$, $X$'in örneklem kovaryans matrisi olsun ve köşegeni pozitif olsun. $X$'in **örneklem korelasyon matrisi** (sample correlation matrix) şudur:
$$ R = D_s^{-1} S D_s^{-1} , \qquad r_{jk} = \frac{s_{jk}}{s_j s_k} . $$
:::

::: lean def:dmx-correlation-matrix
:::

$r_{jk}$ elemanı, P1'deki [[correlation|korelasyon]]un örneklem için olan biçimidir ve $X_c$'nin sütunları için Cauchy-Schwarz eşitsizliği gereğince $[-1, 1]$ içindedir. $R$'nin köşegeni baştan sona birlerden oluşur. Penguenler için, sütunlar gaga uzunluğu, gaga derinliği, yüzgeç uzunluğu ve vücut kütlesi sırasıyla alındığında,
$$ R = \begin{bmatrix} 1 & -0.235 & 0.656 & 0.595 \\ -0.235 & 1 & -0.584 & -0.472 \\ 0.656 & -0.584 & 1 & 0.871 \\ 0.595 & -0.472 & 0.871 & 1 \end{bmatrix} . $$
En güçlü çift, $r_{34} = 0.871$ ile yüzgeç ve kütledir.

::: proposition prop:dmx-correlation-scaling (Korelasyon birimleri görmez)
$X \in \mathbb{R}^{n \times p}$ matrisinin sütunlarının standart sapmaları pozitif olsun.

1. $Z$'nin örneklem kovaryans matrisi, $X$'in örneklem korelasyon matrisi olan $R$'dir.
2. $A$, köşegeni pozitif olan bir köşegen matris, $c \in \mathbb{R}^p$ ve $Y = XA + \mathbf{1} c^{\mathsf T}$ olsun. O zaman $S_Y = A S_X A$ ve $R_Y = R_X$'tir.
:::

::: proof
$Z$'nin sütunlarının ortalaması 0'dır, bu yüzden $Z$'nin merkezlenmiş matrisi kendisidir. Kovaryansı şudur:
$$ \frac{1}{n - 1} Z^{\mathsf T} Z = D_s^{-1} \Big( \frac{1}{n - 1} X_c^{\mathsf T} X_c \Big) D_s^{-1} = D_s^{-1} S D_s^{-1} = R . $$
İkinci madde için, $Y$'nin ortalaması $A \bar{x} + c$'dir, dolayısıyla $Y_c = Y - \mathbf{1}(A\bar{x} + c)^{\mathsf T} = X_c A$ olur, çünkü $A$ simetriktir. O zaman $S_Y = \frac{1}{n - 1} A X_c^{\mathsf T} X_c A = A S_X A$'dır. $S_Y$'nin köşegeni $a_j^2 s_{jj}$'dir, bu yüzden $Y$'nin standart sapmaları $a_j s_j$'dir ve $D_{s,Y} = A D_s$'dir. Köşegen matrisler birbiriyle değişmelidir, dolayısıyla
$$ R_Y = (A D_s)^{-1} A S_X A (A D_s)^{-1} = D_s^{-1} A^{-1} A S_X A A^{-1} D_s^{-1} = R_X . $$
:::

::: lean prop:dmx-correlation-scaling
:::

Önerme $A$'nın pozitif olmasını gerektirir. Negatif bir $a_j$, $R$'nin $j$ satırının ve $j$ sütununun işaretini değiştirir; köşegen olmayan bir $A$ matrisi ise değişkenleri karıştırır. @exr:dmx-rescaled-copy işareti inceler.

## Ölçekleme temel bileşenleri değiştirir

Kovaryans ise birimleri görür, özvektörlerinden kurulan her şey de öyle. A1 bu konuda uyarmıştı (@pit:pca-units). @fig:dmx-scaling, ham verinin ve standartlaştırılmış verinin birinci [[principal-direction|temel doğrultu]]sunu çizer.

::: figure fig:dmx-scaling {fig=c5-dmx-scaling width=0.85}
Penguenlerin birinci temel doğrultusunun dört elemanı. Solda ham verinin kovaryansından; burada gram cinsinden vücut kütlesi varyansın $\%99.99$'unu alır. Sağda standartlaştırılmış verinin kovaryansından, yani korelasyon matrisinden; burada dört ölçümün hepsi katkıda bulunur ve birinci bileşen varyansın $\%68.84$'ünü taşır.
:::

Ham veri için birinci doğrultu $(0.0040, -0.0012, 0.0153, 0.9999)$'dur. Bu neredeyse kütle eksenidir ve özdeğeri $S$'nin izinin $\%99.99$'udur. Kütleyi kilogram cinsinden yazın; o zaman birinci doğrultu, varyansın $\%91.97$'siyle $(0.265, -0.078, 0.960, 0.048)$ olur. Şimdi yüzgeç uzunluğu baskındır, çünkü 197.7 mm² olan varyansı yeni $S$'deki en büyük sayıdır.

Standartlaştırılmış verinin kovaryansı $R$'dir. Özdeğerleri 2.7538, 0.7725, 0.3652 ve 0.1085'tir ve toplamları 4'tür. Paylar $\%68.84$, $\%19.31$, $\%9.13$ ve $\%2.71$'dir. Birinci doğrultu $(0.455, -0.400, 0.576, 0.548)$'dir: büyük bir kuşun gagası uzun, yüzgeci uzun, kütlesi büyük ve gaga derinliği azdır. @prop:dmx-correlation-scaling gereğince, inç ya da libre ile ölçersek bu cevap değişmez.

Standartlaştırma bir seçimdir, bir kural değildir. Bütün sütunların birimi aynıysa ve yayılımları bir anlam taşıyorsa, bir rakam görüntüsünün 64 piksel yoğunluğunda olduğu gibi, varyansı küçük bir sütunu varyansı 1 olacak biçimde büyütmek gürültüyü güçlendirir. 1797 rakam görüntüsünde bir köşedeki 56 numaralı piksel, biri dışında bütün görüntülerde 0'dır. Onu standartlaştırmak, bu tek beneğe çizgilerin üzerindeki bir pikselle aynı ağırlığı verir. Başka üç piksel ise her görüntüde 0'dır, bu yüzden aşağıdaki algoritma onlarda durur.

## Standartlaştırma algoritması

::: algorithm alg:dmx-standardize (Sütunları standartlaştırma)
**Girdi:** $n \ge 2$ olan bir $X \in \mathbb{R}^{n \times p}$ matrisi.

1. Her $j$ sütunu için $\bar{x}_j$ ortalamasını hesaplayın.
2. Her $j$ sütunu için $s_j$'yi, $\frac{1}{n - 1} \sum_i (x_{ij} - \bar{x}_j)^2$ sayısının karekökü olarak hesaplayın. $s_j = 0$ ise durun: sütun sabittir.
3. $z_{ij} = (x_{ij} - \bar{x}_j)/s_j$ değerlerini $\bar{x}$ ve $s$ ile birlikte döndürün.

**Çıktı:** $Z$, $\bar{x}$ ve $s$. Maliyet $O(np)$'dir.
:::

Go fonksiyonu, ortalamadan sapmaları ikinci bir geçişte hesaplar. Ortalama yayılıma göre büyük olduğunda basamak kaybeden tek geçişli $\sum x^2 - n \bar{x}^2$ formülünü kullanmaz.

```go file=examples/C5/describe/describe.go region=standardize
n, p := len(X), len(X[0])
m = Mean(X)
s = make([]float64, p)
for _, x := range X {
    for j := range x {
        s[j] += (x[j] - m[j]) * (x[j] - m[j])
    }
}
for j := range s {
    s[j] = math.Sqrt(s[j] / float64(n-1)) // the sample standard deviation
    if s[j] == 0 {
        return nil, nil, nil, errors.New("describe: a constant column")
    }
}
Z = make([][]float64, n)
for i, x := range X {
    Z[i] = make([]float64, p)
    for j := range x {
        Z[i][j] = (x[j] - m[j]) / s[j]
    }
}
```

Program $\bar{x}$ ve $s$'yi saklar, çünkü yeni bir nesne kendi sayılarıyla değil, eğitim verisinin sayılarıyla ölçeklenmelidir.

## Dayanıklı ölçekleme

Ortalama ve standart sapma, tek bir kötü değer yüzünden bile kayar. İlk penguenin kütlesinin 3750 g yerine 37 500 g olarak yazıldığını varsayın. Kütlenin standart sapması 802 g'dan 1971 g'a yükselir, yüzgeç ile kütlenin korelasyonu 0.871'den 0.283'e düşer.

P2'nin [[median-absolute-deviation|ortanca mutlak sapma]]sı (@def:desc-mad) böyle değerlere direnir. Dayanıklı ölçekleme, ortalamanın yerine $j$ sütununun $m_j$ ortancasını, standart sapmanın yerine de $1.4826 \cdot \operatorname{MAD}_j$'yi koyar:
$$ z_{ij} = \frac{x_{ij} - m_j}{1.4826 \cdot \operatorname{MAD}_j} . $$
Bu çarpan, $1.4826 \cdot \operatorname{MAD}$'ın normal veri için $\sigma$'yı kestirmesini sağlar. Penguenler için ortancalar 44.45 mm, 17.3 mm, 197 mm ve 4050 g, MAD'ler ise 4.75 mm, 1.5 mm, 11 mm ve 600 g'dır. Kütle, 802 g olan standart sapmaya yakın olan $1.4826 \cdot 600 = 889.6$ g ile ölçeklenir. Yazım hatasından sonra kütlenin ortancası ve MAD'i hiç değişmez. Kötü değerin dayanıklı z puanı 37.6, sıradan z puanı ise 16.8'dir, bu yüzden onu bulmak daha kolaydır.

::: check chk:dmx-scaling
1. Bir sütunun ortalaması 10, standart sapması 4'tür. 2 ve 16 değerlerinin z puanları nedir?
2. Korelasyon matrisinin izi neden $p$'ye eşittir?
3. Yüzgeci milimetre yerine santimetre ile ölçüyoruz. $S$, $R$ ve $S$'nin birinci temel doğrultusundan hangileri değişir?
:::
