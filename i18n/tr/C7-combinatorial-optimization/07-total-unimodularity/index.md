---
title: Tümüyle unimodülerlik ve tam sayılı programlar
source: content/C7-combinatorial-optimization/07-total-unimodularity/index.md
source_hash: "17eb1eb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fotokopi dükkânı sekiz saat açıktır. Sahibi, her saatte kaç kişiye ihtiyaç duyduğunu bilir: 2, 2, 3, 5, 4, 3, 3, 2. Altı tür vardiya için insan tutabilir. Her vardiya, arasız bir saat bloğudur ve her birinin kendi ücreti vardır. Ödenen ücretin olabildiğince az olması için her vardiyaya kaç kişi almalıdır? @fig:tuni-opening vardiyaları ve en ucuz bir planı gösterir. Bu planın maliyeti 57'dir.

::: figure fig:tuni-opening {fig=c7-tuni-opening width=0.95}
Altı vardiya, bir günün sekiz saati üzerinde çubuklar olarak. Sağdaki iki sütunda bir kişinin ücreti ve en ucuz bir plandaki kişi sayısı vardır. Alttaki iki satır, gereken kişileri orada olan kişilerle karşılaştırır.
:::

Kimse yarım insan tutamaz, dolayısıyla cevap tam sayılardan oluşmalıdır. Bir doğrusal program bu kuralı bilmez. Yarımlarla ve üçte birlerle cevap verebilir ve bundan önceki bölümde altı tenis oyuncusu için bunu yaptı. Ama dükkân için başka bir şey olur. Dükkânın sahibinin gerek duyduğu kişi sayıları hangi tam sayılar olursa olsun, doğrusal programın tam sayılı bir optimal planı vardır. Kimse ondan tam sayı istemedi, yine de tam sayılar çıkar.

Nedeni, hangi vardiyanın hangi saati örttüğünü söyleyen, sıfırlardan ve birlerden oluşan tablodadır. Bu tablonun her kare parçasının determinantı 0, 1 ya da $-1$'dir. Böyle bir tabloya *tümüyle unimodüler* denir. Bu bölümde bu tabloları tanımayı öğrenir ve akışların, iki parçalı çizgelerin ve sıralamaların hepsinin böyle tabloları olduğunu görürüz.

Problemlerin çoğu bu kadar uysal değildir. Doğrusal program kesirlerle cevap verdiğinde ne yapabiliriz? O zaman tam sayılar zorla elde edilmelidir. Bir yol, çözümlerin yerine eşitsizlikleri yuvarlamaktır. Başka bir yol, daha iyi eşitsizlikleri elle aramaktır ve üçüncü bir yol, problemi zorlaştıran koşula bir fiyat koyar. Sonda bir program, ilk iki yolu bir arama ağacıyla birleştirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir matrisin tümüyle unimodüler olup olmadığına determinantlarla ya da iki renkle karar vermek;
- böyle bir matrisi olan bir programın neden tam sayılı çözümleri olduğunu açıklamak ve bununla üç min-maks teoremini ispatlamak;
- bir yönlü ağacın ve yollarının matrisini yazmak;
- eşitsizlikleri, kesirli bir köşeyi kesip atacak biçimde birleştirmek ve yuvarlamak;
- bir sırt çantasının en küçük örtülerini bulmak ve eşitsizliklerini yükseltmek;
- fiyatlarla bir sınır hesaplamak ve onu doğrusal gevşetmeyle karşılaştırmak;
- dal ve kesme yönteminin bir çalıştırmasını izlemek ve cevabının neden doğru olduğunu söylemek.

## Ön koşullar

Bölüm 1'den bir problemin [[relaxation-of-a-problem|gevşetme]]si (@def:gopt-relaxation) gerekir. Bölüm 2'den bir programın bütün biçimleri için dualite (@prop:pldy-duality), bir çokyüzlünün yüzleri (@thm:pldy-faces), fasetler (@def:pldy-facet) ve tam sayılı çokyüzlüler (@def:pldy-integral-polyhedron) gerekir. Bölüm 6'da eşleme politopu vardır (@thm:mpol-matching-polytope). D3'ten bir çizgenin geliş matrisinin determinantları (@prop:gmx-incidence-minors), A1'den Cramer kuralı (@cor:cramer) gerekir. D12'den akışlar ve kesimler (@def:flw-network, @def:flw-cut), [[knapsack-problem]] ve [[np-complete|NP-tam]] problemler gerekir. C4'ten simpleks yöntemi (@thm:lpsx-bland) ve [[branch-and-bound]] (@alg:ncvx-branch-bound) gerekir. Bölüm 6'daki gibi “köşe”, çokyüzlülerde [[extreme-point]] demektir.
