---
title: Hesaplama
source: content/F9-forcing/09-martins-axiom/09-itma-computing.md
source_hash: "e1fd5e48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün filtreleri sonsuzdur. Ama araçlarından ikisi, doğal sayılar üzerinde bir programın hesaplayabileceği fonksiyonlardır: görev sıralaması ve hemen hemen ayrık aile. Programlar `examples/F9/martin` içindedir.

## Sayı ikilileri üzerinde bir görev sıralama fonksiyonu

Bir $(\beta, \gamma)$ görevi $\beta$ adımında ortaya çıkar ve orada $\gamma$ numarasını taşır. $\kappa = \omega$ için görevleri, büyüyen karelerin kenarları boyunca dolaşabiliriz. Bir $m$ sayısının yolu, $\max(\beta, \gamma) = m$ olan bütün görevlerden geçer. $(0, m)$ görevinde başlar, $(m, m)$ görevine, oradan da $(m, 0)$ görevine gider. Ondan önce, daha küçük karenin $m^2$ görevi gelir.

::: algorithm alg:itma-bookkeeping (ω × ω üzerinde görev sıralaması)
Girdi: bir $t \in \omega$ sırası. Çıktı: $\pi(t) = (\beta, \gamma)$ görevi.

1. $m$, $m^2 \le t$ olan en büyük sayı olsun ve $j = t - m^2$ olsun. Böylece $0 \le j \le 2m$ olur.
2. $j \le m$ ise $(j, m)$ görevini verin.
3. $j > m$ ise $(m, 2m - j)$ görevini verin.
:::

*Neden doğrudur.* Sabit bir $m$ için $j = 0, \dots, m$ değerleri $(0, m), \dots, (m, m)$ görevlerini, $j = m + 1, \dots, 2m$ değerleri ise $(m, m - 1), \dots, (m, 0)$ görevlerini verir. Böylece $\max(\beta, \gamma) = m$ olan her görev tam olarak bir kez gelir ve $\pi$, $\omega$'dan $\omega \times \omega$ üzerine birebir örten bir fonksiyondur. $(\beta, \gamma)$ görevinin sırası şudur:
$$ t = \begin{cases} \gamma^2 + \beta & \text{eğer } \beta \le \gamma, \\ \beta^2 + 2 \beta - \gamma & \text{eğer } \beta > \gamma . \end{cases} $$ {#eq:itma-turn}
Her iki durumda da $\beta \le \beta^2 \le t$ ya da $\beta \le \gamma^2 + \beta = t$ olur. Demek ki hiçbir görev ortaya çıkmadan önce ele alınmaz ve $\pi$, @lem:itma-bookkeeping içindeki iki özelliği taşır.

```go file=examples/F9/martin/martin.go region=task
// Task returns the task (beta, gamma) that is treated at turn t. The number t is at least 0.
func Task(t int) (beta, gamma int) {
    m := root(t)
    j := t - m*m
    if j <= m {
        return j, m
    }
    return m, 2*m - j
}

// Turn returns the turn at which the task (beta, gamma) is treated.
func Turn(beta, gamma int) int {
    if m := gamma; beta <= m {
        return m*m + beta
    }
    m := beta
    return m*m + 2*m - gamma
}
```

::: example ex:itma-turns (İlk 25 sıra)
İlk sıralarda $(0, 0)$, sonra $(0, 1), (1, 1), (1, 0)$, sonra $(0, 2), (1, 2), (2, 2), (2, 1), (2, 0)$ ele alınır. Tablo, $\beta, \gamma \le 4$ olan her görevin sırasını verir.

| | $\gamma = 0$ | $1$ | $2$ | $3$ | $4$ |
|---|---:|---:|---:|---:|---:|
| $\beta = 0$ | 0 | 1 | 4 | 9 | 16 |
| $\beta = 1$ | 3 | 2 | 5 | 10 | 17 |
| $\beta = 2$ | 8 | 7 | 6 | 11 | 18 |
| $\beta = 3$ | 15 | 14 | 13 | 12 | 19 |
| $\beta = 4$ | 24 | 23 | 22 | 21 | 20 |

$(4, 0)$ görevi $4$ adımında ortaya çıkar ve $24$ sırasında ele alınır. $20$ adım bekler. Bu karenin başka hiçbir görevi daha uzun beklemez.
:::

## Sayı kümeleri olarak dallar

@lem:itma-branches içinde hemen hemen ayrık kümeler, sayılabilir $2^{<\omega}$ kümesinin alt kümeleridir. Düğümleri düzey düzey numaralandırırız: kök $0$'dır ve $a$ düğümünün ardılları $2a + 1$ ($0$ elemanı için) ile $2a + 2$ ($1$ elemanı için) olur. O zaman bir dal, doğal sayılardan oluşan bir kümedir:
$$ \begin{aligned} 00000\dots &: \ 0, 1, 3, 7, 15, 31, \dots \\ 11111\dots &: \ 0, 2, 6, 14, 30, 62, \dots \\ 01010\dots &: \ 0, 1, 4, 9, 20, 41, \dots \end{aligned} $$ {#eq:itma-branch-numbers}
@ex:itma-ones içindeki $X$ kümesi, $0$ dışındaki çift sayıların kümesidir.

Uzunluğu $4$ olan $16$ dizi, dolayısıyla $120$ sonlu dal ikilisi vardır. İlk fark $k$ yerindeyse dalların $k + 1$ ortak düğümü vardır. $2^k$ ortak başlangıç vardır ve her kalan kısmın iki tarafta da $3 - k$ serbest yeri vardır. Böylece bu türden
$$ 2^k \cdot 2^{3 - k} \cdot 2^{3 - k} = 2^{6 - k} $$
ikili vardır: $k = 0, 1, 2, 3$ için $64$, $32$, $16$ ve $8$. Program da aynı sayıları bulur. Demek ki ikililerin çoğu erken ayrılır, bazı ikililer ise istediğimiz kadar uzun süre birlikte kalır. Ailenin her bir kesişimi sonlu olduğu hâlde, hiçbir sayı bütün kesişimleri sınırlamaz.

::: check chk:itma-computing
1. $30$ sırasında hangi görev ele alınır? $(5, 2)$ görevi hangi sırada ele alınır?
2. Bir arkadaşınız $\beta + \gamma = 0, 1, 2, \dots$ köşegenleri boyunca, $(0, d)$ görevinden $(d, 0)$ görevine giden dolaşmayı kullanıyor. Her görev ortaya çıktıktan sonra mı ele alınır?
3. Hangi dal $11$ numaralı düğümü içerir ve sıfırlarla devam eden dalda bu düğümden sonraki düğüm hangisidir?
:::
