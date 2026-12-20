---
title: "Faktörler ve Petersen teoremi"
source: content/D3-graph-theory/03-factors/index.md
source_hash: "29186275"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Altı takım bir turnuva oynuyor. Her takım diğer her takımla bir kez oynuyor ve her takım her turda bir maç yapıyor. Kaç tur gerekir ve turları nasıl planlarız? Her tur $K_6$'nın bir mükemmel eşlemesidir ve @fig:fctr-opening içindeki beş tur her ayrıtı bir kez kullanır. Bu türden bir plan, bir çizgenin ayrıtlarını aynı tipte kapsayan alt çizgelere ayırır.

::: figure fig:fctr-opening {fig=d3-fctr-opening width=0.5}
Altı takım için bir turnuva programı. Her renk bir turdur, yani $K_6$'nın bir mükemmel eşlemesidir. $i$. tur, merkezdeki $5$'ten $i$'ye giden ayrıtı ve $j = 1, 2$ için 5 modülünde $\{i - j, i + j\}$ ayrıtlarını alır.
:::

Bu bölüm bu kapsayan alt çizgeleri, yani faktörleri inceler. 1-faktör bir mükemmel eşlemedir, 2-faktör ise bütün köşelerden geçen ayrık döngülerin bir kümesidir. Petersen 1891'de köprüsü olmayan kübik bir çizgenin bir 1-faktörü olduğunu ve çift dereceli her düzenli çizgenin bir 2-faktörü olduğunu ispatladı. İkisini de daha güçlü biçimleriyle ispatlıyoruz, sonra Sumner'ın pençesiz çizgeler üzerine teoremine geçiyoruz. Sonunda Tutte'nin düzeneği, dereceleri verilmiş bir alt çizge arayışını bir mükemmel eşleme arayışına çevirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $K_{2n}$'yi ve düzenli bir iki parçalı çizgeyi mükemmel eşlemelere ayırmak;
- ayrıt bağlantılılığı yeterince büyük olan düzenli bir çizgenin, verilen ayrıtlardan geçen ya da onlardan kaçınan bir mükemmel eşlemesi olduğunu göstermek;
- çift dereceli düzenli bir çizgenin bir 2-faktörünü bir Euler devresinden bulmak ve $K_{2k+1}$'i Hamilton döngülerine ayırmak;
- bir çizgenin mükemmel eşlemesi olduğunu göstermek için pençeyi kullanmak;
- bir $f$-faktör sorusunu bir mükemmel eşleme sorusuna çevirmek ve onu çiçek algoritmasıyla çözmek.

## Ön koşullar

D1'den [[regular-graph|düzenli çizgeler]], [[eulerian-circuit|Euler devreleri]] (@thm:euler-trail), Hall teoremi ve @cor:match-regular, Petersen teoremi (@thm:match-petersen) ve @prop:col-round-robin içindeki turnuva programı gerekir. Bölüm 1'den [[k-edge-connected-graph|ayrıt bağlantılılığı]] gerekir. Bölüm 2'den Tutte teoremi (@thm:gmat-tutte) ve çiçek algoritması (@alg:gmat-blossom) gerekir.
