---
title: Aritmetik ortalamayla karşılaştırın
source: content/S8-patterns-rules-and-data/08-the-mean/05-fsh-compare.md
source_hash: "0f77fd73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim ve Eren uzun atlama yapıyor. Kim 3 kez atlıyor: 105, 115 ve 110 cm. Eren 4 kez atlıyor: 100, 110, 95 ve 115 cm. Hangi çocuk daha iyi atlıyor? Eren'in toplamı olan 420 cm, Kim'in toplamı olan 330 cm'den fazla ama Eren daha çok atlayış yaptı. Doğru bir karşılaştırma için @fig:fsh-jumps içindeki gibi aritmetik ortalamaları karşılaştırın.

::: figure fig:fsh-jumps {fig=s8-fsh-jumps width=1}
Kim'in 3 atlayışı ve Eren'in 4 atlayışı, cm cinsinden. Her nokta bir atlayıştır ve üçgen işaret aritmetik ortalamayı gösterir. Kim'in aritmetik ortalaması 110 cm, Eren'in aritmetik ortalaması 105 cm'dir.
:::

Kim'in aritmetik ortalaması $330 \div 3 = 110$ cm'dir. Eren'in aritmetik ortalaması $420 \div 4 = 105$ cm'dir. Ortalama atlayışta Kim 5 cm daha uzağa atlıyor. Aritmetik ortalama, her bir kişiye ne kadar düştüğünü söylediği için farklı büyüklükteki grupları karşılaştırmanızı sağlar.

::: example ex:fsh-classes (İki sınıf)
A sınıfında 25 çocuk var ve bu dönem 150 kitap okudular. B sınıfında 30 çocuk var ve 165 kitap okudular. B sınıfı daha çok kitap okudu ama çocuk başına A sınıfı $150 \div 25 = 6$ kitap, B sınıfı $165 \div 30 = 5.5$ kitap okudu.
:::

Aritmetik ortalama her zaman doğru bir fikir vermez. @fig:fsh-pocket, beş çocuğun bir haftalık harçlığını gösteriyor.

::: figure fig:fsh-pocket {fig=s8-fsh-pocket width=0.7}
Beş çocuğun bir haftalık harçlığı: 2, 2, 3, 3 ve 40 lira. Aritmetik ortalama 10 liradır ama beş çocuktan dördü 4 liradan azını alıyor.
:::

::: pitfall pit:fsh-one-large (Tek bir büyük sayı aritmetik ortalamayı çeker)
Harçlıkların toplamı 50'dir, bu yüzden aritmetik ortalama $50 \div 5 = 10$'dur. “Aritmetik ortalama 10” sözünü duyan yeni bir çocuk, çoğu çocuğun yaklaşık 10 aldığını düşünebilir. Oysa beş çocuktan dördü 2 ya da 3 alıyor. Tek bir büyük sayı aritmetik ortalamayı yukarı çeker. Bir aritmetik ortalamayı kullanmadan önce sayılara bakın.
:::

S13'te (Veri ve Olasılık) bir listenin ortasını anlatmanın, tek bir büyük sayıdan bu kadar etkilenmeyen başka yollarıyla tanışacaksınız.

## Oyun: Ortalama yakalama

2-4 oyuncu için, bir zar ve 1'den 10'a kadar sayı kartları (her sayıdan dört tane) gerekir.

1. Zarı atın. Üstteki sayı hedeftir.
2. Her oyuncuya 5 kart dağıtın.
3. Her oyuncu kartlarından 3 tanesini seçer ve @fig:fsh-game içindeki gibi aritmetik ortalamalarını bulur.
4. Aritmetik ortalaması hedefe en yakın olan oyuncu bir puan alır. İki oyuncu berabere kalırsa ikisi de puan alır. 5 puana ilk ulaşan oyuncu kazanır.

::: figure fig:fsh-game {fig=s8-fsh-game width=1}
“Ortalama yakalama” oyununun bir turu. Zar 6 gösteriyor. 2, 9, 5, 10 ve 4 kartlarından oluşan elde 9, 5 ve 4 kartlarının aritmetik ortalaması $(9 + 5 + 4) \div 3 = 6$'dır, yani hedefin kendisidir.
:::

Bir ipucu: kartlarınızı hızlı seçmek için “üstteki alttakine eşittir” kuralını (@prop:fsh-balance) kullanın. Hedef 6 ise 9 kartı 3 fazla, 5 kartı 1 eksik, 4 kartı 2 eksiktir.

::: check chk:fsh-compare
1. Mai 3 oyunda 12, 15 ve 18 puan alıyor. Sam 4 oyunda 14, 16, 10 ve 20 puan alıyor. Hangi çocuğun aritmetik ortalaması daha yüksek?
2. Bir partideki beş kişinin yaşları 8, 9, 9, 10 ve 64'tür. Yaşların aritmetik ortalamasını bulun. Bu sayı partiyi iyi anlatıyor mu?
3. “Ortalama yakalama” oyununda hedef 4 ve eliniz 1, 8, 3, 6 ve 10. Hangi 3 kart aritmetik ortalamayı 4 yapar?
:::
