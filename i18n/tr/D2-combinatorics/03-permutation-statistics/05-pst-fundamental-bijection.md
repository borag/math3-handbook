---
title: Aşımlar ve temel eşleme
source: content/D2-combinatorics/03-permutation-statistics/05-pst-fundamental-bijection.md
source_hash: "6ac702f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki istatistikler $w$'nin tek satırlı gösterimdeki kelimesini okur. Bir aşım ise $w_i$ ile $i$'yi karşılaştırır, yani $w$'yi bir fonksiyon olarak okur. Bu kısım, aşım sayısının dağılımının Euleryen olduğunu gösterir. Araç, Foata'nın bir permütasyonun devirlerini bir kelimeye çeviren bir eşlemesidir ve aynı eşleme devirleri rekorlara götürür.

## Aşımlar

::: definition def:pst-excedance (Aşım)
$w_i > i$ olan bir $i$ yerine $w \in S_n$ permütasyonunun bir **aşım**ı (excedance) denir. $w$'nin aşım sayısını $\operatorname{exc}(w)$ ile gösteririz. $w_i < i$ olan bir $i$ yeri bir [eksiklik]{.idx}tir.
:::

::: lean def:pst-excedance
:::

$w$'nin devirlerinde bir aşım, yukarı çıkan bir $i \to w(i)$ adımıdır, bir eksiklik ise aşağı inen bir adımdır. Uzunluğu $\ell \ge 2$ olan bir devirde en az bir yukarı ve bir aşağı adım vardır, bir sabit noktada ise ikisi de yoktur. $n = 3$ için birim permütasyonun hiç aşımı yoktur, $132$, $213$, $321$ ve $312$ permütasyonlarının birer aşımı vardır, $231$ permütasyonunun ise iki aşımı vardır: $w_1 = 2 > 1$ ve $w_2 = 3 > 2$. Böylece $\operatorname{exc}$ istatistiğinin $S_3$ üzerindeki dağılımı $1, 4, 1$, yani @sec:pst-eulerian kısmındaki $A(3, k)$ satırıdır. Ayrıca $w^{-1}(w_i) = i > w_i$ olduğundan, $i$ ancak ve ancak $w_i$, $w^{-1}$'in bir aşımı ise $w$'nin bir eksikliğidir. Yani $w$'nin eksiklik sayısı $\operatorname{exc}(w^{-1})$'dir.

## Temel eşleme

@thm:cycle-decomposition-unique gereğince $w$, devirlerin sırası ve her devrin ilk elemanı farkıyla, ayrık devirlerin bir çarpımı olarak tek bir biçimde yazılır. Sırayı sabitleyin: her devri en büyük elemanı başta olacak biçimde yazın ve devirleri en büyük elemanlarının artan sırasına göre dizin. Bu, $w$'nin [standart biçim]{.idx}idir. Sonra parantezleri silin. $w$'yi geriye kalan kelimeye götüren $w \mapsto \hat{w}$ dönüşümüne Foata'nın **temel eşleme**si (fundamental bijection) denir [@foata1970].

$w = 3612574$ için devirler $1 \to 3 \to 1$, $5 \to 5$ ve $2 \to 6 \to 7 \to 4 \to 2$'dir. Standart biçim $(3 \; 1)(5)(7 \; 4 \; 2 \; 6)$ olur, dolayısıyla @fig:pst-fundamental içindeki resimdeki gibi $\hat{w} = 3157426$ bulunur.

```go file=examples/D2/permstat/foata.go region=fundamental
for m := 1; m <= len(w); m++ {
    big := true // is m the largest element of its cycle?
    for j := w[m-1]; j != m; j = w[j-1] {
        if j > m {
            big = false
            break
        }
    }
    if big { // write the cycle of m, starting at m
        u = append(u, m)
        for j := w[m-1]; j != m; j = w[j-1] {
            u = append(u, j)
        }
    }
}
```

::: figure fig:pst-fundamental {fig=d2-pst-fundamental width=1.0}
$w = 3612574$ üzerinde temel eşleme. Solda: $w$'nin devirleri, renkli. Sağda: $\hat{w} = 3157426$ kelimesi. Kelimenin rekorları olan 3, 5 ve 7 devirleri başlatır ve her rekorun önündeki bir çizgi kelimeyi yeniden devirlere ayırır.
:::

