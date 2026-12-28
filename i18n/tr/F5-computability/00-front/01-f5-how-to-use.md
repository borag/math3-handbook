---
title: Bu kitap nasıl kullanılır
source: content/F5-computability/00-front/01-f5-how-to-use.md
source_hash: "87c14051"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Herhangi bir programı okuyup bu programın durup durmadığını söyleyen bir program var mı? $x^3 + y^3 + z^3 = 33$ gibi herhangi bir denklemi alıp tam sayılarda çözümü olup olmadığını söyleyen bir yöntem var mı? Bir aritmetik cümlesini okuyup doğru olup olmadığını söyleyen bir makine var mı? Üç sorunun da cevabı hayırdır ve bu kitap bunu ispatlar. Hiçbir algoritmanın olmadığını ispatlamak için önce algoritmanın tam bir tanımına ihtiyacımız vardır. F2 Mantık, “hesaplanabilir”, “karar verilebilir” ve “listelenebilir” sözcüklerini gündelik anlamlarıyla kullandı ve bunlar hakkındaki bazı teoremleri ispatsız verdi. Bu kitap sözcükleri kesin hâle getirir, o teoremlerin çoğunu ispatlar ve hesaplamanın sınırlarına ilerler. @fig:f5-chapter-graph içindeki resim kitabın dört kesimini, her kesimdeki bölümleri ve kesimlerin birbirine nasıl dayandığını gösterir.

::: figure fig:f5-chapter-graph {fig=f5-front-chapter-graph width=0.95}
Bu kitabın dört kesimi ve her kesimdeki bölümler. Bir kesimden ötekine giden ok, ikinci kesimin birinciyi kullandığını söyler. Başka okların zincirinden çıkan bir ok çizilmez, bu yüzden kesimler bir zincir oluşturur. Gölgeli Kesim I, sonraki her kesimin kullandığı hesaplama modellerini içerir. Kitabın çekirdeği Bölüm 1-4 ve 6-8'dir.
:::

## Neden okumalı

Bilgisayarlar programları çalıştırır ve her programcı hiç durmayan bir programla karşılaşmıştır. Bu kitap, bunun araçların bir zayıflığı değil, matematiğin bir yasası olduğunu gösterir: hiçbir program, bütün programların durup durmadığına karar veremez. Aynı fikir, yani bir makineye kendi tanımının verilmesi, Gödel'in eksiklik teoremlerini, Tarski'nin doğruluk teoremini ve Church'ün mantığın karar problemi üzerine teoremini ispatlar. Ayrıca bir dizginin kısa bir tanımının hesaplanabilir olmadığını ve Hilbert'in onuncu probleminin, yani bir polinom denkleminin tam sayılarda çözümü olup olmadığına karar verme probleminin, algoritması olmadığını gösterir. Matiyasevich, Robinson, Davis ve Putnam'a ait bu son teorem kitabın dönüm noktasıdır.

