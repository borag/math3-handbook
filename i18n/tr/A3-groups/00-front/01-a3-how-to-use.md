---
title: Bu kitap nasıl kullanılır
source: content/A3-groups/00-front/01-a3-how-to-use.md
source_hash: "39722520"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir karenin sekiz simetrisi vardır: dört dönme ve dört yansıma. Bir simetri yapın, sonra bir tane daha yapın: sonuç yine sekiz simetriden biridir. Rubik küpünün $4 \times 10^{19}$'dan fazla konumu vardır ve her konuma başlangıçtan bir yüz çevirmeleri dizisiyle ulaşılır. Bir saatteki $1, 2, \dots, 12$ sayıları $7 + 8 = 3$ kuralıyla toplanır. Bu üçü de birer gruptur. Bu kitap size gruplarla çalışmayı, sonlu bir grubu adlandırabileceğiniz parçalara ayırmayı ve verilen bir mertebeden hangi grupların var olduğuna karar vermeyi öğretir. Son bölümü, en çok 15 elemanlı bütün grupları sıralar ve listenin eksiksiz olduğunu ispatlar. @fig:a3-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a3-chapter-graph {fig=a3-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III, IV ve V kullanır; Kesim V ayrıca Kesim III'ü de kullanır.
:::

## Neden okumalı

Bir grup simetriyi ölçer: bir şeklin, bir kristalin, bir denklemin, bir bulmacanın simetrisini. Aynı birkaç fikir, 15 bulmacasında neden ulaşılamayan konumlar olduğunu ve $n$ modülündeki tam sayıların neden öyle davrandığını açıklar. Bu fikirler, 5. dereceden bir polinomun neden kökler (radikaller) içeren hiçbir formülün veremediği köklere sahip olabileceğini de açıklar. Cebirin sonraki her kitabı buradan başlar; simetriyi inceleyen geometri ve topoloji kitapları da öyle.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- simetriler, permütasyonlar, matrisler olarak, tablolarla ve üreteçler ile bağıntılarla verilen gruplarla çalışmak ve iki küçük grubun izomorf olup olmadığına karar vermek;
- alt grupları ve yan kümeleri, Lagrange teoremini, normal alt grupları, bölüm gruplarını ve üç izomorfizma teoremini kullanmak;
- grup etkileriyle saymak: yörüngeler ve sabitleyenler, sınıf denklemi ve Burnside lemması;
- üç Sylow teoremini ispatlamak ve kullanmak;
- permütasyonlarla hesap yapmak, $n \ge 5$ için $A_n$ alterne grubunun basit olduğunu ispatlamak ve Rubik küpünün grubu dâhil, bir permütasyon grubunun mertebesini üreteçlerinden hesaplamak;
- grupları direkt ve yarı direkt çarpımlar olarak kurmak ve sonlu üreteçli değişmeli grupları sınıflandırmak;
- sonlu bir grubu basit parçalara ayırmak ve çözülebilir ya da nilpotent olup olmadığına karar vermek;
- bir grubun sunumunu okumak ve ondan, yan küme sayımıyla grubun mertebesini bulmak;
- mertebesi en çok 15 olan 28 grubu sıralamak ve listenin eksiksiz olduğunu ispatlamak.

## Bu kitap kimler için

Kitap, F1 İspatlar ve A1 Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve matematiğin geri kalanının kullandığı grup teorisini isteyen yetişkinler için de yazılmıştır. İkinci yılın ilk cebir kitabıdır. A4 Halkalar, A5 Galois Teorisi, G2 Klasik Geometri ve D8 Toplamsal Kombinatorik ondan başlar.

