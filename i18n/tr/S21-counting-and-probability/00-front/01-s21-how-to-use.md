---
title: Bu kitap nasıl kullanılır
source: content/S21-counting-and-probability/00-front/01-s21-how-to-use.md
source_hash: "caf2d89c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz karakterli kaç parola vardır? On konuk bir masaya kaç farklı biçimde oturabilir? Nadir görülen bir hastalık için yapılan bir tıbbi test pozitif çıkıyor. Bu hastalığa yakalanmış olmanız ne kadar olasıdır? İlk iki soru “kaç tane” diye, üçüncüsü “ne kadar olası” diye sorar. Bu kitap iki türlü soruyu da cevaplar ve ikisinin birbiriyle yakından ilişkili olduğunu gösterir.

S13'te olasılıkla 0 ile 1 arasında bir sayı olarak tanıştınız. Bir zarın ya da iki madenî paranın çıktılarını saydınız, ağaç şemaları ve tablolar çizdiniz, bir oyunun beklenen değerini buldunuz. O zaman çıktılar azdı ve hepsini sıralayabiliyordunuz. Bu kitapta çıktılar sıralanamayacak kadar çoktur. 52 kartlık bir desteden çekilen beş kartlık bir el, 2 598 960 elden biridir. Bu yüzden önce liste yapmadan saymayı öğreneceğiz, sonra bu sayımlarla olasılıkları bulacağız.

## Kitabın sonunda neler yapabilirsiniz

Kitabı bitirdiğinizde sıranın önemli olup olmadığına karar verebilir, nesnelerin sıralamalarını ve seçimlerini sayabilirsiniz. $\binom{52}{5}$ gibi sayıları hesaplayabilir ve Pascal üçgenini kullanabilirsiniz. Binom teoremiyle her $n$ için $(a + b)^n$ ifadesini açabilirsiniz. İstemediğiniz durumları sayabilir, kesişen kümelerin birleşimini sayabilirsiniz. Bir olayın olasılığını, başka bir olay bilindiğinde bir olayın olasılığını ve pozitif bir testin doğru olma olasılığını hesaplayabilirsiniz. Rastgele bir sayının beklenen değerini ve yayılımını, $n$ denemede $k$ başarı olasılığını bulabilirsiniz.

## Kitapta izlenecek yol

On iki bölüm üç grup oluşturur.

1. Sayma. Bölüm 1 bütün saymanın iki kuralını verir: “ve sonra” için çarpın, “ya da” için toplayın. Bölüm 2 bir sıradaki ve bir çember etrafındaki sıralamaları sayar ve $n!$ ifadesini tanıtır. Bölüm 3 sıranın önemli olmadığı seçimleri $\binom{n}{k}$ binom katsayılarıyla sayar.
2. Sayımlardaki örüntüler. Bölüm 4 binom katsayılarını Pascal üçgenine yerleştirir ve örüntülerini ispatlar. Bölüm 5 binom teoremini ispatlar. Bölüm 6 bir kümenin tümleyenini sayar ve bir birleşimi içerme-dışlama ilkesiyle sayar.
3. Olasılık. Bölüm 7 bütün çıktılar eş olasılıklı olduğunda olasılıkları bulmak için saymayı kullanır. Bölüm 8 koşullu olasılığı, Bölüm 9 da bağımsız olayları tanımlar. Bölüm 10 bir koşullu olasılığı Bayes kuralıyla tersine çevirir ve tıbbi testi açıklar. Bölüm 11 her çıktıya bir sayı verir, bu sayının beklenen değerini ve varyansını bulur. Bölüm 12 tekrarlanan denemelerdeki başarıları binom dağılımıyla sayar.

