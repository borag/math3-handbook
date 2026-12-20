---
title: İyi sıralamalar ve ordinaller
source: content/F3-set-theory/03-well-orders-ordinals/index.md
source_hash: "d189fd66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir kümenin elemanlarını sayarsanız onları bir sıraya dizersiniz: bir birinci, bir ikinci ve en sondakine kadar böyle gider. Ulaştığınız sayı, saydığınız sıraya bağlı değildir. Sonsuz kümelerde sıra önemlidir. Doğal sayıları olağan biçimde bir sıraya dizebilirsiniz ya da 0'ı geride tutup diğerlerinin hepsinden sonra koyabilirsiniz. Bu iki sıranın biçimi farklıdır. Birinci sıranın son elemanı yoktur, ikincinin vardır. @fig:wo-opening içindeki resim bu türden dört sırayı gösterir.

::: figure fig:wo-opening {fig=f3-wo-opening width=0.95}
$[0, 1]$ aralığında nokta sıraları olarak çizilmiş dört iyi sıralama. $\omega$ sırası doğal sayılardır ve sağ uca doğru sıklaşır. $\omega + 1$ sırasında hepsinden sonra bir nokta daha vardır. $\omega \cdot 2$ sırasında $\omega$'nın iki kopyası art arda gelir. $\omega^2$ sırasında her doğal sayı için $\omega$'nın bir kopyası vardır ve kopyalar sağ uca doğru sıklaşır.
:::

Resimdeki sıralar iyi sıralamalardır: bir sıranın boş olmayan her parçasının bir ilk elemanı vardır. Bu bölüm, iyi sıralamaların sayılar gibi karşılaştırılabildiğini gösterir. İki iyi sıralamadan biri, ya diğeriyle aynı biçimdedir ya da diğerinin erken duran bir parçasıyla aynı biçimdedir. Sonra her biçime bir küme verir: o biçimin ordinali. Bu, $n$ doğal sayısının $\{0, 1, \dots, n - 1\}$ kümesi olmasına benzer. Ordinaller doğal sayıları $\omega$'nın ötesine sürdürür ve sonu olmayan bir doğru oluşturur. Bu doğru bir küme olamayacak kadar uzundur ve bu, Burali-Forti paradoksudur. Son kısımlar sayılabilir ordinallerin birçoğunu rasyonel sayı kümeleri olarak yerleştirir ve bunları Lean'de gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğrusal sıralamanın iyi sıralama olup olmadığına elle ve @alg:wo-check ile karar vermek;
- bir iyi sıralamanın kendi içine artan bir dönüşümünün hiçbir zaman aşağı inmediğini ispatlamak ve sonuçlarını çıkarmak;
- iki iyi sıralamadan birinin diğeriyle ya da onun bir başlangıç dilimiyle izomorf olduğunu ispatlamak;
- von Neumann ordinallerini tanımlamak ve onların $\in$ ile doğrusal sıralandığını ispatlamak;
- bir iyi sıralamanın sıra tipini bulmak, ardıl ordinalleri limit ordinallerden ayırmak;
- bütün ordinallerin kümesinin neden olmadığını açıklamak;
- $\omega^2$ gibi sayılabilir bir ordinali $\mathbb{Q}$ içine yerleştirmek;
- Mathlib'in `IsWellOrder`, `Ordinal.type`, `Ordinal.typein` ve `not_small_ordinal` ifadelerini okumak.

## Ön koşullar

F1, Bölüm 6'daki sıralamaları (@def:partial-order, @def:total-order), F1, Bölüm 7'deki en küçük elemanı ve iyi sıralama ilkesini (@def:least-element, @thm:well-ordering) ve F1, Bölüm 10'daki sayılabilir kümeleri bilmeniz gerekir. Bu kitaptan, Bölüm 1'deki ayırma, birleşim ve değiştirme aksiyomlarına ve Bölüm 2'deki küme olarak doğal sayılara ihtiyacınız var: $0 = \varnothing$, $n + 1 = n \cup \{n\}$ ve $\omega$ kümesi. Kısım 3.8, F1, Bölüm 12'deki Lean'i kullanır.
