---
title: Sonraki adım
source: content/P5-information-theory/99-back/02-p5-where-next.md
source_hash: "173ebc47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bilgiyi ölçebiliyor, bir kaynağı entropisine kadar sıkıştırabiliyor ve bir kanalın onu ne kadar hızlı taşıyabildiğini ispatlayabiliyorsunuz. Sınıra ulaşan birkaç kodu da biliyorsunuz. Bu beceriler birkaç yol açar.

## Modern Kodlama Teorisi

Kısım 9.7, Arıkan'ın kodlarını silinti kanalı için kurar. Modern kodlama teorisi üzerine olan P19 cildi, teoremin tamamını iki girdili her simetrik kanal için ispatlar ve bu onun dönüm noktasıdır. Telefonlarda ve disklerde bulunan, seyrek çizgeler üzerindeki kodlar ile Reed-Muller kodları da oradadır. P19, Kısım 9.4'ün sorusuna da geri döner: 1000 harfli bir kod kapasiteye ne kadar yakın olabilir? P19 için D5 de gerekir.

## Toplamsal Kombinatorik

Kısım 3.8'de Ruzsa'nın entropi için eşitsizliği vardır. Toplamsal kombinatorik üzerine olan D8 cildi, bir grupta $A + A$ toplamlar kümesi küçük olan $A$ kümelerini inceler. Dönüm noktası, Kısım 3.8'in ifade ettiği Gowers, Green, Manners ve Tao teoremidir: iki elemanlı cisim üzerinde böyle bir küme, küçük bir alt grubun az sayıda yan kümesiyle örtülür. İspat, kümenin yerine bir rastgele değişken koyar ve baştan sona entropiyle çalışır. D8 için D7, N8, N16 ve A3 de gerekir.

## D5 Kodlama Teorisi

Bu kitap iyi kodların var olduğunu ispatlar, ama rastgele bir kodun hızlı bir çözücüsü yoktur. D5'te Reed ve Solomon'unkiler gibi, yapısı cebirden gelen kodlar vardır ve D5 bunları hızla çözer. Bir kodun kaç hatayı, neredeyse her zaman değil, her zaman düzelttiğini sorar. Dönüm noktası, Guruswami ve Sudan'ın algoritmasıdır. D5 için D2 Kombinatorik ve A5 Galois Teorisi gerekir, bu kitap gerekmez.

## P3 Olasılık Teorisi

Burada bir rastgele değişkenin sonlu sayıda değeri ya da bir yoğunluğu vardır. P3'te ölçülerle genel teori ve onunla birlikte güçlü yasa, martingaller ve büyük sapmalar vardır. P3'teki Sanov teoremi, Kısım 4.5'teki tip sayımının genel biçimidir. P3 için N6 Ölçü gerekir.

## P8 Yüksek Boyutlu Olasılık

Pozitif bir rastgele değişkenin entropisi, büyük sapmalara karşı bir araçtır. P8 onu, tek başına hiçbir değişkenin etkisi çok değilse, birçok bağımsız değişkenin bir fonksiyonunun neredeyse sabit olduğunu göstermek için kullanır. Orada Kısım 2.7'nin Pinsker eşitsizliği başka bir ispattan gelir. P8'in dönüm noktası, Talagrand'ın baskın ölçü teoremidir. P8 için P3 ve N7 Fonksiyonel Analiz gerekir.

## N16 Ergodik Teori

Kısım 4.8, Shannon, McMillan ve Breiman'ın teoremini ifade eder. N16 onu her ergodik sistem için ispatlar. Orada entropi bir dönüşüme aittir ve entropileri farklı olan paralardan yapılmış iki kaydırmanın izomorf olmadığını gösterir. N16'nın dönüm noktası, Furstenberg'in çoklu tekrarlama teoremidir; bu teorem, büyük tam sayı kümelerinde uzun aritmetik diziler verir. N16 için N10, N7 ve P3 gerekir.

## Matematiksel İstatistik

Kısım 8.7, hiçbir kestiricinin bir sınırdan daha iyi olamayacağını ispatlar ve ispat Fano eşitsizliğidir. Matematiksel istatistik üzerine olan P7 cildinde bu türden daha keskin sınırlar vardır. Dönüm noktası, örneklem büyük olduğunda normal bir modele benzeyen modeller için Hájek ve Le Cam'ın teoremidir. P7 için P2 İstatistik ve P8 gerekir.

## C9 Kriptografi

Bir şifre bir mesajı gizlemelidir, demek ki gizli metin mesaj hakkında hiçbir şey söylememelidir. Bu kitabın diliyle, bir karşılıklı bilgi 0 olmalıdır. Shannon, mükemmel bir şifrenin mesaj kadar uzun bir anahtar gerektirdiğini ispatladı. C9 oradan başlar ve sonra, yalnızca çok fazla zamanı olan bir düşmanın kırabileceği, kısa anahtarlı şifreler arar. C9 için T4 ve P1 gerekir.

## Kuantum Hesaplama

Bir kuantum sistemin de entropisi vardır. Bu entropi bir olasılık listesinden değil, bir matristen gelir ve bir parçanın entropisi bütününkinden büyük olabilir. Kuantum hesaplama üzerine olan C38 cildi böyle matrisleri, bunların kanallarını ve kuantum bitleri için kodları ele alır. C38 için C14, D5 ve D14 gerekir.

## F5 Hesaplanabilirlik

Bölüm 6 bir metni, dağılımını bilmeden sıkıştırır. Metni yazdıran en kısa program da sorulabilir. F5, hiçbir algoritmanın onun uzunluğunu bulamadığını ve kelimelerin çoğunun kısa bir programı olmadığını ispatlar. F5 için F2 Mantık gerekir.

## Başka kitaplar

Dört kitap bu kitabın konularının çoğunu kapsar, her biri kendi sırası ve beğenisiyle.

- T. Cover ve J. Thomas, *Elements of Information Theory*, kolay okunan standart kitaptır; yüzlerce alıştırması ve bahisler ile borsa üzerine bölümleri vardır.
- Y. Polyanskiy ve Y. Wu, *Information Theory: From Coding to Learning*, modern ve daha geneldir; kısa kodlarda ve istatistikte güçlüdür.
- I. Csiszár ve J. Körner, *Information Theory: Coding Theorems for Discrete Memoryless Systems*, neredeyse her şeyi tiplerle yapar ve sınırları her uzunluk için geçerlidir.
- A. El Gamal ve Y.-H. Kim, *Network Information Theory*, Bölüm 12'nin bittiği yerde başlar ve bir ağ hakkında neyin bilindiğine bakılacak yerdir.

Kendi notlarınızı aklınızda tek bir soruyla yeniden okuyun. Her kodlama teoremi için, hangi kelimeler tipiktir ve bunlar kaç tanedir? Bunu cevaplayabilen bir okur, bu kitaptaki oranların çoğunu formülsüz olarak yeniden bulabilir.
