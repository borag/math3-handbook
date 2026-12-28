---
title: Notlar
source: content/S16-euclidean-geometry/11-constructions/notes.md
source_hash: "bc4c8453"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid'in ilk üç postülatı bu bölümün kurallarıdır [@heath1908, Cilt 1]. Bu postülatlar, herhangi bir noktadan herhangi bir noktaya bir doğru çizmemize, bir doğruyu uzatmamıza ve herhangi bir merkez ve herhangi bir yarıçapla bir çember çizmemize izin verir. I.1 önermesi, @prop:cns-equilateral önermesindeki eşkenar üçgeni çizer ve @pit:cns-euclid-gap uyarısında açıklandığı gibi, iki çemberin kesişme noktasının var olduğunu sorgulamadan kabul eder. I.2 önermesi, verilen bir noktaya verilen bir doğru parçasına eşit bir doğru parçası yerleştirir. Birçok okuyucu bunu, Öklid'in pergelinin kâğıttan kalkınca kapandığı ve bu yüzden bir uzunluğu taşıyamadığı biçiminde anlar [@joyce1996i2]. I.2 önermesi, böyle bir pergelin yine de bir doğru parçasını kopyalayabildiğini gösterir ve bundan sonra iki tür pergel aynı işi yapar.

Üç klasik problem eskidir. Eutokios'un kopyaladığı ve Eratosthenes'e ait olduğu ileri sürülen bir mektup şu hikâyeyi anlatır. Bir kâhin Delos halkına sunağı iki kat büyük yapmalarını söyledi ve onlar bunu yapamadılar. Heath mektubun Eratosthenes'e ait olmadığını düşünür, ama Smyrnalı Theon, Eratosthenes'in bir kitabından benzer bir hikâyeyi aktarır [@heath1921v1]. Sakızlı Hippokrates, MÖ beşinci yüzyılda problemi $a : x = x : y = y : 2a$ koşulunu sağlayan $x$ ve $y$ uzunluklarını bulmaya indirgedi ve Menaikhmos bunu, sonradan konik kesit adı verilen eğrilerle çözdü [@oconnor1999m]. Hippias, herhangi bir açıyı üçe bölmek için kuadratriks adlı özel bir eğri kullandı ve sonraki geometriciler aynı eğriyi daireyi kareleştirmek için kullandı [@oconnor1999hp]. Arşimet, bir dairenin alanının, dik kenarları yarıçap ve çemberin uzunluğu olan bir dik üçgenin alanına eşit olduğunu gösterdi [@heath1897]. Demek ki daireyi kareleştirmek, çemberin uzunluğuna eşit bir uzunluk çizmekle aynı problemdir. @rem:cns-neusis içindeki açıyı üçe bölme yöntemi *Lemmalar Kitabı*'nda yer alır. Bu kitap yalnızca Arapçada günümüze ulaşmıştır ve Arşimet'e atfedilir, ama bazı bölümleri daha sonraya aittir. Heath bu hikâyelerin hepsini ayrıntılı olarak anlatır [@heath1921v1, Bölüm VII].

1637'de Descartes, *Geometri* adlı kitabına uzunlukların aritmetiği ile başladı [@descartes1637]. Bir birim seçti, iki uzunluğun çarpımını ve bölümünü @prop:cns-fourth önermesindeki gibi benzer üçgenlerle, karekökü ise @prop:cns-root önermesindeki gibi bir yarım çemberle çizdi. Sonra her problemi bir denklem olarak yazdı. Bu, @rem:cns-only-these içindeki düşüncedir ve Bölüm 12'deki koordinatlı geometrinin başlangıcıdır.

Carl Friedrich Gauss, on sekiz yaşındayken, 30 Mart 1796'da günlüğüne 17 kenarlı düzgün çokgenin çizilebileceğini yazdı [@oconnor1996b]. Düzgün çokgenlerin teorisini sayı teorisi kitabının VII. kısmında verdi [@gauss1801]. $n$ kenarlı bir düzgün çokgenin, ancak ve ancak $n$ sayısı 2'nin bir kuvveti ile farklı Fermat asallarının çarpımı ise çizilebileceğini söyledi. Bu çokgenlerin çizilebildiğini ispatladı, ama diğerlerinin çizilemeyeceğinin ispatını yayımlamadı. Bu ispatı 1837'de Pierre Wantzel verdi; aynı kısa makalede küpün hacminin iki katına çıkarılamayacağını ve açının üçe bölünemeyeceğini de ispatladı [@wantzel1837]. Daireyi kareleştirme problemi 1882'ye kadar bekledi: Ferdinand von Lindemann o yıl $\pi$ sayısının tam sayı katsayılı bir polinom denkleminin kökü olmadığını ispatladı [@lindemann1882]. İspatında Charles Hermite'in 1873'te $e$ sayısı için kullandığı yöntemi kullandı [@oconnor2001l].

Başka araç takımları da aynı noktaları verir. Georg Mohr 1672'de ve Lorenzo Mascheroni 1797'de, cetvel ve pergelle çizilen her noktanın yalnızca pergelle de bulunabileceğini gösterdi [@oconnor2004mo; @oconnor2004ma]. @exr:cns-compass-double ilk adımdır. Jean-Victor Poncelet 1822'de önerdi ve Jakob Steiner 1833'te ispatladı: başlangıçta bir çember ve merkezi çizilmişse yalnızca bir cetvel yeter [@oconnor2009s]. İşaretli bir cetvel daha fazlasını verir: bir neusis ile bir açıyı üçe bölebilir ve $\sqrt[3]{2}$ uzunluğunu çizebiliriz [@heath1921v1].

## Buradan nereye

Bölüm 12 düzleme koordinat koyar. Bir doğru birinci dereceden bir denklem, bir çember ikinci dereceden bir denklem olur ve doğruların ile çemberlerin kesişme noktaları bu denklemler çözülerek bulunur. Bu, @thm:cns-field teoreminin karşıtının @rem:cns-only-these içinde özetlenen ispatının ilk aşamasıdır. İkinci aşama ve @thm:cns-impossible teoreminin ispatı, bir cisim genişlemesinin derecesini gerektirir. Bu kavramı A5, Bölüm 1 tanıtır, ispatları da A5, Bölüm 3 verir. $\pi$ sayısının aşkın olduğunun ispatı analiz kullanır ve sayı teorisi kitaplarında yer alır.

@sec:cns-basic kısmındaki orta dikmeler ve açıortaylar, Bölüm 9'daki üçgenin özel noktalarına götürür. @prop:cns-sss-exists önermesindeki üçgen çizimi, Bölüm 2'deki eşlik kurallarını tamamlar: KKK kuralı üç kenarın üçgeni belirlediğini, Aksiyom 8 ise böyle bir üçgenin var olduğunu söyler.

## Başka kitaplar

Kiselev [@kiselev2006] temel çizimleri erken verir ve bunlarla birçok çizim problemini, bir inceleme, bir çizim, bir ispat ve çözüm sayısının tartışılmasıyla çözer. Hadamard [@hadamard2008] zor çizim problemlerinden oluşan uzun bir küme içerir. Jacobs [@jacobs2003] çizimleri özenle ve çok sayıda şekille öğretir. Courant ve Robbins [@courant1996, Bölüm III] üç problemin imkânsızlığını polinomlardan öte cebir kullanmadan ispatlar ve yalnızca pergelle yapılan çizimleri de açıklar. Hartshorne [@hartshorne2000] Öklid ve Hilbert aksiyomlarını, iki çemberin kesiştiğini söyleyen aksiyomu ve çizilebilir uzunluklar cismini üniversite düzeyinde inceler.
