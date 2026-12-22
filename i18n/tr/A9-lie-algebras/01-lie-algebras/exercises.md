---
title: "Alıştırmalar"
source: content/A9-lie-algebras/01-lie-algebras/exercises.md
source_hash: "cf06c988"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lalg-cross-basis {level=1}
Vektörel çarpım için Jacobi özdeşliğinin üç terimini $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ ve $(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$ üzerinde hesaplayın. @prop:lalg-jacobi-basis gereğince birinci testin neden yettiğini açıklayın.
:::

::: exercise exr:lalg-b2-table {level=1}
$\mathfrak{b}_2$'de $a = E_{11}$, $n = E_{12}$, $d = E_{22}$ tabanını alın.

1. $u, v \in \{a, n, d\}$ için $[u, v]$ parantezlerinin tam tablosunu yazın.
2. $x_1 = a$, $x_2 = n$, $x_3 = d$ tabanındaki sıfırdan farklı yapı sabitlerini listeleyin.
3. $[\mathfrak{b}_2, \mathfrak{b}_2]$ türetilmiş cebirini ve $Z(\mathfrak{b}_2)$ merkezini bulun.
:::

::: exercise exr:lalg-dimensions {level=1}
@prop:lalg-classical-dimensions önermesini kullanarak $n = 2$, $3$ ve $4$ için $\mathfrak{so}_n$'nin ve $\mathfrak{sp}_{2n}$'nin boyutlarını bulun. $\mathfrak{so}_5$ ile $\mathfrak{sp}_4$'ün boyutlarının aynı olduğunu, $\mathfrak{so}_6$ ile $\mathfrak{sl}_4$'ün boyutlarının da aynı olduğunu kontrol edin.
:::

::: exercise exr:lalg-dual-module {level=1}
$\mathfrak{gl}_n$, $V = k^n$ üzerinde matris çarpımıyla, $V^*$ üzerinde ise @prop:lalg-new-modules önermesindeki gibi $(x\varphi)(v) = -\varphi(xv)$ ile etki etsin.

1. $x$'in $V^*$ üzerindeki, dual tabandaki matrisinin $-x^{\mathsf T}$ olduğunu gösterin.
2. $x \mapsto -x^{\mathsf T}$'nin bir $\mathfrak{gl}_n \to \mathfrak{gl}_n$ homomorfizması olduğunu, buna karşılık $k$'nin karakteristiği $2$ olmadığında $n = 2$ için $x \mapsto x^{\mathsf T}$'nin bir homomorfizma olmadığını kontrol edin.
:::

::: exercise exr:lalg-dim-two {level=2}
@prop:lalg-dim-two önermesinin türetilmiş cebirle ikinci bir ispatını verin. Boyutu $2$ olan $L$ değişmeli olmasın.

1. $[L, L]$'nin bir $ky$ doğrusu olduğunu gösterin.
2. $x, y$ bir taban olacak biçimde $x$ seçin. $c \ne 0$ olmak üzere $[x, y] = cy$ olduğunu gösterin.
3. $[x, y] = y$ elde etmek için $x$'in yerine bir katını koyun.
4. $[L, L]$'nin boyutunu kullanarak $L$'nin değişmeli cebire izomorf olmadığını yeniden gösterin.
:::

::: exercise exr:lalg-so3-cross {level=2}
@prop:lalg-so3-cross önermesindeki $\widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}]$ eşitliğinin, $\hat{\mathbf{v}} \mathbf{u} = \mathbf{v} \times \mathbf{u}$ ve @eq:lalg-cross-jacobi eşitliklerinden ikinci bir ispatını verin. Her iki matrisin her $\mathbf{u}$'yu $(\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$'ya götürdüğünü gösterin.
:::

::: exercise exr:lalg-derived-gl {level=2}
1. Her cisim üzerinde $n \ge 3$ için $[\mathfrak{sl}_n, \mathfrak{sl}_n] = \mathfrak{sl}_n$ olduğunu gösterin. Birbirinden farklı $i$, $j$, $l$ için $[E_{ij}, E_{jl}] = E_{il}$ eşitliğini kullanın.
2. $k$'nin karakteristiği $2$ olmadığında $[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$ olduğunu, karakteristik $2$'de ise bunun $kh$ doğrusu olduğunu gösterin.
3. $Z(\mathfrak{sl}_n)$'nin, karakteristik $n$'yi bölmediğinde $0$, böldüğünde $kI$ olduğunu gösterin. @prop:lalg-derived-gl önermesinin ispatının hangi $E_{ij}$ birimlerini kullandığına bakın.
:::

::: exercise exr:lalg-heisenberg-center {level=2}
$L$, tabanı $x, y, z$ olan Heisenberg cebiri olsun.

