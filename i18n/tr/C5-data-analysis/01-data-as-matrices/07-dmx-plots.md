---
title: "Veriye bakmak"
source: content/C5-data-analysis/01-data-as-matrices/07-dmx-plots.md
source_hash: "8702bc55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir model uydurmadan önce veriye bakarız. Bir grafik, bir özet sayının gizlediği kümeleri, aykırı değerleri, eğrileri ve kodlama hatalarını gösterir. J. W. Tukey bu bakışı başlı başına bir yönteme, keşfedici veri analizine dönüştürdü [@tukey1977]. Bir ekranın iki boyutu vardır, bu yüzden $p > 2$ sütunlu bir tablonun her grafiği onun yalnızca bir parçasını gösterir.

## Serpilme grafiği matrisi

Bir [[scatter-plot|serpilme grafiği]] iki sütunu gösterir. Serpilme grafiği matrisi, $p(p - 1)/2$ çiftin hepsini $p \times p$ bir ızgarada gösterir; ızgaranın $j$ satırındaki ve $k$ sütunundaki paneli, $k$ sütununu yatay, $j$ sütununu düşey eksende çizer. @fig:dmx-scatter-matrix dört penguen ölçümünü gösterir.

::: figure fig:dmx-scatter-matrix {fig=c5-dmx-scatter-matrix width=0.95}
342 penguenin dört ölçümünün serpilme grafiği matrisi; Adelie kuşları nokta, Chinstrap kuşları üçgen, Gentoo kuşları kare ile gösterilmiştir. Köşegenin altındaki her panel, her biri kendi açıklığına ölçeklenmiş iki değişkeni çizer. Köşegen, değişkenleri aralıklarıyla birlikte adlandırır; köşegenin üstündeki her hücre de çiftin örneklem korelasyonunu verir.
:::

Gaga uzunluğu ve gaga derinliği paneli bir sürpriz barındırır. Bütün kuşlar üzerinde korelasyon $-0.235$'tir, yani daha uzun gagaların derinliği daha az gibi görünür. Her türün kendi içinde ise korelasyon pozitiftir: Adelie için 0.391, Chinstrap için 0.654 ve Gentoo için 0.643. Gentoo penguenlerinin gagaları uzun ve derinliği azdır; genel korelasyonu 0'ın altına onlar çeker. Bir grup karışımı üzerindeki korelasyonun işareti, her grubun içindeki korelasyonun işaretine zıt olabilir. Buna [Simpson paradoksu]{.idx} denir ve çaresi gruplara bakmaktır. Gaga derinliği ile vücut kütlesi aynı etkiyi gösterir: genel korelasyon $-0.472$, türlerin içindekiler 0.576, 0.604 ve 0.719'dur.

## Paralel koordinat grafiği

Bir serpilme grafiği matrisi $p^2$ panel ister ve yalnızca çiftleri gösterir. Bir paralel koordinat grafiği, her sütun için bir tane olmak üzere, her biri en küçük değerden en büyük değere ölçeklenmiş $p$ düşey ekseni yan yana çizer. Bir nesne, $j$ eksenini $x_{ij}$ yüksekliğinde kesen bir kırık çizgi olur. @fig:dmx-parallel, Fisher'ın 150 iris çiçeğini gösterir [@fisher1936].

::: figure fig:dmx-parallel {fig=c5-dmx-parallel width=0.85}
150 iris çiçeğinin paralel koordinat grafiği; dört eksende çanak yaprak uzunluğu, çanak yaprak genişliği, taç yaprak uzunluğu ve taç yaprak genişliği vardır. Her çiçek bir kırık çizgidir: setosa için düz, versicolor için kesikli, virginica için noktalı. İki taç yaprak ekseninde setosa çizgileri ötekilerden ayrı durur.
:::