::: theorem thm:pst-fundamental-bijection (Temel eşleme) {lean="none: needs the standard cycle form, not in Mathlib"}
$w \mapsto \hat{w}$ dönüşümü $S_n$'den $S_n$'ye bir eşlemedir. Her $w \in S_n$ için şu eşitlikler vardır:
$$ \operatorname{cyc}(w) = \operatorname{rec}(\hat{w}), \qquad \operatorname{des}(\hat{w}) = |\{i : w_i < i\}| = \operatorname{exc}(w^{-1}) . $$ {#eq:pst-fundamental}
:::

::: proof
Önce $\hat{w}$'nin rekorlarının devirlerin ilk harfleri olduğunu gösterelim. Bir devrin ilk harfi o devrin en büyüğüdür ve kendinden önceki devirlerin en büyük harflerinden büyüktür. Bu yüzden önündeki bütün harflerden büyüktür ve bir rekordur. Başka herhangi bir harf, kendi devrinin kendinden önce gelen ilk harfinden küçüktür, dolayısıyla rekor değildir. Bu, $\operatorname{cyc}(w) = \operatorname{rec}(\hat{w})$ eşitliğini ispatlar.

Böylece $w$, $u = \hat{w}$ kelimesinden geri okunabilir: $u$'yu her rekordan önce kesin ve her parçayı bir devir olarak okuyun. Tersine, herhangi bir $u \in S_n$ alın ve onu her rekordan önce kesin. Her parça kendi rekoruyla başlar ve bu rekor parçanın öteki harflerinden büyüktür, çünkü daha büyük ilk harf yeni bir rekor olurdu. Parçaların ilk harfleri artar. Yani parçalar tek bir $w$ permütasyonunun standart biçimidir ve $\hat{w} = u$ olur. İki dönüşüm birbirinin tersidir ve $w \mapsto \hat{w}$ bir eşlemedir.

İnişler için $\hat{w}$'nin iki komşu harfine, $a$ ve $b$'ye bakalım. $b$ yeni bir devir başlatıyorsa bir rekordur, yani $a < b$ bir çıkıştır. Bu durumda $a$ kendi devrinin son harfidir, dolayısıyla $w(a)$ o devrin ilk harfidir, yani en büyüğüdür ve $w(a) \ge a$ olur. $a$ ve $b$ aynı devirdeyse $b = w(a)$ olur, dolayısıyla ancak ve ancak $w(a) < a$ ise $a > b$ olur. $\hat{w}$'nin son harfi kendi devrinin son harfidir, yani yine $w(a) \ge a$ olur. Böylece $\hat{w}$'nin inişleri, $w(a) < a$ olan $a$ harflerine birebir karşılık gelir. Son eşitlik yukarıda gösterilmişti.
:::

::: corollary cor:pst-exc-eulerian (Aşımlar ve rekorlar) {lean="none: rests on the fundamental bijection"}
$1 \le k \le n$ için $\operatorname{exc}(w) = k - 1$ olan $w \in S_n$ permütasyonlarının sayısı $A(n, k)$ Euleryen sayısıdır. $\operatorname{rec}(w) = k$ olan $w \in S_n$ permütasyonlarının sayısı $c(n, k)$ Stirling sayısıdır.
:::

::: proof
$w \mapsto w^{-1}$ ve $w \mapsto \hat{w}$ dönüşümleri $S_n$'nin eşlemeleridir. @eq:pst-fundamental gereğince $\operatorname{exc}(w) = k - 1$ olan $w$ sayısı, $k - 1$ eksikliği olan $v = w^{-1}$ sayısıdır. Bu da $\operatorname{des}(u) = k - 1$ olan $u = \hat{v}$ sayısıdır. Bu sayı $A(n, k)$'dir. İkinci iddia, $\operatorname{cyc}(w) = \operatorname{rec}(\hat{w})$ eşitliğinden ve @def:stirling-first tanımından çıkar.
:::

Böylece eşleme @ex:pst-records örneğini, bu kez bir dönüşümle, yeniden ispatlar. $\operatorname{des}$ ve $\operatorname{exc}$ gibi dağılımı Euleryen olan istatistiklere [Euleryen istatistik]{.idx}ler denir. `TestFundamental` testi @eq:pst-fundamental eşitliğini ve ters dönüşümü $n \le 8$ için, `TestEulerian` testi ise $\operatorname{exc}$ istatistiğinin $n \le 9$ için Euleryen olduğunu kontrol eder.

Eşleme iki sayıyı birden korur. @eq:pst-fundamental gereğince, $\operatorname{cyc}(w)$ ile $w$'nin eksiklik sayısından oluşan ikiliyi $\operatorname{rec}(\hat{w})$, $\operatorname{des}(\hat{w})$ ikilisine götürür. Yani bu iki ikilinin $S_n$ üzerindeki ortak dağılımı aynıdır. Her istatistik için ayrı ayrı üreteç polinomlarıyla yapılan iki ispat bunu göstermezdi.

::: check chk:pst-fundamental-bijection
1. $w = 2431$ için $\hat{w}$'yi bulun ve @eq:pst-fundamental eşitliğini kontrol edin.
2. Hangi $w$ permütasyonu için $\hat{w} = 21534$ olur?
:::
