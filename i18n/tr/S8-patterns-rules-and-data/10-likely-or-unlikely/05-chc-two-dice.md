---
title: İki zarın toplamları
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/05-chc-two-dice.md
source_hash: "101c05ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atın ve gelen sayıları toplayın. Toplam 2'den 12'ye kadar herhangi bir sayı olabilir. Bütün toplamlar eş olasılıklı mı? Eren öyle düşünüyor: “11 toplam var, bu yüzden her birinin olasılığı 11'de 1.”

Bunu öğrenmek için iki zar atılınca olabilecek bütün durumları sayın. İlk zar için 6 durum var ve bunların her biri için ikinci zarda da 6 durum var. Böylece $6 \times 6 = 36$ durum vardır ve bunların hepsi eş olasılıklıdır. @fig:chc-table bu 36 durumun hepsini toplamlarıyla gösteriyor.

::: figure fig:chc-table {fig=s8-chc-table width=0.55}
İki zar atılınca olabilecek 36 durum ve toplamları. 7 toplamını veren 6 durum dolu çizilmiştir.
:::

7 toplamı 6 farklı biçimde gelir: $1 + 6$, $2 + 5$, $3 + 4$, $4 + 3$, $5 + 2$ ve $6 + 1$. Bu yüzden olasılığı 36'da 6'dır, yani $\frac{1}{6}$. 2 toplamı yalnızca 1 biçimde gelir, $1 + 1$, bu yüzden olasılığı 36'da 1'dir. 12 toplamı da 1 biçimde gelir.

| Toplam | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Durum sayısı | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

::: pitfall pit:chc-eleven (On bir toplam eş olasılıklı değildir)
Eren, olası durumları değil, toplamları saydı. 11 toplam eş olasılıklı değildir, bu yüzden olasılığı bulmak için onları sayamazsınız. İki zarın 36 durumunu sayın. $3 + 4$ ile $4 + 3$ iki farklı durumdur: ilk zar 3 gösterebilir ya da 4 gösterebilir.
:::

::: check chk:chc-two-dice
1. İki zar kaç farklı biçimde 9 toplamını verir? Bu toplamın olasılığı nedir?
2. İki zarla hangisi daha olasıdır: 4 toplamı mı, 10 toplamı mı?
3. İki zarın aynı sayıyı göstermesinin olasılığı nedir?
:::

## Oyun: Toplamların yarışı

2-4 oyuncu için; iki zar, 11 sayma pulu ve 2'den 12'ye kadar toplamlar için her biri 5 adım uzunluğunda 11 kulvarlı bir tahta gerekir. Tahta @fig:chc-race içindeki gibidir.

1. Her oyuncu 2'den 12'ye kadar numaralı atlardan bazılarını seçer. Her oyuncunun at sayısı eşit olmalıdır. Diğer atları kenara koyun.
2. Sırayla iki zarı atın. Gelen toplamın atı, sahibi hangi oyuncu olursa olsun, bir adım ilerler.
3. Atı bitiş çizgisini ilk geçen oyuncu yarışı kazanır.

::: figure fig:chc-race {fig=s8-chc-race width=0.66}
Birkaç atıştan sonra toplamların yarışı. 7 numaralı at önde, 2 ve 12 numaralı atlar henüz yerinden oynamadı.
:::

Birkaç yarış oynayın. Hangi atlar en sık kazanıyor? Bir sonraki yarıştan önce atlarınızı durum sayıları tablosuna bakarak seçin.
