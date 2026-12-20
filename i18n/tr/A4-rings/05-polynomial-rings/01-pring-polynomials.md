---
title: Polinom halkaları
source: content/A4-rings/05-polynomial-rings/01-pring-polynomials.md
source_hash: "898d0b5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $R$ değişmeli bir halka olmak üzere, katsayıları $R$'de olan polinomların $R[x]$ halkasını ve @eq:rng-poly-product çarpım kuralını tanıttı. Bu kısım tanımı kesinleştirir ve derece, tersinir elemanlar ve $R[x]$'ten çıkan homomorfizmaları inceler. Bu bölümde her halka değişmelidir ve $1$ elemanı vardır.

## Dizi olarak polinomlar

$x$ harfi nedir? Okulda bir sayının yerine geçer. Ama $\mathbb{F}_p$ üzerinde $x^p - x$ polinomu, Fermat'nın küçük teoremine (@cor:idom-fermat) göre her noktada sıfırdır ve $x^p - x$ polinomunun sıfır polinomu olmasını istemeyiz. Bu yüzden bir polinom bir fonksiyon değildir. Polinom, katsayılarının listesidir.

::: definition def:pring-polynomial-ring (Polinom halkası)
$R$ değişmeli bir halka olsun. $R$'nin elemanlarından oluşan ve yalnızca sonlu sayıda $a_i \neq 0$ içeren $(a_0, a_1, a_2, \dots)$ dizilerinin kümesine **polinom halkası** (polynomial ring) denir ve bu küme $R[x]$ ile gösterilir. Toplam terim terim alınır. $(a_i)$ ve $(b_j)$ dizilerinin çarpımı, şu şekilde tanımlanan $(c_k)$ dizisidir:
$$ c_k = \sum_{i + j = k} a_i b_j = a_0 b_k + a_1 b_{k-1} + \dots + a_k b_0 . $$
:::

::: lean def:pring-polynomial-ring
:::

Halka aksiyomları doğrudan kontrol edilir. Her $c_k$ toplamı sonludur ve yalnızca sonlu sayıda $c_k$ sıfırdan farklı olabilir. Sıfır $(0, 0, \dots)$, birim eleman $(1, 0, 0, \dots)$ dizisidir. Birleşme özelliği için, $(fg)h$ ve $f(gh)$ çarpımlarının ikisinde de $k$ indisli katsayı, $i + j + l = k$ olan $a_i b_j c_l$ terimlerinin toplamıdır. $R$ değişmeli olduğu için çarpım da değişmelidir.

$x = (0, 1, 0, 0, \dots)$ olsun. Çarpım kuralı, $1$'i $n$ indisinde olan $x^n = (0, \dots, 0, 1, 0, \dots)$ sonucunu verir. $R$'deki $a$ elemanını, Bölüm 1'de yapıldığı gibi $(a, 0, 0, \dots)$ ile özdeşleştirin. O zaman
$$ (a_0, a_1, \dots, a_m, 0, \dots) = a_0 + a_1 x + \dots + a_m x^m , $$
olur ve alışılmış gösterime döneriz. İki polinom, ancak ve ancak katsayıları aynıysa eşittir. Tanımdaki çarpım, @eq:rng-poly-product kuralıdır. @fig:pring-coefficients içindeki resim bunu bir tablo olarak gösteriyor.

::: figure fig:pring-coefficients {fig=a4-pring-coefficients width=0.85}
$(1 + 2x + 3x^2)(4 + 5x)$ çarpımı. Solda: birinci çarpanın katsayıları üstte, ikinci çarpanın katsayıları yanda yer alır ve her hücre kendi satırının ve sütununun çarpımını tutar. Sağda: kesikli çizgiler arasındaki eğik bantlar üzerindeki toplamlar, çarpımın $4, 13, 22, 15$ katsayılarını verir.
:::

::: example ex:pring-coefficients (Tabloyla bir çarpım)
$\mathbb{Z}[x]$ içinde $(1 + 2x + 3x^2)(4 + 5x)$ çarpımının katsayıları şunlardır:
$$ c_0 = 1 \cdot 4 = 4, \quad c_1 = 1 \cdot 5 + 2 \cdot 4 = 13, \quad c_2 = 2 \cdot 5 + 3 \cdot 4 = 22, \quad c_3 = 3 \cdot 5 = 15 . $$
$(\mathbb{Z}/6)[x]$ içinde aynı çarpım $4 + x + 4x^2 + 3x^3$ olur. $(\mathbb{Z}/5)[x]$ içinde $4 + 3x + 2x^2$ olur ve derece düşer, çünkü baş katsayı $15$, $5$ modülünde $0$'dır.
:::

