---
title: Kutup doğruları ile Pascal ve Brianchon teoremleri
source: content/G2-classical-geometry/09-projective-maps/06-pmap-pascal.md
source_hash: "5f528089"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir konik, noktalardan doğrulara giden bir dönüşüm verir. Bu dönüşümle bir koniğin teğet doğruları dual düzlemde bir konik olur ve bir koniğin noktaları hakkındaki her teorem, teğet doğruları hakkında bir teorem verir. Bu kısımda $F$, $1 + 1 \ne 0$ olan bir cisimdir ve $C = C_S$ bir projektif koniktir.

::: definition def:pmap-polar (Kutup doğrusu)
$P = [p]$ noktasının $C_S$'ye göre **kutup doğrusu** (polar), koordinatları $[Sp]$ olan doğrudur. Bu doğru, $p^{\mathsf T} S x = 0$ olan $[x]$ noktalarının kümesidir.
:::

::: lean def:pmap-polar
:::

$S$ tersinir olduğu için her doğru tek bir noktanın kutup doğrusudur: $[l]$ doğrusu, $[S^{-1} l]$ noktasının kutup doğrusudur.

::: proposition prop:pmap-polar-symmetry (Kutup doğruları ve teğet doğrular) {lean="none: this library has not stated it yet"}
1. $Q$ noktası, ancak ve ancak $P$ noktası $Q$'nun kutup doğrusu üzerinde ise $P$'nin kutup doğrusu üzerindedir.
2. $P$ noktası $C$ üzerindeyse, kutup doğrusu $C$ ile yalnızca $P$'de kesişir ve $P$'den geçen başka her doğru $C$'yi ikinci bir noktada keser. Yani $P$'nin kutup doğrusu, $P$ noktasındaki teğet doğrudur.
3. $P$ noktası $C$ üzerinde değilse ve kutup doğrusu $C$ ile $T_1$ ve $T_2$ noktalarında kesişiyorsa, $PT_1$ ve $PT_2$ doğruları sırasıyla $T_1$ ve $T_2$ noktalarındaki teğet doğrulardır.
:::

::: proof
Madde 1, $S$ simetrik olduğu için doğrudur: $p^{\mathsf T} S q = q^{\mathsf T} S p$.

Madde 2 için $Q = [q] \ne P$ olsun. $PQ$ doğrusunun $P$ dışındaki noktaları $[\lambda p + q]$ biçimindedir ve
$$(\lambda p + q)^{\mathsf T} S (\lambda p + q) = 2\lambda\, p^{\mathsf T} S q + q^{\mathsf T} S q,$$
olur, çünkü $p^{\mathsf T} S p = 0$'dır. $p^{\mathsf T} S q \ne 0$ ise $\lambda$'nın bir değeri $C$'nin ikinci bir noktasını verir. $p^{\mathsf T} S q = 0$ ise $PQ$ doğrusu $P$'nin kutup doğrusudur. O zaman $q^{\mathsf T} S q \ne 0$ olur. Aksi hâlde form, $p$ ve $q$'nun gerdiği $U$ düzleminde sıfır olurdu; bu durumda $U$, boyutu $1$ olan kendi ortogonal uzayı $U^{\perp}$ içinde kalırdı. Yani kutup doğrusu $C$ ile yalnızca $P$'de kesişir.

Madde 3 için: $T_1$ noktası $P$'nin kutup doğrusu üzerindedir, dolayısıyla madde 1 gereğince $P$ noktası $T_1$'in kutup doğrusu üzerindedir. Madde 2 gereğince bu doğru $T_1$ noktasındaki teğet doğrudur. Aynısı $T_2$ için de geçerlidir.
:::

$S = \operatorname{diag}(1, 1, -1)$ olan birim çember için $(p_1, p_2)$ noktasının kutup doğrusu $p_1 x + p_2 y = 1$ doğrusudur. Çemberin dışındaki bir nokta için bu doğru, @fig:pmap-polar içindeki $T_1T_2$ doğrusudur. Çember üzerindeki bir nokta için, madde 2'nin söylediği gibi, teğet doğrudur. Merkez için sonsuzdaki doğrudur.

::: figure fig:pmap-polar {fig=g2-pmap-polar width=0.55}
Bir çemberin dışındaki $P$ noktasının kutup doğrusu. $P$'den çizilen iki teğet doğru çembere $T_1$ ve $T_2$'de değer ve $P$'nin kutup doğrusu $T_1T_2$ doğrusudur.
:::

Bir koniğin altı farklı $A, B, C, D, E, F$ noktası, bu sırayla alındığında, @fig:pmap-pascal içindeki gibi, kenarları $AB$, $BC$, $CD$, $DE$, $EF$ ve $FA$ olan bir altıgen oluşturur. $AB$ ve $DE$ kenarları karşılıklıdır; $BC$ ile $EF$ ve $CD$ ile $FA$ da öyledir. Karşılıklı iki kenar farklı doğrulardır, çünkü bir doğru bir koniği en çok iki noktada keser.

::: theorem thm:pmap-pascal (Pascal teoremi) {lean="none: the proof is long and is left to a later pass"}
$A, B, C, D, E, F$, bir projektif koniğin altı farklı noktası olsun. O zaman $X = AB \cap DE$, $Y = BC \cap EF$ ve $Z = CD \cap FA$ noktaları bir doğru üzerindedir.
:::

