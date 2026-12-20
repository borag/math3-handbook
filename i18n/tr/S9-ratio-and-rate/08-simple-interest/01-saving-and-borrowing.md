---
title: Biriktirmek ve borçlanmak
source: content/S9-ratio-and-rate/08-simple-interest/01-saving-and-borrowing.md
source_hash: "ba378ce3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo 500 tutan bir bisiklet istiyor ama hiç parası yok. Bir banka ona 500 ödünç veriyor. Leo 500'ü geri ödemeli. Bankanın parasını kullandığı için bankaya ödeme de yapmalı. Mai'nin şimdi ihtiyacı olmayan 2000'i var. Parayı bankaya yatırıyor. Banka onun parasını kullanıyor ve bu kullanım için ona ödeme yapıyor. Biriktirmek ve borçlanmak, iki taraftan görülen aynı anlaşmadır.

## Üç sözcük

::: definition def:sint-principal (Anapara) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
Bir kişinin borç aldığı ya da biriktirmek için bankaya yatırdığı para tutarına **anapara** denir.
:::

::: definition def:sint-interest (Faiz) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
Bir anaparanın **faiz**i, borç alanın anaparayı kullandığı için ödediği paradır. Banka biriktiren kişiye faiz öder, borç alan kişi de bankaya faiz öder.
:::

::: definition def:sint-rate (Faiz oranı) {lean="none: the name of a percent in a problem; the propositions of this chapter state the facts"}
**Faiz oranı**, bir yıllık faizin anaparanın yüzdesi olarak yazılmış hâlidir. Yıllık %5 oranı, bir yıllık faizin anaparanın %5'i olduğu anlamına gelir.
:::

Demek ki anapara bütündür, bir yıllık faiz de onun bir parçasıdır. Oran, bu parçanın yüzdesidir. Bu bölümde problem başka bir şey söylemedikçe her oran bir yıllık orandır.

## Bir yıllık faiz

Bir yıllık faiz, anaparanın oran kadarıdır. Bu, @prop:pct-of önermesindeki gibi bir niceliğin yüzdesidir. Mai için anapara 2000, oran yıllık %5'tir. @fig:sint-rate içindeki resim, 2000'in %5'ini bir [[ratio-table|oran tablosunda]] buluyor.

::: figure fig:sint-rate {fig=s9-sint-rate width=1}
2000'in %5 ile bir yıllık faizi. Anaparanın %100'ü 2000'dir. İkisini de 100'e bölün: %1'i 20'dir. İkisini de 5 ile çarpın: %5'i 100'dür.
:::

Tek adımda bir yıllık faiz $\tfrac{5}{100} \times 2000 = 100$ olur. Banka Mai'ye her yıl 100 öder.

::: example ex:sint-loan (Bisiklet için bir borç)
Leo yıllık %8 oranıyla 500 borç alıyor. Bir yıllık faiz nedir?

500'ün %1'i 5'tir, bu yüzden %8'i $8 \times 5 = 40$ eder. Leo borcun her yılı için bankaya 40 öder.
:::

::: example ex:sint-compare-banks (İki banka)
A bankası yıllık %3 öder. B bankası yıllık %4 öder. Mai'nin biriktirmek için 2500'ü var. B bankasında bir yılda ne kadar daha fazla faiz alır?

A bankasında $0.03 \times 2500 = 75$ alır. B bankasında $0.04 \times 2500 = 100$ alır. B bankası 25 fazla öder. Oranların farkı %1'dir ve 2500'ün %1'i 25'tir.
:::

Bir yüzde her büyüklükteki bütünün parçalarını karşılaştırır. Oran da aynı biçimde her büyüklükteki borcu ve birikimi karşılaştırmanızı sağlar. Yıllık %4 oranı, her yıl anaparanın her 100'ü için 4 demektir.

::: pitfall pit:sint-rate-not-money (Oran bir para tutarı değildir)
Leo yıllık %8 oranıyla 500 borç alıyor. O yıl için 8 ödeyeceğini düşünüyor. Oysa %8 anaparanın bir parçasıdır, bir para tutarı değildir. Faiz, 500'ün %8'i olan 40'tır.
:::

::: check chk:sint-words
1. Mai yıllık %2 oranıyla 3000 biriktiriyor. Anaparayı ve oranı söyleyin, bir yıllık faizi bulun.
2. Bir dükkân yıllık %15 oranıyla 1200 ödünç veriyor. Bir yıllık faiz nedir?
3. A bankası 1500 için yıllık %4 öder. B bankası 1200 için yıllık %5 öder. Hangi banka bir yılda daha fazla faiz öder?
:::
