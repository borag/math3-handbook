---
title: "Ağaçlar ve tablolar: iki aşama"
source: content/S13-data-and-chance/09-trees-tables/index.md
source_hash: "e83f340a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okul şenliğinde Mai bir madenî para atıyor, sonra üç eşit parçalı bir çarkı çeviriyor: kırmızı, mavi ve yeşil. Tura ve kırmızı gelirse ödül kazanıyor. Leo şöyle diyor: “İki şeyin olması gerekiyor: $\tfrac{1}{2}$ ile tura ve $\tfrac{1}{3}$ ile kırmızı. O hâlde olasılık $\tfrac{1}{2} + \tfrac{1}{3} = \tfrac{5}{6}$.” Bu doğru olamaz: iki şey için verilen bir ödülü kazanmak, tek şey için verilen bir ödülü kazanmaktan daha zordur. @fig:tre-opening bütün çıktıları iki yolla listeliyor.

::: figure fig:tre-opening {fig=s13-tre-opening width=0.95}
Bir madenî para (T ya da Y) ve bir çark (R, B ya da G). (a) Her çıktı için bir hücresi olan bir tablo. (b) Her çıktı için bir yolu olan bir ağaç. İkisi de aynı altı çıktıyı gösterir.
:::

Eş olasılıklı altı çıktı var ve yalnızca TR kazandırıyor, bu yüzden olasılık $\tfrac{1}{6}$'dir. $\tfrac{1}{6} = \tfrac{1}{2} \times \tfrac{1}{3}$ olduğuna dikkat edin: olasılıklar toplanmaz, çarpılır. Bu bölümde iki ve üç aşamalı deneylerin çıktılarını tablolarla ve ağaçlarla listeleyeceğiz. Çıktıları saymak için çarpma kuralını ispatlayacağız ve üç aşamalı bir olasılığı bir deneyle kontrol edeceğiz.

::: note {for=teachers}
Bu bölüm aşamalı deneyler hakkındadır. İlk kısım iki aşama için bir çıktı tablosu kurar ve onu iki zar ve çarklar için kullanır. İkinci kısım ağaç şemaları çizer. Ağaç şemaları, bir torbadan geri koymadan iki sayı pulu çekmekte olduğu gibi, ikinci aşama birinciye bağlı olduğunda da işe yarar. Üçüncü kısım, çıktıları saymak için çarpma kuralını ve eş olasılıklı ikililer için olasılıkların çarpımını ispatlar. Son kısım kuralı üç aşamaya genişletir ve üç madenî paranın olasılıklarını bir sınıfın deneyiyle kontrol eder; bu kontrol bölümün dönüm noktası becerisidir. Sık görülen hatalar, çarpılması gereken olasılıkları toplamak ve (1, 2) ile (2, 1) ikililerini tek çıktı saymaktır. Öğrenciler ayrıca torbadan çıkarılan bir pulun artık torbada olmadığını unutur ve 0, 1, 2 ve 3 tura gelmesini eş olasılıklı sayar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki aşamalı bir deneyin çıktılarını bir tabloda listelemek ve olasılıkları bu tablodan bulmak;
- iki ya da üç aşama için, geri koyarak ve geri koymadan, bir ağaç şeması çizmek;
- aşamaların çıktılarını çarpma kuralıyla saymak ve eş olasılıklı aşamaların olasılıklarını çarpmak;
- üç madenî parayla tura sayılarının olasılıklarını bulmak;
- bir ağaçtan bulunan bir olasılığı bir deneyin bağıl sıklıklarıyla kontrol etmek.

## Başlamadan önce

Bölüm 7'den [[equally-likely-outcomes|eş olasılıklı çıktılar]] için [[probability-of-event|olasılık]] kavramını, [[complementary-event|tümleyen olay]]ı ve iki zarın 36 ikilisini bilmeniz gerekir. Bölüm 8'den [[relative-frequency|bağıl sıklık]], [[experimental-probability|deneysel olasılık]] ve rastgele rakamlarla [[simulation|simülasyon]] konularını bilmeniz gerekir. S5'ten kesirleri çarpmayı bilmeniz gerekir.
