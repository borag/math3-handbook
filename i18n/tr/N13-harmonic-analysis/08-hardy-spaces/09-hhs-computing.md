---
title: "Hesaplama"
source: content/N13-harmonic-analysis/08-hardy-spaces/09-hhs-computing.md
source_hash: "68cb28e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönüşümün normu

$f$, doğru üzerinde, kırılma noktaları $x_0 < \dots < x_m$ ve $x_j$'deki sıçraması $s_j$ olan bir basamak fonksiyonu olsun. @eq:hhs-antiderivative içindeki gibi, $L(t) = t \log |t|$ ile
$$ Hf(x) = \frac1\pi \sum_{j=0}^m s_j \log |x - x_j| = F'(x) , \qquad F(x) = \frac1\pi \sum_{j=0}^m s_j \, L(x - x_j) . $$ {#eq:hhs-step-transform}
$\int f = 0$ ise $x \to \pm\infty$ iken $F(x) \to 0$'dır. Demek ki yalnızca $Hf$'nin işaret değiştirdiği noktalara ihtiyacımız vardır.

::: algorithm alg:hhs-hilbert-l1 ($Hf$'nin $L^1$'deki normu)
Girdi: $\int f = 0$ olan bir $f$ basamak fonksiyonunun $x_j$ kırılma noktaları ve $s_j$ sıçramaları ve bir $K$ sayısı.

1. $Hf$'nin işaretini, her $(x_{j-1}, x_j)$ aralığında $K$ noktada ve $[x_0, x_m]$'nin her iki yanında, uzaklıkları büyüyen $K$ noktada hesaplayın.
2. İki komşu noktadaki işaretler farklıysa aralarında $Hf$'nin bir $z$ sıfırını ikiye bölme yöntemiyle bulun.
3. $z_1 < \dots < z_r$ bu sıfırlar olsun. Sonuç $|F(z_1)| + \sum_{i=2}^r |F(z_i) - F(z_{i-1})| + |F(z_r)|$'dir.
:::

```go file=examples/N13/hardy/hardy.go region=hilbert-l1
sum, before := 0.0, 0.0
for _, z := range f.Zeros(cells) {
    value := f.Primitive(z)
    sum += math.Abs(value - before)
    before = value
}
return sum + math.Abs(before)
```

Birinci ve son terim, iki kuyruk üzerindeki kesin integrallerdir. Komşu noktalar arasında iki işaret değişikliği varsa sonuç yanlıştır, bu yüzden $K$ ve $2K$ için sonuçları karşılaştırırız. $f_N$ için program Kısım 8.1'in sayılarını verir ve $N \ge 100$ için $\frac4\pi (\log N + 1 + \log 2)$'den farkı en çok $10^{-4}$'tür.

## Bir tablonun atomları

Bir tablo için @lem:hhs-dyadic lemmasının ispatı sonlu bir algoritmadır.

::: algorithm alg:hhs-atoms (Bir tablonun dyadik atomları)
Girdi: $f$'nin $Q = [0, 1)$'in $2^m$ eşit hücresindeki, ortalaması $0$ olan değerleri.

1. Bütün dyadik $R$ aralıkları üzerindeki $f_R$ ortalamalarını @alg:hbm-seminorm içindeki gibi hesaplayın. $2^K \ge \max |f|$ ve $g_K = f$ olsun.
2. $k = K - 1, K - 2, \dots$ için, $|f_R| > 2^k$ olan ya da $R$'nin bir $R'$ yarısı için $|f_{R'}| > 2^k$ olan maksimal $R$'leri bulun. Böyle her $R$ üzerinde $g_k = f_R$, başka yerde $g_k = f$ olsun.
3. Adım 2'nin her $R$'si üzerinde $(g_{k+1} - g_k) 1_R$ parçası bir atomun $c$ katıdır; burada $c$, $|R|$ ile parçanın en büyük modülünün çarpımıdır.
4. $g_k = 0$ olunca durun.
:::

Algoritma en geç, $2^k$ bütün $|f_R| \ne 0$'lardan küçük olduğunda durur. Rastgele tablolarla yapılan testlerde katsayıların toplamı $\int_Q M_Q f \, dx$'in $4$ katından küçüktür. @lem:hhs-dyadic lemmasının sınırı $12$'dir.

::: example ex:hhs-table (Tek bir yüksek hücre)
$2^m$ hücrenin ilkinde $f = 2^m - 1$, ötekilerde $f = -1$ olsun. O zaman bütün $m$'ler için $\lVert f \rVert_1 = 2 - 2^{1-m} < 2$'dir. Program, $0 \le i < m$ olan $[0, 2^{-i})$ aralıkları üzerinde, her birinin katsayısı $1$ olan $m$ atom bulur. Bu, başka bir ölçekte @eq:hhs-telescoping toplamıdır.
:::

::: check chk:hhs-computing
1. $3, -1, -1, -1$ tablosu için @alg:hhs-atoms algoritmasının parçalarını elle hesaplayın.
2. Tablonun ortalaması $0$ değilse @alg:hhs-atoms içinde ne olur?
3. $\int f \ne 0$ ise @eq:hhs-step-transform içindeki $F$ sonsuzda nasıl davranır?
:::
