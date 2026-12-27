---
title: "Étalé uzayı"
source: content/F6-category-theory/12-sheaves/05-shv-etale.md
source_hash: "ecc877e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir ön demetin saplarını $X$ üzerinde tek bir uzaya yapıştırır. Bu uzayın sürekli kesitleri bir demet oluşturur ve her demet bu yolla, her noktasının yakınında tabana benzeyen bir uzaydan elde edilir.

## Nokta olarak filizler

::: definition def:shv-etale (Étalé uzayı)
$F$, $X$ üzerinde bir ön demet olsun. $x \in X$ üzerinden $F_x$ saplarının ayrık birleşimi olan ve $F_x$'i $x$'e gönderen $\pi \colon \operatorname{Et}(F) \to X$ dönüşümüyle birlikte alınan $\operatorname{Et}(F)$ kümesine, $F$'nin **étalé uzayı** (étalé space) denir. Topolojisinin tabanı, $U$ açık kümeleri ve $s \in F(U)$ kesitleri için $\{ [s]_x : x \in U \}$ kümelerinden oluşur.
:::

::: lean def:shv-etale
:::

Bu kümeler bir taban oluşturur. Bir $g$ filizi $s \in F(U)$'nun ve $t \in F(V)$'nin kümelerinde ise $g = [s]_x = [t]_x$ olur, bu yüzden $s$ ve $t$, $x$'i içeren bir $W$ açık kümesi üzerinde uyuşur. $s|_W$'nin kümesi $g$'yi içerir ve ikisinin de içindedir. Her $s \in F(U)$ kesiti, $\pi \circ \hat{s} = 1_U$ olan $\hat{s} \colon U \to \operatorname{Et}(F)$, $x \mapsto [s]_x$ dönüşümünü verir. Bu dönüşüm süreklidir, çünkü $t \in F(V)$'nin kümesinin ters görüntüsü $s$ ile $t$'nin filizlerinin aynı olduğu noktaların kümesidir ve bu küme @eq:shv-germ gereğince açıktır.

$\pi$ dönüşümü süreklidir ve bir *yerel homeomorfizmadır*: her filizin, bir $s \in F(U)$'nun kümesi olan ve $\pi$'nin $U$ açık kümesine birebir örten olarak götürdüğü bir açık komşuluğu vardır. $\pi$ temel açık kümeleri de açık kümelere götürdüğünden, bu birebir örten fonksiyon, tersi $\hat{s}$ olan bir [[homeomorphism|homeomorfizmadır]].

## Demetler ve yerel homeomorfizmalar

Bir $p \colon E \to X$ yerel homeomorfizması için $\Gamma(-, p)$ kesitleri @prop:shv-continuous gereğince bir demet oluşturur. Étalé uzayı öbür yönde gider ve iki inşa, demetler üzerinde birbirinin tersidir.

::: theorem thm:shv-etale-equivalence (Demetler yerel homeomorfizmalardır) {lean="none: Mathlib has the étalé space as a type but no topology on it, no proof that the projection is a local homeomorphism and no equivalence between sheaves and local homeomorphisms"}
$X$ bir uzay olsun.

1. $X$ üzerindeki bir $F$ ön demeti için $s \mapsto \hat{s}$ fonksiyonları bir $F \to \Gamma(-, \pi)$ morfizması oluşturur ve bu, ancak ve ancak $F$ bir demet ise bir izomorfizmadır.
2. Bir $p \colon E \to X$ yerel homeomorfizması için, $e \in E$ noktasını $e$'den geçen bir yerel kesitin $p(e)$'deki filizine gönderen dönüşüm, $X$ üzerinde bir $E \to \operatorname{Et}(\Gamma(-, p))$ homeomorfizmasıdır.

Bu yüzden $\mathsf{Sh}(X)$, morfizmaları $X$ üzerindeki sürekli dönüşümler olan, $E \to X$ yerel homeomorfizmalarının kategorisine denktir.
:::

