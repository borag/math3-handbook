---
title: "Parçaları hesaplamak"
source: content/N16-ergodic-theory/10-ergodic-decomposition/09-edc-computing.md
source_hash: "9f5d5321"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ sonlu olsun ve $T : X \to X$ bir $\mu$ olasılık ölçüsünü korusun. Poincaré teoremi (@thm:prc-poincare) gereğince, ağırlığı pozitif olan her $x$ noktası kendisine geri gelir. Demek ki bir döngü üzerindedir. $\mu(\{Tx\}) \ge \mu(\{x\})$ olduğundan döngünün bütün noktalarının ağırlığı aynıdır. Demek ki ergodik parçalar döngüler üzerindeki düzgün ölçülerdir ve bir program onları bir tek geçişte bulur.

::: algorithm alg:edc-components (Sonlu bir sistemin ergodik parçaları)
*Girdi:* $\{0, \dots, n - 1\}$'in bir $T$ dönüşümü ve $T$'nin koruduğu $w$ ağırlıkları. *Çıktı:* ağırlığı pozitif olan her noktanın parçası ve parçaların büyüklükleri.

1. Hiçbir noktanın parçası yoktur. $x = 0, 1, \dots, n - 1$ noktalarını sırayla gezin ve $w(x) > 0$ olan ve henüz parçası olmayan her $x$ için 2. adımı yapın.
2. Yeni bir parça açın. $x, Tx, T^2x, \dots$ noktalarını izleyin ve sonraki noktanın bir parçası oluncaya kadar her noktayı bu parçaya koyun. Bu sonraki nokta $x$'tir.
:::

```go file=examples/N16/decomposition/decomposition.go region=components
// Components returns the ergodic parts of the map t of {0, ..., n-1} that
// keeps the weights w. part[x] is the number of the part of x, or -1 if
// w[x] = 0, and size[p] is the number of points of the part p.
func Components(t []int, w []float64) (part, size []int) {
    part = make([]int, len(t))
    for x := range part {
        part[x] = -1
    }
    for x := range t {
        if w[x] == 0 || part[x] >= 0 {
            continue
        }
        p := len(size)
        size = append(size, 0)
        for y := x; part[y] < 0; y = t[y] {
            part[y] = p
            size[p]++
        }
    }
    return part, size
}
```

::: example ex:edc-cat-five (25 nokta üzerinde kedi dönüşümü)
$A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, $5$ modülündeki ikililer üzerinde etki etsin. $t^2 - 3t + 1$ karakteristik polinomu $5$ modülünde $(t + 1)^2$'dir. Demek ki $M^2 = 0$ ile $A = -(I + M)$ ve $A^n = (-1)^n (I + nM)$'dir. $Mv = 0$ denklemi, $v = (1, 2)$'nin katları olan beş nokta için sağlanır. Orada $A = -1$'dir, dolayısıyla $0$ sabit noktasını ve uzunluğu $2$ olan iki döngüyü elde ederiz. Öbür $20$ nokta için $A^n v = v$, $5$'in böldüğü bir $n$ çift sayısını gerektirir. Bunlar uzunluğu $10$ olan iki döngü oluşturur (@fig:edc-components). Demek ki $\mu$, ağırlıkları $\frac1{25}, \frac2{25}, \frac2{25}, \frac{10}{25}, \frac{10}{25}$ olan beş ergodik parçanın ortalamasıdır.
:::

::: figure fig:edc-components {fig=n16-edc-components width=0.55}
$5 \times 5$ ızgara üzerinde kedi dönüşümü. Aynı işaretli noktalar aynı döngü üzerindedir. Uzunluklar $1, 2, 2, 10, 10$'dur.
:::

Kare üzerindeki bir ölçü için kestirim yapabiliriz. $\mathcal{Y}$ birinci koordinatın σ-cebiri olsun. Kareyi dar düşey şeritlere kesin. $x$'in şeridindeki noktaların histogramı $\mu_x$'in bir kestirimidir. İki hatası vardır. Bir şeritte $n$ nokta varsa, olasılığı $p$ olan bir hücredeki noktaların oranının standart sapması $\sqrt{p(1 - p) / n}$'dir. Ayrıca şerit, bütün doğrularının $\mu_{x'}$ ölçülerini karıştırır.

@fig:edc-histogram bunu, @ex:edc-density örneğindeki $x + y$ yoğunluğunun $10^5$ noktası için, on şerit ve on hücreyle gösterir. Bu yoğunluk için bir şerit üzerindeki dağılım tam olarak ortadaki doğrusunun koşullu ölçüsüdür, dolayısıyla yalnızca birinci hatayı görürüz.

::: figure fig:edc-histogram {fig=n16-edc-histogram width=0.95 panels=2}
$x + y$ yoğunluğunun $10^5$ noktasından, on şeridin ilkinde (sol) ve sonuncusunda (sağ) koşullu ölçüler. Sütunlar histogramlardır, çizgiler ise şeridin ortadaki doğrusu üzerinde $\mu_x$'in kesin yoğunluklarıdır.
:::

::: check chk:edc-computing
1. Ağırlıkları $\frac12, \frac12, 0$ olan $0 \mapsto 1$, $1 \mapsto 0$, $2 \mapsto 0$ dönüşümü için algoritma ne döndürür?
2. $10^4$ noktalı bir şeritte, olasılığı $\frac1{10}$ olan bir hücrenin oranının standart sapması nedir?
3. Yalnızca $\mu$'nün noktalarını biliyorsak, histogram bilinmeyen bir dönüşümün $\mathcal{Y} = \mathcal{I}$'si için neden işe yaramaz?
:::
