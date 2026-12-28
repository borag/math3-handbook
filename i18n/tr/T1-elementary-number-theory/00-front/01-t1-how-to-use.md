---
title: Bu kitap nasıl kullanılır
source: content/T1-elementary-number-theory/00-front/01-t1-how-to-use.md
source_hash: "f43c746e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

13 asalı $2^2 + 3^2$ toplamına eşittir, 7 asalı ise iki karenin toplamı değildir. $x^2 \equiv 2 \pmod{7}$ denkliğinin çözümleri $x \equiv 3$ ve $x \equiv 4$'tür, $x^2 \equiv 3 \pmod{7}$ denkliğinin ise hiç çözümü yoktur. $x^2 - 61y^2 = 1$ denkleminin pozitif tam sayılarda bir çözümü vardır ve en küçük çözümde $x = 1\,766\,319\,049$ olur. Bir bilgisayar, 600 basamaklı bir sayının asal olduğuna saniyenin küçük bir kesrinde karar verir, ama bilinen hiçbir yöntem böyle iki asalın çarpımının çarpanlarını bulamaz. Bu kitap bu olguların her birini açıklar. Kitabın merkezindeki teorem karesel karşılıklılık yasasıdır ve kitap onu iki yolla ispatlar. @fig:t1-chapter-graph içindeki resim, kitabın altı kesimini ve kesimlerin birbirine nasıl dayandığını gösterir.