::: proof
Madde 1 için, $\widehat{s|_V} = \hat{s}|_V$ olduğundan bu fonksiyonlar bir demete giden bir morfizma oluşturur. Bu bir izomorfizma ise $F$ bir demettir. $F$ bir demet olsun. Filizleri aynı olan kesitler @prop:shv-germs-equal gereğince eşittir, bu yüzden $s \mapsto \hat{s}$ birebirdir. $\sigma \colon U \to \operatorname{Et}(F)$ sürekli bir kesit ve $x \in U$ olsun. O zaman bir $s \in F(V)$ için $\sigma(x) = [s]_x$ olur ve $W_x = \sigma^{-1}(\text{şunun kümesi: } s) \cap V$, $x$'i içeren ve üzerinde $\sigma = \hat{s}$ olan bir açık kümedir. Bu yerel kesitler @prop:shv-germs-equal gereğince kesişimlerde uyuşur, bu yüzden $\hat{t} = \sigma$ olan bir $t \in F(U)$ kesitine yapışırlar.

Madde 2 için, her $e \in E$ noktasının, $p$'nin bir $U$ açık kümesine homeomorf olarak götürdüğü bir $V$ açık komşuluğu vardır ve $(p|_V)^{-1}$, $e$'den geçen bir kesittir. $e$'den geçen iki kesit, buluştukları noktaların açık kümesi üzerinde uyuşur, bu yüzden filiz seçime bağlı değildir. $U$ üzerinde $s(x) = e$ olan bir $s$ kesiti, $x$'i içeren küçük bir açık kümeyi $V$'nin içine götürür ve orada $(p|_V)^{-1}$'e eşittir. Bu yüzden her filiz $E$'nin tek bir noktasından gelir. Temel açık kümeler, $E$ içinde açık olan $s(U)$ kümelerine karşılık gelir. İki inşa da funktörsüldür ve madde 1 ile madde 2, denkliğin doğal izomorfizmalarını verir.
:::

Teoremin özü şudur: bir demet, $X$ üzerinde, $X$ ile aynı yerel biçimde olan bir $\operatorname{Et}(F)$ uzayıdır. $U$ üzerindeki kesitleri, $\pi$'nin $U$ üzerindeki sürekli kesitleridir.

## Sabit ve yerel sabit demetler

Bir $A$ kümesi için $P_A$ sabit ön demetinin saplarının hepsi $A$'dır ve $a \in P_A(U)$'nun her $x \in U$'daki filizi $a$'dır. Bu yüzden $\operatorname{Et}(P_A) = X \times A$ olur ve temel açık kümeleri $U \times \{a\}$'dır; bu, $A$ üzerindeki ayrık topoloji için çarpım topolojisidir.

::: definition def:shv-constant (Sabit ve yerel sabit demetler)
$A$ bir küme olsun. $U$ üzerindeki kesitleri yerel sabit $U \to A$ fonksiyonları, yani $A$ üzerindeki ayrık topoloji için sürekli dönüşümler olan $X$ üzerindeki $\underline{A}$ demetine **sabit demet** (constant sheaf) denir. Bir $F$ demetine, her noktanın, $F$'nin $U$'nun açık alt kümelerine kısıtlaması bir sabit demete izomorf olacak biçimde bir $U$ açık komşuluğu varsa **yerel sabit demet** (locally constant sheaf) denir.
:::

::: lean def:shv-constant
:::

$A$ ayrık olduğunda $\underline{A} = C(-, A)$ olur, bu yüzden @prop:shv-continuous gereğince bir demettir. $U$'nun [[top-component|bileşenleri]] $U_1, \dots, U_n$ ise ve her biri açıksa, yerel sabit bir fonksiyon her bileşen üzerinde bir değer seçmektir ve $\underline{A}(U) \cong A^n$ olur. @fig:shv-etale içindeki resim, $\mathbb{R}$ üzerinde $\underline{\{0, 1\}}$'in étalé uzayını çizer.

