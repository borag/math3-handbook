---
title: "Silmeyle Ramsey sayıları"
source: content/D4-probabilistic-method/02-alterations/01-altr-opening.md
source_hash: "47b056e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_n$'nin her ayrıtını, öteki ayrıtlardan bağımsız olarak, her renk $1/2$ olasılıkla seçilmek üzere kırmızıya ya da maviye boyayın. Erdős'ün $k \ge 3$ için $R(k, k) > 2^{k/2}$ ispatı (@thm:erdos-lower-bound), [[monochromatic|tek renkli]] $K_k$ kopyalarının beklenen sayısının 1'den küçük olmasını ister. Şimdi daha büyük bir beklenen değere izin veriyor ve boyamayı onarıyoruz.

::: theorem thm:altr-ramsey-deletion (Silmeyle Ramsey sayıları) {lean="none: Ramsey numbers are not in Mathlib; the deletion proof needs a mean over colorings and a deletion step"}
Bütün $n \ge 1$ ve $k \ge 2$ tam sayıları için
$$ R(k, k) > n - \binom{n}{k} 2^{1 - \binom{k}{2}} . $$ {#eq:altr-ramsey-deletion}
:::

::: proof
$K_n$'nin rastgele boyamasını alın. $k$ köşeli bir $S$ kümesi için $X_S$, $S$'nin içindeki bütün ayrıtların aynı renkte olması olayının [[indicator-variable|göstergesi]] olsun. $S$ kümesinin içinde $\binom{k}{2}$ ayrıt vardır. Bunlar $2^{-\binom{k}{2}}$ olasılıkla hep kırmızı, aynı olasılıkla da hep mavidir, dolayısıyla $\mathbb{E}[X_S] = 2^{1 - \binom{k}{2}}$. $X$, bütün $k$-kümeler üzerinden $X_S$'lerin toplamı olsun. Beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gereğince
$$ \mathbb{E}[X] = \binom{n}{k} 2^{1 - \binom{k}{2}} . $$
Bir rastgele değişken pozitif olasılıkla beklenen değerinden büyük olmayan bir değer alır, bu yüzden $X \le \mathbb{E}[X]$ olan bir boyama sabitleyebiliriz.

Şimdi bu boyamanın her tek renkli $k$-kümesinden bir köşe çıkarın. En çok $X$ köşe gider, dolayısıyla en az $n - X$ köşe kalır. Her tek renkli $k$-küme bir köşe kaybetmiştir, bu yüzden kalan köşeler üzerindeki tam çizgenin boyamasında tek renkli $K_k$ yoktur. $R(k, k)$'nin tanımı gereğince bu, $R(k, k) > n - X \ge n - \mathbb{E}[X]$ verir.
:::

İspatın iki adımı vardır. Birincisi, rastgele bir nesnenin beklenen değer olarak az sayıda kötü parçası vardır. İkincisi, rastgele seçimden sonraki bir değişiklik kötü parçaları kaldırır ve beklenen değer bu değişikliğin bedelini sınırlar. Bu yönteme **silme yöntemi** (deletion method) ya da [düzeltme yöntemi]{.idx} denir.

## Sınır ne kadar büyüktür?

@eq:altr-ramsey-deletion eşitsizliğinin sağ tarafı küçük $n$ için neredeyse $n$'dir, büyük $n$ için ise negatiftir. @fig:altr-ramsey-bound fonksiyonu $k = 10$ için gösteriyor.

::: figure fig:altr-ramsey-bound {fig=d4-altr-ramsey-bound width=1}
@thm:altr-ramsey-deletion teoreminin $k = 10$ için verdiği $n - \binom{n}{10} 2^{-44}$ sınırı. En büyük değeri $n = 127$'de $115.1$'dir. Kesikli çizgi, tek renkli $K_{10}$'ların beklenen sayısının 1'den küçük olduğu en büyük $n$ olan $n = 100$'ü işaretler.
:::

::: example ex:altr-ramsey-k10 ($k = 10$ durumu)
$k = 10$ için tek renkli $K_{10}$'ların beklenen sayısı $\binom{n}{10} 2^{-44}$'tür. Bu, $n = 100$ için $0.98$'dir, $n = 101$ için 1'den büyüktür; bu yüzden birinci moment yöntemi $R(10, 10) > 100$ verir. @thm:altr-ramsey-deletion teoreminin sınırı $n = 127$'de en büyüktür. Orada beklenen değer $11.9$, sınır ise $127 - 11.9 = 115.1$'dir. Demek ki $R(10, 10) \ge 116$. $K_{127}$'nin rastgele bir boyamasında kötü kümelerin beklenen sayısı yaklaşık 12'dir. Silme yaklaşık 12 köşe çıkarır ve fazladan 27 köşe bunun bedelini fazlasıyla karşılar. Erdős'ün $2^{k/2}$ sınırı yalnızca $R(10, 10) > 32$ verir.
:::

Büyük $k$ için en iyi $n$, birinci moment yönteminin sınırının $\sqrt{2}$ katı olan bir sınır verir.

::: corollary cor:altr-ramsey-asymptotic (Sınırın mertebesi) {lean="none: an asymptotic bound that rests on thm:altr-ramsey-deletion"}
$k \to \infty$ iken
$$ R(k, k) > (1 + o(1)) \frac{k \, 2^{k/2}}{e} . $$
:::

::: proof
$k \ge 3$ olsun ve $n_0 > 0$ şu gerçek sayı olsun:
$$ n_0^{k - 1} = (k - 1)! \, 2^{\binom{k}{2} - 1} . $$ {#eq:altr-n0}
$\binom{n}{k} \le n^k / k!$ olduğundan @eq:altr-ramsey-deletion içindeki beklenen değer en çok $n^k 2^{1 - \binom{k}{2}} / k!$'dir. Bu, $n$ ile büyür ve @eq:altr-n0 gereğince $n = n_0$'da $n_0 / k$'ye eşittir. $n = \lfloor n_0 \rfloor$ alın. O zaman beklenen değer en çok $n_0 / k$'dir ve @thm:altr-ramsey-deletion şunu verir:
$$ R(k, k) > n - \frac{n_0}{k} \ge n_0 \left( 1 - \frac{1}{k} \right) - 1 . $$
$e^m = \sum_j m^j / j!$ serisinin $m^m / m!$ terimi vardır, dolayısıyla $m! \ge (m / e)^m$. $m = k - 1$ ve $\binom{k}{2} - 1 = (k - 1) k / 2 - 1$ ile @eq:altr-n0 şunu verir:
$$ n_0 \ge \frac{k - 1}{e} \, 2^{k/2} \, 2^{-1/(k - 1)} . $$
$(k - 1)(1 - 1/k)/k$ ve $2^{-1/(k - 1)}$'in ikisi de 1'e, $1 / (k \, 2^{k/2})$ ise 0'a yakınsar. Demek ki $R(k, k) > (1 + o(1)) k \, 2^{k/2} / e$.
:::

Birinci moment yöntemi 1'den küçük bir beklenen değer ister. Bölüm 1 bunun $R(k, k) > (1 + o(1)) k \, 2^{k/2} / (e \sqrt{2})$ verdiğini gösterir. Silme $\sqrt{2}$ çarpanını kazandırır, Bölüm 5'in yerel lemması da ikinci bir $\sqrt{2}$ çarpanı kazandırır. Bugün bilinen hiçbir yöntem üstel terimin $\sqrt{2}$ tabanını iyileştirmez.

## Bir program olarak onarım

İspat bir programa dönüşür. Program rastgele boyar, tek renkli $k$-kümeleri listeler ve hâlâ bütün köşeleri duran her kümeden bir köşe çıkarır.

::: algorithm alg:altr-ramsey-repair (Rastgele bir boyamanın onarılması)
1. $K_n$'nin her ayrıtını birbirinden bağımsız olarak, her biri $1/2$ olasılıkla kırmızıya ya da maviye boyayın
2. sözlük sırasıyla her $S$ $k$-kümesi için: $S$ tek renkliyse ve $S$'nin hiçbir köşesi çıkarılmamışsa $S$'nin en büyük köşesini çıkarın
3. çıkarılmamış köşeleri döndürün
:::

`examples/D4/deletion` içindeki `RamseyRepair` programı bu adımları izler. Bütün $\binom{n}{k}$ kümeyi test eder, bu yüzden küçük $k$ için uygundur.

```go file=examples/D4/deletion/deletion.go region=ramsey-repair
color = RandomColoring(n, rng)
deleted := make([]bool, n)
subsets(n, k, func(s []int) {
    if !Monochromatic(color, s) {
        return
    }
    bad++
    for _, v := range s {
        if deleted[v] {
            return // this k-set has lost a vertex already
        }
    }
    deleted[s[k-1]] = true
})
for v := 0; v < n; v++ {
    if !deleted[v] {
        kept = append(kept, v)
    }
}
return color, kept, bad
```

Programın testi, $n = 10$ ve $k = 4$ ile on tohumu kontrol eder; burada @thm:altr-ramsey-deletion teoreminin $10 - 210/32 \approx 3.4$ sınırı pozitiftir. Her seferinde tutulan köşeler tek renkli $K_4$ oluşturmaz ve en az $n - X$ köşe tutulur.

::: check chk:altr-opening
1. İspat neden $X = 0$ olan bir boyama değil de $X \le \mathbb{E}[X]$ olan bir boyama sabitliyor?
2. Tek renkli iki $k$-kümenin ortak bir köşesi var. Onarım adımı onlar için kaç köşe çıkarmalıdır?
3. $k = 4$ için $n - \binom{n}{4} / 32$'yi en büyük yapan $n$'yi ve bunun $R(4, 4)$ için verdiği sınırı bulun.
:::
