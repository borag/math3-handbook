---
title: "Artin ve Brauer teoremleri"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/06-indr-artin-brauer.md
source_hash: "cd1d17f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Devirli alt gruplar en kolay alt gruplardır, çünkü karakterleri bilinir. $G$'nin her karakteri, devirli alt gruplardan indüklenmiş karakterlerle yazılabilir mi? $G = V_4$ alın. Devirli alt grupları $1$ ve mertebesi $2$ olan üç $\langle a \rangle$ alt grubudur; bunlardan indüklenmiş her karakterin derecesi çift sayıdır. Demek ki aşikâr karakter bunların tam sayı katsayılı bir bileşimi değildir. Rasyonel katsayılarla ise öyledir:
$$ 1 = \tfrac{1}{2}\Bigl(\sum_{a \ne 1}\operatorname{Ind}_{\langle a \rangle}^{V_4}1 - \operatorname{Ind}_1^{V_4}1\Bigr), $$
çünkü toplam $1$'de $6$, başka yerde $2$'dir; $\operatorname{Ind}_1 1$ ise $1$'de $4$, başka yerde $0$'dır.

## Artin teoremi

::: theorem thm:indr-artin (Artin indüksiyon teoremi) {lean="none: Artin's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
$\chi$, $G$'nin bir karakteri olsun. O zaman $|G|\chi$, $\operatorname{Ind}_A^G\lambda$ karakterlerinin tam sayı katsayılı bir bileşimidir; burada $A$, $G$'nin devirli bir alt grubu, $\lambda$ da $A$'nın doğrusal bir karakteridir. Demek ki $\chi$, böyle karakterlerin rasyonel katsayılı bir bileşimidir.
:::

Bu sonuca **Artin indüksiyon teoremi** (Artin's induction theorem) deriz. İspat önce aşikâr karakteri kurar, sonra $\chi$ ile çarpar.

::: proof
Devirli bir $A$ grubu için, $x$ elemanı $A$'yı üretiyorsa $\theta_A(x) = |A|$, değilse $\theta_A(x) = 0$ olsun. $B \le A$ ve $x \in A$ için, $A$ değişmeli olduğundan sınıf formülü, $x \in B$ ise $\operatorname{Ind}_B^A\theta_B(x) = [A : B]\theta_B(x)$, değilse $0$ verir. Bu, ancak ve ancak $x$ elemanı $B$'yi üretiyorsa $|A|$'dır. Her $x$, $A$'nın tam olarak bir alt grubunu üretir, dolayısıyla
$$ |A| \cdot 1_A = \sum_{B \le A}\operatorname{Ind}_B^A\theta_B. $$
$|A|$ üzerinden tümevarımla $\theta_A \in R(A)$ olduğunu gösterelim. $A = 1$ için $\theta_A = 1$'dir. Genel olarak $\theta_A = |A| \cdot 1_A - \sum_{B < A}\operatorname{Ind}_B^A\theta_B$'dir ve $\operatorname{Ind}$ karakterleri karakterlere gönderdiğinden her terim $R(A)$'dadır.

Şimdi $g \in G$ olsun. Tanım gereğince $\operatorname{Ind}_A^G\theta_A(g)$, $x^{-1}gx$ elemanı $A$'yı üretecek biçimdeki $x \in G$ elemanlarının sayısıdır. Her $x$ için $x^{-1}gx$ elemanı tam olarak bir devirli alt grup üretir. Demek ki, toplam $G$'nin devirli alt grupları üzerinden olmak üzere,
$$ |G| \cdot 1_G = \sum_{A}\operatorname{Ind}_A^G\theta_A, $$
$\chi$ ile çarpın ve @prop:indr-push-pull önermesini kullanın:
$$ |G|\chi = \sum_A \operatorname{Ind}_A^G(\theta_A \cdot \operatorname{Res}\chi). $$
Karakterlerin çarpımı bir karakter olduğundan her $\theta_A \cdot \operatorname{Res}\chi$, $R(A)$'dadır. @thm:rgal-abelian-degree-one gereğince $R(A)$'nın her elemanı $A$'nın doğrusal karakterlerinin tam sayı katsayılı bir bileşimidir. $\operatorname{Ind}$ doğrusal olduğundan iddia çıkar.
:::

@fig:indr-artin ispatı $S_3$ üzerindeki $\operatorname{sgn}$ için izler. Mertebesi $2$ olan alt gruplarda $\theta_{C_2} \cdot \operatorname{Res}\operatorname{sgn} = 0, -2$, yani $\varepsilon - 1$'dir. $C_3$'te $\theta_{C_3} = 0, 3, 3$, yani $2 - \lambda - \bar\lambda$'dır ve orada $\operatorname{sgn} = 1$'dir. Beş indüklenmiş karakterin toplamı $6\operatorname{sgn}$'dir.

::: figure fig:indr-artin {fig=a8-indr-artin width=0.95}
$S_3$'ün $\chi = \operatorname{sgn}$ karakteri için Artin teoreminin ispatı, $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıfları üzerinde. Her sütun grafiği bir $\operatorname{Ind}_A(\theta_A \cdot \operatorname{Res}\operatorname{sgn})$ terimidir: $A = 1$'den $6, 0, 0$, mertebesi $2$ olan alt gruplardan üç kez $0, -2, 0$ ve $C_3$'ten $0, 0, 6$. Toplamları $6, -6, 6 = 6\operatorname{sgn}$'dir.
:::

## Brauer teoremi

$V_4$'ün gösterdiği gibi, Artin teoremindeki paydalardan devirli alt gruplarla kaçınılamaz. Brauer, biraz daha geniş bir alt gruplar ailesinin tam sayı katsayılar verdiğini gösterdi. Bir $p$ asalı için $P$ bir $p$-grubu ve $C$, mertebesi $p$ ile aralarında asal olan devirli bir grup olmak üzere $E = C \times P$ ise $E$ grubuna elemanter grup denir.

::: theorem thm:indr-brauer (Brauer indüksiyon teoremi) {lean="none: Brauer's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
$G$'nin her karakteri, $\operatorname{Ind}_E^G\lambda$ karakterlerinin tam sayı katsayılı bir bileşimidir; burada $E$, $G$'nin elemanter bir alt grubu, $\lambda$ da $E$'nin doğrusal bir karakteridir.
:::

Bu sonuca **Brauer indüksiyon teoremi** (Brauer's induction theorem) deriz ve onu burada ispatlamayız. Bir ispatı [@serre1977, Bölüm 10] içindedir. @exr:indr-brauer-reduction ilk adımı atar: teoremi aşikâr karaktere ve her seferinde bir asala indirger.

Katsayılar negatif olabilir; bu yüzden teorem $\chi$'yi bir toplam olarak değil, bir sanal karakter olarak yazar. $V_4$ için grubun kendisi elemanterdir ve $1 = \operatorname{Ind}_{V_4}^{V_4}1$ olur. $S_3$ için $C_2$ ve $C_3$ alt grupları elemanterdir ve
$$ \operatorname{sgn} = \operatorname{Ind}_{C_2}^{S_3}\varepsilon - \operatorname{Ind}_{C_3}^{S_3}\lambda = (3, -1, 0) - (2, 0, -1). $$

$m$, $G$'nin üssü olsun. Alt grupların doğrusal karakterleri değerlerini $\mathbb{Q}(\zeta_m)$'de alır. Brauer teoreminden, $G$'nin her temsilinin, bütün matris elemanları $\mathbb{Q}(\zeta_m)$'de olan bir temsile denk olduğu çıkar [@serre1977, Kısım 12.3].

::: check chk:indr-artin-brauer
1. $S_3$'ün elemanter olmadığını gösterin.
2. $C_4 = \langle g \rangle$ ve $\lambda_2(g) = -1$ olsun. $\theta_{C_4} = 2 \cdot 1 - 2\lambda_2$ olduğunu gösterin.
3. Artin teoreminin ispatında $\theta_B \in R(B)$ iken $\operatorname{Ind}_B^A\theta_B$ neden $R(A)$'dadır?
:::
