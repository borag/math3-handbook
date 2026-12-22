---
title: Notlar
source: content/A1-linear-algebra/07-determinants/notes.md
source_hash: "a4df91f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Determinantlar, matrislerden 150 yıldan fazla daha eskidir. Determinantlar denklem sistemlerinin çözümünden doğdu. Bu, kimsenin katsayıları bir tablo olarak yazmasından çok önceydi. Japonya'da Seki Takakazu 1683'te küçük boyutlu determinantları, polinom denklem sistemlerinden bilinmeyenleri yok etmek için bir araç olarak anlattı [@oconnor1996]. Avrupa'da Gottfried Leibniz 1693'te Guillaume de l'Hôpital'e iki bilinmeyenli üç doğrusal denklem hakkında bir mektup yazdı. Katsayıları bizim yaptığımız gibi iki indisle numaralandırdı ve çözümün koşulunu verdi: bu koşul, 0'a eşit bir $3 \times 3$ determinanttır. Mektup ancak on dokuzuncu yüzyılda yayımlandı, bu yüzden o zaman hiçbir etkisi olmadı.

Gabriel Cramer kuralını 1750'de cebirsel eğriler üzerine bir kitapta, verilen noktalardan geçen belirli dereceli eğriyi bulmak için yayımladı. Payların ve paydaların terimlerini ve işaretlerini bir inversiyon sayımıyla anlattı. Bu sayım @def:permutation-sign ile verilen tanımdır. Alexandre-Théophile Vandermonde, 1771 tarihli bir makalede determinantları başlı başına fonksiyonlar olarak inceleyen ilk kişiydi. Pierre-Simon Laplace 1772'de minörlerle açılımı verdi ve bunu @prop:cofactor-expansion ile verilenden daha genel bir biçimde yaptı. 1773'te Joseph-Louis Lagrange bir dörtyüzlünün hacmini $3 \times 3$ determinantlarla hesapladı. Bu, determinantlar ile hacim arasındaki ilk bağlantıdır.

Carl Friedrich Gauss 1801'de determinant sözcüğünü, bir kuadratik formun özelliklerini belirleyen bir sayı için kullandı. Bu, genel olarak bizim determinantımız değildi. Augustin-Louis Cauchy sözcüğe bugünkü anlamını 1812'de verdi. Aynı makalede elemanları iki indisli kare bir tabloya yazdı, permütasyonun işaretini inceledi ve @thm:det-product çarpım kuralını ispatladı. Jacques Binet çarpım kuralını aynı sıralarda buldu. Carl Gustav Jacobi 1841'de fonksiyonların determinantları üzerine yazdı. Bunlar, integrallerde değişken değiştiren determinantlardır. Aynı yıl Arthur Cayley bir determinantı iki dikey çizgi arasına yazdı. Bu bölümde kullanılan çubuklu gösterim budur. Yazar Lewis Carroll olarak daha çok tanınan Charles Dodgson, yoğunlaştırma yöntemini 1867'de yayımladı [@dodgson1867]. Bu yöntem @exr:dodgson-condensation ile verilen yöntemdir.

On dokuzuncu yüzyıl, özel determinantlar üzerine binlerce makale yazdı. Thomas Muir bunları, başlangıçtan 1900'e kadar dört ciltlik bir tarihte derledi [@muir1906]. Yirminci yüzyılda konunun sırası tersine döndü. Önce matrisler ve doğrusal dönüşümler geldi, determinant ise kare bir matrisin bir özelliği oldu. Bu özellik, @thm:det-unique ile verilen sayıdır.

## Buradan nereye

@thm:change-of-basis, $A$ ve $S^{-1}AS$ matrislerinin aynı doğrusal dönüşümü iki tabanda anlattığını gösterir. Çarpım kuralına göre bunların determinantı aynıdır. Bu yüzden bir uzayı kendisine götüren bir doğrusal dönüşümün determinantı, tabana bağlı değildir. Bölüm 8, $A - \lambda I$ matrisini tekil yapan $\lambda$ sayılarını arar. @thm:det-invertible gereğince bunlar, $\lambda$ cinsinden $n$. dereceden bir polinom olan $\det(A - \lambda I)$ ifadesinin kökleridir ve bunun bir polinom olduğunu görmenin yolu @eq:det-formula ile verilen formüldür. Bölüm 11, $\mathbb{R}^3$ içindeki bir paralelkenarı ya da $\mathbb{R}^n$ içindeki herhangi bir $k$ boyutlu paralelyüzü $\sqrt{\det(A^{\mathsf T}A)}$ ile ölçer. Bunu @pit:volume-not-dimension de söyler.

Çok değişkenli analizde, çift ya da üç katlı bir integralde değişken değiştirmek, değişimin Jacobi determinantının mutlak değeriyle çarpmaktır. Bunun nedeni, değişimin her küçük hücredeki en iyi doğrusal yaklaşımına uygulanan @thm:det-volume teoremidir. Sayısal çalışmada determinant nadiren doğru araçtır. Determinantı küçük bir matris tekil olmaktan uzak olabilir. Bu yüzden Bölüm 13, tekil matrislere uzaklığı bunun yerine koşul sayısıyla ölçer. Kombinatorikte determinantlar, @exr:lindstrom-gessel-viennot ile verilen örnekteki gibi birbirine değmeyen yol ailelerini ve çizgelerin kapsayan ağaçlarını sayar.

## Başka kitaplar

[@axler2024, Bölüm 9], bir operatörün determinantını, @thm:det-unique teoreminin satırlarla yaptığı gibi, alterne çok doğrusal formlarla tanımlar ve çarpım kuralını bu tanımdan ispatlar. Onu bu ciltteki Bölüm 6'dan sonra okuyun. [@strang2023, Bölüm 5], aynı üç kuraldan başlar ve kofaktör formülünün, Cramer kuralının ve hacimlerin birçok örneğini verir. [@hoffmankunze1971, Bölüm 5], determinantları değişmeli bir halka üzerinde ele alır ve teklik teoremini ile permütasyon formülünü bütün ayrıntılarıyla işler. [@higham2002, Bölüm 1], bilgisayar yuvarladığında Cramer kuralını yok etme ile karşılaştırır.
