---
title: Birincil ayrışım
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/05-minp-primary.md
source_hash: "83405fc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$m_T$ aralarında asal parçalara ayrıldığında uzay, her çarpan için bir tane olmak üzere değişmez parçalara ayrılır. Araç Bézout özdeşliğidir, bu kez içine $T$ konmuş hâliyle.

::: lemma lem:minp-coprime-kernels (Aralarında asal çarpanlar)
$p$ ve $q$ aralarında asal polinomlar olsun ve $sp + tq = 1$ olsun. O zaman
$$ \ker (pq)(T) = \ker p(T) \oplus \ker q(T), $$
ve $\ker (pq)(T)$ üzerinde $(tq)(T)$ operatörü, $\ker q(T)$ boyunca $\ker p(T)$ üzerine izdüşümdür.
:::

::: proof
$T$'yi özdeşliğin içine koyun: $s(T) p(T) + t(T) q(T) = I$. $E = (tq)(T)$ ve $E' = (sp)(T)$ olsun, yani $E + E' = I$. $W = \ker (pq)(T)$ olsun. @cor:minp-kernel-invariant gereğince hem $E$ hem $E'$, $W$'yi $W$'nin içine götürür. $W$ içindeki bir $w$ için $p(T) E w = t(T) (pq)(T) w = 0$ olur, yani $Ew$, $\ker p(T)$ içindedir. Aynı biçimde $E'w$, $\ker q(T)$ içindedir. Böylece $w = Ew + E'w$, $\ker p(T)$ içinden bir vektörle $\ker q(T)$ içinden bir vektörün toplamıdır. İki çekirdek de $W$ içinde yer alır. $w$ ikisinde de ise $w = t(T) q(T) w + s(T) p(T) w = 0$ olur. Demek ki toplam direkttir. Son olarak, $E' = s(T)p(T)$ orada $0$ olduğundan $E$, $\ker p(T)$ üzerinde $I$'dır ve $\ker q(T)$ üzerinde $0$'dır. Yani $E$, $\ker q(T)$ boyunca $\ker p(T)$ üzerine izdüşümdür.
:::

::: lean lem:minp-coprime-kernels
:::

::: theorem thm:minp-primary-decomposition (Birincil ayrışım) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not the primary decomposition for irreducible factors of the minimal polynomial with its projections as polynomials in T"}
$m_T = p_1^{e_1} \cdots p_k^{e_k}$ olsun; burada $p_i$ birbirinden farklı monik indirgenemez polinomlardır. $V_i = \ker p_i(T)^{e_i}$ olsun. O zaman:

1. $V = V_1 \oplus \dots \oplus V_k$ ve her $V_i$, $T$ altında değişmezdir;
2. $T|_{V_i}$ kısıtlamasının minimal polinomu $p_i^{e_i}$'dir;
3. $V_i$ üzerine, diğer $V_j$'lerin toplamı boyunca izdüşüm olan $E_i$, $T$'nin bir polinomudur.
:::

::: proof
$f_i = p_i^{e_i}$ ve $q_i = m_T / f_i$ olsun. Hiçbir indirgenemez polinom $q_1, \dots, q_k$'nin hepsini bölmez: $m_T$'yi yalnızca $p_1, \dots, p_k$ böler ve $p_i$, $q_i$'yi bölmez. Bu yüzden $s_1 q_1 + \dots + s_k q_k$ biçimindeki en küçük dereceli monik polinom $1$'dir. İspat, iki polinom yerine $k$ polinomla @prop:minp-bezout ispatının aynısıdır. $s_1 q_1 + \dots + s_k q_k = 1$ olacak biçimde $s_i$'leri seçin ve $E_i = (s_i q_i)(T)$ olsun. O zaman:

- $E_1 + \dots + E_k = I$;
- $i \neq j$ için $E_i E_j = 0$, çünkü $m_T$, $q_i q_j$'yi böler;
- $E_i = E_i (E_1 + \dots + E_k) = E_i^2$, yani her $E_i$ bir izdüşümdür;
- $f_i(T) E_i = s_i(T)\, m_T(T) = 0$, yani $\operatorname{im} E_i \subseteq V_i$;
- $v$, $V_j$ içinde ve $i \neq j$ ise $E_i v = 0$, çünkü $f_j$, $q_i$'yi böler.

