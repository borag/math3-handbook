---
title: "Sıklıkların hesabı"
source: content/N16-ergodic-theory/05-invariant-measures/09-uqe-computing.md
source_hash: "c6d2e508"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program, $\zeta^n(a)$ kelimesinde $l$ uzunluğundaki kelimeleri sayabilir, ama bu kelime $r^n$ gibi büyür. $\zeta_l$ yerine koymasının harflerini saymak daha iyidir, çünkü o zaman kelime hiç yazılmaz.

::: algorithm alg:uqe-word-frequencies (Bir yerine koymanın kelime sıklıkları)
Girdi: ilkel bir $\zeta$ yerine koyması, dilinde $l$ uzunluğunda bir $w$ kelimesi ve $n \ge 0$.

Çıktı: $\zeta^n(w)$ içinde $\zeta^n(w_0)$ bloğunun içinden başlayan $l$ uzunluğundaki kelimeleri ve her birinin bulunduğu yerlerin sayısını veren bir tablo.

1. Yalnızca $w$'nin, $1$ sayımıyla, yer aldığı tabloyla başlayın.
2. Şunu $n$ kez tekrarlayın: boş bir tablo başlatın. Eski tablonun, sayımı $c$ olan her $v$ kelimesi için ve $\zeta_l(v)$ sırasındaki her $u$ kelimesi için, $u$'nun sayımına $c$ ekleyin.
:::

Adım 2, sayımların vektörünü $Q_l$ ile çarpar. $\zeta_l$ ilkel olduğundan, büyük $n$ için tabloda dilin $l$ uzunluğundaki bütün kelimeleri vardır. @thm:uqe-substitution ispatı gereğince, sayımların toplamlarına bölümleri sıklıklara yakınsar. $K$ kelime varsa ve hiçbir $\zeta(a)$, $b$'den uzun değilse program en çok $nKb$ kelimeye bakar. Programda $\zeta_l(v)$'yi `Row` hesaplar.

```go file=examples/N16/invariant/invariant.go region=frequencies
// WordCounts returns the number of places at which each word as long as w
// starts in the first block of the image of w after n steps.
func (z Substitution) WordCounts(w string, n int) map[string]int {
    count := map[string]int{w: 1}
    for range n {
        next := map[string]int{}
        for v, c := range count {
            for _, u := range z.Row(v) {
                next[u] += c
            }
        }
        count = next
    }
    return count
}
```

Thue-Morse yerine koyması ve $w = 001$ için, $n = 10$ iken sayımlar altı kelimenin her biri için $170$ ya da $171$, toplamları $1024$'tür (@fig:uqe-words). Kesin sıklıkları bulmak için, rasyonel sayılardan oluşan bir $p$ vektörü için $Q_l p = rp$ olduğunu kontrol ederiz.

::: figure fig:uqe-words {fig=n16-uqe-words width=0.95}
Thue-Morse dizisinin ilk $2^n$ sembolünde başlayan $3$ uzunluğundaki kelimeler. Sol: $n = 4$ için sekiz kelimenin hepsinin sayımları. Sağ: $n$'nin $3$'ten $12$'ye kadar değerleri için, bulunan altı kelimenin oranlarının en küçüğü ve en büyüğü ile kesikli çizgi olarak $\frac16$ limiti.
:::

Tablonun büyüklüğü kelimelerin sayısıdır. Thue-Morse dizisinin $1$'den $8$'e kadar uzunluklarda $2, 4, 6, 10, 12, 16, 20, 22$ kelimesi, tam kaydırmanın ise $2^l$ kelimesi vardır (@exr:uqe-word-count).

## Çarpık çarpımın yörüngeleri

Çift duyarlıkta, $n = 10^6$ için $n^2\sqrt2$ çarpımının hatası $0.0002$ olabilir. @ex:uqe-squares içindeki $F$ dönüşümü bu çarpımdan kaçınır. $[0, 1)$'in bir noktasını, $2^{-64}$'ün katlarını sayan ve $2^{64}$'ten küçük olan bir tam sayı olarak saklarız. Son eldeyi atan toplama, $1$ modülünde toplamadır. $\alpha$'nın saklanan değerinin hatası $\delta < 2^{-64}$ ise $n$ numaralı noktanın hatası $n^2\delta$'dır. $n = 10^6$ için bu, $10^{-7}$'den küçüktür. @sec:uqe-weyl kısmındaki sapmalar bu noktalardan ve @alg:erg-discrepancy ile gelir. $N = 10^6$ için $0.0006$ elde ederiz.

Böyle bir sayı eşit dağılımı göstermez: $\alpha$'ya yeterince yakın olan rasyonel bir sayının sapması hemen hemen aynıdır. @thm:erg-unique-uniform da $N$'nin ne kadar büyük olması gerektiğini söylemez.

::: check chk:uqe-computing
1. @alg:uqe-word-frequencies, Fibonacci yerine koyması, $w = ab$ ve $n = 1, 2$ için hangi tabloları yapar?
2. Algoritma, Thue-Morse yerine koyması, $l = 3$ ve $n = 10$ için en çok kaç kelimeye bakar?
3. 64 bitlik tam sayılardaki yörünge periyodiktir, çünkü sonlu sayıda durum vardır. $N = 10^6$ için neden yine de işe yarar?
:::
