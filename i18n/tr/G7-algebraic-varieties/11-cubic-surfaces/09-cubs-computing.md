---
title: "Doğruları bulmak"
source: content/G7-algebraic-varieties/11-cubic-surfaces/09-cubs-computing.md
source_hash: "fccf5242"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu bir cisim üzerindeki doğrular

$S = V(F)$, denkleminin katsayıları $\mathbb{F}_q$ içinde olan pürüzsüz bir kübik yüzey olsun. $\mathbb{F}_q$ üzerindeki iki noktanın gerdiği bir doğruya *$\mathbb{F}_q$ üzerinde bir doğru* denir. @thm:grsm-cells gereğince uzayda böyle $(q^2 + 1)(q^2 + q + 1)$ doğru vardır, dolayısıyla küçük $q$ için bir program hepsini test edebilir.

::: algorithm alg:cubs-lines ($\mathbb{F}_q$ üzerinde bir kübik yüzeyin doğruları)
*Girdi:* $q \ge 3$ olmak üzere, $\mathbb{F}_q$ üzerinde dört değişkenli $3$ dereceli bir $F$ formu. *Çıktı:* $\mathbb{F}_q$ üzerinde, $F$'nin üzerlerinde $0$ olduğu bütün doğrular.

1. İki pivot sütununun her seçimi için, satırları $u$ ve $v$ olan indirgenmiş basamak matrislerini dolaşın.
2. $F(u)$'yu ve bütün $s \in \mathbb{F}_q$ için $F(su + v)$'yi hesaplayın. Bu $q + 1$ değerin hepsi $0$ ise doğruyu tutun.
:::

Test doğrudur: doğru üzerinde $F$, $0$'dır ya da iki değişkenli $3$ dereceli bir formdur ve böyle bir formun en çok $3 < q + 1$ sıfırı vardır.

```go file=examples/G7/cubic/cubic.go region=lines
// Contains tells whether F is 0 on L. It looks at the points sU + V and U.
// These are at least four points if the field has three or more elements.
func (F Cubic) Contains(f Field, L Line) bool {
    if F.At(f, L.U) != 0 {
        return false
    }
    for s := range f.Q {
        v := L.V
        for i := range v {
            v[i] = f.Add[f.Mul[s][L.U[i]]][v[i]]
        }
        if F.At(f, v) != 0 {
            return false
        }
    }
    return true
}
```

| Yüzey | Cisim | Doğru | Nokta | $\mathbb{F}_q$ üzerinde üç doğru üzerinde olan nokta |
| --- | --- | --- | --- | --- |
| Fermat | $\mathbb{F}_4$ | $27$ | $45$ | $45$ |
| Fermat | $\mathbb{F}_5$ | $3$ | $31$ | $0$ |
| Fermat | $\mathbb{F}_7$ | $27$ | $99$ | $18$ |
| Clebsch | $\mathbb{F}_7$ | $15$ | $85$ | $10$ |
| Clebsch | $\mathbb{F}_{11}$ | $27$ | $199$ | $10$ |
| Cayley | $\mathbb{F}_5$ | $9$ | $41$ | $4$ |
| Cayley | $\mathbb{F}_7$ | $9$ | $71$ | $4$ |

Tablo doğruların cisme nasıl bağlı olduğunu gösterir. Fermat yüzeyi $1$'in küpköklerini gerektirir. Bunlar $\mathbb{F}_4$ ve $\mathbb{F}_7$ içindedir, ama $\mathbb{F}_5$ yalnızca $1$ kökünü içerir. Clebsch yüzeyi $\rho^2 + \rho = 1$'in bir kökünü gerektirir. Bu, $\rho = 3$ olmak üzere $\mathbb{F}_{11}$ içindedir, ama $\mathbb{F}_7$ içinde değildir. $27$ doğrulu satırlarda noktaların sayısı bir kurala uyar.

::: proposition prop:cubs-points (27 doğrusu cisim üzerinde olan bir yüzeyin noktaları) {lean="none: Mathlib has no lines over F_q on cubic surfaces and no count of the points of a blown-up plane, so this count has no statement there"}
$S$'nin $27$ doğrusunun hepsi $\mathbb{F}_q$ üzerinde doğrular ise $S$'nin $\mathbb{F}_q$ üzerinde tam $q^2 + 7q + 1$ noktası vardır.
:::

