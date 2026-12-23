---
title: "Türetmeler"
source: content/A9-lie-algebras/01-lie-algebras/06-lalg-derivations.md
source_hash: "32f3b257"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.2, $z \mapsto [x, z]$ dönüşümü için $(fg)' = f'g + fg'$ çarpım kuralını buldu. Bu kısım, bu kuralı sağlayan bütün doğrusal dönüşümleri inceler.

## Türetmeler ve iç türetmeler

::: definition def:lalg-derivation (Türetme)
Bir $L$ Lie cebiri için, bütün $x, y \in L$ için $D[x, y] = [Dx, y] + [x, Dy]$ olan bir $D : L \to L$ doğrusal dönüşümüne $L$ **Lie cebirinin türetmesi** (derivation of a Lie algebra) denir. $L$'nin türetmelerinin kümesine $\operatorname{Der} L$ yazarız.
:::

::: lean def:lalg-derivation
:::

$\operatorname{Der} L$, $\mathfrak{gl}(L)$'nin bir alt uzayıdır. $(fg)'' = f''g + 2f'g' + fg''$ eşitliğinin gösterdiği gibi bileşke altında kapalı değildir, ama parantez fazla terimi yok eder.

::: proposition prop:lalg-der-subalgebra (Türetmeler bir Lie cebiri oluşturur)
Her $L$ Lie cebiri için $\operatorname{Der} L$, $\mathfrak{gl}(L)$'nin bir Lie alt cebiridir.
:::

