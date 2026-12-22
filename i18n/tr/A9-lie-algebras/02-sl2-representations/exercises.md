---
title: "Alıştırmalar"
source: content/A9-lie-algebras/02-sl2-representations/exercises.md
source_hash: "d3cefc44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alıştırma aksini söylemedikçe bütün modüller $\mathfrak{sl}_2(\mathbb{C})$ üzerindedir ve sonlu boyutludur.

::: exercise exr:sltw-v3-matrices {level=1}
$V(3)$ üzerinde $e$, $h$ ve $f$'nin standart tabandaki matrislerini yazın. Bunlarla $[e, f] = h$ olduğunu kontrol edin.
:::

::: exercise exr:sltw-weights-of-tensor {level=1}
$V(2) \otimes V(1)$'in ağırlıklarını katlılıklarıyla birlikte bulun. İçinde hangi indirgenemez modüller bulunur?
:::

::: exercise exr:sltw-adjoint {level=1}
$\mathfrak{sl}_2$'nin adjoint modülünün $v_0 = e$ ilkel vektöründen başlayın. @thm:sltw-classification teoremindeki gibi $v_1$ ve $v_2$'yi hesaplayın ve $V(2)$'den adjoint modüle bir izomorfizma verin.
:::

::: exercise exr:sltw-read-multiplicities {level=1}
Bir modülün katlılıkları $n_0 = 3$, $n_1 = 2$, $n_2 = 2$, $n_3 = 2$, $n_4 = 1$ ve $\lambda \ge 5$ için $n_\lambda = 0$'dır. Toplam terimlerini ve boyutunu bulun.
:::

::: exercise exr:sltw-commutation {level=2}
Bu alıştırma @lem:sltw-commutation lemmasının ayna görüntüsüdür.

1. $k \ge 1$ için her modülde $[h, e^k] = 2ke^k$ ve $[f, e^k] = -ke^{k-1}(h + k - 1)$ olduğunu, $f$'yi her seferinde tek bir $e$ çarpanının ötesine geçirerek ispatlayın.
2. $v$, ağırlığı $\lambda$ olan bir ilkel vektör olsun. $e^kf^kv = sv$ olan $s$ skalerini bulun.
:::

::: exercise exr:sltw-c-scalar {level=2}
@prop:sltw-c-scalar önermesini Schur lemması olmadan ispatlayın: standart tabanın her vektörü için $cv_i$'yi @eq:sltw-action formüllerinden hesaplayın. Sonra $c$'nin $V(m)$ üzerindeki izini bulun.
:::

::: exercise exr:sltw-count {level=2}
$V$ bir modül olsun. @cor:sltw-count sonucunun, ilkel vektörleri sayan ikinci bir ispatını verin.

1. $V$'nin indirgenemez toplam terimlerinin sayısının $\dim \ker e$ olduğunu gösterin.
2. $e : V_\lambda \to V_{\lambda+2}$'nin her $\lambda \ge -1$ tam sayısı için örten olduğunu gösterin.
3. $\dim \ker e = \dim V_0 + \dim V_1$ olduğunu çıkarın.
:::

::: exercise exr:sltw-square-of-v2 {level=2}
1. $S^2V(2) \cong V(4) \oplus V(0)$ ve $\Lambda^2V(2) \cong V(2)$ olduğunu gösterin.
2. $S^2V(2)$'de ağırlığı $0$ olan bir ilkel vektör bulun. $v_0, v_1, v_2$ ikinci dereceden bir polinomun katsayıları olarak okunursa, bu ifadeyi daha önce nerede gördünüz?
:::

::: exercise exr:sltw-sl3 {level=2}
@prop:sltw-sl3-restrictions önermesini Kısım 2.7 olmadan yeniden ispatlayın.

1. $u_1, \dots, u_r$, bir $V$ modülünde doğrusal bağımsız ilkel vektörler olsun. Ürettikleri alt modüllerin toplamının direkt olduğunu gösterin.
2. İki üçlü için $\mathfrak{sl}_3$'te doğrusal bağımsız ilkel vektörler bulun ve boyutları toplayın.
:::

::: exercise exr:sltw-dual {level=2}
$\varphi_0, \dots, \varphi_m$, $V(m)$'nin standart tabanının dual tabanı olsun. $V(m)^*$ içinde $\varphi_i$'ler üzerinde $e$, $h$ ve $f$'yi hesaplayın. Sonra bir $V(m) \to V(m)^*$ izomorfizması bulun.
:::

::: exercise exr:sltw-triple-product {level=2 compute=true}
@alg:sltw-decompose algoritmasını kullanarak $V(4) \otimes V(3) \otimes V(2)$'yi indirgenemez modüllere ayırın. Boyutu kontrol edin ve sayımı @cor:sltw-count ile kontrol edin.
:::

::: exercise exr:sltw-lean {level=2 lean=true}
Mathlib'de `IsSl2Triple h e f` bir sl2-üçlüsüdür ve `t.HasPrimitiveVectorWith v μ`, $v$'nin ağırlığı $\mu$ olan bir ilkel vektör olduğunu söyler. $\mu$'nün bir doğal sayı olduğunu ispatlayın.

```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  sorry
```
:::

::: exercise exr:sltw-clebsch-gordan-vectors {level=3}
@thm:sltw-clebsch-gordan teoremini ilkel vektörlerle ve Kısım 2.7 olmadan yeniden ispatlayın. $m \ge n \ge 0$, $v_i$'ler ve $w_j$'ler de standart tabanlar olsun.

