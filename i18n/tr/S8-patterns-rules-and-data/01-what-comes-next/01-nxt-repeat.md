---
title: Tekrarlayan örüntüler
source: content/S8-patterns-rules-and-data/01-what-comes-next/01-nxt-repeat.md
source_hash: "40fec05d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in boncuklarına bir kez daha bakın. İki mor boncuk ve bir beyaz boncuk tekrar tekrar geliyor. Aynı parçanın hep aynı sırayla tekrar tekrar geldiği bir nesne dizisine **tekrarlayan örüntü** denir. Tekrarlanan parçaya örüntünün **tekrar eden birim**i denir. Kim'in kolyesinin tekrar eden birimi “mor, mor, beyaz”dır. Bu birimde 3 boncuk var. @fig:nxt-core kolyeyi tekrar eden birimlere ayrılmış olarak gösteriyor.

::: figure fig:nxt-core {fig=s8-nxt-core width=1}
Aynı 12 boncuk, 4 tekrar eden birime ayrılmış. Her birimde aynı sırayla 2 mor boncuk ve 1 beyaz boncuk var.
:::

Her birim aynıdır. Tekrar eden birimi bildiğinizde örüntüyü istediğiniz kadar uzatabilirsiniz: birimi tekrar tekrar arka arkaya koyun.

::: example ex:nxt-claps (Seslerden bir örüntü)
Eren el çırpıp ayağını yere vurarak bir örüntü yapıyor: alkış, alkış, ayak, alkış, alkış, ayak, alkış, alkış, ayak. Tekrar eden birim “alkış, alkış, ayak”tır. Bu birimde 3 ses var. Üçüncü ayak sesinden sonra bir alkış gelir, çünkü yeni bir birim başlar.
:::

::: example ex:nxt-week (Günlerden bir örüntü)
Haftanın günleri tekrarlayan bir örüntü oluşturur: pazartesi, salı, çarşamba, perşembe, cuma, cumartesi, pazar, pazartesi, salı ve böyle devam eder. Tekrar eden birimde 7 gün var.
:::

::: example ex:nxt-not-repeat (Tekrarlamayan bir örüntü)
Canan karoları diziyor: 1 beyaz, 1 mor, 1 beyaz, 2 mor, 1 beyaz, 3 mor. Hiçbir parça aynı biçimde yeniden gelmiyor, çünkü mor grup her seferinde büyüyor. Bu bir örüntüdür ama tekrarlayan bir örüntü değildir. Bölüm 2 büyüyen örüntüler hakkındadır.
:::

Tekrar eden birimi bulmak için ilk öğeden başlayın. Örüntünün başının yeniden geldiği ilk yeri arayın ve bütün örüntünün aynı biçimde devam ettiğini kontrol edin.

::: pitfall pit:nxt-short-core (Çok kısa bir birim)
Eren şu boncuklara bakıyor: mor, mor, beyaz, mor, mor, beyaz. “Tekrar eden birim mor, mor” diyor. Ama iki mor boncuktan sonra mor değil, beyaz bir boncuk geliyor. Tekrar eden birim, tekrarlanan parçanın tamamı olmalıdır: mor, mor, beyaz.
:::

::: check chk:nxt-repeat
1. A, B, C, C, A, B, C, C, A, B, C, C örüntüsünün tekrar eden birimi nedir? Bu birimde kaç harf var?
2. Sonraki 4 şekli çizin: daire, kare, kare, daire, kare, kare, daire.
3. 1, 2, 1, 2, 1, 2 tekrarlayan bir örüntü mü? 1, 2, 3, 1, 2, 3, 4 tekrarlayan bir örüntü mü? Neden?
:::
