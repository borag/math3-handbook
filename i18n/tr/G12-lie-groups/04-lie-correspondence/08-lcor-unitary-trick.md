---
title: "Weyl'in hilesi"
source: content/G12-lie-groups/04-lie-correspondence/08-lcor-unitary-trick.md
source_hash: "23604005"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son ispattaki, $\mathfrak{sl}(2, \mathbb{R})$'den $\mathfrak{sl}(2, \mathbb{C})$'ye geçiş adımı başka gerçek formlar için de işler. Kompakt $\mathfrak{su}(n)$ formu için, kompakt bir grubun temsillerini karmaşık bir grubun temsillerine bağlar. Weyl bunu 1925'te kullandı.

$SL(n, \mathbb{C})$'nin, sonlu boyutlu bir karmaşık uzay üzerindeki bir $\Phi \colon SL(n, \mathbb{C}) \to GL(V)$ temsili, $\Phi(g)$'nin elemanları, @def:gliea-complex-lie-group anlamında, $g$'nin elemanlarının holomorf fonksiyonları ise holomorftur. Bu, ancak ve ancak $d\Phi_I$ karmaşık doğrusal ise geçerlidir: $g$'deki diferansiyel $gZ \mapsto \Phi(g) \, d\Phi_I(Z)$'dir.

::: proposition prop:lcor-unitary-trick ($SU(n)$'nin ve $SL(n, \mathbb{C})$'nin temsilleri) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
$n \ge 2$ olsun ve $V$ sonlu boyutlu bir karmaşık vektör uzayı olsun. Kısıtlama ve diferansiyel, şunlar arasında birebir eşlemeler verir:

- $SL(n, \mathbb{C})$'nin $V$ üzerindeki holomorf temsilleri;
- $SU(n)$'nin $V$ üzerindeki sürekli temsilleri;
- $\mathfrak{sl}(n, \mathbb{C})$'nin $V$ üzerindeki karmaşık doğrusal temsilleri;
- $\mathfrak{su}(n)$'nin $V$ üzerindeki gerçek doğrusal temsilleri.

Birbirine ait olan dört temsilin değişmez alt uzayları aynıdır. Bu dört türden her temsil, indirgenemez temsillerin bir direkt toplamıdır.
:::

::: proof
*Cebirler.* @eq:gliea-skew-hermitian gereğince her $Z \in \mathfrak{sl}(n, \mathbb{C})$, biricik $X, Y \in \mathfrak{su}(n)$ ile $X + iY$'dir. Demek ki $\mathfrak{su}(n)$'nin gerçek doğrusal bir $\varphi$ temsilinin yalnız bir karmaşık doğrusal genişlemesi vardır, bu da $\varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y)$'dir. Parantezleri korur, çünkü $\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$ eşitliğinin iki tarafı da karmaşık çift doğrusaldır ve $Z, Z' \in \mathfrak{su}(n)$ için eşittir. Demek ki $\mathfrak{sl}(n, \mathbb{C})$'nin bir temsilidir.

*Gruplar.* $SU(n)$ grubu basit bağlantılıdır (@thm:gsub-pi1-classical). Demek ki diferansiyel, $SU(n)$'nin pürüzsüz temsillerinden $\mathfrak{su}(n)$'nin temsillerine birebir örten bir dönüşümdür (@thm:lcor-integrate) ve her sürekli temsil pürüzsüzdür (@thm:gexp-continuous-smooth). @thm:gsub-polar gereğince $SL(n, \mathbb{C})$, $SU(n)$ ile bir gerçek vektör uzayının çarpımına difeomorftur. Demek ki o da basit bağlantılıdır. Dolayısıyla her $\varphi_{\mathbb{C}}$, $SL(n, \mathbb{C})$'nin bir $\Phi$ temsiline integrallenir ve $\varphi_{\mathbb{C}}$ karmaşık doğrusal olduğundan bu temsil holomorftur. $\Phi$'nin $SU(n)$'ye kısıtlamasının diferansiyeli $\varphi$'dir. Demek ki dört küme birebir eşlenir.