1. $0 \le s \le n$ için, $eu_s = 0$ olan bütün $u_s = \sum_{i=0}^{s} c_i\, v_i \otimes w_{s-i}$'leri bulun.
2. $u_0, \dots, u_n$'nin, toplamı direkt olan ve $V(m) \otimes V(n)$'nin tümü olan alt modüller ürettiğini gösterin.
3. $V(3) \otimes V(2)$ için $u_1$'i açıkça yazın.
:::

::: exercise exr:sltw-second-proof {level=3}
@prop:sltw-complete-reducibility önermesini Bölüm 5'in kullandığı yöntemle ispatlayın. $W$, $V$'nin bir alt modülü olsun.

1. $W$ indirgenemez ve $\dim V = \dim W + 1$ olsun. $W$'nin bir tümleyeni olduğunu gösterin. İpucu: $W \not\cong V(0)$ ise $c$'yi kullanın.
2. Aynısını $\dim V = \dim W + 1$ olan her $W$ alt modülü için, $\dim W$ üzerinde tümevarımla gösterin.
3. Herhangi bir $W \ne 0$ için $\mathfrak{sl}_2$, $V \to W$ doğrusal dönüşümleri üzerinde $(z\varphi)(v) = z\varphi(v) - \varphi(zv)$ ile etki etsin. 2. maddeyi, $W$ üzerinde bir skaler olan dönüşümlere uygulayın ve $W$'nin bir tümleyenini bulun.
:::

::: exercise exr:sltw-char-three {level=3}
$K$, karakteristiği $3$ olan bir cisim ve $V$, $x$ ve $y$'nin kübik polinomlarının $\mathfrak{sl}_2(K)$ üzerindeki modülü olsun.

1. $T = \langle x^3, y^3 \rangle$'ün, alt modül olan bir tümleyeni olmadığını gösterin. Demek ki $V$ yarı basit değildir.
2. $V$'nin bütün alt modüllerini bulun.
:::

::: exercise exr:sltw-verma {level=3}
$\lambda \in \mathbb{C}$ için $M_\lambda$, @prop:sltw-infinite önermesindeki modül olsun.

1. $c$'nin $M_\lambda$ üzerinde $\lambda(\lambda + 2)/2$ skaleri olduğunu gösterin.
2. $m \ge 0$ bir tam sayı olsun. $M_m$'nin $0$ ve $M_m$'den farklı yalnız bir alt modülü olduğunu, bunun $N = \langle v_{m+1}, v_{m+2}, \dots \rangle$ olduğunu ve $N \cong M_{-m-2}$ olduğunu gösterin.
3. $\lambda \ne \mu$ için $M_\lambda$ ve $M_\mu$'nün izomorf olmadığını gösterin. Bunların hangilerinde $c$ skaleri aynıdır?
:::

::: exercise exr:sltw-partitions-in-a-box {level=4 source=stanley1980}
$f$, $S^aV(b)$'deki $v_\pi$ çarpımları üzerinde etki etsin; burada $\pi$, en çok $a$ parçalı ve her parçası en çok $b$ olan bölüntüleri dolaşır. $P_s$, bunların büyüklüğü $s$ olanlarının kümesi, $p(s)$ de onun eleman sayısı olsun.

1. $fv_\pi$'nin, diyagramı $\pi$'nin diyagramının bir hücre fazlası olan $\pi'$'ler üzerinden, $v_{\pi'}$'lerin pozitif tam sayı katsayılı bir toplamı olduğunu gösterin. Katsayıları bulun.
2. $2s < ab$ olsun. $f$'nin, $\pi \in P_s$ olan $v_\pi$'lerin germesi üzerinde birebir olduğunu gösterin. Demek ki $p(s) \le p(s + 1)$'dir.
3. $2s < ab$ için, her bölüntüye bir hücre ekleyen birebir bir $P_s \to P_{s+1}$ dönüşümü olduğunu çıkarın.
4. Kutudaki bölüntülerden oluşan bir antizincirin en çok $p(\lfloor ab/2 \rfloor)$ elemanı olduğunu gösterin.
:::

::: exercise exr:sltw-spin {level=4 source=hall2015}
$\mathfrak{su}_2$, $z^* = -z$ olan ve izi $0$ olan karmaşık $2 \times 2$ matrisler $z$'nin, @exr:lalg-su2 içindeki $u_1, u_2, u_3$ tabanıyla birlikte gerçek Lie cebiri olsun. Fizik $J_k = iu_k$'yi kullanır.

1. Üzerinde $\mathfrak{su}_2$'nin karmaşık doğrusal dönüşümlerle etki ettiği bir karmaşık vektör uzayının, $\mathfrak{sl}_2(\mathbb{C})$ üzerinde bir modülle aynı şey olduğunu gösterin. $\mathfrak{su}_2$'nin, $j = 0, \tfrac12, 1, \tfrac32, \dots$ olmak üzere her $2j + 1$ boyutunda yalnız bir indirgenemez karmaşık modülü olduğunu çıkarın. $j$ sayısı spindir.
2. $J_3 = \tfrac12 h$ ve $J_1^2 + J_2^2 + J_3^2 = \tfrac12 c$ olduğunu gösterin. Spin $j$ için bunların özdeğerlerini bulun.
3. Spini $\tfrac12$ olan iki parçacığın durum uzayı $V(1) \otimes V(1)$'dir. Hangi toplam spinler bulunur?
4. $e^{2\pi u_3}$'ün $V(m)$ üzerinde $(-1)^m$ olarak etki ettiğini gösterin. Tam bir dönüş, spini $\tfrac12$ olan bir parçacığa ne yapar?
:::
