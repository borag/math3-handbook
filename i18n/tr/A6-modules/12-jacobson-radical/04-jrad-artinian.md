---
title: Artin halkasının radikali
source: content/A6-modules/12-jacobson-radical/04-jrad-artinian.md
source_hash: "aeb27b31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Radikal nilpotenttir

Kısım 12.2'deki örneklerde sonlu halkaların radikalleri nilpotentti. Artin halkası olmayan $k[[x]]$ halkasının radikali $(x)$ ise nil bile değildi. Farkı azalan zincir koşulu açıklar.

::: theorem thm:jrad-artinian-nilpotent (Artin halkasının radikali nilpotenttir)
$R$ bir sol Artin halkası ve $J = J(R)$ olsun. O zaman bir $k$ için $J^k = 0$ olur. Yani $J$, $R$'nin en büyük nilpotent sol idealidir ve aynı zamanda en büyük nil sol idealidir.
:::

::: proof
$J \supseteq J^2 \supseteq J^3 \supseteq \cdots$ sol ideal zinciri durur, dolayısıyla $J^k = J^{k+1} = \cdots$ olacak şekilde bir $k$ vardır. $I = J^k$ olsun, böylece $I^2 = I$ olur ve $I \neq 0$ olduğunu varsayalım. $IL \neq 0$ olan sol idealler $L$ kümesi $R$'yi içerir, bu yüzden minimal bir $L$ elemanı vardır (@def:flen-artinian-module). $IL \neq 0$ olduğundan $Ia \neq 0$ olan bir $a \in L$ vardır. Şimdi $Ia$, $L$'nin içinde bir sol idealdir ve $I(Ia) = I^2 a = Ia \neq 0$ olur. Minimallik gereğince $Ia = L$ olur, yani bir $x \in I \subseteq J$ için $a = xa$ olur. O zaman $(1 - x)a = 0$ olur ve @thm:jrad-characterizations gereğince $1 - x$ tersinir elemandır, dolayısıyla $a = 0$ olur. Bu, $Ia \neq 0$ ile çelişir. Demek ki $J^k = 0$ olur.

Nilpotent bir sol ideal nildir ve nil bir sol ideal @prop:jrad-nil-in-radical gereğince $J$'nin içinde yer alır. $J$ nilpotent olduğundan, iki türden de sol idealler arasında en büyüğüdür.
:::

Demek ki sol Artin halkasında radikal nilpotent elemanlardan oluşur. Her basit modülü $J$ sıfırlar, dolayısıyla basit $R$-modülleri, basit $R/J$-modülleridir. Sonraki teorem $R/J$'nin yarı basit olduğunu gösterir, bu yüzden bu modülleri Bölüm 11 sıralar.

## Bölüm halkası yarı basittir

::: theorem thm:jrad-semisimple-quotient (Radikale göre bölüm halkası)
$R$ bir sol Artin halkası ve $J = J(R)$ olsun.

1. $R/J$ bir yarı basit halkadır.
2. $R$ ancak ve ancak $J = 0$ ise yarı basittir.
:::

::: proof
1. $R/J$ halkası, $R$'nin bir bölüm halkası olarak sol Artin halkasıdır (@prop:flen-extension). $L/J$, $R/J$'nin nilpotent bir sol ideali olsun ve $L^m \subseteq J$ olsun. @thm:jrad-artinian-nilpotent ile gelen $J^k = 0$ eşitliğiyle $L^{mk} \subseteq J^k = 0$ olur, yani $L$ nilpotenttir ve $L \subseteq J$ olur. Böylece $L/J = 0$ olur ve @thm:artw-no-nilpotent gereğince $R/J$ yarı basittir.

2. $J = 0$ ise $R \cong R/J$ olur ve madde 1 gereğince yarı basittir. $R$ yarı basitse @thm:jrad-artinian-nilpotent gereğince $J$ nilpotent bir sol idealdir, dolayısıyla @thm:artw-no-nilpotent gereğince $J = 0$ olur.
:::

Yarı basit bir halka sonlu uzunluğa sahip olduğundan (@cor:ssm-ring-finite), bir halka ancak ve ancak sol Artin halkası olup $J(R) = 0$ ise yarı basittir. İki koşul da gereklidir: $\mathbb{Z}$ için $J = 0$ olur ve Artin halkası değildir, $T_2(k)$ ise Artin halkasıdır ve $J \neq 0$ olur.