::: proof
@thm:pmap-conic-normal-form gereğince $xz = y^2$ koniğini ve @prop:pmap-conic-parametrization içindeki $s \in F$ için $p(s) = [1 : s : s^2]$ ve $p(\infty) = [0 : 0 : 1]$ noktalarını alabiliriz. Tersinir bir $2 \times 2$ matris $[s:t]$ üzerine, dolayısıyla $[s^2 : st : t^2]$ üzerine $F^3$'ün bir doğrusal dönüşümüyle etki eder. Bu dönüşüm tersinirdir ve koniği kendisine götürür. @thm:pmap-three-points gereğince bu dönüşüm koniğin herhangi üç noktasını herhangi başka üç noktasına götürebilir. Böylece $A = p(\infty)$, $B = p(0)$ ve $C = p(1)$ alabiliriz; ayrıca $D = p(d)$, $E = p(e)$, $F = p(f)$ olsun.

Sonlu $s \ne t$ için $p(s)$ ve $p(t)$'den geçen doğru $[st : -(s + t) : 1]$, $p(s)$ ve $p(\infty)$'dan geçen doğru ise $[s : -1 : 0]$ olur. İkisini de yerine koyarak kontrol edebilirsiniz. Karşılıklı kenarların kesişim noktaları şunlardır:
$$X = [1 : 0 : -de], \quad Y = [e + f - 1 : ef : ef], \quad Z = [1 : f : f + df - d].$$
Bu satırlardan oluşan matrisin determinantını ilk satıra göre açın:
$$1 \cdot \big(ef(f + df - d) - ef \cdot f\big) - de\big((e + f - 1)f - ef\big) = def(f - 1) - def(f - 1) = 0.$$
Yani $X$, $Y$ ve $Z$ bir doğru üzerindedir.
:::

::: figure fig:pmap-pascal {fig=g2-pmap-pascal width=0.85}
Bir elips üzerindeki altı nokta için Pascal teoremi. $ABCDEF$ altıgeni kendini keser. Üç karşılıklı kenar çifti $X$, $Y$ ve $Z$'de kesişir ve bu noktalar bir doğru üzerindedir.
:::

@thm:pmap-pascal teoremine **Pascal teoremi** (Pascal's theorem) deriz; $X$, $Y$, $Z$'den geçen doğru da altıgenin Pascal doğrusudur. Pascal bu teoremi on altı yaşında bir çember için buldu ve çemberden izdüşümle bütün koniklere geçti [@pascal1640]. Konik, $A$, $C$, $E$ bir doğru üzerinde ve $B$, $D$, $F$ öteki doğru üzerinde olacak şekilde bir doğru çiftiyle değiştirilirse, aynı ifade Pappus teoremi olur. Bu teoremi @thm:rpp-pappus olarak ispatlamıştık. $\mathbb{R}$ üzerinde onu Pascal teoreminden bir limitle yeniden elde etmeyi @exr:pmap-pappus alıştırmasında göreceksiniz.

Bir $[l]$ doğrusu, $C_S$ üzerindeki bir $[p]$ noktası için $l = Sp$ ise $C_S$'ye teğettir. $p = S^{-1}l$ olduğundan bu, $l^{\mathsf T} S^{-1} l = 0$ demektir. Yani $C_S$'nin teğet doğruları, dual düzlemin $C_{S^{-1}}$ koniğini oluşturur. Pascal teoreminin duali artık kendi başına bir teoremdir; @fig:pmap-brianchon içindeki resim onu gösterir.

::: theorem thm:pmap-brianchon (Brianchon teoremi) {lean="none: the proof needs the theorem of Pascal and duality for conics, which this library has not stated yet"}
$a_1, \dots, a_6$, bir projektif koniğin altı farklı teğet doğrusu olsun ve $a_7 = a_1$ olmak üzere $V_i = a_i \cap a_{i+1}$ alınsın. O zaman $V_1V_4$, $V_2V_5$ ve $V_3V_6$ doğruları aynı noktadan geçer.
:::

::: proof
$a_1, \dots, a_6$ doğruları, dual düzlemin $C_{S^{-1}}$ koniğinin altı noktasıdır. Orada $a_1 a_2 \cdots a_6$ altıgenine @thm:pmap-pascal teoremini uygulayın. Bu altıgenin kenarları $V_i$ noktalarıdır. Karşılıklı kenarların kesişimleri $V_1V_4$, $V_2V_5$ ve $V_3V_6$ doğrularıdır ve bunlar dual düzlemin aynı doğrusu üzerindedir. Yani aynı noktadan geçerler.
:::

::: figure fig:pmap-brianchon {fig=g2-pmap-brianchon width=0.6}
Brianchon teoremi. Bir elipsin altı teğet doğrusu, köşeleri $V_1, \dots, V_6$ olan bir altıgen oluşturur. Üç köşegen $V_1V_4$, $V_2V_5$ ve $V_3V_6$ aynı noktada kesişir.
:::

Brianchon teoremini 1806'da Pascal'ın şeklinin kutupsal dönüşümünü alarak buldu [@brianchon1806]. Bu, Pascal'dan 150 yıldan fazla sonraydı ve dualitenin ilk kullanımlarından biriydi.

::: check chk:pmap-pascal
1. $(0, 3)$ noktasının birim çembere göre kutup doğrusunu bulun.
2. $xz = y^2$ koniği için, hangi $P$ noktalarında $P$'nin kutup doğrusu $z = 1$ haritasının sonsuzdaki doğrusudur?
3. $\mathbb{F}_5$ üzerinde bir koniğin, altı noktanın sıralı listesi olarak, farklı noktalardan oluşan kaç altıgeni vardır?
:::
