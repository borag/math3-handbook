---
title: "Derece ve bir tipin rankı"
source: content/F8-model-theory/10-morley-rank/03-morr-degree.md
source_hash: "1d4b8916"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $\alpha$ olan bir küme, rankı $\alpha$ olan sonsuz sayıda ayrık tanımlanabilir küme içermez. Bu kısım bunların sayısının sınırlı olduğunu gösterir ve bu sınırı, tam bir tipi bir formülle betimlemek için kullanır.

## Derece

::: theorem thm:morr-degree (Morley derecesi)
$X$, $\aleph_0$-doygun bir $\mathfrak{M}$ yapısında tanımlanabilir bir küme ve $\operatorname{MR}(X) = \alpha$ bir ordinal olsun.

1. $X$, rankı $\alpha$ olan tanımlanabilir kümelerin öyle bir ayrık $X = X_1 \cup \dots \cup X_d$ birleşimidir ki hiçbir $X_i$, rankı $\alpha$ olan ayrık iki tanımlanabilir küme içermez.
2. Böyle her ayrışım için $d$, $X$'in rankı $\alpha$ olan ikişer ikişer ayrık tanımlanabilir alt kümelerinin en büyük sayısıdır. Demek ki $d$ sayısı yalnızca $X$'e bağlıdır.
3. $X = X'_1 \cup \dots \cup X'_d$, 1. maddedeki gibi ikinci bir ayrışımsa, sıra değiştirildikten sonra, her $i$ için $X_i \setminus X'_i$ ve $X'_i \setminus X_i$ kümelerinin rankı $\alpha$'dan küçüktür.
:::

::: definition def:morr-degree (Morley derecesi)
@thm:morr-degree teoremindeki $d$ sayısı $X$'in $\operatorname{MD}(X)$ **Morley derecesi**dir (Morley degree). Parametreleri herhangi bir yapıda olan bir $\varphi$ formülü için $\operatorname{MD}(\varphi)$, $\varphi$'nin $\aleph_0$-doygun bir elemanter genişlemede tanımladığı kümenin derecesidir.
:::

::: proof {of=thm:morr-degree}
*Madde 1.* Rankı $\alpha$ olan tanımlanabilir kümelerden bir ağaç kurarız. $X_\emptyset = X$ koyun. Sonlu bir $s$ ikili kelimesi için $X_s$ tanımlanmış olsun. $X_s$, rankı $\alpha$ olan ayrık iki tanımlanabilir küme içeriyorsa $X_{s0}$ bunlardan biri olsun ve $X_{s1} = X_s \setminus X_{s0}$ koyun. @prop:morr-rank-rules önermesinin 1. maddesi gereğince ikisinin de rankı $\alpha$'dır. $X_s$ böyle iki küme içermiyorsa $s$'nin ardılı olmaz.

$X_s$'nin tanımlı olduğu $s$ kelimeleri bir $S$ ağacı oluşturur. $S$'nin sonsuz olduğunu varsayalım. König lemması (@thm:psc-konig) gereğince, $s_i$'nin uzunluğu $i$ olmak üzere, sonsuz bir $s_0, s_1, s_2, \dots$ yolu vardır. $Z_i = X_{s_i} \setminus X_{s_{i+1}}$ kümeleri ayrıktır. Her $Z_i$, $X_{s_i}$'nin öbür ardılıdır, dolayısıyla rankı $\alpha$'dır. O zaman $\operatorname{MR}(X) \geq \alpha + 1$ olur; bu bir çelişkidir. Demek ki $S$ sonludur. $S$'nin yapraklarındaki $X_s$ kümeleri ayrıktır, birleşimleri $X$'tir ve hiçbiri parçalanamaz.

*Madde 2.* $X = X_1 \cup \dots \cup X_d$, madde 1'deki gibi olsun ve $W_1, \dots, W_m \subseteq X$, rankı $\alpha$ olan ayrık tanımlanabilir kümeler olsun. @prop:morr-rank-rules önermesinin 3. maddesi gereğince her $W_j$ için $\operatorname{MR}(W_j \cap X_{i(j)}) = \alpha$ olan bir $i(j)$ indisi vardır. Bir $j \neq l$ için $i(j) = i(l)$ ise $X_{i(j)}$, rankı $\alpha$ olan ayrık iki tanımlanabilir küme içerir; bu dışlanmıştır. Demek ki $j \mapsto i(j)$ birebirdir ve $m \leq d$ olur. $X_1, \dots, X_d$ kümeleri $d$'ye ulaşıldığını gösterir.