F1'in tamamı gerekir: ispatlar, kümeler ve fonksiyonlar, denklik bağıntıları ve bölüm kümeleri, tümevarım, bölünebilirlik ve denklikler. A1'den Bölüm 2-7 ve 10 da gerekir: matrisler ve çarpımları, alt uzaylar, tabanlar, çekirdekleri ve görüntüleriyle birlikte doğrusal dönüşümler, determinantlar, bir permütasyonun işareti ve ortogonal matrisler. Birçok okur D1 Ayrık Matematik ve A2 İleri Doğrusal Cebir kitaplarını da okumuştur. Bu kitap onlara dayanmaz, ama onlarla nerede buluştuğunu söyler. Önce @sec:a3-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten F1 ya da A1 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bölümün çözdüğü bir problem ve bir resim.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım bir resimle ya da sayılarla küçük bir örnekle başlar, sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/A3` klasöründedir ve onları kontrol eden testlerle birliktedir. Programlar permütasyonlarla hesap yapar, alt grupları bulur, yörüngeleri sayar, bir permütasyon grubunun mertebesini bulur, bir tam sayı matrisinin Smith biçimini hesaplar ve yan kümeleri sayar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunmalı

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her tanımı küçük gruplarda test edin. Bir üçgenin ve bir karenin simetrileri, 12 modülündeki tam sayılar ve dört nesnenin permütasyonları, kitabın fikirlerinin çoğunu gösterir. Tablolarını yazın, resimlerini çizin ve her yeni teoremi, ispatını okumadan önce bunlar üzerinde kontrol edin.

Büyük gruplarla yapılan hesapları kontrol etmek için bilgisayar yararlıdır ve kitabın Go programları bunların çoğunu yapar. Küçük olanları önce elle yapın.

## Gösterim

Bir grubun $g$ ve $h$ elemanlarının çarpımı $gh$ diye yazılır, birim eleman da $e$'dir. Sayı ve matris gruplarında birim eleman $1$ ya da $I$'dır; $+$ ile yazılan değişmeli gruplarda $0$'dır. $n$ modülündeki tam sayılar toplama ile $\mathbb{Z}/n\mathbb{Z}$ grubudur ve $\mathbb{Z}/n$ diye kısaltılır. F1 aynı küme için $\mathbb{Z}_n$ yazar. $C_n$, çarpma ile yazılan $n$ mertebeli bir devirli gruptur. $D_n$, $n$ kenarlı düzgün bir çokgenin $2n$ simetrisinden oluşan gruptur. Bazı kitaplar bu grup için, mertebeyi indise koyarak $D_{2n}$ yazar. $S_n$, $\{1, \dots, n\}$ kümesinin bütün permütasyonlarının grubudur; $A_n$ de onun çift permütasyonlardan oluşan alt grubudur. $Q_8$ kuaterniyon grubudur, $V_4$ de Klein dörtlü grubudur.

Permütasyonlar fonksiyondur, bu yüzden permütasyonların çarpımı sağdan sola etki eder: $\sigma\tau$, F1'deki $f \circ g$ bileşkesinde olduğu gibi, önce $\tau$, sonra $\sigma$ demektir. Bazı kitaplar ve bilgisayar programları öteki sırayı kullanır; Bölüm 1 birinden ötekine nasıl geçileceğini gösterir. “F1, Kısım 9.5” gibi bir gönderme, F1'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-3, dili verir: gruplar ve örnekleri, alt gruplar ve yan kümeler ile Lagrange teoremi, homomorfizmalar, normal alt gruplar ve bölüm grupları ile izomorfizma teoremleri. Kesim II, Bölüm 4-6, bir grubu bir küme üzerinde etki ettirir. Yörüngeleri sayar, sınıf denklemini ve Sylow teoremlerini ispatlar, simetrik ve alterne grupları ve onların modellediği bulmacaları inceler. Kesim III, Bölüm 7 ve 8, yeni grupları direkt ve yarı direkt çarpımlar olarak kurar ve sonlu üreteçli değişmeli grupları bir tam sayı matrisinin Smith biçimiyle sınıflandırır. Kesim IV, Bölüm 9 ve 10, bir grubu basit parçalara ayırır ve hangi grupların çözülebilir, hangilerinin nilpotent olduğunu sorar. Kesim V, Bölüm 11 ve 12, grupları üreteçler ve bağıntılarla verir ve mertebesi en çok 15 olan grupların sınıflandırılmasıyla biter.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1-5, Kısım 6.1-6.3 ve 6.6, Kısım 7.1-7.3 ve Bölüm 8.
- A4 Halkalar'a giden yol: Bölüm 1-3, Kısım 7.1 ve Bölüm 8.
- A5 Galois Teorisi'ne giden yol: Bölüm 1-6, 9 ve 10.
- G2 Klasik Geometri'ye giden yol: Bölüm 1-4, Kısım 6.1-6.3 ve Bölüm 7.
- Hesaplama yolu: Bölüm 1, 2 ve 4, Kısım 6.7, Kısım 8.3 ve 8.4, Kısım 11.4 ve Bölüm 12, Go programlarıyla birlikte.
- Sayma yolu: Bölüm 1, 2 ve 4, Kısım 6.1 ve 6.2 ve Kısım 8.5.
