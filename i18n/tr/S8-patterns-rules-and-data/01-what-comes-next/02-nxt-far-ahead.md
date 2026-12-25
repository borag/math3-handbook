---
title: Örüntüde çok ilerideki öğeler
source: content/S8-patterns-rules-and-data/01-what-comes-next/02-nxt-far-ahead.md
source_hash: "25eff9c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim 40. boncuğun rengini bilmek istiyor. Ama önce 40 boncuğu dizmek istemiyor. Eren, @fig:nxt-groups içindeki gibi boncukları numaralandırıyor. Beyaz boncuklar 3, 6, 9, 12 numaralı boncuklardır ve böyle devam eder. Bunlar 3'ün çarpım tablosundaki sayılardır, çünkü her tekrar eden birim beyaz bir boncukla biter.

::: figure fig:nxt-groups {fig=s8-nxt-groups width=1}
İlk 20 boncuk, numaralanmış ve 3'lü tekrar eden birimlere ayrılmış. 20. boncuk bir birimin ikinci boncuğudur, bu yüzden mordur.
:::

Demek ki 39. boncuk beyazdır, çünkü $13 \times 3 = 39$. 40. boncuk ondan sonra, yeni bir birimin ilk boncuğu olarak gelir. Mordur.

Bunu bir bölmeyle de söyleyebilirsiniz. $40 \div 3 = 13$ kalan 1. 13 tam birim ve 1 boncuk daha var. Bu boncuk bir birimin ilk boncuğudur, bu yüzden mordur.

::: proposition prop:nxt-far (Birimdeki yer)
Tekrarlayan bir örüntünün tekrar eden biriminde $k$ öğe var. $m$. öğeyi bulmak için $m$'yi $k$'ye bölün. Kalan $r$ ise $m$. öğe, birimin $r$. öğesiyle aynıdır. Kalan 0 ise $m$. öğe birimin son öğesidir.
:::

::: proof (Neden işe yarar)
Örüntüyü @fig:nxt-groups içindeki gibi birimlere ayırın. Her birimde $k$ öğe var. Bölme, $m$. öğeden önce kaç tam birim geldiğini söyler. Kalan ise $m$. öğenin sonraki birimin kaçıncı öğesi olduğunu söyler. Kalan 0 olduğunda $m$. öğe tam bir birimi bitirir.
:::

::: example ex:nxt-bead-20 (20. boncuk)
$20 \div 3 = 6$ kalan 2. Demek ki 20. boncuk bir birimin ikinci boncuğudur: mor. @fig:nxt-groups içinde kontrol edin.
:::

::: example ex:nxt-white-beads (Kaç beyaz boncuk?)
40 boncuklu kolyede 13 tam birim ve 1 boncuk daha var. Her birimde 1 beyaz boncuk var ve fazladan boncuk mor. Demek ki Kim'e 13 beyaz boncuk ve $40 - 13 = 27$ mor boncuk gerekiyor.
:::

Haftanın günleri de 7 günlük bir birimle aynı biçimde işler. @fig:nxt-week iki haftanın günlerini bir şerit üzerinde gösteriyor.

::: figure fig:nxt-week {fig=s8-nxt-week width=1}
Bugün pazartesi. Bugünden sonraki günler 1, 2, 3 diye numaralanır ve böyle devam eder. Pazartesiden 7 gün sonraki gün yine pazartesidir.
:::

::: example ex:nxt-days (30 gün sonra)
Bugün pazartesi. 30 gün sonra hangi gün olur? $30 \div 7 = 4$ kalan 2. 4 tam haftadan sonra yine pazartesi olur. Sonra 2 gün daha: salı, çarşamba. Demek ki 30 gün sonra çarşamba olur.
:::

::: pitfall pit:nxt-remainder-zero (Kalan 0)
Canan 39. boncuğu buluyor: $39 \div 3 = 13$ kalan 0. “Kalan 0, demek ki boncuk yok” diyor. Ama 39. boncuk orada. 13. birimin son boncuğudur, bu yüzden beyazdır.
:::

## Oyun: 50. yerde ne var?

İki kişilik bir oyun. Her oyuncunun iki ya da üç renkte 12 karosu ya da düğmesi ve onları saklamak için bir kitabı var. A oyuncusu kitabın arkasında tekrarlayan bir örüntü yapar ve yalnızca ilk 6 öğeyi gösterir. B oyuncusu tekrar eden birimi ve bir bölmeyle 50. öğenin rengini söyler. Sonra A oyuncusu kontrol etmek için örüntüyü yeterince uzatır ya da birimlerle sayar. Doğru cevap bir puan kazandırır. Sonra yer değiştirin. 5 puana ilk ulaşan oyuncu kazanır. @fig:nxt-game bir turu gösteriyor.

::: figure fig:nxt-game {fig=s8-nxt-game width=1}
Oyunun bir turu. A oyuncusu 6 karo gösteriyor, örüntünün geri kalanı bir kitabın arkasında. Birimde 3 karo var, bu yüzden 50. karo birimin 2. karosuyla aynıdır.
:::

::: check chk:nxt-far
1. Kim'in kolyesinin 25. boncuğu ne renk? 33. boncuğu ne renk?
2. Bir örüntünün tekrar eden birimi kırmızı, mavi, yeşil, sarı. 18. öğe ne renk?
3. Bugün cuma. 15 gün sonra hangi gün olur?
:::
