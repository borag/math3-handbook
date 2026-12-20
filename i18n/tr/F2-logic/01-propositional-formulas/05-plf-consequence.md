---
title: Sağlanabilirlik ve sonuç
source: content/F2-logic/01-propositional-formulas/05-plf-consequence.md
source_hash: "6604dd9f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1 formüller hakkında iki soru sordu. Bir formül, tablosunun her satırında doğru mu? Öncüllerin doğru olduğu her satırda sonuç da doğru mu? Bu kısım aynı soruları, sonsuz olabilen formül kümeleri için sorar. İki sorunun aslında sağlanabilirlik hakkında tek bir soru olduğu ortaya çıkar.

## Sağlanabilir kümeler

::: definition def:plf-satisfiable (Sağlanabilir)
$\Gamma$ bir formül kümesi olsun. Her $\varphi \in \Gamma$ için $\overline{v}(\varphi) = 1$ ise $v$ doğruluk ataması $\Gamma$'yı *sağlar*. $\Gamma$'yı sağlayan bir doğruluk ataması varsa $\Gamma$ kümesine **sağlanabilir** (satisfiable) denir, yoksa sağlanamaz denir. $\{\varphi\}$ kümesi sağlanabilirse $\varphi$ formülü de sağlanabilirdir.
:::

::: lean def:plf-satisfiable
:::

$\{p \to q, \ q \to r, \ p\}$ kümesi, $p = q = r = 1$ ile sağlanabilirdir. $\{p, \neg p\}$ kümesi sağlanabilir değildir. Bir formül, ancak ve ancak F1'deki anlamıyla bir çelişkiyse, yani tablosunun her satırında yanlışsa sağlanamazdır. Sonsuz bir küme, her sonlu alt kümesi sağlanabilir olduğu hâlde sağlanamaz olabilir mi? Bölüm 4 bunun olamayacağını ispatlar: bir formül kümesinin her sonlu alt kümesi sağlanabilirse küme de sağlanabilirdir. Bu, önerme mantığının kompaktlık teoremidir.

## Sonuç

::: definition def:plf-consequence (Anlamsal sonuç)
$\Gamma$ bir formül kümesi ve $\varphi$ bir formül olsun. $\Gamma$'yı sağlayan her doğruluk ataması $\varphi$'yi de sağlıyorsa $\varphi$ formülü $\Gamma$ kümesinden **anlamsal sonuç** (semantic consequence) olarak çıkar denir ve $\Gamma \models \varphi$ yazılır. $\{\psi_1, \dots, \psi_n\} \models \varphi$ yerine $\psi_1, \dots, \psi_n \models \varphi$, $\varnothing \models \varphi$ yerine de $\models \varphi$ yazarız.
:::

::: lean def:plf-consequence
:::

Her atama $\varnothing$'yi sağladığı için $\models \varphi$ ifadesi, her atamanın $\varphi$'yi sağladığını söyler. Yani $\models \varphi$, $\varphi$'nin bir totoloji olduğunu söyler (@def:tautology). Aynı biçimde $\varphi \equiv \psi$ ancak ve ancak $\varphi \models \psi$ ve $\psi \models \varphi$ ise, yani ancak ve ancak $\models (\varphi \leftrightarrow \psi)$ ise geçerlidir. $\models$ sembolü üst dilin bir sembolüdür: $\Gamma \models \varphi$, $\Gamma$ ve $\varphi$ hakkında doğru ya da yanlış olan bir ifadedir ve bir formül değildir.

::: example ex:plf-consequence (Bir koşullu önermeler zinciri)
$\Gamma = \{p \to q, \ q \to r\}$ ve $\varphi = p \to r$ olsun. $p$, $q$, $r$ için 8 atama vardır. Her atamayı $p$, $q$ ve $r$'nin değerlerinden oluşan bir dizgi olarak yazın; böylece 101, $p$ ve $r$'ye 1 değerini verir. $\Gamma$'yı sağlayan atamalar 000, 001, 011 ve 111'dir. $\varphi$'yi sağlayan atamalar, $p = 0$ ya da $r = 1$ olanlardır: 000, 001, 010, 011, 101 ve 111. Birinci küme ikincinin içindedir, bu yüzden $\Gamma \models \varphi$. @fig:plf-consequence-sets içindeki resim bu iki kümeyi gösteriyor.
:::

::: figure fig:plf-consequence-sets {fig=f2-plf-consequence-sets width=0.95}
$p$, $q$, $r$ için 8 atama; her biri $p$, $q$ ve $r$'nin değerleri olarak yazılmıştır. İç bölge $\Gamma = \{p \to q, q \to r\}$ kümesini sağlayan atamaları, orta bölge $\varphi = p \to r$ formülünü sağlayan atamaları içerir. İç bölge orta bölgenin içindedir ve $\Gamma \models \varphi$ bunu demektir.
:::

Daha büyük bir $\Gamma$'nın atama kümesi daha küçüktür, bu yüzden daha çok sonucu vardır. $\Gamma$ sağlanamazsa atama kümesi boştur ve her $\varphi$, $\Gamma$'nın bir sonucudur.

