---
title: Hesaplama
source: content/D7-extremal-combinatorics/09-polynomial-method/09-capm-computing.md
source_hash: "eb44651f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Simetriyle arama

$c(3)$ değerini bir programla nasıl buluruz? $\mathbb{F}_3^3$ uzayının 27 noktası vardır ve $2^{27}$ alt küme, yavaş bir test için çok fazladır. İki fikir aramayı kısaltır. Rekora ulaşamayacak bir dalı durdururuz ve uzayın simetrisini kullanırız.

$A$, $\mathbb{F}_3^n$ içinde en büyük bir cap kümesi olsun. $A$'nın bir $H$ hiperdüzleminin içinde kalmadığını iddia ediyoruz; burada $H$, $a \cdot x = b$ denklemiyle verilir ve $a \ne 0$'dır. İçinde kaldığını varsayalım ve $v \notin H$ olsun. $v$'den ve $A$'nın bir noktasından geçen bir doğru $H$'nin içinde kalmaz, bu yüzden $H$'de en çok bir noktası vardır. Demek ki $A \cup \{v\}$ daha büyük bir cap kümesidir ve bu bir çelişkidir. Dolayısıyla $A$ öyle $n + 1$ nokta $v_0, \dots, v_n$ içerir ki $v_1 - v_0, \dots, v_n - v_0$ bir tabandır. Bir öteleme ve tersinir bir doğrusal dönüşüm $v_0$'ı 0'a, diğerlerini $e_1, \dots, e_n$ birim noktalarına gönderir. Demek ki en büyük boyda olan ve $0, e_1, \dots, e_n$ noktalarını içeren bir cap kümesi vardır.

::: algorithm alg:capm-search (En büyük bir cap kümesi)
Girdi: bir $n \ge 1$ boyutu. Program bir $S$ cap kümesi ve serbest noktalardan oluşan bir $R$ kümesi tutar. Serbest bir nokta, $S$'nin iki noktasıyla bir doğru oluşturmaz ve onun hakkında henüz karar vermemişizdir.

1. $S = \{0, e_1, \dots, e_n\}$ ile başlayın ve $R$, $S$'nin iki noktasıyla doğru oluşturmayan bütün diğer noktaların kümesi olsun. Rekor boştur.
2. $\lvert S \rvert + \lvert R \rvert$ rekorun eleman sayısından küçükse bu dalı durdurun.
3. $R = \emptyset$ ise $S$'yi rekorla karşılaştırın, büyük olanı saklayın ve bu dalı durdurun.
4. Bir $r \in R$ noktası alın. Birinci dalda $r$'yi $S$'ye koyun ve $R$'den $r$ noktasını ve bütün $s \in S$ için $-r - s$ noktalarını çıkarın. İkinci dalda yalnızca $r$'yi $R$'den çıkarın. Her iki dalda da adım 2'ye gidin.
:::

Arama doğrudur. Başlangıç kümesini içeren her cap kümesine ulaşılır: cap kümesinin her $r$ noktasında birinci dalı, diğer her serbest noktada ikinci dalı seçeriz. Adım 2'de duran bir dal, rekor kadar büyük bir cap kümesi içermez. Program $R$'yi tek bir makine kelimesinin bitleri olarak saklar. Noktalar $0, \dots, 3^n - 1$ sayılarıdır ve koordinatlar 3 tabanındaki basamaklardır. `third` tablosu bütün doğruların üçüncü noktalarını tutar.

