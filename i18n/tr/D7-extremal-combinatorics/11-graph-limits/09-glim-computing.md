---
title: Hesaplama
source: content/D7-extremal-combinatorics/11-graph-limits/09-glim-computing.md
source_hash: "956dc19b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Basamak fonksiyonlarının yoğunlukları

@eq:glim-step-density toplamının $k^{v(H)}$ terimi vardır. Köşeler üzerinden birbiri ardına toplar ve kısmi toplamları saklarsak daha iyisini yapabiliriz. $H$'nin köşeleri $1, \dots, h$ olsun. Her $v$ için $S_v$, $\{v, v+1, \dots, h\}$ içinde bir komşusu olan $u < v$ köşelerinin kümesi olsun. $1, \dots, v-1$ köşelerinin blokları sabitlenirse, $v, \dots, h$ köşelerinin blokları üzerinden toplam yalnızca $S_v$ içindeki köşelerin bloklarına bağlıdır.

::: algorithm alg:glim-density (Bir basamak fonksiyonunun homomorfizma yoğunluğu)
Girdi: köşeleri $1, \dots, h$ olan bir $H$ çizgesi ve uzunlukları $\alpha_1, \dots, \alpha_k$, değerleri $w_{ij}$ olan bir basamak fonksiyonu. $\Sigma(1)$'i hesaplayın; burada $\Sigma(v)$, verilen $\theta(1), \dots, \theta(v - 1)$ blokları için tanımlanır:

1. $v = h + 1$ ise $\Sigma(v) = 1$ olur.
2. $\Sigma(v)$, $S_v$ içindeki köşelerin şimdiki blokları için saklanmışsa saklanan değeri alın.
3. Aksi hâlde $\Sigma(v)$, $\alpha_i \prod_u w_{\theta(u) i} \cdot \Sigma(v + 1)$ teriminin bütün $i$ üzerinden toplamı olsun; burada $u$, $v$'nin $u < v$ komşularını dolaşır ve $\Sigma(v+1)$, $\theta(v) = i$ ile hesaplanır. Çarpımın 0 olduğu terimleri atlayın. Sonucu saklayın.

Sonuç $t(H, W) = \Sigma(1)$ olur.
:::

$v = h + 1$'den $1$'e inen tümevarımla, $\Sigma(v)$ sayısı, bu bloklardan birini içeren çarpanların çarpımının bütün $\theta(v), \dots, \theta(h)$ üzerinden toplamıdır. Demek ki algoritma doğrudur. Bütün $S_v$ kümelerinin en çok $s$ elemanı varsa, her $v$ için en çok $k^s$ saklanan değer vardır ve süre en çok, $H$'ye bağlı bir sabit çarpı $k^{s+1}$ olur. Doğal sırasındaki bir döngü için $s = 2$'dir, bu yüzden $k$ köşeli bir çizgede bir döngü, her uzunluk için yaklaşık $k^3$ adım gerektirir. Bu, `Density` fonksiyonudur:

```go file=examples/D7/limits/limits.go region=density
var sum func(v int) float64
sum = func(v int) float64 { // the sum over the blocks of v, v+1, ..., for given blocks of 0, ..., v-1
    if v == len(h.N) {
        return 1
    }
    key := 0
    for _, u := range act[v] {
        key = key*k + at[u]
    }
    if s := memo[v][key]; !math.IsNaN(s) {
        return s
    }
    s := 0.0
    for i := range k {
        p := w.Len[i]
        for _, u := range h.N[v] {
            p *= w.V[at[u]][i]
        }
        if p != 0 {
            at[v] = i
            s += p * sum(v+1)
        }
    }
    memo[v][key] = s
    return s
}
```

Burada `h.N[v]`, $v$'nin $v$'den önce gelen komşularını listeler, `act[v]` $S_v$'dir ve `at[u]` $\theta(u)$'dur. Testler, sonucu küçük çizgelerin şişirilmelerindeki bütün dönüşümlerin bir sayımıyla karşılaştırır ve @eq:glim-sidorenko sınırını rastgele basamak fonksiyonları için kontrol eder.

## Örneklemler ve kesim normu

@eq:glim-cut-steps gereğince $k$ bloklu bir basamak fonksiyonunun kesim normu, $4^k$ küme ikilisi üzerinden bir maksimumdur. Sabit bir $J$ için en iyi $I$'yı bulmak kolaydır: $J$ üzerinden toplamı pozitif olan bütün satırları ya da toplamı negatif olan bütün satırları alın. Demek ki $2^k$ adım yeter ve `CutNorm` bunu küçük $k$ için yapar. Büyük $k$ için bir *yerel arama* kullanırız. `CutSearch` rastgele bir $J$ kümesiyle başlar, $J$ için en iyi $I$'yı, sonra $I$ için en iyi $J$'yi alır ve toplam artık büyümeyene kadar böyle devam eder. Bunu her iki işaret için ve birkaç rastgele başlangıç için yapar ve en büyük değeri tutar. Her değer bir küme ikilisine aittir, bu yüzden sonuç kesim normu için bir alt sınırdır. Kesim normunun küçük olduğunun bir ispatı değildir.

$W(x, y) = xy$'den $x_1, \dots, x_n$ noktalarıyla $G$ örneklemleri alırız ve $W_G$'yi, @thm:glim-sampling ispatındaki gibi, değerleri $x_i x_j$ olan ve köşegende 0 olan $M$ basamak fonksiyonuyla karşılaştırırız. Tablo, tohumu 1 olan bir testin çıktısıdır.

| $n$ | $t(K_2, G)$ | $t(K_3, G)$ | $t(C_4, G)$ | $\lVert W_G - M \rVert_\square$ için arama | $\lVert W_G - M \rVert_1$ |
| --- | --- | --- | --- | --- | --- |
| 20 | 0.3550 | 0.0570 | 0.0311 | 0.0600 | 0.3797 |
| 80 | 0.2425 | 0.0300 | 0.0109 | 0.0264 | 0.2800 |
| 320 | 0.2433 | 0.0343 | 0.0115 | 0.0123 | 0.2737 |
| limit | 0.2500 | 0.0370 | 0.0123 | 0 | 0.2778 |

Yoğunluklar $\frac{1}{4}$, $\frac{1}{27}$ ve $\frac{1}{81}$ değerlerine gider. $n$ 4 katına çıktığında aramanın değeri yaklaşık yarısına iner. $L^1$ normu düşmez. Limiti $\int 2 W (1 - W) = 2 \left( \frac{1}{4} - \frac{1}{9} \right) = \frac{5}{18}$ olur, çünkü olasılığı $w$ olan bir elemanın $w$'ye ortalama uzaklığı $2 w (1 - w)$'dir.

::: check chk:glim-computing
1. 6-döngünün köşelerini döngüdeki sıralarıyla $1, 2, \dots, 6$ diye numaralayın ya da bir tarafın köşeleri önce gelsin. İki durumda $S_v$ kümeleri ne kadar büyüktür?
2. $U$, uzunluğu $\frac{1}{2}$ olan iki bloklu ve değerleri $u_{11} = u_{22} = 1$ ve $u_{12} = u_{21} = -1$ olan basamak fonksiyonu olsun. Yerel arama $J = \{1, 2\}$ ile başlarsa ne bulur? $J = \{1\}$ için ne bulur?
3. $W(x, y) = xy$ için $t(K_2, \mathbb{G}(20, W))$'nin beklenen değeri nedir?
:::
