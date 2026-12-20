---
title: İki zarın toplamları
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/05-chc-two-dice.md
source_hash: "101c05ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atın ve gelen sayıları toplayın. Toplam 2'den 12'ye kadar herhangi bir sayı olabilir. Bütün toplamlar eş olasılıklı mı? Ben öyle düşünüyor: “11 toplam var, bu yüzden her birinin olabilirliği 11'de 1.”

Bunu öğrenmek için iki zarın düşebileceği yolları sayın. İlk zarın 6 yolu var ve bunların her biri için ikinci zarın da 6 yolu var. Böylece $6 \times 6 = 36$ yol vardır ve bunların hepsi eş olasılıklıdır. @fig:chc-table bu 36 yolun hepsini toplamlarıyla gösteriyor.

::: figure fig:chc-table {fig=s8-chc-table width=0.55}
İki zarın düşebileceği 36 yol ve toplamları. 7 toplamını veren 6 yol dolu çizilmiştir.
:::

7 toplamı 6 yolla gelir: $1 + 6$, $2 + 5$, $3 + 4$, $4 + 3$, $5 + 2$ ve $6 + 1$. Bu yüzden olabilirliği 36'da 6'dır, yani $\frac{1}{6}$. 2 toplamı yalnızca 1 yolla gelir, $1 + 1$, bu yüzden olabilirliği 36'da 1'dir. 12 toplamı da 1 yolla gelir.

| Toplam | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Yol sayısı | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

::: pitfall pit:chc-eleven (On bir toplam eş olasılıklı değildir)
Ben, zarların düşme yollarını değil, toplamları saydı. 11 toplam eş olasılıklı değildir, bu yüzden olabilirliği bulmak için onları sayamazsınız. İki zarın 36 yolunu sayın. $3 + 4$ ile $4 + 3$ iki farklı yoldur: ilk zar 3 gösterebilir ya da 4 gösterebilir.
:::

::: check chk:chc-two-dice
1. İki zar kaç yolla 9 toplamını verir? Bu toplamın olabilirliği nedir?
2. İki zarla hangisi daha olasıdır: 4 toplamı mı, 10 toplamı mı?
3. İki zarın aynı sayıyı göstermesinin olabilirliği nedir?
:::

## Oyun: Toplamların yarışı

2 ile 4 oyuncu için; iki zar, 11 sayma pulu ve 2'den 12'ye kadar toplamlar için her biri 5 adım uzunluğunda 11 kulvarlı bir tahta gerekir. Tahta @fig:chc-race içindeki gibidir.

1. Her oyuncu 2'den 12'ye kadar numaralı atlardan bazılarını seçer. Her oyuncunun at sayısı eşit olmalıdır. Diğer atları kenara koyun.
2. Sırayla iki zarı atın. Gelen toplamın atı, sahibi hangi oyuncu olursa olsun, bir adım ilerler.
3. Bitiş çizgisini ilk geçen at, yarışı sahibi için kazanır.

::: figure fig:chc-race {fig=s8-chc-race width=0.66}
Birkaç atıştan sonra toplamların yarışı. 7 numaralı at önde, 2 ve 12 numaralı atlar henüz yerinden oynamadı.
:::

Birkaç yarış oynayın. Hangi atlar en sık kazanıyor? Bir sonraki yarıştan önce atlarınızı yol sayıları tablosuna bakarak seçin.