`zpoly` paketi, $\mathbb{Z}$ üzerindeki bir polinomu katsayılarının dilimi olarak saklar ve sabit terim ilk sıradadır. Katsayılar `math/big` paketinin tam sayılarıdır, bu yüzden hiçbir çarpım taşmaz. Çarpım, tanımdaki çift döngüdür:

```go file=examples/A4/zpoly/zpoly.go region=mul
// Mul returns f g. The coefficient of x^k in f g is the sum of a_i b_j over
// i + j = k, the convolution of the two rows of coefficients.
func (f Poly) Mul(g Poly) Poly {
    if f.IsZero() || g.IsZero() {
        return Zero()
    }
    c := make([]*big.Int, len(f.c)+len(g.c)-1)
    for k := range c {
        c[k] = new(big.Int)
    }
    t := new(big.Int)
    for i, a := range f.c {
        for j, b := range g.c {
            c[i+j].Add(c[i+j], t.Mul(a, b))
        }
    }
    return Poly{trim(c)}
}
```

## Derece ve tersinir elemanlar

$f = a_0 + \dots + a_m x^m$ ve $a_m \neq 0$ olan sıfırdan farklı bir polinomun derecesi $m$'dir ve $a_m$ onun baş katsayısıdır. Baş katsayısı $1$ olan polinoma monik denir. Sıfır polinomuna bir derece vermeyiz. Paket onun için $-1$ kullanır.

::: proposition prop:pring-degree (Toplamın ve çarpımın derecesi)
$f$ ve $g$, $R[x]$ içinde baş katsayıları $a$ ve $b$ olan sıfırdan farklı polinomlar olsun.

1. $f + g \neq 0$ ise $\deg(f + g) \leq \max(\deg f, \deg g)$ olur.
2. $fg \neq 0$ ise $\deg(fg) \leq \deg f + \deg g$ olur. $fg$ içinde $x^{\deg f + \deg g}$'nin katsayısı $ab$'dir.
3. $ab \neq 0$ ise $\deg(fg) = \deg f + \deg g$ olur. $R$ bir tamlık bölgesi olduğunda bu, sıfırdan farklı her $f$ ve $g$ için geçerlidir ve $R[x]$ de bir tamlık bölgesidir.
:::

::: proof
$m = \deg f$ ve $n = \deg g$ olsun. $\max(m, n)$'den büyük indisli her katsayı $f$'de ve $g$'de sıfırdır, bu yüzden $f + g$'de de sıfırdır. Çarpımda $c_k$, $i + j = k$ olan $a_i b_j$ terimlerinin toplamıdır. $k > m + n$ için her terimde $i > m$ ya da $j > n$ olur, bu yüzden terim sıfırdır. $k = m + n$ için sıfırdan farklı olabilecek tek terim $a_m b_n = ab$'dir. Bu, 1. ve 2. maddeleri verir. 3. madde, 2. maddeden çıkar. Bir tamlık bölgesinde $a \neq 0$ ve $b \neq 0$ için $ab \neq 0$ olur, dolayısıyla $fg \neq 0$ olur.
:::

::: lean prop:pring-degree
:::

Sıfır bölenleri olan bir halka üzerinde derece düşebilir: $(\mathbb{Z}/6)[x]$ içinde $(2x + 1)(3x + 1) = 6x^2 + 5x + 1 = 5x + 1$.

::: proposition prop:pring-units (Bir polinom halkasının tersinir elemanları)
$R$ bir tamlık bölgesi olsun. O zaman $R[x]$'in tersinir elemanları, $a \in R^{\times}$ olan $a$ sabit polinomlarıdır. Yani $R[x]^{\times} = R^{\times}$.
:::

::: proof
$R$'nin bir tersinir elemanı $a$, aynı tersiyle $R[x]$'in de tersinir elemanıdır. Tersine, $R[x]$ içinde $fg = 1$ olsun. O zaman $f \neq 0$ ve $g \neq 0$ olur ve @prop:pring-degree, $\deg f + \deg g = \deg 1 = 0$ sonucunu verir. Böylece $f = a$ ve $g = b$ sabittir ve $R$ içinde $ab = 1$ olur.
:::

::: lean prop:pring-units
:::

Demek ki $\mathbb{Z}[x]$'in tersinir elemanları $\pm 1$'dir ve $F[x]$'in tersinir elemanları, A2'de olduğu gibi, sıfırdan farklı sabitlerdir. Tamlık bölgesi varsayımı gereklidir: Bölüm 1, $(\mathbb{Z}/4)[x]$ içinde $(2x + 1)^2 = 1$ olduğunu bulmuştu. @exr:pring-nilpotent-units, her değişmeli $R$ halkası için $R[x]$'in bütün tersinir elemanlarını bulur.

