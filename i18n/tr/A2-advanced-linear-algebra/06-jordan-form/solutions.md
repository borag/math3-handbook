---
title: Çözümler
source: content/A2-advanced-linear-algebra/06-jordan-form/solutions.md
source_hash: "1cae4cd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jor-generalized
$A - 5I = E_{12}$ rankı $1$ olan bir matristir ve $(A - 5I)^2 = 0$. Bu yüzden $r_0 = 3$, $r_1 = 1$ ve $r_2 = 0$. Özuzay $\ker (A - 5I)$ olup $e_1$ ve $e_3$ tarafından gerilen düzlemdir. Genelleştirilmiş özuzay $\ker (A - 5I)^2 = F^3$ olur.
:::

::: answer chk:jor-decomposition
$\chi_A = (x - 1)^2 (x - 4)$. $(A - I)^2 = \operatorname{diag}(0, 0, 9)$, bu yüzden $G_1$, $e_1$ ve $e_2$ tarafından gerilen düzlemdir. $A - 4I$ bu düzlemde tersinirdir ve $e_3$'ü sıfırlar, bu yüzden $G_4$, $e_3$'ün doğrusudur. Böylece $(1, 1, 1) = (1, 1, 0) + (0, 0, 1)$.
:::

::: answer chk:jor-nilpotent
Rank dizisi $6, 3, 1, 0$'dır. @prop:jor-dot-rows gereğince nokta diyagramının satırlarında $6 - 3 = 3$, $3 - 1 = 2$ ve $1 - 0 = 1$ nokta vardır. Sütunlarda $3$, $2$ ve $1$ nokta vardır, bu yüzden zincirlerin uzunlukları $3$, $2$ ve $1$'dir.
:::

::: answer chk:jor-existence
$J_2(1) \oplus J_1(1) \oplus J_1(-2) \oplus J_1(-2)$. Bu, blokların sırası farkıyla tektir. $\lambda = 1$ için boyutların toplamı $3$ ve en büyüğü $2$'dir, yani boyutlar $2, 1$'dir. $\lambda = -2$ için boyutların toplamı $2$ ve en büyüğü $1$'dir, yani boyutlar $1, 1$'dir.
:::

::: answer chk:jor-uniqueness
Evet. İki matris için de $A - I$'nın rankı $1$'dir ve $(A - I)^2 = 0$, bu yüzden iki rank dizisi de $3, 1, 0$'dır. @thm:jor-similarity gereğince ikisi de $J_2(1) \oplus J_1(1)$ ile benzerdir.
:::

::: answer chk:jor-computing
@prop:jor-perturbation gereğince her özdeğerin mutlak değeri $(10^{-8})^{1/4} = 10^{-2}$'dir. $N_4$'teki değişimin büyüklüğü $10^{-8}$'dir ve özdeğerler $0$'dan $10^{-2}$ kadar uzaklaşır. Bu, bir milyon kat daha fazladır.
:::

::: answer chk:jor-functions
$J_2(\lambda)^{10} = \begin{bmatrix} \lambda^{10} & 10 \lambda^9 \\ 0 & \lambda^{10} \end{bmatrix}$ ve $e^{t J_2(0)} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$. Sistem kararlı değildir, çünkü $0$ özdeğerinin gerçek kısmı negatif değildir. $x_2(0) \neq 0$ olduğunda $(x_1(0) + t x_2(0), x_2(0))$ çözümleri sınırlı değildir.
:::

## Alıştırmalar

::: solution exr:jor-small
1. $\chi = x^2 - 4x + 4 = (x - 2)^2$ ve $A \neq 2I$, bu yüzden Jordan biçimi $J_2(2)$'dir. $N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ ve $v = e_1$ ile zincir $Nv = (-1, -1)$, $v = (1, 0)$ olur. Sonra $S = \begin{bmatrix} -1 & 1 \\ -1 & 0 \end{bmatrix}$ için $S^{-1} A S = J_2(2)$ elde edilir.
2. Matris zaten $J_1(4) \oplus J_1(4)$'tür.
3. $\chi = x^2 - 3x + 2 = (x - 1)(x - 2)$ farklı köklere sahiptir, bu yüzden Jordan biçimi $\operatorname{diag}(1, 2)$'dir.
:::

