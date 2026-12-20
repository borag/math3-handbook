---
title: "Karesel ortalama"
source: content/S22-statistics/03-standard-deviation/01-sdv-rms.md
source_hash: "a2609640"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir listenin değerleri ortalamalarından ne kadar uzakta durur? Her $x_i$ değerinin [[deviation-from-mean|sapması]] $x_i - \bar{x}$ sayısıdır. Sapmaların tipik büyüklüğü için tek bir sayı istiyoruz. Sapmaların ortalaması işe yaramaz, çünkü sapmaların toplamı her zaman 0'dır (@prop:dst-deviations). Pozitif ve negatif sapmalar birbirini götürür.

## Sayıların büyüklükleri

İşaretlerin birbirini götürmesini önlemenin iki doğal yolu vardır. Mutlak değerleri alabiliriz ya da kare alabiliriz. Mutlak değerlerin ortalamasını anlamak kolaydır. Kareler ise cebiri daha elverişli bir sayıya götürür ve istatistiğin geri kalanı bu sayıyı kullanır.

::: definition def:sdv-rms (Karesel ortalama)
$a_1, \ldots, a_n$ sayılarının **karesel ortalama**sı şudur:
$$ \sqrt{\frac{1}{n} \sum_{i=1}^{n} a_i^2} . $$
:::

İngilizce adı “root-mean-square” (kök, ortalama, kare), sağdan sola okununca adımların sırasını verir. Önce her sayının karesini alın, sonra karelerin ortalamasını alın, sonra bu ortalamanın karekökünü alın. Kök, kare almayı geri alır, bu yüzden sonucun birimi sayıların birimiyle aynıdır.

::: example ex:sdv-rms (Küçük bir listenin sapmaları)
1, 2, 4, 7, 11 listesinin ortalaması 5'tir ve sapmaları $-4$, $-3$, $-1$, 2 ve 6'dır. Bunların kareleri 16, 9, 1, 4 ve 36'dır. Karelerin ortalaması $\frac{66}{5} = 13.2$'dir, bu yüzden sapmaların karesel ortalaması $\sqrt{13.2} \approx 3.63$ olur. Mutlak değerlerin ortalaması $\frac{4 + 3 + 1 + 2 + 6}{5} = 3.2$'dir.
:::

@fig:sdv-squares her sapmayı bir kare olarak çiziyor. Karelerin alanlarının ortalaması 13.2'dir ve alanı bu kadar olan karenin kenarı 3.63'tür.

::: figure fig:sdv-squares {fig=s22-sdv-squares width=1}
1, 2, 4, 7, 11 listesinin $-4$, $-3$, $-1$, 2 ve 6 sapmaları kareler olarak. Son karenin alanı, alanların ortalaması olan 13.2'dir ve kenarı karesel ortalama olan 3.63'tür.
:::

Örnekte karesel ortalama, mutlak değerlerin ortalamasından büyüktür. Bu, bütün büyüklükler eşit olmadıkça her zaman geçerlidir.

::: proposition prop:sdv-rms-mean (Karesel ortalama, ortalama büyüklükten küçük değildir)
$R$, $a_1, \ldots, a_n$ sayılarının karesel ortalaması olsun ve $m = \frac{1}{n} \sum_{i=1}^{n} |a_i|$ olsun. O zaman $R \geq m$ olur. Eşitlik ancak ve ancak bütün $|a_i|$ sayıları eşitse geçerlidir.
:::

::: proof
Kareler toplamı hiçbir zaman negatif olmaz, bu yüzden şunu buluruz:
$$ 0 \leq \frac{1}{n} \sum_{i=1}^{n} (|a_i| - m)^2 = \frac{1}{n} \sum_{i=1}^{n} a_i^2 - 2m \cdot \frac{1}{n} \sum_{i=1}^{n} |a_i| + m^2 = R^2 - 2m^2 + m^2 = R^2 - m^2 . $$
Burada $|a_i|^2 = a_i^2$ eşitliğini ve S20'deki kuralları kullandık. Demek ki $R^2 \geq m^2$ olur. $R \geq 0$ ve $m \geq 0$ olduğundan $R \geq m$ bulunur. Eşitlik ancak ve ancak her $(|a_i| - m)^2$ karesi 0 ise, yani her $|a_i|$ sayısı $m$'ye eşitse geçerlidir.
:::

Kareler büyük sayılara daha fazla ağırlık verir. Örnekte 6 sapması, toplam 66'nın 36'sını verir. Bu yüzden karesel ortalama, uzaktaki değerlere mutlak değerlerin ortalamasından daha çok tepki verir.

::: pitfall pit:sdv-order (Adımların sırası)
Karesel ortalamanın adımları yer değiştiremez. $-4$, $-3$, $-1$, 2 ve 6 sayılarının ortalamasının karesi 0'dır ve büyüklüklerin kareköklerinin ortalamasının hiçbir yararı yoktur. Önce kare alın, sonra ortalamayı alın, sonra kökü alın.
:::

::: check chk:sdv-rms
1. 3, $-4$, 5 ve 0 sayılarının karesel ortalamasını ve mutlak değerlerinin ortalamasını bulun.
2. 7, 7, 7, 7 listesinin karesel ortalamasını bulun.
3. Bir listenin karesel ortalaması 0'dır. Liste hakkında ne söyleyebilirsiniz?
:::
