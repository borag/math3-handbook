---
title: "Hesaplama"
source: content/N13-harmonic-analysis/09-weights/09-hwt-computing.md
source_hash: "5d8327f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tablonun karakteristiği

Bu kısımda boyut $1$'dir. Bir program $w$'yi ve $v = w^{-1/(p-1)}$'i, bir aralığın $m$ eşit hücresi üzerindeki ortalamalarından bilir.

::: algorithm alg:hwt-characteristic (Bir tablonun karakteristiği)
Girdi: $m$ eşit hücre üzerinde $w$'nin $w_0, \dots, w_{m-1}$ ve $v$'nin $v_0, \dots, v_{m-1}$ ortalamaları ve $p > 1$.

1. Her $i$ ilk hücresi için $j$ son hücresi $i$'den $m - 1$'e gitsin.
2. $w_i, \dots, w_j$'nin ve $v_i, \dots, v_j$'nin toplamlarını tutun. Her adım her toplama bir sayı ekler.
3. Toplamları $j - i + 1$'e bölün ve ($w$'nin ortalaması)($v$'nin ortalaması$)^{p-1}$'i hesaplayın. Sonuç en büyük değerdir.
:::

```go file=examples/N13/weights/weights.go region=characteristic
for i := range w {
    sumW, sumV := 0.0, 0.0
    for j := i; j < len(w); j++ {
        sumW += w[j]
        sumV += v[j]
        cells := float64(j - i + 1)
        c := sumW / cells * math.Pow(sumV/cells, p-1)
        if c > best {
            best, from, to = c, i, j
        }
    }
}
return best, from, to
```

Maliyet, bütün $\frac12 m(m+1)$ aralık için, $O(m^2)$'dir. Sonuç $[w]_{A_p}$ için bir alt sınırdır ve her hücreyi eşit parçalara böldüğümüzde azalamaz. $[0, 1]$ üzerinde $|x|^{1/2}$ için program $\frac43$ bulur, $2000$ hücreyle $[-1, 1]$ üzerinde ise $1.500000$ bulur. Orada en iyi aralıklardan biri $[-0.070, 0.975]$'tir ve iki parçasının oranı @ex:hwt-half örneğindeki gibi $0.0718$'dir. $t = 9$ ile sıçrama ağırlığı için $\frac{100}{36} = 2.778$ bulur.

Sonlu bir tablo $w \in A_p$ olduğunu hiçbir zaman göstermez, çünkü $[w]_{A_p}$ bütün büyüklükler üzerinden bir supremumdur. $|x|$ ve $p = 2$ için $\frac{1}{|x|}$'in ilk hücre üzerindeki ortalaması sonsuzdur. Ortalamaların yerine orta noktalardaki değerlerle program sonlu sayılar bulur ve bunlar $\log m$ gibi büyür.

## $A_1$'de bir majorant

::: algorithm alg:hwt-algorithm (Bir tablo için Rubio de Francia algoritması)
Girdi: bir $h \ge 0$ tablosu, tablolar üzerinde $\lVert Sh \rVert_2 \le B \lVert h \rVert_2$ olan alt doğrusal bir $S$ operatörü ve terimlerin $N$ sayısı.

1. $g = h$ ve $h$ terimiyle başlayın.
2. $N$ kez yineleyin: terimin yerine $\frac{1}{2B} S(\text{terim})$ koyun ve bunu $g$'ye ekleyin.
:::

```go file=examples/N13/weights/weights.go region=algorithm
g := append([]float64(nil), h...)
term := h
for k := 1; k <= terms; k++ {
    term = s(term)
    for i := range term {
        term[i] /= 2 * b
        g[i] += term[i]
    }
}
return g
```

$S$ olarak tablonun maksimal fonksiyonunu alırız: $(Mh)_i$, $h$'nin $i$ hücresini içeren hücre blokları üzerindeki en büyük ortalamasıdır. Sonlu çoklukta aralığın birleşimi, bunlardan, her noktayı en çok iki kez örten bazılarının birleşimidir. Demek ki $h$'nin $\{Mh > \alpha\}$ üzerindeki toplamı, en az $\frac\alpha2$ ile bu kümedeki hücrelerin sayısının çarpımıdır. @thm:hmx-dyadic teoreminin ispatındaki gibi bu $\lVert Mh \rVert_2 \le 2 \cdot 2 \lVert h \rVert_2$ verir ve $B = 4$ alırız. $Mh \le \max h$ olduğundan $k$'inci terim en çok $8^{-k} \max h$'dir. Demek ki $N = 20$ terim, yuvarlama farkıyla, @lem:hwt-algorithm lemmasını verir.

$256$ hücreli $20$ rastgele tablo için test $h \le g$, $\lVert g \rVert_2 \le 1.2 \lVert h \rVert_2$ ve $Mg \le 8g$ bulur.

## Normlar nasıl büyür

Doğru üzerinde $w = |x|^a$, $p = 2$ ve $|a| < 1$ için, dyadik aralıklar üzerindeki ortalamaların en büyük çarpımı $[0, 1)$ üzerindekidir ve bu $\frac{1}{1 - a^2}$'dir. Program $M_d$'nin $L^2(w)$ üzerindeki normu için alt sınırlar hesaplar. $0 \le j < 1500$ olmak üzere $[2^{-j-1}, 2^{-j})$ aralıklarında sabit olan fonksiyonları kullanır. $M_d$'nin yerine her noktada en iyi aralığı kullanan doğrusal operatörü koyar, kuvvet yönteminin bir adımını yapar ve bunu yineler.

| $a$ | $0.5$ | $0.8$ | $0.9$ | $0.95$ | $-0.5$ | $-0.9$ | $-0.95$ |
|---|---|---|---|---|---|---|---|
| $\frac{1}{1 - a^2}$ | $1.333$ | $2.778$ | $5.263$ | $10.256$ | $1.333$ | $5.263$ | $10.256$ |
| $M_d$'nin normu | $3.142$ | $7.463$ | $14.65$ | $28.91$ | $1.394$ | $2.351$ | $3.213$ |

Bunlar @fig:hwt-growth içindeki noktalardır. $a = 0.95$'te norm karakteristiğin $2.8$ katıdır. $a > 0$ için sayılar $\frac{1}{2 - 2^{(a+1)/2}}$ formülüne uyar ve bu formülle bu oran $a \to 1$ için $\frac{2}{\log 2} = 2.89$'a yakınsar. @thm:hwt-buckley dyadik küpler için $4$ katına izin verir. $a \to -1$ için aynı karakteristik çok daha küçük, karekök gibi büyüyen bir norm verir. Demek ki $[w]_{A_2}$ bütün $A_2$ sınıfı için en iyi sınırı verir, ama bunu ağırlıkların hepsi için ayrı ayrı yapmaz: bazıları için vermez.

Hilbert dönüşümü için @exr:hwt-compute-hilbert alıştırmasına bakın. Orada, dualite gereğince, $a$ ve $-a$ için norm aynıdır.

::: check chk:hwt-computing
1. $p = 2$ ve her hücrede $v = \frac1w$ olan $w = 1, 4$ tablosu için @alg:hwt-characteristic algoritmasının sonucunu elle hesaplayın.
2. Her hücre eşit parçalara bölündüğünde @alg:hwt-characteristic algoritmasının sonucu neden azalamaz?
3. @alg:hwt-algorithm algoritmasında $B$, $S$'nin normundan çok daha büyük seçilirse ne olur?
:::
