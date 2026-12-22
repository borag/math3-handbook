---
title: "Killing formlarını hesaplama"
source: content/A9-lie-algebras/04-killing-form/03-kill-computing.md
source_hash: "a3a7ce69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$ herhangi bir cisimdir ve karakteristiğini, önemli olduğu yerde belirtiriz.

## Genel doğrusal cebir

::: lemma lem:kill-sandwich (İki yandan çarpmanın izi) {lean="none: a trace computation over the basis of matrix units; Mathlib does not state the trace of the maps z to azb and z to azᵀb"}
$a$ ve $b$, $k$ üzerinde $n \times n$ matrisler olsun. $n \times n$ matrisler üzerindeki $z \mapsto azb$ doğrusal dönüşümünün izi $\operatorname{tr} a \operatorname{tr} b$'dir. $z \mapsto az^{\mathsf T}b$ dönüşümünün izi $\operatorname{tr}(ab^{\mathsf T})$'dir.
:::

::: proof
Bir doğrusal dönüşümün izi, her taban vektörünün kendi görüntüsündeki katsayısının, bir taban üzerinden alınan toplamıdır. Taban $E_{ij}$'dir. $aE_{ij}b$'nin $(i, j)$ elemanı $a_{ii}b_{jj}$'dir ve $i$ ile $j$ üzerinden toplam $\operatorname{tr} a \operatorname{tr} b$'dir. $aE_{ji}b$'nin $(i, j)$ elemanı $a_{ij}b_{ij}$'dir ve toplam $\sum_{i,j} a_{ij}b_{ij} = \operatorname{tr}(ab^{\mathsf T})$'dir.
:::

