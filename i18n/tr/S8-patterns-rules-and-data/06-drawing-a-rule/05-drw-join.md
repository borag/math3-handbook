---
title: Noktaları birleştirelim mi, birleştirmeyelim mi?
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/05-drw-join.md
source_hash: "625d10f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çubuk örüntüsündeki noktalar bir doğru üzerindedir. Ama Kim onları birleştirmez. Çubuklarla 2.5 kare yapamazsınız, bu yüzden $(2, 7)$ ile $(3, 10)$ arasında bir nokta yoktur. Kural yalnızca kare sayısı bir doğal sayı olduğunda anlamlıdır.

Taksi farklıdır. Bir yolculuk 2.5 km uzunluğunda olabilir ve bunun bir ücreti vardır. Bu yüzden noktaların arasındaki doğrunun her noktasının bir anlamı vardır. Taksi için Canan noktaları bir doğruyla birleştirir.

::: example ex:drw-candle (Bir mum yanıp kısalıyor)
Bir mum 20 cm boyundadır. Yandığı her saatte 2 cm kısalır. $h$ saat sonra boyu $20 - 2h$ cm olur. Her basamak 1 birim sağa ve 2 birim aşağı gider, bu yüzden doğru sağa doğru aşağı iner. Mum her an yanar ve 1.5 saat sonra boyu 17 cm olur. Bu yüzden noktalar, @fig:drw-join içindeki (b) resminde olduğu gibi birleştirilir.
:::

::: figure fig:drw-join {fig=s8-drw-join width=1}
(a) Kare sıralarının çubukları: yarım kare olmadığı için noktalar ayrı kalır. (b) Her saat 2 cm yanan 20 cm boyunda bir mum: mumun her an bir boyu olduğu için noktalar birleştirilir.
:::

Şunu sorun: “İki girdi arasındaki bir sayı anlamlı mı?” Anlamlıysa noktaları birleştirin. Kişi, bilet ya da kare sayısı gibi yalnızca doğal sayılar anlamlıysa noktaları ayrı bırakın.

::: pitfall pit:drw-join-all (Her seferinde birleştirmek)
Eren otobüs bileti fiyatının noktalarını birleştirir: 1 bilet 3 lira, 2 bilet 6 lira tutar. Onun doğrusu 1.5 biletin 4.5 lira tuttuğunu söyler. Kimse yarım bilet satmaz. Noktaları ayrı bırakın.
:::

## Oyun: Doğrumun kuralı

Kareli kâğıt, cetvel, kalem ve iki oyuncu gerekir.

1. Her oyuncu, yatayda 0'dan 10'a, düşeyde 0'dan 20'ye kadar, düşeyde her aralığın 2'yi gösterdiği bir ızgara çizer.
2. Birinci oyuncu, düşey eksen üzerinde bir doğal sayıdan başlayan ve her 1 birim sağa gidişte aynı sayıda birim yükselen bir doğru çizer. Kuralını söylemez. @fig:drw-game bu türden bir doğruyu gösteriyor.
3. İkinci oyuncu doğrunun kuralını “$\times d$, sonra $+ c$” biçiminde söylemelidir. Bir nokta isteyebilir: “4 için çıktı nedir?”
4. Kuralı doğrunun iki noktasında deneyin. Uyuyorsa turu o kazanır. Sonra yer değiştirin.

::: figure fig:drw-game {fig=s8-drw-game width=0.8}
“Doğrumun kuralı” oyunundan bir tur. Doğru, düşey ekseni 3'te keser ve tahmin eden oyuncu 4 için çıktıyı sordu: 15. Kural nedir?
:::

::: check chk:drw-join
1. Birleştirilir mi, birleştirilmez mi? (a) 1, 2 ya da 3 sinema biletinin fiyatı. (b) Dakikada 10 litre dolan bir küvetteki su. (c) 1, 2 ya da 3 köpeğin bacak sayısı.
2. @ex:drw-candle örneğindeki mum kaç saat sonra 12 cm boyunda olur? Ne zaman tamamen yanıp biter?
3. @fig:drw-game içindeki turda kural nedir?
:::
