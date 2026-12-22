---
title: Bir grafiğin altındaki alan
source: content/N1-calculus/10-riemann-integral/01-ri-area.md
source_hash: "82119ea9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dikdörtgenin alanını biliyoruz: genişliği ile yüksekliğinin çarpımıdır. Üçgen, bir dikdörtgenin yarısıdır ve çokgen üçgenlerin birleşimidir, bu yüzden çokgenlerin de alanı vardır. @fig:ri-area-problem içinde $[0, 1]$ üzerinde $x^2$ fonksiyonunun grafiğinin altında kalan bölgenin eğri bir kenarı vardır ve onu hiçbir sonlu üçgen kümesi doldurmaz. Bölgenin alanını hemen tanımlamaya çalışmayız. Önce alandan küçük kalan sayıları ve alanı aşan sayıları buluruz.

$[0, 1]$ aralığını $1/n$ genişliğinde $n$ parçaya bölün. Bölme noktaları $0, \tfrac1n, \tfrac2n, \dots, 1$ olsun. $[\tfrac{k-1}{n}, \tfrac{k}{n}]$ parçasında $x^2$ artar, bu yüzden en küçük değeri $(\tfrac{k-1}{n})^2$ ve en büyük değeri $(\tfrac kn)^2$ olur. Birinci yükseklikteki dikdörtgen bölgenin içinde kalır. İkinci yükseklikteki dikdörtgen ise bölgenin o parça üzerindeki kısmını içine alır. $n = 4$ için iç dikdörtgenlerin toplam alanı şudur:
$$ \frac14 \Big( 0 + \frac1{16} + \frac4{16} + \frac9{16} \Big) = \frac{14}{64} = 0.21875 , $$
dış dikdörtgenlerin toplam alanı da şudur:
$$ \frac14 \Big( \frac1{16} + \frac4{16} + \frac9{16} + \frac{16}{16} \Big) = \frac{30}{64} = 0.46875 . $$
Bölgenin bir alanı varsa, bu iki sayının arasındadır. $n = 10$ için iki sayı $0.285$ ve $0.385$'tir ve aralık daha kısadır.

::: example ex:ri-squares ($x^2$ için iç ve dış alanlar)
Genel $n$ için iç alan şudur:
$$ L_n = \frac1n \sum_{k=1}^{n} \Big( \frac{k-1}{n} \Big)^2 = \frac{1}{n^3} \sum_{j=0}^{n-1} j^2 = \frac{(n-1)n(2n-1)}{6n^3} , $$
burada F1, Bölüm 7'nin tümevarımla ispatladığı $1^2 + 2^2 + \dots + m^2 = m(m+1)(2m+1)/6$ formülünü kullandık. Aynı biçimde dış alan şudur:
$$ U_n = \frac{1}{n^3} \sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6n^3} . $$
İki toplam yalnızca ilk ve son terimde farklıdır, bu yüzden $U_n - L_n = \frac{1}{n^3}(n^2 - 0) = \frac1n$ olur. Çarpımları açın: $L_n = \frac13 - \frac{1}{2n} + \frac{1}{6n^2}$ ve $U_n = \frac13 + \frac{1}{2n} + \frac{1}{6n^2}$. Böylece her $n$ için $L_n < \tfrac13 < U_n$ olur.
:::

$\tfrac13$ sayısı her iç alanla her dış alanın arasındadır. Böyle olan tek sayı odur. Bir $A$ sayısı da her $n$ için $L_n$ ile $U_n$ arasındaysa, her $n$ için $|A - \tfrac13| \le U_n - L_n = \frac1n$ olur ve Arşimet özelliği (@cor:reals-one-over-n) $A = \tfrac13$ sonucunu verir. Bu bölüm alanı böyle tanımlar: böyle tek bir sayı olduğunda, grafiğin altındaki alan bütün iç ve bütün dış basamaklı şekillerin arasında kalan bu tek sayıdır. Okuldan bildiğimiz $\tfrac13$ değeri doğrudur ve artık nedenini de biliyoruz.

