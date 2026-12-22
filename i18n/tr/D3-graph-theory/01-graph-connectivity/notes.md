---
title: Notlar
source: content/D3-graph-theory/01-graph-connectivity/notes.md
source_hash: "d77e2777"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

K. Menger teoremini 1927'de, eğriler teorisinde bir lemma olarak ispatladı [@menger1927]. İspatı iki parçalı çizgeler durumunu doğru kabul ediyordu. Bu durumu D. Kőnig 1931'de ispatladı [@konig1931]. H. Whitney 1932'de $\kappa \le \kappa' \le \delta$ eşitsizliğini ve Menger teoreminin $k$-bağlantılı çizgeler için biçimini ispatladı [@whitney1932]. Aynı yılın bir başka makalesinde 2-bağlantılı çizgeleri kulak ayrışımlarıyla tanımladı. H. E. Robbins 1939'da, güçlü yönlendirmesi olan çizgelerin köprüsüz bağlantılı çizgeler olduğunu ispatladı [@robbins1939]. G. A. Dirac 1960'ta, $k$-bağlantılı bir çizgenin herhangi $k$ köşesinin ortak bir döngü üzerinde bulunduğunu ispatladı [@dirac1960].

W. T. Tutte tekerlek teoremini 1961'de ispatladı [@tutte1961]. R. Halin 1969'da, minimal $k$-bağlantılı bir çizgede derecesi $k$ olan köşeyi buldu [@halin1969]. W. Mader 1972'de, büyük bir ortalama derecenin yüksek bağlantılılığa sahip bir alt çizgeyi zorunlu kıldığını ispatladı [@mader1972]. Aynı yıl R. E. Tarjan, derinlik öncelikli aramanın düşük noktalarını kullanarak blokları doğrusal zamanda buldu [@tarjan1972]. C. Thomassen 1980'de daraltılabilir ayrıtlar lemmasını ispatladı ve onu Kuratowski teoreminin kısa bir ispatı için kullandı [@thomassen1980]. F. Göring, Menger teoreminin kısa ispatını 2000'de verdi [@goring2000].

## Buradan nereye

Bölüm 2, @sec:kcon-ears içindeki yöntemle, faktör-kritik çizgeleri ayrıt sayısı tek sayı olan kulaklardan kurar. Bölüm 9 Robbins teoremini yeniden ispatlar. C7 Kombinatoryal Optimizasyon cildi en büyük akış en küçük kesim teoremini ispatlar ve @sec:kcon-directed içindeki artırıcı yollar, onun birim kapasiteli durumudur. Bölüm 12, Thomassen'in Kuratowski teoremi ispatı için @thm:kcon-contractible-edge teoremini kullanır. D10, minörler ve ağaç ayrışımlarıyla devam eder.

## Başka kitaplar

[@diestel2017, Bölüm 3] bu bölümün çoğunu, Göring'in ispatıyla birlikte, daha derinlemesine ele alır. [@west2001, Bölüm 4] daha yavaş ilerler ve $\kappa$ ile $\kappa'$ üzerine çok sayıda alıştırma içerir. [@bondy2008, Bölüm 5] blokları ve kulak ayrışımlarını, [@bondy2008, Bölüm 9] ise Menger teoremini ve onun biçimlerini işler.