*Değişmez alt uzaylar.* $W \subseteq V$ bir alt uzay olsun. Bağlantılı bir grup $W$'yi koruyorsa, $t \mapsto F(\exp tX)w$'nin türevi gereğince cebiri de korur. Cebir $W$'yi koruyorsa üsteller de korur ve bunlar grubu üretir. Ayrıca $W$ bir karmaşık alt uzay olduğundan $\varphi$, $W$'yi ancak ve ancak $\varphi_{\mathbb{C}}$ koruyorsa korur. $\mathfrak{sl}(n, \mathbb{C})$ cebiri yarı basittir (@ex:kill-semisimple), dolayısıyla @thm:ssla-weyl gereğince temsilleri indirgenemez temsillerin toplamıdır. Bu adımın ilk parçası gereğince aynısı diğer üç tür için de geçerlidir.
:::

Weyl öteki yönde ilerledi. Kompakt bir grup için, grup üzerinde bir ortalamayla değişmez bir iç çarpım elde edilir ve bu, değişmez alt uzayların tümleyenlerini verir. Önerme bunları $\mathfrak{sl}(n, \mathbb{C})$'ye taşır. “Üniter hile” adı bu adım için kullanılır.

::: example ex:lcor-su2-reps ($SU(2)$ ve $SO(3)$'ün temsilleri)
$V_m$, iki $z_1, z_2$ değişkenli, derecesi $m$ olan homojen polinomların, boyutu $m + 1$ olan uzayı olsun. $SL(2, \mathbb{C})$ grubu $(gf)(z) = f(g^{-1}z)$ ile etki eder ve bu etki holomorftur. @prop:lcor-unitary-trick gereğince $V_m$ uzayı, ancak ve ancak $\mathfrak{sl}(2, \mathbb{C})$ altında indirgenemez ise $SU(2)$ altında indirgenemezdir.

Öyledir. $\operatorname{diag}(a, a^{-1})$ köşegen matrisleri $z_1^jz_2^{m - j}$ üzerinde $a^{m - 2j}$ ile etki eder ve bu sayılar iyi bir $a$ için birbirinden farklıdır. Demek ki sıfırdan farklı bir $W$ değişmez alt uzayı bir tek terimli içerir. Cebirin $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ elemanı $-z_2\partial/\partial z_1$ ile, devriği ise $-z_1\partial/\partial z_2$ ile etki eder. Bunlar bir tek terimliden diğerlerinin hepsine götürür. Demek ki $W = V_m$'dir. @thm:sltw-classification gereğince bunlar $\mathfrak{sl}(2, \mathbb{C})$'nin, dolayısıyla $SU(2)$'nin bütün indirgenemez temsilleridir.

$-1 \in SU(2)$ elemanı $V_m$ üzerinde $(-1)^m$ ile etki eder. @cor:lcor-descend gereğince $V_m$ temsili ancak ve ancak $m$ çift sayı ise $SO(3)$'ten gelir. Demek ki $SO(3)$'ün indirgenemez karmaşık temsillerinin boyutları, her biri için bir tane olmak üzere, $1, 3, 5, \dots$'tir.
:::

::: pitfall pit:lcor-holomorphic (Yalnızca holomorf olanlar)
Holomorf olmalarını istemezsek $SL(2, \mathbb{C})$ grubunun daha çok temsili vardır. $g \mapsto \bar g$ dönüşümü $\mathbb{C}^2$ üzerinde bunlardan biridir. $SU(2)$ üzerinde $g \mapsto g$'ye izomorftur, ama $SL(2, \mathbb{C})$ üzerinde değildir, çünkü $\overline{\operatorname{tr} g}$ ve $\operatorname{tr} g$ izleri farklı fonksiyonlardır.
:::

::: check chk:lcor-unitary-trick
1. İspatın hangi adımları $SU(n)$ ve $SL(n, \mathbb{C})$'nin basit bağlantılı olmasını gerektirir?
2. $SU(n)$ ve $SL(n, \mathbb{C})$'nin yerine $U(1)$ ve $\mathbb{C}^\times$ alınırsa önerme bu iki grup için doğru mudur?
3. Hangi $V_m$'ler $SO(3)$'ün, boyutu $6$'dan küçük temsilleridir?
:::
