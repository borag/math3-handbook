---
title: Hesaplama
source: content/D7-extremal-combinatorics/07-sunflowers/09-sunf-computing.md
source_hash: "1f4ec99d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ayçiçeği bulmak

İçinde kesinlikle bir ayçiçeği olan bir ailede bu ayçiçeğini nasıl buluruz? D4'teki arama (@alg:kkc-sunflower) başlangıç olarak bütün ikilileri dener ve her zaman doğru cevabı verir, ama süresi eleman sayısının $r$'inci kuvveti gibi büyür. Erdős ve Rado'nun ispatı, büyük aileler için hızlı bir yöntem verir.

::: algorithm alg:sunf-find (Büyük bir ailede bir ayçiçeği)
Girdi: $w$-kümelerden oluşan sonlu bir $\mathcal{F}$ ailesi ve bir $r \ge 2$ sayısı. $K = \emptyset$ ile başlayın.

1. $\mathcal{F}$ boşsa ya da $\mathcal{F} = \{\emptyset\}$ ise sonuç vermeden durun.
2. $\mathcal{F}$ üzerinden bir kez geçin ve ikişer ikişer ayrık elemanlar toplayın: bir eleman, daha önce alınan bütün elemanlardan ayrıksa onu alın. Alınan elemanların birleşimi $U$ olsun.
3. En az $r$ eleman alındıysa bunların $r$ tanesine $K$'yi ekleyin. Bunlar, çekirdeği $K$ olan bir ayçiçeğidir. Durun.
4. En çok sayıda elemanın içinde bulunan bir $x \in U$ noktası bulun. $\mathcal{F}$'nin yerine $\{x\}$ kümesinin bağını koyun ve $x$'i $K$'ye ekleyin. Adım 1'e gidin.
:::

Adım 3'ün sonucu doğrudur: kümeler, $K$'nin bağının ikişer ikişer ayrık elemanlarıdır, bu yüzden $K$ ile birlikte ilk ailede bir ayçiçeği oluştururlar. Her tur elemanların büyüklüğünü 1 azaltır, bu yüzden en çok $w + 1$ tur vardır. Bir tur, ayrık elemanlar için bir geçiş, $U$'nun en çok $(r-1)w$ noktasının sayımları için de bir geçiş gerektirir. Kümeler makine kelimeleri olarak tutulduğunda ve $m$ eleman olduğunda süre en çok $r w^2 m$ mertebesindedir.

::: proposition prop:sunf-find (Aramanın başarılı olduğu durum)
$\lvert \mathcal{F} \rvert > w! \, (r-1)^w$ ise @alg:sunf-find, $r$ taç yapraklı bir ayçiçeği bulur.
:::

::: proof
$w$ üzerinde tümevarım kullanırız. $w = 0$ için birden fazla elemanı olan bir aile yoktur. $w \ge 1$ olsun ve adım 2'nin en çok $r - 1$ eleman aldığını varsayalım. O zaman $1 \le \lvert U \rvert \le (r-1) w$ olur. $\mathcal{F}$'nin her elemanı $U$ ile kesişir, çünkü aksi hâlde adım 2 onu alırdı. Dolayısıyla bir $x \in U$ noktası en az $\frac{\lvert \mathcal{F} \rvert}{(r-1)w} > (w-1)! \, (r-1)^{w-1}$ elemanın içinde bulunur. $\{x\}$ kümesinin bağı $(w-1)$-düzgündür ve bu kadar çok elemanı vardır. Tümevarım gereğince arama onun içinde bir ayçiçeği bulur.
:::

Program çekirdeği `kernel` değişkeninde tutar ve her turda `fam` ailesini küçültür.

```go file=examples/D7/sunflowers/sunflowers.go region=find
kernel := Set(0)
for len(fam) > 0 {
    var flower []Set // pairwise disjoint members, none can be added
    var union Set
    for _, a := range fam {
        if a&union == 0 {
            flower, union = append(flower, a), union|a
        }
    }
    if len(flower) >= r {
        for i := range flower {
            flower[i] |= kernel
        }
        return flower[:r]
    }
    if union == 0 { // the family is {empty set}
        return nil
    }
    x, best := Set(0), 0
    for u := union; u != 0; u &= u - 1 { // the most popular point of the union
        p, count := u&-u, 0
        for _, a := range fam {
            if a&p != 0 {
                count++
            }
        }
        if count > best {
            x, best = p, count
        }
    }
    var link []Set
    for _, a := range fam {
        if a&x != 0 {
            link = append(link, a&^x)
        }
    }
    fam, kernel = link, kernel|x
}
```

Bir testte, $[8]$ içindeki 56 üçlüden rastgele $3! \cdot 2^3 + 1 = 49$ tanesini 200 kez alırız ve program, olması gerektiği gibi, her zaman üç taç yaprağı bulur.

