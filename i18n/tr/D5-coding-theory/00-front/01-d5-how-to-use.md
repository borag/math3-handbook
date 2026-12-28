---
title: "Bu kitap nasıl kullanılır"
source: content/D5-coding-theory/00-front/01-d5-how-to-use.md
source_hash: "98c7feeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir arkadaşınız $\mathbb{F}_7$ cismi üzerinde bir $f(x) = a + bx$ polinomu seçer ve size onun yedi değerini, $f(0), f(1), \dots, f(6)$ değerlerini gönderir. Kanal gürültülüdür ve siz $2, 5, 0, 4, 0, 1, 6$ alırsınız. Yedi değerin en çok ikisi yanlıştır. Arkadaşınız hangi polinomu seçti? Derecesi en çok 1 olan iki farklı polinom, en çok bir noktada aynı değeri alır. Demek ki yanlış bir polinom, doğru değerlerin en çok biriyle ve yanlış değerlerin en çok ikisiyle uyuşur. Bu en çok üç değer eder, oysa doğru polinom en az beş değerle uyuşur. 49 polinomun hepsi üzerinde bir arama cevabı bulur: $f(x) = 2 + 3x$; bu polinom yalnızca 2 ve 5'teki değerleri tutturmaz. Arkadaşınızın göndereceği iki sayı vardı, yedi sayı gönderdi ve fazladan gönderilen beş değer iki hatanın düzeltilmesinin bedeli oldu. Bir disk ya da bir karekod da aynı biçimde, 256 elemanlı bir cisim üzerinde çalışır. Orada arama umutsuzdur: 255 yer arasından 16 yanlış yer yaklaşık $10^{25}$ yolla seçilebilir. Bu kitap böyle hataları cebirle bulur. @fig:d5-chapter-graph içindeki resim, kitabın on üç bölümünü ve bölümlerin birbirine nasıl dayandığını gösteriyor.