Kitabın iki yönü vardır. Birincisi olumludur: dört farklı hesaplama modeli, yani yazmaç makineleri, Turing makineleri, özyinelemeli fonksiyonlar ve λ-hesabı, aynı fonksiyonları hesaplar. Bu, Church-Turing tezinin ana kanıtıdır. Tez, bu fonksiyonların bir algoritmanın hesapladığı fonksiyonların ta kendisi olduğunu söyler. İkincisi olumsuzdur: hiçbir algoritmanın çözmediği problemler vardır ve bunlar karşılaştırılıp sıralanabilir. Bazıları durma probleminden daha zordur. Bazıları, karar verilebilir problemlerle durma probleminin kesin olarak arasında yer alır, yani ikisinden de farklıdır.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- yazmaç makineleri, Turing makineleri ve λ-hesabı için program yazmak, bunları kitabın simülatörlerinde çalıştırmak, izlerini okumak ve kontrol etmek;
- bu modellerin ve kısmi özyinelemeli fonksiyonların aynı fonksiyonları hesapladığını ispatlamak ve Church-Turing tezini dikkatle kullanmak;
- Ackermann-Péter fonksiyonunun hesaplanabilir olduğunu ama ilkel özyinelemeli olmadığını ispatlamak;
- evrensel bir makine kurmak, s-m-n teoremini ispatlamak ve durma probleminin karar verilemez olduğunu ispatlamak;
- bir problemi başka bir probleme indirgemek ve Post eşleme problemi, yarı gruplar için kelime problemi ve birinci mertebeden cümlelerin geçerliliği problemlerinin karar verilemez olduğunu ispatlamak;
- Rice teoremini, Rice-Shapiro teoremini ve Kleene özyineleme teoremini ispatlamak ve kendini yazdıran bir program yazmak;
- bir kümenin ancak ve ancak kendisi ve tümleyeni hesaplanabilir sayılabilir ise karar verilebilir olduğunu ispatlamak;
- hesaplanabilir fonksiyonların Robinson aritmetiğinde temsil edilebilirliğini, eksiklik teoremlerini ve F2'nin ifade ettiği Tennenbaum teoremini ispatlamak;
- bir kümeyi aritmetik hiyerarşide yerleştirmek ve sıçramalar üzerine Post teoremini ispatlamak;
- yaratıcı kümelerin tam olduğunu ispatlamak, basit bir küme kurmak ve Friedberg ile Muchnik'in öncelik yöntemini izlemek;
- Kolmogorov karmaşıklığının hesaplanabilir olmadığını ve Chaitin'in eksiklik teoremini ispatlamak;
- her hesaplanabilir sayılabilir kümenin Diofantos kümesi olduğunun ispatını izlemek ve Hilbert'in onuncu probleminin neden algoritmasının olmadığını söylemek;
- hesaplama modelleri arasında polinom zaman kaybıyla geçiş yapmak ve Cook-Levin teoremini Church teoreminin sınırlı bir biçimi olarak okumak.

## Bu kitap kimler için

Kitap, F2 Mantık'ı bitirmiş üçüncü sınıf üniversite öğrencileri içindir. Ayrıca hesaplama teorisini tam ispatlarla, çok sayıda resimle ve çalıştırılacak programlarla öğrenmek isteyen, kendi kendine öğrenen yetişkinler içindir. Bir bilgisayarın neleri yapamayacağını bilmek isteyen programcılar kitapta daha kısa bir yol izleyebilir (aşağıdaki “Okuma yolları” kısmına bakın). D14 Hesaplama Karmaşıklığı, F13 İspat Teorisi ve F21 Algoritmik Rastgelelik bu kitaptan başlar; F15 Modern Matematik Tarihi bu kitabı kullanır.

F1 İspatlar'dan tümevarımı, özyinelemeli tanımları, sayılabilir kümeleri ve köşegen yöntemini bilmeniz gerekir. F2'den önermeler ve birinci mertebeden mantığı, tamlık teoremini, Peano aritmetiğini ve Robinson aritmetiğini, sınırlı formülleri, Gödel numaralarını, $\beta$ fonksiyonunu ve eksiklik teoremlerinin ifadelerini bilmeniz gerekir. Önce @sec:f5-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten F1 ya da F2 kısmının adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve örnekler verir. Kitabın ispatsız verdiği bir teorem bunu söyler ve bir kaynak belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Bunların birçoğu simülatördür: bir yazmaç makinesi, bir Turing makinesi, özyinelemeli fonksiyonların bir değerlendiricisi, λ-terimlerinin bir indirgeyicisi. Her simülatör çalışmasını bir iz olarak, her satırda bir konfigürasyon olacak biçimde ve metindeki tablolarla aynı biçimde yazdırır. Başka bazıları ise evrensel program, s-m-n teoremi ve bir makineden bir domino kümesine indirgeme gibi program dönüştürücüleridir. Programlar, kitabın kaynağındaki `examples/F5` klasöründedir ve metnin yazdırdığı her izi kontrol eden testlerle birlikte gelir. Kitaptaki resimlerin çoğu böyle bir programın çıktısından çizilmiştir.
6. Lean. Kitabın bazı teoremleri Lean'de de ispatlanmıştır. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de kısmi özyinelemeli fonksiyonlar, Turing makineleri, durma problemi ve Rice teoremi vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Her bölümün notları, Mathlib'in o bölümün konusundaki teoremlerini anar ve bir alıştırma Lean'de bir ispat ister. Bunları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'i nasıl okuyacağınızı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanılmasını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölümün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

