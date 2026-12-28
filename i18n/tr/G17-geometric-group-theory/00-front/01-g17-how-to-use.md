---
title: Bu kitap nasıl kullanılır
source: content/G17-geometric-group-theory/00-front/01-g17-how-to-use.md
source_hash: "52187d62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makinenin birkaç düğmesi vardır ve her düğme için onun yaptığını geri alan bir düğme bulunur. Makine sonsuz sayıda durumda olabilir. Düğmelerin ağı her durumdan bakıldığında, başka herhangi bir durumdan bakıldığındaki gibi görünür. Makineyi açamazsınız. Düğmelere basarsınız ve en çok $n$ basışla ulaşılabilen durumların sayısını, yani $b(n)$ sayısını bulursunuz.

İki örnek neler olabileceğini gösterir. Doğuya ve kuzeye atılan adımları sayan bir sayaç için $b(n) = 2n^2 + 2n + 1$ olur, çünkü adımların sırası önemli değildir. Şimdi iki düğmesi $a$ ve $b$ olan, bir de bunları geri alan iki düğmesi bulunan bir makine alın. İki basış dizisi, yalnızca geri almalar onları eşit kılıyorsa aynı durumu versin. Bu makine için $b(n) = 2 \cdot 3^n - 1$ olur.

Şimdi sayıyorsunuz ve her $n \ge 1$ için $b(n) \le 1000\,n^{20}$ buluyorsunuz. Başka hiçbir şey bilmiyorsunuz, makinenin hiçbir kuralını da bilmiyorsunuz. Makine hakkında ne söyleyebilirsiniz?

Neredeyse her şeyi söyleyebilirsiniz. Durumlar bir $G$ grubu oluşturur ve $G$'nin sonlu indeksli, nilpotent bir $N$ alt grubu vardır. Yani $N$, sonlu sayıda değişmeli gruptan kurulur ve bunların her biri, geriye kalanın merkezinde bulunur. Bu, polinom büyümeli gruplar üzerine Gromov teoremidir ve bu kitabın kilometre taşıdır. Durumların sayısı, yuvarların büyüklüğü hakkında kaba bir bilgidir. Teorem bu bilgiyi cebirin kesin bir önermesine dönüştürür. @fig:g17-chapter-graph, kitabın on bir bölümünü dört kesim hâlinde ve birbirlerine nasıl bağlı olduklarını gösterir.