```go file=examples/D7/capsets/capsets.go region=search
var set []int
var try func(free uint32)
add := func(free uint32, p int) uint32 { // put p into the set, return the points that stay free
    free &^= 1 << p
    for _, a := range set {
        free &^= 1 << third[a][p]
    }
    set = append(set, p)
    return free
}
try = func(free uint32) {
    calls++
    if len(set)+bits.OnesCount32(free) < len(best) {
        return // not even all free points would reach the record
    }
    if free == 0 {
        if len(set) > len(best) {
            best, count = append([]int(nil), set...), 0
        }
        count++
        return
    }
    p := bits.TrailingZeros32(free)
    try(add(free, p)) // the sets with p
    set = set[:len(set)-1]
    try(free &^ (1 << p)) // the sets without p
}
free := add(uint32(1<<Pow(n)-1), 0)
for i := range n {
    free = add(free, Pow(i)) // the unit point with the coordinate i equal to 1
}
try(free)
```

| Boyut | en büyük eleman sayısı | $0, e_1, \dots, e_n$ içeren en büyük cap kümeleri | `try` çağrıları |
| --- | --- | --- | --- |
| 1 | 2 | 1 | 1 |
| 2 | 4 | 3 | 7 |
| 3 | 9 | 18 | 633 |

Boyut 3 için 9 noktalı cap kümelerinden biri $000$, $100$, $010$, $001$, $110$, $101$, $211$, $221$, $212$ kümesidir; burada $abc$, $(a, b, c)$ noktasının yerine geçer. Boyut 4'te bu basit arama fazla yavaştır.

::: pitfall pit:capm-record (Sayma, kesin eşitsizlikle test ister)
Adım 2'de dal yalnızca $\lvert S \rvert + \lvert R \rvert$ rekordan *küçükse* durur. Eşit olduğunda da durursak yine en büyük bir cap kümesi buluruz, hem de daha hızlı. Ama o zaman program aynı boydaki diğer cap kümelerini görmez ve üçüncü sütundaki sayı yanlış olur.
:::

## Boyut 3'te maksimum dokuzdur

Programın verdiği değer elle kontrol edilebilir. İspat, düzlemlerdeki nokta ikililerini sayar.

::: proposition prop:capm-small-caps (Küçük boyutlar)
$c(1) = 2$, $c(2) = 4$ ve $c(3) = 9$.
:::

::: proof
İlk iki değer @sec:capm-opening kısmından gelir. Boyut 3'te 9 noktalı bir cap kümesi yukarıdaki listededir ve @exr:capm-bowl alıştırmasında bir başkası vardır. $A \subseteq \mathbb{F}_3^3$ kümesinin 10 noktalı bir cap kümesi olduğunu varsayalım.

$\mathbb{F}_3^3$ içindeki her $a \ne 0$ için üç düzlem $a \cdot x = 0, 1, 2$ paraleldir ve uzayı örter. $a$ ve $-a$ vektörleri aynı üç düzlemi verir, bu yüzden böyle $\frac{27 - 1}{2} = 13$ sınıf vardır. Her düzlem $A$'nın en çok 4 noktasını içerir, çünkü $c(2) = 4$'tür. Demek ki bir sınıfın üç düzlemi $A$'nın $4, 4, 2$ ya da $4, 3, 3$ noktasını içerir. $A$'nın, sınıfın ortak bir düzleminde bulunan nokta ikililerinin sayısı birinci durumda $6 + 6 + 1 = 13$, ikinci durumda $6 + 3 + 3 = 12$'dir.

Şimdi $x \ne y$, $A$'nın iki noktası olsun. Bunlar ancak ve ancak $a \cdot (x - y) = 0$ ise $a$'nın sınıfının ortak bir düzleminde bulunur. Bu denklemin $9 - 1$ tane $a \ne 0$ çözümü vardır, bu yüzden bu durum 4 sınıfta gerçekleşir. $s$, birinci türden sınıfların sayısı olsun. O zaman şu elde edilir:
$$ 4 \binom{10}{2} = 13 s + 12 (13 - s) , \qquad \text{yani} \qquad 180 = 156 + s \quad \text{ve} \quad s = 24 . $$
Ama yalnızca 13 sınıf vardır. Demek ki 10 noktalı bir cap kümesi yoktur.
:::

