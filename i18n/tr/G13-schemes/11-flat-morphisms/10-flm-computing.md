---
title: "Programla limitler"
source: content/G13-schemes/11-flat-morphisms/10-flm-computing.md
source_hash: "c94af35f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir limitin ideali

@cor:flm-limit-ideal bir düz limiti bir doygunlaştırmaya dönüştürür ve bir [[groebner-basis|Gröbner tabanı]] bunu hesaplar.

::: algorithm alg:flm-limit (Düz limit ve Hilbert fonksiyonu)
*Girdi:* $t \neq 0$ üzerinde düz bir aile tanımlayan, $x_0, \dots, x_n$'ye göre homojen $F_1, \dots, F_r \in k[t, x_0, \dots, x_n]$ polinomları ve bir $d$ sınırı. *Çıktı:* $t = 0$'daki düz limitin $J_0$ idealinin üreteçleri ve genel lifin ve $J_0$'ın $d$ derecesine kadar Hilbert fonksiyonları.

1. Bir $u$ değişkeni ekleyin ve en büyük değişkeni $u$ olan bir sözlük sırasında $(F_1, \dots, F_r, 1 - ut)$'nin bir Gröbner tabanını hesaplayın. İçinde $u$ bulunmayan elemanları tutun.
2. Bu elemanlarda $t = 0$ koyun. Sonuçlardan $0$ olmayanlar $J_0$'ı üretir.
3. $J_0$'ın bir Gröbner tabanını hesaplayın ve her $m \le d$ için, hiçbir baş tek terimlinin bölmediği $m$ dereceli tek terimlileri sayın.
4. Aynısını $k(t)$ cismi üzerinde $F_1, \dots, F_r$ için yapın.
:::

*Neden doğrudur.* $I = (F_1, \dots, F_r)$ olsun. $k[t, u, x_0, \dots, x_n]/(1 - ut)$ halkası $k[t, 1/t, x_0, \dots, x_n]$'dir. Demek ki içinde $u$ bulunmayan bir polinom, ancak ve ancak $I k[t, 1/t, x_0, \dots, x_n]$'de, yani $(I : t^\infty)$'da ise $(I, 1 - ut)$'dedir. @thm:grob-elimination gereğince 1. adım bu idealin üreteçlerini bulur. Demek ki 2. adım @cor:flm-limit-ideal sonucudur. Sayımlar @prop:grob-macaulay gereğince Hilbert fonksiyonlarıdır. @eq:flm-limit-hilbert gereğince 3. ve 4. adımlardaki sayımlar her derecede eşit olmalıdır.

`examples/G13/flat/` içinde 1. ve 2. adımlar, $k = \mathbb{Q}$ için, şu fonksiyondur. Fonksiyon, Bölüm 7'nin `Quotient` doygunlaştırmasını kullanır.

```go file=examples/G13/flat/flat.go region=limit
// Limit returns generators of the ideal of the flat limit at t = 0. The polynomials fs in t, x_1, ..., x_n are forms in
// the x_i. The limit is given by forms in x_1, ..., x_n.
func Limit(n int, fs []groebner.Poly) []groebner.Poly {
    var out []groebner.Poly
    for _, f := range proj.Quotient(n+1, fs, 0) { // the ideal of all F with t^N F in (fs)
        var g groebner.Poly
        for _, s := range f {
            if s.E[0] == 0 { // the terms without t
                g = append(g, groebner.Term{C: s.C, E: s.E[1:]})
            }
        }
        if len(g) > 0 {
            out = append(out, g)
        }
    }
    return out
}
```

Burulmuş kübik için girdi $z^2 - t^2w(x + w)$, $xz - tyw$, $yz - tx(x + w)$'dir. Doygunlaştırma, hemen $t = 0$ koyarsak kaybolan $y^2w - x^2(x + w)$ kübik formunu bulur. Program, iki lif için de, @eq:flm-cubic-limit idealini ve $0$'dan $6$'ya kadar olan derecelerde $1, 4, 7, 10, 13, 16, 19$ değerlerini döndürür. Bu, $3m + 1$'dir. İki doğru için değerler $1, 4, 6, 8, 10, 12, 14$'tür, yani $m \ge 1$ için $2m + 2$'dir.

