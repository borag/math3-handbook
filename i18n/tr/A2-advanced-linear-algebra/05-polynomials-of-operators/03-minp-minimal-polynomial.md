---
title: Minimal polinom
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/03-minp-minimal-polynomial.md
source_hash: "e318c072"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$ üzerindeki operatörler, boyutu $n^2$ olan bir $\operatorname{End}(V)$ vektör uzayı oluşturur: bir tabanda bunlar $n \times n$ matrislerdir. Bu yüzden $n^2 + 1$ tane $I, T, T^2, \dots, T^{n^2}$ operatörü doğrusal bağımlıdır. En az bir $a_i \neq 0$ olmak üzere $a_0 I + a_1 T + \dots + a_{n^2} T^{n^2} = 0$ bağımlılığı, $p(T) = 0$ olan sıfırdan farklı bir $p$ polinomudur. $p$ polinomunun $T$'yi sıfırladığını söyleriz.

::: lemma lem:minp-killing (T'yi sıfırlayan polinomlar)
$m$, $T$'yi sıfırlayan sıfırdan farklı polinomlar arasında derecesi en küçük olan bir monik polinom olsun. O zaman bir $p$ polinomu ancak ve ancak $m$ onu bölüyorsa $T$'yi sıfırlar. Özel olarak $m$ tektir.
:::

::: proof
$p = qm$ ise $p(T) = q(T) m(T) = 0$ olur. Tersine, $p(T) = 0$ olsun ve bölelim: $\deg r < \deg m$ olmak üzere $p = qm + r$. O zaman $r(T) = p(T) - q(T) m(T) = 0$ olur, yani $r$ de $T$'yi sıfırlar. $m$'nin seçiminden $r = 0$ bulunur. $T$'yi sıfırlayan, aynı dereceden ikinci bir monik $m'$ polinomu varsa $m \mid m'$ olur ve $m \mid m'$ koşulunu sağlayan, aynı dereceden iki monik polinom eşittir.
:::

::: lean lem:minp-killing
:::

::: definition def:minp-minimal-polynomial (Minimal polinom)
$T$'nin **minimal polinom**u (minimal polynomial) $m_T$, $m_T(T) = 0$ olan, derecesi en küçük monik polinomdur. Bir kare $A$ matrisinin $m_A$ minimal polinomu da aynı biçimde tanımlanır.
:::

::: lean def:minp-minimal-polynomial
:::

Benzer matrislerin minimal polinomu aynıdır, çünkü $p(S^{-1} A S) = S^{-1} p(A) S$ olur. Böylece $m_T$, $T$'nin herhangi bir tabandaki matrisinin minimal polinomudur. $V \neq \{0\}$ olduğundan $I \neq 0$ olur ve $m_T$'nin derecesi en az $1$'dir.

::: theorem thm:minp-minimal-polynomial (Minimal polinom)
$T$, $F$ cismi üzerinde sonlu boyutlu bir $V \neq \{0\}$ uzayında bir operatör olsun.

1. $m_T$ minimal polinomu vardır ve bir $p$ polinomu ancak ve ancak $m_T \mid p$ ise $T$'yi sıfırlar.
2. $F$ içindeki bir $\lambda$ skaleri ancak ve ancak $m_T(\lambda) = 0$ ise $T$'nin bir özdeğeridir.
:::

::: proof
Birinci madde, yukarıdaki boyut sayımı ile @lem:minp-killing sonucundan çıkar. 2. madde için $v \neq 0$ olmak üzere $Tv = \lambda v$ olsun. @prop:minp-eigen-poly gereğince $0 = m_T(T) v = m_T(\lambda) v$ olur, yani $m_T(\lambda) = 0$. Tersine, $m_T(\lambda) = 0$ olsun. Çarpan teoremine göre $\deg q < \deg m_T$ olmak üzere $m_T = (x - \lambda) q$ yazılır. $m_T$'nin seçiminden $q(T) \neq 0$ olur, dolayısıyla bir $v$ için $w = q(T) v \neq 0$ olur. Ayrıca $(T - \lambda I) w = m_T(T) v = 0$ olduğundan $w$, $\lambda$ özdeğerine ait bir özvektördür.
:::

::: lean thm:minp-minimal-polynomial
:::

Teorem, özdeğerleri determinant kullanmadan verir. Karakteristik polinomun da kökleri özdeğerlerdir ve Kısım 5.4, $m_T$'nin onu böldüğünü gösterir. İkisi, çarpanlarının üslerinde farklı olabilir.

::: example ex:minp-small (Küçük matrislerin minimal polinomları)
1. $m_I = x - 1$ ve $m_0 = x$. Daha genel olarak $m_{cI} = x - c$ olur ve skaler matrisler, minimal polinomunun derecesi $1$ olan matrislerdir.
2. $D = \operatorname{diag}(2, 2, 3)$ için $m_D = (x - 2)(x - 3)$ olur. Bu çarpım her $e_i$ üzerinde $0$ olduğundan $D$'yi sıfırlar. $D$ skaler olmadığı için derecesi $1$ olan hiçbir çarpan $D$'yi sıfırlamaz. Karakteristik polinomu $(x - 2)^2 (x - 3)$'tür.
3. $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ matrisinin karakteristik polinomu $D$ ile aynıdır, ama $(A - 2I)(A - 3I) e_2 = (A - 3I) e_1 = -e_1 \neq 0$ olur. Böylece $m_A = (x - 2)^2 (x - 3)$ bulunur. Bu, $A$ ile $D$'nin benzer olmadığını bir kez daha ispatlar.
4. $\mathbb{R}^2$ uzayının dik açı kadar $R$ dönmesi için $R^2 = -I$ olur. Derecesi $1$ olan hiçbir polinom $R$'yi sıfırlamaz, bu yüzden $m_R = x^2 + 1$ olur. Bunun gerçek kökü yoktur ve $R$'nin gerçek özdeğeri yoktur.
5. @ex:minp-nilpotent-shift içindeki $N$ kaydırması için $m_N = x^n$ olur, çünkü $x^n$, $N$'yi sıfırlar ve onun monik bölenleri yalnızca $x^k$ biçimindedir.
:::

::: definition def:minp-nilpotent (Nilpotent operatör)
Bir $k \geq 1$ için $N^k = 0$ ise $N$ operatörüne **nilpotent operatör** (nilpotent operator) denir.
:::

::: lean def:minp-nilpotent
:::

$N^k = 0$ ise $m_N$, $x^k$'yı böler, dolayısıyla bir $j \leq k$ için $m_N = x^j$ olur. @thm:minp-minimal-polynomial içindeki 2. madde gereğince $N$'nin tek özdeğeri $0$'dır. Sonraki kısım $j \leq n$ olduğunu gösterir, yani boyutu $n$ olan bir uzayda her nilpotent $N$ için $N^n = 0$ olur. @ex:minp-nilpotent-shift içindeki kaydırma ve türev, $j = n$ olan nilpotent operatörlerdir.

Yukarıdaki $D = \operatorname{diag}(2, 2, 3)$ ve $A$ için mümkün olan minimal polinomlar, $(x - 2)^2 (x - 3)$ polinomunun hem $2$ hem de $3$ köklerine sahip monik bölenleridir (@fig:minp-divisor-lattice). Kısım 5.4, $m_T$'nin neden her zaman $\chi_T$'nin bölenleri arasında olduğunu açıklar.

::: figure fig:minp-divisor-lattice {fig=a2-minp-divisor-lattice width=0.7}
$(x - 2)^2 (x - 3)$ polinomunun altı monik böleni; her biri, bir çarpan üstündeki bölenlere bağlanmıştır. $D = \operatorname{diag}(2, 2, 3)$ matrisini sıfırlayan bölenler $m_D = (x - 2)(x - 3)$ polinomunun katlarıdır ve halkalarla işaretlenmiştir. Minimal polinom için her aday hem $2$ hem de $3$ köküne sahip olmalıdır.
:::

## Krylov dizisi

Büyük bir matris için, boyutu $n^2$ olan bir uzayda $I, A, A^2, \dots$ kuvvetlerini taramak yavaştır. Boyutu $n$ olan bir uzayda tek bir vektör işi görür. $V$ içindeki bir $v$ için
$$ v, \; Tv, \; T^2 v, \; T^3 v, \; \dots $$
vektörleri, $v$'nin [Krylov dizisi]{.idx}ni oluşturur. $d$, $T^d v$'nin $v, \dots, T^{d-1} v$ vektörlerinin germesinde olduğu ilk indeks olsun. Bölüm 4, bu germenin $v$'yi içeren en küçük değişmez alt uzay olduğunu gösterdi (@prop:inv-smallest-invariant). $T^d v = c_0 v + c_1 Tv + \dots + c_{d-1} T^{d-1} v$ bağımlılığı bir monik polinom verir:
$$ m_{T,v}(x) = x^d - c_{d-1} x^{d-1} - \dots - c_1 x - c_0 $$
Bu polinom için $m_{T,v}(T) v = 0$ olur. @lem:minp-killing sonucunun argümanı, $V$'nin tamamı yerine $v$ ile uygulandığında, $m_{T,v}$'nin $p(T)v = 0$ olan her $p$ polinomunu böldüğünü gösterir. $m_{T,v}$'ye $v$ vektörünün [minimal polinomu]{.idx} deriz. $m_T(T) v = 0$ olduğundan $m_{T,v}$, $m_T$'yi böler. @fig:minp-krylov, $\mathbb{R}^3$ içinde bir Krylov dizisini gösterir.

::: figure fig:minp-krylov {fig=a2-minp-krylov width=0.6}
$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ için $v = (1, 1, 0)$ vektörünün Krylov dizisi. $v$, $Av = (3, 2, 0)$ ve $A^2 v = (8, 4, 0)$ vektörleri $z = 0$ düzleminde yer alır ve $A^2 v = 4Av - 4v$ olur. Böylece $m_{A,v} = (x - 2)^2$ bulunur.
:::

::: proposition prop:minp-lcm (Vektörlerden minimal polinom) {lean="none: Mathlib has the minimal polynomial and the least common multiple, but not the minimal polynomial as the least common multiple of the local minimal polynomials of a basis"}
$v_1, \dots, v_n$, $V$'nin bir tabanı ise $m_T$, $m_{T,v_1}, \dots, m_{T,v_n}$ polinomlarının en küçük ortak katıdır: hepsinin böldüğü, derecesi en küçük monik polinom.
:::

::: proof
$L$ en küçük ortak kat olsun. Her $m_{T,v_i}$, $m_T$'yi böler, dolayısıyla $L \mid m_T$ olur. Tersine, $m_{T, v_i} \mid L$ olduğundan her $i$ için $L(T) v_i = 0$ olur. Bir tabanda sıfır olan operatör sıfırdır, yani $L(T) = 0$ ve $m_T \mid L$ olur. İkisi de monik olduğundan $L = m_T$ bulunur.
:::

Algoritma, dizinin her yeni vektörünü, satır indirgemede olduğu gibi, öncekilere göre indirger. Her indirgenmiş vektörle birlikte, onu $v$'den üreten polinomu da tutar. $0$'a indirgenen ilk vektör bağımlılığı verir ve onun polinomu $m_{T,v}$'dir. `examples/A2/minpoly` paketi bunu $\mathbb{Q}$ üzerinde çalıştırır. Matrisler uzayında $A$ ile çarpan bir adımla aynı kod $I, A, A^2, \dots$ dizisini dolaşır ve doğrudan $m_A$'yı verir.

::: algorithm alg:minp-krylov (Bir vektörün minimal polinomu)
1. $w = v$ alın ve (indirgenmiş vektör, polinom) ikililerinden oluşan boş bir listeyle başlayın
2. $d = 0, 1, 2, \dots$ için:
3. | $w$'yi listeye göre indirgeyin, $x^d$'yi de saklanan polinomların aynı katlarıyla indirgeyin; sonuçlar $r$ ve $p$ olsun
4. | $r = 0$ ise $p$'nin baş katsayısına bölümünü döndürün
5. | $(r, p)$ ikilisini listeye ekleyin ve $w$ yerine $Tw$ koyun
:::

```go file=examples/A2/minpoly/minpoly.go region=krylov
w := v
for d := 0; ; d++ {
    xd := make([]int64, d+1)
    xd[d] = 1 // w = T^d v comes from the polynomial x^d
    r, p := e.reduce(append([]*big.Rat(nil), w...), poly.New(xd...))
    piv := -1
    for j := range r {
        if r[j].Sign() != 0 {
            piv = j
            break
        }
    }
    if piv < 0 { // T^d v depends on the earlier vectors: p(T) v = 0
        return poly.Monic(p)
    }
    e.vecs, e.polys, e.pivot = append(e.vecs, r), append(e.polys, p), append(e.pivot, piv)
    w = step(w)
}
```

::: example ex:minp-krylov (Krylov dizisi elle)
@ex:minp-small örneğinde 3. maddedeki $A$ matrisini alın. $e_1$ için: $Ae_1 = 2e_1$, yani $m_{A,e_1} = x - 2$. $e_2$ için: $Ae_2 = (1, 2, 0)$ vektörü $e_2$'den bağımsızdır ve $A^2 e_2 = (4, 4, 0) = 4 Ae_2 - 4 e_2$ olur. Böylece $m_{A, e_2} = x^2 - 4x + 4 = (x - 2)^2$ bulunur. $e_3$ için: $m_{A, e_3} = x - 3$. En küçük ortak kat $(x - 2)^2 (x - 3)$'tür, daha önce bulduğumuz gibi.
:::

::: check chk:minp-minimal-polynomial
$P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix}$ izdüşümünün ve $\operatorname{diag}(1, -1, 1)$ matrisinin minimal polinomunu bulun.
:::