İspatı okumadan önce makineyi çalıştırın. Bir makinenin tanımı kısadır ve ne yaptığını görmeden okumak kolaydır. Metindeki bir makineyi simülatöre yazın, küçük bir girdiyle çalıştırın ve izini sayfadaki tabloyla karşılaştırın. Sonra bir komutu değiştirin ve neyin bozulduğunu görün.

İndirgemeyi yazmadan önce çizin. Bu kitaptaki karar verilemezlik ispatlarının çoğu aynı biçimdedir: bir problemi karara bağlayan bir makine varsayın, ondan başka bir problemi karara bağlayan bir makine kurun ve bir çelişkiye ulaşın. Varsaydığınız makineyi bir kutu olarak çizin, yeni makineyi onun çevresine çizin ve oklara hesaplanabilir dönüşümleri yazın. Böyle her ispatın açılış resmi bu çizimi gösterir.

“Church-Turing tezine göre” ifadesini bir söz olarak okuyun. Metin bir fonksiyonun tez gereğince hesaplanabilir olduğunu söylediğinde, onun için bir program yazılabileceğini ve sizin de yazabileceğinizi kastediyor. İlk bölümler bu programları eksiksiz yazar. Sonraki bölümler onları sözle anlatır ve birkaçını simülatörlerle kontrol edebilirsiniz.

İki tür önermeyi birbirinden ayrı tutun. “Bu sınıftaki her küme karar verilebilirdir” bir algoritma vererek ispatlanır. “Bu küme karar verilebilir değildir” hiçbir algoritmanın işe yaramadığını göstererek ispatlanır ve bunun için kesin tanım gerekir. Bu konudaki hataların çoğu ikisinin karıştırılmasından gelir.

## Gösterim

$\mathbb{N}$'den $\mathbb{N}$'ye kısmi bir fonksiyon $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ diye yazılır. $f$, $x$'te tanımlıysa $f(x)\!\downarrow$, değilse $f(x)\!\uparrow$ yazarız; iki taraf da tanımsızsa ya da ikisi de tanımlı ve eşitse $f(x) \simeq g(x)$ yazarız. İndisi $e$ olan program $\varphi_e$ kısmi fonksiyonunu hesaplar ve $W_e$ onun tanım kümesidir. $K$, $\{e : \varphi_e(e)\!\downarrow\}$ durma kümesidir. F1'deki eşleme $\pi(x, y)$ diye yazılır ve $\mu y$ en küçük sayı operatörüdür. $T(e, x, s)$ Kleene yüklemidir ve $U$ bir hesaplamanın çıktısını okuyan fonksiyondur. İndirgemeler $A \le_m B$, $A \le_1 B$ ve $A \le_T B$ biçimindedir ve $A'$, $A$'nın sıçramasıdır. Karar verilebilir kümelerin ve $K$'nin dereceleri $\mathbf{0}$ ve $\mathbf{0}'$'dür. Aritmetik hiyerarşinin sınıfları $\Sigma_n$, $\Pi_n$ ve $\Delta_n$'dir. λ-hesabında $\lambda x.M$ bir soyutlamadır, $M \to_\beta N$ bir indirgeme adımıdır, $M \twoheadrightarrow_\beta N$ bir adımlar dizisidir ve $c_n$, $n$'nin Church sayısıdır. Bölüm 12'de $C(x)$, bir $x$ dizgisinin sade Kolmogorov karmaşıklığı, $K(x)$ ise önek içermeyen karmaşıklığıdır; $x$ argümanı bunu $K$ durma kümesinden ayırır. Bölüm 14'te $t_M(n)$, bir $M$ makinesinin süresi, $A \le_p B$ ise polinom zamanda bir indirgemedir. “F2, Teorem 11.6” gibi bir gönderme, F2'deki numaralı bir önermeyi gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-5, hesaplama modelleriyle ilgilidir. Bölüm 1 yazmaç makinesini, hesaplanabilir fonksiyonları ve karar verilebilir kümeleri tanımlar ve sayıların dizgileri ve listeleri nasıl kodladığını gösterir. Bölüm 2 Turing makinesini tanımlar ve onun yazmaç makinesiyle aynı fonksiyonları hesapladığını ispatlar. Bölüm 3 her zaman duran ilkel özyinelemeli fonksiyonları ve hesaplanabilir ama ilkel özyinelemeli olmayan Ackermann-Péter fonksiyonunu inceler. Bölüm 4 sınırsız aramayı ekler, kısmi özyinelemeli fonksiyonlar ile hesaplanabilir fonksiyonların aynı olduğunu ispatlar ve Church-Turing tezini tartışır. Bölüm 5, hiç makinesi olmayan bir hesaplama modeli olan λ-hesabını anlatır.