@thm:artw-artin-wedderburn gereğince $R/J \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$ olur ve $R$'nin izomorfizma farkıyla tam olarak $r$ basit modülü vardır. Üç örnek:

- $T_n(k)/J \cong k^n$ olur, bu yüzden $T_n(k)$'nin $n$ basit modülü $S_1, \dots, S_n$ vardır. Her biri $k$'dır ve $a$ bunun üzerine köşegen elemanı $a_{ii}$ olarak etki eder.
- $\mathbb{F}_p[C_p]/J \cong \mathbb{F}_p$ olur, bu yüzden tek basit modül $\mathbb{F}_p$'dir ve $g$ bunun üzerine $1$ olarak etki eder.
- $t^3 - 1 = (t - 1)(t^2 + t + 1)$ olduğundan $\mathbb{F}_2[C_6]/J \cong \mathbb{F}_2[t]/(t^3 - 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$ olur. Böylece boyutları $1$ ve $2$ olan iki basit modül vardır.

## Sonlu boyutlu cebirler

$A$, bir $k$ cismi üzerinde sonlu boyutlu bir cebir olsun. Bir sol ideal bir alt uzay olduğundan $A$ sol Artin halkasıdır.

::: proposition prop:jrad-finite-dimensional (Bir cebirin radikali)
$A$, bir $k$ cismi üzerinde sonlu boyutlu bir cebir olsun.

1. Ancak ve ancak her $a \in A$ için $ax$ nilpotent ise $x \in J(A)$ olur.
2. $\operatorname{char} k = 0$ ise, ancak ve ancak her $a \in A$ için $\operatorname{tr}(L_{ax}) = 0$ ise $x \in J(A)$ olur; burada $L_y : A \to A$, $z \mapsto yz$ dönüşümüdür.
:::

::: proof
1. $x \in J(A)$ ise @thm:jrad-artinian-nilpotent gereğince $ax \in J(A)$ nilpotenttir. Tersine, her $ax$ nilpotent ise $Ax$ nil bir sol idealdir. @prop:jrad-nil-in-radical gereğince $J(A)$'nın içinde yer alır ve $x = 1 \cdot x \in J(A)$ olur.

2. $x \in J(A)$ ise $ax$ nilpotenttir, dolayısıyla $L_{ax}$ nilpotenttir ve izi $0$'dır. Tersine, $I$, bütün $a$ için $\operatorname{tr}(L_{ax}) = 0$ olan $x$'lerin kümesi olsun. $I$ bir alt uzaydır ve $\operatorname{tr}(L_{a(bx)}) = \operatorname{tr}(L_{(ab)x}) = 0$ olduğundan bir sol idealdir. $y \in I$ olsun. $L_{y^j} = L_y^j$ olduğundan $a = y^{j-1}$ almak her $j \geq 1$ için $\operatorname{tr}(L_y^j) = 0$ verir. $\mu_1, \dots, \mu_s$, $L_y$'nin bir cebirsel kapanıştaki farklı sıfırdan farklı özdeğerleri olsun ve katlılıkları $c_1, \dots, c_s$ olsun. O zaman $j = 1, \dots, s$ için $\sum_i c_i \mu_i^j = 0$ olur. $(\mu_i^j)$ matrisi, bir Vandermonde matrisi ile $\mu_i$'lerin köşegen matrisinin çarpımıdır, dolayısıyla tersinirdir ve $k$ içinde her $c_i = 0$ olur. Karakteristik $0$ olduğunda bu, $s = 0$ olmasını gerektirir. Böylece $L_y$ nilpotenttir ve büyük $N$ için $y^N = L_y^N(1) = 0$ olur, yani $y$ nilpotenttir. Demek ki $I$ nildir ve @prop:jrad-nil-in-radical gereğince $I \subseteq J(A)$ olur.
:::

Madde 2, karakteristik $p$ için geçersizdir. $\mathbb{F}_2[C_2]$ içinde $L_1$ bir düzlemin birim dönüşümüdür ve izi $2 = 0$ olur, $L_g$ ise $1, g$ tabanını yer değiştirir ve izi $0$ olur. Böylece bütün izler sıfırdır, oysa $J = \mathbb{F}_2(1 + g)$ bir doğrudur.

Önerme, $J(A)$'yı hesaplamanın bir yolunu verir.

::: algorithm alg:jrad-radical (Küçük bir cebirin radikali)
Girdi: $\mathbb{Q}$ ya da küçük bir $\mathbb{F}_p$ cismi üzerinde, $e_i e_j = \sum_l c_{ijl} e_l$ yapı sabitleriyle verilen bir $A$ cebiri. Çıktı: $J(A)$'nın bir tabanı.

1. $\mathbb{Q}$ üzerinde: $T_{ij} = \operatorname{tr}(L_{e_i e_j})$ matrisini kurun ve $\{ x : Tx = 0 \}$ çekirdeğinin bir tabanını döndürün
2. $\mathbb{F}_p$ üzerinde: $A$'nın nilpotent olan $x$ elemanlarını listeleyin; her $a \in A$ için $ax$ nilpotent olanları tutun, $A$ değişmeli ise hepsini tutun; tutulan kümenin bir tabanını döndürün
3. sonucun bir alt uzay, iki yanlı bir ideal ve nilpotent olduğunu kontrol edin
:::

$\operatorname{tr}(L_{ax})$, $a$ ve $x$ bakımından doğrusal olduğundan, 1. adım için yalnızca $a = e_i$ yeterlidir ve $\operatorname{tr}(L_{e_i x}) = \sum_j T_{ij} x_j$ olur. `examples/A6/radical` içindeki `RadicalQ` fonksiyonu 1. adımı yapar:

```go file=examples/A6/radical/radical.go region=trace
// T[i][j] = tr(L_{e_i e_j}), the sum over k of the e_k-coefficient
// of (e_i e_j) e_k.
t := make([][]*big.Rat, a.N)
for i := range a.N {
    t[i] = zeroRat(a.N)
    for j := range a.N {
        for k := range a.N {
            prod := a.Mul(a.Table[i][j], unitRat(a.N, k))
            t[i][j].Add(t[i][j], prod[k])
        }
    }
}
basis := kernelQ(t) // the x with T x = 0
```

`RadicalFp` fonksiyonu, $p^{\dim A}$ elemanın hepsini tarayarak $\mathbb{F}_p$ üzerinde 2. adımı yapar. $N$ boyutunda bir $y$ elemanı ancak ve ancak $y^{N+1} = 0$ ise nilpotenttir.

```go file=examples/A6/radical/radical.go region=search
all := a.Elements()
comm := a.Commutative()
var rad [][]int
for _, x := range all {
    if !a.IsNilpotent(x) {
        continue // each element of J(A) is nilpotent
    }
    in := true
    if !comm { // else r x is nilpotent with x
        for _, r := range all {
            if !a.IsNilpotent(a.Mul(r, x)) {
                in = false
                break
            }
        }
    }
    if in {
        rad = append(rad, x)
    }
}
```

İki fonksiyon da 3. adımla biter ve testler, kontrolün ideal olmayan bir kümeyi, alt uzay olmayan bir kümeyi ve cebirin tamamını reddettiğini gösterir. $T_4(\mathbb{Q})$ için program $\dim J = 6$ bulur. $S_3$ simetrik grubu için $\dim J(\mathbb{F}_3[S_3]) = 4$ bulur, $J(\mathbb{F}_2[S_3])$ ise $1$ boyutludur ve grubun elemanlarının toplamı tarafından gerilir. Böylece yarı basit bölüm $\mathbb{F}_2[S_3]/J$ için boyut $5$, $\mathbb{F}_3[S_3]/J$ için boyut $2$ olur.

::: check chk:jrad-artinian
1. $R = \mathbb{Z}/72$ için $J^k = 0$ olan en küçük $k$ değerini ve $R$'nin basit modüllerini bulun.
2. $\mathbb{F}_3[C_3]$ içinde $\operatorname{tr}(L_1)$, $\operatorname{tr}(L_g)$ ve $\operatorname{tr}(L_{g^2})$ değerlerini hesaplayın. @prop:jrad-finite-dimensional önermesinin 2. maddesi burada geçerli mi?
:::