## Bir polinom halkasından çıkan dönüşümler

$R[x]$'ten çıkan bir homomorfizma, $R$ üzerinde ne yaptığıyla ve $x$'in görüntüsüyle belirlenir. Üstelik $x$'in görüntüsü için her seçime izin verilir.

::: proposition prop:pring-universal (R[x]'in evrensel özelliği)
$\varphi : R \to S$ değişmeli halkaların bir homomorfizması olsun ve $s \in S$ olsun. $a \in R$ için $\Phi(a) = \varphi(a)$ ve $\Phi(x) = s$ koşullarını sağlayan tek bir $\Phi : R[x] \to S$ halka homomorfizması vardır. Bu homomorfizma şudur:
$$ \Phi(a_0 + a_1 x + \dots + a_m x^m) = \varphi(a_0) + \varphi(a_1) s + \dots + \varphi(a_m) s^m . $$
:::

::: proof
İki özelliği sağlayan bir $\Phi$ homomorfizması için $\Phi(a_i x^i) = \Phi(a_i)\Phi(x)^i = \varphi(a_i) s^i$ olur ve $\Phi$ toplamları korur. Bu yüzden $\Phi$ formülle verilmek zorundadır ve en çok bir tane vardır. Şimdi $\Phi$'yi formülle tanımlayın. Toplamları korur ve $\Phi(1) = \varphi(1) = 1$ olur. $f = \sum a_i x^i$ ve $g = \sum b_j x^j$ polinomlarının çarpımı için
$$ \Phi(f)\Phi(g) = \sum_{i, j} \varphi(a_i)\varphi(b_j) s^{i + j} = \sum_k \Big( \sum_{i + j = k} \varphi(a_i b_j) \Big) s^k = \Phi(fg) . $$
İlk adım $s^i \varphi(b_j) = \varphi(b_j) s^i$ eşitliğini kullanır, bu yüzden $S$'nin değişmeli olması gerekir.
:::

::: lean prop:pring-universal
:::

$\varphi$ açık olduğunda $\Phi(f)$ yerine $f(s)$ yazarız. Önerme, bu cildin homomorfizmalarının çoğunu verir.

::: example ex:pring-universal (x'in değeriyle tanımlanan dönüşümler)
1. $c \in R$ için $R[x] \to R$, $f \mapsto f(c)$ dönüşümü $c$'de değerlendirmedir (Bölüm 1). Burada $S = R$, $\varphi$ birim dönüşüm ve $s = c$'dir.
2. Bir $p$ asalı modülünde indirgeme, her katsayıyı indirgeyen $\mathbb{Z}[x] \to \mathbb{F}_p[x]$ dönüşümüdür. Burada $\varphi : \mathbb{Z} \to \mathbb{F}_p[x]$ indirgemedir ve $s = x$'tir. $f$'nin görüntüsünü $\bar f$ ile yazarız. @sec:pring-gauss-lemma bu dönüşümü kullanır.
3. $R[x]$'ten $R[x]$'e giden $f(x) \mapsto f(x + 1)$ dönüşümü $s = x + 1$'den gelir. $f(x) \mapsto f(x - 1)$ dönüşümü onu geri alır, bu yüzden bu dönüşüm $R[x]$'in bir otomorfizmasıdır. Bölüm 6 bunu polinomların indirgenemezliğini test etmek için kullanır.
4. $x \mapsto i$ olan $\mathbb{Z}[x] \to \mathbb{C}$ dönüşümünün görüntüsü $\mathbb{Z}[i]$'dir. Çekirdeği $(x^2 + 1)$'dir, bu yüzden birinci izomorfizma teoremine (@thm:rquo-first-isomorphism) göre $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ olur.
:::

::: check chk:pring-polynomials
1. $(2 + x + 3x^2)(1 + 4x)$ çarpımını $\mathbb{Z}[x]$ içinde, $(\mathbb{Z}/6)[x]$ içinde ve $(\mathbb{Z}/3)[x]$ içinde hesaplayın ve her çarpımın derecesini verin.
2. $(\mathbb{Z}/9)[x]$ içinde tersinir olan, birinci dereceden bir polinom bulun.
3. $\Phi : \mathbb{Q}[x] \to \mathbb{R}$, $x$'i $\sqrt 2$'ye göndersin. $x^2 - 2$ çekirdekte midir? $x - 2$ çekirdekte midir?
:::
