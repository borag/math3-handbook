---
title: "Bir yol ne kadar pürüzlüdür"
source: content/P4-stochastic-processes/11-brownian-paths/01-bpth-opening.md
source_hash: "98ad8ed0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$B$, @def:brown-brownian tanımındaki gibi bir Brown hareketi olsun. $0 < h \le 1$ için, birim aralıkta $h$ süresi boyunca en büyük artıma bakın:
$$ M(h) = \max_{0 \le t \le 1 - h} \lvert B_{t+h} - B_t \rvert . $$
Sabit tutulan tek bir artımın dağılımı $N(0, h)$'dir, dolayısıyla büyüklüğü $\sqrt h$'dir. Maksimum çok sayıda artım üzerinden alınır ve daha büyüktür. @alg:bpth-modulus onu simüle edilmiş bir yolun ızgarasında bulur.

::: algorithm alg:bpth-modulus (Bir yolun en büyük artımları)
```go file=examples/P4/bmpaths/bmpaths.go region=modulus
// Largest takes a path on a grid and returns the largest |B(t+h) - B(t)| over
// the grid times t, where h is w steps of the grid.
func Largest(b []float64, w int) float64 {
    top := 0.0
    for k := w; k < len(b); k++ {
        top = max(top, math.Abs(b[k]-b[k-w]))
    }
    return top
}

// LargestIncrements takes a path at the times k/2^n. It returns the largest
// increments for h = 2^-j with j = 0, ..., n.
func LargestIncrements(b []float64) []float64 {
    var out []float64
    for w := len(b) - 1; w >= 1; w /= 2 {
        out = append(out, Largest(b, w))
    }
    return out
}

// Levy returns sqrt(2 h log(1/h)).
func Levy(h float64) float64 { return math.Sqrt(2 * h * math.Log(1/h)) }
```
:::

::: lean alg:bpth-modulus
:::

Tablo, Go tohumu $1$ ile, $2^{20}$ adımlı, simüle edilmiş tek bir yolu gösterir. Maksimum yalnızca $t$ ızgara anları üzerindendir.

| $h$ | $M(h)$ | $M(h) / \sqrt h$ | $\sqrt{2 \log(1/h)}$ | son ikisinin oranı |
| --- | --- | --- | --- | --- |
| $2^{-4}$ | $0.97398$ | $3.896$ | $2.355$ | $1.654$ |
| $2^{-8}$ | $0.21252$ | $3.400$ | $3.330$ | $1.021$ |
| $2^{-12}$ | $0.06699$ | $4.287$ | $4.079$ | $1.051$ |
| $2^{-16}$ | $0.01945$ | $4.978$ | $4.710$ | $1.057$ |
| $2^{-20}$ | $0.00480$ | $4.915$ | $5.266$ | $0.933$ |

Üçüncü sütun bir değere oturmaz: en büyük artım $\sqrt h$ büyüklüğünde değildir. Dördüncü sütun bir tahmindir. $1/h$ tane ayrık artım vardır ve $n$ bağımsız $N(0, 1)$ değişkeninin en büyüğü $\sqrt{2 \log n}$'nin yakınındadır. $h = 2^{-8}$'den itibaren son sütun $1$'in yakınında kalır. Son satırda maksimum yalnızca $2^{20}$ ayrık adım üzerinden alınır, dolayısıyla iki ızgara anı arasında başlayan artımları kaçırır.

Bölüm üç soru sorar.

1. *Küçük ölçekler.* $M(h) / \sqrt{2 h \log(1/h)}$, hemen hemen her yol için, bütün küçük $h$'lerde $1$'e yakın mıdır? @sec:bpth-modulus evet yanıtını verir.
2. *Büyük zamanlar.* $B_t$'nin büyüklüğü, sabit tutulan tek bir $t$ anında $\sqrt t$'dir. Yol boyunca ne kadar büyür? @sec:bpth-lil, $\sqrt{2 t \log \log t}$ sınırını bulur ve zaman terslemesi bunu yolun sabit tutulan bir an yakınındaki büyüklüğüne çevirir.
3. *Biçim.* Yol nerede yükselir, nerede döner ve nerede sıfır olur? Sonraki kısımlar monotonluk aralıklarını, yerel maksimumları, artış noktalarını ve sıfırları ele alır.

Her cevap hemen hemen kesin olarak geçerlidir: özelliği taşımayan yollar, olasılığı $0$ olan bir olayda bulunur. Sabit tutulan tek bir $t$ anında tek bir olasılık karar verir. Bütün anlar için birden, $t$'ye bağlı olmayan tek bir sıfır olasılıklı olay gerekir, oysa sayılamaz sayıda an vardır. Bu bölümdeki işin çoğu bu adıma gider ve @fig:bpth-map içindeki resim sonuçların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:bpth-map {fig=p4-bpth-map width=1.0}
Bölümün planı. Kısım 11.2'nin 0-1 yasası, sıfırlar ve maksimumlar üzerine sonuçları verir. Kısım 11.3 ve 11.4'ün iki kesin sınırı Gauss kuyruklarını ve Borel-Cantelli lemmalarını kullanır.
:::

@sec:bpth-modulus kısmından itibaren $B_0 = 0$ olduğunu ve yolun her $\omega$ için sürekli olduğunu varsayarız. Bu, sıfır olasılıklı bir olay üzerinde geçerli değilse, oradaki yolun yerine $0$ sabitini koyun. Bu, hemen hemen her yol hakkındaki hiçbir ifadeyi değiştirmez.

::: check chk:bpth-opening
1. $h = 1$ için $M(h) / \sqrt h$'nin dağılımı nedir?
2. $c^{-1/2} B_{ct}$ ölçeklemesini kullanarak $[0, T]$'de $h$ süresi boyunca en büyük artımı $M(h/T)$ cinsinden ifade edin.
3. Bütün $t$'ler üzerinden maksimum neden en az ızgara anları üzerinden maksimum kadar büyüktür?
:::