::: figure fig:d5-chapter-graph {fig=d5-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, dört kesim hâlinde ve kısa başlıklarla. RS, Reed-Solomon demektir. Aynı kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan her bölümü de kullanır. Bölüm 4, 6, 7 ve 9 bazı örneklerini Bölüm 3'ten alır ve okur bu örnekleri atlayabilir.
:::

## Neden okumalı

Her kanal hata yapar. Bir uzay sondasından gelen radyo sinyali zayıftır, bir diskte çizikler, basılı bir kodda lekeler vardır. Çare, iletinin gerektirdiğinden daha çok sembolü, alıcının bildiği bir örüntüye göre göndermektir. İzin verilen örüntülerin kümesi bir koddur. Üç istek birbiriyle çatışır: bir kod az sembol harcamalı, çok hata düzeltmeli ve düzeltme hızlı olmalıdır.

Shannon 1948'de her gürültülü kanal için iyi kodların var olduğunu ispatladı, ama ispatı kodu rastgele seçiyordu. Hamming ve Golay ilk iyi kodları aşağı yukarı aynı zamanda yazdı. O zamandan beri en iyi araçlar cebirden geldi: $\mathbb{F}_q^n$'nin alt uzayları, polinom halkalarının idealleri ve sonlu cisimlerdeki kökler. Kitap, Guruswami ve Sudan'ın algoritmasıyla (1999) biter. Bu algoritma, oranı $R$ olan bir Reed-Solomon kodunu, hataların kesri $1 - \sqrt{R}$ sayısına yakın olduğunda bile polinom zamanda çözer. Olağan sınır, yani en küçük uzaklığın yarısı, yaklaşık $(1 - R)/2$ kadarlık bir kesirdir. $R = 1/4$ için bu kesirler 0.5 ve 0.375'tir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- doğrusal bir kodun uzunluğunu, boyutunu ve en küçük uzaklığını bir üreteç matrisinden ya da bir parite denetim matrisinden hesaplamak ve kodu sendromlarla çözmek;
- Hamming, Golay, Reed-Solomon, BCH ve Reed-Muller kodlarını kurmak ve en küçük uzaklıklarını ispatlamak;
- Singleton, Hamming ve Plotkin sınırları ile Gilbert ve Varshamov'un sınırını ispatlamak ve bir kod ailesini oran ve göreli uzaklık düzlemine yerleştirmek;
- devirli bir kodu $\mathbb{F}_q[x]/(x^n - 1)$'in bir ideali olarak ele almak ve uzaklığı üzerine bir sınırı sıfırlarından okumak;
- bir Reed-Solomon kodunu, uzaklığının yarısına kadar, Berlekamp ve Welch'in, Peterson, Gorenstein ve Zierler'in, Sugiyama'nın ve Berlekamp ve Massey'nin algoritmalarıyla çözmek;
- bir dual kodun ağırlık sayacını MacWilliams özdeşliğiyle hesaplamak ve bir kodun büyüklüğünü doğrusal programlamayla sınırlamak;
- Assmus ve Mattson teoremiyle bir kodun kelimelerinde tasarımlar bulmak;
- bir genişletici kodu bit çevirerek doğrusal zamanda çözmek;
- Guruswami ve Sudan algoritmasının tam ispatını okumak ve bu algoritmayla bir Reed-Solomon kodunu, uzaklığının yarısının ötesinde çözmek.

## Bu kitap kimler için

Kitap, D2 Kombinatorik ve A5 Galois Teorisi kitaplarını bitirmiş, üniversitenin dördüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. Arkadaşlarınızla ya da bir sınıfla çalışabilir, programları birlikte çalıştırıp sonuçları karşılaştırabilirsiniz. Dört cilt bu kitaptan yola çıkar: C38 Kuantum Hesaplama, D16 Sözderastgelelik, D19 Tasarımlar ve Ayrışımlar ve P19 Modern Kodlama Teorisi.

Kitabın iki kökü vardır: sonlu bir cisim üzerinde, alt uzaylarını D2'nin saydığı doğrusal cebir ve A5'in sonlu cisimleri. D2'den Kısım 4.4 gerekir; o kısım $\mathbb{F}_p^n$'nin alt uzaylarını Gauss binom katsayılarıyla sayar. Aynı ispat her sonlu cisim üzerinde geçerlidir. D2, Kısım 4.6 doğrusal bir kodun böyle bir alt uzay olduğunu haber vermişti ve bu kitabın Bölüm 2'si oradan başlar. Ayrıca D2, Kısım 9.6'daki, indirgenemez polinomların Möbius ters çevirmesiyle sayımı gerekir.

A5'ten en başta Bölüm 5 gerekir: $q$ elemanlı bir cisim vardır ve tektir, çarpımsal grubu devirlidir, alt cisimleri ve Frobenius dönüşümü bilinir. A5'in sonlu cisimlere ve kodlamaya giden yolunu, yani A5, Bölüm 1, 2, 4, 5, 6 ve 7'yi izlediyseniz bu kitap o yolun sonraki adımıdır. Bu kitabın hiçbir kısmı, sonsuz genişlemeler için Galois teorisinin temel teoremini ya da çözülebilir denklemler üzerine teoremi gerektirmez.

Bu iki cilt daha önceki ciltlere dayanır ve bu kitap onları da kullanır. A1 serinin ilk kodunu, uzunluğu 7 olan Hamming kodunu A1, Kısım 4.7'de verdi; matrisler, rank ve sıfır uzayları da oradan gelir. A2 bölüm uzaylarını ve sıfırlayanları, A3 yan kümeleri ve grup etkilerini verir. A4 polinom halkalarını, idealleri, Öklid algoritmasını ve Çin kalan teoremini verir. D1, çizgeleri D1, Bölüm 9 ve 10'da, sonlu olasılık uzaylarını ise Markov ve Chebyshev eşitsizlikleriyle birlikte D1, Bölüm 15'te verir. Bu kitabın dayandığı kitaplar arasında F1, N1 ve okul ciltleri de vardır. P1 ya da P5 gerekmez: Bölüm 1, gürültülü kanalı sonlu bir olasılık uzayı olarak kurar.

Önce @sec:d5-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A1, A2, A4, A5, D1 ya da D2 kısmını belirtir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve elinizde tutabileceğiniz bir kod hakkında bir açılış sorusu; örneğin uzunluğu 7 olan Hamming kodu ya da Golay kodunun ağırlığı 8 olan 759 kelimesi. Bölümün Go programı küçük durumu aramayla yanıtlar. Sonra teorem genel durumu yanıtlar ve metin ikisini karşılaştırır.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, ispatlı teoremler ve örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün Go dilinde bir paketi vardır; paket kitabın kaynağındaki `examples/D5` klasöründedir ve onu kontrol eden testlerle birliktedir. Bölüm 5'ten itibaren bölümler, sonlu cisimlerin aritmetiği için ortak bir paket kullanır: `examples/D5/gf`. Bu paket A5'in tablolarıyla test edilmiştir.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende on altı alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir başkası Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız verilir, çünkü ispatları bu kitabın alabileceğinden fazlasını ister. Bölüm 3'te Tietäväinen ve van Lint'in mükemmel kodlar üzerine teoremi ve Bölüm 10'da Gleason'ın öz-dual kodlar üzerine teoremi bunların arasındadır. Bölüm 10'da McEliece, Rodemich, Rumsey ve Welch'in sınırı ve Bölüm 12'nin açık genişleticileri de ispatsız verilir. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve bir hesabın ulaşabildiği yerde teoremi örnekler üzerinde kontrol eder.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. Serinin kütüphanesinde bu kitabın her bölümü için bir modül vardır. Lean kütüphanesi Mathlib'de Hamming uzaklığı, entropi fonksiyonları, sonlu cisimler, Öklid algoritmasıyla birlikte polinomlar, Vandermonde determinantları ve Lagrange interpolasyonu vardır. Doğrusal, devirli, Reed-Solomon, BCH, Reed-Muller ya da Golay kodları, ağırlık sayaçları, Steiner sistemleri, genişleticiler ve listeyle çözme ise yoktur. Bu yüzden bu konuların tanımları serinin kütüphanesindedir.

## Nasıl okunur

Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce küçük bir kod alın ve kelimelerini yazın. Sonra soruya neyin karar verdiğini sorun: yuvarların bir sayımı mı, bir rank mı, bir polinomun bir kökü mü, yoksa bir karakterler toplamı mı? İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap üç kurala uyar.

- Her bölüm, elinizde tutabileceğiniz bir kod hakkında bir soruyla açılır ve bir program küçük durumu aramayla yanıtlar.
- Her çözücü bir programdır. Program bir kanaldan rastgele kelimeler gönderir, onları çözer ve başarısızlıkların sayısını teoremin sınırının yanına yazdırır. Tohum sabittir; metin de tohumu ve deneme sayısını verir.
- Her bölümde sekiz, Bölüm 13'te ise on resim vardır. Her resmi bir program çizer ve `examples/D5` içindeki bir Go paketi bölümün sayılarını hesaplar; böylece onları yeniden hesaplayabilirsiniz.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. Uzunluğu 7 olan Hamming kodunun 16 kelimesi vardır: ağırlığı 0 olan 1, ağırlığı 3 olan 7, ağırlığı 4 olan 7 ve ağırlığı 7 olan 1 kelime. İkili Golay kodunun, uzunluğu 23 olan $2^{12}$ kelimesi vardır ve bunların etrafındaki 3 yarıçaplı yuvarlar uzayı örtüşmeden doldurur. Gerçekten de $2^{12}(1 + 23 + 253 + 1771) = 2^{23}$. $\mathbb{F}_{32}$ üzerinde, uzunluğu 32 ve boyutu 4 olan bir Reed-Solomon kodu alın. Tek türlü çözme 14 hatayı, Sudan algoritması 19 hatayı, Guruswami ve Sudan'ın algoritması ise 22 hatayı düzeltir.

Bir bölümün programını, bir kelimeyi elle çözdükten sonra çalıştırın. Sonra teoremin izin verdiğinden bir fazla hata ekleyin ve çözücünün ne yanıt verdiğine bakın.

## Gösterim

$\mathbb{F}_q$, $q$ elemanlı cisimdir ve $\mathbb{F}_q^n$, onun üzerinde uzunluğu $n$ olan kelimelerin uzayıdır. Bir $x$ kelimesinin $\operatorname{wt}(x)$ ağırlığı, sıfırdan farklı konumlarının sayısıdır. İki kelimenin $d(x, y)$ uzaklığı, farklı oldukları konumların sayısıdır. $V_q(n, r)$, sabit bir kelimeye uzaklığı en çok $r$ olan kelimelerin sayısıdır.

Bir $(n, M, d)_q$ kodunun, $q$ sembollü bir alfabe üzerinde uzunluğu $n$ olan $M$ kelimesi vardır ve $d$, bunların ikisi arasındaki en küçük uzaklıktır. Bir $[n, k, d]_q$ kodu doğrusaldır: $\mathbb{F}_q^n$'nin, boyutu $k$ ve en küçük uzaklığı $d$ olan bir alt uzayıdır. $q = 2$ olduğunda $q$ indisi yazılmaz; gerekmediğinde $d$ de yazılmaz. $R$ bir kodun oranıdır, doğrusal bir kod için $k/n$'dir; $\delta = d/n$ ise kodun göreli uzaklığıdır. $A_q(n, d)$, uzunluğu $n$ ve en küçük uzaklığı $d$ olan bir kodun en büyük kelime sayısıdır. $C^\perp$, $C$'nin dual kodudur. $h$ ve $h_q$, ikili ve $q$'lu entropi fonksiyonlarıdır; $\log_2$, 2 tabanında logaritmadır.

$R_n$, $\mathbb{F}_q[x]/(x^n - 1)$ halkasıdır ve indis onu $R$ oranından ayırır. $\operatorname{RS}_q[n, k]$ bir Reed-Solomon kodu, $\operatorname{RM}(r, m)$ ise bir Reed-Muller kodudur. $W_C(x, y)$, $C$'nin ağırlık sayacıdır ve $K_k$ bir Krawtchouk polinomudur. $S(t, k, v)$ bir Steiner sistemidir ve $J_q(\delta)$, Bölüm 13'ün Johnson yarıçapıdır.

“A5, Önerme 5.3” gibi bir gönderme A5'in bir sonucunu gösterir.

## Dört kesim

Kesim I, Bölüm 1-4, kodlar ve sınırları hakkındadır. Bölüm 1 kodları, uzaklığı ve gürültülü kanalı tanımlar ve ikili simetrik kanal için Shannon teoremini ispatlar. Bölüm 2 bir kodu, bir üreteç matrisiyle ya da bir parite denetim matrisiyle verilen bir alt uzaya dönüştürür ve onu sendromlarla çözer. Bölüm 3, yuvarları uzayı örtüşmeden dolduran Hamming ve Golay kodlarını kurar. Bölüm 4, her kodun uyduğu sınırları ve iyi kodların ulaştığı Gilbert ve Varshamov sınırını ispatlar.

Kesim II, Bölüm 5-9, cebirden kodlar kurar. Bölüm 5 sonlu cisimlerin aritmetiğini ve onun Go paketini hazırlar. Bölüm 6 devirli kodların idealler olduğunu gösterir. Bölüm 7, Reed-Solomon ve BCH kodlarını polinomların değerlerinden ve sıfırlarından kurar. Bölüm 8, Reed-Solomon kodlarını uzaklığın yarısına kadar dört algoritmayla çözer ve Berlekamp ile Welch'in algoritmasıyla başlar. Bölüm 9, Reed-Muller kodları için çok değişkenli polinomlar kullanır ve bu kodları oylamayla çözer.

Kesim III, Bölüm 10 ve 11, kodları kombinatoriğe bağlar. Bölüm 10, bir dual kodun ağırlıklarını kodun ağırlıklarından veren MacWilliams özdeşliğini ispatlar. Bölüm 11, Assmus ve Mattson teoremini ispatlar ve Golay kodunda $S(5, 8, 24)$ Steiner sistemini bulur.

Kesim IV, Bölüm 12 ve 13, hızlı çözer ve uzaklığın yarısının ötesine geçer. Bölüm 12, genişletici çizgelerden kodlar kurar ve onları doğrusal zamanda çözer. Bölüm 13, tek yanıtın yerine kısa bir yanıt listesine izin verir ve Sudan'ın ve Guruswami ile Sudan'ın algoritmalarını ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri bir hedefe ya da sonraki bir kitaba götürür. @fig:d5-chapter-graph resminin programı, her yolun, bölümlerinin kullandığı bütün bölümleri içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-4.
- Dönüm noktasına giden yol: Bölüm 1, 2, 4-8 ve 13.
- Tasarımlara ve kombinatoriğe giden yol (D19): Bölüm 1-6, 10 ve 11.
- Algoritmalara giden yol (D16 ve P19): Bölüm 1, 2, 4-8, 12 ve 13.
- Bir dönemlik ders: Bölüm 1-8.
