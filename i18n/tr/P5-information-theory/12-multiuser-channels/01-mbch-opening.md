---
title: İki kişi aynı anda konuşuyor
source: content/P5-information-theory/12-multiuser-channels/01-mbch-opening.md
source_hash: "960ae30a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Anna ve Eren'in her biri tek bir alıcıya bit göndermek istiyor. Her adımda ikisi de bir 0 ya da bir 1 gönderir ve alıcı yalnızca toplamı görür. Toplam 0, 1 ya da 2'dir. 0 ise alıcı ikisinin de 0 gönderdiğini, 2 ise ikisinin de 1 gönderdiğini bilir. Toplam 1 ise bitlerin farklı olduğunu bilir, ama 1'in kimin biti olduğunu bilmez.

Temkinli plan, sırayla konuşmaktır. Eren 0 gönderirken toplam Anna'nın bitidir, sonraki adımda ise Eren'in bitidir. O zaman her adımda ikisinden birlikte bir bit, hiç hatasız ulaşır.

İkisi de her zaman konuşursa ne olur? Bitler bağımsız ve hilesiz olsun. 0, 1 ve 2 toplamlarının olasılıkları, @fig:mbch-adder içindeki gibi, $\frac14$, $\frac12$ ve $\frac14$'tür. Demek ki toplamın entropisi 1.5 bittir ve toplamı iki bit belirler. @ex:mutu-two-bits gereğince alıcı her adımda çift hakkında 1.5 bit öğrenir. Bu, sırayla konuşmaktan yarım bit fazladır.

Ama bu 1.5 bit henüz bir mesaj değildir. Toplamların yarısı 1'dir ve o zaman alıcı kimin ne gönderdiğini bilmez. Anna ve Eren kelimelerini, sonunda neredeyse her şey okunabilecek biçimde seçebilir mi? Birbirleriyle konuşamazlar ve her biri iki mesajdan yalnızca birini bilir.

Küçük bir kod, bir şey kazanılabileceğini gösterir. İki adımda Anna 00 ve 11 kelimelerinden birini, Eren ise 00, 01 ve 10 kelimelerinden birini gönderir. Olanaklı altı toplam şunlardır:
$$ 00, \; 01, \; 10, \; 11, \; 12, \; 21 . $$ {#eq:mbch-six-sums}
Hepsi farklıdır. Demek ki alıcı iki kelimeyi de hiç hatasız bulur. İki adımda altı çiftten birini alır ve bu, her adım için $\frac12 \log 6 = 1.292$ bittir.

Bu bölüm üç soruyu cevaplıyor.

1. *İki gönderici hangi oran çiftlerine aynı anda ulaşabilir?* Cevap artık bir sayı değil, düzlemde bir kümedir (@sec:mbch-mac kısmından @sec:mbch-mac-converse kısmına kadar). İki bitin toplamı için bu küme $R_1 + R_2 = 1.5$ olan çiftler içerir, üstündeki hiçbir çifti içermez. @sec:mbch-gaussian-mac kısmında normal gürültülü iki telsiz göndericisi vardır.
2. *Bir gönderici ve iki alıcı için ne olur?* Bir verici, yakındaki alıcıya bir şey, uzaktakine başka bir şey söylemek ister. @sec:mbch-broadcast kısmından @sec:mbch-degraded-converse kısmına kadar, bir alıcının ötekinin gürültülü bir kopyası olduğu durumu çözüyoruz.
3. *Genel ağlar için ne olur?* Orada cevaplar erken biter. @sec:mbch-open, 2026'nın sonunda neyin bilindiğini söyler.

::: check chk:mbch-opening
1. @eq:mbch-six-sums kodunda Anna 11, Eren 01 gönderiyor. Alıcı ne görür ve iki kelimeyi nasıl bulur?
2. Eren'in listesine dördüncü kelime olan 11 de eklenebilir mi?
3. Anna hilesiz bitler gönderiyor, Eren ise her zaman 1 gönderiyor. Alıcı her adımda kaç bit öğrenir?
:::