*Madde 3.* $W_j = X'_j$ için $j \mapsto i(j)$ dönüşümü $\{1, \dots, d\}$'nin birebir örten bir dönüşümüdür. Sırayı $\operatorname{MR}(X'_i \cap X_i) = \alpha$ olacak biçimde değiştirin. $X_i$ parçalanamadığından $X_i \setminus X'_i$'nin rankı $\alpha$'dan küçüktür. Aynısı $X'_i \setminus X_i$ için de geçerlidir.
:::

Derece doygun modele bağlı değildir. @prop:morr-rank-invariant ispatı bunu da gösterir: “$\varphi(x, a)$, rankı en az $\alpha$ olan $m$ ayrık tanımlanabilir küme içerir” ifadesi $a$'dan, tipi aynı olan bir $b$ sıralısına geçer.

Sonlu bir kümenin derecesi noktalarının sayısıdır. @fig:morr-degree genel durumu gösterir. En çok kullandığımız kurallar şunlardır. $X$ ve $Y$ ayrık olsun ve rankları ordinal olsun.

- $\operatorname{MR}(X) = \operatorname{MR}(Y)$ ise $\operatorname{MD}(X \cup Y) = \operatorname{MD}(X) + \operatorname{MD}(Y)$ olur: iki ayrışımı bir araya getirin.
- $\operatorname{MR}(Y) < \operatorname{MR}(X)$ ise $\operatorname{MD}(X \cup Y) = \operatorname{MD}(X)$ olur: $Y$'yi $X$'in bir parçasına ekleyin.
- Tanımlanabilir, birebir örten bir dönüşüm dereceyi korur, çünkü bütün tanımlanabilir alt kümelerin ranklarını korur.

::: figure fig:morr-degree {fig=f8-morr-degree width=0.72}
Rankı $\alpha$ ve derecesi $3$ olan bir $X$ kümesi. Bir parça ikiye kesildiğinde, $X_2$ içindeki $Y$ eğrisi gibi, iki parçadan birinin rankı daha küçüktür. Resimdeki alanların bir anlamı yoktur.
:::

::: example ex:morr-degrees (Üç derece)

1. *Düzlem ve eğriler.* $\mathbb{C}^2$'nin rankı $2$ olan herhangi iki tanımlanabilir alt kümesi kesişir (@ex:morr-plane), dolayısıyla $\operatorname{MD}(\mathbb{C}^2) = 1$ olur. $x(x - 1) = 0$ eğrisi ayrık iki doğrunun birleşimidir, dolayısıyla derecesi $2$'dir.
2. *Sonsuz sayıda sonsuz sınıf.* @ex:morr-classes örneğinde ayrık iki tanımlanabilir kümenin ikisinin birden rankı $2$ değildir. Demek ki $\operatorname{MR}(M) = 2$ ve $\operatorname{MD}(M) = 1$ olur.
3. *İki sonsuz sınıf.* $E$'nin $M$ üzerinde, ikisi de sonsuz olan tam olarak iki sınıfı olsun. @ex:morr-classes örneğindeki gibi, her sınıfın rankı $1$'dir ve her sınıf iki sonsuz tanımlanabilir kümeye parçalanamaz. Demek ki $\operatorname{MR}(M) = 1$ ve $\operatorname{MD}(M) = 2$ olur.
:::

## Bir tipin rankı

::: definition def:morr-type-rank (Bir tipin rankı)
$\mathfrak{M}$ bir yapı, $A \subseteq M$ ve $p \in S_n(A)$ olsun. $\operatorname{MR}(p)$ *rankı*, $p$ içindeki bir formülün en küçük rankıdır. Bu bir $\alpha$ ordinaliyse $\operatorname{MD}(p)$ *derecesi*, $p$ içindeki, rankı $\alpha$ olan bir formülün en küçük derecesidir. Bir $a$ sıralısı için $\operatorname{MR}(\operatorname{tp}(a/A))$ yerine $\operatorname{MR}(a/A)$ yazarız.
:::

$A \subseteq B$ ise $\operatorname{tp}(a/B)$ daha çok formül içerir, dolayısıyla $\operatorname{MR}(a/B) \leq \operatorname{MR}(a/A)$ olur. Ayrıca $\operatorname{MR}(a/A) = 0$, ancak ve ancak $a$, $A$ üzerinde tanımlanabilen sonlu bir kümenin içindeyse geçerlidir.

::: proposition prop:morr-type-formula (Bir formül tipi belirler)
$\mathfrak{M}$ bir yapı ve $A \subseteq M$ olsun.

1. $p \in S_n(A)$ ve $\operatorname{MR}(p) = \alpha$ bir ordinal olsun; $\varphi \in p$'nin rankı $\alpha$ ve derecesi $\operatorname{MD}(p)$ olsun. O zaman bir $\psi$ $\mathcal{L}(A)$-formülü, ancak ve ancak $\operatorname{MR}(\varphi \wedge \neg \psi) < \alpha$ ise $p$ içindedir. Demek ki $p$, $S_n(A)$ içinde $\varphi$'yi içeren ve rankı en az $\alpha$ olan tek tiptir.
2. Bir çözümü olan, $n$ değişkenli her $\varphi$ $\mathcal{L}(A)$-formülü, $\operatorname{MR}(p) = \operatorname{MR}(\varphi)$ olan bir $p \in S_n(A)$ tipinin içindedir.
3. $\mathfrak{M}$, $\aleph_0$-doygun ve $A = M$ olsun. $\varphi$'nin rankı bir $\alpha$ ordinali ve derecesi $d$ ise, $S_n(M)$ içinde $\varphi$'yi içeren ve rankı $\alpha$ olan tam olarak $d$ tip vardır. $S_n(M)$ içinde rankı bir ordinal olan her tipin derecesi $1$'dir.
:::

::: proof
*Madde 1.* $\psi \in p$ olsun. O zaman $\varphi \wedge \psi \in p$'dir, dolayısıyla rankı $\alpha$ ve derecesi en az $\operatorname{MD}(p) = \operatorname{MD}(\varphi)$'dir. $\varphi \wedge \neg \psi$'nin rankı da $\alpha$ olsaydı $\varphi$'nin derecesi en az $\operatorname{MD}(p) + 1$ olurdu. Demek ki $\operatorname{MR}(\varphi \wedge \neg \psi) < \alpha$ olur. Şimdi $\psi \notin p$ olsun. O zaman $\varphi \wedge \neg \psi \in p$'dir, dolayısıyla rankı en az $\alpha$'dır. Bu, denkliği ispatlar. $q \in S_n(A)$, $\varphi$'yi içersin ve rankı en az $\alpha$ olsun. $\psi \in p$ için $\varphi \wedge \neg \psi$ formülünün rankı $\alpha$'dan küçüktür, dolayısıyla $q$ içinde değildir ve $\psi \in q$ olur. Demek ki $p \subseteq q$ ve $p = q$ olur.

*Madde 2.* $\beta = \operatorname{MR}(\varphi)$, bir ordinal ya da $\infty$ olsun. $\Sigma$, $\varphi$'den ve $\operatorname{MR}(\psi) < \beta$ olan her $\psi$ $\mathcal{L}(A)$-formülü için $\neg \psi$'den oluşsun. $\Sigma$'nın sonlu bir parçasının çözümü olmasaydı $\varphi$, rankı $\beta$'dan küçük formüllerin bir $\psi_1 \vee \dots \vee \psi_m$ tikel evetlemesini gerektirirdi. @prop:morr-rank-rules önermesinin 3. maddesi gereğince bu tikel evetlemenin rankı $\beta$'dan küçüktür; bu bir çelişkidir. Demek ki $\Sigma$ bir kısmi tiptir ve bir $p \in S_n(A)$ içindedir. $p$ içindeki hiçbir formülün rankı $\beta$'dan küçük değildir ve $\varphi \in p$'dir, dolayısıyla $\operatorname{MR}(p) = \beta$ olur.

*Madde 3.* $\varphi_1, \dots, \varphi_d$, parametreleri $M$ içinde olmak üzere, @thm:morr-degree teoremindeki gibi bir ayrışım tanımlasın. Madde 2 gereğince, rankı $\alpha$ olan ve $\varphi_i \in p_i$ olan bir $p_i \in S_n(M)$ tipi vardır. $\varphi_i$'nin derecesi $1$'dir, dolayısıyla madde 1 gereğince bu, böyle tek tiptir. Kümeler ayrık olduğundan $p_1, \dots, p_d$ tipleri farklıdır. $\varphi$'yi içeren bir tip $\varphi_i$'lerden birini içerir. Demek ki tam olarak $d$ tip vardır. İkinci ifade için $\varphi$, $\operatorname{MR}(\varphi) = \operatorname{MR}(p)$ olmak üzere $p$ içinde olsun. O zaman $p$, $\varphi_i$'lerden birini içerir ve bu formülün derecesi $1$'dir.
:::

::: example ex:morr-type-degree (Küçük bir küme üzerinde derece 2)
$E$'nin sayılabilir bir $M$ kümesi üzerinde, ikisi de sonsuz olan tam olarak iki sınıfı olsun. $\emptyset$ üzerinde yalnızca bir $1$-tipi $p$ vardır, çünkü $M$'nin herhangi iki elemanı için birini öbürüne götüren bir otomorfizma vardır. $x = x$ formülü $p$ içindedir ve $p$ içindeki her formül bütün $M$'yi tanımlar. Demek ki $\operatorname{MR}(p) = 1$ ve $\operatorname{MD}(p) = 2$ olur. Tek bir $a$ elemanı olan bir $A$ kümesi üzerinde, $x \neq a$ ile birlikte $E(x, a)$ ile ve $\neg E(x, a)$ ile verilen, rankı $1$ olan iki tip vardır. İkisinin de derecesi $1$'dir. $M$ üzerinde rankı $1$ olan tiplerin sayısı, 3. maddenin söylediği gibi, $2$'dir.
:::

::: check chk:morr-degree

1. $f = (y - x^2)(y - x^2 - 1)(y - x)$ için $V(f) \subseteq \mathbb{C}^2$'nin rankını ve derecesini bulun.
2. $\operatorname{MR}(X) = \operatorname{MR}(Y)$ bir ordinal ve $X \subseteq Y$ olsun. $\operatorname{MD}(X) \leq \operatorname{MD}(Y)$ olduğunu ve eşitliğin ancak ve ancak $\operatorname{MR}(Y \setminus X) < \operatorname{MR}(Y)$ ise geçerli olduğunu gösterin.
3. $\mathbb{C}$ cisminde $\emptyset$ üzerinde, rankı $0$ ve derecesi $3$ olan bir $p$ tipi bulun.
:::
