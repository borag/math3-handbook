---
title: "Bu kitap nasıl kullanılır"
source: content/A8-representations-of-finite-groups/00-front/01-a8-how-to-use.md
source_hash: "4762f106"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 1 000 000 olan her grup çözülebilir midir? A3'teki Sylow teoremleri bu soruyu hemen sonuca bağlamaz. Burnside soruyu 1904'te yanıtladı ve ispatında grubun karakterlerini kullandı: bunlar, grubun vektör uzaylarına etki ederken kullandığı matrislerin izleridir. Burnside, $p$ ve $q$ asal olmak üzere mertebesi $p^a q^b$ olan her grubun çözülebilir olduğunu ispatladı; $1\,000\,000 = 2^6 \cdot 5^6$ olur. Karakter kullanmayan ilk ispatlar 1970'lerde geldi ve bu ispatlar çok daha fazla grup teorisi ister. Bu kitap aynı fikrin küçük bir durumuyla başlar. Eşkenar bir üçgenin altı simetrisi düzleme $2 \times 2$ matrislerle etki eder ve bu matrislerin izleri $2$, $-1$, $-1$, $0$, $0$ ve $0$'dır. Bu altı sayı, hangi simetrilerin eşlenik olduğunu şimdiden söyler ve Bölüm 3 bu sayıların etkiyi bir taban değişikliği farkıyla belirlediğini gösterir. @fig:a8-chapter-graph içindeki resim, kitabın on bir bölümünü ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a8-chapter-graph {fig=a8-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, beş kesim hâlinde ve kısa başlıklarla. Aynı kesimin kutuları aynı renktedir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, oklardan oluşan bir yolla kendisine ulaşılan her bölümü de kullanır. Kesikli ok, Bölüm 8'in Bölüm 6'dan yalnızca Kısım 6.1-6.4'ü kullandığını söyler. Kısım 7.1-7.5 yalnızca Bölüm 1-4'ü kullanır, Bölüm 7'nin geri kalanı ise Bölüm 5'i de kullanır.
:::

## Neden okumalı

Bir grup, vektör uzaylarına etki etme yollarıyla tanınır. Böyle bir etki grubun bir temsilidir; etkinin her matrisinin izi de grup üzerinde bir fonksiyon verir, bu fonksiyon temsilin karakteridir. Karakterler gruplar hakkındaki soruları doğrusal cebire ve birim köklerinin aritmetiğine dönüştürür. Her indirgenemez temsilin derecesinin grubun mertebesini böldüğünü gösterirler. Mertebesi $p^a q^b$ olan bir grubun çözülebilir olduğunu gösterirler. Bir grubun normal alt gruplarını tek bir sayı tablosundan bulurlar. Simetrik grupların temsilleri kombinatoriğin bir parçasıdır: Young tablolarından kurulurlar ve boyutları kanca uzunluğu formülüyle sayılır. Temsiller aynı zamanda fizikteki, kimyadaki ve kodlama teorisindeki simetrilerin ve sonlu grupların Fourier analizinin dilidir. Kitap, cismin karakteristiği grubun mertebesini böldüğünde nelerin değiştiğiyle biter.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- küçük bir grubun bir temsilini matrislerle yazmak, iki temsili birbirinden ayırt etmek ve temsiller ile grup cebiri üzerindeki modüller arasında geçiş yapmak;
- Maschke teoremini ortalama alarak ispatlamak, bir temsili üniter yapmak ve bir temsili izotipik parçalara ayırmak;
- karakterleri hesaplamak, indirgenemezliğe iç çarpımla karar vermek ve indirgenemez parçaların katlılıklarını bulmak;
- devirli, dihedral ve kuaterniyon gruplarının ve $A_4$, $S_4$, $A_5$ ve $S_5$ gruplarının karakter tablolarını kurmak, normal alt grupları ve merkezi bir tablodan okumak;
- bir karakteri indüklemek, Frobenius karşılıklılığını ve Mackey formülünü kullanmak ve normal alt grubu değişmeli olan bir yarı direkt çarpımın karakterlerini küçük gruplar yöntemiyle kurmak;
- indirgenemez karakterlerin derecelerinin $|G|$'yi böldüğünü ispatlamak ve Burnside'ın $p^a q^b$ teoremini ispatlamak;
- $S_n$'nin indirgenemez temsillerini Young tablolarından, Specht modülleri olarak kurmak, boyutlarını kanca uzunluğu formülüyle saymak ve karakterlerini Murnaghan-Nakayama kuralıyla hesaplamak;
- bir temsilin gerçek mi, karmaşık mı, yoksa kuaterniyonik mi olduğuna Frobenius-Schur göstergesiyle karar vermek;
- cismin karakteristiği $|G|$'yi böldüğünde nelerin değiştiğini söylemek ve $S_3$ ile $S_4$'ün Brauer karakterlerini ve ayrışım matrislerini hesaplamak.

## Bu kitap kimler için

Kitap, A6 Modüller'i bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Arkadaşlarınızla ya da bir sınıfla çalışabilir, tabloları birlikte elle hesaplayıp programlarla karşılaştırabilirsiniz. A15 Sonlu Grup Teorisi, D6 Cebirsel Kombinatorik, F14 Monoidal Kategoriler ve X15 Köşe Cebirleri ve Moonshine bu kitaptan başlar.

A6'dan Bölüm 1-3, 5, 6 ve 9-13 gerekir. A6, Bölüm 1 $k[G]$ grup cebirini tanımladı ve bir $k[G]$-modülünün, üzerinde $G$'nin doğrusal dönüşümlerle etki ettiği bir vektör uzayı olduğunu gösterdi. Bu kitabın Bölüm 1'i oradan başlar. A6, Bölüm 6 indüklenmiş modülü ve dual modülü kurdu ve modüller için Frobenius karşılıklılığını ispatladı. Bu kitabın Bölüm 1'i dual modülü, Bölüm 5'i ise indüklenmiş modülü kullanır. A6'nın bazı okuma yolları Bölüm 6 ve 13'ünü dışarıda bırakır. Bunları atladıysanız Bölüm 6'yı bu kitabın Bölüm 5'inden önce, Bölüm 13'ü de Bölüm 10'dan önce okuyun. A6, Bölüm 9-12 Krull-Schmidt teoremini, Schur lemmasını, yarı basit modüllerin yapısını ve $\mathbb{C}[G]$'yi matris halkalarının çarpımı olarak veren Artin-Wedderburn teoremini ispatladı ve Jacobson radikalini kurdu. Bu kitabın Bölüm 10 ve 11'i, A6, Bölüm 13'teki merkezî basit cebirleri kullanır.

A3'ten, A3, Bölüm 4'teki grup etkileri, yörüngeler, sabitleyenler, eşlenik sınıfları ve sınıf denklemi ile A3, Bölüm 5'teki Sylow teoremleri gerekir. A3, Bölüm 6'daki permütasyonların devir tipleri ve $A_5$'in basitliği, A3, Bölüm 7'deki yarı direkt çarpımlar ve A3, Bölüm 10'daki çözülebilir gruplar da gerekir. A3, Bölüm 10 Burnside'ın $p^a q^b$ teoremini ifade etti, bu kitabın Bölüm 7'si onu ispatlar. A2'den dual uzaylar, Hermitsel iç çarpımlar ve üniter operatörler, değişmeli normal operatörler için spektral teorem, çift doğrusal formlar, matrislerin Kronecker çarpımıyla birlikte tensör çarpımları, dış ve simetrik kuvvetler gerekir. Bunlar A2, Bölüm 3 ve 8-12'dedir. A4'ten $k[x]/(f)$ halkaları (A4, Bölüm 2), karakteristiği $p$ olan bir halkanın Frobenius dönüşümü (A4, Bölüm 3), Gauss lemması (A4, Bölüm 5) ve siklotomik polinomlar (A4, Bölüm 6) gerekir. $\mathbb{Z}$ üzerindeki sonlu üreteçli modüller (A4, Bölüm 9) ve sonlu bir cisim üzerinde $\mathrm{GL}_2$'nin eşlenik sınıfları (A4, Bölüm 10) da gerekir.

Bu kitabın dayandığı kitaplar arasında A1, F1, N1 ve okul ciltleri de vardır. A5 Galois Teorisi bunların arasında değildir. Birçok okur onu tanır; Bölüm 3, 6 ve 7'nin son kısımları onun karakterlerine, sonlu cisimlerine ve siklotomik cisimlerine bağlantılardır. Bölüm 9'un son kısmı, D1 ve D2'deki bölüntülere ve tablolara bir bağlantıdır. Bu bağlantı kısımlarını atlayabilirsiniz. Önce @sec:a8-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten A1, A2, A3, A4 ya da A6 kısmının adını verir; bu yüzden yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve @sec:a8-groups kısmındaki gruplardan biri hakkında bir açılış sorusu; örneğin bir üçgenin altı simetrisinin hangi yollarla matrislerle etki ettiği. Bölüm, bütün gruplar için bir teorem ifade etmeden önce soruyu o grup üzerinde elle yanıtlar.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımlar, tam ispatlı teoremler ve çözülmüş örnekler verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar ve ispat bu planı izler.
5. Programlar. Her bölümün Go dilinde bir paketi vardır; paket kitabın kaynağındaki `examples/A8` klasöründedir ve onu kontrol eden testlerle birliktedir. Her bölümde, her biri bir programla çizilmiş 9 ila 11 resim de vardır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevaplar bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende on sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden alınmıştır. Bir alıştırma bölümün programıyla hesap yapmanızı, bir başkası Lean'de bir ispat yazmanızı ister. Her alıştırmanın bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları bu kitabın alabileceğinden fazlasını ister. Bölüm 9'daki Murnaghan-Nakayama kuralı ve Bölüm 11'deki, indirgenemez Brauer karakterlerinin bir taban olduğunu söyleyen teorem bunların arasındadır. Metin bunların her birini işaretler, ispatının nerede bulunacağını söyler ve teoremi kitabın tabloları üzerinde kontrol eder.

Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Serinin kütüphanesinde bu kitabın her bölümü için bir modül vardır. Lean kütüphanesi Mathlib'de temsiller ve karakterleri, ortogonallik bağıntıları, Maschke teoremi, Frobenius karşılıklılığıyla birlikte indüksiyon, permütasyonların devir tipleri, çift yan kümeler, Young diyagramları ve karakter değerlerinin cebirsel tam sayı olması vardır. Burnside'ın $p^a q^b$ teoremi, Mackey formülü, Clifford teoremi, Specht modülleri, kanca uzunluğu formülü, Frobenius-Schur göstergesi ve Brauer karakterleri yoktur; bu yüzden bu sonuçların henüz Lean ispatı yoktur.

## Nasıl okunur

Bu kitabın asıl içeriği ispatlardır. Her ispatı elinizde kalemle okuyun. Bütün karakter tabloları hakkındaki bir teoremin ispatını okumadan önce küçük bir grubun tablosunu elle hesaplayın ve teoremi onun üzerinde kontrol edin. İspatı okuduktan sonra kitabı kapatın ve onu kendi sözlerinizle yeniden yazın.

Kitap dört kurala uyar.

- Kitap boyunca aynı gruplar geri gelir ve @sec:a8-groups bunları listeler. Her bölüm bir teoremle karşılaşmadan önce bu gruplarla karşılaşır.
- Her soyut adımdan önce bir resim ya da hesaplanmış bir tablo gelir. Her tanım önce bu gruplardan biri üzerinde görülür ve her teoremin ardından bir tablo üzerinde kontrol yapılır.
- Metnin verdiği her tabloyu bir Go programı yeniden hesaplar. Program ortogonallik bağıntılarını kontrol eder ve sayıları yazdırır; böylece siz de onları yeniden hesaplayabilirsiniz.
- Her bölümde, her biri `figs/A8` klasöründeki bir programla çizilmiş 9 ila 11 resim vardır. Resimler, şekillere etki eden grupları, renkli ızgaralar olarak tabloları, karmaşık düzlemin noktaları olarak karakterleri ve kancalarıyla birlikte Young diyagramlarını gösterir.

Kitabın bazı sayılarını şimdi kontrol edebilirsiniz. $S_5$'in indirgenemez karakterlerinin dereceleri 1, 1, 4, 4, 5, 5 ve 6'dır ve karelerinin toplamı 120'dir. $A_5$'inkilerin dereceleri 1, 3, 3, 4 ve 5'tir ve derecesi 3 olan iki karakter 5-devirlerde $(1 + \sqrt{5})/2$ ve $(1 - \sqrt{5})/2$ değerlerini alır. $\mathrm{GL}_2(\mathbb{F}_3)$'ün 8 eşlenik sınıfı vardır; dereceleri 1, 1, 2, 2, 2, 3, 3 ve 4'tür ve bunların karelerinin toplamı 48'dir. $(4, 3, 2, 1)$ şeklinin 768 standart Young tablosu vardır. $S_4$'ün mertebesi 2 olan 9 elemanı vardır ve bunlar birim elemanla birlikte 10 eleman eder. $S_4$'ün indirgenemez karakterlerinin dereceleri 1, 3, 2, 3 ve 1'dir ve toplamları da 10'dur. Nedenini Bölüm 10 açıklar.

Bir bölümün programını, küçük bir durumu elle yaptıktan sonra çalıştırın. Sonra kendi tablonuzu programın tablosuyla karşılaştırın. İkisi farklıysa Bölüm 3'teki ortogonallik bağıntıları hangi elemanın yanlış olduğunu çoğu kez gösterir.

## Gösterim

$G$ sonlu bir grup, $k$ bir cisim ve $V$, $k$ üzerinde sonlu boyutlu bir vektör uzayıdır. Temsil, bir $\rho : G \to \mathrm{GL}(V)$ homomorfizmasıdır ve derecesi $\dim V$'dir. $V$'nin karakteri $\chi_V$'dir; burada $\chi_V(g) = \operatorname{tr} \rho(g)$ olur. $\operatorname{Irr}(G)$, $\mathbb{C}$ üzerindeki indirgenemez karakterlerin kümesidir ve $\chi_1$ aşikâr karakterdir. İki sınıf fonksiyonunun iç çarpımı şudur:
$$\langle \varphi, \psi \rangle = \frac{1}{|G|} \sum_{g \in G} \varphi(g) \overline{\psi(g)}.$$
$C_G(g)$, $g$'nin merkezleyenidir ve $g^G$ onun eşlenik sınıfıdır. $G$'nin bir $H$ alt grubu için $\operatorname{Res}^G_H$ kısıtlama, $\operatorname{Ind}^G_H$ ise indüksiyondur. Tablolarda bunlar $\chi \downarrow H$ ve $\psi \uparrow G$ diye yazılır.

$n$'nin bir $\lambda$ bölüntüsü $\lambda \vdash n$ diye yazılır. Young diyagramı $[\lambda]$, eşlenik bölüntüsü $\lambda'$ ve kanca uzunlukları $h(i, j)$'dir. $f^\lambda$, şekli $\lambda$ olan standart Young tablolarının sayısıdır. $M^\lambda$ Young permütasyon modülüdür, $S^\lambda$ Specht modülüdür ve $\chi^\lambda$ onun karakteridir. $z_\lambda$, devir tipi $\lambda$ olan bir permütasyonun merkezleyeninin mertebesidir. $\nu(\chi)$, $\chi$'nin Frobenius-Schur göstergesidir. Bölüm 11'de $p$ bir asal, $\mathbb{F}_p$ $p$ elemanlı cisim, $\varphi$ bir Brauer karakteri, $D$ ayrışım matrisi ve $C$ Cartan matrisidir.

$\chi$ harfi bu kitapta bir karakterdir, Euler karakteristiği değildir; $\nu$ da göstergedir, bir ölçü değildir. “A6, Teorem 11.10” gibi bir gönderme, A6'nın bir sonucunu gösterir. Bu örnekte sonuç Artin-Wedderburn teoremidir.

## Beş kesim

Kesim I, Bölüm 1 ve 2, temeldir. Bölüm 1 temsilleri tanımlar, kitap boyunca geri gelen örnekleri verir ve $G$'nin $k$ üzerindeki bir temsilinin, $k[G]$ grup cebiri üzerinde bir modülle aynı şey olduğunu gösterir. Direkt toplamları, dualleri, tensör çarpımlarını ve değişmez vektörlerin uzayını kurar, en küçük grupların temsillerini elle bulur. Bölüm 2, Maschke teoremini ortalama alarak ispatlar: $k$'nin karakteristiği $|G|$'yi bölmüyorsa her temsil indirgenemez temsillerin direkt toplamıdır. Her karmaşık temsili üniter yapar ve düzenli temsilin her indirgenemez temsili derecesi kadar kez içerdiğini gösterir.

Kesim II, Bölüm 3 ve 4, karakterler hakkındadır. Bölüm 3, indirgenemez karakterlerin ortonormal olduğunu ve sınıf fonksiyonlarının bir tabanını oluşturduğunu ispatlar ve temsilleri indirgenemez parçalara ayırmak için iç çarpımı kullanır. Bölüm 4, $S_4$'ün, $A_5$'in ve başka küçük grupların karakter tablolarını kurar, sütun ortogonallik bağıntılarını ispatlar ve normal alt grupları, merkezi ve sınıf cebiri sabitlerini bir tablodan okur.

Kesim III, Bölüm 5-7, indüksiyon ve aritmetiktir. Bölüm 5 temsilleri alt gruplardan indükler, Frobenius karşılıklılığını ve Artin indüksiyon teoremini ispatlar ve Brauer indüksiyon teoremini ifade eder. Bölüm 6, Mackey formülünü ve Clifford teoremini ispatlar, yarı direkt çarpımların karakterlerini kurar ve sonlu bir cisim üzerinde $\mathrm{GL}_2$'nin indirgenemez karakterlerinin derecelerini bulur. Bölüm 7, derecelerin grubun mertebesini böldüğünü, kitabın dönüm noktası olan Burnside'ın $p^a q^b$ teoremini ve Frobenius'un bir Frobenius grubunun çekirdeği hakkındaki teoremini ispatlar.

Kesim IV, Bölüm 8 ve 9, simetrik gruplar hakkındadır. Bölüm 8, $S_n$'nin indirgenemez karakterlerini, Young alt gruplarının permütasyon karakterleri ve baskınlık sıralaması yardımıyla bölüntülerle adlandırır. Bölüm 9, Specht modüllerini Young tablolarından kurar, standart tabanı, dallanma kuralını ve kanca uzunluğu formülünü ispatlar ve Murnaghan-Nakayama kuralını ifade eder.

Kesim V, Bölüm 10 ve 11, karmaşık sayıların ötesine geçer. Bölüm 10, hangi temsillerin gerçek sayılar üzerinde yazılabildiğine Frobenius-Schur göstergesiyle karar verir ve bir gruptaki karekökleri sayar. Bölüm 11, modüler temsillere ilk bakıştır: $S_3$ ve $S_4$ için ayrıntılı olarak hesaplanan Brauer karakterleri, ayrışım ve Cartan matrisleri ve bloklar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür. @fig:a8-chapter-graph resminin programı, her yolun, kendi bölümlerinin kullandığı her bölümü içerdiğini kontrol eder.

- Her okur için çekirdek: Bölüm 1-4.
- Dönüm noktasına giden yol: çekirdek, sonra Kısım 7.1-7.5. Kısım 7.4 ve 7.5, Kısım 4.5'teki $A_5$ tablosunu kullanır.
- Simetrik gruplara giden yol: çekirdek, sonra Bölüm 5, Kısım 6.1-6.4 ve Bölüm 8 ve 9. Bölüm 8, Kısım 6.2'deki Mackey formülünü ve Kısım 6.4'teki Clifford teoremini kullanır.
- Gerçek temsillere giden yol: çekirdek, sonra Bölüm 10. Yalnızca Kısım 10.4'ün son örneği Kısım 8.6'yı ve Bölüm 9'u kullanır.
- Modüler temsillere giden yol: çekirdek, sonra Bölüm 11. Bölüm 11, Bölüm 4'teki $S_4$ tablosunu kullanır; Bölüm 9'daki Specht modüllerini ise yalnızca hesaplama alıştırması kullanır.
- A15 Sonlu Grup Teorisi'ne giden yol: çekirdek, sonra Bölüm 5, 6, 7 ve 11.
- D6 Cebirsel Kombinatorik'e giden yol: çekirdek, sonra Bölüm 5, Kısım 6.1-6.4 ve Bölüm 8 ve 9.
- Bir dönemlik bir ders: Bölüm 1-5, Kısım 6.1-6.4 ve Bölüm 7.
