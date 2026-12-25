---
title: Önce sağa, sonra yukarı
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/01-pog-across-up.md
source_hash: "626356cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in haritasında iki sayı doğrusu var. Biri ızgaranın altında sağa doğru, öbürü sol kenarında yukarı doğru gidiyor. Bu iki sayı doğrusuna yatay eksen ve düşey eksen denir. İkisi köşede kesişiyor ve orada ikisi de 0'ı gösteriyor. Bu köşe ızgaranın **orijin**idir. Kim'in haritasında kapı orijinde.

Izgaranın iki çizgisinin kesiştiği bir noktayı adlandırmak için orijinden başlayın. Önce ne kadar sağa, sonra ne kadar yukarı gittiğinizi sayın. @fig:pog-across 3 birim sağda ve 2 birim yukarıda olan bir noktayı gösteriyor. Onu $(3, 2)$ diye yazarız: iki sayı parantez içinde, aralarında bir virgül.

::: figure fig:pog-across {fig=s8-pog-across width=0.8}
$(3, 2)$ noktası. Orijinden 3 birim sağa, sonra 2 birim yukarı gidin.
:::

Bir noktanın iki sayısı onun **koordinat**larıdır. Birinci koordinat ne kadar sağa gideceğinizi söyler. İkinci koordinat ne kadar yukarı gideceğinizi söyler. Kim'in haritasındaki hazine $(4, 3)$ noktasındadır.

Sırayı hatırlamak için bir binayı düşünün: “önce koridor boyunca, sonra merdivenden yukarı”.

::: example ex:pog-plot (Bir noktayı işaretlemek)
$(5, 1)$ noktasını işaretlemek için parmağınızı orijine koyun. Parmağınızı yatay eksen boyunca 5 birim sağa götürün. Sonra 1 birim yukarı götürün. Oraya bir nokta koyun ve yanına $(5, 1)$ yazın.
:::

::: example ex:pog-read (Bir noktayı okumak)
Bir noktanın koordinatlarını okumak için noktadan yatay eksene dümdüz inin ve oradaki sayıyı okuyun: bu birinci koordinattır. Sonra noktadan düşey eksene dümdüz gidin ve oradaki sayıyı okuyun: bu ikinci koordinattır.
:::

::: pitfall pit:pog-count-from-one (0'dan sayın)
Eren çizgileri orijinden başlayarak “1, 2, 3” diye sayıyor ve $(3, 2)$'yi bir kare fazla yakına işaretliyor. Orijin 1 değil, 0'dır. Gittiğiniz kareleri sayın ya da çizgilerin üzerindeki sayıları okuyun.
:::

::: check chk:pog-across-up
1. @fig:pog-opening içindeki haritada gölet nerede? Bank nerede?
2. $(2, 5)$ ve $(6, 3)$ noktalarını kareli kâğıda işaretleyin.
3. Bir nokta 7 birim sağda ve 0 birim yukarıda. Koordinatlarını yazın.
:::
