---
title: "Küme sistemleri: Sperner, Erdős-Ko-Rado ve Kruskal-Katona"
source: content/D7-extremal-combinatorics/06-set-systems/index.md
source_hash: "876fe6d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört elemanlı bir kümenin kaç alt kümesini, seçilen hiçbir küme seçilen bir başkasını içermeyecek şekilde seçebilirsiniz? Altı ikili iyi bir seçimdir. @fig:sset-opening 16 alt kümenin hepsini beş düzeyde gösteriyor ve ikililer ortadaki düzeydir. Küçük ve büyük kümelerin akıllıca bir karışımı daha iyisini yapabilir mi?

::: figure fig:sset-opening {fig=d7-sset-opening width=1}
$\{1, 2, 3, 4\}$ kümesinin 16 alt kümesi, 0 ile 4 arasındaki her büyüklük için bir düzey. Üstteki kümenin bir elemanı fazla olduğunda bir çizgi iki kümeyi birleştirir. Düzeylerde $1, 4, 6, 4, 1$ küme vardır. İşaretli altı ikili, hiçbir kümenin bir başkasını içermediği en büyük ailelerden biridir.
:::

Bu, küme aileleri hakkındaki üç sorudan ilkidir. Her birinde bir kural aileyi sınırlar ve ailenin ne kadar büyük olabileceğini sorarız. İkinci kural, herhangi iki kümenin ortak bir elemanı olmasıdır. Üçüncü soru yönü tersine çevirir. Büyüklüğü $k$ olan $m$ kümeden oluşan bir aile, büyüklüğü $k - 1$ olan birçok kümeyi örter. Bunlar en az kaç tane olabilir?

Üç sorunun da taban kümesinin her büyüklüğü için kesin cevapları vardır ve en iyi aileleri betimlemek kolaydır. İspatlar, yeniden karşılaşacağınız üç araç kullanır. Birincisi, zincirler ya da çemberler boyunca iki yoldan saymadır. İkincisi, bütün alt kümelerin zincirlere bir bölüntüsüdür. Üçüncüsü sıkıştırmadır: bir aileyi basit bir biçim alana kadar adım adım değiştiririz ve hiçbir adım onu kötüleştirmez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- içinde kapsama bulunmayan bir aileyi LYM eşitsizliğiyle sınırlamak ve hangi ailelerin en büyük olduğunu söylemek;
- $[n]$ kümesinin bütün alt kümelerini simetrik zincirlere ayırmak ve böyle bir bölüntüyü birbirine yakın duran toplamları saymak için kullanmak;
- Erdős, Ko ve Rado'nun teoremini bir çemberle ispatlamak ve ortak elemanı olmayan en büyük aileyi bulmak;
- Kruskal ve Katona'nın teoremini sıkıştırmalarla ispatlamak ve $m$ kümenin en küçük gölgesini $m$'nin kaskat gösteriminden okumak;
- büyük bir ailede parçalanan bir küme bulmak ve küpün bir köşe kümesinin içindeki ayrıtları sınırlamak;
- kümeleri bitler üzerinde birkaç işlemle kolleksikografik sırada listelemek.

## Ön koşullar

D1'den binom katsayılarına ve iki yoldan saymaya, F1'den [[power-set|kuvvet kümeleri]] kavramına ihtiyacınız var. D4 Bölüm 1'den küme ikilileri için eşitsizliğe (@eq:fmm-lym) ihtiyacınız var; bu eşitsizlik @sec:sset-sperner kısmında ikinci bir ispat verir. D4 Bölüm 8'den [[down-set|aşağı kümeler]] kavramına ve kesişen ailelerin birleşimleri üzerine bir sonuca (@prop:corr-kleitman-union) ihtiyacınız var. Bir alıştırma D3'teki oran sınırını (@thm:gmx-ratio-bound) kullanır. Bu cildin başka hiçbir bölümü gerekmez. Bölüm 7 ve Bölüm 8 bu bölümün sonuçlarını kullanır.