::: solution exr:jor-three-by-three
1. $A - 2I = E_{12}$'nin rankı $1$'dir ve karesi $0$'dır. $3, 1, 0$ rank dizisi $J_2(2) \oplus J_1(2)$ verir.
2. $A - I$'nın rankı $2$'dir, $(A - I)^2 = E_{13}$'ün rankı $1$'dir ve $(A - I)^3 = 0$. Tek blok: $J_3(1)$.
3. Bu, $x^3 - 3x^2 + 3x - 1 = (x - 1)^3$ polinomunun eşlik matrisidir. $A - I$'nın ilk iki satırı bağımsızdır ve üçüncü satır, birinci satırın $-1$ katı ile ikinci satırın $2$ katının toplamıdır. Yani $\operatorname{rank}(A - I) = 2$ ve tek blok vardır: $J_3(1)$.
:::

::: solution exr:jor-chain-basis
$v = e_3$ alın. O zaman $Nv = (1, 1, 0)$ ve $N^2 v = (1, 0, 0) \neq 0$. $S = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ ile $N$, birinci sütunu $0$'a, ikinciyi birinciye ve üçüncüyü ikinciye gönderir. Bu, $NS = S J_3(0)$ demektir.
:::

::: solution exr:jor-rank-data
1. Rank dizisi $8, 5, 2, 0$'dır. Nokta diyagramının satırlarında $3$, $3$ ve $2$ nokta vardır, bu yüzden sütunlarda $3$, $3$ ve $2$ nokta vardır: $J_3(0) \oplus J_3(0) \oplus J_2(0)$.
2. Bir sınıf, $\lambda = 1$ için $4$'ün bir bölüntüsünün ve $\lambda = -1$ için $2$'nin bir bölüntüsünün seçilmesidir. $5 \cdot 2 = 10$ sınıf vardır.
3. $4$'ün en büyük parçası $2$ olan bölüntüleri $2 + 2$ ve $2 + 1 + 1$'dir. $2$'nin en büyük parçası $1$ olan bölüntüsü $1 + 1$'dir. Yani $2$ sınıf vardır.
:::

::: solution exr:jor-exp
$N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ için $N^2 = 0$ ve $2I$, $N$ ile değişmelidir. Bu yüzden $e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 - t & t \\ -t & 1 + t \end{bmatrix}$. Çözüm birinci sütundur: $x(t) = e^{2t} (1 - t, -t)$.
:::

::: solution exr:jor-similar-pairs
1. Hayır. Birincisi $J_3(2)$'dir. İkincisi için $A - 2I$'nın rankı $1$'dir, bu yüzden iki bloğu vardır: $J_2(2) \oplus J_1(2)$.
2. $\chi_{A^{\mathsf{T}}} = \chi_A$ ve $(A^{\mathsf{T}} - \lambda I)^k = ((A - \lambda I)^k)^{\mathsf{T}}$ matrisinin rankı $(A - \lambda I)^k$ ile aynıdır. @thm:jor-similarity gereğince $A^{\mathsf{T}}$, $A$ ile benzerdir. Tek blokta, ters sıralı $e_k, \dots, e_1$ tabanı $J_k(\lambda)$'yı $J_k(\lambda)^{\mathsf{T}}$'ye çevirir.
:::

::: solution exr:jor-commuting-block
Ancak ve ancak $BN = NB$ ise $BJ = JB$ olur. $N e_j = e_{j-1}$ olduğundan $NB$'nin $(i, j)$ elemanı $b_{i+1, j}$, $BN$'ninki ise $b_{i, j-1}$'dir; burada $b_{n+1, j} = 0$ ve $b_{i, 0} = 0$. Yani $b_{i+1, j} = b_{i, j-1}$: $B$ her köşegen boyunca sabittir. $j = 1$ için bu $b_{i+1, 1} = 0$ verir, bu yüzden ana köşegenin altındaki köşegenler $0$'dır. Böylece $B = c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$ olur; bu, $N = J - \lambda I$'nın ve dolayısıyla $J$'nin bir polinomudur. $J$'nin her polinomu $J$ ile değişmelidir.
:::

