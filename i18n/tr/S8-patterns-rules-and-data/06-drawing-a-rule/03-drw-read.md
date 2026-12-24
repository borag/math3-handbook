---
title: Bir kuralın grafiğini okuyun
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/03-drw-read.md
source_hash: "c797a99f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'teki Canan'ın taksisinde açılış 3, her kilometre 2 tutar. Kuralı $2k + 3$'tür. Canan, 0 ile 8 km arası için ücretleri işaretler ve noktalardan geçen doğruyu çizer. @fig:drw-read onun grafiğini gösteriyor. Bir kuralın bunun gibi bir resmi, kuralın grafiğidir.

::: figure fig:drw-read {fig=s8-drw-read width=0.9}
Taksi ücretlerinin grafiği, $2k + 3$. İleri doğru (düz kılavuz): 6 km 15 tutar. Geriye doğru (kesikli kılavuz): 11'lik ücret 4 km'lik bir yolculuktur.
:::

Grafiği ileri doğru okumak için yatay çizgi üzerinde girdiden başlayın. Dümdüz yukarı, kuralın doğrusuna kadar çıkın, sonra dümdüz yana, düşey çizgiye gidin. Çıktıyı orada okuyun. 6 km için ücret 15'tir. Kuralla kontrol edin: $2 \times 6 + 3 = 15$.

Grafiği geriye doğru okumak için düşey çizgi üzerinde çıktıdan başlayın. Dümdüz yana, kuralın doğrusuna kadar gidin, sonra dümdüz aşağı inin. 11'lik ücret 4 km verir. Bu, Bölüm 4'teki geri çalışan makinenin resimle yapılmış hâlidir.

::: example ex:drw-read-half (Noktaların arası)
Taksiler uzaklığı kilometrenin onda birleriyle ölçer. 2.5 km'lik bir yolculuk, grafikte 2 ile 3 km'nin tam ortasındadır ve ücreti 7 ile 9'un tam ortasındadır: 8. Kontrol edin: $2 \times 2.5 + 3 = 8$.
:::

::: example ex:drw-read-far (Tablodan daha uzağa)
Grafiğin doğrusu son noktanın ötesine de devam edebilir. Canan cetvelini noktaların üzerine koyar ve doğruyu uzatır. 10 km'de 23'ü okur. Kural da bununla uyuşur: $2 \times 10 + 3 = 23$.
:::

::: pitfall pit:drw-read-scale (Ölçeği okuyun)
Düşey çizginin adımı 2'dir. Eren kareleri sayar ve nokta 7.5 kare yukarıda olduğu için 6 km'nin 7.5 tuttuğunu söyler. Karelerin sayısını değil, ölçekteki sayıyı okuyun.
:::

::: check chk:drw-read
1. @fig:drw-read içindeki grafikle 3 km ve 7 km için ücreti bulun. Kuralla kontrol edin.
2. Hangi yolculuk 13 tutar?
3. Taksi ücretlerinin doğrusu neden orijinden başlamaz?
:::
