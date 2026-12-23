---
title: "m modülünde tam sayılar üzerinde noktaları sayma"
source: content/G13-schemes/03-schemes-and-gluing/09-schm-computing.md
source_hash: "accffa31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Projektif uzayın bütün noktaları

@thm:schm-local-points ve Çin kalan teoremi gereğince $\mathbb{P}^n$'nin $\mathbb{Z}/m$ üzerindeki noktaları, tersinir eleman çarpanı farkıyla, unimodüler vektörlerdir. Kalanlardan oluşan bir vektör, ancak ve ancak bileşenlerinin ve $m$'nin en büyük ortak böleni $1$ ise unimodülerdir. Demek ki bir program, $m$'yi çarpanlara ayırmadan noktaları listeleyebilir.

::: algorithm alg:schm-points (Projektif uzayın Z/m üzerindeki noktaları)
*Girdi:* $n \ge 0$ ve $m \ge 1$. *Çıktı:* $\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)$'nin her noktası için tek bir vektör.

1. Bütün $v \in (\mathbb{Z}/m)^{n+1}$ vektörlerini sözlük sırasıyla dolaşın.
2. $v$ işaretliyse ya da $\gcd(v_0, \dots, v_n, m) \ne 1$ ise sonraki vektöre geçin.
3. Değilse $v$'yi çıktıya yazın ve $\mathbb{Z}/m$'nin bütün $u$ tersinir elemanları için $uv$'yi işaretleyin.
:::

Her vektör sınıfı bir kez, ilk vektöründe yazılır. $uv = v$ olan bir $u$ tersinir elemanı $1$'dir, çünkü $v$ unimodülerdir. Demek ki işaretler her unimodüler vektör için bir adım gerektirir ve çalışma süresi, en büyük ortak bölenler dışında, $O(m^{n+1})$ ziyarettir. Programda `code` sayısı, $m$ tabanında okunan $v$ vektörüdür ve `unitsOf` tersinir elemanları listeler.

```go file=examples/G13/gluing/gluing.go region=points
units := unitsOf(m)
seen := make([]bool, total)
var points [][]int
for code := range total {
    if seen[code] {
        continue
    }
    v, g := digits(code, n+1, m)
    if g != 1 {
        continue
    }
    points = append(points, v)
    for _, u := range units {
        seen[multiple(u, v, m)] = true
    }
}
return points
```

Program ve @eq:schm-count, $n = 1, 2$ ve bütün $m \le 100$ için uyuşur:

| $m$ | $4$ | $6$ | $9$ | $12$ | $60$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$'in noktaları | $6$ | $12$ | $12$ | $24$ | $144$ | $180$ |
| $\mathbb{P}^2$'nin noktaları | $28$ | $91$ | $117$ | $364$ | $11\,284$ | $21\,700$ |

## İki kesit nerede kesişir

Bir rasyonel sayı $\mathbb{P}^1_{\mathbb{Z}}$'nin bir kesitidir ve iki $(a : b)$ ve $(c : d)$ kesiti, $\delta = ad - bc$'yi bölen asallar üzerinde kesişir (@eq:schm-meet). $p$'nin $\delta$'daki üssü ne kadar yakın olduklarını söyler: iki kesitin $\mathbb{Z}/p^r$ üzerinde uyuştuğu en büyük $r$'dir. Bunu @lem:schm-vector-map ile görürüz, çünkü $\mathbb{Z}/p^r$ yerel halkası üzerindeki iki unimodüler vektör, ancak ve ancak determinantları $0$ ise orantılıdır.

::: algorithm alg:schm-sections (İki kesitin kesişmeleri)
*Girdi:* $\mathbb{Z}^2$'de $\delta = ad - bc \ne 0$ olan $(a, b)$ ve $(c, d)$ unimodüler vektörleri. *Çıktı:* kesitlerin üzerinde kesiştiği asallar, $r$ mertebesi ve ortak noktayla birlikte.

1. $\delta$'yı hesaplayın ve $|\delta|$'yı deneme bölmesiyle çarpanlara ayırın.
2. $\delta$'daki her $p^r$ asal kuvveti için $p$'yi, $r$'yi ve $\mathbb{F}_p$ üzerindeki $(a : b)$ noktasını yazın.
:::

```go file=examples/G13/gluing/gluing.go region=sections
det := a*d - b*c
det = max(det, -det)
var meetings []Meeting
for p := 2; det > 1; p++ {
    order := 0
    for det%p == 0 {
        det /= p
        order++
    }
    if order > 0 {
        meetings = append(meetings, Meeting{p, order, normal(a, b, p)})
    }
}
return meetings
```

::: example ex:schm-meetings (Bazı kesişmeler)
1. $3/5$ ile $2$, $7$ üzerinde, $2$ noktasında kesişir.
2. $1/2$ ile $5/3$ için $\delta = 2 \cdot 5 - 1 \cdot 3 = 7$'dir. $7$ üzerinde, $4$ noktasında kesişirler.
3. $0$ ile $24/7$, $2$ üzerinde $3$ mertebesiyle, $3$ üzerinde $1$ mertebesiyle kesişir.
4. $5$ ile $\infty$ için $\delta = 1$'dir ve hiçbir zaman kesişmezler.
:::

Bu yollar $\mathbb{P}^1_{\mathbb{Z}}$ yüzeyi üzerindedir. Sonlu sayıda farklı kesit için, üzerinde bir kesişme olan yalnızca sonlu sayıda asal vardır. @exr:schm-sections-meet alıştırmasında, $\mathbb{P}^1_{\mathbb{Z}}$'nin hiçbir kesitinin $0$, $1$ ve $\infty$'un üçünden birden kaçınmadığını gösterirsiniz.

::: check chk:schm-computing
1. @alg:schm-points algoritmasını $n = 1$ ve $m = 3$ için elle çalıştırın. Hangi vektörler yazılır?
2. $m$ bir asal sayı ise $\gcd(v_0, \dots, v_n, m) = 1$'in yerini hangi koşul alır?
3. $1/3$ ile $3$ kesitleri nerede ve hangi mertebelerle kesişir?
4. İki kesit $\mathbb{Z}/8$ üzerinde ve $\mathbb{Z}/9$ üzerinde uyuşuyor. $\delta$ hakkında ne söyleyebilirsiniz?
:::
