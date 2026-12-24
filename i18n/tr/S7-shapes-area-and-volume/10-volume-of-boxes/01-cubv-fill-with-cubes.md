---
title: Küplerle doldurmak
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/01-cubv-fill-with-cubes.md
source_hash: "1d165f27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her cisim yer kaplar. Bir tuğla bir zardan daha fazla yer kaplar ve bir odanın içinde bir kutunun içinden daha fazla yer vardır. Bu kısımda bu yeri küplerle ölçeceksiniz.

## Hacim ve birim küp

Bir cismin kapladığı yerin miktarına cismin **hacim**i denir. Bir alanı ölçmek için kareleri sayarsınız. Bir hacmi ölçmek için küpleri sayarsınız. @fig:cubv-unit-cube içindeki resme bakın. Kenarları 1 cm olan bir kare, alanın birimidir. Ayrıtları 1 cm olan bir küp, hacmin bir birimidir. Altı yüzünün hepsi 1 cm'ye 1 cm'lik karedir.

::: figure fig:cubv-unit-cube {fig=s7-cubv-unit-cube width=0.55}
(a) Kenarları 1 cm olan bir kare: alanı 1 santimetrekaredir. (b) Ayrıtları 1 cm olan bir küp: hacmi 1 santimetreküptür.
:::

Ayrıtları 1 birim uzunluğunda olan küpe **birim küp** denir. Birim 1 cm, 1 m ya da seçtiğiniz herhangi bir uzunluk olabilir. Aynı türden bütün birim küpler birbirinin aynısıdır, bu yüzden aralarında boşluk kalmadan birbirine oturur. Küplerden oluşan bir sıra dümdüzdür, bir katman da yassıdır. Bir cismin hacmi, onu dolduran birim küplerin sayısıdır.

::: example ex:cubv-opening (Eren'in kutusu ve Canan'ın kutusu)
@fig:cubv-opening içindeki küpleri sayın. Eren'in kutusunda bir katmanda 3'lük 4 sıra, yani 12 küp var. 2 katman olduğu için kutuya $12 + 12 = 24$ küp sığar. Canan'ın kutusunda bir katmanda $3 \times 3 = 9$ küp var ve 3 katman var: $9 + 9 + 9 = 27$ küp. Canan'ın kutusunda 3 küp daha fazla var. Eren'in kutusu daha uzun olsa da Canan'ın kutusunun hacmi daha büyüktür.
:::

## Göremediğiniz küpler

Bir cismin resmi yalnızca önünü, üstünü ve bir yanını gösterir. Bazı küpler başka küplerin arkasında ya da altında olabilir. @fig:cubv-stacks içindeki cisimlere bakın.

::: figure fig:cubv-stacks {fig=s7-cubv-stacks width=0.95}
Birim küplerden yapılmış dört cisim. A, 2 küp uzunluğunda, 2 küp genişliğinde ve 2 küp yüksekliğindedir. B bir merdivendir. C, 3'e 2 küplük bir katmandır; üstünde, solda 2 küplük bir sıra vardır. D, 3 küp uzunluğunda, 2 küp genişliğinde ve 2 küp yüksekliğindedir.
:::

A'da 7 küp görebilirsiniz. Ama alt katmanda 4 küp, üst katmanda 4 küp vardır, bu yüzden A'da 8 küp var. Bir küp arkada, solda, en altta durur. Önünde bir küp, üstünde bir küp ve sağında bir küp olduğu için hiçbir yüzü görünmez. B'de her küp görünür ve $1 + 2 + 3 = 6$ küp vardır.

::: example ex:cubv-count-layers (Katman katman sayın)
@fig:cubv-stacks içindeki C cismini katman katman sayın. Alt katman 3 küp uzunluğunda ve 2 küp genişliğindedir: $3 \times 2 = 6$ küp. Üst katman, sol uçtaki 2 küplük sıradır: biri önde, biri arkada. Böylece C'de $6 + 2 = 8$ küp vardır. Alt katmanın bir küpü üst sıranın arkadaki küpünün altındadır, bu yüzden onu göremezsiniz. Katman katman sayınca onu da bulursunuz.
:::

D cisminde 2 katman vardır ve her katmanda $3 \times 2 = 6$ küp bulunur. Yani D'de 12 küp vardır ve bunların 2'si görünmez.

::: pitfall pit:cubv-only-in-view (Yalnızca görünen küpleri saymayın)
Eren, D cisminde gördüğü küpleri sayar ve 10 bulur. Bu yanlıştır: alt katmanın arkasındaki iki küp gizlidir. Küplerden yapılmış bir cismin, resim aksini söylemedikçe içinde boşluk yoktur. Katman katman ya da sıra sıra sayın, yüzlerin resminden saymayın.
:::

## Aynı küpler, yeni bir biçimde

Bir cismin küplerini ayırın ve hepsiyle yeni bir cisim yapın. @fig:cubv-same-cubes içindeki resme bakın. Canan, aynı 6 küple bir sıra, bir duvar ve bir merdiven yapar.

::: figure fig:cubv-same-cubes {fig=s7-cubv-same-cubes width=0.8}
Aynı 6 küp (a) bir sıra, (b) 3 uzunluğunda ve 2 yüksekliğinde bir duvar ve (c) bir merdiven yapar.
:::

::: proposition prop:cubv-same (Yeni bir biçim, aynı hacim)
Bir cismin birim küplerini yerinden oynatıp hepsiyle yeni bir cisim yaparsanız, yeni cismin hacmi aynıdır.
:::

::: proof (Neden işe yarar)
Hacim, birim küplerin sayısıdır. Küpleri yerinden oynatmak yeni küp yapmaz ve hiçbirini kaldırmaz, bu yüzden sayı aynı kalır.
:::

Yani sıranın, duvarın ve merdivenin hacmi 6 küptür. Farklı görünürler. Sıra en uzundur, merdiven en yüksektir. Hacim size biçimi söylemez. Yalnızca ne kadar yer olduğunu söyler.

Su için de aynısı geçerlidir. 1 litre suyu uzun bir şişeden geniş bir kaseye boşaltın. Suyun biçimi değişir ama yine 1 litredir.

::: check chk:cubv-fill
1. Her katmanında 5 küp olan 3 katmanlı bir cisimde kaç birim küp vardır?
2. Bir cisim birim küplerden yapılmış, 3 küp uzunluğunda, 3 küp genişliğinde ve 3 küp yüksekliğinde bir küptür. Kaç birim küp vardır? @fig:cubv-stacks içindeki gibi bir resimde bunlardan kaçı görünmez?
3. Kim 8 küple bir duvar yapar. Sonra 1 küp uzunluğunda, 1 küp genişliğinde ve 8 küp yüksekliğinde bir kule yapar. Hangi cismin hacmi daha büyüktür?
:::