1. $Z(L) = [L, L] = kz$ olduğunu gösterin.
2. Hem $L$'nin hem $\mathfrak{b}_2$'nin merkezinin ve türetilmiş cebirinin boyutu $1$'dir. İzomorf olmadıklarını gösterin.
:::

::: exercise exr:lalg-der-two {level=2}
$L$'nin $[x, y] = y$ olan bir $x, y$ tabanı olsun. $\operatorname{Der} L$'nin boyutunun $2$ olduğunu ve her türetmenin bir iç türetme olduğunu gösterin.
:::

::: exercise exr:lalg-gl-split {level=2}
1. $k$'nin karakteristiği $n$'yi bölmesin. $k$ değişmeli olmak üzere, $\mathfrak{gl}_n \to \mathfrak{sl}_n \times k$, $x \mapsto \left(x - \tfrac{1}{n}(\operatorname{tr} x) I, \ \operatorname{tr} x\right)$ dönüşümünün Lie cebirlerinin bir izomorfizması olduğunu gösterin.
2. $k$'nin karakteristiği $2$ olsun. Türetilmiş cebirleri kullanarak $\mathfrak{gl}_2 \not\cong \mathfrak{sl}_2 \times k$ olduğunu gösterin.
:::

::: exercise exr:lalg-sl2-simple {level=3}
@thm:lalg-sl2-simple teoreminin $\operatorname{ad} h$'nin özvektörleriyle ikinci bir ispatını verin.

1. $k$'nin karakteristiği $2$'den farklı olsun. $\operatorname{ad} h$'nin, üç farklı özdeğer olan $2$, $0$, $-2$ ile $e$, $h$, $f$ özvektörleri olduğunu gösterin.
2. $I$ bir ideal ve $x = ae + bh + cf \in I$ olsun. $[h, x]$ ve $[h, [h, x]]$'i hesaplayın. $ae$, $bh$ ve $cf$'nin $I$ içinde olduğunu gösterin.
3. Sıfırdan farklı bir idealin $e$, $h$ ya da $f$'yi içerdiğini, sonra da $\mathfrak{sl}_2$ olduğunu sonuçlandırın.
4. Şimdi karakteristik $2$ olsun. $x = e$, $y = f$, $z = h$'nin Heisenberg cebirinin parantezlerini sağladığını gösterin.
:::

::: exercise exr:lalg-so4 {level=3}
$\mathbb{C}$ üzerinde $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$ olduğunun ikinci bir ispatını verin. $W = M_2(\mathbb{C})$ olsun.

1. $(a, b) \in \mathfrak{sl}_2 \times \mathfrak{sl}_2$ ve $M \in W$ için $\rho(a, b)M = aM - Mb$ koyun. $\rho$'nun $\mathfrak{sl}_2 \times \mathfrak{sl}_2$'nin $W$ üzerinde bir temsili olduğunu gösterin.
2. $\beta(M, N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN)$ koyun. $\beta$'nın, $\beta(M, M) = 2 \det M$ olan, dejenere olmayan simetrik bir çift doğrusal form olduğunu gösterin.
3. $2 \times 2$ matrisler için $\operatorname{adj} N = (\operatorname{tr} N) I - N$ ve $N \operatorname{adj} N = (\operatorname{adj} N) N = (\det N) I$'dır. $\beta(M, N) = \operatorname{tr}(M \operatorname{adj} N)$ olduğunu, sonra da bütün $M$ için $\beta(\rho(a, b)M, M) = 0$ olduğunu gösterin.
4. $\rho$'nun $\mathfrak{sl}_2 \times \mathfrak{sl}_2$'den $\mathfrak{so}(W, \beta)$ üzerine bir izomorfizma olduğunu ve bu cebirin $\mathfrak{so}_4$'ün bir kopyası olduğunu çıkarın.
:::

::: exercise exr:lalg-heisenberg-der {level=3}
$L$, tabanı $x, y, z$ olan Heisenberg cebiri olsun. $\operatorname{Der} L$'nin boyutunun $6$ olduğunu ve iç türetmelerin boyutu $2$ olan bir alt uzay oluşturduğunu gösterin. Sonra, $D$'yi $L/kz$ üzerinde indüklediği dönüşüme göndermenin $\mathfrak{gl}_2$ üzerine örten olduğunu ve çekirdeğinin iç türetmeler olduğunu gösterin.
:::

::: exercise exr:lalg-so3-sl2r {level=3}
$\mathfrak{so}_3$ ve $\mathfrak{sl}_2(\mathbb{R})$ gerçek Lie cebirlerinin izomorf olmadığını gösterin.

