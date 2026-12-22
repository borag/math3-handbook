---
title: Alıştırmalar
source: content/A6-modules/12-jacobson-radical/exercises.md
source_hash: "088e1ec9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:jrad-z360 {level=1}
$R = \mathbb{Z}/360$ olsun.

1. $J(R)$'yi, eleman sayısını ve $J(R)^m = 0$ olacak şekilde en küçük $m$'yi bulun.
2. $R/J(R)$'yi cisimlerin bir çarpımı olarak yazın.
:::

::: exercise exr:jrad-kx3 {level=1}
1. $k[x]/(x^3)$ halkasının radikalini ve kuvvetlerini bulun.
2. $k[x]/(x^3 - x)$ halkasının radikalini bulun. Cevap $k$'nin karakteristiğine bağlıdır.
:::

::: exercise exr:jrad-one-minus {level=1}
1. $\mathbb{Q}$ üzerinde $x = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ olsun. $(1 - x)^{-1}$'i geometrik seriyle bulun ve çarpımı kontrol edin.
2. $u$ tersinir bir eleman ve $x$, $ux = xu$ koşulunu sağlayan nilpotent bir eleman olsun. $u + x$'in tersinir olduğunu gösterin.
3. Madde 2'nin $ux = xu$ olmadan geçersiz olduğunu gösterin: $M_2(\mathbb{Q})$ içinde $u = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $x = -E_{12}$ alın.
:::

::: exercise exr:jrad-which {level=1}
$\mathbb{Q}[x]$, $\mathbb{Z}[x]$, $k[[x]] \times k$ ve $M_2(\mathbb{F}_2)$ halkalarının Jacobson radikalini bulun.
:::

::: exercise exr:jrad-product {level=2}
1. $J(R \times S) = J(R) \times J(S)$ olduğunu gösterin.
2. Madde 1'i ve $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$ izomorfizmasını kullanarak $J(\mathbb{Z}/72)$'yi bir kez daha bulun.
:::

::: exercise exr:jrad-matrix {level=2}
1. $J(M_n(R)) = M_n(J(R))$ olduğunu gösterin. (İpucu: $A \in M_n(J(R))$ için, satır ve sütun işlemleriyle $1 - A$'nın ilk satırını ve sütununu temizleyin. Diğer kapsama için $E_{1i} X E_{j1}$'e bakın.)
2. $J(M_2(\mathbb{Z}/4))$ ve $J(M_2(k[[x]]))$'i bulun.
:::

::: exercise exr:jrad-semilocal-fractions {level=2}
$R$, $\gcd(b, 6) = 1$ olan $a/b$ kesirlerinin halkası olsun.

1. $R$'nin tersinir elemanlarını ve maksimal ideallerini bulun; $J(R) = 6R$ ve $R/J(R) \cong \mathbb{Z}/6$ olduğunu gösterin.
2. $R$'nin yerel olmadığını gösterin. $\mathbb{Z} \subset R$ alt halkası için $J(R)$'yi $J(\mathbb{Z})$ ile karşılaştırın.
:::

::: exercise exr:jrad-kxy {level=2}
$R = k[[x, y]]$ ve $\mathfrak{m} = (x, y)$ olsun.

1. $\mathfrak{m}$'nin her minimal üreteç kümesinin iki elemanlı olduğunu, dolayısıyla $\mathfrak{m}$'nin esas olmadığını gösterin.
2. $x + y^2$ ve $y + x^3$ elemanlarının $\mathfrak{m}$'yi ürettiğini gösterin.
3. $\{x, y, x + y\}$ bir minimal üreteç kümesi midir? İki elemanlı alt kümelerinden hangileri $\mathfrak{m}$'yi üretir?
:::

