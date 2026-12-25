---
title: "Örgüleyen dönüşümler"
source: content/A8-representations-of-finite-groups/01-representations-modules/03-rgal-intertwiners.md
source_hash: "9f60d392"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki temsili karşılaştırmak için grubun etkisine saygı gösteren doğrusal dönüşümler gerekir.

::: definition def:rgal-intertwining (Örgüleyen dönüşüm)
$(V, \rho)$ ve $(W, \sigma)$, $G$'nin $k$ üzerinde temsilleri olsun. Bütün $g \in G$ için $f\rho(g) = \sigma(g)f$ olan bir $f: V \to W$ doğrusal dönüşümüne **örgüleyen dönüşüm** (intertwining map) denir. Bunlar $\operatorname{Hom}(V, W)$'nin bir $\operatorname{Hom}_G(V, W)$ alt uzayını oluşturur. Birebir örten bir örgüleyen dönüşüm varsa $V$ ile $W$'ye **denk temsiller** (equivalent representations) denir ve $V \cong W$ yazarız.
:::

::: lean def:rgal-intertwining
:::

Tabanlar cinsinden, derecesi $n$ olan $\rho$ ve $\sigma$ matris temsilleri, $\sigma(g) = P\rho(g)P^{-1}$ eşitliğini bütün $g$ için sağlayan, $g$'ye bağlı olmayan bir tersinir $P$ matrisi varsa denktir. Demek ki üçgenin @sec:rgal-opening kısmındaki iki matris biçimi denktir. Derecesi $1$ olan iki temsil yalnızca eşitlerse denktir, çünkü $1 \times 1$ matrisler birbiriyle değişmelidir. Örneğin $\omega = e^{2\pi i/3}$ olmak üzere $C_3$'ün $g \mapsto \omega$ ve $g \mapsto \omega^2$ temsilleri denk değildir.

::: definition def:rgal-subrepresentation (Alt temsil)
Bütün $g \in G$ için $\rho(g)U \subseteq U$ olan bir $U$ alt uzayına $(V, \rho)$'nun bir **alt temsil**i (subrepresentation) denir.
:::

::: lean def:rgal-subrepresentation
:::

$\rho(g)$ dönüşümleri $U$'ya kısıtlanır ve $G$'nin $U$ üzerinde bir temsilini verir. $S_n$'nin permütasyon etkisiyle $k^n$ içinde, $(1, \dots, 1)$'in gerdiği doğru ve @sec:rgal-examples kısmındaki $V_0$ alt uzayı alt temsillerdir.

::: proposition prop:rgal-kernel-image (Çekirdek ve görüntü)
$f: V \to W$ bir örgüleyen dönüşüm olsun. O zaman $\ker f$, $V$'nin bir alt temsilidir ve $\operatorname{im} f$, $W$'nin bir alt temsilidir. $f$ birebir örten ise $f^{-1}$ de bir örgüleyen dönüşümdür.
:::

::: proof
$f(v) = 0$ ise $f(\rho(g)v) = \sigma(g)f(v) = 0$ olur, dolayısıyla $\rho(g)v \in \ker f$. $w = f(v)$ ise $\sigma(g)w = f(\rho(g)v)$, $\operatorname{im} f$ içindedir. $f$ birebir örten ise $f^{-1}\sigma(g) = f^{-1}\sigma(g)ff^{-1} = f^{-1}f\rho(g)f^{-1} = \rho(g)f^{-1}$ olur.
:::

::: lean prop:rgal-kernel-image
:::

## İndirgenemez temsiller

::: definition def:rgal-irreducible (İndirgenemez temsil)
Bir $V$ temsilinde $V \ne 0$ ise ve $V$'nin alt temsilleri yalnızca $0$ ve $V$ ise $V$'ye **indirgenemez temsil** (irreducible representation) denir.
:::

::: lean def:rgal-irreducible
:::

Derecesi $1$ olan her temsil indirgenemezdir. $n \ge 2$ için $k^n$ permütasyon temsili indirgenemez değildir, çünkü $(1, \dots, 1)$'in gerdiği doğruyu içerir. Üçgenin düzlemi, bir argüman gerektiren ilk durumdur.

::: proposition prop:rgal-s3-irreducible (Üçgen indirgenemezdir) {lean="none: the statement is a computation with the representation of S3 on the plane of the triangle, which is left to a later pass"}
$S_3$'ün üçgenin düzlemi üzerindeki temsili, $\mathbb{R}$ üzerinde de $\mathbb{C}$ üzerinde de indirgenemezdir.
:::

::: proof
$0$ ve düzlem dışındaki bir alt temsil, bütün $g$ için $\rho(g)L \subseteq L$ olan bir $L$ doğrusudur; dolayısıyla onu, her $\rho(g)$'nin özvektörü olan bir vektör gerer. $s_1 = \operatorname{diag}(-1, 1)$ matrisinin iki özdeğeri $-1$ ve $1$'dir; dolayısıyla, $\mathbb{R}$ üzerinde de $\mathbb{C}$ üzerinde de, özvektör doğruları yalnızca $e_1$'in ve $e_2$'nin gerdiği doğrulardır. Ama $re_1 = (-\tfrac{1}{2}, \tfrac{\sqrt{3}}{2})$, $e_1$'in bir katı değildir ve $re_2 = (-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$, $e_2$'nin bir katı değildir. Demek ki $S_3$'ün bütün elemanlarının koruduğu bir doğru yoktur.
:::

::: pitfall
İndirgenemezlik cisme bağlıdır. $90^\circ$'lik $r$ dönmesi, $C_4 = \langle r \rangle$ grubunun $\mathbb{R}^2$ üzerinde bir temsilini verir. Bu temsil $\mathbb{R}$ üzerinde indirgenemezdir, çünkü $90^\circ$'lik bir dönmenin gerçek özvektörü yoktur. $\mathbb{C}$ üzerinde ise aynı matrisin, özdeğerleri $i$ ve $-i$ olan $(1, -i)$ ve $(1, i)$ özvektörleri vardır ve $\mathbb{C}^2$ iki doğrunun toplamıdır.
:::

## Sadık temsiller

$\rho: G \to \mathrm{GL}(V)$'nin çekirdeği $G$'nin bir normal alt grubudur; birim dönüşüm olarak etki eden elemanlardan oluşur. $\ker \rho = \{1\}$ olan, dolayısıyla $G$'yi bir matris grubu yapan bir temsile **sadık temsil** (faithful representation) denir. Üçgenin düzlemi sadıktır, düzenli temsil sadıktır; $S_n$'nin işaret temsili ise $n \ge 3$ için sadık değildir. $C_6$'nın $g^j \mapsto \zeta^{mj}$ temsilinin çekirdeği $\{g^j : 6 \mid mj\}$'dir. Bu temsil ancak ve ancak $\zeta^{m}$'nin mertebesi $6$ ise, yani $m = 1$ ve $m = 5$ için sadıktır (@fig:rgal-cyclic).

::: check chk:rgal-intertwiners
1. $f(x) = x_1 + \dots + x_n$'nin, $S_n$'nin $k^n$ permütasyon temsilinden aşikâr temsile bir örgüleyen dönüşüm olduğunu gösterin ve çekirdeğini bulun.
2. $C_6$'nın $g^j \mapsto \zeta^{2j}$ temsilinin çekirdeğini bulun.
3. $D_4$'ün karenin düzlemi üzerindeki temsili $\mathbb{R}$ üzerinde indirgenemez midir?
:::