::: solution exr:jor-power-limit
@prop:jor-power gereğince $J^m = \begin{bmatrix} 0.9^m & m (0.9)^{m-1} \\ 0 & 0.9^m \end{bmatrix}$ ve $m (0.9)^{m-1} \to 0$, bu yüzden $J^m \to 0$. $a_m = m (0.9)^{m-1}$ olsun. O zaman $a_{m+1} / a_m = 0.9 (m + 1)/m$ olur ve bu oran ancak ve ancak $m \leq 9$ ise en az $1$'dir. Yani $a_m$, $m = 9$'a kadar artar, $a_{10} = a_9$ olur, sonra $a_m$ azalır. En büyük değer $a_9 = a_{10} = 9 (0.9)^8 \approx 3.87$'dir.
:::

::: solution exr:jor-compute-structure
1. $\chi_A = x^6 - 6x^4 + 4x^3 + 9x^2 - 12x + 4 = (x - 1)^4 (x + 2)^2$. Rasyonel kökler $1$ ve $-2$'dir.
2. $\lambda = 1$ için rank dizisi $6, 4, 3, 2, 2$'dir, bu yüzden $2$ blok vardır, bunlardan $1$'i en az $2$ boyutlu ve $1$'i en az $3$ boyutludur: boyutlar $3, 1$. $\lambda = -2$ için dizi $6, 5, 4, 4$'tür: $2$ boyutlu tek blok. Jordan biçimi $J_3(1) \oplus J_1(1) \oplus J_2(-2)$'dir.
3. $m_A = (x - 1)^3 (x + 2)^2 = x^5 + x^4 - 5x^3 - x^2 + 8x - 4$.
:::

::: solution exr:jor-lean
İki kısmı ayrı ayrı ispatlayın. $N^3 = 0$ için matrisleri eleman eleman karşılaştırın. $N^2 \neq 0$ için $N^2 = 0$ varsayın ve $1$ olan $(0, 2)$ elemanını okuyun:

```lean
open Matrix

def N3 : Matrix (Fin 3) (Fin 3) ℚ := !![0, 1, 0; 0, 0, 1; 0, 0, 0]

example : N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0 := by
  refine ⟨?_, ?_⟩
  · ext i j
    fin_cases i <;> fin_cases j <;> simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three]
  · intro h
    have := congrFun (congrFun h 0) 2
    simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three] at this
```

Lean satırları ve sütunları $0$'dan saymaya başlar, bu yüzden $(0, 2)$ elemanı kitaptaki $(1, 3)$ elemanıdır.
:::

::: solution exr:jor-resonance
@thm:jor-real gereğince $C_2(0, 1)$ matrisinin özdeğerleri $i$ ve $-i$'dir ve her birinin $2$ boyutlu tek bir Jordan bloğu vardır. $x = (u, w)$ yazın; burada $u, w \in \mathbb{R}^2$ ve $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ olsun. Sistem $w' = R w$ ve $u' = Ru + w$'dir. $w(0) = e_1$ ve $u(0) = 0$ ile çözüm $w(t) = (\cos t, \sin t)$ ve $u(t) = t (\cos t, \sin t)$ olur. Yani $|u(t)| = t$ olur ve bu sınırlı değildir. @fig:jor-real-blocks içindeki resimde $a < 0$ iken $e^{at}$ çarpanı bu büyümeyi durdurur. $a = 0$ iken sarmal sınırsız büyür.
:::

::: hint exr:jor-nilpotent-partitions
@cor:jor-nilpotent-classes gereğince sınıflar, $6$'nın, parçaları en çok $3$ olan bölüntüleridir. Bunlardan $7$ tane vardır. $k_i$ boyutları için $\operatorname{rank} N = 6 - (\text{blok sayısı})$ ve $\operatorname{rank} N^2 = \sum_i \max(k_i - 2, 0)$. Çiftler şunlardır: $3 + 3$: $(4, 2)$. $3 + 2 + 1$: $(3, 1)$. $3 + 1 + 1 + 1$: $(2, 1)$. $2 + 2 + 2$: $(3, 0)$. $2 + 2 + 1 + 1$: $(2, 0)$. $2 + 1 + 1 + 1 + 1$: $(1, 0)$. $1 + \dots + 1$: $(0, 0)$.
:::

::: hint exr:jor-bounded
$A = SJS^{-1}$ yazın. O zaman $e^{tA} = S e^{tJ} S^{-1}$ olur ve her çözüm ancak ve ancak $e^{tA}$ sınırlı ise sınırlıdır. @thm:jor-exp-block gereğince $e^{t J_k(\lambda)}$ matrisinin elemanları $j < k$ için $t^j e^{\lambda t} / j!$'dir. Her biri $t \geq 0$ için ancak ve ancak $\operatorname{Re} \lambda < 0$ ise ya da $\operatorname{Re} \lambda = 0$ ve $k = 1$ ise sınırlıdır. Yineleme için @prop:jor-power kullanın: koşul $|\lambda| \leq 1$'dir ve $|\lambda| = 1$ iken bloklar $1$ boyutludur.
:::

