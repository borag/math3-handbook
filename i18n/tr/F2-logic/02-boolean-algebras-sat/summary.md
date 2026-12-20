---
title: Özet
source: content/F2-logic/02-boolean-algebras-sat/summary.md
source_hash: "b7be4aab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Literal, bir değişken ya da onun değillemesidir. Tümce ise literallerin tikel evetlemesidir (@def:bool-literal). Bir CNF, tümcelerin tümel evetlemesidir (@def:bool-cnf); bir DNF ise literallerin tümel evetlemelerinin tikel evetlemesidir (@def:bool-dnf).
- Her formül bir DNF'ye ve bir CNF'ye denktir (@thm:bool-normal-form): bunları tablodan okuyun ya da mantık yasalarıyla yeniden yazın (@alg:bool-cnf). Bazı formüller üstel büyüklükte bir CNF gerektirir (@prop:bool-cnf-blowup).
- Her Boole fonksiyonu, $\neg$, $\wedge$, $\vee$ ile kurulmuş bir formülün fonksiyonudur (@thm:bool-functional-completeness). Bu yüzden $\{\neg, \wedge\}$, $\{\to, \bot\}$ ve $\{\uparrow\}$ fonksiyonel olarak tamdır. $\{\wedge, \vee, \to\}$ tam değildir, çünkü formülleri bütün değişkenler doğru olduğunda doğrudur (@prop:bool-monotone-incomplete).
- Bir Boole cebirinde birleşim, kesişim, tümleyen, 0 ve 1 vardır ve @def:bool-algebra tanımındaki aksiyomlar sağlanır. Örnekler: $\mathcal{P}(X)$, $\mathbf{2}$, $\mathbb{N}$'nin sonlu ve sonlu tümleyenli alt kümeleri ve formüllerin denklik altındaki bölümü olan Lindenbaum cebiri $\mathcal{L}_V$ (@prop:bool-lindenbaum). @prop:bool-laws önermesindeki yasalar aksiyomlardan çıkar ve $a \wedge b = a$ olduğunda $a \leq b$ yazılır. $\mathcal{L}_V$ içinde bu sıralama $\models$ olur. Bir Boole cebiri, $aa = a$ olan bir halkadır (@prop:bool-ring).
- Atom, sıfırdan farklı minimal bir elemandır (@def:bool-atom). Sonlu bir Boole cebiri, atomlarının kuvvet kümesine izomorftur (@thm:bool-finite-representation), bu yüzden $2^n$ elemanı vardır. $n$ değişkenli $\mathcal{L}_V$ için bu, $2^{2^n}$ sınıfı ve yine DNF'yi verir.
- Filtre, kesişim altında ve yukarı doğru kapalı olan, 1'i içeren bir kümedir (@def:bool-filter). Ultrafiltre ise maksimal bir öz filtredir (@def:bool-ultrafilter). Bir öz filtre, ancak ve ancak her $a$ için $a$'yı ya da $a'$'yü içeriyorsa ultrafiltredir (@prop:bool-ultrafilter-char). Ultrafiltreler, $\mathbf{2}$'ye giden homomorfizmalara karşılık gelir. $\mathcal{L}_V$ için ise doğruluk atamalarına karşılık gelir.
- Sayılabilir bir Boole cebirinde her öz filtre bir ultrafiltrenin içinde yer alır (@lem:bool-ultrafilter-exists). Zorn lemması bu koşulu kaldırır. Stone teoremi: her Boole cebiri, $a \mapsto \{U : a \in U\}$ ile bir küme cebirine izomorftur (@thm:bool-stone).
- SAT, sonlu bir tümce kümesinin sağlanabilir olup olmadığını sorar (@def:bool-sat). Horn formülleri için işaretleme algoritması buna doğrusal zamanda karar verir (@thm:bool-horn-sat). Tseitin dönüşümü her formülü, ancak ve ancak formül sağlanabilirse sağlanabilir olan, doğrusal büyüklükte bir CNF'ye çevirir (@prop:bool-tseitin). Cook teoremi, NP sınıfındaki her problemin SAT'a indirgendiğini söyler.
- DPLL algoritması birim yayılımı, saf literaller ve ayırma kullanır (@alg:bool-dpll) ve doğrudur (@prop:bool-dpll-correct). $P_n$ güvercin yuvası formüllerinde üstel zaman gerektirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p \uparrow q$ | NAND bağlacı; değeri yalnızca iki parçanın da değeri 1 iken 0'dır | @sec:bool-complete-sets |
| $a'$ | bir Boole cebirinin bir elemanının tümleyeni | @sec:bool-algebras |
| $a \oplus b$ | bir Boole halkasının toplamı, $(a \wedge b') \vee (a' \wedge b)$ | @sec:bool-algebras |
| $\mathbf{2}$ | 0 ve 1 olmak üzere iki elemanlı Boole cebiri | @sec:bool-algebras |
| $\mathcal{L}_{V}$ | bir değişken kümesindeki formüllerin mantıksal denklik altındaki Lindenbaum cebiri | @sec:bool-algebras |
| $\operatorname{At}(B)$ | bir Boole cebirinin atomlarının kümesi | @sec:bool-atoms |
| $\operatorname{Ult}(B)$ | bir Boole cebirinin ultrafiltrelerinin kümesi | @sec:bool-ultrafilters |
