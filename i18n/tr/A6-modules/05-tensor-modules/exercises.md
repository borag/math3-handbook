---
title: Alıştırmalar
source: content/A6-modules/05-tensor-modules/exercises.md
source_hash: "e1d5aac0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tnsm-cyclic-pairs {level=1}
1. $\mathbb{Z}/8 \otimes \mathbb{Z}/12$, $\mathbb{Z}/9 \otimes \mathbb{Z}/10$ ve $\mathbb{Z}/15 \otimes \mathbb{Z}/25$ gruplarını bulun.
2. $\mathbb{Z}/8 \otimes \mathbb{Z}/12$ içinde $3 \otimes 5$ elemanının mertebesini bulun.
3. $\mathbb{Z}/8 \otimes \mathbb{Z}/12$ içindeki $96$ saf tensör $a \otimes b$ arasından kaç tanesi $0$'dır?
:::

::: exercise exr:tnsm-q-qz {level=1}
1. $\mathbb{Q}/\mathbb{Z}$ sonsuz olduğu hâlde $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$ olduğunu gösterin.
2. $\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7)$ ve $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7$ gruplarını bulun.
:::

::: exercise exr:tnsm-reals {level=1}
$\mathbb{R}$, $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$ üzerine sağ çarpan aracılığıyla etki etsin: $c(a \otimes b) = a \otimes cb$.

1. $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$ uzayının $\mathbb{R}$ üzerinde sonlu boyutlu olmadığını gösterin. $\mathbb{Q}$ sayılabilir, $\mathbb{R}$ sayılamaz olduğundan $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde sonsuz boyutlu olduğunu kullanın.
2. $2 \otimes 1 = 1 \otimes 2$ iken $\sqrt 2 \otimes 1 \neq 1 \otimes \sqrt 2$ olduğunu gösterin.
:::

::: exercise exr:tnsm-pure-tensor {level=1}
$\mathbb{Z}^2 \otimes \mathbb{Z}^2$ içinde, @thm:tnsm-free teoreminin $e_i \otimes f_j$ tabanıyla:

1. $2\, e_1 \otimes f_1 + 3\, e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 6\, e_2 \otimes f_2$ ifadesini, $x, y \in \mathbb{Z}^2$ olmak üzere $x \otimes y$ biçiminde bir saf tensör olarak yazın.
2. $e_1 \otimes f_2 + e_2 \otimes f_1$ ifadesinin bir saf tensör olmadığını gösterin.
3. $2\, e_1 \otimes f_1 + 2\, e_2 \otimes f_2$ ifadesinin $\mathbb{Z}^2 \otimes \mathbb{Z}^2$ içinde saf tensör olmadığını, ama $(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$ içindeki görüntüsünün saf tensör olduğunu gösterin.
:::

::: exercise exr:tnsm-base-change-group {level=1}
$M = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}^2$ olsun. $M$'nin $\mathbb{Q}$'ye, $\mathbb{F}_2$'ye, $\mathbb{F}_3$'e ve $\mathbb{F}_5$'e baz değişiminin boyutunu bulun.
:::

::: exercise exr:tnsm-poly-mod-n {level=2}
1. $\mathbb{Z}[x] \otimes_{\mathbb{Z}} \mathbb{Z}/n \cong (\mathbb{Z}/n)[x]$ olduğunu halka olarak gösterin.
2. $A = \mathbb{Z}[x]/(x^2 + x + 1)$ olsun. $A \otimes_{\mathbb{Z}} \mathbb{F}_p$ halkasını $p = 2$, $3$ ve $7$ için @ex:tnsm-gaussian-mod-p örneğindeki gibi betimleyin. $p = 7$ için iki idempotent elemanı verin.
:::

::: exercise exr:tnsm-groups-two {level=2}
1. @alg:tnsm-groups algoritmasını kullanarak $(\mathbb{Z}/6 \oplus \mathbb{Z}/36) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/24)$ grubunun değişmez çarpanlarını ve mertebesini bulun.
2. $A$ ve $B$ sonlu değişmeli gruplar olsun. $A \otimes B$'nin ancak ve ancak $|A|$ ile $|B|$ aralarında asal ise $0$ olduğunu gösterin.
3. Sonlu devirli bir $A$ grubu için $A \otimes A \cong A$ olduğunu gösterin ve $A \otimes A \not\cong A$ olan sonlu bir değişmeli $A$ grubu bulun.
:::

::: exercise exr:tnsm-qi-qi {level=2}
1. $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$ olduğunu gösterin ve iki idempotent elemanı $1 \otimes 1$ ile $i \otimes i$ cinsinden bulun.
2. $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2)$ halkasının $\mathbb{Q}$ üzerinde derecesi $4$ olan bir cisim olduğunu gösterin.
3. $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$ ve $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{C}$ halkalarını bulun.
:::

::: exercise exr:tnsm-compute {level=2 compute=true}
`examples/A6/tensor` içindeki `FieldFactors` ile ya da @alg:tnsm-fields algoritmasını izleyen kendi programınızla, her tensör çarpımını cisimlerin bir çarpımı olarak yazın ve $s$ kaydırmasını ve $h_i$ çarpanlarını verin.

1. $K = \mathbb{Q}(\sqrt[4]{2}) = \mathbb{Q}[x]/(x^4 - 2)$ için $K \otimes_{\mathbb{Q}} K$.
2. $K = \mathbb{Q}[x]/(x^4 + 1)$ için $K \otimes_{\mathbb{Q}} K$.
3. $\mathbb{Q}(\sqrt[3]{2}) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt{-3})$ ve $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt[4]{2})$.
4. Dört durumun hangisinde tensör çarpımı bir cisimdir, hangisinde tek bir cismin kopyalarının çarpımıdır?
:::

