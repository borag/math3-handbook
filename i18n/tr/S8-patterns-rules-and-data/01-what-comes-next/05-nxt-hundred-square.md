---
title: Yüzlük tablodaki ve takvimdeki örüntüler
source: content/S8-patterns-rules-and-data/01-what-comes-next/05-nxt-hundred-square.md
source_hash: "6e0582f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yüzlük tablonun her satırında 10 sayı vardır. Bu yüzden bir sayının altındaki sayı 10 fazladır, sağındaki sayı ise 1 fazladır. Canan, 2, 5, 8, 11 diye devam eden listeyi bir yüzlük tabloda boyuyor. Liste 3'er 3'er artıyor. @fig:nxt-square sonucu gösteriyor.

::: figure fig:nxt-square {fig=s8-nxt-square width=0.62}
Bir yüzlük tabloda boyanmış 2, 5, 8, 11 diye devam eden liste. Boyalı hücreler sola doğru aşağı inen eğik çizgiler oluşturuyor.
:::

Boyalı hücreler eğik çizgiler oluşturuyor. Neden? 5'e ve 14'e bakın. 14, 5'ten 9 fazladır ve 9, 3'lük 3 sıçramadır. Tabloda 9 fazlası, bir satır aşağıda ve bir hücre soldadır. Bu yüzden boyalı hücreler aşağı ve sola doğru gider.

Takvim de aynı biçimde işler ama her satırında 7 sayı vardır. @fig:nxt-calendar bir ayın günlerini gösteriyor.

::: figure fig:nxt-calendar {fig=s8-nxt-calendar width=0.75}
Bir takvimde bir ayın günleri ve dört tarihin çevresinde bir kutu: 9, 10, 16 ve 17.
:::

::: proposition prop:nxt-calendar (Bir hafta sonra)
Bir takvimde bir tarihin altındaki tarih 7 fazladır. Sağındaki tarih 1 fazladır.
:::

::: proof (Neden işe yarar)
Takvimin her satırı bir haftadır ve bir haftada 7 gün vardır. Bir tarihin altındaki tarih, sonraki haftanın aynı günüdür, yani 7 gün sonradır. Sağındaki tarih sonraki gündür.
:::

::: example ex:nxt-box-sums (Dört tarihlik bir kutu)
@fig:nxt-calendar içindeki kutuya bakın. Bir çapraz üzerindeki tarihlerin toplamı $9 + 17 = 26$'dır. Öbür çapraz üzerindeki tarihlerin toplamı da $10 + 16 = 26$'dır. Bu, dört tarihlik her kutu için geçerlidir. Sol üstteki tarihe “ilk tarih” deyin. Öbür tarihler ondan 1 fazla, 7 fazla ve 8 fazladır. Bir çaprazda ilk tarih ve onun 8 fazlası var. Öbür çaprazda 1 fazlası ve 7 fazlası var ve $1 + 7 = 8$. Böylece iki toplam da ilk tarihin iki katının 8 fazlasıdır.
:::

::: pitfall pit:nxt-ten-not-seven (Takvim yüzlük tablo değildir)
Eren “12'nin altındaki tarih 22” diyor. Bu, her satırında 10 sayı olan yüzlük tabloda doğrudur. Takvimin her satırında 7 sayı vardır, bu yüzden 12'nin altındaki tarih 19'dur.
:::

::: check chk:nxt-hundred-square
1. @fig:nxt-square içindeki yüzlük tabloda 50 boyalı mı? 52 boyalı mı? Sıçramayla açıklayın.
2. @fig:nxt-calendar içindeki takvimde 20'nin altında hangi tarih var? 25'in iki satır üstündeki tarih hangisi?
3. 4, 5, 11 ve 12'nin çevresine bir kutu çizin. İki çaprazdaki toplamların eşit olduğunu kontrol edin.
:::
