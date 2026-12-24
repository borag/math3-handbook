---
title: Ölçüleri toplamak ve çıkarmak
source: content/S4-big-numbers/10-kilograms-litres-kilometres/05-kgl-add.md
source_hash: "28e33006"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ölçüleri, sayıları topladığınız ve çıkardığınız gibi toplar ve çıkarırsınız. Ama önce iki ölçünün de aynı birimde olması gerekir. Küçük birim 1000'e ulaşınca da bunların 1000 tanesini bir büyük birime çevirirsiniz, tıpkı S2'de 10 birliği bir onluğa çevirdiğiniz gibi.

## Birim çevirerek toplama

Kim 1 kg 600 g pirinç ve 800 g fasulye alıyor. Torba ne kadar ağırdır? @fig:kgl-add-bar toplamı bir şerit modeli olarak gösteriyor.

::: figure fig:kgl-add-bar {fig=s4-kgl-add-bar width=1}
Üstteki şeridin parçaları 1 kg 600 g ve 800 g'dır. Altındaki şerit aynı bütünü gram olarak gösterir: 1000 g, 1000 g ve 400 g.
:::

Önce gramları toplayın: $600 + 800 = 1400$ g. Bu 1000 g'dan fazladır, bu yüzden 1000 g'ı 1 kg'a çevirin: 1400 g, 1 kg 400 g eder. Şimdi kilogramları toplayın: $1 + 1 = 2$ kg. Böylece torbada 2 kg 400 g var.

İki ölçüyü önce grama da çevirebilirsiniz. Pirinç 1600 g'dır, bu yüzden $1600 + 800 = 2400$ g olur, bu da 2 kg 400 g eder. İki yol da aynı cevabı verir.

::: example ex:kgl-walk (Kütüphaneye iki yol)
Kim evinden kütüphaneye yürüyor. @fig:kgl-map iki yolu gösteriyor. Hangi yol daha kısadır, ne kadar?

*Cevap.* Birinci yol önce 1 km 200 m, sonra 850 m'dir. Metreler $200 + 850 = 1050$ m eder, bu da 1 km 50 m'dir. Böylece birinci yol 2 km 50 m, yani 2050 m'dir. İkinci yol $900 + 750 = 1650$ m, yani 1 km 650 m'dir. Sonra $2050 - 1650 = 400$ olur, bu yüzden dükkânın yanından geçen yol 400 m daha kısadır.
:::

::: figure fig:kgl-map {fig=s4-kgl-map width=1}
Kim'in evinden kütüphaneye giden iki yolun haritası. Bir yol parkın yanından geçer: 1 km 200 m ve 850 m. Öbür yol dükkânın yanından geçer: 900 m ve 750 m.
:::

::: pitfall pit:kgl-exchange (1050 m'de durmayın)
Canan, 1 km 200 m ile 850 m'yi toplar ve 1 km 1050 m yazar. Her sayı doğrudur ama cevap iyi yazılmamıştır, çünkü 1050 m, 1 km'den fazladır. Küçük birimdeki kısım 1000'den az olmalıdır. Bu yüzden 1000 m'yi 1 km'ye çevirin ve 2 km 50 m yazın.
:::

## Çıkarma

Eren'in 2 L meyve suyu olan bir sürahisi var. Arkadaşları için bardaklara 650 mL döküyor. Sürahide ne kadar meyve suyu kalır? @fig:kgl-pour içindeki resme bakın.

::: figure fig:kgl-pour {fig=s4-kgl-pour width=1}
2 L alan, her 100 mL'de bir çizgi bulunan iki sürahi. (a) Sürahi doludur: 2000 mL. (b) Eren 650 mL döktükten sonra su 1350 mL hizasındadır.
:::

650 mL'yi çıkaracak mililitre yok, bu yüzden litreleri mililitreye çevirin: 2 L, 2000 mL'dir. Sonra $2000 - 650 = 1350$ mL olur. Binler basamağındaki rakam 1'dir, bu yüzden 1350 mL, 1 L 350 mL eder.

::: example ex:kgl-take-away (Uzun bir yürüyüş)
Bir gölün çevresindeki patika 5 km uzunluğundadır. Canan bunun 3 km 700 m'sini yürüdü. Sona kadar ne kadar var?

*Cevap.* Metreye çevirin: 5 km, 5000 m'dir ve 3 km 700 m, 3700 m'dir. Sonra $5000 - 3700 = 1300$ m olur, yani 1300 m kalmıştır. Bu da 1 km 300 m'dir.
:::

## Oyun: Kilogramı tamamlama

2-4 oyuncu için bir oyun. On iki karta ihtiyacınız var. @fig:kgl-game içindeki gibi her karta bir kütle yazın.

::: figure fig:kgl-game {fig=s4-kgl-game width=0.85}
Oyunun on iki kartı, yüzü yukarı. Her kartın bir eşi vardır ve ikisi 1000 g eder.
:::

1. Kartları karıştırın ve dörderli 3 sıra hâlinde yüzü aşağı gelecek biçimde dizin.
2. Sıra size gelince iki kartı çevirin ve kütleleri toplayın.
3. İki kütle 1 kg ediyorsa toplamı yüksek sesle söyleyin, örneğin “350 g ile 650 g, 1000 g eder, yani 1 kg”. İki kartı alın ve bir tur daha oynayın.
4. 1 kg etmiyorsa iki kartı aynı yerde yeniden yüzü aşağı çevirin. Sıra sonraki oyuncuya geçer.
5. Bütün kartlar alınınca en çok kartı olan oyuncu kazanır.

@fig:kgl-game içinde her kartın eşini bulun. Hangi iki kart aynı kütleyi gösteriyor? Sonra mililitrelerle “Litreyi tamamlama” ya da metrelerle “Kilometreyi tamamlama” için yeni bir kart takımı hazırlayın.

::: check chk:kgl-add
1. 2 kg 700 g ile 1 kg 500 g'ı toplayın.
2. Bir şişede 1 L su var. Kim 350 mL içiyor. Ne kadar su kalır?
3. Bir yol 4 km uzunluğundadır. Bir otobüs 2 km 600 m gitti. Yolun geri kalanı ne kadardır?
:::
