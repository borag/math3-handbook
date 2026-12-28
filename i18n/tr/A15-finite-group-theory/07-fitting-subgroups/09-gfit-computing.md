---
title: "Parçaları hesaplamak"
source: content/A15-finite-group-theory/07-fitting-subgroups/09-gfit-computing.md
source_hash: "df8e7d7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün bütün alt grupları “en büyük” ya da “bütün” gibi sözcüklerle tanımlanır. Bir programa ise kısa bir adım listesi gerekir. Birkaç bin elemanlı bir permütasyon grubu için elemanları listeleyebilir ve kümelerle çalışabiliriz. O zaman birkaç basit işlem yeter.

## Algoritma

Temel işlem özdür. $G$'nin bir $H$ alt grubu için, $G$'nin $H$ içindeki en büyük normal alt grubu, $H$'nin bütün eşleniklerinin kesişimidir. Onu bulmak için yalnızca $G$'nin üreteçlerine gerek vardır.

::: algorithm alg:gfit-fitting (Fitting alt grubu, radikal ve katman) {lean="none: checked by the Go tests"}
Girdi: sonlu bir $G$ grubunun elemanlarının bir listesi, $G$'nin bazı üreteçleri ve $|G|$'yi bölen her $p$ asalı için bir $P_p$ Sylow $p$-alt grubu. Çıktı: $F(G)$, $R(G)$, $E(G)$ ve $F^*(G)$.

1. *Bir $H$ alt grubunun özü.* Yalnızca, her $s$ üreteci için $sxs^{-1} \in H$ olan $x \in H$ elemanlarını tutun. Hiçbir şey değişmeyene kadar bunu daha küçük kümeyle tekrarlayın.
2. *Bir bölüm grubunun $p$-özü.* Bir $N$ normal alt grubu için $P_pN$'nin özünü hesaplayın. Bu, $O_p(G/N)$'nin ters görüntüsüdür.
3. *Bir bölüm grubunun Fitting alt grubu.* 2\. adımdaki grupların bütün $p$'ler üzerinden çarpımı $F(G/N)$'nin ters görüntüsüdür. $N = 1$ için bu $F(G)$'dir.
4. *Radikal.* $N = 1$ ile başlayın. Hiçbir şey değişmeyene kadar $N$'nin yerine 3. adımdaki grubu koyun. Sonuç $R(G)$'dir.
5. *Katman.* $F = F(G)$, $C = C_G(F)$ ve $Z = C \cap F$ olsun. $G/Z$'nin, $M \le C$ olan $M/Z$ minimal normal alt gruplarını bulun: $Z$'nin dışındaki $x \in C$ için $x$'in $G$'deki normal kapanışının $Z$ ile çarpımını alın ve bu gruplardan, içinde başka biri bulunmayanları tutun. $S$, $Z$ ile bütün bu $M$'lerin çarpımı olsun. O zaman $E(G) = [S, S]$'dir.
6. $E(G)F(G)$ çarpımı $F^*(G)$'dir.
:::

Adımların neden doğru olduğunu görelim. 1. adımdaki her küme, $H$'nin bazı eşlenikleriyle kesişimidir, dolayısıyla bir alt gruptur. Sonunda her üreteç onu kendisine gönderir, dolayısıyla $G$'de normaldir. 1. adım, $G$'nin $H$ içindeki bir normal alt grubunun hiçbir elemanını hiçbir zaman atmaz. Demek ki sonuç özdür.

2\. adım için $P = P_p$ olsun. $PN/N$ grubu $G/N$'nin bir Sylow $p$-alt grubudur ve @eq:gfit-core gereğince eşleniklerinin kesişimi $O_p(G/N)$'dir. Bu eşleniklerin ters görüntüleri $PN$'nin eşlenikleridir. 3. adım @eq:gfit-product eşitliğidir ve 4. adım Kısım 7.8'deki Fitting serisidir.

5\. adım için @thm:gfit-bender teoreminin ispatına yeniden bakın. Hiçbir $M/Z$ değişmeli değildir, çünkü öyle olsaydı $M$ nilpotent ve $M \le C \cap F = Z$ olurdu. Demek ki $M/Z$, değişmeli olmayan basit $L/Z$ gruplarının bir çarpımıdır. @lem:gfit-lift gereğince her $[L, L]$ bir bileşendir ve $L = [L, L]Z$'dir. $Z$, $S$'de merkezî olduğundan $[S, S]$ grubu bileşenlerin bir çarpımıdır ve $[S, S] \le E(G)$ olur. Tersine, $K$ bir bileşen olsun. $F$ ile değişmelidir, dolayısıyla $K \le C$'dir. $Z(K) \le Z(E(G)) \le F$ olduğundan $K \cap Z = Z(K)$'dir. Demek ki $KZ/Z$ basittir ve eşlenikleri, @thm:gfit-inner teoreminin ispatının 2. adımındaki gibi, $G/Z$'nin bir minimal normal alt grubunu üretir. Böylece $K \le S$ ve $K = [K, K] \le [S, S]$ olur.