::: figure fig:shv-etale {fig=f6-shv-etale width=0.95}
$\mathbb{R}$ üzerinde, değeri $\{0, 1\}$ olan sabit demetin étalé uzayı. Solda: étalé uzayı, $\mathbb{R}$'nin iki kopyası, yani $0$ ve $1$ yüksekliklerindeki yapraklar ile $\mathbb{R}$'ye izdüşümdür. $U = (0, 1) \cup (2, 3)$ üzerindeki bir kesit, iki aralığın her biri üzerinde bir yaprak seçer. Bu yüzden $2^2 = 4$ kesit vardır ve resim bunlardan birini çizer. Sağda: bağlantılı $U = (0, 3)$ kümesi üzerinde bir kesit bir yapraktan ötekine sıçrayamaz, çünkü sıçrama sürekli değildir. Bu yüzden $2$ kesit, yani iki yaprak vardır.
:::

::: example ex:shv-etale (Üç étalé uzayı)
1. *Bir örtü dönüşümü.* $p \colon \mathbb{R} \to S^1$, $p(t) = (\cos 2 \pi t, \sin 2 \pi t)$ için her $A \ne S^1$ açık yayının ters görüntüsü, her biri $A$'ya homeomorf olarak giden açık aralıkların bir ayrık birleşimidir. Bu yüzden $p$ bir yerel homeomorfizmadır ve @thm:shv-etale-equivalence gereğince étalé uzayı yine $\mathbb{R}$'dir. Kesitlerinin $F$ demetinde, @fig:shv-covering içindeki resmin gösterdiği gibi, her $A \ne S^1$ açık yayı için $F(A) \cong \mathbb{Z}$ ve $F(S^1) = \varnothing$ olur. Bu yüzden $F$ yerel sabittir ve sabit değildir, çünkü $\underline{\mathbb{Z}}(S^1) = \mathbb{Z}$'dir.
2. *Sürekli fonksiyonlar.* $\mathbb{R}$ üzerindeki $C$ demetinin étalé uzayı [[hausdorff-space|Hausdorff]] değildir. $0$ ile $\max(0, x)$'in $0$'daki filizleri farklıdır, ama bunları içeren her temel açık küme çifti, $0$ yakınındaki $x < 0$ noktaları üzerinde kesişir.
3. *Span uzayı.* Span uzayı üzerinde, değeri $\{0, 1\}$ olan $P$ sabit ön demeti için $\operatorname{Et}(P)$'nin, her noktanın üzerinde iki tane olmak üzere $6$ noktası vardır. $\{a, b\}$ üzerindeki sürekli kesitleri, @fig:shv-equalizer içindeki gibi $4$ çifttir.
:::

::: figure fig:shv-covering {fig=f6-shv-covering width=0.95}
$p \colon \mathbb{R} \to S^1$, $t \mapsto (\cos 2 \pi t, \sin 2 \pi t)$ helisinin kesitlerinin demeti. Solda: çemberin üzerindeki helis ve çemberin bir $A$ yayı ile $A$'nın yükseltmelerinden üçü. Sağda: $(1, 0)$ noktasında kesilip açılmış çember, $[0, 2 \pi)$ içindeki $\theta$ açıları olarak. $(1, 0)$ noktasını içermeyen bir yay üzerinde kesitler, $n \in \mathbb{Z}$ için $s_n(\theta) = \theta / (2 \pi) + n$ fonksiyonlarıdır. Bu yüzden her $A \ne S^1$ açık yayı için $F(A) \cong \mathbb{Z}$'dir. Bir kesiti çemberin çevresinde bir kez izlemek $n$'ye $1$ ekler, bu yüzden $F(S^1) = \varnothing$'dir.
:::

::: check chk:shv-etale
1. $\underline{\{0, 1\}}$'in $(0, 1) \cup (1, 2) \cup (3, 4)$ üzerinde kaç kesiti vardır?
2. $\mathbb{R} \to \mathbb{R}$, $t \mapsto t^2$ dönüşümü bir yerel homeomorfizma mıdır? $\mathbb{R} \setminus \{0\} \to \mathbb{R}$, $t \mapsto t^2$ öyle midir?
3. $\pi \colon \operatorname{Et}(F) \to X$ neden her $F$ ön demeti için açıktır?
:::
