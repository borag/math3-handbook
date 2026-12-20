---
title: Bu kitap nasıl kullanılır
source: content/S20-sequences-and-series/00-front/01-s20-how-to-use.md
source_hash: "af9b28f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bugün bir kutuya 1 madenî para koyun, yarın 2, öbür gün 3 madenî para koyun ve bunu 100 gün sürdürün. Sonunda kutuda kaç madenî para olur? Şimdi yeniden 1 madenî parayla başlayın ve her gün sayıyı ikiye katlayın. Kutuda ne zaman bir milyon madenî para olur? Bir kurala uyan sayı listelerine dizi, bunların toplamlarına seri denir. Birikim planları, krediler, bir gülle piramidinin katları ve bir nüfusun büyümesi hep bunlara uyar.

## İki tür toplam

Kitap sayıları iki biçimde toplar. Birinci toplamın terim sayısı sabittir, örneğin $1 + 2 + \dots + 100$. Bu toplamı 99 toplama yapmak yerine kısa bir formülle bulmayı öğrenirsiniz. İkinci toplam hiç bitmez, örneğin $\frac12 + \frac14 + \frac18 + \dots$. Sonsuz sayıda sayı toplanınca sonlu bir sayı çıkabilir mi? @fig:s20-front-sums her soru için bir cevap gösteriyor.

::: figure fig:s20-front-sums {fig=s20-front-sums width=0.95}
Kitabın iki sorusu. (a) $1 + 2 + 3 + 4 + 5$ toplamının noktaları ile bunların ters çevrilmiş bir kopyası 5 satır ve 6 sütunluk bir dikdörtgeni doldurur, bu yüzden toplam $\frac{5 \cdot 6}{2} = 15$'tir. (b) Bir kare yarıya bölünür, kalan kısım yine yarıya bölünür ve böyle sürer. $\frac12, \frac14, \frac18, \dots$ parçaları karenin gitgide daha büyük bir kısmını doldurur ama hiçbir zaman karenin tamamından fazlasını doldurmaz.
:::

## Kitapta izlenecek yol

On bir bölüm dört grup oluşturur. Bölümleri bu sırayla okuyun, çünkü her bölüm kendinden öncekileri kullanır.

1. Adımı sabit olan diziler. Bölüm 1 bir sayı örüntüsünün kuralını bulur. Bölüm 2 her adımda aynı sayıyı ekleyen dizileri inceler, Bölüm 3 de genç Gauss'un yaptığı gibi bunların terimlerini toplar.
2. Çarpanı sabit olan diziler. Bölüm 4 her adımda aynı sayıyla çarpan dizileri inceler. Bölüm 5 bunların terimlerini toplar ve bu toplamı birikim ve kredi hesaplarında kullanır.
3. Araçlar. Bölüm 6 uzun toplamları $\sum$ işaretiyle kısa biçimde yazar. Bölüm 7, Fibonacci sayılarında olduğu gibi, bir diziyi bir terimden sonrakine geçiş adımıyla tanımlar. Bölüm 8 bir önermeyi her $n$ doğal sayısı için tümevarımla ispatlar, Bölüm 9 da tümevarımı karelerin ve küplerin toplamları için kullanır.
4. Sonsuz toplamlar. Bölüm 10 bir sonsuz toplamın ne zaman bir değeri olduğunu sorar, Bölüm 11 de değeri olan her sonsuz geometrik serinin değerini bulur.

## Bir bölüm nasıl ilerler

Her bölüm bir soru ve bir resimle başlar, bölüm de bu soruyu cevaplar. Sonra öğretmenler için bir not, hedefler ve önceki kitaplardan nelere ihtiyacınız olduğunun bir listesi gelir. Her kısım bir fikri örnekler, tanımlar, önermeler ve ispatlarıyla öğretir. “Dikkat” kutusu, birçok öğrencinin yaptığı bir hatayı gösterir. Her kısmın sonunda, devam etmeden önce “Kendinizi sınayın” başlığı altındaki soruları deneyin. Cevapları bölümün sonundadır. Alıştırmalardan sonra gelen notlar, fikirlerin tarihini ve sonraki kitaplarda nereye vardıklarını anlatır.

Alıştırmalarda yıldız vardır. Bir yıldız ★ rutin bir alıştırmayı, iki yıldız ★★ biraz düşünmeyi gerektiren bir alıştırmayı, üç yıldız ★★★ bir fikir gerektiren bir problemi gösterir. ★ ve ★★ alıştırmalarının çözümleri kitabın sonundadır, ★★★ alıştırmalarının ise ipuçları vardır. Alıştırmalar, bir arkadaş ya da bir sınıf için sorulardan ve küçük bir projeden oluşan “Konuşalım” ile biter.

## İspatlar

Bu kitaptaki her önerme bir ispatla gelir. Sayılardan oluşan bir tablo bir kuralı akla getirebilir ama onu ispatlayamaz: Bölüm 8, $n = 1, 2, \dots, 39$ için doğru olan ve $n = 40$ için yanlış olan bir kural gösterir. Bölüm 8'den başlayarak ispatların çoğu tümevarımla yapılır. Bir alıştırmayı çözerken gerekçelerinizi de yazın.

## Hesap makinesi

Bölüm 4, 5 ve 11 için $x^y$ ve $\log$ tuşları olan bir hesap makinesine ihtiyacınız var. Cevaplarınızı kontrol etmek ve bir kredinin ödemeleri gibi gerçek verilerle çalışmak için kullanın. Bu kitaptaki cevapların çoğu $\frac{3^{11} - 1}{2}$ gibi tam değerlerdir ve bir formül, ondalık değerinden daha fazlasını gösterir.

## Başlamadan önce

Sonraki sayfalardaki “Hazır mısınız?” testini çözün. Test, önceki kitapların hangi kısımlarını yeniden okumanız gerektiğini size söyler. Kitabın sonunda @sec:s20-milestone-check bulunur. Cevapları @sec:s20-answers içindedir. Bu testi geçerseniz S21 Sayma ve Olasılık ile S23 Vektörler ve Karmaşık Sayılar kitaplarına hazırsınız demektir.