::: proof
$D, D' \in \operatorname{Der} L$ olsun. Kuralı iki kez uygulayın:
$$ DD'[x, y] = D([D'x, y] + [x, D'y]) = [DD'x, y] + [D'x, Dy] + [Dx, D'y] + [x, DD'y] . $$
$D$ ile $D'$'nün yerlerini değiştirin ve çıkarın. Ortadaki iki terim her iki açılımda da bulunur ve birbirini götürür; geriye $(DD' - D'D)[x, y] = [(DD' - D'D)x, y] + [x, (DD' - D'D)y]$ kalır. Demek ki $[D, D'] = DD' - D'D$ bir türetmedir.
:::

::: lean prop:lalg-der-subalgebra
:::

$x \in L$ için, $L \to L$, $y \mapsto [x, y]$ doğrusal dönüşümüne $\operatorname{ad} x$ yazarız. Jacobi özdeşliğinin @eq:lalg-jacobi-leibniz biçimi $\operatorname{ad} x \, [y, z] = [\operatorname{ad} x \, y, z] + [y, \operatorname{ad} x \, z]$ olduğunu söyler. Demek ki $\operatorname{ad} x$ bir türetmedir.

::: definition def:lalg-inner-derivation (İç türetme)
$L$'nin bir türetmesi bir $x \in L$ için $\operatorname{ad} x$'e eşitse, ona **iç türetme** (inner derivation) denir.
:::

::: lean def:lalg-inner-derivation
:::

İç türetmeler, çekirdeği $Z(L)$ merkezi olan $\operatorname{ad} : L \to \operatorname{Der} L$ dönüşümünün görüntüsünü oluşturur. Demek ki boyutları $\dim L - \dim Z(L)$'dir. $\operatorname{Der} L$'nin bir idealini oluştururlar. $D \in \operatorname{Der} L$ ve $x, y \in L$ için $[D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] = (\operatorname{ad} Dx)(y)$'dir, dolayısıyla $[D, \operatorname{ad} x] = \operatorname{ad}(Dx)$ yine bir iç türetmedir.

::: example ex:lalg-outer-derivations (İç türetme olmayan türetmeler)
Heisenberg cebirinde $D$, $Dx = x$, $Dy = 0$ ve $Dz = z$ olan doğrusal dönüşüm olsun. $(x, y)$ ikilisinde $D[x, y] = Dz = z$ ve $[Dx, y] + [x, Dy] = z$'dir. $(x, z)$ ve $(y, z)$ üzerinde her iki taraf da $0$'dır. Demek ki $D$ bir türetmedir. Bir iç türetme değildir, çünkü her $\operatorname{ad} u$ merkezî $z$ elemanını sıfırlar, oysa $Dz = z$'dir.

Karakteristiği $2$'den farklı bir cisim üzerindeki $\mathfrak{gl}_2$'de $D(x) = (\operatorname{tr} x) I$ koyun. O zaman $D[x, y] = 0$ ve $[Dx, y] + [x, Dy] = (\operatorname{tr} x)[I, y] + (\operatorname{tr} y)[x, I] = 0$'dır. Demek ki $D$ bir türetmedir ve bir iç türetme değildir, çünkü her $\operatorname{ad} u$ merkezî $I$ elemanını sıfırlar, oysa $D(I) = 2I$'dır.
:::

## Doğrusal cebirle türetmeler

$L$'nin, yapı sabitleri $c_{ij}^{k}$ olan bir $x_1, \dots, x_n$ tabanı olsun. $D x_a = \sum_b d_{ab} x_b$ yazın. $D[x_i, x_j] = [Dx_i, x_j] + [x_i, Dx_j]$'yi yapı sabitleriyle açın ve $x_l$'nin katsayılarını karşılaştırın:
$$ \sum_{k=1}^{n} c_{ij}^{k} d_{kl} - \sum_{a=1}^{n} c_{aj}^{l} d_{ia} - \sum_{a=1}^{n} c_{ia}^{l} d_{ja} = 0 \qquad (1 \le i, j, l \le n) . $$ {#eq:lalg-der-system}
Bunlar, $n^2$ bilinmeyen $d_{ab}$ üzerinde $n^3$ doğrusal denklemdir ve $\operatorname{Der} L$ bunların çözümlerinin uzayıdır.

::: algorithm alg:lalg-derivations (Bir Lie cebirinin türetmeleri)
Girdi: tabanı $x_1, \dots, x_n$ olan bir $L$ Lie cebirinin $c_{ij}^{k}$ yapı sabitleri. Çıktı: $\operatorname{Der} L$'nin, $n \times n$ matrisler $(d_{ab})$ olarak bir tabanı.

1. Her $(i, j, l)$ üçlüsü için @eq:lalg-der-system denklemini, her $d_{ab}$ bilinmeyeni için bir tane olmak üzere $n^2$ katsayılı bir satır olarak yazın.
2. Bu $n^3$ satırın matrisini $\mathbb{Q}$ üzerinde indirgenmiş basamak biçimine getirin.
3. Her serbest bilinmeyen için, onu $1$, öteki serbest bilinmeyenleri $0$ yapın ve pivot bilinmeyenlerini çözün. Çözümleri döndürün.
:::

İkinci adımın maliyeti en çok yaklaşık $n^7$ işlemdir ve $n \le 8$ için çalıştırma bir saniyeden az sürer.

```go file=examples/A9/brackets/brackets.go region=derivations
n := len(t)
var rows [][]*big.Rat // one equation for each i, j and each coordinate l
for i := range n {
    for j := range n {
        for l := range n {
            r := make([]*big.Rat, n*n)
            for k := range r {
                r[k] = new(big.Rat)
            }
            for k := range n { // D[x_i, x_j] = sum_k C[i][j][k] D x_k
                r[k*n+l].Add(r[k*n+l], t[i][j][k])
            }
            for a := range n { // minus [D x_i, x_j] and minus [x_i, D x_j]
                r[i*n+a].Sub(r[i*n+a], t[a][j][l])
                r[j*n+a].Sub(r[j*n+a], t[i][a][l])
            }
            rows = append(rows, r)
        }
    }
}
return kernel(rows, n)
```

Program aşağıdaki boyutları verir. Merkezi, $\operatorname{ad} x_i$ dönüşümlerinin ortak çekirdeği olarak hesaplar.

| Lie cebiri $L$ | $\dim L$ | $\dim Z(L)$ | iç | $\dim \operatorname{Der} L$ |
|---|---|---|---|---|
| $[x, y] = y$ | $2$ | $0$ | $2$ | $2$ |
| Heisenberg | $3$ | $1$ | $2$ | $6$ |
| $\mathfrak{b}_2$ | $3$ | $1$ | $2$ | $4$ |
| $\mathfrak{sl}_2$ | $3$ | $0$ | $3$ | $3$ |
| $\mathfrak{gl}_2$ | $4$ | $1$ | $3$ | $4$ |
| $\mathfrak{sl}_3$ | $8$ | $0$ | $8$ | $8$ |

$[x, y] = y$ olan cebirde, $\mathfrak{sl}_2$'de ve $\mathfrak{sl}_3$'te her türetme bir iç türetmedir; @exr:lalg-der-two bunu birincisi için ispatlar. Heisenberg cebirinin dört fazla boyutu vardır; bunları @exr:lalg-heisenberg-der bulur. $\mathfrak{gl}_2$'de fazla boyut $x \mapsto (\operatorname{tr} x) I$'dır. Bölüm 4, $\mathfrak{sl}_2$ ve $\mathfrak{sl}_3$ satırlarını açıklar: $\mathbb{C}$ üzerindeki yarı basit bir Lie cebirinin her türetmesi bir iç türetmedir.

::: check chk:lalg-derivations
1. Bir $D$ türetmesinin $Z(L)$ merkezini kendi içine gönderdiğini gösterin.
2. Bir türetmenin $[L, L]$ türetilmiş cebirini kendi içine gönderdiğini gösterin.
3. Boyutu $n$ olan değişmeli bir Lie cebirinde $\operatorname{Der} L$ nedir ve hangi türetmeler iç türetmedir?
:::