## Sonlu bir cisim üzerinde sabit kalan vektörler

$q = p^n$ olsun. $\mathbb{F}_q$'nun $\mathbb{F}_p$ üzerindeki Galois grubunu $\sigma(c) = c^p$ üretir. Demek ki $\mathbb{F}_q^d$ üzerindeki bir yarı doğrusal etki, $d \times d$ büyüklüğünde bir $M$ matrisiyle, tek bir $\Phi(v) = M\sigma(v)$ dönüşümüyle verilir; burada $\sigma$ her koordinat üzerinde etki eder. $\Phi^n = \operatorname{id}$ koşulu şudur:
$$ M \cdot \sigma(M) \cdot \sigma^2(M) \cdots \sigma^{n - 1}(M) = 1 . $$ {#eq:flm-norm}

::: algorithm alg:flm-descend (Yarı doğrusal bir dönüşümün sabit bıraktığı vektörler)
*Girdi:* $\mathbb{F}_q$ üzerinde, @eq:flm-norm eşitliğini sağlayan bir $M$ matrisi. *Çıktı:* $M\sigma(v) = v$ olan $v$ vektörlerinin $\mathbb{F}_p$ üzerinde bir tabanı.

1. $\mathbb{F}_q$'nun $\mathbb{F}_p$ üzerinde bir $a_1, \dots, a_n$ tabanını seçin ve $e_1, \dots, e_d$, $\mathbb{F}_q^d$'nin standart tabanı olsun.
2. $M\sigma(a_ie_j) - a_ie_j$ vektörlerini $a_le_m$ tabanında yazın. Bunlar, $\mathbb{F}_p$ üzerinde $nd \times nd$ büyüklüğünde bir matrisin sütunlarıdır.
3. Bu matrisin çekirdeğini yok etmeyle hesaplayın.
:::

*Neden doğrudur.* $\Phi - \operatorname{id}$ dönüşümü $\mathbb{F}_p$ üzerinde doğrusaldır ve çekirdeği sabit kalan vektörlerin kümesidir. @thm:flm-galois gereğince çekirdeğin $\mathbb{F}_p$ üzerindeki boyutu $d$'dir ve tabanı, $\mathbb{F}_q^d$'nin $\mathbb{F}_q$ üzerinde bir tabanıdır. Testler $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ ve $\mathbb{F}_{25}$ üzerinde rastgele tersinir $g$ matrisleri ve $M = g\sigma(g)^{-1}$ alır ve her seferinde $d$ bulur.

@eq:flm-norm koşulu gereklidir. $\mathbb{F}_9$ üzerinde $d = 1$ ve $M = (c)$ için bir $v \neq 0$ vektörü, $cv^2 = 1$ ise sabit kalır. Bunun yalnızca $\mathbb{F}_9^\times$'teki dört $c$ karesi için bir çözümü vardır. Bunlar, @eq:flm-norm eşitliğinin söylediği gibi, $c \cdot c^3 = 1$ olan elemanlardır.

::: check chk:flm-computing
1. $\mathbb{P}^1$'deki $(t : 1)$ noktası ve $F = tx_0 - t^2x_1$ için 1. adımı ve 2. adımı elle yapın.
2. Denklemler neden homojen olmalıdır? Afin doğruda $F_1 = tx - 1$ olsun ve onu homojen yapın.
3. $q = 4$, $d = 1$ ve $\omega^2 + \omega + 1 = 0$ olmak üzere $M = (\omega)$ için sabit kalan vektörlerin bir tabanını bulun.
4. 3\. ve 4. adımların sayımları bir $m$ için farklı olsun. Bu, program ya da girdisi hakkında neyi ispatlar?
:::
