---
title: "Bağlantı: tek şerit ve düzenli diller"
source: content/D14-computational-complexity/01-time-hierarchy/09-tihi-link-regular.md
source_hash: "c8ea67db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım D2 Kombinatorik okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Tek şeritte az zaman {#sec:tihi-link-one-tape link=D2}

D2 Kombinatorik, kelimeleri [[finite-automaton|sonlu otomat]]larla sayar (@def:tfm-automaton). Böyle bir makine girdisini soldan sağa bir kez okur ve durumlarından başka belleği yoktur. Sonlu otomatların karar verdiği kümeler [[regular-language|düzenli dil]]lerdir. Bir otomat $n$ adıma ihtiyaç duyar. Tek şeritli bir makine biraz daha fazla zamanda ne yapabilir?

J. Hartmanis'in 1968'de ispatladığı gibi, daha fazlasını yapamaz [@hartmanis1968]. @exr:tihi-crossing bir ispatı adım adım yaptırır.

::: theorem thm:tihi-regular (Tek şeritte az zaman) {lean="none: Mathlib has no time classes"}
Girdinin üzerinde yazılı olduğu tek bir şeridi olan bir makine $A$'ya $o(n \log n)$ zamanda karar veriyorsa, $A$ bir düzenli dildir.
:::

İki hücre arasındaki bir sınırdaki *geçiş dizisi*, kafanın bu sınırı geçtiği anlardaki durumların zaman sırasına göre listesidir. F5, palindromlar için verdiği alt sınırda bu listeleri kullandı. Bir kelimenin iki sınırındaki geçiş dizileri eşitse, aralarındaki parçayı kesip çıkarabiliriz ve makine bunu fark etmez.

Zaman, bütün geçiş dizilerinin uzunluklarının toplamıdır. Bu toplam $o(n \log n)$ ise dizilerin birçoğu o kadar kısadır ki bir dizi tekrar tekrar ortaya çıkar. Böyle kesmeler o zaman bütün geçiş dizilerinin uzunluğunun sınırlı olduğunu gösterir ve bir sonlu otomat $A$'ya karar verebilir.

Sınır keskindir. $\{ 0^k 1^k : k \geq 0 \}$ kümesi düzenli değildir, ama tek şeritli bir makine ona $O(n \log n)$ zamanda karar verir. Makine hiçbir $0$'ın bir $1$'den sonra gelmediğini kontrol eder, sonra kelimenin üzerinden tekrar tekrar geçer. Her geçişte kalan sıfırların sayısı ile kalan birlerin sayısının paritelerini karşılaştırır ve her ikinci $0$'ı ve her ikinci $1$'i siler. Yaklaşık $\log n$ geçişten sonra geriye hiçbir şey kalmaz. İki sayı ancak ve ancak bütün pariteler uyuştuysa eşitti.

İkinci bir şeritle bu yanlıştır. @sec:tihi-opening kısmındaki Pal2 makinesi palindromlara $3n + 4$ adımda karar verir ve palindromlar bir düzenli dil değildir.

::: check chk:tihi-link-one-tape
1. Tek şeritli bir makine düzenli olmayan bir kümeye karar veriyor. Makinenin $T(n)$ zamanı hakkında ne biliyoruz?
2. Bir geçiş, her türden harflerin, birincisinden başlayarak, her ikincisini siliyorsa, $\{ 0^k 1^k : k \geq 0 \}$ için verilen makine $0^5 1^5$ üzerinde kaç geçişe ihtiyaç duyar?
:::
