---
title: Koboyut
source: content/A2-advanced-linear-algebra/02-quotients/05-quo-codimension.md
source_hash: "a59cabce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V/W$ bölüm uzayının boyutu, $V$'nin ne kadarının $W$'nin dışında kaldığını ölçer. Bu boyutun kendine ait bir adı vardır, çünkü $V$ ve $W$ sonsuz boyutlu olduğunda bile sonlu olabilir.

::: definition def:quo-codimension (Koboyut)
$V$'nin bir $W$ alt uzayı için $\operatorname{codim} W = \dim V/W$ sayısına $W$'nin **koboyut**u (codimension) denir.
:::

::: lean def:quo-codimension
:::

$V$ sonlu boyutlu olduğunda @thm:quo-dimension, $\operatorname{codim} W = \dim V - \dim W$ eşitliğini verir. $\mathbb{R}^3$ içindeki bir doğrunun koboyutu 2, bir düzlemin koboyutu 1, $\{0\}$ kümesinin koboyutu 3'tür. Koboyut, $W$'yi $V$ içinden ayıran bağımsız doğrusal koşulları sayar. Boyut ise $W$ içindeki serbest parametreleri sayar.

## Sonsuz boyutta sonlu koboyut

Sonsuz boyutlu bir uzayda $\dim V - \dim W$ formülünün anlamı yoktur, ama koboyut yine de küçük olabilir.

::: example ex:quo-polys-vanishing (Verilen değerleri alan polinomlar)
$V = \mathbb{R}[x]$ içinde $W$, $p(1) = p(2) = p(3) = 0$ olan polinomların kümesi olsun. $V$'den $\mathbb{R}^3$'e giden $p \mapsto (p(1), p(2), p(3))$ dönüşümü doğrusaldır, çekirdeği $W$'dir ve örtendir. $(x - 2)(x - 3)/2$ polinomu $(1, 0, 0)$'a gider. Aynı biçimde ikinci dereceden polinomlar $(0, 1, 0)$ ve $(0, 0, 1)$'i verir. Böylece $V/W \cong \mathbb{R}^3$ olur ve $W$ sonsuz boyutlu olduğu hâlde $\operatorname{codim} W = 3$ bulunur.
:::

Örnek genelleştirilebilir. $W$, $F^k$ üzerine örten bir doğrusal dönüşümün çekirdeği ise @thm:quo-first-isomorphism gereğince $\operatorname{codim} W = k$ olur. Tersine, koboyutu $k$ olan bir alt uzay, $V \to V/W \cong F^k$ dönüşümünün çekirdeğidir. Yani koboyutu $k$ olan alt uzaylar, her boyutta, tam olarak $k$ bağımsız doğrusal denklemin çözüm kümeleridir.

## Bir polinoma göre polinomlar

$p$, $F$ üzerinde $d \geq 1$ dereceli bir polinom olsun ve $(p)$ onun $p g$ biçimindeki katlarının kümesi olsun, burada $g \in F[x]$. Bu küme $F[x]$'in bir alt uzayıdır. Kalanlı bölme, $F[x]$ içindeki her $a$ polinomunu $\deg r < d$ olacak biçimde $a = p g + r$ diye yazar ve $r$ kalanı tektir.

