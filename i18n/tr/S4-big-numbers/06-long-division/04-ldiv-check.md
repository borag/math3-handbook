---
title: Çarpma ile kontrol
source: content/S4-big-numbers/06-long-division/04-ldiv-check.md
source_hash: "bdc97cfa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölme ile çarpma birbirinin ters işlemidir. S3'te $12 \div 3 = 4$ sonucunu $4 \times 3 = 12$ ile kontrol etmiştiniz. Aynı kontrol yazılı bölme için de işe yarar ve Bölüm 5'teki alt alta çarpmayı kullanır.

## Bölüm çarpı bölen, artı kalan

Canan $757 \div 4 = 189 \text{ kalan } 1$ buldu. Şimdi kontrol ediyor. @fig:s4-ldiv-check-bar içindeki gibi dört tepsinin her birinde 189 var ve 1 tanesi masada kalıyor. Demek ki 757'nin tamamı $4 \times 189$ ve 1 fazlası olmalı.

::: figure fig:s4-ldiv-check-bar {fig=s4-ldiv-check-bar width=1}
757, 189'luk 4 eşit parçadan ve 1 kalandan oluşur. Parçalar ölçekli çizilmedi.
:::

Canan çarpar: $189 \times 4 = 756$. Sonra kalanı ekler: $756 + 1 = 757$. Bu sayı bölünendir, yani bölme doğrudur.

::: proposition prop:ldiv-check (Çarpma ile kontrol)
Kalanlı bir bölmede bölüm çarpı bölen, artı kalan, bölüneni verir. Kalan bölenden küçüktür. İkisi de doğruysa bölme doğrudur.
:::

::: proof (Neden işe yarar)
@fig:s4-ldiv-check-bar içindeki gibi bölüneni, bölen kaçsa o kadar tepsiye paylaştırın ve artanı masada bırakın. Her tepside bölüm kadar var, yani tepsilerde bölüm çarpı bölen kadar var. Masada kalan duruyor. Hepsi birlikte bölünenin tamamıdır. Kalan bölen kadar büyük olsaydı her tepsiye bir tane daha konabilirdi. Bu yüzden kalan bölenden küçüktür.
:::

::: example ex:ldiv-check-935 (İşe yarayan bir kontrol)
Eren $935 \div 4 = 233 \text{ kalan } 3$ buluyor. Kontrol: $233 \times 4 = 932$ ve $932 + 3 = 935$. Kalan 3, 4'ten küçüktür. Demek ki Eren haklı.
:::

::: example ex:ldiv-check-wrong (Hatayı bulan bir kontrol)
Kim $1236 \div 4 = 39$ buluyor. Kontrol: $39 \times 4 = 156$ ve 156, 1236 değildir. Demek ki bölüm yanlış. Kim bölmeyi yeniden yapar ve unuttuğu 0'ı bulur: $1236 \div 4 = 309$. Kontrol: $309 \times 4 = 1236$.
:::

## Kontrolün iki parçası

::: pitfall pit:ldiv-big-remainder (Fazla büyük bir kalan)
Canan $757 \div 4 = 188 \text{ kalan } 5$ buluyor. Kontrol ediyor: $188 \times 4 = 752$ ve $752 + 5 = 757$. Toplam doğru. Ama kalan 5, bölen 4'ten büyüktür, yani her tepsiye bir tane daha konabilir. Doğru cevap $189 \text{ kalan } 1$ olur. İki parçayı da her zaman kontrol edin.
:::

Kontrol, başlamadan önce hızlı bir deneme de sağlar. Bölüm çarpı bölen, bölünene yakındır. Bu yüzden $816 \div 8$ işleminin sonucu 100'den biraz fazladır, çünkü $100 \times 8 = 800$. 12 cevabı çok küçüktür.

::: check chk:ldiv-check
1. $695 \div 4 = 173 \text{ kalan } 3$ sonucunu çarparak kontrol edin.
2. Eren $852 \div 6 = 141 \text{ kalan } 6$ diyor. Kontrolü tutuyor mu? Cevabı doğru mu?
3. Bir sayı 7'ye bölününce bölüm 48, kalan 5 oluyor. Bu sayı kaçtır?
:::