::: figure fig:g17-chapter-graph {fig=g17-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla ve dört kesimi gösteren çerçeveler içinde. Boyalı olan Bölüm 1-3, kilometre taşının ispatını içerir. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan bölümleri de kullanır. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca oklardan oluşan başka bir yolun vermediği oklar çizilmiştir.
:::

## Neden okumalı

Bir grubun sonlu sayıda üretecini seçin. Bir elemanın uzunluğu, çarpımı o eleman olan üreteçlerin en küçük sayısıdır. Böylece grup, uzaklığı olan bir uzaya dönüşür. Üreteçlerin başka bir seçimi uzaklığı değiştirir, ama yalnızca sınırlı bir çarpan kadar. Değişmeden kalan, grubun çok uzaktan görünen şeklidir. Bu kitap, bu şeklin cebir hakkında ne söylediğini sorar.

Bu fikir her iki yönde de yararlıdır. Bir grup hiperbolik düzlem, bir ağaç ya da bir Hilbert uzayı gibi bir uzay üzerinde etki eder ve uzay size grup hakkında bilgi verir. Kompakt bir manifoldun temel grubu böyle bir gruptur ve evrensel örtünün büyük ölçekteki şeklini korur. Aynı fikirler kelimeler için hızlı algoritmalar, hiçbir küçük ayrıt kümesinin büyük bir parçayı koparamadığı seyrek çizgeler ve bir yuvarın iki yuvar oluşturan parçalara ayrılmasını verir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir Cayley çizgesi çizmek, uzunlukları ve yuvarları hesaplamak ve bağıntıları ilmek olarak okumak;
- basit durumlarda iki grubun çok uzaktan aynı şekle sahip olup olmadığına karar vermek;
- bir grubun büyümesini hesaplamak ve Gromov teoremini ispatlamak;
- bir grubun hiperbolik olduğunu ispatlamak, kelime problemini Dehn algoritmasıyla çözmek ve pinpon yöntemiyle serbest alt gruplar bulmak;
- bir grubun uçlarını saymak ve birden fazla ucu olan bir grubu parçalamak;
- bir grubun yapısını bir ağaç üzerindeki etkisinden bulmak;
- bir grubun amenabl olup olmadığına kümelerle, ölçülerle ya da bir operatörün normuyla karar vermek;
- (T) özelliğini sonlu bir çizgeden ispatlamak ve ondan genişleticiler kurmak;
- sabit noktalar, eksenler ve düz simitler bulmak için pozitif olmayan eğrilikli uzayları kullanmak;
- bir yüzey üzerindeki Dehn burgularıyla hesap yapmak;
- bir dik açılı Artin grubunu çizgesinden okumak.

## Bu kitap kimin için

Kitap, grupları, temel grubu ve Hilbert uzaylarını bilen, lisansüstü programının ilk yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. A25 Hiperbolik ve Küplenmiş Gruplar, G18 Düşük Boyutlu Topoloji, G30 Kafesler ve Rijitlik ve G33 Difeomorfizma Grupları bu kitaptan başlar.

Yüzeylerin ötesinde manifoldlara, Lie gruplarına ya da olasılığa ihtiyacınız yoktur. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- A3 Gruplar: Bölüm 2-4, 7, 8, 10 ve 11. Bölüm 11'deki serbest gruplar ve sunumlar her bölümde, Bölüm 10'daki nilpotent gruplar ise kilometre taşı için kullanılır.
- G5 Cebirsel Topoloji: temel grup, örtü uzayları, serbest çarpımlar ve kompakt yüzeylerin listesi için Bölüm 1-5. Bölüm 6 ve 11 homolojiyi ve kesişim formunu verir. Bunları bu kitapta yalnızca Bölüm 10 çok kullanır.
- G3 Eğriler ve Yüzeyler: hiperbolik düzlem üzerine Kısım 12.3, üçgenlerin ve çokgenlerin alanı üzerine Kısım 9.4 ve 10.3.
- N7 Fonksiyonel Analiz: Hilbert uzayları üzerine Bölüm 2 ve spektrum üzerine Bölüm 8. Normlar, dual uzaylar ve dışbükey kümelerin ayrılması üzerine Kısım 3.2, 3.4 ve 4.6'ya da ihtiyacınız vardır. Kısım 11.3, 11.5 ve 11.6 operatör cebirlerini ve bir operatörün fonksiyonlarını verir. Bunları bu kitapta Bölüm 3, 7 ve 8 kullanır, öteki bölümlerin N7'ye ihtiyacı azdır.
- N6 Ölçü: paradoksal kümeler üzerine Kısım 1.6 ve fonksiyonellerden elde edilen ölçüler üzerine Kısım 12.4 ve 12.5.
- F3 Kümeler Teorisi: Bölüm 2'nin bir kısmı için, Kısım 9.2'deki ultrafiltreler.

Bu kitabın kapanışı A1, A2, A4, F1, G1, N1, N2 ve N3 ciltlerini ve okul ciltlerini de içerir. Önce @sec:g17-are-you-ready kısmındaki testi çözün. Test yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. Böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir şekil ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptan ve önceki kitaplardan bölümler.
4. Kısımlar. Bir fikir önce $\mathbb{Z}^2$ ızgarasında, $F_2$ serbest grubunda ve tam sayı Heisenberg grubunda görülür. Sonra tanımlar, ispatlarıyla birlikte teoremler ve başka örnekler gelir. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla birlikte algoritmalar verir. Bunlardan biri Dehn algoritmasıdır. Başkaları bir grubun kürelerini sayar, birleştirilmiş serbest çarpımdaki bir kelimeyi indirger ya da sonlu bir çizgenin spektrumundaki aralığı bulur. Programlar, kitabın kaynağındaki `examples/G17` klasöründedir. Yanlarında, sayılarını kesin değerlerle karşılaştıran testler vardır.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de kelime metriği, serbest gruplar, birleştirilmiş serbest çarpımlar, HNN genişlemeleri, bir çizgenin uçları ve Følner dizileri vardır. Kuazi izometri, hiperbolik grup ve (T) özelliği yoktur, bu yüzden bu kitabın teoremlerinin çoğu hâlâ biçimsel bir ispat beklemektedir. Her bölümde Lean ile yapılan bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Kilometre taşının tam bir ispatı verilir. Başka bazı teoremler ispatsız ifade edilir, çünkü ispatları başlı başına bir kitap gerektirir. Bölüm 10'daki, yüzeyler üzerine Nielsen ve Thurston teoremi ile Bölüm 11'deki Agol teoremi bunlara örnektir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Daha sonraki bir sonuç ispatsız ifade edilen bir teoreme dayandığında metin bunu da söyler.

## Nasıl okumalı

Elinizde kalemle okuyun ve çizin. Bu kitabın fikirlerinin çoğu, uzunlukları olan bir çizgenin resimleridir ve bir ispat çoğu zaman böyle bir resimdeki bir yoldur.

Bir grubun her özelliği için üç soru sorun.

Birincisi, özellik üreteçlere bağlı mı? Bir elemanın uzunluğu bağlıdır. Büyümenin derecesi bağlı değildir.

İkincisi, onu çok uzaktan görebilir misiniz? Kuazi izometrik olan iki grup çok uzaktan aynı görünür. Her bölüm, özelliklerinden hangilerinin böyle iki grupta ortak olduğunu söyler.

Üçüncüsü, sonlu indeksli bir alt grup hakkında ne söyler? Böyle bir alt grubun şekli bütün grubunkiyle aynıdır. Bu yüzden bu kitabın birçok teoremi iyi bir grup değil, sonlu indeksli iyi bir alt grup bulur.

Birkaç grup birçok bölümde yeniden karşınıza çıkar. Her yeni teoremi onlar üzerinde deneyin.

- Düz olan $\mathbb{Z}^2$ ızgarası.
- Cayley çizgesi bir ağaç olan $F_2$ serbest grubu.
- Tam sayı Heisenberg grubu $H(\mathbb{Z})$, yani köşegeninde birler, köşegenin altında sıfırlar bulunan 3 boyutlu tam sayı matrislerinin grubu. Yalnızca üç koordinatı olmasına karşın yuvarları $n^4$ gibi büyür.
- Lambacı grubu $L_2 = \mathbb{Z}/2 \wr \mathbb{Z}$. Bir sokak boyunca yürüyen ve lambaları açıp kapatan bir adam düşünün.
- $BS(1, 2) = \langle a, t \mid tat^{-1} = a^2 \rangle$ grubu. Bu grupta $a^{2^n}$ elemanının uzunluğu yaklaşık $2n$'dir.
- Cinsi 2 olan kapalı yönlendirilmiş yüzeyin temel grubu. Bu grup çok uzaktan hiperbolik düzlem gibi görünür.

## Gösterim

$G$ bir grup, $S$ ise sonlu bir üreteç kümesidir. $|g|$, $g$'nin kelime uzunluğudur ve $d(g, h) = |g^{-1}h|$ kelime metriğidir. $\mathrm{Cay}(G, S)$ Cayley çizgesidir ve bu çizgede $S$ içindeki her $s$ için $x$'ten $xs$'ye bir ayrıt vardır. $B(n)$, 1 merkezli $n$ yarıçaplı yuvardır ve $b(n)$ onun eleman sayısıdır. $F_n$, rankı $n$ olan serbest gruptur ve $a$ ile $b$, $F_2$'nin üreteçleridir.

Kitabın tamamında üç uzlaşım geçerlidir. Gruplar soldan etki eder. Cayley çizgesinde $g$'den başlayan ve $w$ kelimesini okuyan bir yol $gw$'de biter. Komütatör, A3'teki gibi $[x, y] = xyx^{-1}y^{-1}$'dir. Kitaplar bu üç konunun hepsinde birbirinden ayrılır.

Bir kuazi izometrinin iki sabiti vardır: $L \ge 1$ ve $C \ge 0$. $\delta$, bir hiperbolik uzayın sabitidir ve $\partial X$ onun sınırıdır. Köşelerden oluşan bir $A$ kümesi için $\partial A$, $A$'dan çıkan ayrıtların kümesidir. $A *_C B$ bir birleştirilmiş serbest çarpımdır. Yine $A$ ile yazılan ortalama alma operatörü, $G$ üzerindeki bir $f$ fonksiyonunu, $x$'teki değeri $S$ içindeki $s$'ler için $f(xs)$ sayılarının ortalaması olan fonksiyona gönderir. $S_g$, cinsi $g$ olan kapalı yönlendirilmiş yüzeydir ve $T_a$, bir $a$ eğrisi etrafındaki Dehn burgusudur. “G5, Kısım 4.6” gibi bir gönderme G5'in bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1-3, bir grubu bir uzaya dönüştürür. Bölüm 1 kelime metriğini tanımlar ve bağıntıları ilmek olarak inceler. Bölüm 2 iki uzayın ne zaman çok uzaktan aynı şekle sahip olduğunu söyler ve bir grubun, üzerinde etki ettiği her iyi uzayın şekline sahip olduğunu ispatlar. Bölüm 3 yuvarların elemanlarını sayar ve kilometre taşını ispatlar.

Kesim II, yani Bölüm 4-6, ağaçlara benzeyen gruplar hakkındadır. Bölüm 4'te bir grubun üçgenleri, hiperbolik düzlemdeki gibi incedir. Bölüm 5 sonsuza gitmenin yollarını sayar ve çok uçlu bir grubun üzerinde etki ettiği bir ağaç bulur. Bölüm 6 bir grubun yapısını bir ağaç üzerindeki etkisinden okur.

Kesim III, yani Bölüm 7 ve 8, gruplar üzerinde analizi kullanır. Bölüm 7 amenabl grupları inceler. Bu gruplarda bazı sonlu kümelerin sınırı, büyüklüklerine göre küçüktür. Bölüm 8, öbür uçta duran (T) özelliğini inceler: bu özelliği taşıyan sonsuz bir grup hiçbir zaman amenabl değildir. Böyle bir grubun sonlu bölüm grupları genişleticilerdir.

Kesim IV, yani Bölüm 9-11, pozitif olmayan eğrilik ve yüzeyler hakkındadır. Bölüm 9 pozitif olmayan eğriliği hiç türev kullanmadan, üçgenlerle tanımlar. Bölüm 10 bir yüzeyin kendisine dönüşümlerini izotopi farkıyla inceler. Bölüm 11 küpleri birbirine yapıştırır ve alt grupları sonlu bir çizgeden okunabilen gruplar bulur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, tanımlarının ve ispatlarının kullandığı kısımları içerir ve @fig:g17-chapter-graph için yazılan program bunu kısım kısım denetler. Birkaç örnek ve açıklama başka kısımlara gönderme yapar, bunları atlayabilirsiniz.

- Kilometre taşı: Kısım 1.1-1.4, 1.6, 1.7, 2.1, 2.2 ve 3.1-3.8.
- A25 Hiperbolik ve Küplenmiş Gruplar cildine giden yol: Bölüm 1, 2, 4, 5, 6, 9 ve 11.
- G18 Düşük Boyutlu Topoloji cildine giden yol: Bölüm 1, 2, 4, 5, 6 ve 10.
- G30 Kafesler ve Rijitlik cildine giden yol: Bölüm 1-3, Kısım 5.1-5.7 ve 6.1-6.8, sonra Bölüm 7-9.
- G33 Difeomorfizma Grupları cildine giden yol: Bölüm 1 ve 2, Kısım 4.1-4.6 ve 6.1-6.6, sonra Bölüm 10.
- Ağaçlar üzerinde gruplar: Bölüm 1, 2, 5 ve 6.
- Gruplar üzerinde analiz: Kısım 1.1-1.4, 1.6-1.8, 2.1, 2.2, 3.1-3.5 ve 3.9, ayrıca Bölüm 7. Sonra Kısım 6.1-6.6 ve 6.8, ayrıca Bölüm 8.
- Bir yarıyıllık ders: Bölüm 1, ayrıca Kısım 2.1-2.6, 3.1-3.4 ve 3.9. Sonra Kısım 4.1-4.6, 5.1-5.4, 6.1-6.6 ve 7.1-7.5.
