---
title: "Alıştırmalar"
source: content/D5-coding-theory/10-macwilliams/exercises.md
source_hash: "26dfe003"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:macw-repetition {level=1}
Uzunluğu 3 olan tekrar kodunun $\mathbb{F}_2$ üzerindeki ve $\mathbb{F}_3$ üzerindeki ağırlık sayaçlarını bulun. Dual kodlarınkileri @thm:macw-identity ile hesaplayın ve ikili olanı bir listeyle kontrol edin.
:::

::: exercise exr:macw-even-four {level=1}
Uzunluğu 4 olan ve ağırlığı çift sayı olan bütün kelimelerin ikili kodu için saptanmayan bir hatanın olasılığını hesaplayın. $p = 1/2$'de bu nedir?
:::

::: exercise exr:macw-k2 {level=1}
$n = 4$ ve $q = 2$ olsun. $i = 0, \dots, 4$ için $K_2(i)$'yi hesaplayın. Bunu, $\{0000, 1111\}$'in dualinde ağırlığı 2 olan kelimeleri saymak için kullanın.
:::

::: exercise exr:macw-undetected-dual {level=2}
$C$, uzunluğu $n$ olan ikili bir doğrusal kod ve $(A'_i)$, $C^{\perp}$'in ağırlık dağılımı olsun. $P_{\mathrm{ud}}(C, p) = |C^{\perp}|^{-1} \sum_i A'_i (1 - 2p)^i - (1 - p)^n$ olduğunu ispatlayın. $[127, 120, 3]$ Hamming kodu ve $p = 0.001$ için $P_{\mathrm{ud}}$'yi hesaplayın.
:::

::: exercise exr:macw-dual-sum {level=2}
$x \in \mathbb{F}_q$ olsun. $\sum_{a \in \mathbb{F}_q} \chi_a(x)$'in $x = 0$ için $q$, $x \ne 0$ için 0 olduğunu ispatlayın.
:::

::: exercise exr:macw-coset {level=2}
$C$, uzunluğu $n$ olan ikili bir doğrusal kod ve $b \in \mathbb{F}_2^n$ olsun. Şunu ispatlayın:
$$ \sum_{u \in C} x^{n - \operatorname{wt}(b + u)} y^{\operatorname{wt}(b + u)} = \frac{1}{|C^{\perp}|} \sum_{v \in C^{\perp}} (-1)^{b \cdot v} (x + y)^{n - \operatorname{wt}(v)} (x - y)^{\operatorname{wt}(v)} . $$ {#eq:macw-coset}
:::

::: exercise exr:macw-symmetry {level=2}
Her $q$ için $K_k(n) = (-1)^k \binom{n}{k}$ olduğunu, $q = 2$ ve $0 \le i \le n$ için $K_k(n - i) = (-1)^k K_k(i)$ olduğunu ispatlayın. İkili $C$ kodu $11\dots1$'i içeriyorsa $C^{\perp}$'in bütün ağırlıklarının çift sayı olduğunu @thm:macw-krawtchouk teoreminden çıkarın.
:::

::: exercise exr:macw-lean {level=2 lean=true}
Mathlib ile Lean 4'te $\psi$, sonlu bir $F$ cisminin değerleri $\mathbb{C}$'de olan bir toplamsal karakteri ve $\psi \ne 0$ olsun. `AddChar.sum_eq_zero_iff_ne_zero` ile $\sum_x \psi(x) = 0$ olduğunu ispatlayın.
:::

::: exercise exr:macw-mds-length {level=3}
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve boyutu $k$ olan doğrusal bir MDS kodu olsun; burada $2 \le k \le n$'dir. $A_{d+1}$'in formülünden $d \le q$, yani $n \le q + k - 1$ olduğunu ispatlayın. Dual kod ne verir?
:::

::: exercise exr:macw-constant-weight {level=3}
$C \ne \{0\}$, $\mathbb{F}_q$ üzerinde uzunluğu $n \ge 2$ olan ve sıfırdan farklı bütün kelimelerinin ağırlığı aynı $w$ sayısı olan bir doğrusal kod olsun. $C^{\perp}$'in en küçük uzaklığının en az 3 olduğunu varsayın. Kuvvet momentleriyle $|C| = (q - 1)n + 1$ olduğunu ispatlayın. $C^{\perp}$ hangi koddur?
:::

::: exercise exr:macw-ternary {level=3}
$C$, $\mathbb{F}_3$ üzerinde uzunluğu $n$ olan bir öz-dual kod olsun. Ağırlıkları 3'e, $n$ de 4'e bölünür. Gleason, $m = \lfloor n/12 \rfloor$, $\psi = x^4 + 8xy^3$ ve $\eta = y^3 (x^3 - y^3)^3$ ile $W_C = \sum_{j=0}^{m} c_j \psi^{n/4-3j} \eta^j$ olduğunu da ispatladı. $d \le 3 \lfloor n/12 \rfloor + 3$ olduğunu ispatlayın. Bölüm 3'ün hangi kodu eşitliği sağlar?
:::

::: exercise exr:macw-half {level=3}
$q = 2$, $d \ge 1$ ve $n = 2d$ olsun. $\beta = 1 + K_1 + \frac{1}{d} K_2$'nin $\frac{2}{d} (X - d)(X - 2d)$'ye eşit olduğunu gösterin. Buradan $A_2(2d, d) \le 4d$ olduğunu çıkarın. $d = 4$ için eşitliği sağlayan bir kod söyleyin.
:::

::: exercise exr:macw-golay-punctured {level=3}
1. $\mathcal{G}_{23}^{\perp}$'in, $(x, 0) \in \mathcal{G}_{24}$ olan $x$ kelimelerinden oluştuğunu ispatlayın. $\mathcal{G}_{23}$ için $d = 7$ olmasından ağırlık dağılımını bulun.
2. $\mathcal{G}_{23}$'ün bu kelimelerden ve tümleyenlerinden oluştuğunu ispatlayın. Ağırlık dağılımını bulun.
3. $\mathcal{G}_{11}^{\perp}$ ve $\mathcal{G}_{11}$'in ağırlık dağılımlarını benzer bir yolla bulun.
:::

::: exercise exr:macw-lloyd {level=3}
$C \ne \mathbb{F}_q^n$, $\mathbb{F}_q$ üzerinde $t$ yarıçapıyla mükemmel olan bir doğrusal kod olsun.

1. Sıfırdan farklı her $v \in C^{\perp}$ için $L_t(\operatorname{wt}(v)) = 0$ olduğunu ispatlayın. $\chi(v \cdot w)$'yu bütün $w \in \mathbb{F}_q^n$ üzerinden toplayın.
2. $C^{\perp}$'in sıfırdan farklı en çok $t$ farklı ağırlığı olduğunu çıkarın. İkili bir $[90, 78, 5]$ kodu olmadığını gösterin.
:::

::: exercise exr:macw-compute {level=3 compute=true}
$d \in \{4, 6, 8\}$ ve $d \le n \le 24$ için $A_2(n, d)$'nin doğrusal programını kesin kesirlerle çözün ve her sertifikayı kontrol edin. Sonuçları $n \le 9$ için @fig:cbd-opening ile, ayrıca Brouwer'ın tablosundaki üst sınırlarla [@brouwer2026] karşılaştırın. Hangi $(n, d)$ için tam kısım en iyi üst sınıra eşittir?
:::

::: exercise exr:macw-paper {level=4 source=macwilliams1963}
$C$ bir $[n, k]_q$ kodu, $(A_i)$ ve $(A'_i)$ de $C$'nin ve $C^{\perp}$'in ağırlık dağılımları olsun.

1. $T$, $r$ konumlu bir küme olsun. $C_T$, $C$'nin $T$ üzerinde 0 olan kod kelimelerinin kümesi, $D_T$ de $C^{\perp}$'in $T$'nin dışında 0 olan kelimelerinin kümesi olsun. $\dim C_T = k - r + \dim D_T$ olduğunu ispatlayın.
2. Buradan, karakterler olmadan, $0 \le r \le n$ için şunu çıkarın:
$$ \sum_{i=0}^{n} \binom{n - i}{r} A_i = q^{k-r} \sum_{i=0}^{n} \binom{n - i}{n - r} A'_i . $$ {#eq:macw-paper}
3. @thm:macw-identity teoremini bu denklemlerden çıkarın. Sonra makalenin ana teoremini bulun ve gösterimini bizimkine çevirin.
:::
