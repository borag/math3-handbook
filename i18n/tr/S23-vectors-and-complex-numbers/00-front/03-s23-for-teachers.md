---
title: Öğretmenler için bir not
source: content/S23-vectors-and-complex-numbers/00-front/03-s23-for-teachers.md
source_hash: "8ff6980c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitap 11 ve 12. sınıf öğrencileri içindir. Bir ders programını adım adım izlemez; ileri düzey ve üniversiteye hazırlık için okulun ötesine geçer. S19'daki trigonometriyi ve S20'deki dizileri ve tümevarımı bildiğinizi varsayar. S24 Önkalkülüs kitabına ve doğrusal cebir, geometri ve analiz alanındaki ilk üniversite derslerine hazırlar. Öğrenciler metni kendi başlarına okur. İspatlar eksiksizdir ve alıştırmalar doğrudan kullanımdan zor problemlere kadar gider.

## Kitap ne öğretiyor

Kitap iki fikir kurar. Vektör, büyüklüğü ve yönü olan bir niceliktir ve okları uç uca koyarak toplanır. Karmaşık sayı, düzlemin bir noktasıdır. Vektör gibi toplanır, ayrıca çarpılır. Bölüm 1-5, vektörleri düzlemin hareketlerinden kurar, sonra onlara bileşenleri, iç çarpımı, doğruların ve düzlemlerin denklemlerini verir. Bölüm 6-11, karmaşık sayıları $i^2 = -1$ denkleminden kurar, onları düzleme yerleştirir ve bir çarpımın döndürüp uzattığını gösterir. De Moivre formülü ve birim kökler bu resimden çıkar.

İki sonuç en çok yükü taşır. Birincisi, Bölüm 3'teki $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$ formülüdür. Bileşenlerin cebirini uzunlukların ve açıların geometrisine bağlar ve kitap bunu kosinüs teoreminden ispatlar. İkincisi, Bölüm 8'deki kuraldır: modüller çarpılır, argümanlar toplanır. Kitap bunu S19'daki toplam formüllerinden ispatlar. Bölüm 11, cebirin temel teoremini verir ve dolanım sayısıyla yapılan ispatı resimlerle gösterir. Tam ispatı, sonraki ciltlerin ispatladığı, sürekli fonksiyonlarla ilgili bilgileri gerektirir ve metin bunların nerede devreye girdiğini söyler.

## Dört sık güçlük

### Nokta ile karıştırılan vektör

Öğrenciler $A = (1, 2)$ ve $\overrightarrow{AB} = (3, -4)$ yazar, sonra noktaları vektörmüş gibi toplar ya da bir vektörün “$A$'dan başladığını” söyler. Kitap ikisini ayrı tutar: noktanın bir yeri vardır, vektör ise herhangi bir noktadan yapabileceğiniz bir harekettir. $\overrightarrow{OA}$ yer vektörü bir noktayı bir vektöre bağlar ve kitap bu vektörde orijine $O$ adını verir. Öğrencilerden her sembol için onun nokta mı vektör mü olduğunu söylemelerini isteyin.

### Vektör sanılan iç çarpım

İki vektörün iç çarpımı bir sayıdır. İç çarpımla vektörlerin toplamından ve katından sonra karşılaşan öğrenciler çoğu kez $\mathbf{u} \cdot \mathbf{v} = (u_1 v_1, u_2 v_2)$ yazar ya da $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ ile $\mathbf{u}\,(\mathbf{v} \cdot \mathbf{w})$ ifadelerini eşitmiş gibi hesaplar. Bölüm 3, fizikteki işten başlar. Orada cevap, yönü olmayan bir sayıdır. Yararlı bir alışkanlık, her ifadenin türünü yüksek sesle söylemektir: vektör mü, sayı mı.

### $\sqrt{36}$ diye hesaplanan $\sqrt{-4} \cdot \sqrt{-9}$

$\sqrt{a}\sqrt{b} = \sqrt{ab}$ kuralı $a, b \ge 0$ için doğrudur, negatif sayılar için yanlıştır: $\sqrt{-4} \cdot \sqrt{-9} = 2i \cdot 3i = -6$. Kuralı bir cebir yasası olarak öğrenen öğrenciler onu her yerde uygular. Bölüm 6, $a > 0$ için $\sqrt{-a}$ ifadesini $i\sqrt{a}$ olarak tanımlar ve bu hata için bir “Dikkat” kutusu verir. Öğrencilerden negatif bir sayının her karekökünü önce $i$'nin bir katı olarak yazmalarını isteyin.

### Argümanın aralığı

Bu kitapta esas argüman, Mathlib'de ve çoğu hesap makinesinde olduğu gibi $(-\pi, \pi]$ aralığındadır. Bazı okul kitapları $[0, 2\pi)$ aralığını kullanır ve öbür aralığı öğrenen öğrenciler başka cevaplar verir. İkinci bir hata, $\arctan\frac{b}{a}$ açısını yanlış bölgede almaktır: $-1 - i$ sayısının argümanı $-\frac{3\pi}{4}$ olur, $\frac{\pi}{4}$ değil. Üçüncüsü, esas argümanlar için $\arg(zw) = \arg z + \arg w$ eşitliğinin her zaman doğru olduğu inancıdır. Bölüm 8, üçü için de bir “Dikkat” kutusu ve alıştırmalar verir. Öğrencilerden bir noktanın argümanını söylemeden önce noktayı çizmelerini isteyin.

## Kitabı bir derste nasıl kullanmalı

- İki yarı herhangi bir sırayla ya da yan yana öğretilebilir, çünkü Bölüm 6, Bölüm 1-5'i kullanmaz. Bölüm 7 iki yarıya da ihtiyaç duyar.
- Uzay üzerine Bölüm 5 ve temel teorem üzerine Bölüm 11, kısa bir derste kısaltılabilir. Kitap sonu değerlendirmesinde her biri için yalnızca bir soru vardır.
- Dört yıldızlı alıştırmalar ve “Konuşalım” projeleri daha güçlü öğrencilere ve kulüplere uygundur. Bunların çoğu Coxeter ve Greitzer'dan [@coxeter1967] ve Andreescu ve Andrica'dan [@andreescu2005] gelir.
- “Lean'de” kutuları, her teoremin kitabın Lean kütüphanesindeki adını verir. Biraz programlama bilen öğrenciler ifadeleri okuyabilir. İspatları okumaları gerekmez.

## Kaynaklar

Vektörlere koordinatlar üzerinden yaklaşım Gelfand, Glagoleva ve Kirillov'u [@gelfand1990] izler. Karmaşık sayıların işlenişi ve problemlerin çoğu Andreescu ve Andrica'yı [@andreescu2005] izler. Rusczyk [@rusczyk2009] aynı konuları güçlü öğrenciler için daha çok problemle verir. Stillwell [@stillwell2010] ve Crowe [@crowe1967] tarihi anlatır: karmaşık sayıların üçüncü dereceden denklemlerden nasıl doğduğunu ve vektörlerin on dokuzuncu yüzyılda onlardan nasıl geliştiğini.
