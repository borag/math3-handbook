---
title: "Tensör çarpımları"
source: content/G12-lie-groups/06-representations-su2/05-sutw-clebsch-gordan.md
source_hash: "bb77fb73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_m \otimes V_n$ nasıl parçalanır? Açık dönüşümlerle yanıtlarız. $p \otimes q$ tensörü, dört $z_1, z_2, w_1, w_2$ değişkeninin $p(z)q(w)$ polinomudur. Demek ki $V_m \otimes V_n$, $z$'ye göre $m$ dereceli homojen, $w$'ye göre $n$ dereceli homojen olan $P(z, w)$ polinomlarının uzayıdır ve $(gP)(z, w) = P(g^{-1}z, g^{-1}w)$'dir. Şu verilsin:
$$ \Omega = \frac{\partial}{\partial z_1}\frac{\partial}{\partial w_2} - \frac{\partial}{\partial z_2}\frac{\partial}{\partial w_1} . $$ {#eq:sutw-omega}

::: lemma lem:sutw-omega (Operatör grupla değişmelidir) {lean="none: the statement uses the operator Omega on polynomials in z and w, which this library has not defined yet"}
Bütün $g \in SL(2, \mathbb{C})$ ve bütün $P(z, w)$ polinomları için $\Omega(gP) = g(\Omega P)$'dir.
:::

::: proof
$h = g^{-1}$ olsun. Zincir kuralı $\frac{\partial}{\partial z_i}P(hz, hw) = \sum_k h_{ki}\frac{\partial P}{\partial z_k}(hz, hw)$ verir, $w$ için de aynısı geçerlidir. Demek ki
$$ \Omega(gP)(z, w) = \sum_{k,l} (h_{k1}h_{l2} - h_{k2}h_{l1}) \frac{\partial^2 P}{\partial z_k\,\partial w_l}(hz, hw) . $$
Parantezin içi $k = l$ için $0$, $(k, l) = (1, 2)$ için $\det h$, $(2, 1)$ için $-\det h$'dir. $\det h = 1$ olduğundan toplam $(\Omega P)(hz, hw)$'dir.
:::

$0 \le r \le \min(m, n)$ için $\Omega$'yı $P$'ye tam $r$ kez uygular, sonra $w = z$ koyarız:
$$ T_r \colon V_m \otimes V_n \to V_{m+n-2r} , \qquad (T_rP)(z) = (\Omega^rP)(z, z) . $$ {#eq:sutw-transvectant}
Lemma gereğince $T_r$, $SU(2)$'nin temsillerinin bir dönüşümüdür. $T_0(p \otimes q) = pq$ çarpımdır, $T_1(p \otimes q)$ ise $p$ ve $q$'nun Jacobi determinantıdır.

::: theorem thm:sutw-clebsch-gordan (Tensör çarpımları) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
$k = \min(m, n)$ olmak üzere $P \mapsto (T_0P, T_1P, \dots, T_kP)$ dönüşümü, $SU(2)$'nin temsillerinin bir izomorfizmasıdır:
$$ V_m \otimes V_n \cong V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|} . $$ {#eq:sutw-clebsch-gordan}
:::

::: proof
*Hiçbir $T_r$ $0$ değildir.* $P = z_1^mw_2^n$ için @eq:sutw-omega içindeki yalnızca birinci çarpım katkı verir. Demek ki $T_rP = \frac{m!}{(m-r)!}\frac{n!}{(n-r)!}z_1^{m-r}z_2^{n-r} \ne 0$'dır.

*Dönüşüm örtendir.* $U$, @eq:sutw-clebsch-gordan eşitliğinin sağ tarafı ve $J \subseteq U$ görüntü olsun. $J \ne U$ olduğunu varsayalım. $U$ üzerinde değişmez bir iç çarpım için $J^\perp$ tümleyeni $0$ değildir, dolayısıyla indirgenemez bir $W$ alt uzayı içerir. $U$'nun toplam terimlerinin boyutları farklıdır, dolayısıyla @prop:sutw-schur gereğince $W$ bunlardan biridir, diyelim ki $V_{m+n-2r}$. @lem:sutw-orthogonal gereğince öteki toplam terimleri $W$'ye diktir. Demek ki $J$ ötekilerin toplamının içindedir ve $T_r = 0$'dır; bu ise yanlıştır.

*Boyutlar eşittir.* $r = 0, \dots, k$ için $m + n - 2r + 1$'in toplamı $(k + 1)(m + n + 1 - k) = (m + 1)(n + 1)$'dir. Demek ki dönüşüm birebir örtendir.
:::

A9'da $\mathfrak{sl}_2$'nin modülleri için, ağırlıkların sayılmasıyla bulunan parçalanma vardır (@thm:sltw-clebsch-gordan). Karakterler için teorem $\chi_m\chi_n = \chi_{m+n} + \chi_{m+n-2} + \dots + \chi_{|m-n|}$ olduğunu söyler.

::: example ex:sutw-three-two ($V_3 \otimes V_2$)
$V_3 \otimes V_2 \cong V_5 \oplus V_3 \oplus V_1$'dir ve $4 \cdot 3 = 12 = 6 + 4 + 2$'dir. $p_i \otimes p_j$ çarpımlarının ağırlıkları $(3 - 2i) + (2 - 2j)$'dir. @fig:sutw-product içindeki $12$ nokta, her parça için bir tane olmak üzere üç dizi oluşturur.
:::

::: figure fig:sutw-product {fig=g12-sutw-product width=0.75}
$V_3 \otimes V_2$'nin ağırlıkları. $3 - 2i$ sütunundaki ve $2 - 2j$ satırındaki nokta $p_i \otimes p_j$'yi gösterir ve üzerindeki sayı toplamdır. Üç dizinin ağırlıkları $V_5$, $V_3$ ve $V_1$'inkilerdir. Diziler yalnızca sayımı gösterir: $V_3$'ün bir ağırlık vektörü birkaç çarpımın bir bileşimidir.
:::

::: example ex:sutw-one-one ($V_1 \otimes V_1$)
$p_0 = z_2$ ve $p_1 = -z_1$ cinsinden, $V_1 \otimes V_1$'in parçalarının ortonormal tabanları şunlardır:
$$ V_2 : \; p_0 \otimes p_0 , \;\; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 + p_1 \otimes p_0) , \;\; p_1 \otimes p_1 ; \qquad V_0 : \; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 - p_1 \otimes p_0) . $$
Demek ki $V_2 = \operatorname{Sym}^2 V_1$ ve $V_0 = \Lambda^2 V_1$'dir. Genel olarak $z$ ile $w$'nin yerlerini değiştirmek $\Omega$'nın işaretini değiştirir. Demek ki $V_m \otimes V_m$ üzerinde $V_{2m-2r}$ parçası, $r$ çift sayıysa simetrik, $r$ tek sayıysa alternedir (@exr:sutw-squares).
:::

$n = m$ için son parça $V_0$'dır. Demek ki $V_m$ üzerinde grubun koruduğu, sıfırdan farklı bir çift doğrusal form vardır ve bir çarpan farkıyla bu $\Omega^m(p(z)q(w))$'dir. Kısım 6.8 bunu kullanır.

::: pitfall pit:sutw-tensor (Grupların tensör çarpımı değildir)
$m, n \ge 1$ ise $V_m \otimes V_n$, $SU(2)$ altında indirgenebilirdir. $SU(2) \times SU(2)$ grubu da onun üzerinde $(g, h)(v \otimes w) = gv \otimes hw$ ile etki eder. Bu temsil indirgenemezdir (@exr:sutw-so4). Teorem $(g, g)$ ikilileri hakkındadır.
:::

::: check chk:sutw-clebsch-gordan
1. $V_4 \otimes V_2$'yi parçalarına ayırın ve boyutları kontrol edin.
2. $V_2 \otimes V_2$'de $P = z_1^2w_2^2$ için $T_1$ ve $T_2$'yi hesaplayın.
3. Hangi $m$ ve $n$ için $V_m \otimes V_n$, $V_0$'ı içerir?
:::