::: exercise exr:jrad-nakayama-fails {level=2}
1. $J = J(R)$ nilpotent ise, örneğin $R$ sol Artin halkası ise, her $M$ modülü için, sonlu üreteçli olsun ya da olmasın, $JM = M$ olmasının $M = 0$ gerektirdiğini gösterin.
2. $I$, bir $R$ halkasının sol ideali olsun ve her sonlu üreteçli sol $M$ modülü için $IM = M$ olmasından $M = 0$ çıksın. $I \subseteq J(R)$ olduğunu gösterin.
:::

::: exercise exr:jrad-lift-z {level=2}
1. $N = (10)$ olan $\mathbb{Z}/100$ içinde, $\mathbb{Z}/10$'un $5$ ve $6$ idempotentlerini @alg:jrad-lift ile kaldırın. İki kaldırmanın ortogonal olduğunu ve toplamlarının $1$ ettiğini gösterin; bunları $\mathbb{Z}/100 \cong \mathbb{Z}/4 \times \mathbb{Z}/25$ ile eşleştirin.
2. $\mathbb{Z}/1000$ içinde $\mathbb{Z}/10$'un $5$ idempotentini kaldırın. Hesaplamadan önce, $5^2 - 5$'in kuvvetlerini kullanarak adım sayısını sınırlayın.
:::

::: exercise exr:jrad-klein {level=3}
$R = \mathbb{F}_2[C_4]$ ve $R' = \mathbb{F}_2[C_2 \times C_2]$ olsun; burada $C_2 \times C_2 = \{1, g, h, gh\}$.

