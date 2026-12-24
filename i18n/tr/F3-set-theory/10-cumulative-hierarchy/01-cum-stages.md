---
title: V_α aşamaları
source: content/F3-set-theory/10-cumulative-hierarchy/01-cum-stages.md
source_hash: "110bd7ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, kalıtsal sonlu kümeleri $H_0 \subseteq H_1 \subseteq \dots$ aşamalarıyla kurdu. Her aşama, bir öncekinin kuvvet kümesiydi. Şimdi aşamaları $\omega$'nın ötesine taşıyoruz. Bir limitte, önceki bütün aşamaların birleşimini alırız.

::: definition def:cum-stage (Kümülatif hiyerarşinin aşaması)
Her ordinal $\alpha$ için bir tane olmak üzere **aşama**lar (stage) $V_\alpha$, sonlu ötesi özyinelemeyle tanımlanır:
$$
V_0 = \emptyset, \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha), \qquad V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha \text{, şu limit ordinaller için: } \lambda .
$$ {#eq:cum-stages}
**Kümülatif hiyerarşi** (cumulative hierarchy), bir ordinal $\alpha$ için $x \in V_\alpha$ olan $x$ kümelerinden oluşan $V = \bigcup_{\alpha} V_\alpha$ sınıfıdır.
:::

::: lean def:cum-stage
:::

Özyinelemenin @prop:tfr-three-cases içindeki gibi üç durumu vardır ve @thm:tfr-recursion, @eq:cum-stages koşulunu sağlayan tek bir küme dizisi verir. Her $V_\alpha$ bir kümedir ama $V$ bir sınıftır: Kısım 10.2, $V$'nin her ordinali içerdiğini gösterir, bu yüzden $V$ bir küme değildir. İlk aşamalar şunlardır:
$$
V_1 = \{\emptyset\}, \qquad V_2 = \{\emptyset, \{\emptyset\}\}, \qquad V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} .
$$
@fig:cum-small-stages bu aşamaların elemanlarını ağaç olarak çizer.

::: figure fig:cum-small-stages {fig=f3-cum-small-stages width=0.9}
$V_1$, $V_2$ ve $V_3$ elemanları ağaç olarak. Bir küme bir düğümdür ve elemanları onun altında asılıdır. Boş küme tek bir düğümdür. Her aşama, kendinden önceki aşamanın ağaçlarını içerir ve yeni ağaçlar renklidir.
:::

::: proposition prop:cum-stage-transitive (Aşamalar geçişkendir ve büyür)
Her $\alpha$ ve $\beta$ ordinali için:

1. $V_\alpha$ geçişkendir;
2. $\beta \le \alpha$ ise $V_\beta \subseteq V_\alpha$;
3. $\beta < \alpha$ ise $V_\beta \in V_\alpha$.
:::

::: proof
Madde 1 ve 2'yi $\alpha$ üzerinde tümevarımla birlikte ispatlarız (@thm:tfr-induction). $\alpha = 0$ için ikisi de geçerlidir, çünkü $V_0$ boştur.

$\alpha = \gamma + 1$ olsun. $y \in x \in V_{\gamma + 1}$ alalım. O zaman $x \subseteq V_\gamma$ olduğundan $y \in V_\gamma$ olur. $V_\gamma$ geçişken olduğundan $y \subseteq V_\gamma$ olur. Böylece $y \in \mathcal{P}(V_\gamma) = V_{\gamma + 1}$ ve $V_{\gamma + 1}$ geçişkendir. Aynı argüman, her $y \in V_\gamma$ için $y$'nin $V_{\gamma + 1}$ içinde olduğunu gösterir, yani $V_\gamma \subseteq V_{\gamma + 1}$. $\gamma$ için madde 2 ile birlikte bu, her $\beta \le \alpha$ için $V_\beta \subseteq V_\alpha$ verir.

$\alpha$ bir limit olsun. Geçişken kümelerin birleşimi geçişkendir, bu yüzden $V_\alpha$ geçişkendir. $\beta < \alpha$ olan her $V_\beta$ birleşimdeki kümelerden biridir, bu yüzden $V_\beta \subseteq V_\alpha$.

Madde 3 için $\beta < \alpha$ olsun. O zaman $V_\beta \in \mathcal{P}(V_\beta) = V_{\beta + 1}$ ve madde 2 gereğince $V_{\beta + 1} \subseteq V_\alpha$.
:::

::: lean prop:cum-stage-transitive
:::

İlk aşamalar, Bölüm 1'deki $H_n$ kümeleridir: özyineleme aynıdır. Bu yüzden $V_\omega = \bigcup_n H_n$, kalıtsal sonlu kümelerin $\mathrm{HF}$ kümesidir (@def:zfc-hereditarily-finite). @thm:zfc-ackermann bu kümeleri doğal sayılarla kodlar: $x$'in kodu, $x$'in $y$ elemanları üzerinden $2^{c(y)}$ toplamıdır. Bu kodlamada $V_n$, $|V_n|$'nin altındaki kodların kümesidir.

