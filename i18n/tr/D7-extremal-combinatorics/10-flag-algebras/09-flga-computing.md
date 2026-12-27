---
title: Bayraklarla hesaplama
source: content/D7-extremal-combinatorics/10-flag-algebras/09-flga-computing.md
source_hash: "2f8290dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bayrak listeleri

`flags` paketi bir tipin bayraklarını listeler, çarpımların ortalamalarını hesaplar ve sertifikaları kontrol eder. `math/big` paketinin rasyonel sayılarını kullanır.

Bir bayrak, $0, \dots, n - 1$ köşeleri üzerinde, ilk $k$ köşesi sıralarıyla kökler olan bir çizgedir. İlk $k$ köşeyi sabit bırakan bir permütasyon böyle iki çizgeden birini öbürüne gönderiyorsa, bu çizgeler izomorf bayraklardır. En çok 8 köşe için bu permütasyonların hepsini deneyebiliriz. `Class` fonksiyonu köşe ikililerini bir sayının bitleri olarak yazar ve ortaya çıkan en küçük sayıyı döndürür. İki bayrak ancak ve ancak aynı sınıfa sahipse izomorftur.

Büyüklüğü $\ell$ olan bayrakları listelemek için tiple başlarız ve her seferinde bir köşeyi, herhangi bir komşu kümesiyle ekleriz. Bu yolla her bayrağa ulaşılır, çünkü bir bayrağın kök olmayan köşelerini birbiri ardına silebiliriz ve $\mathcal{G}$ sınıfı bütün üretilmiş alt çizgeleri içerir. Bir kökle, bütün çizgelerin sınıfında büyüklüğü 3, 4, 5, 6 olan 6, 20, 90, 544 bayrak, üçgen içermeyen çizgelerin sınıfında ise 5, 12, 35, 111 bayrak vardır.

## Çarpımların ortalamaları

@def:flga-average ve @eq:flga-product gereğince bir $L$ çizgesinin $[\![ F_a \cdot F_b ]\!]_\sigma$ içindeki katsayısı bir olasılıktır.

::: algorithm alg:flga-products (Çarpımların ortalamaları)
*Girdi:* büyüklüğü $k$ olan bir $\sigma$ tipi, bu tipin büyüklüğü $\ell$ olan bayraklarının $F_1, \dots, F_N$ listesi ve $m \ge 2\ell - k$ köşeli bir $L$ çizgesi.

1. Bütün $a, b$ için $P_{ab} = 0$ olsun.
2. $L$'nin köşelerinin her $x_1, \dots, x_m$ sıralaması için adım 3'ü uygulayın. Kökler $x_1, \dots, x_k$ köşeleridir. $S_1$ kümesi sonraki $\ell - k$ köşeyi, $S_2$ kümesi ise onlardan sonraki $\ell - k$ köşeyi içerir.
3. Köklerin $i \mapsto x_i$ dönüşümü $\sigma$ tipini veriyorsa, köklerin $S_1$ ile ve $S_2$ ile gerdiği $F_a$ ve $F_b$ bayraklarını bulun. $P_{ab}$'ye 1 ekleyin.
4. Bütün sıralamalardan sonra her $P_{ab}$'yi $m!$ ile bölün.

*Çıktı:* $P$ matrisi; burada $P_{ab} = p([\![ F_a \cdot F_b ]\!]_\sigma; L)$.
:::

*Bu neden doğrudur.* Rastgele bir sıralamada ilk $k$ köşe rastgele bir birebir dönüşümdür ve $S_1, S_2$ diğer köşelerden oluşan ayrık kümelerin rastgele bir ikilisidir. Dolayısıyla $P_{ab}$, köklerin $\sigma$'yı germesinin ve iki kümenin $F_a$ ile $F_b$'yi vermesinin olasılığıdır. @lem:flga-average ve @eq:flga-chain-pairs gereğince, $L$ çizgesi $m$ köşeli olduğunda bu, $L$'nin $[\![ F_a \cdot F_b ]\!]_\sigma$ içindeki katsayısıdır. $m = 5$ için yalnızca 120 sıralama vardır.

```go file=examples/D7/flags/flags.go region=pairs
count := make([][]int64, len(list))
for a := range count {
    count[a] = make([]int64, len(list))
}
all := int64(0)
Permute(identity(g.N), 0, func(p []int) {
    all++
    roots, first, second := p[:k:k], p[k:l], p[l:2*l-k]
    if g.Induced(roots) != sigma {
        return
    }
    a := at[s.Class(g.Induced(append(roots, first...)), k)]
    b := at[s.Class(g.Induced(append(roots, second...)), k)]
    count[a][b]++
})
```

## Bir sertifikanın kontrolü

Rasyonel bir matrisin pozitif yarı tanımlı olup olmadığını test etmek için, hiçbir satır değişimi yapmadan yok etme kullanırız.