1. Bir $\phi : L \to L'$ izomorfizması için $\operatorname{ad} x$ ve $\operatorname{ad} \phi(x)$'in özdeğerlerinin aynı olduğunu gösterin.
2. $\mathfrak{sl}_2(\mathbb{R})$'de $\operatorname{ad} h$'nin $2$ özdeğeri olduğuna dikkat edin.
3. @prop:lalg-so3-cross önermesini kullanarak $\mathfrak{so}_3$'te hiçbir $\operatorname{ad} x$ dönüşümünün $0$'dan farklı bir gerçek özdeğeri olmadığını gösterin. İpucu: $\mathbf{v} \times \mathbf{w}$, $\mathbf{w}$'ye ortogonaldir.
:::

::: exercise exr:lalg-dim-three {level=4 source=erdmannwildon2006}
$\mathbb{C}$ üzerinde boyutu $3$ olan her $L$ Lie cebirinin aşağıdakilerden tam olarak birine izomorf olduğunu gösterin.

1. Değişmeli cebir.
2. Heisenberg cebiri.
3. $L_2 \times \mathbb{C}$ çarpımı; burada $L_2$'nin $[x, y] = y$ olan $x, y$ tabanı vardır.
4. Tabanı $x, y, z$ olan ve $[x, y] = y$, $[x, z] = y + z$, $[y, z] = 0$ olan cebir.
5. $a \ne 0$ için, tabanı $x, y, z$ olan ve $[x, y] = y$, $[x, z] = az$, $[y, z] = 0$ olan $L_a$ cebiri. Burada ancak ve ancak $b = a$ ya da $b = 1/a$ ise $L_a \cong L_b$'dir.
6. $\mathfrak{sl}_2$.

$L' = [L, L]$'nin boyutuna göre ilerleyin. $\dim L' = 2$ için, önce $\operatorname{tr} \operatorname{ad}[u, v] = 0$ (@prop:lalg-adjoint) eşitliğini kullanarak $L'$'nün değişmeli olduğunu gösterin. $\dim L' = 3$ için, $Z(L) = 0$ olduğunu ve bir $\operatorname{ad} x$'in sıfırdan farklı bir özdeğeri olduğunu gösterin.
:::

::: exercise exr:lalg-su2 {level=4 source=stillwell2008}
$g^{*}$ eşlenik devrik olmak üzere, $SU(2)$, $g^{*} g = I$ ve $\det g = 1$ olan karmaşık $2 \times 2$ matrisler $g$'nin grubu olsun. $\mathfrak{su}_2$, $x^{*} = -x$ ve $\operatorname{tr} x = 0$ olan $x$'lerin gerçek uzayı olsun.

1. $x \in \mathfrak{su}_2$ ve $t \in \mathbb{R}$ için $e^{tx} \in SU(2)$ olduğunu ve $\mathfrak{su}_2$'nin boyutu $3$ olan bir gerçek Lie cebiri olduğunu gösterin.
2. $\sigma_1$, $\sigma_2$, $\sigma_3$, sırasıyla satırları $(0, 1), (1, 0)$, satırları $(0, -i), (i, 0)$ ve satırları $(1, 0), (0, -1)$ olan matrisler olsun. $u_k = -\tfrac{i}{2} \sigma_k$ koyun. $[u_1, u_2] = u_3$, $[u_2, u_3] = u_1$ ve $[u_3, u_1] = u_2$ olduğunu gösterin.
3. Gerçek Lie cebirleri olarak $\mathfrak{su}_2 \cong \mathfrak{so}_3$ olduğunu çıkarın.
4. $-I$'nın $SU(2)$'nin merkezinde olduğunu, $SO(3)$'ün merkezinin ise $\{I\}$ olduğunu gösterin. Demek ki gruplar izomorf değildir.
:::

::: exercise exr:lalg-sl3-compute {level=2 compute=true}
@alg:lalg-structure-constants algoritmasını kullanarak $\mathfrak{sl}_3$'ün yapı sabitlerini, $i \ne j$ olan altı $E_{ij}$ biriminden ve onları izleyen $h_1 = E_{11} - E_{22}$ ve $h_2 = E_{22} - E_{33}$'ten oluşan tabanda hesaplayın. $64$ sıralı ikilinin kaçının parantezi sıfırdan farklıdır, $512$ sabitin kaçı sıfırdan farklıdır ve hangi değerler görülür? Tablo üzerinde @alg:lalg-jacobi algoritmasını çalıştırın.
:::

::: exercise exr:lalg-cross-lean {level=2 lean=true}
Mathlib'de `u v : Fin 3 → R` vektörlerinin vektörel çarpımı `u ⨯₃ v`'dir. @eq:lalg-cross-jacobi Jacobi özdeşliğini bu biçimde `jacobi_cross` ile ispatlayın.

```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  sorry
```
:::
