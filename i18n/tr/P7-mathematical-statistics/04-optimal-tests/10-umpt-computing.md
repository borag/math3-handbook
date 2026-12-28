---
title: En iyi testleri hesaplamak
source: content/P7-mathematical-statistics/04-optimal-tests/10-umpt-computing.md
source_hash: "c4ba0850"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yansız bir testin kesim noktaları

Doğal sayılar üzerindeki bir dağılım için tek bir arama kesim noktalarını ve oralardaki olasılıkları bulur. $(0, 1)$ aralığını, uzunlukları bu sırayla $P(U = 0), P(U = 1), \ldots$ olan bloklara kesin. Test, @lem:umpt-constants içindeki gibi, genişliği $1 - \alpha$ olan bir pencerede kabul eder. Arama bu pencereyi kaydırır.

::: algorithm alg:umpt-cuts (Yansız iki yönlü test)
Girdi: $u = 0, \ldots, n$ için $p_u = P_{\theta_0}(U = u)$ olasılıkları ve $\alpha$. Çıktı: her $u$ için ret olasılığı $\phi(u)$.

1. $0 \le a \le \alpha$ için $\psi_a(u)$, $u$ bloğunun $(a, a + 1 - \alpha)$ içinde kalan payı olsun.
2. $G(a) = \sum_u u \, p_u \, (1 - \alpha - \psi_a(u))$ olsun. $a_- = 0$ ve $a_+ = \alpha$ ile başlayın.
3. $60$ kez tekrarlayın: $a = \frac12 (a_- + a_+)$ olsun. $G(a) > 0$ ise $a_- = a$, değilse $a_+ = a$ olsun.
4. $\phi = 1 - \psi_a$'yı döndürün.
:::

```go file=examples/P7/umptest/umptest.go region=cuts
// TwoSided returns the chance of a rejection at each u for the test with
// E phi = alpha and E U phi = alpha E U. It rejects at both ends of the law p.
func TwoSided(p []float64, alpha float64) []float64 {
    gap := func(a float64) float64 { // E U phi - alpha E U, for the lower part a
        sum := 0.0
        for u, keep := range Share(p, a, 1-alpha+a) {
            sum += float64(u) * p[u] * (1 - alpha - keep)
        }
        return sum
    }
    a := bisect(gap, 0, alpha)
    phi := Share(p, a, 1-alpha+a)
    for u := range phi {
        phi[u] = 1 - phi[u]
    }
    return phi
}
```

Arama doğrudur. @lem:umpt-constants gereğince $G$ süreklidir, artmayandır ve $G(0) \ge 0 \ge G(\alpha)$'dır. Demek ki $a_-$ ile $a_+$ arasında her zaman bir kök vardır. Birinci koşul her $a$ için sağlanır, $G(a) = 0$ ise ikincisidir. Bir aralığın içinde reddeden test için aynı arama, genişliği $\alpha$ olan bir pencereyi ve $E_{\theta_2} \psi_a = \alpha$ koşulunu kullanır.

Program, iki oran için bir koşullu testin gücünü, $P(X = u) \, P(Y = t - u) \, \phi(u, t)$'nin bütün tablolar üzerindeki kesin toplamıyla bulur. Bu, @sec:umpt-conditional kısmındaki tabloyu verir.

## Bir tablo için üç p-değeri

Küçük bir grupta $8$ hastadan $3$'ü, daha büyük bir grupta $18$ hastadan $15$'i iyileşiyor. Toplam $18$ iyileşme verildiğinde küçük gruptaki $X$ sayısı, ortalaması $\frac{72}{13} = 5.54$ olan hipergeometrik dağılımlıdır. $X = 3$ için şunları elde ederiz:

| İki yönlü p-değeri | Değer |
| --- | --- |
| küçük kuyruğun iki katı | $0.0642$ |
| olasılığı en çok $P(X = 3)$ olan bütün değerler | $0.0601$ |
| ortalamaya uzaklığı en az $3$'ünki kadar olan bütün değerler | $0.0321$ |

$8$ değerinin olasılığı $0.0280$ ve ortalamaya uzaklığı $2.46$'dır, $3$'ün uzaklığı ise $2.54$'tür. Demek ki ikinci p-değeri $8$'i içerir, üçüncüsü içermez. $0.05$ düzeyinde yalnızca üçüncüsü reddeder. UMPU test $X = 3$ için $0.725$ olasılıkla reddeder. @ex:umpt-table içindeki gibi eşit gruplar için, gözlem merkezde değilse üç p-değeri aynıdır. Tanımı veriyi görmeden önce seçin ve raporda belirtin.

::: check chk:umpt-computing
1. $n = 1$, $p_0 = p_1 = \frac12$ ve $\alpha = 0.05$ için @alg:umpt-cuts ne döndürür?
2. Pencere tek bir bloğun içinde, yani $p_u > 1 - \alpha$ olan bir $u$'nun içinde kalabilir. O zaman $\phi$ nedir?
3. $8$'de $3$ ve $18$'de $15$ olan tabloda birinci p-değerini tek yönlü kuyruktan hesaplayın. Bu hangi kuyruktur?
:::