Örnekte, her makul alan kavramının sahip olması gereken üç olgu kullandık. İntegralin de bunlara sahip olması gerektiği için onları sıralıyoruz.

1. Genişliği $w$ ve yüksekliği $h$ olan bir dikdörtgenin alanı $wh$'dir.
2. Başka bir bölgenin içinde kalan bir bölgenin alanı, ondan büyük değildir.
3. Düşey bir doğruyla iki parçaya kesilen bir bölgenin alanı, parçaların alanları toplamıdır.

Olgu 1'e göre basamaklı şekillerin alanları $L_n$ ve $U_n$'dir. Olgu 2 bölgenin alanını bu ikisinin arasına koyar, olgu 3 de dikdörtgenleri parça parça toplamamızı sağlar.

İki değişiklik bu hesabı genel bir tanıma çevirir. Birincisi, fonksiyonun monoton olması gerekmez. $f$'nin inip çıktığı bir parçada iç dikdörtgen için doğru yükseklik $f$'nin o parçadaki infimumu, dış dikdörtgen için supremumu olur. İnfimum, parçanın bir ucundaki değer olmak zorunda değildir ve $f$ sürekli değilse fonksiyonun bir değeri bile olmayabilir. $\mathbb{R}$'nin tamlığı, $f$ sınırlı olduğunda infimumun ve supremumun var olduğunu garanti eder. İkincisi, parçaların genişliklerinin eşit olması gerekmez. Bir yerde dik, başka bir yerde düz olan bir eğri için, dik olduğu yerde dar parçalar daha iyi sonuç verir. Bu yüzden $[a, b]$ aralığının bütün sonlu kesimlerine izin veriyoruz.

Bir fonksiyon, @fig:ri-area-problem (b) içindeki gibi negatif değerler de alabilir. O zaman basamaklı şekillerin dikdörtgenlerinin yükseklikleri negatiftir ve $-$ işaretiyle sayılırlar. Böyle bir fonksiyonun integrali işaretli alandır: eksenin üstündeki alandan eksenin altındaki alan çıkarılır. Şekildeki $[0, 3.4]$ üzerinde $g(x) = 0.6(x - 1)(x - 2.6)$ fonksiyonu için iki pozitif parça ve negatif parça birlikte $0.68$ verir. Bu sayıyı Bölüm 11'de hesaplarız. Uygulamaların istediği şey işaretli alandır. $v(t)$ bir arabanın yol boyunca hızı ise, $v$'nin bir zaman aralığı üzerindeki integrali konumdaki değişimdir. Geriye doğru sürerek geçen zaman $-$ işaretiyle sayılır.

::: remark rem:ri-why-define (Neden bir tanım gerekir)
Okulda integral “bir ters türevin değişimi” olarak tanımlanır. Bu tanım bir ters türevin var olduğunu varsayar ve sıçrama içeren bir basamak fonksiyonu gibi ters türevi olmayan bir fonksiyonun integraline anlam vermez. Ayrıca integralin neden bir alan olduğunu da gizler. Basamaklı şekillerle verilen tanım, basamaklı şekillerin birbirine kapandığı her sınırlı fonksiyon için çalışır. Bölüm 11 sonra okul kuralını bir teorem olarak ispatlar: analizin temel teoremi.
:::

::: check chk:ri-area
1. $[0, 1]$ üzerinde $x^2$ için $n = 5$ eşit parçayla iç ve dış alanı hesaplayın ve $U_5 - L_5 = \tfrac15$ olduğunu kontrol edin.
2. $[0, 1]$ üzerinde $f(x) = 1 - x^2$ için, her parçanın hangi ucu iç dikdörtgeni verir? İç ve dış alanları @ex:ri-squares içindeki $L_n$ ve $U_n$ cinsinden yazın.
3. $|A - \tfrac13| \le \tfrac1n$ ile yapılan akıl yürütme neden yalnızca $A$'nın $\tfrac13$'e yakın olduğunu değil, $A = \tfrac13$ olduğunu gösterir?
:::
