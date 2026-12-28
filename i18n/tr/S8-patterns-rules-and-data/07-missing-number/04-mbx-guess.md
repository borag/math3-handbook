---
title: Tahmin edin, kontrol edin, düzeltin
source: content/S8-patterns-rules-and-data/07-missing-number/04-mbx-guess.md
source_hash: "8166b5cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim bir sayı tutuyor. Sayıyı kendisiyle çarpıyor, sonra sonuca sayının kendisini ekliyor. 90 buluyor. Sayısı kaç? Denklem $\square \times \square + \square = 90$. Burada kutu üç yerde duruyor, bu yüzden geri alınacak tek bir adım yok. Eren başka bir yöntem kullanıyor: tahmin etme, kontrol etme ve düzeltme. Kutuya bir tahmin koyuyor ve sol tarafı hesaplıyor. Sonuç çok küçükse daha büyük bir sayı deniyor. Sonuç çok büyükse daha küçük bir sayı deniyor. @fig:mbx-guess içindeki resim Eren'in tahminlerini gösteriyor.

::: figure fig:mbx-guess {fig=s8-mbx-guess width=1}
$\square \times \square + \square = 90$ için tahmin, kontrol ve düzeltme. (a) Tahminlerin ve sonuçlarının tablosu. (b) Dört tahmin bir sayı doğrusu üzerinde: önce 5, sonra 10, sonra 8, sonra 9. Her kontrol, bir sonraki tahminin daha büyük mü yoksa daha küçük mü olması gerektiğini gösterir.
:::

İlk tahmini 5: $5 \times 5 + 5 = 30$, çok küçük. İkinci tahmini 10: $10 \times 10 + 10 = 110$, çok büyük. Demek ki sayı 5 ile 10 arasında. 8'i deniyor: $64 + 8 = 72$, çok küçük. 9'u deniyor: $81 + 9 = 90$. Bu doğru, yani Kim'in sayısı 9.

“Çok küçük” sonucu neden daha büyük bir tahmin ister? Kutudaki sayı büyüyünce sol tarafın her parçası büyür, bu yüzden sonuç tahminle birlikte artar. Bunu @prop:mbx-one-answer önermesinde de görürsünüz. Böylece her kontrol size hangi yöne gitmeniz gerektiğini söyler.

::: example ex:mbx-card (40 karelik bir kart)
Bir kart bir dikdörtgendir. Uzunluğu genişliğinden 3 cm fazladır ve kenarı 1 cm olan tam 40 kareyle kaplanır. Genişliği kaç cm'dir? @fig:mbx-card içindeki gibi genişliği tahmin edin, uzunluğu bulmak için 3 ekleyin ve ikisini çarpın. 4'ü tahmin edin: $4 \times 7 = 28$, çok küçük. 6'yı tahmin edin: $6 \times 9 = 54$, çok büyük. 5'i tahmin edin: $5 \times 8 = 40$. Kartın genişliği 5 cm, uzunluğu 8 cm'dir.
:::

::: figure fig:mbx-card {fig=s8-mbx-card width=1}
Kart için üç tahmin. Her dikdörtgenin uzunluğu genişliğinden 3 cm fazladır. (a) Genişlik 4: 28 kare. (b) Genişlik 6: 54 kare. (c) Genişlik 5: 40 kare, doğru olan budur.
:::

::: pitfall pit:mbx-wild (Plansız tahmin)
Eren'in arkadaşı önce 3'ü, sonra 20'yi, sonra 7'yi deniyor ve sonuçlara hiç bakmıyor. Her kontrol size hangi yöne gitmeniz gerektiğini söyler. Bir sonraki tahmininizi, çok küçük çıkan son tahminle çok büyük çıkan son tahminin arasında tutun.
:::

::: check chk:mbx-guess
1. Kutuyu bulun: $\square \times \square = 144$.
2. Tahmin, kontrol ve düzeltme yöntemini kullanın: $\square \times \square + \square = 56$.
3. 6 ve 7 gibi art arda gelen iki doğal sayının çarpımı 132'dir. Bu sayılar nedir?
:::