::: exercise exr:tnsm-lean {level=2 lean=true}
Mathlib'de `TensorProduct.lid R M : R ⊗[R] M ≃ₗ[R] M`, @prop:tnsm-unit önermesindeki izomorfizmadır ve `TensorProduct.lid_tmul`, bu izomorfizmanın `r ⊗ₜ m` elemanını `r • m` elemanına gönderdiğini söyler. Mathlib'de bir değişmeli grup, `AddCommGroup.toIntModule` örneğiyle bir $\mathbb{Z}$-modüldür. Her $M$ değişmeli grubu için $\mathbb{Z} \otimes_{\mathbb{Z}} M \cong M$ olduğunu ve izomorfizmanın $3 \otimes m$ elemanını $3m$ elemanına gönderdiğini ispatlayın.

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  sorry

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  sorry
```
:::

::: exercise exr:tnsm-quaternions {level=3}
$\mathbb{H}$, tabanı $1, i, j, k$ olan $\mathbb{R}$-cebiri, yani kuaterniyonlar olsun. $\rho : \mathbb{H} \to M_2(\mathbb{C})$, şu koşulları sağlayan $\mathbb{R}$-doğrusal dönüşüm olsun:
$$ \rho(1) = I_2, \quad \rho(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \quad \rho(j) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \rho(k) = \rho(i)\rho(j) . $$

1. $\rho$'nun bir $\mathbb{R}$-cebiri homomorfizması olduğunu gösterin.
2. $h(z \otimes q) = z\rho(q)$ olacak şekilde bir $h : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \to M_2(\mathbb{C})$ $\mathbb{R}$-cebiri homomorfizması olduğunu gösterin. @thm:tnsm-algebra teoreminin 3. maddesi burada uygulanmaz, çünkü $M_2(\mathbb{C})$ değişmeli değildir. Bu yüzden çarpımı doğrudan kontrol edin.
3. $h$'nin bir izomorfizma olduğunu, yani $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong M_2(\mathbb{C})$ olduğunu gösterin.
:::

::: exercise exr:tnsm-number-fields-reals {level=3}
$f \in \mathbb{Q}[x]$, derecesi $n$ olan monik ve indirgenemez bir polinom olsun; $r$ tane gerçek kökü ve gerçek olmayan $2c$ kökü bulunsun. $K = \mathbb{Q}[x]/(f)$ olsun.

1. $K \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}^r \times \mathbb{C}^c$ olduğunu halka olarak gösterin.
2. $x^3 - 2$, $x^4 - 2$ ve $x^4 + 1$ için $r$ ve $c$ değerlerini bulun.
:::

::: exercise exr:tnsm-whitney1938 {level=4 source=whitney1938}
Whitney, iki değişmeli grubun tensör çarpımını @def:tnsm-tensor-product tanımındaki gibi üreteçler ve bağıntılarla tanımladı. Bir değişmeli grup, sonlu mertebeli tek elemanı $0$ ise burulmasızdır.

1. $A$ ve $B$, rankları $r$ ve $s$, burulma kısımları $A_t$ ve $B_t$ olan sonlu üreteçli değişmeli gruplar olsun. $A \otimes B \cong \mathbb{Z}^{rs} \oplus B_t^r \oplus A_t^s \oplus (A_t \otimes B_t)$ olduğunu gösterin.
2. $A$ ve $B$ herhangi iki değişmeli grup ve $x \in A \otimes B$ olsun. $A' \subseteq A$ ve $B' \subseteq B$ sonlu üreteçli olmak üzere, $x$'in bir $x' \in A' \otimes B'$ elemanının görüntüsü olduğunu gösterin. Ayrıca $x'$, $A \otimes B$ içinde $0$'a gidiyorsa, $A$ ve $B$ içinde sonlu üreteçli bazı $A'' \supseteq A'$ ve $B'' \supseteq B'$ için $A'' \otimes B''$ içinde de $0$'a gittiğini gösterin.
3. 2. maddeyi kullanarak, $A$ ve $B$ burulmasız olduğunda $A \otimes B$ grubunun burulmasız olduğunu gösterin.
:::

::: exercise exr:tnsm-lam1999 {level=4 source=lam1999}
@sec:tnsm-right-exact kısmındaki örnek, $\mathbb{Z}/2$'nin düz olmadığını gösterir: onunla tensör çarpımı almak bire bir dönüşümleri bire bir bırakmaz. Bu alıştırma $\mathbb{Q}$'nün $\mathbb{Z}$ üzerinde düz olduğunu gösterir.

1. $\mathbb{Q} \otimes N$ içindeki her elemanın, bir $n \geq 1$ ve $y \in N$ için $\frac1n \otimes y$ biçiminde olduğunu gösterin.
2. Ancak ve ancak bir $k \geq 1$ için $ky = 0$ ise $\mathbb{Q} \otimes N$ içinde $\frac1n \otimes y = 0$ olduğunu gösterin. Bir yön için @prop:tnsm-q-torsion önermesini kullanın; öbür yön için, $\mathbb{Q}$'nün $\mathbb{Z}$'den kurulması gibi $y/n$ kesirlerinden oluşan $N_{\mathbb{Q}}$ grubunu ve bir $\mathbb{Q} \times N \to N_{\mathbb{Q}}$ dengeli dönüşümünü kurun.
3. $f : M \to N$ değişmeli gruplar arasında bire bir bir homomorfizma olsun. $1 \otimes f : \mathbb{Q} \otimes M \to \mathbb{Q} \otimes N$ dönüşümünün bire bir olduğunu gösterin.
:::
