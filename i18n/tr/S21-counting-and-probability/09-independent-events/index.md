---
title: "Bağımsız olaylar"
source: content/S21-counting-and-probability/09-independent-events/index.md
source_hash: "8fd5964e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Blaise Pascal, Temmuz 1654 tarihli bir mektubunda Pierre de Fermat'ya kumarbaz Chevalier de Méré'nin iki bahsini anlattı [@fermat1679, s. 181]. Birinci bahis, bir zarın 4 atışında en az bir altı gelmesi üzerinedir. İkinci bahis, iki zarın 24 atışında en az bir çift altı (6-6, düşeş) gelmesi üzerinedir. De Méré iki bahsin eşit derecede iyi olması gerektiğini düşündü: bir zarın 6 yüzü, iki zarın 36 yüzü vardır ve $4 : 6 = 24 : 36$. Ama birinci bahsin kaybettirdiğinden daha sık kazandırdığını, ikinci bahsin ise kazandırdığından daha sık kaybettirdiğini biliyordu. Kim haklı, orantı mı, zarlar mı?

::: figure fig:idp-opening {fig=s21-idp-opening width=0.9}
Bir zarın $n$ atışında en az bir altı gelme olasılığı ve iki zarın $n$ atışında en az bir çift altı gelme olasılığı, $n = 1$'den 30'a kadar. Birincisi $n = 4$ iken yaklaşık 0.518 ile $\frac{1}{2}$'yi geçer. İkincisi $n = 24$ iken yaklaşık 0.491 ile hâlâ $\frac{1}{2}$'nin altındadır ve $n = 25$ iken onu geçer.
:::

@fig:idp-opening cevabı veriyor: zarlar haklı. Dört atışta en az bir altı gelme olasılığı yaklaşık 0.518'dir. İki zarın 24 atışında çift altı gelme olasılığı ise yalnızca yaklaşık 0.491'dir. Bu sayıları bulmak için çarparız: dört atışta hiç altı gelmeme olasılığı $\left(\frac{5}{6}\right)^4$ olur. Bu çarpım doğrudur, çünkü bir atışın sonucu öbür atışlardan etkilenmez. Bu bölüm bu fikri kesin hâle getirir. Bu fikre bağımsızlık denir.

::: note {for=teachers}
@sec:idp-definition bağımsızlığı $P(A \cap B) = P(A) \cdot P(B)$ çarpım kuralıyla tanımlar, bunun $P(A \mid B) = P(A)$ anlamına geldiğini gösterir ve kuralı zarlar, kartlar ve tablolar üzerinde sınar. @sec:idp-disjoint, olasılıkları pozitif olan iki ayrık olayın asla bağımsız olmadığını ispatlar. Öğrenciler bu iki sözcüğü ciltteki bütün çiftlerden daha çok karıştırır, bu yüzden kısım her iki türden örnekler verir. @sec:idp-repeat bağımsız denemeleri tanımlar ve de Méré'nin sorununu çözer. @sec:idp-systems çarpım kuralını seri ve paralel bağlı makinelere uygular. Sık yapılan hatalar, bağımsız olmayan olayların olasılıklarını çarpmak ve bir madenî paranın art arda gelen sonuçlarını “hatırladığına” inanmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki olayın bağımsızlığını $P(A \cap B) = P(A) \cdot P(B)$ ile sınamak; bunu sayılardan, olasılıklardan ya da bir tablodan yapmak;
2. bağımsızlığın, bir olayın haberinin öbür olayın olasılığını değiştirmemesi anlamına geldiğini açıklamak;
3. olasılıkları pozitif olan ayrık olayların bağımsız olmadığını ispatlamak ve her iki türden örnekler vermek;
4. “$n$ denemede en az bir başarı” gibi bağımsız denemelerin olasılıklarını bulmak;
5. seri ya da paralel bağlı bağımsız parçalardan oluşan bir sistemin çalışma olasılığını bulmak.

## Başlamadan önce

Bölüm 7'den [[event-school|olaylar]], [[mutually-exclusive-events|ayrık]] olaylar ve tümleyen kuralı gerekir. Bölüm 8'den [[conditional-probability-school|koşullu olasılık]] $P(A \mid B)$ ve [[multiplication-rule-probability|çarpma kuralı]] gerekir. S13'ten [[trial]] fikri ve eşit sonuçlardan oluşan [[streak]] fikri gerekir.
