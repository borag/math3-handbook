---
title: Tablodan noktalara
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/01-drw-table-to-points.md
source_hash: "2ceb55f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir girdi-çıktı tablosunun her sütununda iki sayı vardır: bir girdi ve onun çıktısı. Girdiyi birinci koordinat, çıktıyı ikinci koordinat olarak alın. O zaman her sütun bir noktadır. @fig:drw-plot çubukların tablosunu, yani $3n + 1$ tablosunu, ve noktalarını gösteriyor.

::: figure fig:drw-plot {fig=s8-drw-plot width=1}
$3n + 1$ tablosu ve noktaları. Girdisi 3, çıktısı 10 olan sütun $(3, 10)$ noktası olur: 3 birim sağa, 10 birim yukarı. Düşey eksende her aralık 2'yi gösterir.
:::

Tablonun çıktıları 16'ya kadar çıkar. Yukarı doğru her 1 için bir kare olan bir ızgara sayfaya sığmaz. Bu yüzden Kim, düşey eksende her aralığın 2'yi gösterdiği bir ölçek kullanır: yukarı doğru her kare 2 çubuktur. O zaman $(3, 10)$ noktası 5 kare yukarıdadır. Yatay eksende her aralık yine 1'i gösterir.

::: example ex:drw-plot-cards (Bir tabloyu çizin)
Bir dükkân kartların tanesini 2 liraya satıyor. Tabloda girdiler 1, 2, 3, 4 ve çıktılar 2, 4, 6, 8'dir. Noktalar $(1, 2)$, $(2, 4)$, $(3, 6)$ ve $(4, 8)$'dir. 0 kart için 0 lira ödersiniz, bu yüzden orijin $(0, 0)$ da kurala aittir.
:::

::: example ex:drw-names (Eksenlerin adları)
Girdinin adını yatay eksenin altına yazın, örneğin “kare sayısı”. Çıktının adını düşey eksenin yanına yazın, örneğin “çubuk sayısı”. O zaman okuyan kişi her noktanın ne anlama geldiğini bilir.
:::

::: pitfall pit:drw-swap (Girdi yatay eksene yazılır)
Eren, “3 kare, 10 çubuk” sütununu $(10, 3)$ noktasına çizer. Girdi birinci koordinattır, bu yüzden yatay gider. Çıktı yukarı doğru gider. Nokta $(3, 10)$'dur.
:::

::: pitfall pit:drw-uneven (Eşit olmayan aralıklar)
Canan, düşey eksene eşit aralıklarla 0, 2, 4, 10, 16 yazar. O zaman bir kare bir yerde 2 çubuğu, başka bir yerde 6 çubuğu gösterir ve resim yanlış olur. Bir ölçeğin bütün aralıkları aynı sayıyı göstermelidir.
:::

::: check chk:drw-table-to-points
1. “$\times 2$, sonra $+ 1$” tablosunun noktalarını 1'den 4'e kadar girdiler için yazın.
2. Düşey ekseninde her aralığın 5'i gösterdiği bir ızgarada $(2, 15)$ noktası kaç kare yukarıdadır?
3. @ex:drw-plot-cards örneğindeki kartların tablosunu kareli kâğıda çizin.
:::
