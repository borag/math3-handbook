---
title: Verinin biçimi
source: content/S13-data-and-chance/02-dot-plots-histograms/02-dph-shape.md
source_hash: "f074b304"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç sınıf üç farklı soruyu cevaplıyor ve her sınıf bir nokta grafiği çiziyor. @fig:dph-shapes içindeki üç resim birbirinden farklı görünüyor. (a) resminde noktalar ortada bir tepeye kadar yükseliyor ve yeniden alçalıyor, iki yanda da aynı biçimde. (b) resminde noktaların çoğu solda ve birkaçı sağa doğru uzaklara dağılmış. (c) resminde aralarında boş bir yer bulunan iki nokta grubu var. Her biçim, grup hakkında başka bir hikâye anlatır.

::: figure fig:dph-shapes {fig=s13-dph-shapes width=1}
Verinin üç biçimi. (a) Simetrik: sol yarı, sağ yarının ayna görüntüsüdür. (b) Sağa çarpık: büyük değerlerden oluşan uzun bir kuyruk var. (c) 5 ve 6 değerlerinde hiç nokta bulunmayan iki küme.
:::

## Biçim için sözcükler

Veriyi anlatırken önce verinin nerede olduğunu ve nasıl dağıldığını söyleriz. Sonra şu sözcükleri kullanırız.

- Tepe, noktaların çevresindekilerden daha yüksek yığıldığı bir değerdir ya da yan yana birkaç değerdir.
- Küme, birbirine yakın duran bir nokta grubudur.
- Boşluk, noktalar arasında doğrunun boş kalan bir parçasıdır.
- Verinin kuyruğu, bir uçta sütunların gittikçe alçaldığı kısımdır.

Bunlar gündelik sözcüklerdir, tanımlı terimler değildir. İki kişi, iki noktanın bir küme oluşturup oluşturmadığı konusunda aynı fikirde olmayabilir. İki biçimin ise belirli adları vardır.

::: definition def:dph-symmetric (Simetrik veri ve çarpık veri) {lean="none: the school names for data whose dot plot is its own mirror image about a vertical line, and for data with a long tail on one side"}
Her $d$ sayısı için $c - d$ değerinin sıklığı $c + d$ değerinin sıklığına eşitse veri $c$ değerine göre **simetrik veri**dir. Nokta grafiğinin bir yanında uzun bir kuyruk varsa, diğer yanında yoksa veri **çarpık veri**dir. Uzun kuyruk büyük değerlerdeyse veri sağa çarpık, küçük değerlerdeyse sola çarpıktır.
:::

\(a) resmindeki veri 5'e göre simetriktir. 4 değerinin sıklığı 4'tür, 6 değerinin de öyle. 3 ve 7 değerlerinin ikisinin de sıklığı 3'tür ve böyle sürer. Nokta grafiğini 5'ten geçen düşey bir doğru boyunca katlarsak her sütun, aynı yükseklikteki bir sütunun üzerine düşer.

“Simetrik” sözcüğünün belirli bir tanımı vardır ama gerçek veri nadiren tam simetriktir. İki yan hemen hemen birbirinin ayna görüntüsü ise “yaklaşık simetrik” deriz. “Çarpık” sözcüğünün belirli bir tanımı yoktur: gözün gördüğünü söyler.

::: example ex:dph-describe (Bir biçimi anlatmak)
24 öğrencinin okuduğu kitapları gösteren @fig:dph-dot içindeki veriyi anlatın.

Adım 1. Veri nerede? 0 ile 6 kitap arasında.

Adım 2. Tepe: 2 kitap, 7 öğrenci.

Adım 3. Kuyruk: sütunlar sağa doğru yavaşça alçalır, 2'deki 7 noktadan 6'daki 1 noktaya iner. Solda yalnızca iki sütun var, 0 ve 1'de.

Adım 4. Biçim: veri sağa çarpıktır. Boşluk yoktur. Öğrencilerin çoğu 1-3 kitap okumuş, birkaçı çok daha fazla okumuştur.
:::

Zamanla ya da parayla ilgili birçok veri sağa çarpıktır. Bekleme süreleri, ev fiyatları ve bir sınıfın okuma dakikaları bu türdendir. Hiçbir şey 0'dan küçük olamaz ama birkaç değer diğerlerinin çok üstünde olabilir. Boylar ve büyük bir sınavın notları çoğunlukla yaklaşık simetriktir.

## Biçim bize ne söyler

İki küme çoğu zaman verinin iki farklı gruptan geldiğini gösterir. Öğrencilerin ve anne babalarının boyları tek bir nokta grafiğinde yer alırsa bir çocuk kümesi ve bir yetişkin kümesi görürüz. Bir boşluk bir soru sorar: hiçbir veri değeri neden buraya düşmüyor? Diğerlerinden uzak bir değer de bir soru sorar. Bu bir hata olabilir, örneğin 150 cm yerine 15 cm yazılmış bir boy gibi. Ya da gerçek ve alışılmadık bir durum olabilir. Bölüm 3'te böyle bir değere aykırı değer diyeceğiz.

::: example ex:dph-not-symmetric (Örnek olmayan bir durum: ortada tek bir tepe)
1, 2, 2, 3, 3, 3, 4, 4 değerlerinin sıklıkları 1, 2, 3 ve 2'dir. Nokta grafiği 3'te bir tepeye yükselir. Ama 3'e göre simetrik değildir: 2 değerinin sıklığı 2, 4 değerinin sıklığı da 2'dir ama 1 değerinin sıklığı 1, 5 değerinin sıklığı 0'dır. Ortadaki tek bir tepe veriyi simetrik yapmaz. Her $c - d$ ve $c + d$ çifti birbirine uymalıdır.
:::

::: pitfall pit:dph-tail-side (Yanı kuyruk belirler)
Minh @fig:dph-shapes içindeki (b) resmine bakıyor ve şöyle diyor: “Noktaların çoğu solda olduğu için veri sola çarpık.” Ama ad, yığından değil kuyruktan gelir. (b) resminin uzun kuyruğu sağa, büyük değerlere doğru uzanır, bu yüzden veri sağa çarpıktır.
:::

::: check chk:dph-shape
1. 2, 3, 3, 4, 4, 4, 5, 5, 6 verisi simetrik midir? Hangi değere göre?
2. 1, 1, 1, 2, 2, 2, 2, 3, 3, 4, 6, 9 verisinin biçimini anlatın.
3. Bir okul konserindeki kişilerin yaşlarını gösteren bir nokta grafiğinde iki küme var. Bir neden söyleyin.
4. Bir kentin ev fiyatlarının sağa mı sola mı çarpık olması daha olasıdır? Neden?
:::
