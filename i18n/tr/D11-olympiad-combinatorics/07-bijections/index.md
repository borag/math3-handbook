---
title: Birebir eşlemeler ve kombinatoryal özdeşlikler
source: content/D11-olympiad-combinatorics/07-bijections/index.md
source_hash: "3e786b34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:bij-opening içindeki resmin solunda görüldüğü gibi, bir altıgeni birbirini kesmeyen üç köşegenle dört üçgene bölün. Her üçgenin içine bir nokta koyun ve bir kenarı paylaşan iki üçgenin noktalarını birleştirin. Taban kenarındaki üçgen köktür ve her üçgenin üstünde en çok iki komşusu vardır: biri sol kenarının öbür yanında, biri sağ kenarının öbür yanında. Böylece noktalar bir ikili ağaç oluşturur ve ağaç ortada yeniden çizilmiştir. Sağda aynı ağacın, D1 Bölüm 7'den tanıdığınız Dyck yolu var. Üç nesnenin her biri öbür ikisini geri verir, bu yüzden üç ailenin büyüklüğü aynıdır.

::: figure fig:bij-opening {fig=d11-bij-opening}
Üç biçimde tek bir nesne. Solda: köşeleri 0'dan 5'e numaralı bir altıgenin üçgenlemesi ve üçgenlerin dual ağacı, kökü tabandaki üçgendedir. Ortada: dört düğümlü aynı ikili ağaç. Sağda: $w(T) = U \, w(L) \, D \, w(R)$ kuralıyla elde edilen Dyck yolu $UUDUDDUD$.
:::

Birebir eşleme, iki kümenin aynı büyüklükte olduğunu ispatlar ve çoğu zaman nedenini de açıklar. Bir olimpiyat probleminde eşleme nadiren verilir. Onu sizin bulmanız gerekir ve aramanın birkaç standart hamlesi vardır. Bir nesneyi doğal bir yerden kesin, örneğin bir yolun ilk dönüş noktasından. Onu döndürün ve tek iyi döndürmeyi seçin. Ters işaretli nesneleri eşleştirin, böylece ikililer birbirini götürsün. Ya da çok nesneyi tek nesneye gönderin ve her birine kaç nesne gittiğini sayın.

Kısım 1, eşleme yoluyla ispatı hatırlatır ve IMO 2008'deki lambaları $2^{k-n}$'ye 1 olan bir dönüşümle çözer. Kısım 2, Catalan ailelerini doğrudan birbirine bağlar ve bir dizinin iyi döndürmelerini sayan devir lemmasını ispatlar. Kısım 3, alterne toplamları involüsyonlarla sayılara çevirir ve düzensiz sıralamalar hakkında iki ispat verir. Kısım 4, bölüntüler üzerine Glaisher teoremini ve Euler'in beşgen sayı teoreminin Franklin ispatını verir. Kısım 5, birebir eşleme olmayan dönüşümleri kullanır: IMO 1989'daki permütasyonlar için bir birebir fonksiyon ve IMO 1995'teki alt kümeler için bir kaydırma.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki kümenin aynı büyüklükte olduğunu bir eşlemeyle ispatlamak ve kontrol etmek için ters dönüşümü bulmak;
- IMO 2008, Problem 5'teki lambalarda olduğu gibi, $k$'ye 1 olan bir dönüşümle saymak;
- Dyck yolları, ikili ağaçlar, parantezlemeler ve üçgenlemeler arasında geçiş yapmak ve devir lemmasıyla bir dizinin iyi döndürmelerini saymak;
- ters işaretli nesneleri eşleyen bir involüsyonla alterne bir toplamı hesaplamak ve düzensiz sıralamaları bu yolla saymak;
- bölüntü özdeşliklerini Glaisher dönüşümüyle ve Ferrers diyagramları üzerindeki Franklin hamlesiyle ispatlamak;
- bir eşitsizliği bir birebir fonksiyonla ispatlamak ve bir kümeyi, IMO 1989, Problem 6 ve IMO 1995, Problem 6'daki gibi, bir kaydırmanın yörüngelerine ayırmak.

## Ön koşullar

D1 Bölüm 1'deki [[bijective-proof|eşleme yoluyla ispat]] ve [[double-counting|iki yoldan sayma]], ayrıca F1 Bölüm 7'deki [[binomial-coefficient|binom katsayıları]] gerekir. Kısım 2, D1 Bölüm 3 ve 7'deki [[catalan-number|Catalan sayılarını]], [[lattice-path|kafes yollarını]] ve [[ballot-problem|oy sayımı problemini]], ayrıca Bölüm 5'teki toplamı 1 olan diziler için devir lemmasını kullanır. Kısım 3, D1 Bölüm 2 ve 5'teki [[permutation|permütasyonları]], [[derangement|düzensiz sıralamaları]] ve [[inclusion-exclusion|içerme ve dışlama ilkesini]] kullanır. Kısım 4, D1 Bölüm 7 ve 8'deki [[integer-partition|tam sayı bölüntülerini]] ve [[conjugate-partition|eşlenik bölüntüyü]] kullanır.
