---
title: Notlar
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/notes.md
source_hash: "54adac33"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kısım 1'deki üçüncü dereceden denklemin hikâyesi MacTutor biyografilerini izler [@oconnor2005; @oconnor1998]. Cardano'nun 1545 tarihli Ars Magna kitabında negatif sayıların kareköklerini içeren bir hesap zaten vardır. Cardano, toplamı 10 ve çarpımı 40 olan iki sayı sordu. $5 + \sqrt{-15}$ ve $5 - \sqrt{-15}$ sayılarını buldu ve bunları çarparak $25 - (-15) = 40$ elde etti. Bunun işe yaramayacak kadar ince bir şey olduğunu yazdı [@oconnor1998].

Rafael Bombelli 1526'da Bologna'da doğdu. Mühendis olarak çalıştı ve uzun yıllar orta İtalya'daki Val di Chiana bataklıklarının kurutulmasında görev aldı [@oconnor2000d]. Bu işe ara verdiği bir dönemde Cebir adlı kitabını yazdı. Matematik eğitimi az olan okuyucuların izleyebileceği açık bir kitap istiyordu. Daha sonra Diofantos'un Arithmetica adlı eserini buldu. Cebir'in üçüncü kitabındaki 272 problemin 143'ü bu eserden gelir. Cebir'in ilk üç kitabı 1572'de, Bombelli'nin muhtemelen öldüğü yıl yayımlandı [@oconnor2000d].

Bombelli'den sonra iki yüzyıl boyunca birçok matematikçi karmaşık sayıları hesaplarda kullandı ama onlara güvenmedi. $\sqrt{-1}$ için kullanılan $i$ harfi Leonhard Euler'e dayanır [@nahin2010]. Bölüm 7'nin Notlar kısmı karmaşık sayıların nasıl bir resim kazandığını anlatır.

## Buradan nereye

Bölüm 7, her $a + bi$ karmaşık sayısını bir düzlemin $(a, b)$ noktası olarak çizer. @prop:cx-conj-rules önermesindeki $z\overline{z} = a^2 + b^2$ gerçek sayısı, 0'dan $z$'ye olan uzaklığın karesi olur ve eşlenik bir yansıma olur. Bölüm 8, çarpmanın düzlemi döndürdüğünü ve uzattığını gösterir. Bölüm 9, $(1 + i)^8$ gibi kuvvetleri De Moivre formülüyle hesaplar, Bölüm 10 ise $z^n = 1$ denklemini çözer. Bölüm 11, derecesi en az 1 olan her polinom denkleminin bir karmaşık çözümü olduğunu söyler, bu yüzden $\mathbb{C}$'den sonra yeni sayılara gerek kalmaz.

Bu kitabın Lean kütüphanesinde bir karmaşık sayı, @rem:cx-pairs açıklamasındaki gibi, bir gerçek kısmı ve bir sanal kısmı olan bir gerçek sayı çiftidir ve $i$ sayısı `Complex.I` sayısıdır.

## Başka kitaplar

Nahin [@nahin2010, Bölüm 1], üçüncü dereceden denklemin ve Bombelli'nin hikâyesini daha ayrıntılı anlatır. Stillwell [@stillwell2010, Bölüm 14], karmaşık sayıların ilk kullanımlarını cebir tarihi içine yerleştirir. Needham [@needham2023, Bölüm 1] aynı tarihle başlar ve hemen resimlere geçer. Andreescu ve Andrica [@andreescu2005, Bölüm 1], matematik yarışmaları düzeyinde, cebirsel biçim üzerine çok sayıda problem verir. Rusczyk [@rusczyk2009], karmaşık sayılarla işlemler ve ikinci dereceden denklemler üzerine daha çok alıştırma sunar.
