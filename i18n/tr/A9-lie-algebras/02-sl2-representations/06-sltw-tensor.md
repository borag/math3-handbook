---
title: "Tensör çarpımları"
source: content/A9-lie-algebras/02-sl2-representations/06-sltw-tensor.md
source_hash: "4c6789e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tensör çarpımının ağırlıkları

@prop:lalg-new-modules gereğince iki modülün [[tensor-product|tensör çarpımı]], $z \in \mathfrak{sl}_2$ için $z(v \otimes w) = zv \otimes w + v \otimes zw$ ile bir modüldür. $hv = \lambda v$ ve $hw = \mu w$ ise
$$ h(v \otimes w) = (\lambda + \mu)\, v \otimes w . $$ {#eq:sltw-tensor-weight}
Demek ki ağırlıklar toplanır. $V(m) \otimes V(n)$'de $v_0, \dots, v_m$ ve $w_0, \dots, w_n$ standart tabanlar olsun. $v_i \otimes w_j$ vektörleri ağırlık vektörlerinden oluşan bir taban oluşturur ve $v_i \otimes w_j$'nin ağırlığı $m - 2i + n - 2j$'dir. $i$'nin aşağıya, $j$'nin yana doğru gittiği bir ızgarada ağırlık, $i + j$'nin sabit olduğu doğrular üzerinde sabittir (@fig:sltw-tensor-grid).

::: figure fig:sltw-tensor-grid {fig=a9-sltw-tensor-grid width=0.85}
$V(3) \otimes V(2)$'nin ağırlıkları. $i$ satırındaki ve $j$ sütunundaki hücrede $v_i \otimes w_j$'nin $5 - 2(i + j)$ ağırlığı vardır. Doğrular eşit ağırlıklı hücreleri birleştirir. Noktaların gösterdiği gibi, $5, 3, 1, -1, -3, -5$ ağırlıklarının katlılıkları $1, 2, 3, 3, 2, 1$'dir.
:::

Kısım 2.7'de bu kısım kullanılmadan ispatlanan @prop:sltw-complete-reducibility gereğince modül, indirgenemez modüllerin bir direkt toplamıdır. Resimden ve @eq:sltw-multiplicity formülünden $a_5 = 1$, $a_3 = 2 - 1 = 1$ ve $a_1 = 3 - 2 = 1$ olduğunu okuyabiliriz. Demek ki $V(3) \otimes V(2) = V(5) \oplus V(3) \oplus V(1)$'dir; boyutlar $12 = 6 + 4 + 2$'dir. Burada, böyle formüllerde alışılmış olduğu gibi, modüllerin bir izomorfizması için $=$ yazarız.

::: theorem thm:sltw-clebsch-gordan (Clebsch-Gordan formülü) {lean="none: needs tensor products of the modules V(m) and complete reducibility, which Mathlib does not have for sl2"}
$m \ge n \ge 0$ tam sayılar olsun. $\mathfrak{sl}_2(\mathbb{C})$ üzerinde modüller olarak
$$ V(m) \otimes V(n) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n) . $$ {#eq:sltw-clebsch-gordan}
$0 \le s \le n$ olan her $k = m + n - 2s$ için yalnız bir $V(k)$ olmak üzere $n + 1$ toplam terimi vardır.
:::

Bu, **Clebsch-Gordan formülü**dür (Clebsch-Gordan formula). $v \otimes w \mapsto w \otimes v$ ile $V(m) \otimes V(n) \cong V(n) \otimes V(m)$ olduğundan, $m < n$ için son toplam terimi $V(n - m)$'dir. Demek ki genel olarak son terim $V(\lvert m - n \rvert)$'dir.

::: proof
Kısım 2.7'nin bu kısmı kullanmadan ispatladığı @prop:sltw-complete-reducibility gereğince modül, indirgenemez modüllerin bir direkt toplamıdır. Demek ki katlılıklarını bulmak yeter. Bütün ağırlıklar $0 \le s \le m + n$ olmak üzere $m + n - 2s$ biçimindedir ve bu ağırlığın katlılığı, $i + j = s$, $0 \le i \le m$ ve $0 \le j \le n$ olan $(i, j)$ ikililerinin sayısıdır.

$0 \le 2s \le m + n$ olsun. $s \le n$ ise $s \le m$ de geçerlidir ve $j$, $0, \dots, s$'nin her biri olabilir. Bu, $s + 1$ ikili verir. $n < s$ ise $s \le (m + n)/2 \le m$'dir ve $j$, $0, \dots, n$'nin her biri olabilir. Bu, $n + 1$ ikili verir.

$k = m + n - 2s \ge 0$ koyun. @eq:sltw-multiplicity gereğince $V(k)$ toplam terimlerinin sayısı, $s$ için katlılık eksi $s - 1$ için katlılıktır. Bu, $0 \le s \le n$ için $(s + 1) - s = 1$, $s > n$ için $(n + 1) - (n + 1) = 0$'dır. $s = 0, \dots, n$ değerleri $k = m + n, m + n - 2, \dots, m - n$ verir.
:::

@fig:sltw-clebsch-gordan içindeki kancalar sayımı bir resimle yeniden ispatlar: dış kanca ilk satır boyunca ve son sütundan aşağıya gider. $m + n + 1$ hücresi vardır ve geriye kalan, $V(m - 1) \otimes V(n - 1)$'in ızgarasıdır. Ama bir kancanın bir alt modül germesi gerekmez. Örneğin $f(v_0 \otimes w_0) = v_1 \otimes w_0 + v_0 \otimes w_1$, ilk satır ile son sütunun germesinde değildir. @exr:sltw-clebsch-gordan-vectors, toplam terimlerini üreten vektörler bulur.

::: figure fig:sltw-clebsch-gordan {fig=a9-sltw-clebsch-gordan width=0.9}
@fig:sltw-tensor-grid içindeki ızgara, kancalara kesilmiş olarak. Dış kanca $V(5)$'in $5, 3, 1, -1, -3, -5$ ağırlıklarından, sonraki $3, 1, -1, -3$'ten, sonuncusu $1, -1$'den geçer. Sağda her kanca bir dizidir.
:::

::: example ex:sltw-small-tensors (Küçük tensör çarpımları)
Formül $V(1) \otimes V(1) = V(2) \oplus V(0)$ verir; boyutlar $4 = 3 + 1$'dir. @ex:sltw-primitive-adjoint gereğince ilkel vektörler $x \otimes x$ ve $x \otimes y - y \otimes x$'tir. $V(2)$ toplam teriminin tabanı $x \otimes x$, $x \otimes y + y \otimes x$, $y \otimes y$, yani simetrik tensörlerdir. $V(0)$ toplam terimini çarpık simetrik tensör gerer.

Üç çarpan için formülü iki kez uygularız. $V(2) \otimes V(2) = V(4) \oplus V(2) \oplus V(0)$ olduğundan
$$ \begin{aligned} V(2) \otimes V(2) \otimes V(1) &= (V(4) \otimes V(1)) \oplus (V(2) \otimes V(1)) \oplus (V(0) \otimes V(1)) \\ &= V(5) \oplus V(3) \oplus V(3) \oplus V(1) \oplus V(1) . \end{aligned} $$
Boyut $3 \cdot 3 \cdot 2 = 18 = 6 + 4 + 4 + 2 + 2$'dir.
:::

## Simetrik kuvvetler

$V$, $\mathfrak{sl}_2$ üzerinde bir modül ve $k \ge 0$ olsun. @def:wedge-symmetric-power tanımındaki $S^kV$ [[symmetric-power|simetrik kuvveti]] üzerinde şunu koyun:
$$ z(u_1 u_2 \cdots u_k) = \sum_{i=1}^{k} u_1 \cdots (zu_i) \cdots u_k \qquad (z \in \mathfrak{sl}_2,\ u_i \in V) . $$ {#eq:sltw-symmetric-action}
Sağ taraf her $u_i$'ye göre doğrusaldır ve $u_i$'ler permüte edildiğinde değişmez, dolayısıyla $S^kV$ üzerinde bir doğrusal operatör tanımlar. $z(z'(u_1 \cdots u_k))$ içinde $z$ ve $z'$'nün farklı çarpanlar üzerinde etki ettiği terimler $z$ ve $z'$'ye göre simetriktir, dolayısıyla $zz' - z'z$ içinde birbirini götürürler. İkisinin de $u_i$ üzerinde etki ettiği terimler $[z, z']u_i$ verir. Demek ki $S^kV$ bir modüldür. $u_1 \wedge \dots \wedge u_k$ ile aynı kural, $zu \wedge u + u \wedge zu = 0$ olduğundan, iki çarpan eşit olduğunda $0$'dır ve $\Lambda^kV$ [[exterior-power|dış kuvvetini]] bir modül yapar.

::: proposition prop:sltw-symmetric-powers ($V(1)$'in simetrik kuvvetleri) {lean="none: needs symmetric powers as modules of sl2 and the classification of its modules; Mathlib has neither"}
Her $k \ge 0$ için, $\mathfrak{sl}_2(\mathbb{C})$ üzerinde modüller olarak $S^kV(1) \cong V(k)$'dir.
:::

::: proof
$V(1)$'in, @eq:sltw-on-xy etkisiyle $x, y$ tabanı vardır. @thm:wedge-symmetric-basis gereğince $S^kV(1)$, $x$ ve $y$'nin derecesi $k$ olan homojen polinomlarının uzayına izomorftur; burada $u_1 \cdots u_k$ çarpımı polinomların çarpımına gider. Bu izomorfizma altında @eq:sltw-symmetric-action çarpım kuralıdır. Demek ki $e$, $h$ ve $f$, $x$ ve $y$ üzerindeki değerleri @eq:sltw-on-xy ile verilen türetmeler olarak etki eder. Bunlar @eq:sltw-operators operatörleridir ve bu operatörlerle birlikte bu uzay, @def:sltw-irreducible-module gereğince $V(k)$'dir.
:::

Başka bir modülün bir simetrik kuvvetinin indirgenemez olması gerekmez: @exr:sltw-square-of-v2 gereğince $S^2V(2) = V(4) \oplus V(0)$'dır.

::: check chk:sltw-tensor
1. $V(4) \otimes V(1)$'i parçalarına ayırın ve boyutu kontrol edin.
2. $V(7) \otimes V(3)$'ün kaç toplam terimi vardır ve en küçüğü hangisidir?
3. $V(1) \otimes V(1) \otimes V(1)$'de hangi $V(k)$'ler, kaçar kez bulunur?
:::
