---
title: "Hesaplama"
source: content/G12-lie-groups/09-weyl-formulas/09-wint-computing.md
source_hash: "7f668198"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program bir karakteri, ağırlıklardan tam sayılara bir tablo olarak, yuvarlama hatası olmadan saklayabilir. $G$ yarı basit olsun. Bir $\mu$ ağırlığını $\mu(\alpha_1^\vee), \dots, \mu(\alpha_\ell^\vee)$ sayılarıyla saklarız. O zaman $\rho = (1, \dots, 1)$ ve $s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$'dir.

## Karakterler

$n$, $e^{-\rho}A_{\lambda + \rho}$'nun tablosu olsun. @eq:wint-a-rho gereğince onu her $\alpha \in \Phi^+$ için $1 - e^{-\alpha}$'ya bölmemiz gerekir. Bölme sonucu $q$ ise $q(\mu) - q(\mu + \alpha) = n(\mu)$'dür. Demek ki
$$ q(\mu) = \sum_{j \ge 0} n(\mu + j\alpha) . $$ {#eq:wint-division}

::: algorithm alg:wint-character (Ağırlıklar, katlılıklarıyla)
Girdi: kök sisteminin bir tabanı ve bir $\lambda$ baskın ağırlığı. Çıktı: $\chi_\lambda$'nın tablosu.

1. $w(\lambda + \rho)$ noktalarını $\det(w)$ işaretleriyle bulun: $\lambda + \rho$ ile başlayın ve yeni bir şey ortaya çıkmayana kadar $s_i$'leri uygulayın. Her adım işareti değiştirir.
2. $n$, $w(\lambda + \rho) - \rho$'da değeri $\det(w)$ olan tablo olsun.
3. Her $\alpha$ pozitif kökü için $n$'nin yerine @eq:wint-division toplamlarını koyun.
:::

@lem:wint-dominant gereğince 1. adımdaki noktaların hepsi birbirinden farklıdır, dolayısıyla işaretler iyi tanımlıdır. Her bölmeden sonra tablo sonludur: karakterin, geriye kalan çarpanlarla çarpımı sonlu bir toplamdır ve $1 - e^{-\alpha}$'ya bölmenin sonlu sayıda terimi olan sonucu biriciktir. Listelenen programda `Orbit` 1. adımı yapar.

```go file=examples/G12/weyl/weyl.go region=character
func (g Group) Character(lambda Weight) map[Weight]int {
    n := map[Weight]int{} // the numerator times e^(-rho)
    for x, sign := range g.Orbit(add(lambda, 1, g.rho())) {
        n[add(x, -1, g.rho())] = sign
    }
    for _, alpha := range g.PositiveRoots() {
        n = g.divide(n, alpha)
    }
    return n
}

// divide returns n/(1 - e^(-alpha)).
func (g Group) divide(n map[Weight]int, alpha Weight) map[Weight]int {
    q := map[Weight]int{}
    done := map[Weight]bool{}
    for _, x := range g.descending(n) {
        for sum := 0; !done[x]; x = add(x, -1, alpha) {
            done[x] = true
            sum += n[x] // the sum of n over x, x + alpha, x + 2 alpha, ...
            if sum == 0 {
                break
            }
            q[x] = sum
        }
    }
    return q
}
```

Anahtarlar azalan sırada gelir, dolayısıyla bir toplam, $\alpha$ yönündeki doğrusunun tepesinde başlar. Testler, katlılıkların toplamını $n \le 5$ olan $SU(n)$, $n \le 4$ olan $Sp(n)$, $m \le 9$ olan $SO(m)$ ve $G_2$ için @cor:wint-dimension ile karşılaştırır. $SO(m)$ için program hangi ağırlıkların $X^*(T)$'de olduğunu da kontrol eder.

## Tensör çarpımları

$V(\lambda) \otimes V(\mu)$'yü ayırmanın bir yolu en yüksek ağırlıkları çıkarır: iki karakterin çarpımında maksimal bir ağırlık bulun, onun temsilinin karakterini çıkarın ve bunu yineleyin. Daha hızlı bir yol vardır. @eq:wint-add-box içindeki gibi
$$ \chi_\lambda\,A_{\mu + \rho} = \sum_\nu (\dim V(\lambda)_\nu)\,A_{\mu + \nu + \rho} , $$ {#eq:wint-tensor}
çünkü $W$, $V(\lambda)$'nın $\nu$ ağırlıklarını permüte eder ve katlılıkları korur. Bu, grup için @lem:wchf-tensor lemmasıdır. Sol taraf $\sum_\kappa n_\kappa A_{\kappa + \rho}$'dur; burada $n_\kappa$, $V(\kappa)$'nın çarpımdaki katlılığıdır.

::: algorithm alg:wint-tensor (Bir tensör çarpımının parçaları)
Girdi: $\lambda$ ve $\mu$ baskın ağırlıkları. Çıktı: $V(\kappa)$'ların $V(\lambda) \otimes V(\mu)$'deki $n_\kappa$ katlılıkları.

1. $V(\lambda)$'nın $\nu$ ağırlıklarını $m$ katlılıklarıyla hesaplayın.
2. Her $\nu$ için $x = \mu + \nu + \rho$ olsun. $x(\alpha_i^\vee) < 0$ olan bir $s_i$'yi, böylesi kalmayana kadar uygulayın ve her seferinde işareti değiştirin. $x(\alpha_i^\vee)$ sayılarından biri $0$ ise $A_x = 0$'dır ve $\nu$ hiçbir şey vermez.
3. Değilse $n_{x - \rho}$'ya $\pm m$ ekleyin.
:::

```go file=examples/G12/weyl/weyl.go region=tensor
func (g Group) Tensor(lambda, mu Weight) map[Weight]int {
    parts := map[Weight]int{}
    for nu, m := range g.Character(lambda) {
        x := add(add(mu, 1, nu), 1, g.rho())
        if sign := g.toChamber(&x); sign != 0 {
            x = add(x, -1, g.rho())
            parts[x] += sign * m
            if parts[x] == 0 {
                delete(parts, x)
            }
        }
    }
    return parts
}

// toChamber moves x into the open chamber and returns det(w) of the element
// that was used, or 0 if x lies on a mirror.
func (g Group) toChamber(x *Weight) int {
    sign := 1
    for i := 0; i < len(g.Cartan); i++ {
        switch {
        case x[i] == 0:
            return 0
        case x[i] < 0:
            *x = add(*x, -x[i], g.Cartan[i])
            sign, i = -sign, -1 // start again
        }
    }
    return sign
}
```

2\. adım sona erer, çünkü her $s_i$, $x$'i sıralamada büyütür ve yörünge sonludur. Testlerde iki yol, listedeki rankı en çok $3$ olan bütün gruplar için ve küçük ağırlıklar için uyuşur. Temsillerin boyutlarıyla adlandırıldığı bazı sonuçlar:

| Grup | Çarpım | Parçalar |
| --- | --- | --- |
| $SU(3)$ | $3 \otimes 3$ | $6 + \bar3$ |
| $SU(3)$ | $3 \otimes 3 \otimes 3$ | $10 + 8 + 8 + 1$ |
| $SU(3)$ | $8 \otimes 8$ | $27 + 10 + \overline{10} + 8 + 8 + 1$ |
| $Sp(2)$ | $4 \otimes 4$ | $10 + 5 + 1$ |
| $G_2$ | $7 \otimes 7$ | $27 + 14 + 7 + 1$ |

## Desenler ve ortalamalar

`unitary.go` dosyası üst satırı verilen desenleri listeler. $n = 2, 3, 4$ olmak üzere, en çok $6$ olan sayıların, en çok $n$ parçası olan $66$ tane $\lambda$ bölüntüsünün hepsi için bunlar @alg:wint-character ile aynı katlılıkları verir. `Moment` fonksiyonu $M_k(n)$'yi @eq:wint-paths eşitliğinden hesaplar ve değerleri Kısım 9.1'in tablosunu doldurur. Test ayrıca $k$ nesnenin, $n$'den uzun artan alt dizisi olmayan permütasyonlarını sayar. İki tablo uyuşur ve nedenini Alıştırma 15 söyler.

::: check chk:wint-computing
1. @alg:wint-character algoritmasını $SU(2)$ ve $\lambda = m\frac\alpha2$ için elle uygulayın.
2. @alg:wint-tensor algoritmasını $SU(3)$ ve $V(1, 0) \otimes V(1, 0)$ için uygulayın.
3. @alg:wint-tensor içinde daha küçük temsilin ağırlıklarını almak neden daha iyidir?
:::