```go file=examples/D7/flags/flags.go region=psd
for i := range a {
    if a[i][i].Sign() < 0 {
        return false
    }
    for j := i + 1; j < len(a); j++ {
        if a[i][i].Sign() == 0 {
            if a[i][j].Sign() != 0 {
                return false
            }
            continue
        }
        f := new(big.Rat).Quo(a[i][j], a[i][i])
        for l := i; l < len(a); l++ {
            a[j][l].Sub(a[j][l], new(big.Rat).Mul(f, a[i][l]))
        }
    }
}
return true
```

*Bu neden doğrudur.* Bir $a_{ii}$ köşegen elemanı negatifse matris pozitif yarı tanımlı değildir. $a_{ii} = 0$ ise ve en az bir $j$ için $a_{ij} \ne 0$ ise, $t e_i + e_j$ vektörü $2 t a_{ij} + a_{jj}$ değerini verir ve bu değer en az bir $t$ için negatiftir. $a_{ii} = 0$ ise ve bütün $a_{ij} = 0$ ise, bu satırın bir rolü yoktur ve diğer satırlarla devam ederiz. $a_{ii} > 0$ ise şu eşitlik geçerlidir:
$$ x^{\mathsf T} A x = a_{ii} \Bigl( x_i + \sum_{j > i} \frac{a_{ij}}{a_{ii}} x_j \Bigr)^2 + x'^{\mathsf T} A' x' , $$
burada $x'$, $x_i$'den sonraki koordinatlardan oluşur ve $A'$, yok etmenin bir adımının geriye bıraktığı matristir. İlk terim, $x'$'nin her seçimi için 0 yapılabilir. Dolayısıyla $A$ ancak ve ancak $A'$ pozitif yarı tanımlı ise pozitif yarı tanımlıdır.

::: algorithm alg:flga-check (Bir sertifikanın kontrolü)
*Girdi:* bir $\mathcal{G}$ sınıfı, bir $T$ hedefi, bir $m$ sayısı ve @thm:flga-certificate içindeki gibi, $\sigma_j$ tipleri ile rasyonel simetrik $Q_j$ matrisleri.

1. Her $j$ için $2\ell_j - k_j \le m$ olduğunu ve $Q_j$'nin pozitif yarı tanımlı olduğunu kontrol edin.
2. $\mathcal{G}$ içindeki $m$ köşeli bütün $L$ çizgelerini listeleyin.
3. Her $L$ ve her $j$ için $P$ matrisini @alg:flga-products ile bulun ve $v(L) = p(T; L) + \sum_j \sum_{a,b} (Q_j)_{ab} P_{ab}$ toplamını hesaplayın.
4. $B$, en büyük $v(L)$ olsun.

*Çıktı:* $B$ sınırı ve bütün $v(L)$ değerleri ya da bir matrisin pozitif yarı tanımlı olmadığını bildiren bir ileti.
:::

*Bu neden doğrudur.* Bu, bütün sayıların kesir olarak hesaplandığı @thm:flga-certificate ifadesidir. Paketin `Check` fonksiyonu bu adımları uygular.

::: example ex:flga-program (Bu bölümün sertifikaları)
Paketin testleri, kontrolü şu sertifikalar üzerinde çalıştırır. Bütün sonuçlar kesindir.

| Sınıf | Hedef | $m$ | Kareler | Çizgeler | Sınır |
|---|---|---|---|---|---|
| üçgen içermeyen | $K_2$ | 3 | $\frac12 (1 - 2e)^2$ | 3 | $\frac12$ |
| bütün çizgeler | $D_1 + D_2$ | 3 | $\frac34 (1 - 2e)^2$ | 4 | $\frac34$ |
| $K_4$ içermeyen | $K_2$ | 4 | iki tane, @exr:flga-complete-four içinde | 10 | $\frac23$ |
| üçgen içermeyen | $625\, C_5$ | 5 | yedi tane, @eq:flga-pentagon-identity içinde | 14 | 24 |

Son satır için program ayrıca yalnız $L_4, L_6, L_7, L_{11}$ çizgelerinin 24'ten küçük bir değer aldığını doğrular.
:::

Kontrol, aramayı kullanmaz; bu yüzden arama herhangi bir yuvarlamayı ve herhangi bir tahmini kullanabilir. $m = 7$ ve 3-çizgeler için listeler çok daha uzundur ve kontrolün kendisi dikkatli bir programlama gerektirir. [@jeong2026] kaynağının yazarlarının yaptıklarını söyledikleri gibi, bu işi biçimsel bir ispat asistanı üstlenebilir.

::: check chk:flga-computing
1. Program `Class` içinde neden köşelerin bütün permütasyonlarını değil de yalnızca ilk $k$ köşeyi sabit bırakanları dener?
2. Yok etme, $\begin{pmatrix} 0 & 1 \\ 1 & 5 \end{pmatrix}$ matrisi için hangi cevabı verir ve neden?
3. @alg:flga-products içinde her $S_1, S_2$ küme ikilisiyle birkaç kez karşılaşılır. $m = 5$, $k = 1$, $\ell = 3$ için kaç kez karşılaşılır?
:::
