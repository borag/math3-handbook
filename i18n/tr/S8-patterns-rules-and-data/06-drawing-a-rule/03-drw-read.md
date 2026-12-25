---
title: Bir kuralın grafiğini okuyun
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/03-drw-read.md
source_hash: "c797a99f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'teki Canan'ın taksisinde açılış 3 lira, her kilometre 2 liradır. Kuralı $2k + 3$'tür. Canan, 0 ile 8 km arası için ücretleri işaretler ve noktalardan geçen doğruyu çizer. @fig:drw-read onun grafiğini gösteriyor. Bir kuralın böyle çizilmiş resmine kuralın grafiği denir.

::: figure fig:drw-read {fig=s8-drw-read width=0.9}
Taksi ücretlerinin grafiği, $2k + 3$. İleri doğru (düz oklar): 6 km için ücret 15 liradır. Geriye doğru (kesikli oklar): ücret 11 lira ise yol 4 km'dir.
:::

Grafiği ileri doğru okumak için yatay eksen üzerinde girdiden başlayın. Dümdüz yukarı, kuralın doğrusuna kadar çıkın, sonra dümdüz yana, düşey eksene gidin. Çıktıyı orada okuyun. 6 km için ücret 15 liradır. Kuralla kontrol edin: $2 \times 6 + 3 = 15$.

Grafiği geriye doğru okumak için düşey eksen üzerinde çıktıdan başlayın. Dümdüz yana, kuralın doğrusuna kadar gidin, sonra dümdüz aşağı inin. 11 liralık ücret 4 km verir. Bu, Bölüm 4'teki geri çalışan makinenin resimle yapılmış hâlidir.

::: example ex:drw-read-half (Noktaların arası)
Taksiler uzaklığı kilometrenin onda birleriyle ölçer. 2.5 km'lik bir yolculuk, grafikte 2 ile 3 km'nin tam ortasındadır ve ücreti 7 ile 9 liranın tam ortasındadır: 8 lira. Kontrol edin: $2 \times 2.5 + 3 = 8$.
:::

::: example ex:drw-read-far (Tablodan daha uzağa)
Grafiğin doğrusu son noktanın ötesine de devam edebilir. Canan cetvelini noktaların üzerine koyar ve doğruyu uzatır. 10 km'de 23 lirayı okur. Kural da bununla uyuşur: $2 \times 10 + 3 = 23$.
:::

::: pitfall pit:drw-read-scale (Ölçeği okuyun)
Düşey eksende her aralık 2'yi gösterir. Eren kareleri sayar ve nokta 7.5 kare yukarıda olduğu için 6 km'nin 7.5 lira tuttuğunu söyler. Karelerin sayısını değil, ölçekteki sayıyı okuyun.
:::

::: check chk:drw-read
1. @fig:drw-read içindeki grafikle 3 km ve 7 km için ücreti bulun. Kuralla kontrol edin.
2. Hangi yolculuk 13 lira tutar?
3. Taksi ücretlerinin doğrusu neden orijinden geçmez?
:::
