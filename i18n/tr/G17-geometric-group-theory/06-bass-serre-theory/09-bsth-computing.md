---
title: "Hesaplama"
source: content/G17-geometric-group-theory/06-bass-serre-theory/09-bsth-computing.md
source_hash: "e293c412"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Britton lemması ve bir birleştirilmiş çarpımın normal biçimi, yığın kullanan programlara dönüşür.

::: algorithm alg:bsth-reduce (BS(m, n) içinde Britton indirgemesi)
Girdi: bir $a^{k_0}t^{\varepsilon_1}a^{k_1} \cdots t^{\varepsilon_r}a^{k_r}$ kelimesi. Çıktı: $BS(m, n)$ grubunun aynı elemanı için indirgenmiş bir kelime.

1. $a^{k_0}$ ile başlayın ve $t^{\varepsilon_i}a^{k_i}$ ikililerini birbiri ardına ekleyin.
2. Her adımdan önce o ana kadarki kelimenin sonundaki $t^{\delta}a^k$ parçasına bakın. $\delta = 1$, $\varepsilon_i = -1$ ise ve $m$, $k$'yi bölüyorsa $t^{\delta}a^kt^{\varepsilon_i}$ yerine $a^{kn/m}$ yazın. $\delta = -1$, $\varepsilon_i = 1$ ise ve $n$, $k$'yi bölüyorsa onun yerine $a^{km/n}$ yazın. Sonra sondaki $a$ kuvvetlerini birleştirin.
:::

Her adımdan sonra kelime indirgenmiştir, çünkü yalnızca sonunda bir kıstırma bulunabilir. @thm:bsth-britton gereğince eleman, ancak ve ancak çıktı $a^0$ ise $1$'dir. @ex:bsth-not-one içindeki kelime değişmez ve program bu kelimenin $a \mapsto a^2$ altındaki görüntüsünü $a^0$'a indirger. Üsler üstel olarak büyüyebilir, çünkü $t^rat^{-r} = a^{2^r}$ eşitliği $BS(1, 2)$ içinde geçerlidir.

```go file=examples/G17/trees/trees.go region=reduce
// Reduce removes all pinches from w.
func (g BS) Reduce(w Word) Word {
    r := Word{A: []int{w.A[0]}}
    for i, e := range w.T {
        k := len(r.T)
        from, to := g.N, g.M // for t^-1 a^from t = a^to
        if e == -1 {
            from, to = g.M, g.N
        }
        if k > 0 && r.T[k-1] == -e && r.A[k]%from == 0 {
            c := r.A[k] / from * to
            r = Word{r.A[:k], r.T[:k-1]}
            r.A[k-1] += c + w.A[i+1]
            continue
        }
        r = Word{append(r.A, w.A[i+1]), append(r.T, e)}
    }
    return r
}
```

::: algorithm alg:bsth-sl2 (Kelime olarak bir matris)
Girdi: $M \in SL(2, \mathbb{Z})$. Çıktı: $M$'nin $S$ ve $U$ cinsinden normal biçimi.

1. $c$, $M$'nin birinci sütununda $a$ elemanının altındaki eleman olsun. $c \neq 0$ olduğu sürece $0 \leq |r| < |c|$ olacak şekilde $a = qc + r$ bölmesini yapın, $R^qS$ yazın ve $M$ yerine $S^{-1}R^{-q}M$ koyun.
2. Sonunda $M = \pm R^q$ olur. Bu çarpanı yazın.
3. $R$ yerine $-SU$, $R^{-1}$ yerine $-U^2S$ koyun. Komşu çarpanları $S^2 = U^3 = -I$ ile birleştirin ve işaretleri bir araya getirin.
:::

Adım 1'de birinci sütun $(c, -r)$ olur, dolayısıyla $|c|$ azalır ve algoritma durur. @ex:bsth-matrix içindeki matris için algoritma, orada bulduğumuz kelimeyi verir.

::: check chk:bsth-computing
1. @alg:bsth-reduce algoritmasını $t^{-1}a^3ta^2t^{-1}$ için $BS(2, 3)$ içinde elle çalıştırın.
2. İki kişi aynı matrisi farklı yollarla birer kelime olarak yazıyor ve kelimelerini normal biçime getiriyor. Ne elde ederler?
:::
