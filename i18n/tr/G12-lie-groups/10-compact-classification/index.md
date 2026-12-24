---
title: "Kompakt Lie gruplarının sınıflandırılması"
source: content/G12-lie-groups/10-compact-classification/index.md
source_hash: "1cdd6bd2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim kuaterniyon çiftlerini, yani $SU(2) \times SU(2)$ grubunu alın. Merkezinin yalnızca dört elemanı vardır, $(\pm1, \pm1)$, ve bu dördü, beş alt grubu olan bir grup oluşturur. Beş alt gruptan birine bölersek bir kompakt bağlantılı grup elde ederiz. Beş sonucun hepsinin Lie cebiri aynıdır ve bu cebirin boyutu $6$'dır. Öyleyse kaç farklı grup vardır? @fig:ccls-opening cevabı gösterir: dört tane vardır, çünkü beşinden ikisi birbirinin ayna görüntüsüdür.

::: figure fig:ccls-opening {fig=g12-ccls-opening width=1.0}
$SU(2) \times SU(2)$'nin merkezinin beş alt grubu ve bunlarla alınan bölüm grupları. Dolu noktalar alt grubun elemanlarıdır. İkinci ve üçüncü bölüm grubu, iki çarpanın yer değiştirmesiyle, izomorftur. Demek ki $SU(2) \times SU(2)$'nin Lie cebiri dört kompakt bağlantılı gruba aittir.
:::

Dört gruptan ikisi $SO(4)$ ve $SO(3) \times SU(2)$'dir. İkisinin de temel grubu $\mathbb{Z}/2$'dir ve merkezinin mertebesi $2$'dir, ama izomorf değildirler. Demek ki Lie cebiri, merkez ve temel grup birlikte grubu belirlemez. Onu ne belirler?

Bu bölümün cevabı bir kafesteki küçük bir veridir. Bir $T$ maksimal simidinin bir karakterler kafesi ve bir kapalı tek parametreli alt gruplar kafesi vardır. Birincisinde kökler, ikincisinde eş kökler bulunur. Bu iki kafes, sonlu kümeleriyle birlikte, $G$'nin kök verisidir. Kök verisinin bir kompakt bağlantılı grubu belirlediğini ve her kök verisinin ortaya çıktığını ispatlarız. İstisnai tiplerin dördü için bunun ikinci parçası, A9'un ispatsız verdiği bir Serre teoremine dayanır. Demek ki diyagramların ve kafeslerin bir listesi bütün kompakt bağlantılı grupları betimler.

Kısım 10.2, bir kompakt bağlantılı grubun, bir simit ile basit parçaların çarpımının sonlu bir gruba bölümü olduğunu gösterir. Kısım 10.3 temel grubu ve merkezi kafeslerden okur. Kısım 10.4 her yarı basit karmaşık Lie cebiri için bir kompakt form kurar. Kısım 10.5 ve 10.6 kök verisini tanımlar ve sınıflandırmayı ispatlar. Kısım 10.7 basit grupların tablosunu verir. Kısım 10.8 bir istisnai grubu elle kurar: $G_2$, oktonyonların, yani bir çarpmayla birlikte $\mathbb{R}^8$'in simetrilerinin grubudur. Kısım 10.9'da bir bilgisayar bir grubun değişmezlerini grubun tam sayılarından bulur.

Bölüm 11, kompakt olmayan grupları incelemek için Kısım 10.4'ün kompakt formunu kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kompakt bağlantılı grubu, bir simit ile basit bağlantılı bir grubun çarpımının sonlu bir gruba bölümü olarak yazmak;
- temel grubu ve merkezi köklerden ve eş köklerden hesaplamak;
- Lie cebiri verilen bütün kompakt bağlantılı grupları listelemek;
- yarı basit bir karmaşık Lie cebirinin kompakt formunu bulmak;
- iki grubun izomorf olup olmadığına kök verileriyle karar vermek ve bir kök verisinin dualini bulmak;
- oktonyonları çarpmak ve simetri gruplarının boyutunun neden $14$ olduğunu açıklamak.

## Ön koşullar

Bölüm 1-6, 8 ve 9. A9, Bölüm 4'ten: Killing formu. A9, Bölüm 6-9'dan: kökler, kök sistemleri, Weyl grupları ve Dynkin diyagramları. A9, Bölüm 11'den: ağırlık kafesi. G5, Bölüm 4'ten: örtü uzayları. A4, Bölüm 9'dan: Smith normal formu.