$v$, $V_i$ içinde olsun. Son iki olguya göre $v = E_1 v + \dots + E_k v = E_i v$, yani $V_i = \operatorname{im} E_i$. Her $v$ vektörü $E_1 v + \dots + E_k v$ olduğundan $V_i$'ler $V$'yi gerer. $V_i$ içindeki $v_i$'lerle $v_1 + \dots + v_k = 0$ ise $E_j$'yi uygulayın: $E_j v_j = v_j$ dışındaki bütün terimler sıfırlanır, yani $v_j = 0$ olur. Bölüm 4'teki @thm:inv-direct-sum-many gereğince toplam direkttir. Her $V_i$, @cor:minp-kernel-invariant gereğince değişmezdir. Bu, 1. ve 3. maddeleri ispatlar.

İkinci madde için: $f_i$ polinomu $T|_{V_i}$'yi sıfırlar, bu yüzden $T|_{V_i}$'nin minimal polinomu $g$, $f_i$'yi böler. O zaman $g q_i$, $T$'yi sıfırlar: $V_i$ üzerinde $g$ sıfırladığı için, $i \neq j$ olmak üzere $V_j$ üzerinde ise $f_j$, $q_i$'yi böldüğü için. Böylece $m_T = f_i q_i$, $g q_i$'yi böler ve $f_i$, $g$'yi böler. İkisi de moniktir, dolayısıyla $g = f_i$.
:::

$V_i$ uzayları $T$'nin [birincil bileşenleri]{.idx}dir. $V_1, \dots, V_k$ uzaylarının tabanlarından oluşan bir tabanda $T$'nin matrisi, her $V_i$ için bir blok içeren blok köşegen matristir (Bölüm 4, @thm:inv-block-triangular). $V_i$'ye ait bloğun minimal polinomu $p_i^{e_i}$'dir. Her özuzay bir birincil bileşenin içinde yer alır: $E_\lambda = \ker(T - \lambda I)$, $p_i = x - \lambda$ olan $V_i$ içindedir.

::: example ex:minp-primary-2x2 (İki doğru)
$A = \begin{bmatrix} 4 & -2 \\ 1 & 1 \end{bmatrix}$ olsun. O zaman $\chi_A = x^2 - 5x + 6 = (x - 2)(x - 3)$ olur ve $A$ skaler olmadığından $m_A = \chi_A$'dır. $p_1 = x - 2$ ve $p_2 = x - 3$ için Bézout özdeşliği $(x - 2) - (x - 3) = 1$'dir. Dolayısıyla $q_1 = x - 3$ ve $s_1 = -1$, $q_2 = x - 2$ ve $s_2 = 1$ olur. İzdüşümler şunlardır:
$$ E_1 = 3I - A = \begin{bmatrix} -1 & 2 \\ -1 & 2 \end{bmatrix}, \qquad E_2 = A - 2I = \begin{bmatrix} 2 & -2 \\ 1 & -1 \end{bmatrix}. $$
Görüntüleri özdoğrulardır: $E_1$, $(1, 1)$ vektörünün doğrusu üzerine izdüşüm yapar ve $A(1, 1) = (2, 2)$'dir; $E_2$ ise $(2, 1)$ vektörünün doğrusu üzerine izdüşüm yapar ve $A(2, 1) = (6, 3)$'tür. Burada $E_1 + E_2 = I$ ve $E_1 E_2 = 0$'dır ve bunları hiçbir özvektör kullanmadan bulduk.
:::