Grafik, taç yaprakların setosa çiçeklerini ayırdığını gösterir: onların taç yaprak uzunlukları en çok 1.9 cm'dir, öteki iki türünkiler ise 3.0 cm'den başlar. Korelasyonu pozitif olan iki sütun, eksenlerinin arasında neredeyse paralel giden çizgiler verir; $r = 0.963$ olan taç yaprak uzunluğu ve genişliği böyledir. Negatif bir korelasyon, eksenlerin arasında kesişen çizgiler verir. Eksenlerin sırası önemlidir, çünkü yalnızca komşu eksenler karşılaştırılabilir; nesne sayısı çok olduğunda ise çizgiler birleşip mürekkepten bir şerit olur. Grafik en iyi, onlarca sütun ve yüzlerce nesne için işe yarar.

## Bir korelasyon matrisinin ısı haritası

11 ya da daha çok sütunda çiftler bile çizilemeyecek kadar çoktur. $R$'nin bir ısı haritası her $r_{jk}$'yi bir hücrenin rengi olarak gösterir. @fig:dmx-correlation, Cortez ve çalışma arkadaşlarının 1599 kırmızı şarabının 11 kimyasal ölçümünü gösterir [@cortez2009].

::: figure fig:dmx-correlation {fig=c5-dmx-correlation width=0.95}
Kırmızı şarapların 11 ölçümünün örneklem korelasyon matrisi, bir ısı haritası olarak. Bir renk pozitif korelasyonları, öteki renk negatif korelasyonları işaretler ve rengin gücü $\lvert r_{jk} \rvert$ ile artar. $\lvert r_{jk} \rvert > 0.5$ olan hücrelerin değerleri üzerlerinde yazılıdır.
:::

Altı çiftte $\lvert r \rvert > 0.5$'tir. Sabit asitlik, sitrik asitle (0.672) ve yoğunlukla (0.668) pozitif, pH ile negatif ($-0.683$) korelasyonludur; kimya da bunu öngörür, çünkü daha çok asit daha düşük bir pH demektir. Serbest ve toplam kükürt dioksidin korelasyonu 0.668'dir, çünkü ikincisi birincisini içerir. Alkol ile yoğunluğunki $-0.496$'dır, çünkü alkol sudan hafiftir. Böyle korelasyonlu sütunlar en küçük kareler katsayılarını kararsız yapar ve Bölüm 4 bu matristen başlar.

## Bir grafik bir izdüşümdür

Bir serpilme grafiği matrisinin her paneli, $\mathbb{R}^p$'deki $n$ noktanın bir koordinat düzlemi üzerine izdüşümüdür. Bir izdüşüm farklı noktaları aynı yere götürür ve $\mathbb{R}^p$'de birbirinden uzak iki nesne her panelde üst üste düşebilir. Kümeler bu biçimde gizlenebilir. $p > 2$ olduğunda hiçbir düzlem her şeyi göstermez, ama bazı düzlemler ötekilerden fazlasını gösterir. Bölüm 3 en çok varyansı koruyan düzlemi, yani ilk iki temel doğrultunun gerdiği düzlemi seçer (@thm:best-subspace).

Bu bölüm birçok şeyi dışarıda bıraktı. Bütün bir kovaryans matrisinin, en küçük kovaryans determinantı gibi, dayanıklı kestirimleri Mahalanobis uzaklığını aykırı değerlere karşı korur. Çoklu atama her boşluğu birkaç kez doldurur ve böylece doldurmanın belirsizliğini hesaba katar. Karate kulübü gibi bir çizge olarak gelen veri başka araçlar ister ve Bölüm 9 bunları verir.

::: check chk:dmx-plots
1. 6 sütunlu bir serpilme grafiği matrisinin köşegeninin altında kaç panel vardır?
2. Bir paralel koordinat grafiğinde iki sütunun korelasyonu $-1$'dir. Eksenleri arasındaki çizgiler nasıl görünür?
3. $\mathbb{R}^3$'te birbirinden iyi ayrılmış iki nokta grubu, üç koordinat düzleminin hepsinde üst üste gelebilir mi? Bir örnek verin.
:::