## Program

Go'da bir alt grup, eleman listesindeki yerlerin bir kümesidir. `Conj(s, x)` yöntemi $sxs^{-1}$'i, `Join` ise birkaç kümenin ürettiği alt grubu verir.

```go file=examples/A15/fitting/fitting.go region=core
// Core returns the largest normal subgroup of G in the subgroup h.
func (g *Group) Core(h Set) Set {
    for size := h.Len(); ; {
        d := make(Set, len(h))
        for x := range h {
            d[x] = h[x]
            for _, s := range g.Gens {
                d[x] = d[x] && h[g.Conj(s, x)]
            }
        }
        h = d
        if h.Len() == size {
            return h
        }
        size = h.Len()
    }
}

// PCore returns the preimage in G of O_p(G/N): the core of PN, for a Sylow
// p-subgroup P.
func (g *Group) PCore(p int, n Set) Set {
    pn, _ := g.Span(append(n.List(), g.sylow[p]...)...)
    return g.Core(pn)
}

// Fitting returns the preimage in G of the Fitting subgroup of G/N.
func (g *Group) Fitting(n Set) Set {
    f := n
    for _, p := range primes(len(g.Elems)) {
        f = g.Join(f, g.PCore(p, n))
    }
    return f
}

// Radical returns the solvable radical of G, the last member of the Fitting
// series 1 < F(G) < ...
func (g *Group) Radical() Set {
    r := g.One()
    for {
        f := g.Fitting(r)
        if f.Len() == r.Len() {
            return r
        }
        r = f
    }
}
```

Katman 5. adımı izler. `Minimal` yöntemi $M$ alt gruplarını döndürür ve $N = 1$ ve $C = G$ ile bunların çarpımı $G$'nin kaidesidir.

```go file=examples/A15/fitting/fitting.go region=star
// Layer returns E(G), the derived subgroup of S, where S/Z is the product of
// the minimal normal subgroups of G/Z in C/Z, C = C_G(F) and Z = the
// intersection of C and F.
func (g *Group) Layer() Set {
    f := g.Fitting(g.One())
    c := g.Centralizer(f)
    z := Meet(c, f)
    return g.Derived(g.Join(append(g.Minimal(z, c), z)...))
}

// Star returns the generalized Fitting subgroup F^*(G) = E(G)F(G).
func (g *Group) Star() Set { return g.Join(g.Layer(), g.Fitting(g.One())) }
```

## Sonuçlar

| $G$ grubu | $\lvert G \rvert$ | $\lvert F(G) \rvert$ | Bileşenlerin mertebeleri | $\lvert F^*(G) \rvert$ | $\lvert R(G) \rvert$ |
| --- | --- | --- | --- | --- | --- |
| $\mathrm{GL}_2(3)$ | 48 | 8 | yok | 8 | 48 |
| $A_4 \times S_3$ | 72 | 12 | yok | 12 | 72 |
| $\mathrm{SL}_2(5)$ | 120 | 2 | 120 | 120 | 2 |
| $\mathrm{GL}_2(5)$ | 480 | 4 | 120 | 240 | 4 |
| $S_6$ | 720 | 1 | 360 | 360 | 1 |
| $A_5 \times S_4$ | 1440 | 4 | 60 | 240 | 24 |
| $A_5 \wr \mathbb{Z}/2$ | 7200 | 1 | 60, 60 | 3600 | 1 |
| @ex:gfit-two-sl25 örneğindeki grup | 7200 | 2 | 120, 120 | 7200 | 2 |

Testler bu sonuçları bölümün teoremleriyle karşılaştırır. Tablodaki her grupta program $C_G(F^*(G)) \le F^*(G)$ olduğunu kontrol eder. $F(G)$'yi ikinci bir yolla, normal kapanışı nilpotent olan bütün $x$'lerin kümesi olarak da hesaplar. Baer teoremi aynı biçimde, $S_6$'nın alt gruplarının 56 sınıfının her birinden bir alt grup için test edilir.

::: check chk:gfit-computing
1. $G = S_4$ grubunu $(1\ 2\ 3\ 4)$ ve $(1\ 2)$ üreteçleriyle alın ve $H$, 4 noktasının sabitleyeni olsun. 1. adımı elle yapın. İlk turdan sonra hangi elemanlar kalır ve öz nedir?
2. Tablo $S_6$ ve $A_5 \wr \mathbb{Z}/2$ için $|F(G)| = 1$ verir. O zaman $F^*(G)$ hakkında ne biliriz?
3. Tablonun hangi satırlarında $G$ çözülebilirdir? Bu, tablodan nasıl görülür?
:::