::: proposition prop:kill-sl-n ($\mathfrak{gl}_n$ ve $\mathfrak{sl}_n$'nin Killing formları) {lean="none: a computation of the Killing form in a basis; Mathlib does not state the Killing form of gl n or sl n"}
$k$ herhangi bir cisim olsun.

1. $\mathfrak{gl}_n$ üzerinde $\kappa(x, y) = 2n\operatorname{tr}(xy) - 2\operatorname{tr} x \operatorname{tr} y$'dir.
2. $\mathfrak{sl}_n$ üzerinde $\kappa(x, y) = 2n\operatorname{tr}(xy)$'dir.
:::

::: proof
$z \in \mathfrak{gl}_n$ için
$$ \operatorname{ad} x \operatorname{ad} y \, z = x(yz - zy) - (yz - zy)x = xyz - xzy - yzx + zyx . $$
@lem:kill-sandwich gereğince dört terimin izleri $n\operatorname{tr}(xy)$, $\operatorname{tr} x \operatorname{tr} y$, $\operatorname{tr} y \operatorname{tr} x$ ve $n\operatorname{tr}(yx)$'tir. İşaretlerle birlikte bu, 1. maddedir. Şimdi $\mathfrak{sl}_n$, $\mathfrak{gl}_n$'nin bir idealidir, dolayısıyla @prop:kill-ideal-restriction gereğince Killing formu, 1. maddedeki formun kısıtlamasıdır ve burada $x$ ile $y$'nin izleri $0$'dır.
:::

1\. madde, $\mathfrak{gl}_n$ üzerinde birim matrisin radikalin içinde olduğunu gösterir: $\kappa(I, y) = 2n\operatorname{tr} y - 2n\operatorname{tr} y = 0$. Karakteristik $2$ dışında, $\mathfrak{gl}_2$ üzerinde formun rankı $3$'tür ve radikali $I$'nın gerdiği doğrudur (@fig:kill-gl2).

::: figure fig:kill-gl2 {fig=a9-kill-gl2 width=0.85}
$\mathbb{R}$ üzerinde $\mathfrak{gl}_2$'nin Killing formu. Solda: $E_{11}$, $E_{12}$, $E_{21}$, $E_{22}$ tabanındaki matrisi; sıfırdan farklı altı elemanı gölgelidir. Sağda: $\operatorname{diag}(a, d)$ köşegen matrislerinin düzlemi; burada $\kappa(x, x) = 2(a - d)^2$'dir. Kalın doğru radikaldir, yani birim matrisin gerdiği doğrudur. $a - d = 1$ ve $a - d = -1$ ince doğrularının her birinin üzerinde $\kappa(x, x) = 2$'dir.
:::

::: example ex:kill-sl3 ($\mathfrak{sl}_3$'ün Killing formu)
$\mathfrak{sl}_3$ üzerinde $\kappa(x, y) = 6\operatorname{tr}(xy)$'dir. $i \neq j$ olan altı $E_{ij}$'den ve $h_1 = E_{11} - E_{22}$, $h_2 = E_{22} - E_{33}$'ten oluşan tabanı kullanırız. O zaman $\kappa(E_{ij}, E_{ji}) = 6$, $\kappa(h_1, h_1) = \kappa(h_2, h_2) = 12$ ve $\kappa(h_1, h_2) = -6$'dır. Öteki değerler $0$'dır. Demek ki matrisin $E_{ij}$, $E_{ji}$ çiftleri için üç, $h_1$, $h_2$ için bir bloğu vardır (@fig:kill-gram-sl3) ve
$$ \det = \begin{vmatrix} 0 & 6 \\ 6 & 0 \end{vmatrix}^3 \begin{vmatrix} 12 & -6 \\ -6 & 12 \end{vmatrix} = (-36)^3 \cdot 108 = -5038848 = -3 \cdot 6^8 . $$
Demek ki $\kappa$, ancak ve ancak $k$'nin karakteristiği ne $2$ ne de $3$ ise dejenere değildir.
:::

::: figure fig:kill-gram-sl3 {fig=a9-kill-gram-sl3 width=0.55}
$\kappa$'nın $\mathfrak{sl}_3$ üzerinde $E_{12}$, $E_{13}$, $E_{21}$, $E_{23}$, $E_{31}$, $E_{32}$, $h_1$, $h_2$ tabanındaki $8 \times 8$ matrisi. Sıfırdan farklı on eleman gölgelidir ve yazılmıştır, öteki $54$ eleman $0$'dır.
:::

## Ortogonal ve simplektik cebirler

Çarpık simetrik $n \times n$ matrislerin uzayı için $\mathfrak{so}_n$ yazın. Büyüklüğü $2n \times 2n$ olan, $x^{\mathsf T}J + Jx = 0$ koşulunu sağlayan $x$ matrislerinin uzayı için $\mathfrak{sp}_{2n}$ yazın. Burada $J$'nin üst satırlarındaki bloklar $0$, $I_n$, alt satırlarındaki bloklar $-I_n$, $0$'dır. Demek ki $J^{\mathsf T} = -J = J^{-1}$'dir.

::: proposition prop:kill-classical ($\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$'nin Killing formları) {lean="none: a computation of the Killing forms of so n and sp 2n in a basis; Mathlib does not state them"}
$k$'nin karakteristiği $2$'den farklı olsun.

1. $\mathfrak{so}_n$ üzerinde $\kappa(x, y) = (n - 2)\operatorname{tr}(xy)$'dir.
2. $\mathfrak{sp}_{2n}$ üzerinde $\kappa(x, y) = (2n + 2)\operatorname{tr}(xy)$'dir.
:::

::: proof
$N$, matrislerin büyüklüğü olsun; yani 1. maddede $N = n$, 2. maddede $N = 2n$'dir. 1. maddede $\sigma(z) = -z^{\mathsf T}$, 2. maddede $\sigma(z) = Jz^{\mathsf T}J$ koyun. O zaman $\sigma$ doğrusaldır ve $J^{\mathsf T} = -J$ ile $J^2 = -I$ gereğince $\sigma(\sigma(z)) = z$'dir. Her maddenin $L$ cebiri, $\sigma(z) = z$ olan $z$'lerin uzayıdır: $z^{\mathsf T}J = -Jz$'yi soldan $J$ ile çarpın.

$x, y \in L$ olsun ve $T$, $\mathfrak{gl}_N$'nin tamamı üzerindeki $\operatorname{ad} x \operatorname{ad} y$ dönüşümü olsun. $P = \tfrac12(\mathrm{id} + \sigma)$ dönüşümü $\mathfrak{gl}_N$'yi $L$ üzerine gönderir ve $L$ üzerinde birim dönüşümdür. Demek ki $TP$, $\mathfrak{gl}_N$'yi $L$'nin içine gönderir ve $L$ üzerinde $T$ ile aynıdır, dolayısıyla
$$ \kappa_L(x, y) = \operatorname{tr}(T|_L) = \operatorname{tr}(TP) = \tfrac12\operatorname{tr} T + \tfrac12\operatorname{tr}(T\sigma) . $$
$\operatorname{tr} \sigma(z) = -\operatorname{tr} z$ olduğundan $L$'nin bir elemanının izi $0$'dır. 2. maddede bu, $\operatorname{tr}(Jz^{\mathsf T}J) = \operatorname{tr}(z^{\mathsf T}J^2)$ eşitliğini kullanır. Demek ki @prop:kill-sl-n gereğince $\operatorname{tr} T = 2N\operatorname{tr}(xy)$'dir.

Madde 1'de $T\sigma(z) = -xyz^{\mathsf T} + xz^{\mathsf T}y + yz^{\mathsf T}x - z^{\mathsf T}yx$'tir. @lem:kill-sandwich gereğince izi $-\operatorname{tr}(xy) + \operatorname{tr}(xy^{\mathsf T}) + \operatorname{tr}(yx^{\mathsf T}) - \operatorname{tr}((yx)^{\mathsf T})$'dir. $x^{\mathsf T} = -x$ ve $y^{\mathsf T} = -y$ ile bu, $-4\operatorname{tr}(xy)$'dir. Demek ki $\kappa_L(x, y) = \tfrac12(2n - 4)\operatorname{tr}(xy)$'dir.

Madde 2'de $T\sigma(z) = xyJz^{\mathsf T}J - xJz^{\mathsf T}Jy - yJz^{\mathsf T}Jx + Jz^{\mathsf T}Jyx$'tir. Birinci terimin izi $\operatorname{tr}(xyJJ^{\mathsf T}) = \operatorname{tr}(xy)$'dir. İkincininki $-\operatorname{tr}(xJ(Jy)^{\mathsf T}) = -\operatorname{tr}(xJy^{\mathsf T}J^{\mathsf T}) = \operatorname{tr}(xJy^{\mathsf T}J) = \operatorname{tr}(xy)$, üçüncününki de aynı biçimde $\operatorname{tr}(yx)$'tir. Dördüncününki $\operatorname{tr}(J(Jyx)^{\mathsf T}) = \operatorname{tr}((yx)^{\mathsf T}J^{\mathsf T}J) = \operatorname{tr}(yx)$'tir. Toplam $4\operatorname{tr}(xy)$ ve $\kappa_L(x, y) = \tfrac12(4n + 4)\operatorname{tr}(xy)$'dir.
:::

Üç ailenin sabitleri @fig:kill-constants içindedir. $\mathfrak{so}_2$ değişmeli olduğundan, $n = 2$ için $\mathfrak{so}_n$'nin sabiti $0$'dır. $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$ ve $[e_3, e_1] = e_2$ olan $\mathfrak{so}_3$ üzerinde @exr:kill-so3, $\kappa(u, v) = -2\, u \cdot v$ bulur; determinantı $-8$'dir.

::: figure fig:kill-constants {fig=a9-kill-constants width=0.8}
$2$'den $6$'ya kadar olan $n$'ler için $\kappa(x, y) = c\operatorname{tr}(xy)$ eşitliğindeki $c$ sabitleri: $\mathfrak{sl}_n$ için $2n$, $\mathfrak{so}_n$ için $n - 2$ ve $\mathfrak{sp}_{2n}$ için $2n + 2$. Her sabit kendi noktasının yanına yazılmıştır.
:::

## Yapı sabitlerinden Killing formu

$x_1, \dots, x_d$, $L$'nin, $[x_i, x_j] = \sum_l c_{ij}^l x_l$ olan bir tabanı olsun. $\operatorname{ad} x_i \operatorname{ad} x_j \, x_a$'da $x_a$'nın katsayısı $\sum_b c_{ja}^b c_{ib}^a$'dır. $a$ üzerinden toplamak
$$ \kappa(x_i, x_j) = \sum_{a, b = 1}^{d} c_{ia}^{b}\, c_{jb}^{a}, $$ {#eq:kill-gram}
verir; burada $a$ ve $b$ adlarının yerlerini değiştirdik.

::: algorithm alg:kill-gram (Killing formunun matrisi)
Girdi: tabanı $x_1, \dots, x_d$ olan bir Lie cebirinin $c_{ij}^l$ yapı sabitleri. Çıktı: elemanları $\kappa(x_i, x_j)$ olan $d \times d$ matris.

1. Her $(i, j)$ çifti için $0$ toplamıyla başlayın.
2. Her $(a, b)$ çifti için toplama $c_{ia}^{b} c_{jb}^{a}$'yı ekleyin.
3. Toplamların matrisini döndürün.
:::

Go paketi bunu, $c_{ia}^{b}$ için `c[i][a][b]` kullanarak $\mathbb{Q}$ üzerinde çalıştırır.

```go file=examples/A9/killing/killing.go region=gram
t := new(big.Rat)
for i := range d {
    for j := range d {
        for a := range d {
            for b := range d { // the entry (a, b) of ad x_j times the entry (b, a) of ad x_i
                k[i][j].Add(k[i][j], t.Mul(c[i][a][b], c[j][b][a]))
            }
        }
    }
}
return k
```

Paketin testleri $\mathfrak{sl}_2$ için $-128$, $\mathfrak{sl}_3$ için $-5038848$ ve $\mathfrak{so}_3$ için $-8$ determinantlarını bulur. $\mathfrak{so}_4$ için de, $i < j$ olan $E_{ij} - E_{ji}$'lerin tabanında $4096$ bulurlar.

::: check chk:kill-computing
1. $h = E_{11} - E_{22}$ ve $n \ge 2$ için $\mathfrak{sl}_n$'de $\kappa(h, h)$'yi bulun.
2. Hangi $n \ge 1$'ler için $\mathfrak{sp}_{2n}$'nin $\mathbb{F}_5$ üzerindeki Killing formu $0$'a eşittir?
3. @eq:kill-gram eşitliğini kullanarak, tabanı $x$, $y$ olan ve $[x, y] = y$ olan cebirde $\kappa(x, x)$'i bulun.
:::