## Sonuç ve sağlanamazlık

::: proposition prop:plf-consequence-unsat (Çelişkiyle sonuç)
Ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ kümesi sağlanamazsa $\Gamma \models \varphi$ olur.
:::

::: proof
$\Gamma \models \varphi$ olsun ve $v$, $\Gamma$'yı sağlasın. O zaman $\overline{v}(\varphi) = 1$ olur, dolayısıyla $\overline{v}(\neg \varphi) = 0$ ve $v$, $\Gamma \cup \{\neg \varphi\}$ kümesini sağlamaz. Yani hiçbir atama bu kümeyi sağlamaz.

Tersine, $\Gamma \cup \{\neg \varphi\}$ sağlanamaz olsun ve $v$, $\Gamma$'yı sağlasın. O zaman $v$, $\neg \varphi$'yi sağlamaz, yani $\overline{v}(\neg \varphi) = 0$ ve $\overline{v}(\varphi) = 1$ olur. Demek ki $\Gamma \models \varphi$.
:::

::: lean prop:plf-consequence-unsat
:::

Bu, F1, Kısım 3.4'teki çelişkiyle ispatın formüller hakkında bir olgu olarak ifadesidir: $\varphi$'nin $\Gamma$'dan çıktığını göstermek için $\neg \varphi$'yi ekleyin ve hiçbir atamanın hepsini birden sağlamadığını gösterin. Özellikle $\varphi$ ancak ve ancak $\neg \varphi$ sağlanamaz ise bir totolojidir. Dolayısıyla sağlanabilirliğe karar veren bir program, sonuca ve totolojilere de karar verir. Bölüm 2 böyle bir program kurar.

::: proposition prop:plf-semantic-deduction (Anlamsal çıkarım)
Ancak ve ancak $\Gamma \models (\varphi \to \psi)$ ise $\Gamma \cup \{\varphi\} \models \psi$ olur.
:::

::: proof
$\Gamma \cup \{\varphi\} \models \psi$ olsun ve $v$, $\Gamma$'yı sağlasın. $\overline{v}(\varphi) = 0$ ise $\overline{v}(\varphi \to \psi) = 1$ olur. $\overline{v}(\varphi) = 1$ ise $v$, $\Gamma \cup \{\varphi\}$ kümesini sağlar, dolayısıyla $\overline{v}(\psi) = 1$ olur ve yine $\overline{v}(\varphi \to \psi) = 1$ bulunur.

Tersine, $\Gamma \models (\varphi \to \psi)$ olsun ve $v$, $\Gamma \cup \{\varphi\}$ kümesini sağlasın. O zaman $\overline{v}(\varphi \to \psi) = 1$ ve $\overline{v}(\varphi) = 1$ olur, dolayısıyla @eq:plf-truth-functions gereğince $\overline{v}(\psi) = 1$ olur.
:::

::: lean prop:plf-semantic-deduction
:::

Bu önerme, bir hipotezi sonuca taşır ve geri getirir. F1'de “$\varphi$ ise $\psi$” ispatı $\varphi$'yi varsayıp $\psi$'yi ispatlıyordu. Önerme, bu yöntemin formüller için doğru olduğunu söyler. Bölüm 3 aynı olguyu türetimler için ispatlar ve orada bu olgu çıkarım teoremidir.

## Geçerli çıkarımlar

F1, öncülleri $A_1, \dots, A_n$ ve sonucu $B$ olan bir çıkarıma, bütün öncüllerin doğru olduğu her satırda $B$ doğruysa geçerli dedi (@def:stmt-valid-argument). Bu bölümün dilinde çıkarım, ancak ve ancak şu bağıntı sağlanıyorsa geçerlidir:
$$ A_1, \dots, A_n \models B . $$
@prop:plf-semantic-deduction önermesini $n$ kez uygularsak bu bağıntı, ancak ve ancak $\models A_1 \to (A_2 \to \dots (A_n \to B) \dots)$ ise geçerlidir. Yani modus ponens, $p, \ p \to q \models q$ olgusudur ve @ex:plf-consequence örneğindeki zincir, “$p$ ise $q$; $q$ ise $r$; öyleyse $p$ ise $r$” çıkarımının geçerli olduğu olgusudur. Sonuç, bir bakımdan geçerli bir çıkarımdan daha geneldir: $\Gamma$ sonsuz olabilir. Sonsuz kümelere Bölüm 4'te döneceğiz.

::: check chk:plf-consequence
1. $\{p \vee q, \ \neg p, \ \neg q\}$ sağlanabilir mi? $\{p \vee q, \ p \to r, \ q \to r, \ \neg r\}$ sağlanabilir mi?
2. $p \vee q, \ \neg p \models q$ ve $p \to q \models q \to p$ olup olmadığına karar verin. Geçerli olmayan için bunu gösteren bir atama verin.
3. @prop:plf-consequence-unsat kullanarak $\models p \vee \neg p$ olduğunu gösterin.
:::