::: figure fig:t1-chapter-graph {fig=t1-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, altı kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Kesim VI öteki bütün kesimleri kullanır, bu yüzden onların üstünde bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III ve V, Kesim III'ü de Kesim IV ve V kullanır.
:::

## Neden okumalı

F1 İspatlar kitabı bölünebilmeyi, asalları, denklikleri, Fermat ve Euler teoremlerini, Çin kalan teoremini ve RSA'yı öğretir. Bu kitap sonraki soruları sorar. Hangi asallar iki karenin toplamıdır? $x^2 \equiv a \pmod{p}$ denkliğinin ne zaman çözümü vardır ve çözümü nasıl bulursunuz? Hangi denklemlerin tam sayı çözümleri vardır ve bir denklemin hiç çözümü olmadığını nasıl ispatlarsınız? $x$'e kadar kaç asal vardır? Bir bilgisayar yüzlerce basamaklı bir sayının asal olup olmadığını nasıl test eder? Cevaplar yalnızca tam sayıları kullanır, ama matematiğin en derin ve en eski sonuçlarından bazılarıdır. Kitap yalnızca F1'i gerektirir, bu yüzden lisenin son yılındaki güçlü bir öğrenci onu okuyabilir. Son bölümü, sayı teorisinin olimpiyat problemlerinde kullanılan yöntemlerini bir araya toplar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- $\mathbb{Z}/n\mathbb{Z}$ içinde hesap yapmak: doğrusal denklikleri ve polinom denkliklerini çözmek, $p$ modülündeki bir kökü $p^k$ modülündeki bir köke yükseltmek ve $n$ modülündeki bir problemi asal kuvvetleri modülündeki problemlere ayırmak;
- $n$ modülünde bir tersinir elemanın mertebesini hesaplamak, ilkel kökleri bulmak ve hangi modüllerin ilkel kökü olduğunu söylemek;
- $x^2 \equiv a \pmod{p}$ denkliğinin çözümü olup olmadığına Legendre ve Jacobi sembolleriyle ve karesel karşılıklılık yasasıyla karar vermek ve çözümü bulmak;
- karesel karşılıklılığı iki yolla ispatlamak: Gauss lemması ve kafes noktalarının sayımıyla, bir de Gauss toplamlarıyla;
- çarpımsal fonksiyonlarla, Dirichlet evrişimiyle ve Möbius ters çevirmesiyle çalışmak ve aritmetik fonksiyonların toplamlarını kestirmek;
- hangi sayıların iki karenin toplamı olduğunu ve bunun kaç yolla olduğunu söylemek ve her pozitif tam sayının dört karenin toplamı olduğunu ispatlamak;
- sürekli kesirleri ve yakınsayanlarını hesaplamak ve onları en iyi yaklaşımlar ve Pell denklemi için kullanmak;
- Diofant denklemlerini çarpanlara ayırarak, denkliklerle ve sonsuz inişle çözmek;
- $x$'e kadar olan asalların sayısı için Chebyshev sınırlarını ve Bertrand postulatını ispatlamak;
- yüzlerce basamaklı bir tam sayının asal olup olmadığını test etmek, küçük sayıları çarpanlarına ayırmak ve RSA'nın neden çalıştığını ve onu neyin kırabileceğini açıklamak;
- olimpiyat problemlerinde mertebeleri, üs yükseltmeyi, Vieta atlamasını ve Zsigmondy teoremini kullanmak.

## Bu kitap kimler için

Kitap, F1 İspatlar kitabını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Matematik olimpiyatlarına hazırlanan güçlü lise öğrencileri ve kriptografinin ve matematiğin geri kalanının kullandığı sayı teorisini öğrenmek isteyen yetişkinler için de yazılmıştır. Sayı teorisi rafının ilk kitabıdır. T2 Cebirsel Sayı Teorisi, T3 Analitik Sayı Teorisi ve T4 Eliptik Eğriler bu kitaptan başlar.

F1 gerekir, özellikle Bölüm 8 ve 9: bölünebilme, Öklid algoritması ve Bézout özdeşliği, asallar ve tek türlü çarpanlara ayırma, denklikler, Fermat ve Euler teoremleri, Çin kalan teoremi ve RSA. F1'den ayrıca Bölüm 3'teki çelişkiyle ispatlar, Bölüm 6'daki denklik bağıntıları, Bölüm 7'deki tümevarım ve binom katsayıları ve Bölüm 10'daki güvercin yuvası ilkesi gerekir. Okuldan ikinci dereceden denklemler ve Vieta formülleri (S15) ve karmaşık düzlemdeki birim kökler (S23, Bölüm 10) gerekir. Birçok okur D1 Ayrık Matematik, N1 Analiz ve A3 Gruplar kitaplarını da okumuştur. Bu kitap onlara dayanmaz, ama onlarla nerede buluştuğunu söyler. Önce @sec:t1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım elle yapabileceğiniz bir tabloyla ya da küçük bir hesapla başlar, sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Birçok kısım, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/T1` klasöründedir ve onları kontrol eden testlerle birliktedir. $n$ modülünde kuvvetleri ve tersleri, ilkel kökleri, $p$ modülünde karekökleri, Legendre ve Jacobi sembollerini, aritmetik fonksiyonları, sürekli kesirleri ve Pell denkleminin çözümlerini hesaplarlar; ayrıca sayıların asal olup olmadığını test eder ve sayıları çarpanlarına ayırırlar.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları araştırma makalelerinden ve klasik kitaplardandır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunmalı

İspatlar bu kitabın asıl içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Sayı teorisi deneysel bir konudur. Bir teoremi okumadan önce hesap yapın: 13 modülünde kareleri listeleyin, 11 modülünde tersinir elemanların mertebelerini bulun, $\sqrt{7}$'nin sürekli kesrini hesaplayın. Bu kitabın teoremlerinin çoğu böyle tablolardan bulunmuştur ve bir tablo çoğu zaman bir ispatın fikrini gösterir. Büyük tablolar için bilgisayar yararlıdır ve kitabın Go programları bunların çoğunu üretir. Küçük olanları önce elle yapın.

## Gösterim

Kitap, $n$ modülünde tam sayılar için $\mathbb{Z}/n\mathbb{Z}$, onun tersinir elemanları, yani tersi olan sınıflar için $(\mathbb{Z}/n\mathbb{Z})^\times$ yazar. F1 aynı küme için $\mathbb{Z}_n$, A3 ise tersinir elemanlar için $U(n)$ yazar. Sayı teorisi üzerine sonraki kitaplar $\mathbb{Z}_p$'yi başka bir nesne, $p$-adik tam sayılar için kullanır; bu yüzden bu kitap $\mathbb{Z}_n$ kullanmaz. $a$'nın $n$ modülündeki mertebesi $\operatorname{ord}_n(a)$'dır. Legendre sembolü $\left(\frac{a}{p}\right)$, $a$ sayısı $p$ modülünde sıfırdan farklı bir kare ise $1$, kare değilse $-1$, $p$ sayısı $a$'yı bölüyorsa $0$'dır. $p$ asalının $n$ içindeki üssü $v_p(n)$'dir. Bölüm 5, $n$'nin bölenlerinin sayısı için $\tau(n)$, bölenlerin toplamı için $\sigma(n)$ ve Möbius fonksiyonu için $\mu(n)$ kullanır; bazı kitaplar $\tau(n)$ yerine $d(n)$ yazar. Bölüm 10, $x$'e kadar olan asalların sayısı için $\pi(x)$, doğal logaritma için $\log x$ kullanır. “F1, Kısım 9.5” gibi bir gönderme, F1'in bir kısmını gösterir.

## Altı kesim

Kesim I, Bölüm 1 ve 2, $n$ modülünde tam sayıları inceler: doğrusal denklikleri ve polinom denkliklerini, tersinir elemanları, bir dönüşüm olarak Çin kalan teoremini ve asal kuvvetlerine yükseltmeyi. Sonra tersinir elemanların mertebelerini ve ilkel kökleri inceler. Kesim II, Bölüm 3 ve 4, hangi sayıların bir asal modülünde kare olduğunu sorar. Legendre sembolünü tanımlar ve kitabın dönüm noktası olan karesel karşılıklılık yasasını iki yolla ispatlar. Kesim III, Bölüm 5 ve 6, $n$'nin bölenlerinin sayısı ve toplamı gibi fonksiyonları Dirichlet evrişimi ve Möbius ters çevirmesiyle inceler. Sonra hangi sayıların iki karenin ve dört karenin toplamı olduğuna karar verir. Kesim IV, Bölüm 7-9, gerçek sayılara sürekli kesirler yardımıyla kesirlerle yaklaşır, sürekli kesirlerle Pell denklemini çözer ve başka Diofant denklemlerini çarpanlara ayırarak, denkliklerle ve inişle çözer. Kesim V, Bölüm 10 ve 11, asalları Chebyshev sınırlarıyla ve Bertrand postulatıyla sayar, aritmetik dizilerdeki asallara ilk bir bakış atar, sayıların asal olup olmadığını test eder ve sayıları çarpanlarına ayırır. Kesim VI, Bölüm 12, kitabın olimpiyat problemlerinde kullanılan yöntemlerini bir araya toplar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik ana yol: Bölüm 1-5, Kısım 6.1-6.3, Kısım 7.1-7.4 ve Bölüm 8.
- Olimpiyat yolu: Bölüm 1-3, Kısım 4.1, Kısım 6.1-6.3, Bölüm 9 ve Bölüm 12.
- Hesaplama ve kriptografi yolu: Bölüm 1 ve 2, Kısım 3.1, 3.2 ve 3.4, Kısım 4.6 ve Bölüm 11, Go programlarıyla birlikte.
- T2 Cebirsel Sayı Teorisi ve T4 Eliptik Eğriler kitaplarına giden yol: Bölüm 1-4 ve Bölüm 6-9.
- T3 Analitik Sayı Teorisi kitabına giden yol: Bölüm 1 ve 2, Bölüm 5 ve Bölüm 10.