::: proposition prop:quo-polys-mod-p (p'ye göre polinomlar)
$1 + (p), x + (p), \dots, x^{d-1} + (p)$ yan kümeleri $F[x]/(p)$ için bir taban oluşturur. Dolayısıyla $\operatorname{codim} (p) = \deg p$ olur.
:::

::: proof
$a + (p)$ yan kümesi, $r$, $a$'nın kalanı olmak üzere $r + (p)$ yan kümesine eşittir. Bu yüzden $1, x, \dots, x^{d-1}$ polinomlarının yan kümeleri $F[x]/(p)$'yi gerer. $\sum_{i<d} c_i x^i$ polinomu $(p)$ içinde yer alıyorsa, $p$'nin derecesi $d$'den küçük olan bir katıdır. O hâlde sıfırdır ve bütün $c_i$ sıfırdır.
:::

::: lean prop:quo-polys-mod-p
:::

Kalan, $a$'nın $(p)$'ye göre normal biçimidir: @alg:quo-normal-form içindeki rolü oynar. Go kodu, derece $d$'den küçük olana kadar $a$'nın en yüksek terimini $p$'nin bir katıyla yok eder. Katsayılar sabit terimden başlayarak saklanır ve `inv`, $p$'nin baş katsayısının tersidir.

```go file=examples/A2/quotient/quotient.go region=polyrem
for k := len(r) - 1; k >= d; k-- {
    if f.IsZero(r[k]) {
        continue
    }
    c := f.Neg(f.Mul(r[k], inv)) // subtract (r_k / p_d) x^(k-d) p
    for i := 0; i <= d; i++ {
        r[k-d+i] = f.Add(r[k-d+i], f.Mul(c, p[i]))
    }
}
```

$\mathbb{R}$ üzerinde $p = x^2 + 1$ için bölüm uzayının tabanı $1 + (p)$, $x + (p)$ yan kümeleridir ve $x^2 + (p) = -1 + (p)$ olur. Yan kümelerin çarpımları da burada iyi tanımlıdır, çünkü $(p)$ herhangi bir polinomla çarpmaya göre kapalıdır. $\mathbb{R}[x]/(x^2 + 1)$, $x + (p)$ elemanı $i$ olmak üzere $\mathbb{C}$'nin bir kopyasıdır. Bölüm 5, $p$ bir operatörün minimal polinomu olmak üzere $F[x]/(p)$'yi kullanır. $\mathbb{F}_2$ üzerinde $x^2 + x + 1$'e göre bölüm uzayı, @exr:fld-four-elements içindeki dört elemanlı cisimdir ve $x + (x^2 + x + 1)$ onun $a$ elemanıdır.

## Hiperdüzlemler ve zincirler

Koboyutu 1 olan bir alt uzay, 0'dan geçen bir [[hyperplane>|hiperdüzlem]]dir. Yukarıdaki argüman gereğince bunlar, her boyutta, tam olarak sıfırdan farklı $V \to F$ doğrusal dönüşümlerinin çekirdekleridir. Bölüm 3 bu dönüşümleri, yani doğrusal fonksiyonelleri inceler ve bir hiperdüzlemin fonksiyonelini sıfırdan farklı bir çarpan farkıyla belirlediğini gösterir.

Koboyut, bir alt uzaylar zinciri boyunca toplanır. $U \subseteq W \subseteq V$ ise @thm:quo-third-isomorphism, $(V/U)/(W/U) \cong V/W$ izomorfizmasını verir ve böylece
$$ \operatorname{codim}_V U = \operatorname{codim}_V W + \operatorname{codim}_W U . $$ {#eq:quo-codim-add}
olur. Burada $\operatorname{codim}_V U$, $U$'nun $V$ içindeki koboyutudur. @thm:quo-dimension içindeki taban, bir $X$ uzayının her $Y$ alt uzayı için $\dim X = \dim Y + \dim X/Y$ olduğunu kardinal sayılar olarak gösterir. Bunu $X = V/U$ ve $Y = W/U$ için uygulayın. $Y$'nin boyutu $\operatorname{codim}_W U$'dur.

::: check chk:quo-codimension
1. $\mathbb{R}[x]$ içinde $p(0) = p'(0) = 0$ olan $p$ polinomları kümesinin koboyutu kaçtır?
2. $\mathbb{R}$ üzerinde $x^4 + x + 1$ polinomunun $x^2 + 1$'e göre kalanını bulun ve $x^4 + x + 1 + (x^2 + 1)$ yan kümesini @prop:quo-polys-mod-p içindeki tabanda yazın.
:::