Nokta üçlüleriyle aynı yöntem $c(4) = 20$ değerini verir (@exr:capm-dimension-four).

## $M(n)$ sayıları

Her dereceden tek terimlilerin sayıları, $(1 + t + \dots + t^d)^n$ ifadesinin katsayılarıdır; cap kümeleri için $d = 2$'dir. Program, herhangi bir büyüklükteki doğal sayıları kullanarak $n$ kez $1 + t + \dots + t^d$ ile çarpar.

```go file=examples/D7/capsets/capsets.go region=degrees
coef := []*big.Int{big.NewInt(1)}
for range n { // multiply by 1 + x + ... + x^d
    next := make([]*big.Int, len(coef)+d)
    for i := range next {
        next[i] = new(big.Int)
    }
    for i, c := range coef {
        for j := 0; j <= d; j++ {
            next[i+j].Add(next[i+j], c)
        }
    }
    coef = next
}
```

| $n$ | 10 | 20 | 50 | 100 | 200 | 500 |
| --- | --- | --- | --- | --- | --- | --- |
| $M(n)^{1/n}$ | 2.3526 | 2.5441 | 2.6489 | 2.6882 | 2.7195 | 2.7384 |
| $3M(n)/3^n$ | 0.264 | 0.111 | 0.00595 | $5.15 \cdot 10^{-5}$ | $8.95 \cdot 10^{-9}$ | $4.62 \cdot 10^{-20}$ |

Kökler $2.7551$ tabanına ancak yavaşça yaklaşır. Bu yüzden verilen bir $n$ için kesin $M(n)$ sayısı $2.7552^n$'den çok daha iyidir. $n = 10$ için bu sayı $5193$'tür, $2.7552^{10}$ ise yaklaşık $25\,200$'dür.

## Rastgele cap kümeleri

Basit bir rastgele seçim ne verir? Bütün noktaları rastgele bir sırayla geçeriz ve daha önce alınan iki noktayla doğru oluşturmayan her noktayı alırız. Sonuç, hiçbir noktanın eklenemeyeceği bir cap kümesidir. Her boyut için 1000 rastgele sırayla elde edilen eleman sayıları şunlardı:

| Boyut | en küçük | ortalama | en büyük | $c(n)$ |
| --- | --- | --- | --- | --- |
| 2 | 4 | 4 | 4 | 4 |
| 3 | 8 | 8.29 | 9 | 9 |
| 4 | 16 | 17.21 | 18 | 20 |
| 5 | 33 | 35.64 | 39 | 45 |

Boyut 4'te 1000 sıranın hiçbiri @fig:capm-opening içindeki 20 noktaya ulaşmadı. Büyük cap kümelerinin, rastgele bir seçimin bulamadığı bir yapısı vardır. Programın çarpımları aynı pakette kontrol edilir:

```go file=examples/D7/capsets/capsets.go region=product
ab := make([]int, 0, len(a)*len(b))
for _, x := range a {
    for _, y := range b {
        ab = append(ab, x+Pow(m)*y) // the coordinates of x, then those of y
    }
}
```

Testler, @sec:capm-constructions kısmındaki 12, 112 ve 112 noktalı üç kümenin birbirine uyduğunu ve boyut 12'deki $m = 2$ çarpımlarının birleşiminin $2688$ noktası olduğunu ve hiç doğru içermediğini kontrol eder.

::: check chk:capm-computing
1. Boyut 2'de, $0, e_1, e_2$ ile başladıktan sonra hangi noktalar serbesttir? Başlangıç kümesini içeren en büyük cap kümelerinin sayısı neden tam olarak üçtür?
2. Düzlemdeki 4 noktalı bütün cap kümelerinin sayısı 54'tür. Bu, tablodaki 3'ten nasıl çıkar?
3. @prop:capm-small-caps için verilen sayma ispatı, 9 noktalı bir cap kümesi için bir çelişki verir mi?
:::