::: hint exr:jor-exp-form
$e^{J_k(\lambda)} = e^{\lambda} e^{N}$ ve $e^N - I = N U$; burada $U = I + N/2! + N^2/3! + \dots$ tersinirdir ve $N$ ile değişmelidir. Bu yüzden $(e^N - I)^j$ matrisinin rankı da $N^j$'ninki gibi $k - j$'dir ve $e^{J_k(\lambda)} - e^{\lambda} I$ matrisinin rank dizisi tek bir bloğunkiyle aynıdır. $A = S J S^{-1}$ için $e^A = S e^J S^{-1}$, $J_{k_i}(e^{\lambda_i})$ bloklarının toplamıyla benzerdir. $A$'nın iki özdeğerinin üsteli aynı olabilir; o zaman blokları $e^A$'nın tek bir özdeğerine aittir.
:::

::: hint exr:jor-cyclic
@thm:jor-existence gereğince $m_T$ içinde $x - \lambda$'nın üssü $\lambda$ için en büyük bloğun boyutudur, $\chi_T$ içinde ise $\lambda$ için blok boyutlarının toplamıdır. Bunlar ancak ve ancak tek bir blok varsa eşittir. $\lambda$ için blok sayısı $\dim \ker(T - \lambda)$'dır.
:::

::: hint exr:jor-square-block
1. $N^2 e_j = e_{j-2}$. $e_1, e_3, e_5, \dots$ vektörleri $N^2$ için bir zincir, $e_2, e_4, \dots$ vektörleri ise başka bir zincir oluşturur. Bunlarda $\lceil k/2 \rceil$ ve $\lfloor k/2 \rfloor$ vektör vardır. 2. $J^2 - \lambda^2 I = N (2\lambda I + N)$ ve $2\lambda I + N$ tersinirdir ve $N$ ile değişmelidir. Bu yüzden $J^2 - \lambda^2 I$'nın rank dizisi, $N$'nin rank dizisidir.
:::

::: hint exr:jor-sqrt-nilpotent
$N$ nilpotent iken $B^2 = N$ ise $B$ nilpotenttir. $B$'nin blok boyutları $k_i$ olsun. @exr:jor-square-block gereğince $B^2$'nin blokları $\lceil k_i/2 \rceil$ ve $\lfloor k_i/2 \rfloor$'dir; bu çift en çok $1$ farklıdır. Tersine, $a$ ve $a$ ya da $a + 1$ ve $a$ boyut çifti, $J_{2a}(0)$ ya da $J_{2a+1}(0)$'ın karesidir. $J_2(0)$'ın karekökü yoktur. $J_2(0) \oplus J_1(0)$, $J_3(0)$'ın karesidir. $J_3(0) \oplus J_1(0)$'ın karekökü yoktur. Horn ve Johnson bu ölçütü ve daha fazlasını verir [@hornjohnson1991, Kısım 6.4].
:::

::: hint exr:jor-dispute
1. $xI - J_k(\lambda)$ üst üçgendir ve determinantı $(x - \lambda)^k$'dir. İlk sütunu ve son satırı silin: minör üçgendir ve köşegeninde $-1$ vardır, bu yüzden $D_{k-1} = 1$ ve $D_j$, $D_{j+1}$'i böler. 2. $J_2(\lambda) \oplus J_1(\lambda)$ için: $D_1 = 1$, $D_2 = x - \lambda$, $D_3 = (x - \lambda)^3$. $\lambda I_3$ için: $D_j = (x - \lambda)^j$. 3. $P M Q$'nun minörleri, $P$, $M$ ve $Q$'nun minörlerinin çarpımlarının toplamlarıdır (Cauchy-Binet formülü). Bu yüzden $D_j(M)$, $D_j(PMQ)$'yu böler ve karşıtı $P^{-1}$ ve $Q^{-1}$ ile geçerlidir. Bu test, Jordan ile Kronecker arasındaki 1874 tartışmasının kökeniydi [@brechenmacher2007].
:::
