---
title: İki tür Peano aksiyomu
source: content/F2-logic/10-peano-arithmetic/01-pa-two-kinds.md
source_hash: "3ce1ade5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, doğal sayıları bir başlangıç $z$ ve bir ardıl fonksiyonu $s$ ile tanımlar. Bir Peano sistemi (@def:peano-system), $z \in P$ olan ve $s \colon P \to P$ fonksiyonunun bire bir olduğu, $z$'nin $s$'nin bir değeri olmadığı ve tümevarım aksiyomunun geçerli olduğu bir $P$ kümesidir:

$$ \text{her } A \subseteq P \text{ için: } z \in A \text{ ise ve } s(n) \in A \text{, her } n \in A \text{ için geçerliyse } A = P . $$

Herhangi iki Peano sistemi izomorftur (@exr:nq-peano-unique). İzomorfizma özyineleme ile kurulur (@thm:recursion-theorem) ve tümevarım aksiyomu bu izomorfizmanın örten olduğunu gösterir. Bu aksiyomlar bu yüzden hiçbir serbestlik bırakmaz: onları sağlayan her yapı, $(\mathbb{N}, 0, n \mapsto n + 1)$ yapısının bir kopyasıdır.

## Tanımlanabilir kümeler için tümevarım

Tümevarım aksiyomu “$P$'nin her alt kümesi $A$ için” der. Bir yapı hakkındaki birinci mertebeden bir cümlenin elemanlar için değişkenleri vardır, alt kümeler için değişkenleri yoktur. Bu yüzden birinci mertebeden bir dil bu aksiyomu ifade edemez. Yapabileceği en yakın şey, her formül için bir cümle yazmaktır. $\varphi(x)$ bir formül olsun. Şu cümle

$$ \bigl( \varphi(0) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x) $$

tümevarımın, $\varphi$'nin tanımladığı küme için geçerli olduğunu söyler. Bütün formüller bir arada alınınca her tanımlanabilir küme için tümevarım elde ederiz. @sec:pa-axioms içinde formüller parametre de içerebilir.

Bu, bütün alt kümeler için tümevarımdan çok daha azdır. $\mathfrak{M}$, sayılabilir bir dil için sonsuz bir yapı olsun. Sayılabilir sonsuzlukta formül vardır ve her formül, her parametre seçimiyle bir küme tanımlar. Evren sayılabilirse parametre demetlerinin kümesi de sayılabilirdir ve $M$'nin yalnızca sayılabilir çoklukta alt kümesi tanımlanabilir. Ama $\mathcal{P}(M)$ sayılamazdır (@cor:card-power-nat-uncountable). Böylece birinci mertebeden aksiyomlar, sayılamaz çoklukta alt kümenin sayılabilir bir kısmı için tümevarımı ifade eder.

## İkisini birbirinden ayıran bir yapı

Bölüm 8, bütün sayı terimlerinin üstünde bir $c$ elemanı olan, $\operatorname{Th}(\mathfrak{N})$ teorisinin bir $\mathfrak{M}$ modelini verdi (@prop:lsk-nonstandard-n). Yukarıdaki biçimdeki her cümle $\mathfrak{N}$'de doğrudur, çünkü $\mathbb{N}$ bütün alt kümeler için tümevarımı sağlar. Bu yüzden her biri $\mathfrak{M}$'de de doğrudur.

Şimdi $A$, $\mathfrak{M}$ içindeki sayı terimlerinin $\bar{n}^{\mathfrak{M}}$ değerlerinin kümesi olsun. $A$ kümesi $0^{\mathfrak{M}}$'yi içerir ve $\bar{n}^{\mathfrak{M}}$ ile birlikte $S^{\mathfrak{M}}(\bar{n}^{\mathfrak{M}}) = \overline{n + 1}^{\mathfrak{M}}$'yi de içerir. Ama $c \notin A$, yani $A \neq M$. F1'in tümevarım aksiyomu $A$ için sağlanmaz. Böylece $(M, 0^{\mathfrak{M}}, S^{\mathfrak{M}})$ bir Peano sistemi değildir, oysa birinci mertebeden her tümevarım cümlesi bu yapıda geçerlidir. Dolayısıyla hiçbir formül $A$'yı $\mathfrak{M}$ içinde tanımlamaz. @fig:pa-two-peanos iki durumu gösterir ve @sec:pa-overspill aynı gerçeği Peano aritmetiğinin her standart olmayan modeli için ispatlar.

::: figure fig:pa-two-peanos {fig=f2-pa-two-peanos width=0.95}
Sol: bir Peano sisteminde, başlangıcı içeren ve ardıl altında kapalı olan her küme bütün kümedir. Sağ: standart olmayan bir $\mathfrak{M}$ modelinde, sayı terimlerinin değerlerinden oluşan $A$ kümesi $0$'ı içerir ve $S$ altında kapalıdır, ama $c$'yi ve ona yakın elemanları içermez. Birinci mertebeden tümevarım $A$ için geçerli değildir, çünkü hiçbir formül onu tanımlamaz.
:::

İki tür aksiyom farklı amaçlara hizmet eder. F1'in aksiyomları $\mathbb{N}$'yi tam olarak tanımlar, ama bunların dilinde kümeler için değişkenler vardır ve bu dil için tam bir ispat sistemi yoktur. Birinci mertebeden aksiyomların Bölüm 6'daki ispat sistemi vardır ve bu sistem, Bölüm 7'de gösterildiği gibi tamdır. Ama kompaktlık nedeniyle bu aksiyomların $\mathbb{N}$'ye izomorf olmayan modelleri vardır. Bu bölüm birinci mertebeden aksiyomları ve onların modellerini inceler.

::: check chk:pa-two-kinds
1. $\mathfrak{A} = (\mathbb{N} \cup \{\infty\}, 0, s)$ olsun; burada $s(n) = n + 1$ ve $s(\infty) = \infty$. @def:peano-system içindeki aksiyomlardan hangileri sağlanmaz?
2. $\varphi(x)$, $x = 0 \vee \exists y \, (x = S(y))$ olsun. $\varphi$ için tümevarım cümlesini yazın ve onun $\mathfrak{N}$'de doğru olduğunu kontrol edin.
3. Yukarıdaki argüman, sayı terimlerinin değerlerinden oluşan kümenin parametrelerle bile $\mathfrak{M}$ içinde tanımlanamadığını neden gösterir?
:::