::: example ex:minp-primary-r4 (Dört boyutta iki düzlem)
$A$, $\mathbb{R}^4$ üzerinde etki etsin ve $m_A = (x^2 + 1)(x - 2)^2$ olsun. İki çarpanın da derecesi $2$'dir ve teorem $\mathbb{R}^4$'ü $V_1 = \ker(A^2 + I)$ ve $V_2 = \ker(A - 2I)^2$ düzlemlerine ayırır. $V_1$ üzerinde $A$, uygun bir tabanda dik açılı bir dönme gibi etki eder. $V_2$ üzerinde ise $2I$ artı bir kayma gibi etki eder. $V_1$ düzlemi hiçbir değişmez doğru içermez, $V_2$ düzlemi ise $V_2$ içinde değişmez bir tümleyeni olmayan tek bir değişmez doğru içerir. Dolayısıyla $A$ daha fazla ayrışmaz (@fig:minp-primary). `examples/A2/minpoly` programı, blokları gizleyen bir tabanda yazılmış böyle bir matris için $E_1$ ve $E_2$'yi bulur ve $E_1 + E_2 = I$, $E_1 E_2 = 0$ ve $AE_1 = E_1 A$ eşitliklerini kontrol eder.
:::

::: figure fig:minp-primary {fig=a2-minp-primary width=0.9}
$m_A = (x^2 + 1)(x - 2)^2$ olan, $\mathbb{R}^4$ üzerindeki bir matrisin, her biri kendi tabanında çizilmiş iki birincil bileşeni. Solda: $V_1$ üzerinde $v$, $Av$, $A^2 v = -v$ ve $A^3 v = -Av$ vektörleri. Sağda: $V_2$ üzerinde $w$ vektörü ve görüntüsü $Aw = 2w + u$; $u$, $V_2$'nin tek özdoğrusu üzerindedir.
:::

Algoritma ispatı izler. $m_A$'nın çarpanlarına ihtiyaç duyar ama özvektör gerektirmez ve $\mathbb{Q}$ üzerinde kesindir.

::: algorithm alg:minp-primary-projections (Birincil ayrışımın izdüşümleri)
1. girdi: $A$ ve $(f_1 \cdots f_k)(A) = 0$ olan, aralarında asal $f_1, \dots, f_k$
2. $i = 1, \dots, k$ için:
3. | $q_i$, $j \neq i$ olan $f_j$'lerin çarpımı olsun
4. | @alg:minp-gcd ile $s_i q_i + t_i f_i = 1$ olacak biçimde $s_i$ ve $t_i$'yi bulun
5. | $E_i = (s_i q_i)(A)$ alın
6. $E_1, \dots, E_k$'yi döndürün
:::

```go file=examples/A2/minpoly/minpoly.go region=projections
es := make([]Matrix, len(fs))
for i, f := range fs {
    q := poly.New(1)
    for j, g := range fs {
        if j != i {
            q = poly.Mul(q, g)
        }
    }
    g, s, _ := poly.ExtGCD(q, f) // s q + t f = 1
    if g.Degree() != 0 {
        return nil, ErrNotCoprime
    }
    es[i] = Eval(poly.Mul(s, q), a) // u_i = s q is 1 mod f_i and 0 mod f_j
}
return es, nil
```

Algoritma, $k$ terimli tek bir özdeşlik yerine $k$ tane ikili kullanır. Her $u_i = s_i q_i$, $f_i$ modülünde $1$, $j \neq i$ olan her $f_j$ modülünde $0$'dır. Bu yüzden $u_1 + \dots + u_k - 1$ her $f_j$ ile bölünür, dolayısıyla $A$'yı sıfırlayan çarpımlarıyla da bölünür. Böylece ispattaki gibi $E_1 + \dots + E_k = I$ olur.

Her $E_i$, $T$'nin bir polinomu olduğundan, $T$ ile değişmeli olan her operatör her $E_i$ ile de değişmelidir ve her birincil bileşeni korur. Bölüm 6, Jordan biçimini her seferinde bir bileşen olmak üzere kurarken bu adıma ihtiyaç duyar.

::: check chk:minp-primary
$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ olsun. $x - 1$ ve $x - 2$ için Bézout özdeşliğinden birincil ayrışımın $E_1$ ve $E_2$ izdüşümlerini ve görüntülerini bulun.
:::