1. $a = 1 + g$ ve $b = 1 + h$ olsun. $R'$'nin yerel olduğunu, $J(R')$'nin $a$, $b$ ve $ab$ tarafından gerildiğini, $J(R')^2 = \mathbb{F}_2 ab$ ve $J(R')^3 = 0$ olduğunu gösterin.
2. $R$ ve $R'$ halkalarının ideallerini, $0$'ı ve halkanın kendisini de katarak sayın. İkisinin de boyutu $4$ ve basit modülü bir tane olduğu hâlde $R \not\cong R'$ olduğunu çıkarın.
:::

::: exercise exr:jrad-commutative-artinian {level=3}
1. Değişmeli bir Artin halkasının yerel halkaların sonlu bir çarpımı olduğunu gösterin. (İpucu: $R/J(R)$'nin idempotentlerini kaldırın.)
2. $R = k[x]/(x^2(x - 1))$ halkasını yerel halkaların çarpımı olarak yazın. $R/J(R)$'nin $x$ idempotentinden başlayın ve onu @alg:jrad-lift algoritmasının tek bir adımıyla kaldırın.
:::

::: exercise exr:jrad-lift-conjugate {level=3}
1. $R$ değişmeli, $N$ bir nil ideal, $e$ ve $f$ de $e - f \in N$ olan idempotentler olsun. $e = f$ olduğunu gösterin. (İpucu: $(e - f)^3$'ü hesaplayın.)
2. $T_2(k)$ halkasının $E_{11} + bE_{12}$ idempotentlerinin $E_{11}$ ile eşlenik olduğunu gösterin.
3. $e$, $f$ herhangi bir $R$ halkasının $e - f \in J(R)$ olan idempotentleri olsun. $u = ef + (1 - e)(1 - f)$ elemanının $eu = uf$ koşulunu sağlayan tersinir bir eleman olduğunu gösterin ve $Re \cong Rf$ olduğunu çıkarın.
:::

::: exercise exr:jrad-triangular-ring {level=3}
1. $R$ herhangi bir halka olsun. $J(T_2(R))$'nin, $a, c \in J(R)$ olan $\begin{bmatrix} a & b \\ 0 & c \end{bmatrix}$ matrislerinin kümesi olduğunu gösterin.
2. $J(T_2(\mathbb{Z}))$ ve $J(T_2(\mathbb{Z}/4))$'ü bulun; ayrıca $J(T_2(\mathbb{Z}/4))^m = 0$ olacak şekilde en küçük $m$'yi bulun.
:::

::: exercise exr:jrad-jacobson1945 {level=4 source=jacobson1945}
[@jacobson1945] içindeki radikal, $1$ elemanı bulunması gerekmeyen halkalarda tanımlanır. Bu radikal, $x \circ y = x + y - xy$ işlemini kullanır.

1. $\circ$ işleminin $0$ etkisiz elemanıyla birleşmeli olduğunu ve $1$ elemanlı bir halkada $1 - x \circ y = (1 - x)(1 - y)$ olduğunu gösterin.
2. Bir $y$ için $y \circ x = 0$ ise $x$'e sol yarı düzenli diyelim. $1$ elemanlı bir halkada bunun ancak ve ancak $1 - x$'in bir sol tersi varsa gerçekleştiğini gösterin. $J(R)$'nin, bütün elemanları sol yarı düzenli olan en büyük sol ideal olduğunu çıkarın.
3. $1$ elemanı olmayan $2\mathbb{Z}$ halkasında, bir $y \in 2\mathbb{Z}$ için $y \circ x = 0$ olan $x$ elemanlarını bulun. Bu tür elemanlardan oluşan en büyük idealin $0$ olduğunu gösterin.
:::

::: exercise exr:jrad-hopkins1939 {level=4 source=hopkins1939}
Hopkins, $1$ elemanı bulunması gerekmeyen halkaları da incelemiştir. Bu alıştırma, @thm:jrad-hopkins-levitzki teoreminin $1$ elemanına ihtiyaç duyduğunu gösterir.

1. $\mathbb{Z}(p^\infty)$ üzerinde $ab = 0$ çarpımını tanımlayın. Bunun $1$ elemanı olmayan, sol Artin olup sol Noether olmayan bir halka olduğunu gösterin.
2. $R' = \mathbb{Z} \times \mathbb{Z}(p^\infty)$ üzerinde $(m, a)(n, b) = (mn, mb + na)$ çarpımını tanımlayın. $R'$'nin $1$ elemanlı bir halka olduğunu ve $0 \times \mathbb{Z}(p^\infty)$ kümesinin karesi $0$ olan bir ideal olduğunu gösterin. $R'$'nin ne sol Artin ne de sol Noether olduğunu gösterin.
3. $R$, $1$ elemanlı bir sol Artin halkası olsun. $R$'nin, her alt grubu bir sol ideal olan ve $I \cong \mathbb{Z}(p^\infty)$ olan bir $I$ sol idealinin bulunmadığını gösterin.
:::

::: exercise exr:jrad-compute {level=2 compute=true}
`examples/A6/radical` içindeki `CyclicFp`, `GroupFp`, `RadicalFp` ve `LayersFp` fonksiyonlarını ya da @alg:jrad-radical algoritmasını izleyen kendi programınızı kullanın.

1. $p = 2$ ve $n \leq 12$, $p = 3$ ve $n \leq 7$, $p = 5$ ve $n \leq 5$ için $\mathbb{F}_p[C_n]$ halkasının $J^i/J^{i+1}$ katmanlarının boyutlarını listeleyin. Bunları @prop:jrad-group-algebra ile karşılaştırın.
2. $n \leq 12$ için hangi $n$ değerlerinde $\mathbb{F}_2[C_n]$ halkasının radikal serisi tam olarak iki katmanlıdır?
3. $\mathbb{F}_2[C_2 \times C_2]$, $\mathbb{F}_3[C_2 \times C_2]$, $\mathbb{F}_2[S_3]$ ve $\mathbb{F}_3[S_3]$ halkalarının katmanlarını bulun.
:::

::: exercise exr:jrad-lean {level=2 lean=true}
Mathlib'de `IsNilpotent x`, bir $m$ için $x^m = 0$ olduğunu söyler. @prop:jrad-unit-criterion önermesinin 1. maddesindeki gibi, $x$ nilpotent iken $1 - x$'in tersinir olduğunu gösterin.

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) := by
  sorry
```
:::