Kesim II, yani Bölüm 6-8, karar verilemezlikle ilgilidir. Bölüm 6 evrensel bir program kurar ve durma probleminin karar verilemez olduğunu ispatlar. Bölüm 7 problemleri indirgemelerle karşılaştırır, Rice teoremini ispatlar ve dominolar, kelimeler ve birinci mertebeden mantık hakkında karar verilemez problemler bulur. Döşeme probleminin de karar verilemez olduğunu ispatsız ifade eder. Bölüm 8 hesaplanabilir sayılabilir kümeleri inceler ve Kleene özyineleme teoremini ispatlar.

Kesim III, yani Bölüm 9-11, mantık ve çözülemez problemlerin hiyerarşisiyle ilgilidir. Bölüm 9 Gödel'in eksiklik teoremlerini durma probleminden ispatlar. İkinci teorem için türetilebilirlik koşullarından ikisini literatürden alır. Ayrıca F2'nin ispatsız verdiği temsil edilebilirlik teoremini ve Tennenbaum teoremini ispatlar. Bölüm 10 kümeleri onları tanımlayan niceleyicilere ve onlara karar veren kâhinlere göre sıralar. Bölüm 11 çözülemezlik derecelerini inceler ve Post problemini öncelik yöntemiyle çözer.

Kesim IV, yani Bölüm 12-14, teoriyi uygular. Bölüm 12 bir dizgideki bilgiyi en kısa tanımıyla ölçer. Bölüm 13 Hilbert'in onuncu probleminin algoritmasının olmadığını ispatlar; bu, kitabın dönüm noktasıdır. Bölüm 14 bir hesaplamanın adımlarını sayar ve P ve NP sınıflarına ve Cook-Levin teoremine giden köprüyü kurar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1-4 ve 6-8 çekirdektir ve çoğu yol onlarla başlar. Aşağıdaki yollar, hedefinize göre bölümler ekler. Bir yol, atladığı bir bölümden andığı sonuçları ifade edildikleri biçimiyle alabilir; her bölümün Ön koşullar kısmı bunları belirtir.

- Eksikliğe: çekirdek, sonra Bölüm 9.
- Dönüm noktasına: çekirdek, sonra Bölüm 9 ve 13.
- Derecelere ve hiyerarşiye: çekirdek, sonra Bölüm 9, 10 ve 11.
- Programcılar için: Bölüm 1, 2, 5, 6, 7, 12 ve 14.
- D14 Hesaplama Karmaşıklığı'na: Bölüm 1, 2, 4, 6, 7, 10 ve 14.
- F21 Algoritmik Rastgelelik'e: çekirdek, sonra Bölüm 9, 10 ve 12.
- Bir dönemlik ders: Bölüm 1-4 ve 6-9.

Başlığında “Bağlantı” sözcüğü olan bazı kısımlar bir bölümü bitirir. Bunlar bölümü, bu kitabın ön koşulu olmayan bir kitaba bağlar. Bu kitaplar sonlu otomatlar için D2 Kombinatorik, tipli terimler için F4 Biçimsel Matematik ve ordinaller için F3 Kümeler Teorisi'dir. Diğerleri Pell denklemi için T1 Temel Sayı Teorisi ve P ile NP sınıfları için D12 Algoritmalar'dır. Bunları atlayabilirsiniz ve sonraki hiçbir bölüm onlara ihtiyaç duymaz.