::: proof
$l$ doğrulardan biri olsun. $\mathbb{F}_q$ üzerinde $l$'den geçen $q + 1$ düzlem vardır ve $l$ dışındaki her nokta bunların tam olarak birindedir. $l$'nin bir $p$ noktası ancak ve ancak $p$, $H$ ile kesit üzerinde tekil ise, yani $H = \mathbb{T}_pS$ için, $H$ düzleminin artık koniği üzerindedir. Demek ki $S$'nin $\mathbb{F}_q$ üzerindeki her noktası $q + 1$ artık koniğin tam olarak birinin üzerindedir ve koniklerin noktalarını sayarız.

Varsayım gereğince $l$'den geçen beş tane üç teğetli düzlem ve bunların doğruları $\mathbb{F}_q$ üzerinde tanımlıdır. Bunların her biri iki doğru üzerinde $2q + 1$ nokta verir. Öteki $q - 4$ konik indirgenemezdir. Böyle bir koniğin $q + 1$ noktası vardır. $q$ tek sayı ise bu, @prop:pvar-count-conic önermesidir. $q$ çift sayı ise @lem:cubs-conic lemmasının ispatındaki, üç türevin $0$ olduğu $N = [e : d : b]$ noktasını kullanırız. Bu nokta konik üzerinde değildir. $N$'den ve başka bir $[v]$ noktasından geçen bir doğru üzerinde koniğin $q_0$ formunun değerleri $q_0(sN + tv) = s^2q_0(N) + t^2q_0(v)$'dir. $\mathbb{F}_q$'nun her elemanının $\mathbb{F}_q$ içinde tam olarak bir karekökü vardır, dolayısıyla $N$'den geçen $q + 1$ doğrunun her birinde tam olarak bir sıfır vardır. Toplam şudur:
$$ 5(2q + 1) + (q - 4)(q + 1) = q^2 + 7q + 1 . $$ {#eq:cubs-points}
:::

İspat $q \ge 4$ olduğunu da gösterir. $q = 4$ için $45$ noktanın hepsi doğruların üzerindedir.

## Konfigürasyonda sayım

::: algorithm alg:cubs-config (Konfigürasyonun sayıları)
*Girdi:* $27$ tane @eq:cubs-classes sınıfı ile $n$ ve $d$ sayıları. *Çıktı:* herhangi ikisinin çarpımı $d$ olan $n$ doğrudan oluşan kümelerin sayısı.

1. $n = 0$ ise $1$ döndürün.
2. Listedeki her $x$ doğrusu için, $x \cdot y = d$ olan, daha sonraki $y$ doğrularını toplayın. Bu daha kısa listedeki $n - 1$ doğruluk kümeleri aynı biçimde sayın.
3. Bu sayıların toplamını döndürün.
:::

```go file=examples/G7/cubic/config.go region=config
// Families counts the sets of n lines in which each two have the product d:
// triangles for n = 3 and d = 1, sixes for n = 6 and d = 0.
func Families(lines []Class, n, d int) int {
    if n == 0 {
        return 1
    }
    count := 0
    for i, x := range lines {
        var rest []Class
        for _, y := range lines[i+1:] {
            if Dot(x, y) == d {
                rest = append(rest, y)
            }
        }
        count += Families(rest, n-1, d)
    }
    return count
}
```

$n = 3$ ve $d = 1$ için sonuç $45$'tir; bu, üç teğetli düzlemlerin sayısıdır. $d = 0$ için, $n = 2$ ile $216$ aykırı çift, $n = 6$ ile $72$ altılı elde ederiz. $n = 7$ için sonuç $0$'dır, dolayısıyla herhangi ikisi aykırı olan yedi doğru yoktur. Program ayrıca @thm:cubs-group teoremindeki grubu üç permütasyondan üretir ve $51\,840$ eleman bulur.

::: check chk:cubs-computing
1. $q + 1$ noktayla yapılan test $q = 2$ için neden geçersizdir? Bir form verin.
2. Fermat yüzeyinin $\mathbb{F}_{13}$ üzerinde $27$ doğrusu vardır. $\mathbb{F}_{13}$ üzerinde kaç noktası vardır?
3. Clebsch yüzeyinin $\mathbb{F}_7$ üzerinde $85$ noktası vardır, ama @prop:cubs-points önermesindeki formül $99$ verir. Bu neden bir çelişki değildir?
:::