::: proposition prop:cum-stage-sizes (Aşamaların büyüklükleri)
$t(0) = 0$ ve $t(n + 1) = 2^{t(n)}$ olsun. O zaman her $n \in \omega$ için $|V_n| = t(n)$ olur ve $V_n$ elemanlarının kodları $0, 1, \dots, t(n) - 1$'dir. Yani $n \le 5$ için $|V_n|$ sırasıyla $0, 1, 2, 4, 16, 65536$'dır. $V_\omega$ aşaması sayılabilirdir ve her $\alpha$ ordinali için $|V_{\omega + \alpha}| = \beth_\alpha$ olur.
:::

::: proof
$m$ elemanlı bir kümenin $2^m$ alt kümesi vardır, bu yüzden $|V_{n+1}| = 2^{|V_n|}$ ve tümevarımla $|V_n| = t(n)$ olur. Kodlar için de tümevarım kullanın. $V_{n+1}$ elemanları $V_n$ alt kümeleridir. Kodları, $c < t(n)$ olan farklı $2^c$ kuvvetlerinin toplamlarıdır. Bunlar $2^{t(n)} = t(n + 1)$ altındaki sayılardır. $V_\omega$ aşaması sonlu kümelerin sayılabilir bir birleşimidir ve Ackermann kodları elemanlarını $0, 1, 2, \dots$ kodlu kümeler olarak listeler. Böylece $V_\omega$ sayılabilirdir ve ispat seçim kullanmaz. Sonra $|V_{\omega + 1}| = 2^{\aleph_0} = \beth_1$ olur ve son iddia, @def:crd-beth ile $\alpha$ üzerinde tümevarımdan çıkar. Ayrıntıları @exr:cum-v-omega-countable ister.
:::

::: lean prop:cum-stage-sizes
:::

Büyüklükler, $2$'nin kuvvetlerinden oluşan bir kule gibi büyür. @fig:cum-stage-sizes, $\log_2 \log_2 |V_n|$ değerlerini çizer, çünkü büyüklüklerin kendileri tek bir resim için birbirinden fazla uzaktır. $V_6$ aşamasının $2^{65536}$ elemanı vardır. Bu, 19729 ondalık basamaklı bir sayıdır.

::: figure fig:cum-stage-sizes {fig=f3-cum-stage-sizes width=0.7}
$2 \le n \le 5$ için $|V_n|$ büyüklükleri, $\log_2 \log_2 |V_n|$ olarak çizilmiştir. İlk değer olan $0$'dan sonra $1, 2, 4$ değerleri her adımda ikiye katlanır, bu yüzden bu ölçekte $4, 16, 65536$ kulesi her adımda $2$ katına çıkar.
:::

@prop:cum-stage-sizes ispatı aynı zamanda bir algoritmadır. $V_{n+1}$ elemanlarının kodlarını $V_n$ kodlarından listeler: $V_n$'nin her alt kümesi bir kod verir.

::: algorithm alg:cum-stage ($V_n$ aşamasının kodları)
1. girdi: $n \le 5$ olan bir sayı
2. $v \gets$ boş liste
3. $n$ kez yineleyin:
4. | $w \gets$ boş liste
5. | $v$ listesinin her $s$ alt kümesi için:
6. | | $\sum_{m \in s} 2^m$ sayısını $w$'nin sonuna ekleyin
7. | $v \gets w$, artan sırada
8. $v$'yi çıktı olarak verin
:::

`examples/F3/hfset` paketi Bölüm 1'deki Ackermann kodlarını içerir ve bu bölüm ona bir dosya ekler. $v$'nin bir alt kümesi, $v$ içindeki konumlar üzerinde bir bit maskesidir.

```go file=examples/F3/hfset/cum.go region=stage
v := []uint64{} // V_0 is the empty set
for k := 0; k < n; k++ {
    next := make([]uint64, 0, 1<<len(v))
    for mask := uint64(0); mask < 1<<len(v); mask++ { // each subset of V_k
        var c uint64
        for i, m := range v {
            if mask>>i&1 == 1 {
                c |= 1 << m // the member with code m is in the subset: add 2^m
            }
        }
        next = append(next, c)
    }
    sort.Slice(next, func(i, j int) bool { return next[i] < next[j] })
    v = next // V_(k+1) = P(V_k)
}
```

Testler, $n \le 5$ için $V_n$ aşamasının $0, 1, \dots, t(n) - 1$ kodlarına sahip olduğunu kontrol eder, yani $|V_5| = 65536$. $n = 6$ için kodlar bir makine sözcüğüne sığmaz.

::: check chk:cum-stages
1. $\{\{\{\emptyset\}\}\}$, $V_3$ içinde mi? $V_4$ içinde mi? Ackermann kodu nedir?
2. $V_3$ elemanlarından hangileri $V_2$ içinde değildir?
3. $V_\omega$ neden $V_\omega$'nın bir elemanı değildir?
:::
