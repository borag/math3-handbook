---
title: İndirimler
source: content/S6-decimals-and-percent/10-percent-of-amount/03-pcof-discounts.md
source_hash: "0085d3e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkânda indirim var. Bir tabelada “%20 indirim” yazıyor. Şimdi ne kadar ödersiniz?

## İndirim ve ödenecek fiyat

İndirim, dükkânın fiyattan düştüğü paydır. “%20 indirim” tabelası, indirimin fiyatın %20'si olduğunu söyler. Ödenecek fiyatı bulmak için önce indirimi bulun, sonra onu fiyattan çıkarın.

Kim, 80 tutan bir palto istiyor. Paltoda %20 indirim var. @fig:pcof-discount içindeki resme bakın.

::: figure fig:pcof-discount {fig=s6-pcof-discount width=0.95}
Paltonun fiyatını gösteren şerit, 80, her biri 16 olan 5 eşit parçaya bölünmüş, çünkü %20 beşte birdir. Dört parça boyalı: Kim 64 öder, bu da fiyatın %80'idir. Bir parça taralı: 16'lık indirim, yani %20.
:::

%20, $\frac{1}{5}$ eder, bu yüzden indirim $80 \div 5 = 16$'dır. Kim $80 - 16 = 64$ öder.

Şerit ikinci bir yolu da gösterir. Fiyat %100'dür. İndirim %20 olduğundan Kim, @prop:pcent-parts-add gereğince fiyatın geri kalan $\%(100 - 20) = \%80$'ini öder. %80, 5 parçanın 4'üdür, bu yüzden $4 \times 16 = 64$ öder. İki yol da 64 verir. Cevabı bulmak için bir yolu, kontrol etmek için öbür yolu kullanabilirsiniz.

@fig:pcof-tags bir indirimdeki dört fiyat etiketini gösteriyor.

::: figure fig:pcof-tags {fig=s6-pcof-tags width=0.95}
Dört fiyat etiketi. A: 60, %50 indirim. B: 80, %25 indirim. C: 120, %10 indirim. D: 250, %20 indirim.
:::

::: example ex:pcof-tags (Bir indirim)
@fig:pcof-tags içindeki her etiket için indirimi ve ödenecek fiyatı bulun.

*Cevap.* A: 60'ın %50'si 60'ın yarısıdır, yani 30. $60 - 30 = 30$ ödersiniz. B: 80'in %25'i 80'in dörtte biridir, yani 20. $80 - 20 = 60$ ödersiniz. C: 120'nin %10'u 12'dir. $120 - 12 = 108$ ödersiniz. D: 250'nin %20'si $250 \div 5 = 50$'dir. $250 - 50 = 200$ ödersiniz.
:::

## Aynı yüzde, farklı indirim

30'luk bir fiyatta %10 indirim 3'tür. 300'lük bir fiyatta %10 indirim 30'dur. Yüzde aynıdır ama indirim aynı değildir. Yüzde, kendi bütününün bir parçasıdır ve burada bütün fiyattır.

::: pitfall pit:pcof-not-minus (%20 indirim, 20 eksik demek değildir)
Eren, 150 tutan ve %20 indirimli bir çanta görüyor. “$150 - 20 = 130$ öderim” diyor. Ama 20 bir yüzdedir, bir para miktarı değil. İndirim 150'nin %20'sidir, yani $150 \div 5 = 30$. Eren $150 - 30 = 120$ öder.
:::

::: example ex:pcof-two-shops (İki dükkân)
A dükkânı bir topu %25 indirimle 60'a satıyor. B dükkânı aynı topu %10 indirimle 50'ye satıyor. Top nerede daha ucuz?

*Cevap.* A dükkânında indirim 60'ın %25'idir, yani 15. Top $60 - 15 = 45$ tutar. B dükkânında indirim 50'nin %10'udur, yani 5. Top $50 - 5 = 45$ tutar. İki fiyat aynıdır. Büyük yüzde her zaman daha düşük fiyat vermez, çünkü indirimden önceki fiyatlar aynı değildir.
:::

## Oyun: İndirim günü

Oyuncu sayısı: 2'den 4'e kadar. 20, 40, 60, 80, 100 ve 200 yazan 6 fiyat kartına ve %10, %20, %25, %50 ve %75 yazan 5 yüzde kartına ihtiyacınız var. Her birinden iki takım yapın ve fiyat kartlarını ve yüzde kartlarını iki destede tutun.

1. Her desteyi karıştırın ve yüzü aşağı bakacak biçimde koyun.
2. Her turda her oyuncu bir fiyat kartı ve bir yüzde kartı alır.
3. Her oyuncu indirimi bulur: fiyatın o yüzdesi. Nasıl bulduğunuzu söyleyin.
4. Diğer oyuncular kontrol eder. En büyük indirimi bulan oyuncu 1 puan alır. Beraberlik varsa bu oyuncuların her biri 1 puan alır.
5. Kartları geri koyun, desteleri karıştırın ve yeniden oynayın. 5 puana ilk ulaşan oyuncu kazanır.

@fig:pcof-game bir turu gösteriyor.

::: figure fig:pcof-game {fig=s6-pcof-game width=0.75}
İndirim günü oyunundan bir tur. Eren'de 80 fiyat kartı ve %25 yüzde kartı var. Canan'da 200 fiyat kartı ve %10 yüzde kartı var.
:::

Eren'in indirimi 80'in dörtte biridir, yani 20. Canan'ın indirimi 200'ün %10'udur, bu da 20'dir. Berabere kaldılar ve ikisi de bir puan alır.

Oyun hakkında konuşun. Küçük bir fiyatta %75, büyük bir fiyatta %10'dan daha mı iyidir? Hangi kart çiftleri en büyük indirimi verir?

::: check chk:pcof-discounts
1. Bir oyun 40 tutuyor ve %25 indirimli. İndirimi ve ödenecek fiyatı bulun.
2. Bir bisiklet 200 tutuyor ve %10 indirimli. Fiyatın yüzde kaçını ödersiniz? Bu ne kadar eder?
3. Canan, %10 indirimli 90'lık bir gömleğin 80 tuttuğunu söylüyor. Haklı mı? Nedenini söyleyin.
:::