Bölümleri bu sırayla okuyun. Olasılık bölümlerinden yalnızca Bölüm 12, Bölüm 4 ve 5'e ihtiyaç duyar. Bu yüzden acelesi olan bir okur önce Bölüm 1, 2, 3, 6 ve 7'yi okuyabilir, Bölüm 12'den önce de Bölüm 4 ve 5'e dönebilir. Bu durumda Kısım 6.3'teki genel ispatı atlayın; o ispat Bölüm 5'teki binom teoremini kullanır.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir soru ve bir resim. Bölüm bu soruyu cevaplar.
2. Öğretmenler için bir not, sonra bölümün hedefleri ve önceki bölümlerden ve kitaplardan nelere ihtiyaç duyduğunuzun bir listesi.
3. Kısımlar. Her kısım bir örnekle başlar, sonra bir tanım, önermeler ve ispatları, çözümlü örnekler verir. Her kısmın sonunda, devam etmeden önce “Kendinizi sınayın” başlığı altındaki soruları deneyin. Cevapları bölümün sonundadır.
4. “Dikkat” adlı kutular. Bu kutular, birçok öğrencinin yaptığı bir hatayı gösterir. Hatayı bildiğinizde ondan kaçınabilirsiniz.
5. Notlar. Fikirlerin tarihini ve fikirlerin sonraki kitaplarda nereye vardığını anlatırlar.
6. Bir özet ve yeni sembollerin bir tablosu.
7. Alıştırmalar. Bir yıldız ★ rutin bir alıştırmayı, iki yıldız ★★ biraz düşünmeyi gerektiren bir alıştırmayı gösterir. Üç yıldız ★★★ bir fikir gerektiren bir problemi, dört yıldız ★★★★ çoğunlukla bir yarışmadan ya da klasik bir kitaptan alınmış zorlu bir soruyu gösterir. Bütün alıştırmaların çözümleri kitabın sonundadır; ★★★ ve ★★★★ alıştırmalarında çözümden önce bir ipucu vardır.
8. Konuşalım. Bunlar bir arkadaşınızla ya da sınıfta konuşabileceğiniz sorular ve küçük bir projedir.

## İspatlar

Bu kitaptaki her önerme bir ispatla birlikte gelir. Saymadaki birçok ispat tek türdendir: aynı kümeyi iki yolla sayarız ve iki cevap eşit olmalıdır. Başka ispatlar bir kümenin nesnelerini başka bir kümenin nesneleriyle birebir eşleştirir, böylece iki küme aynı büyüklükte olur. Bu türden iyi bir eşleştirme çoğu zaman zor bir sayımı kolay bir sayıma çevirir. Bazı ispatlar, S20'deki gibi $n$ üzerinden tümevarımı kullanır.

Olasılıkta küçük bir örnek yanıltabilir. 3 durum için yapılan bir sayım doğru görünebilir ama 4 durum için yanlış olabilir. Bu yüzden her formülü elle sıralayabileceğiniz bir durumda deneyin, ona ancak bir ispattan sonra güvenin.

## Elinizin altında neler olmalı

- Kâğıt ve kurşun kalem.
- Bir hesap makinesi. Saymadaki sayılar hızla büyür: $20!$ sayısı 19 basamaklıdır. Birçok hesap makinesi $n!$ ve $\binom{n}{k}$ değerlerini doğrudan hesaplar. Kitap aynı hesabı elle nasıl yapacağınızı da gösterir.
- Deneyler için iki zar, birkaç madenî para ve 52 kartlık bir iskambil destesi. Bir destede her biri 13 karttan oluşan 4 takım vardır (kupa, karo, sinek, maça). Her takımda bir as, 2'den 10'a kadar sayılar, bir vale, bir kız ve bir papaz bulunur.

## Başlamadan önce

Sonraki sayfalardaki “Hazır mısınız?” testini yapın. Bu test, önceki kitapların hangi kısımlarına yeniden bakmanız gerektiğini söyler.

## Kitabın sonunda

Kitabın sonunda “Hazır mısınız?” testiyle aynı boyutta, cevaplarıyla birlikte bir kitap sonu değerlendirmesi vardır. Kitap sonu değerlendirmesini geçerseniz S22 İstatistik ve S24 Önkalkülüs kitaplarına hazırsınız demektir. Bu kitaptaki sayma, olasılıkla ilgili bütün sonraki çalışmalarda yeniden karşınıza çıkar.
