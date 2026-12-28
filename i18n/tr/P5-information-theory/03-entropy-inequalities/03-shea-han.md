---
title: Han eşitsizliği
source: content/P5-information-theory/03-entropy-inequalities/03-shea-han.md
source_hash: "70828ef1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılışta, değişkenlerin üç çifti üçlünün entropisinin iki katını taşıyordu. $n$ değişken için, her seferinde bir değişkeni dışarıda bırakın. O zaman her değişken, daha kısa olan $n$ listenin $n - 1$ tanesindedir.

$X_{[n] \setminus \{i\}}$ yerine $X_{\setminus i}$ yazarız; bu, $X_i$ dışındaki bütün değişkenlerin listesidir.

::: theorem thm:shea-han (Han eşitsizliği) {lean="none: not in Mathlib"}
$n \ge 1$ olsun ve $X_1, \ldots, X_n$ sonlu alfabelerde değer alsın. O zaman
$$ (n - 1) \, H(X_1, \ldots, X_n) \le \sum_{i=1}^n H(X_{\setminus i}) . $$ {#eq:shea-han}
:::

Buna **Han eşitsizliği** (Han's inequality) denir. $n = 1$ için iki taraf da 0'dır. $n = 2$ için bu, alt toplamsallıktır.

::: proof
$i$'yi sabit tutun ve @thm:shea-submodular içindeki madde 2'yi $S = [i]$ ve $T = [n] \setminus \{i\}$ için kullanın. Birleşim $[n]$, kesişim $[i - 1]$ olur, bu yüzden
$$ H(X_{[n]}) + H(X_{[i-1]}) \le H(X_{[i]}) + H(X_{\setminus i}) . $$
Bu $n$ eşitsizliği toplayın. $H(X_{[i]}) - H(X_{[i-1]})$ farkının $i = 1, \ldots, n$ üzerinden toplamı $H(X_{[n]}) - H(X_\emptyset) = H(X_{[n]})$ olur. Dolayısıyla $n H(X_{[n]}) \le H(X_{[n]}) + \sum_i H(X_{\setminus i})$.
:::

::: example ex:shea-han-numbers (Üç bit)
@ex:shea-table içinde üç çiftin her birinin entropisi 1.5'tir ve $2 \cdot 2 \le 4.5$ olur. $X_1$, $X_2$ ve 2 modülüne göre $X_1 + X_2$ bitleri için her çiftin entropisi 2'dir, üçlününki de öyledir. O zaman $2 \cdot 2 \le 6$ olur. Üç bit bağımsız ve hilesizse iki taraf da 6'dır.
:::

## Aynı büyüklükteki bütün kümeler üzerinden ortalamalar

Han eşitsizliği, $n$ büyüklüğündeki kümeleri $n - 1$ büyüklüğündekilerle karşılaştırır. Aynı adım komşu olan herhangi iki büyüklük arasında da işler. $k = 1, \ldots, n$ için şunları tanımlayalım:
$$ h_k = \frac1k \cdot \frac1{\binom nk} \sum_{|S| = k} H(X_S) , \qquad g_k = \frac1k \cdot \frac1{\binom nk} \sum_{|S| = k} H(X_S \mid X_{[n] \setminus S}) . $$ {#eq:shea-averages}
Toplamlar $k$ elemanlı bütün $S \subseteq [n]$ kümeleri üzerindendir. Demek ki $h_k$, $k$ değişkenli rastgele bir kümenin *değişken başına* ortalama entropisidir. $g_k$ sayısı, öteki bütün değişkenler biliniyorken aynı ortalamadır. $k = n$ için bilinecek başka bir şey kalmaz ve $h_n = g_n = \frac1n H(X_1, \ldots, X_n)$ olur.

::: theorem thm:shea-han-averages (Kümeler üzerinden ortalamalar) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ sonlu alfabelerde değer alsın. O zaman
$$ g_1 \le g_2 \le \cdots \le g_n = \frac{H(X_1, \ldots, X_n)}n = h_n \le h_{n-1} \le \cdots \le h_1 . $$
:::

::: proof
$1 \le k < n$ olsun. $k$ büyüklüğündeki kümeleri $k + 1$ büyüklüğündekilerle karşılaştırırız.

*$h_k$ sayıları.* $W$'nin $k + 1$ elemanı olsun. $i \in W$ olan $X_i$ değişkenleri için Han eşitsizliği $k H(X_W) \le \sum_{i \in W} H(X_{W \setminus \{i\}})$ der. Bunu böyle bütün $W$'ler üzerinden toplayın. $k$ büyüklüğündeki bir $S$ kümesi $W \setminus \{i\}$ olarak tam $n - k$ kez, $S$'nin dışındaki her $i$ için bir kez ortaya çıkar. Dolayısıyla
$$ k \sum_{|W| = k+1} H(X_W) \le (n - k) \sum_{|S| = k} H(X_S) . $$
@eq:shea-averages gereğince sol taraf $k (k + 1) \binom n{k+1} h_{k+1}$, sağ taraf $(n - k) \, k \binom nk h_k$ olur. $(k + 1) \binom n{k+1}$ ve $(n - k) \binom nk$ çarpanları eşittir: ikisi de bir $W$ kümesi ile bir $i \in W$ elemanından oluşan çiftleri sayar. Buradan $h_{k+1} \le h_k$ elde edilir.

*$g_k$ sayıları.* $W$'nin $k + 1$ elemanı olsun ve $Z = X_{[n] \setminus W}$ olsun. $i \in W$ için zincir kuralı $H(X_{W \setminus \{i\}} \mid X_i, Z) = H(X_W \mid Z) - H(X_i \mid Z)$ verir. Bunu $i \in W$ üzerinden toplayın. Koşullu alt toplamsallık, @cor:entr-subadditivity sonucunun ardından iki değişken için ifade edilmiştir ve tümevarım onu daha çok değişken için de verir. Bu, $\sum_{i \in W} H(X_i \mid Z) \ge H(X_W \mid Z)$ der. Dolayısıyla
$$ \sum_{i \in W} H(X_{W \setminus \{i\}} \mid X_i, Z) \le (k + 1) H(X_W \mid Z) - H(X_W \mid Z) = k H(X_W \mid Z) . $$
$(X_i, Z)$ koşulu, $W \setminus \{i\}$ dışındaki bütün değişkenlerin listesidir. Bütün $W$'ler üzerinden toplayın ve önceki gibi sayın. Bu, $(n - k) \, k \binom nk g_k \le k (k + 1) \binom n{k+1} g_{k+1}$ ve böylece $g_k \le g_{k+1}$ verir.
:::

::: example ex:shea-averages (İki tablo)
@ex:shea-table için $h_1 = \frac13(0.811 + 1 + 0.811) = 0.874$, $h_2 = \frac12 \cdot 1.5 = 0.75$ ve $h_3 = \frac23 = 0.667$ olur. Yukarıdan, sayılar $H(X_1, X_2, X_3)/3$ değerine iner. Aşağıdan, $g_1 = 2 - 1.5 = 0.5$, $g_2 = \frac12 \cdot \frac13 (1.189 + 1 + 1.189) = 0.563$ ve $g_3 = 0.667$ olur.

@fig:shea-averages dört bitin iki dağılımı için $h_k$ ve $g_k$'yi gösteriyor. İkincisinde üç bit hilesiz ve bağımsızdır, dördüncüsü ise bunların 2 modülüne göre toplamıdır. Dört bitin herhangi üçü bağımsız hilesiz bitler gibi görünür ve $h_k$ sayıları arasında yalnızca $h_4 = 0.75$ onların öyle olmadığını gösterir.
:::

::: figure fig:shea-averages {fig=p5-shea-averages width=1.0 panels=2}
Dört bit için $h_k$ (dolu noktalar) ve $g_k$ (içi boş noktalar) ortalamaları. Solda: $0000$, $0001$, $0011$, $0111$, $1111$ içinden düzgün dağılımlı bir kelime. Sağda: üç bağımsız hilesiz bit ve bunların 2 modülüne göre toplamı. İki resimde de iki çizgi $k = 4$'te, $H(X_1, \ldots, X_4)/4$ değerinde buluşur.
:::

Ortalamalar bir dosya hakkında ne söyler? Bir metni bloklara bölün ve $X_i$, rastgele bir bloğun $i$ numaralı yerindeki harf olsun. $n$ yerin yalnızca rastgele seçilmiş $k$ tanesini saklayabiliyorsanız, ortalama olarak entropinin en az $\frac kn$ kadarlık kısmını saklarsınız, çünkü $k h_k \ge \frac kn H(X_1, \ldots, X_n)$ olur. Rastgele $k$ yeri kaybederseniz, hâlâ elinizde olanlar verildiğinde kaybettiğiniz, ortalama olarak $k g_k \le \frac kn H(X_1, \ldots, X_n)$ olur.

`examples/P5/shearer` içindeki `Averages` fonksiyonu, $H(X_S)$ entropilerinin `h` listesinden $h_k$'yi hesaplar. `SubsetEntropies` fonksiyonu `h`'yi bir dağılımın tablosundan verir; burada `s` sayısının bitleri $S$'nin elemanlarını işaretler.

```go file=examples/P5/shearer/shearer.go region=averages
// Averages returns h_1, ..., h_n: the mean of H(X_S) over the sets S with k
// elements, divided by k. The number h[s] is the entropy of the set s.
func Averages(h []float64) []float64 {
    n := bits.Len(uint(len(h))) - 1
    sum := make([]float64, n+1)
    sets := make([]float64, n+1)
    for s, value := range h {
        k := bits.OnesCount(uint(s))
        sum[k] += value
        sets[k]++
    }
    for k := 1; k <= n; k++ {
        sum[k] /= sets[k] * float64(k)
    }
    return sum[1:]
}
```

::: check chk:shea-han
1. Dört değişken için her $i$'de $H(X_{\setminus i}) = 3$ olur. $H(X_1, \ldots, X_4)$ en çok ne kadar büyük olabilir?
2. $X_1 = X_2$ hilesiz bir bit, $X_3$ ise $X_1$'den bağımsız başka bir hilesiz bit olsun. $h_1, h_2, h_3$ ve $g_1, g_2, g_3$ değerlerini bulun.
3. $h_1 = h_n$ olduğunu varsayalım. Bu, değişkenler hakkında ne söyler?
:::
