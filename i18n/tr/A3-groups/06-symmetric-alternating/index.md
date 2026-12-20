---
title: Simetrik ve alterne gruplar
source: content/A3-groups/06-symmetric-alternating/index.md
source_hash: "0932ffaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On beş bulmacasında 4'e 4'lük bir kutuda numaralı on beş taş ve bir boş hücre vardır. Bir hamle, bir taşı boş hücreye kaydırır. @fig:alt-opening içindeki sol tahtaya, sıralı tahtadan hamlelerle ulaşılabilir. Sağ tahta, sıralı tahtadan yalnızca 14 ile 15'in yer değiştirmesiyle ayrılır ve hiçbir hamle dizisi ona ulaştırmaz. Nedeni bir permütasyonun işaretidir: boş hücreyi başlangıç yerine getiren her hamle dizisi taşların çift bir permütasyonunu oluşturur, iki taşın yer değiştirmesi ise tektir.

::: figure fig:alt-opening {fig=a3-alt-opening width=0.8}
On beş bulmacasının, boş hücresi yerinde olan iki tahtası. Sol tahtaya sıralı tahtadan ulaşılabilir. 14 ile 15 taşları yer değiştirmiş olan sağ tahtaya ulaşılamaz.
:::

$n$ noktanın çift permütasyonları, $S_n$ içinde indeksi 2 olan bir alt grup olan alterne grup $A_n$'yi oluşturur. Bu bölüm, $S_n$ ve $A_n$ gruplarını elemanlarının devirleri üzerinden inceler. Devirler eşlenik sınıflarını, işareti ve mertebeyi belirler. Ayrıca $n \geq 5$ için $A_n$ grubunun $\{e\}$ ve kendisi dışında normal alt grubu olmadığının ispatını verirler. Bu basit gruplar, sonlu grupların yapı taşlarının ilk sonsuz ailesidir. Bölüm, bir permütasyon grubunun mertebesini üreteçlerinden hesaplayan Schreier-Sims algoritmasıyla biter. Kısa bir program, Rubik küpünün grubunun yaklaşık $4.3 \cdot 10^{19}$ olan mertebesini bir saniyede bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir permütasyonu ayrık devirlerin çarpımı olarak yazmak, mertebesini ve işaretini okumak;
- iki permütasyonun eşlenik olup olmadığına karar vermek ve $S_n$ içindeki bir sınıfın eleman sayısını bulmak;
- bir permütasyonu transpozisyonların ya da komşu transpozisyonların çarpımı olarak yazmak;
- $A_n$ grubunun sınıflarını bulmak ve $S_n$ sınıflarından hangilerinin bölündüğüne karar vermek;
- bir bulmaca konumuna ulaşılamayacağını göstermek için işareti kullanmak;
- $A_5$ ve $n \geq 5$ için $A_n$ gruplarının basit olduğunu ispatlamak ve $S_n$ grubunun normal alt gruplarını bulmak;
- Schreier-Sims algoritmasıyla bir sabitleyen zinciri kurmak ve onunla bir grubun mertebesini bulmak ve üyeliği test etmek.

## Ön koşullar

A1'den [[permutation-sign|permütasyonun işareti]] ve inversiyonlarını bilmeniz gerekir (Bölüm 7). 1 ile 4 arasındaki bölümlerden [[symmetric-group|simetrik gruplar]], [[order-of-element|elemanın mertebesi]], [[normal-subgroup|normal alt gruplar]], [[group-kernel|çekirdekler]], birinci izomorfizma teoremi, [[conjugate-element|eşleme]] ve [[centralizer|merkezleyenler]], [[orbit|yörüngeler]] ve [[stabilizer|sabitleyenler]] ile yörünge-sabitleyen teoremi gerekir.
