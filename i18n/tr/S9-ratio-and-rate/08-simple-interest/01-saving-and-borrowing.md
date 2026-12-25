---
title: Bankaya para yatırmak ve borç almak
source: content/S9-ratio-and-rate/08-simple-interest/01-saving-and-borrowing.md
source_hash: "ba378ce3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Leo 500 lira tutan bir bisiklet istiyor ama hiç parası yok. Bir banka ona 500 lira ödünç veriyor. Leo 500 lirayı geri ödemeli. Bankanın parasını kullandığı için bankaya ödeme de yapmalı. Mai'nin şimdi ihtiyacı olmayan 2000 lirası var. Parayı bankaya yatırıyor. Banka onun parasını kullanıyor ve bu kullanım için ona ödeme yapıyor. Bankaya para yatırmak ve borç almak, iki taraftan görülen aynı anlaşmadır.

## Üç sözcük

::: definition def:sint-principal (Anapara) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
Bir kişinin borç aldığı ya da biriktirmek için bankaya yatırdığı para tutarına **anapara** denir.
:::

::: definition def:sint-interest (Faiz) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
Bir anaparanın **faiz**i, borç alanın anaparayı kullandığı için ödediği paradır. Banka, para yatıran kişiye faiz öder, borç alan kişi de bankaya faiz öder.
:::

::: definition def:sint-rate (Faiz oranı) {lean="none: the name of a percent in a problem; the propositions of this chapter state the facts"}
**Faiz oranı**, bir yıllık faizin anaparanın yüzdesi olarak yazılmış hâlidir. Yıllık %5 oranı, bir yıllık faizin anaparanın %5'i olduğu anlamına gelir.
:::

Demek ki anapara bütündür, bir yıllık faiz de onun bir parçasıdır. Oran, bu parçanın yüzdesidir. Bu bölümde problem başka bir şey söylemedikçe her oran bir yıllık orandır.

## Bir yıllık faiz

Bir yıllık faiz, anaparanın faiz oranıyla çarpımıdır. Bu, @prop:pct-of önermesindeki gibi bir niceliğin yüzdesidir. Mai için anapara 2000 lira, oran yıllık %5'tir. @fig:sint-rate içindeki resim, 2000 liranın %5'ini bir [[ratio-table|oran tablosunda]] buluyor.

::: figure fig:sint-rate {fig=s9-sint-rate width=1}
2000 liranın %5 ile bir yıllık faizi. Anaparanın %100'ü 2000 liradır. İkisini de 100'e bölün: %1'i 20 liradır. İkisini de 5 ile çarpın: %5'i 100 liradır.
:::

Tek adımda bir yıllık faiz $\tfrac{5}{100} \times 2000 = 100$ lira olur. Banka Mai'ye her yıl 100 lira öder.

::: example ex:sint-loan (Bisiklet için bir borç)
Leo yıllık %8 oranıyla 500 lira borç alıyor. Bir yıllık faiz nedir?

500 liranın %1'i 5 liradır, bu yüzden %8'i $8 \times 5 = 40$ lira eder. Leo borcun her yılı için bankaya 40 lira öder.
:::

::: example ex:sint-compare-banks (İki banka)
A bankası yıllık %3 öder. B bankası yıllık %4 öder. Mai'nin bankaya yatıracak 2500 lirası var. B bankasında bir yılda ne kadar daha fazla faiz alır?

A bankasında $0.03 \times 2500 = 75$ lira alır. B bankasında $0.04 \times 2500 = 100$ lira alır. B bankası 25 lira fazla öder. Oranların farkı %1'dir ve 2500 liranın %1'i 25 liradır.
:::

Bir yüzde her büyüklükteki bütünün parçalarını karşılaştırır. Oran da aynı biçimde her büyüklükteki borcu ve birikimi karşılaştırmanızı sağlar. Yıllık %4 oranı, her yıl anaparanın her 100 lirası için 4 lira demektir.

::: pitfall pit:sint-rate-not-money (Oran bir para tutarı değildir)
Leo yıllık %8 oranıyla 500 lira borç alıyor. O yıl için 8 lira ödeyeceğini düşünüyor. Oysa %8 anaparanın bir parçasıdır, bir para tutarı değildir. Faiz, 500 liranın %8'i olan 40 liradır.
:::

::: check chk:sint-words
1. Mai 3000 lirayı yıllık %2 faizle bankaya yatırıyor. Anaparayı ve oranı söyleyin, bir yıllık faizi bulun.
2. Bir dükkân yıllık %15 oranıyla 1200 lira ödünç veriyor. Bir yıllık faiz nedir?
3. A bankası 1500 lira için yıllık %4 öder. B bankası 1200 lira için yıllık %5 öder. Hangi banka bir yılda daha fazla faiz öder?
:::
