---
title: Kitap sonu değerlendirmesi
source: content/S22-statistics/99-back/01-s22-milestone-check.md
source_hash: "43fe63ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu değerlendirme, kitabın asıl amacını ölçer: bir oran ya da bir ortalama için güven aralığını hesaplayıp açıklayabilmek, basit bir hipotezi test edebilmek, bir en küçük kareler doğrusu uydurup değerlendirebilmek. Değerlendirmenin 15 sorusu vardır, her bölümden bir ya da iki soru. Kurşun kalem, kâğıt ve hesap makinesi kullanın. Normal eğrinin altındaki her alan için Bölüm 4'teki $\Phi$ tablosu yeterlidir. Sorulardaki bütün veriler bu değerlendirme için hazırlanmıştır, gerçek değildir. Çoğu kişi bunu yaklaşık 75 dakikada bitirir. Cevaplar @sec:s22-answers içindedir ve her cevap yeniden okunacak kısmı belirtir.

## Veri ve verinin nasıl toplandığı

1. Bir kasaba, yetişkinlerinin ne kadarının otobüse bindiğini öğrenmek istiyor. Bir memur otobüs duraklarında 500 kişiye soruyor. Bu örneklemdeki yanlılığın adını verin ve sonucu hangi yöne ittiğini söyleyin. Sonra 500 kişiyi seçmenin daha iyi bir yolunu anlatın.
2. 10 000 yetişkinle yapılan bir çalışma, çok kahve içen insanların az kahve içenlerden daha fazla kalp krizi geçirdiğini buluyor. Sigara içenler diğer insanlardan daha çok kahve içiyor. Çalışmanın neden kahvenin kalp krizine yol açtığını göstermediğini açıklayın. Bu iddiayı test edebilecek bir deney anlatın ve böyle bir deneyin neden yapılmasının zor olduğunu söyleyin.

## Tek bir sayı listesi

3. 2, 4, 4, 4, 5, 5, 7, 9 listesi için ortancayı, ortalamayı ve standart sapma $\sigma$'yı (bölen $n$) bulun. Sonra örneklem standart sapması $s$'yi (bölen $n - 1$) bulun.
4. Herhangi bir listenin $x_1 - \bar{x}, \dots, x_n - \bar{x}$ sapmalarının toplamının 0 olduğunu ispatlayın. Bir ayın sıcaklıklarının ortalaması $20$ °C, standart sapması $5$ °C'dir. $F = 1.8C + 32$ olduğuna göre ortalamayı ve standart sapmayı Fahrenheit derecesi cinsinden bulun.

## Normal eğri

5. Bir ülkedeki yetişkin kadınların boylarının, ortalaması 163 cm ve standart sapması 7 cm olan normal eğriyi izlediğini varsayın. Kadınların yüzde kaçının boyu 156 cm ile 177 cm arasındadır? Cevabı hem 68-95-99.7 kuralından hem de $\Phi$ tablosundan verin.
6. Ayşe, ortalaması 70 ve standart sapması 8 olan bir sınavdan 82 alıyor. Binh, ortalaması 60 ve standart sapması 10 olan başka bir sınavdan 74 alıyor. Diğer öğrencilerle karşılaştırıldığında hangi sonuç daha iyidir? Üçüncü bir sınavda puanlar, ortalaması 500 ve standart sapması 100 olan normal eğriyi izliyor. 90. yüzdelikteki puanı bulun.

## İki değişken

7. $(1, 2)$, $(2, 4)$, $(3, 5)$, $(4, 4)$, $(5, 7)$ noktaları için korelasyon katsayısı $r$'yi ve en küçük kareler doğrusunu bulun. Artıkları bulun ve toplamlarının 0 olduğunu kontrol edin.
8. Bir yetişkin grubunda boyların ortalaması 170 cm, standart sapması 7 cm; kiloların ortalaması 65 kg, standart sapması 10 kg ve $r = 0.6$'dır. Boyu 184 cm olan bir kişinin kilosunu tahmin edin. Doğru, kiloların varyansının ne kadarını açıklar ve artıkların standart sapması kaçtır? Boyu 100 cm olan bir çocuğun kilosunu bu doğruyla tahmin etmek neden güvenli değildir?
9. Standart sapmaları sıfırdan farklı olan her iki liste için $-1 \le r \le 1$ olduğunu ispatlayın.

## Örneklemden evrene

10. Büyük bir evrende insanların %40'ının bisikleti var. 600 kişilik rastgele bir örneklem alınıyor. Örneklem oranı $\hat{p}$'nin standart hatasını bulun. Bu tür örneklemlerin yaklaşık yüzde kaçında $\hat{p}$ 0.36 ile 0.44 arasında çıkar? Standart hatanın yarıya inmesi için örneklem ne kadar büyük olmalıdır?
11. 1000 seçmenden oluşan rastgele bir örneklemde 520 kişi evet diyor. Evet diyen bütün seçmenlerin oranı için %95 güven aralığı bulun. Gazete çoğunluğun evet dediğini söyleyebilir mi? “%95 güven”in burada ne anlama geldiğini tek cümleyle açıklayın.
12. 100 pillik rastgele bir örneklemin ortalama ömrü 42.0 saat, örneklem standart sapması 5.0 saattir. Bu tür bütün pillerin ortalama ömrü için %95 güven aralığı bulun. Bir anketin hata payı, %95 güvenle 3 yüzde puan olmalıdır. $p$ hakkında hiçbir şey bilinmiyorsa anket kaç kişiye sormalıdır?

## Testler ve hatalar

13. Bir madenî para 400 kez atılıyor ve 228 kez tura geliyor. Paranın hilesiz olduğu şeklindeki sıfır hipotezini iki yönlü alternatif hipoteze karşı test edin. Test istatistiği $z$'yi ve p-değerini bulun. $\alpha = 0.05$ düzeyinde ne karar verirsiniz?
14. Bir öğrenci şöyle diyor: “p-değeri 0.03, yani sıfır hipotezinin doğru olma olasılığı %3.” Cümleyi düzeltin. Sonra birinci tür hatanın ne olduğunu ve sıfır hipotezi doğru, $\alpha = 0.05$ iken ne sıklıkta ortaya çıktığını açıklayın.
15. A hastanesinde hafif durumdaki 100 hastanın 95'i, ağır durumdaki 400 hastanın 300'ü hayatta kalıyor. B hastanesinde hafif durumdaki 400 hastanın 372'si, ağır durumdaki 100 hastanın 70'i hayatta kalıyor. Her grupta hangi hastanenin hayatta kalma oranı daha iyidir? Genel olarak hangisinin oranı daha iyidir? Sonucu açıklayın.

## Nereden başlamalı

12 ya da daha fazla doğrunuz varsa bu kitabın dönüm noktasına ulaştınız. Bir soruyu kaçırdıysanız cevabının belirttiği kısmı okuyun ve o bölümün 2. düzey alıştırmalarını yapın. Sonra soruyu yeniden çözün. 7, 8, 11 ya da 13 numaralı soruyu kaçırdıysanız Bölüm 7, 9 ve 10'u yeniden okuyun. Bu sorular kitabın dönüm noktasıdır.
