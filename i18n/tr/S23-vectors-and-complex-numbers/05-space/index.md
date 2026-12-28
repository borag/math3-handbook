---
title: Uzayda vektörler
source: content/S23-vectors-and-complex-numbers/05-space/index.md
source_hash: "ea99ebfd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir odanın derinliği 3 m, genişliği 6 m ve yüksekliği 2 m. Bir parti için, @fig:space-opening içindeki gibi, zeminin bir köşesinden tavanın karşı köşesine süs ışıkları için bir tel geriliyor. Tel kaç metre uzunluğunda olmalı? Zeminle kaç derecelik bir açı yapar? Zeminin haritasında tel, bir dikdörtgenin köşegeni boyunca uzanır. Ama tel aynı zamanda 2 m yükselir ve zeminin haritası bunu göstermez.

::: figure fig:space-opening {fig=s23-space-opening width=0.6}
Derinliği 3 m, genişliği 6 m, yüksekliği 2 m olan bir oda ve zeminin $P$ köşesinden tavanın karşı köşesi $Q$'ya gerilen bir tel.
:::

Odayı anlatmak için her nokta için üç sayıya ihtiyacımız var: ne kadar ileri, ne kadar yana ve ne kadar yukarı. Bu yüzden uzaydaki vektörlerin üç bileşeni vardır. Geri kalan her şey düzlemdeki gibi kalır: toplamlar, katlar, uzunluklar ve iç çarpımlar bir terim fazlasıyla aynı biçimde hesaplanır. Telin uzunluğu $\sqrt{3^2 + 6^2 + 2^2} = 7$ m'dir. Nedenini @sec:three-axes kısmında göreceksiniz.

Uzayda bazı şeyler yenidir. İki doğru paralel olmadan da birbirini kesmeyebilir ve $n_1 x + n_2 y + n_3 z = c$ denklemi bir doğruyu değil, bir düzlemi anlatır. Bu bölüm uzaydaki noktaları, uzunlukları, açıları, doğruları ve düzlemleri kapsar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. uzaydaki noktaların koordinatlarını vermek ve bir noktayı bir kutunun köşesi olarak çizmek;
2. uzayda bir vektörün uzunluğunu, iki nokta arasındaki uzaklığı ve iki vektör arasındaki açıyı hesaplamak;
3. uzayda bir doğrunun vektör denklemini yazmak ve iki doğrunun kesişip kesişmediğine, paralel olup olmadığına ya da aykırı olup olmadığına karar vermek;
4. bir normal vektörle bir düzlemin denklemini yazmak ve bir doğrunun düzlemi nerede kestiğini bulmak;
5. bir noktanın bir düzleme uzaklığını hesaplamak.

## Başlamadan önce

Bölüm 4'ün tamamını bilmeniz gerekir: bir doğrunun vektör denklemi, normal vektörler ve uzaklık formülü. Bölüm 2 ve 3'ten düzlemdeki bileşenleri, yer vektörlerini ve iç çarpımı bilmeniz gerekir. Geometriden Pisagor bağıntısını ve bir düzleme dik bir doğru fikrini bilmeniz gerekir.

::: note {for=teachers}
Öğrenciler uzaydaki noktaları düz bir sayfada görmekte zorlanır. @fig:space-box içindeki gibi noktanın çevresine çizilen bir kutu, üç eksenin çizimine göre daha çok yardımcı olur. Sınıfın bir köşesi üç ekseni hazır verir; sınıf, odadaki nesnelerin konumlarını ölçebilir. En sık görülen hata, düzlemdeki bilgileri kontrol etmeden uzaya taşımaktır. Birbirini kesmeyen iki doğru paralel olmak zorunda değildir (@pit:space-not-parallel). Birinci dereceden bir denklem bir doğru değil, bir düzlemdir (@pit:space-equation-is-plane). İspatlar Bölüm 3 ve 4'ün ispatlarını bir terim daha ekleyerek yineler, bu yüzden iyi bir tekrardır. Normal vektörü hemen veren vektörel çarpım A1 Doğrusal Cebir'e bırakılmıştır; burada normal vektör iki denklem çözülerek bulunur.
:::
