---
title: Hesaplama
source: content/P8-high-dimensional-probability/12-generic-chaining/09-gnc-computing.md
source_hash: "cab23baa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\gamma_2$ için bir üst sınır bulmaya yalnızca bir iyi dizi yeter. Aşağıdaki yöntem, @alg:chn-dudley gibi açgözlüdür, ama sonraki merkez, toplamı o ana kadar en büyük olan noktadır.

::: algorithm alg:gnc-partition (Açgözlü bölüntü dizisi)
1. girdi: aralarında $d$ uzaklığı olan $t_1, \ldots, t_V$ noktaları
2. $c_1$, diğer noktalara en büyük uzaklığı en az olan bir nokta ve $T_0 = \{c_1\}$ olsun
3. her $t$ noktası için $c(t) = c_1$ ve $s(t) = d(t, c_1)$ olsun
4. $m = 1, 2, \ldots$ için, en az bir $d(t, c(t)) > 0$ olduğu sürece:
5. | $T_m = T_{m-1}$ olsun
6. | $\lvert T_m \rvert < 2^{2^m}$ ve en az bir $d(t, c(t)) > 0$ olduğu sürece:
7. | | $q$, $d(q, c(q)) > 0$ olan ve $s(q) + 2^{m/2} d(q, c(q))$ değeri en büyük olan bir nokta olsun
8. | | $c' = c(q)$ olsun; $c(t) = c'$ ve $d(t, q) < d(t, c(t))$ olan her $t$ için $c(t) = q$ yapın
9. | | $q$'yu $T_m$'ye ekleyin
10. | $2^{m/2} d(t, c(t))$ değerini her $t$ için $s(t)$'ye ekleyin
11. $Q = \max_t s(t)$ değerini döndürün
:::

Aynı $c(t)$ merkezine sahip noktalar bir parça oluşturur ve 8. adım bir parçayı ikiye böler. Böylece her düzeyin parçaları bir sonraki düzeyde bölünür. $T_m$ kümeleri kabul edilebilir bir dizidir ve $d(t, T_m) \le d(t, c(t))$ olur. Dolayısıyla şunlar geçerlidir:
$$ \gamma_2(T, d) \le Q , \qquad w(T) \le 5 \, Q $$ {#eq:gnc-computing}
burada $T \subset \mathbb{R}^n$, $V$ noktalı bir kümedir. $Q$'nun en çok $\gamma_2(T, d)$'nin bir sabit katı olduğunu hiçbir şey garanti etmez. Kısım 12.4'teki yöntemin bu garantisi vardır, ama o yöntem birçok $H$ alt kümesi için $F(H)$ değerini gerektirir. Her yeni merkez $V$ uzaklık hesabına mal olur, bu yüzden maliyet yaklaşık $V^2$'dir. Programda 6 ile 10 arasındaki adımlar bir fonksiyonda toplanmıştır.

```go file=examples/P8/generic/generic.go region=level

// Level cuts parts until the partition has size parts or all distances from
// the centres are 0. Then it adds weight times the distance to each sum.
func (p *Cut) Level(size int, weight float64) {
    for len(p.centres) < size {
        c, most := -1, 0.0
        for t, d := range p.away {
            if v := p.sum[t] + weight*d; d > 0 && v > most {
                c, most = t, v
            }
        }
        if c < 0 {
            break
        }
        old := p.part[c]
        for t := range p.part {
            if d := p.dist(t, c); p.part[t] == old && d < p.away[t] {
                p.part[t], p.away[t] = c, d
            }
        }
        p.centres = append(p.centres, c)
    }
    for t, d := range p.away {
        p.sum[t] += weight * d
    }
}
```

Kısım 12.1'deki noktalar için yöntem, tam olarak @ex:gnc-first-points içindeki $T_m$ kümelerini bulur. İlk merkez $t_n$'dir, sonra yöntem noktaları $k$ sırasıyla alır. Tablodaki birinci toplam bütün $n$ için $5.8$'in altında kalır. İkinci toplamın bir sınırı yoktur, ama yalnızca $\log \log n$ gibi büyür.

| $n$ | $\sup_t \sum_m 2^{m/2} d(t, T_m)$ | $\sum_m \sup_t 2^{m/2} d(t, T_m)$ |
|---|---|---|
| $10$ | $2.05$ | $2.34$ |
| $1000$ | $3.83$ | $4.85$ |
| $100\,000$ | $4.53$ | $6.19$ |

İkinci tabloda, Kısım 10.9'daki $200$ Gauss noktası ($\mathbb{R}^n$ içinde) ve Kısım 12.1'deki ilk $200$ nokta vardır. Ortalamalar $10\,000$ örneklemden, son satırda ise bir integralden elde edilmiştir.

| Küme | @alg:chn-dudley ile bulunan entropi toplamı | @alg:gnc-partition ile bulunan $Q$ | $w(T)$ |
|---|---|---|---|
| Gauss noktaları, $n = 2$ | $5.58$ | $6.91$ | $3.38$ |
| Gauss noktaları, $n = 5$ | $8.53$ | $13.21$ | $5.64$ |
| Gauss noktaları, $n = 20$ | $18.15$ | $28.37$ | $12.46$ |
| Kısım 12.1, $200$ nokta | $2.20$ | $2.87$ | $1.32$ |

Bu küçük kümeler için entropi toplamı, $4 \sqrt2$ sabitiyle birlikte, $5Q$ kadar iyi ya da daha iyi sınırlar verir. @exr:gnc-computing alıştırmasındaki $50$ rastgele küme için $Q/w(T)$ oranı $1.2$ ile $2.3$ arasındadır.

::: check chk:gnc-computing
1. @alg:gnc-partition ile verilen yöntemi doğru üzerindeki $0, 1, 3$ noktaları için elle çalıştırın.
2. Noktalardan ikisi arasındaki uzaklık $0$ olabilir. Yöntem bu durumda da neden durur?
:::
