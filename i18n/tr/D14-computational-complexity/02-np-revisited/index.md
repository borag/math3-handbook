---
title: P, NP ve NP-tamlık yeniden
source: content/D14-computational-complexity/02-np-revisited/index.md
source_hash: "b6d7787d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$10\,403$ sayısını bölen ve $1 < d \leq 100$ koşulunu sağlayan bir $d$ sayısı var mıdır? Hepsini deneyebilirsiniz. Ama hayır cevabının kısa bir ispatı vardır: $10\,403 = 101 \cdot 103$ ve her iki çarpan da asaldır. $600$ basamaklı bir sayı ve $290$ basamaklı bir $d$ sınırı için böyle bir ispat yine kısadır, ama onu bulmanın hızlı bir yolunu kimse bilmiyor. Demek ki bu sorunun her iki cevap için de kısa ispatları vardır. Formüllerin sağlanabilirliği için ise yalnızca evet cevabının kısa ispatları bilinmektedir. @fig:npcr-between böyle soruların nerede durduğunu gösteriyor.

::: figure fig:npcr-between {fig=d14-npcr-between width=0.8}
$\mathrm{NP} \neq \mathrm{coNP}$ varsayımı altında çizilmiş $\mathrm{NP}$ sınıfı. Çarpanlara ayırmanın ve çizge izomorfizmasının $\mathrm{P}$ içinde ya da NP-tam olduğu bilinmemektedir ve çizge izomorfizması için hayır cevabının kısa ispatları bilinmemektedir.
:::

Bu bölüm $\mathrm{NP}$ içinde başka neler olabileceğini sorar. $\mathrm{P} \neq \mathrm{NP}$ ise iki parçanın arasında ne vardır? NP-tam kümelerin hepsi birbirine benzer mi? İçlerinden birinin az sayıda kelimesi olabilir mi? Ve bir makinenin kabul ettiğini söyleyen formül ne kadar kısadır?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $T$ adımlık bir çalışmayı, her kabul eden yol için tek bir sağlayan atama olacak şekilde, $O(T \log T)$ tümceli bir formül olarak yazmak;
- $\mathrm{NP}$ içindeki çetele kümelerini üstel zamanla karşılaştırmak;
- $\mathrm{P} \neq \mathrm{NP}$ ise, $\mathrm{NP}$ içinde olan ama ne $\mathrm{P}$ içinde ne de NP-tam olan bir küme kurmak;
- doldurulabilir NP-tam kümelerin, kelimelerin yeniden adlandırılması farkıyla aynı olduğunu göstermek;
- $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir seyrek kümenin NP-zor olmadığını ispatlamak;
- sağlanabilir formülleri neredeyse başka herhangi bir program kadar hızlı çözen bir programı betimlemek;
- bir asal sayı için sertifika vermek ve her zaman bir çözümü olan bir arama probleminin neden büyük olasılıkla NP-zor olmadığını söylemek.

## Ön koşullar

Bölüm 1'den çok şeritli makinelere (@sec:tihi-machines), saatlere (@sec:tihi-clocks), bölgelerle yapılan simülasyona (@sec:tihi-universal) ve nondeterministik zamana (@sec:tihi-ntime) ihtiyacınız vardır. D12'den Bölüm 11 ve 12'ye, F1'den de Schröder-Bernstein teoremine (Bölüm 10) ve bir asal modülüne göre aritmetiğe (Bölüm 9) ihtiyacınız vardır.
