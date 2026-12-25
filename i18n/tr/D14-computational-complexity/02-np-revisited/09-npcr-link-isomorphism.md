---
title: "Bağlantı: çizge izomorfizması ve permütasyon grupları"
source: content/D14-computational-complexity/02-np-revisited/09-npcr-link-isomorphism.md
source_hash: "f2ec3502"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım A3 Gruplar cildinin okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Simetriler karar verir {#sec:npcr-link-permutation-groups link=A3}

$n$ köşeli iki çizge veriliyor. Köşeler arasında, ayrıtları ayrıtlara gönderen birebir örten bir fonksiyon var mıdır? En iyi algoritmalar $n!$ birebir örten fonksiyonun hepsini denemez, permütasyon gruplarıyla hesap yapar.

Bir $X$ çizgesinin *otomorfizmaları*, yani kendi üzerine izomorfizmaları, köşeler üzerinde etki eden bir $\operatorname{Aut}(X)$ grubu oluşturur (@def:act-action). Bu grubun $n!$ elemanı olabilir ama kısa bir üreteç listesi onu betimler. Schreier ve Sims'in algoritması (@alg:alt-schreier-sims) bundan sonra polinom zamanda grubun mertebesini bulur ve gruba ait olmayı test eder.

$X$ ve $Y$ bağlantılı çizgeler olsun, $X + Y$ de $X$ ile $Y$'yi ayrı parçalar olarak içeren çizge olsun. $X + Y$'nin bir otomorfizması her parçayı bir parçanın üzerine gönderir. Dolayısıyla $X$ ve $Y$ ancak ve ancak bir otomorfizma iki parçayı değiş tokuş ediyorsa izomorftur. Bütün üreteçler parçaları koruyorsa, onların bütün çarpımları da korur. Bu yüzden $\operatorname{Aut}(X + Y)$'nin üreteçlerinden birinin parçaları değiş tokuş edip etmediğine bakarız. Bağlantılı olmayan çizgeler için önce yeni bir köşeyi $X$'in bütün köşelerine, bir başka yeni köşeyi de $Y$'nin bütün köşelerine bağlayın. İki yeni çizge bağlantılıdır ve ancak ve ancak $X$ ile $Y$ izomorf ise izomorftur.

Böylece çizge izomorfizması, permütasyon grupları üzerine bir soruya indirgenir: neyi koruduğuyla betimlenen bir grubun üreteçlerini bulun. E. M. Luks bunu 1980'de sınırlı dereceli çizgeler için polinom zamanda çözdü [@luks1980]. L. Babai 2016'da çok daha ileri gitti [@babai2016]. Onun teoremi ispatsız olarak ifade edilmiştir.

::: theorem thm:npcr-babai (Babai) {lean="none: far beyond Mathlib"}
Öyle bir $c$ sabiti ve öyle bir algoritma vardır ki bu algoritma, $n$ köşeli iki çizgenin izomorf olup olmadığına $\exp((\log n)^c)$ zamanda karar verir; burada $n \geq 3$.
:::

Bu türden bir sınıra *yarı polinom* denir. Çizge izomorfizması NP-tam olsaydı, $\mathrm{NP}$ içindeki her problemin yarı polinom zamanlı bir algoritması olurdu, çünkü indirgenmiş bir kelimenin uzunluğu polinomdur. Uzmanların çoğu bundan şüphe duyar. Bölüm 10, çizge izomorfizmasının neden büyük olasılıkla NP-tam olmadığına dair başka bir gerekçe verir. 24 Aralık 2026 itibarıyla problemin $\mathrm{P}$ içinde olup olmadığı bilinmemektedir.

::: check chk:npcr-link-isomorphism
1. $X$ ve $Y$, her biri üç köşeli yollar olsun. $X + Y$'nin kaç otomorfizması vardır ve bunların kaçı iki parçayı değiş tokuş eder?
2. Grubun çok daha fazla elemanı olabildiği hâlde üreteçleri test etmek neden yeterlidir?
:::
