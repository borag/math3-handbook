---
title: "Bir dağılımın biçimi"
source: content/S22-statistics/02-distributions/03-dst-shape.md
source_hash: "85e3e598"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir histogram bir biçim gösterir ve biz bu biçimi sözcüklerle anlatırız. S13'te, sağ ve sol yarısı birbirinin simetriği olan veriye [[symmetric-data|simetrik]], bir yanında uzun bir kuyruk bulunan veriye ise [[skewed-data|çarpık]] dedik (@def:dph-symmetric). Geri kalanlardan uzak bir değer olan [[outlier|aykırı değer]] ile de tanıştık. Gerçek verilerin biçimleri nadiren kusursuzdur, bu yüzden bu sözcükler her sütunu değil ana örüntüyü anlatır.

## Tepeler ve kuyruklar

Bir histogramda ilk dikkat edilecek şey tepelerin sayısıdır. Tepe, iki yanındaki komşularından daha yüksek olan bir sütun ya da bir sütun grubudur.

::: definition def:dst-peaks (Tek tepeli ve iki tepeli)
Histogramında tek bir belirgin tepe bulunan dağılıma **tek tepeli**, aralarında bir çukur bulunan iki belirgin tepesi olan dağılıma **iki tepeli** denir.
:::

“Belirgin” sözcüğü önemlidir. Dar gruplu bir histogramda, şanstan gelen birçok küçük iniş çıkış olur. Biz yalnızca grupları biraz değiştirdiğimizde de kalan tepeleri sayarız. @fig:dst-shapes üç yaygın biçimi gösteriyor. Önceki kısımdaki ozon verisi tek tepelidir ve sağa çarpıktır. Gayzerin bekleme süreleri ise iki tepelidir.

::: figure fig:dst-shapes {fig=s22-dst-shapes width=1}
Örnek verilerle üç biçim. (a) Tek tepeli ve simetrik. (b) Tek tepeli ve sağa çarpık, uzun bir sağ kuyruğu var. (c) İki tepeli.
:::

Bir dağılımı anlatırken dört şeyi adlandırırız. Birincisi merkez: tipik bir değer. İkincisi yayılım: değerlerin merkezden ne kadar uzakta olduğu. Üçüncüsü biçim: tepeler, simetri ya da çarpıklık ve kuyruklar. Dördüncüsü aykırı değerler ve varsa boşluklar. Bu bölüm merkezi ele alır, Bölüm 3 yayılımı ele alır.

## İki tepe çoğu zaman iki gruptur

İki tepeli bir histogram çoğu zaman listenin iki grubu karıştırdığı anlamına gelir. Her grubun kendi tek tepeli dağılımı vardır. Gayzer için, her bekleme süresinden önceki püskürmenin uzunluğu da kaydedilmişti [@azzalini1990]. Bir püskürmeyi izleyen 298 bekleme süresini, o püskürmenin uzunluğuna göre ayıralım. 3 dakikadan kısa 104 püskürmeden sonra ortalama bekleme süresi 55.6 dakikaydı. Öbür 194 püskürmeden sonra 81.2 dakikaydı. @fig:dst-mixture her grubun iki tepeden birini verdiğini gösteriyor.

::: figure fig:dst-mixture {fig=s22-dst-mixture width=1}
Gayzerin bir püskürmeyi izleyen 298 bekleme süresi, o püskürmenin uzunluğuna göre ayrılmış [@azzalini1990]. Her sütun, kısa bir püskürmeden sonraki bekleme sürelerinin kısmına (açık renk) ve uzun bir püskürmeden sonraki kısma (koyu renk) bölünmüştür.
:::

Resim bir toplamdır: bütün listenin her sütunu, iki grubun sütunlarının toplamıdır. Aşağıdaki önerme grupların histogramlarının nasıl birleştiğini söyler.

::: proposition prop:dst-mixture (İki grubun histogramı)
Bir liste, üyelerin $a$ payına sahip bir $A$ grubuna ve $1 - a$ payına sahip bir $B$ grubuna ayrılıyor. $A$, $B$ ve bütün liste için, hepsi yoğunluk ölçeğinde olmak üzere, aynı grup aralıklarını kullanın. O zaman her grup aralığı için, bütün listenin yüksekliği $h$ ile grupların yükseklikleri $h_A$ ve $h_B$ şunu sağlar:
$$ h = a\, h_A + (1 - a)\, h_B . $$
:::

::: proof
Listenin $n$ üyesi olsun. Bu durumda $A$'nın $an$, $B$'nin $(1 - a)n$ üyesi vardır. Genişliği $w$ olan bir grup aralığı alalım. $A$'nın bu aralıktaki üye sayısı $f_A$, $B$'ninki $f_B$ olsun. O zaman $h_A = \frac{f_A}{an\,w}$ ve $h_B = \frac{f_B}{(1 - a)n\,w}$ olur. Bütün listenin bu aralıktaki üye sayısı $f_A + f_B$ olduğundan şunu buluruz:
$$ h = \frac{f_A + f_B}{n\,w} = a \cdot \frac{f_A}{an\,w} + (1 - a) \cdot \frac{f_B}{(1 - a)n\,w} = a\, h_A + (1 - a)\, h_B . $$
:::

@fig:dst-mixture içindeki resimde her sütunun açık renkli kısmı $a h_A$, koyu renkli kısmı $(1 - a) h_B$ değeridir. İki grubun merkezleri birbirinden uzaksa toplamın iki tepesi olur. Merkezleri yakınsa tepeler tek bir tepede birleşir ve histogram tek başına iki grup olduğunu gösteremez.

::: pitfall pit:dst-one-number (İki tepeli bir liste için tek sayı)
İki tepeli bir liste için tek bir sayı tipik değildir. Bekleme sürelerinin ortalaması olan 72.3 dakika, sağındaki komşularından daha az bekleme süresi içeren bir gruba düşer. İki grubu ya da iki tepeyi bildirin ve biliyorsanız onları neyin ayırdığını söyleyin.
:::

## Çarpıklık ve aykırı değerler

Birçok değişkenin bir alt sınırı vardır ama üst sınırı yoktur: gelirler, bekleme süreleri, kentlerin büyüklüğü, havadaki bir gazın miktarı. Bunların dağılımları çoğu zaman sağa çarpıktır. Değerlerin çoğu küçüktür, birkaçı ise çok daha büyüktür. Uzun bir kuyruk ile aykırı değer aynı şey değildir. Kuyruk, dağılımın ince ama kesintisiz bir parçasıdır. Aykırı değer ise kendisi ile geri kalanlar arasında bir boşluk bırakarak ayrı durur. Bir değere aykırı değer demeden önce onu kontrol etmeliyiz. Bu değer verideki bir hata olabilir ya da diğerlerinden önemli bir bakımdan ayrılan gerçek bir üye olabilir.

::: check chk:dst-shape
1. Bir ilkokuldaki bütün insanların, öğrenciler ve öğretmenler birlikte, yaşlarının dağılımının biçimini anlatın.
2. @prop:dst-mixture önermesinde, bir grup aralığı için $a = 0.25$, $h_A = 2$ ve $h_B = 6$ (birim başına yüzde) alın. $h$ değerini bulun.
3. Dağılımının büyük olasılıkla sola çarpık olduğu bir değişken söyleyin.
:::