::: pitfall pit:sunf-greedy (Sonuç çıkmaması ayçiçeği olmadığı anlamına gelmez)
$r = 3$ olsun ve programa $23$, $12$, $34$, $56$ ikililerini bu sırayla verin. Program $23$ ve $56$ ikililerini alır, başka hiçbir ikiliyi almaz. Sonra 2 ya da 3 noktasının bağına geçer. Bu bağın yalnızca iki elemanı vardır ve bu, üç taç yaprağı için çok azdır. Böylece program sonuç vermeden biter. Ama $12$, $34$, $56$ ikişer ikişer ayrıktır. Yalnızca @prop:sunf-find içindeki sınır bir güvence verir. Küçük bir aile için tam aramayı kullanın.
:::

## En büyük aileler

Küçük taban kümeleri için bir program, ayçiçeği içermeyen en büyük aileleri bulabilir. Program kümeleri birbiri ardına ele alır ve her birinin ailede olup olmadığına karar verir. Yeni küme bir ayçiçeğini tamamlıyorsa ya da kalan kümeler rekora ulaşamıyorsa geri döner.

```go file=examples/D7/sunflowers/sunflowers.go region=largest
var fam []Set
var try func(rest []Set)
try = func(rest []Set) {
    if len(fam)+len(rest) < len(best) {
        return // not even all other sets would reach the record
    }
    if len(rest) == 0 {
        if len(fam) > len(best) {
            best, count = slices.Clone(fam), 0
        }
        count++
        return
    }
    if !closes(fam, rest[0], r) {
        fam = append(fam, rest[0])
        try(rest[1:])
        fam = fam[:len(fam)-1]
    }
    try(rest[1:])
}
try(pool)
```

`closes(fam, a, r)` fonksiyonu, `a` kümesinin `fam` içindeki $r - 1$ kümeyle bir ayçiçeği oluşturup oluşturmadığını söyler. Program en büyük ailelerin sayısını da bulur. Üç taç yaprağı için şu sonuçları verir:

| Elemanlar | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ | $n = 7$ |
| --- | --- | --- | --- | --- | --- |
| $[n]$ içindeki ikililer | 3 | 4 | 5 | 6 | 6 |
| $[n]$ içindeki üçlüler | 1 | 4 | 6 | alıştırma | |
| $[n]$ kümesinin bütün alt kümeleri | 5 | 8 | | | |

$n = 4$ ve $n = 5$ için bütün noktalardan geçen bir döngü, $n = 6$ ve $n = 7$ için iki üçgen en iyisidir. Süre hızlı büyür, çünkü ailelerin sayısı kümelerin sayısına göre üsteldir.

## Birleşime kapalı aileler

$[4]$ kümesinin alt kümelerinden oluşan, $\emptyset$ kümesini ve boş olmayan bir kümeyi içeren 2479 birleşime kapalı aile vardır. Program bunların hepsini test eder ve her birinde, sanının söylediği gibi, bir noktanın sıklığı en az $\frac 12$ olur. $\emptyset$ kümesini içermeyen bir aile, $\emptyset$ eklendiğinde birleşime kapalı kalır ve bu ekleme sıklıkları yalnızca düşürür.

Sonraki tablo, $[12]$ kümesinin 8 rastgele alt kümesinin kapanışları içindir: bu alt kümelerin bir ya da daha fazlasının bütün birleşimleri. Her nokta 8 kümenin her birinde $p$ olasılıkla, bağımsız olarak bulunur. Her $p$ için, $\{\emptyset\}$ olanlar dışarıda bırakılarak, 1000 rastgele kapanış vardır. “Tepe” sözcüğü, kapanıştaki en büyük sıklığın yerine geçer.

| $p$ | ortalama eleman sayısı | tepe ortalaması | en küçük tepe |
| --- | --- | --- | --- |
| 0.05 | 12.8 | 0.557 | 0.500 |
| 0.10 | 35.6 | 0.676 | 0.500 |
| 0.20 | 64.5 | 0.806 | 0.500 |
| 0.30 | 64.7 | 0.877 | 0.675 |
| 0.50 | 40.5 | 0.938 | 0.828 |

Rastgele kapanışlar, 8 kümenin neredeyse ayrık olduğu durum dışında, $\frac 12$ değerinin çok üstündedir. Böyle deneyler sanıyı karara bağlayamaz.

::: check chk:sunf-computing
1. @alg:sunf-find algoritmasını $r = 3$ için $12$, $13$, $14$, $25$ ailesi üzerinde elle çalıştırın. Hangi $x$'i seçer?
2. `Largest` programı, o ana kadar seçilen kümeler ile kalan bütün kümelerin toplam sayısı rekordan azsa bir dalı durdurur. Sayılar eşit olduğunda neden durdurmaz?
3. 8 kümenin kapanışının en çok kaç elemanı olabilir? Tablodaki ortalama $p = 0.5$ için neden bundan bu kadar küçüktür?
:::
