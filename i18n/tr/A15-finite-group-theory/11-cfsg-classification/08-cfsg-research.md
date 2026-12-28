---
title: Açık ve çözülmüş problemler
source: content/A15-finite-group-theory/11-cfsg-classification/08-cfsg-research.md
source_hash: "a5085f3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu gruplar üzerine bazı soruları ifade etmek kolaydır ve bunlar onlarca yıl açık kalmıştır. Birkaçının cevabı sınıflandırmayla geldi; altı konuya küçük örneklerle bakıyoruz. *Bu kısmın teoremlerinin hiçbiri burada ispatlanmaz.* Tarihler 28 Aralık 2026'da doğrudur.

## Komütatörler

$G$ değişmeli olmayan bir basit grup olsun. $xyx^{-1}y^{-1}$ komütatörleri $G' = G$'yi üretir. Ama $G$'nin her elemanı bir tek komütatör müdür? Ore 1951'de bunu $n \ge 5$ olan $A_n$ için ispatladı ve öbür gruplar için bir sanı olarak öne sürdü [@ore1951].

::: theorem thm:cfsg-ore (Ore sanısı) {lean="none: stated without proof, it needs the classification"}
Sınıflandırma gereğince, değişmeli olmayan sonlu bir basit grubun her elemanı bir komütatördür.
:::

Liebeck, O'Brien, Shalev ve Tiep ispatı 2010'da bitirdi [@liebeck2010]. Geriye kalan en büyük durumlar küçük cisimler üzerindeki matris gruplarıydı. Ana araç Frobenius'un bir formülüdür: $G \times G$'de $xyx^{-1}y^{-1} = g$ olan $(x, y)$ ikililerinin sayısı şudur:
$$
|G| \sum_\chi \frac{\chi(g)}{\chi(1)} .
$$ {#eq:cfsg-commutators}
Toplam, $G$'nin indirgenemez karakterleri üzerindendir. Demek ki bu toplamın 0 olmadığı gösterilmelidir.

::: example ex:cfsg-commutators ($A_5$'teki komütatörler)
$A_5$'in karakterlerinin dereceleri 1, 3, 3, 4 ve 5'tir. Mertebesi 2 olan bir eleman için değerler $1, -1, -1, 0, 1$'dir. Toplam $1 - \frac13 - \frac13 + 0 + \frac15 = \frac{8}{15}$'tir ve 32 ikili vardır. Aynı biçimde mertebesi 3 olan her eleman 63 ikiliden, mertebesi 5 olan her eleman 65 ikiliden ve 1 elemanı 300 ikiliden gelir. Bütün ikililer sayılmıştır: $300 + 15 \cdot 32 + 20 \cdot 63 + 24 \cdot 65 = 3600 = 60^2$.
:::

Thompson daha fazlasını sordu: $G$'nin, her eleman $C$'nin iki elemanının çarpımı olacak biçimde bir $C$ eşlenik sınıfı var mıdır? Bu, Ore sanısını hemen verirdi. $a, b \in C$ olmak üzere $1 = ab$ ise $C$, $a$'nın tersini içerir. Demek ki her eleman, $c \in C$ olmak üzere $c\,yc^{-1}y^{-1}$ biçimindedir. Ağustos 2026 tarihli bir ön baskı bu ifadenin son durumlarını ispatladığını öne sürer [@liao2026]. Onun bir hakem incelemesini bulmadık.

## Derecesi tek sayı olan karakterler

::: theorem thm:cfsg-mckay (McKay sanısı) {lean="none: stated without proof, it needs the classification"}
$G$ sonlu bir grup, $p$ bir asal ve $P$, $G$'nin bir Sylow $p$-alt grubu olsun. O zaman sınıflandırma gereğince, $G$ ve $N_G(P)$'nin, derecesi $p$'ye bölünmeyen indirgenemez karakterlerinin sayısı aynıdır.
:::

McKay 1972'de $p = 2$ ve bazı basit gruplar için gözlemini yayımladı [@mckay1972]. Isaacs, Malle ve Navarro 2007'de ifadeyi sonlu basit grupların bir özelliğine indirgedi [@isaacsmallenavarro2007]. Sonra bu özelliğin her aile ve her asal için gösterilmesi gerekiyordu. Son durumu Cabanes ve Späth bitirdi. Makaleleri 2024'te arXiv'e kondu ve 2026'da yayımlandı [@cabanes2026].

::: example ex:cfsg-mckay (Yeniden $A_5$ grubu)
$p = 2$ alın. 1, 3, 3, 4 ve 5 derecelerinin dördü tek sayıdır. Burada $P = V_4$ ve $N_G(P) = A_4$'tür; onun indirgenemez karakterlerinin dereceleri 1, 1, 1 ve 3'tür. Dördü de tek sayıdır. $p = 5$ için 5'e bölünmeyen dereceler 1, 3, 3 ve 4'tür. Normalleyen, dereceleri 1, 1, 2 ve 2 olan $D_5$ dihedral grubudur. Yine iki tarafta da dört tane vardır.
:::

İkinci bir teorem için, A8'den (@def:modr-block), bir $p$ asalının $G$'nin indirgenemez karakterlerini *bloklara* ayırdığını hatırlayın. Her bloğa, $G$'nin, eşleniklik farkıyla belirli olan ve *eksiklik grubu* denen bir $D$ $p$-alt grubu karşılık gelir. Aşikâr karakterin bloğu için bu bir Sylow $p$-alt grubudur. $n$'yi bölen en büyük $p$ kuvveti için $n_p$ yazın.

::: theorem thm:cfsg-height-zero (Brauer'in yükseklik sıfır sanısı) {lean="none: stated without proof, it needs the classification"}
$B$, sonlu bir $G$ grubunun $p$ asalı için, eksiklik grubu $D$ olan bir bloğu olsun. O zaman sınıflandırma gereğince, $D$ ancak ve ancak $B$'deki bütün $\chi$ indirgenemez karakterleri için $\chi(1)_p = |G : D|_p$ ise değişmelidir.
:::

Kessar ve Malle bir yönü 2013'te tamamladı [@kessarmalle2013]. Öbür yönü $p = 2$ için Ruhstorfer [@ruhstorfer2025], tek sayı olan $p$ için ise Malle, Navarro, Schaeffer Fry ve Tiep [@malle2024] ispatladı. $p = 2$ ile $A_5$'te dereceleri 1, 3, 3 ve 5 olan karakterler bir blok oluşturur. Bunun eksiklik grubu değişmeli $V_4$ grubudur ve dört derecenin hepsi tek sayıdır. Derecesi 4 olan karakter, $D = 1$ ile tek başına bir bloktur ve $4 = 60_2$'dir.

## Bir denklemin çözümleri

$n$, $|G|$'nin bir böleni olsun. Frobenius 1895'te, $x^n = 1$'in $G$'deki çözümlerinin sayısının $n$'nin bir katı olduğunu ispatladı. Bu sayının tam olarak $n$ olduğu durum üzerine bir sanı da öne sürdü [@iiyoriyamaki1991].

::: theorem thm:cfsg-frobenius (Frobenius sanısı) {lean="none: stated without proof, it needs the classification"}
$n$, sonlu $G$ grubunun mertebesini bölsün. $x^n = 1$'in $G$'de tam olarak $n$ çözümü varsa sınıflandırma gereğince çözümler bir alt grup oluşturur.
:::

Çözümlerin kümesi eşleme altında değişmezdir, dolayısıyla alt grup normaldir. $A_4$'te $x^4 = 1$ denkleminin dört çözümü vardır ve bunlar $V_4$'ü oluşturur. $x^3 = 1$ denkleminin dokuz çözümü vardır; bu, 3'ün bir katıdır ve çözümler bir alt grup oluşturmaz. Zemlin 1954'te mertebesi en küçük olan bir karşı örneğin değişmeli olmayan bir basit grup olduğunu gösterdi. Bundan sonra her ailenin ele alınması gerekiyordu. Iiyori ve Yamaki bu işin bittiğini 1991'de duyurdu [@iiyoriyamaki1991].

## Çizgelerin izomorfizması

$n$ köşeli iki çizge verilmiştir. Köşeler arasında, ayrıtları koruyan bir birebir örten eşleme var mıdır? Bu, başka bir giysi içinde, permütasyon grupları üzerine bir problemdir. Luks 1980'de, bloklar ve ilkel gruplar üzerinden adım adım aşağıya inerek, derecesi sınırlı çizgeler için onu çözdü [@luks1980]. 1983'te bütün çizgeler için bir $\exp(c\sqrt{n\log n})$ sınırı elde etti ve bu sınır otuz yıl ayakta kaldı [@babai2016].

Babai Aralık 2015'te, $c$ bir sabit olmak üzere $\exp((\log n)^c)$ sınırı olan bir algoritma içeren bir makale yayımladı [@babai2016]. 4 Ocak 2017'de sınırı geri çekti, çünkü Helfgott analizde bir hata bulmuştu. Beş gün sonra onarılmış bir adım duyurdu ve sınır yeniden kuruldu [@babai2017]. Helfgott, Bourbaki semineri için tam bir anlatım yazdı [@helfgott2019]. İlk sürümde sınıflandırma iki yerde kullanılır. Biri, mertebesi büyük ilkel grupların bir listesidir, öbürü Schreier sanısıdır. Babai birinci kullanımdan kaçınılabileceğini belirtir. Pyber'in Mayıs 2016 tarihli bir ön baskısı, sınıflandırma olmadan, aynı türden daha zayıf bir sınır öne sürer [@pyber2016].

Yalnızca polinom sayıda adım gerektiren bir algoritma bilmiyoruz, böyle bir algoritma olmadığının bir ispatını da bilmiyoruz.

## Her şeyi gören birkaç nokta

Bir $G$ permütasyon grubunun bir *tabanı*, hepsini birden yalnızca $1$'in sabit bıraktığı bir noktalar kümesidir. Bir sabitleyen zincirinde bir tabanın noktalarını birbiri ardından sabit bırakırız. $S_n$ için bir taban $n - 1$ nokta gerektirir. Cameron, öbür ilkel grupların çoğunun birkaç noktalı tabanları olduğunu bir sanı olarak öne sürdü.

::: theorem thm:cfsg-base (Tabanların büyüklükleri) {lean="none: stated without proof, it needs the classification"}
$G$, kaidesi $T$ olan, hemen hemen basit ve ilkel bir grup olsun. *Standart* etkileri dışarıda bırakın: bunlar $T = A_m$'nin harf kümeleri ya da $m$ harfin eşit parçalara bölüntüleri üzerindeki etkileri ile klasik grupların alt uzaylar üzerindeki etkileri ve birkaç yakın akrabalarıdır. O zaman sınıflandırma gereğince $G$'nin en çok yedi noktalı bir tabanı vardır. 7 sayısı yalnızca 24 nokta üzerindeki $M_{24}$ için gereklidir.
:::

İspat, 2007'den 2011'e kadar dört makaleye yayılmıştır [@burness2007; @burness2009; @burness2010; @burnessguralnicksaxl2011]. Bunların birincisi standart etkilerin kesin listesini içerir.

## Açık olanlar

Sınıflandırmanın kendisi sorular bırakır. Tek bir kişinin okuyabileceği bir ispat var mıdır? 26 istisnai grup olmasının, aramanın durmuş olmasından başka bir nedeni var mıdır? Hiç kimsenin, bir teorem olarak ifade edebileceğimiz bir cevabı yoktur. Ters yönde çalışmalar da vardır: sonuçların, Flavell'in durumunda olduğu gibi listeden kaçınan ispatlarını bulmak.

::: check chk:cfsg-research
1. $S_3$'te kaç $(x, y)$ ikilisinin komütatörü $1$'dir? @eq:cfsg-commutators formülünü kullanın.
2. McKay'in eşitliğini $G = S_4$ ve $p = 3$ için test edin. $S_4$'ün dereceleri 1, 1, 2, 3 ve 3'tür.
3. 6'yı bölen hangi $n$ sayıları için $x^n = 1$'in $S_3$'te tam olarak $n$ çözümü vardır?
:::
