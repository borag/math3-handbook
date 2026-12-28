---
title: Bu kitap nasıl kullanılır
source: content/D14-computational-complexity/00-front/01-d14-how-to-use.md
source_hash: "45e08a6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir haritada bir milyon ülke var ve biri size onun üç renkle yapılmış bir boyamasını gönderiyor. Ortak sınırı olan iki ülkenin hiçbir zaman aynı renkte olmadığını söylüyor. Emin olmak için her sınırdaki renkleri karşılaştırmanız gerekir. Yalnızca yüz sınıra bakarsanız yanlış olan tek sınırı kaçırabilirsiniz. Demek ki küçük bir hatası olan bir ispata, ancak hepsini okuyan bir okur güvenebilir gibi görünüyor.

Öyle değil. Gönderen, ispatı başka bir biçimde yazabilir. Bu biçim daha uzundur, ama çok daha uzun değildir, ve onda her yanlış iddianın hataları neredeyse her yerde görünür. Birkaç para atarsınız ve paralar size ispatın birkaç yerini söyler. Yalnızca bu yerleri okursunuz. Haritanın bir boyaması varsa, her zaman kabul ettiğiniz bir ispat vardır. Yoksa her ispatı en az $\frac12$ olasılıkla reddedersiniz. Yerlerin sayısı, bir milyon ülkeli bir harita için de bin ülkeli bir harita için de aynıdır.

Bu, PCP teoremidir. Teorem 1992'de NP içindeki bütün problemler için ispatlandı ve Dinur 2007'de yeni bir ispat verdi. Kitabın dönüm noktası odur. Teoremin ikinci bir yüzü vardır. Her tümcesinde üç literal olan bir formül alın ve olabildiğince çok tümceyi sağlayan bir atama isteyin. P, NP'ye eşit değilse öyle bir $c < 1$ sabiti vardır ki polinom zamanlı hiçbir algoritma her zaman en iyi atamanın $c$ katına ulaşamaz. Demek ki bazı problemler için iyi bir cevabı bulmak, en iyisini bulmak kadar zordur.

Hesaplama karmaşıklığı, bir makinenin sınırlı miktarda bir kaynakla ne yapabileceğini sorar. Kaynak zaman, bellek, para atışları, bir devrenin büyüklüğü ya da daha çok şey bilen birine sorulan sorular olabilir. Konunun en büyük soruları açıktır. 24 Aralık 2026'da hiç kimsenin elinde, P'nin NP'ye eşit olmadığının kontrol edilmiş bir ispatı yok. Ama kaynakların birbiriyle nasıl karşılaştırıldığı hakkında çok şey bilinir ve bu kitap bunu ispatlar. @fig:d14-chapter-graph yolu gösterir.

::: figure fig:d14-chapter-graph {fig=d14-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimin çerçeveleri içinde. Gölgeli Bölüm 5, 11 ve 12 dönüm noktasına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birincisini kullandığını söyler. Bir bölüm, bir ok yoluyla kendisine ulaşılan bölümleri de kullanabilir. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir. Sık sık önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin dönüm noktasının ispatı için Bölüm 1'in yalnızca tek bir kısmı ve Bölüm 6'nın tek bir kısmı gerekir.
:::

## Neden okumalı

Bir algoritma ne yapılabileceğini gösterir. Bu kitabın bir teoremi ise sık sık bütün bir makine sınıfının ne yapamayacağını ya da iki tür makinenin aynı şeyi yapabildiğini gösterir. Bu teoremlerin birçoğu şaşırtıcıdır. Tahmin eden bir makine, tahmin etmeyi bırakmak zorunda kaldığında çok daha fazla belleğe ihtiyaç duymaz. $t$ adımlı bir hesaplama yalnızca yaklaşık $\sqrt{t}$ hücre bellek gerektirir. Ünlü bir testten paralar kaldırılabiliyorsa, bir fonksiyon için büyük devreler gerekir.

Teoremler emekten de tasarruf sağlar. Bir problemin bir sınıf için tam olduğunu bilirseniz hangi algoritmaları aramamanız gerektiğini bilirsiniz. Bir ispat yönteminin P'yi NP'den ayıramadığını bilirseniz yeni bir fikrin gerekli olduğunu ve bu fikrin ne yapması gerektiğini bilirsiniz.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- daha çok zamanla ya da daha çok bellekle daha çok kümeye karar verildiğini ispatlamak ve aynı ispatın P'yi NP'den neden ayırmadığını söylemek;
- bir problemi L, NL, P, NP, PSPACE, EXP listesinde yerine koymak ve sınıfı için tam olduğunu ispatlamak;
- $s$ bellek kullanan nondeterministik bir makinenin yerine, $s^2$ mertebesinde bellek kullanan deterministik bir makine koymak ve NL'nin tümleme altında kapalı olduğunu ispatlamak;
- bir problemin polinom hiyerarşisinin hangi düzeyine ait olduğunu niceleyicilerinden bulmak;
- rastgele bir algoritmanın hatasını küçültmek ve paralarını kaldırmak için neyin gerekli olduğunu söylemek;
- açık bir genişletici çizge kurmak ve ikinci özdeğerinin küçük olduğunu ispatlamak;
- bir makineyi devrelere dönüştürmek ve SAT için küçük devrelerden hiyerarşinin çöküşünü elde etmek;
- permanentın #P-tam olduğunu ve tek bir sayımın polinom hiyerarşisinin her kümesine karar verdiğini ispatlamak;
- kuantum bilgisayarların BQP sınıfını tanımlamak ve $N$ eleman arasında bir kuantum aramasının en az bir sabit çarpı $\sqrt{N}$ soru gerektirdiğini ispatlamak;
- bir kâhinin bir ispat yöntemi hakkında ne gösterdiğini ve devreler için bilinen alt sınırların çoğunun neden doğal ispat olduğunu söylemek;
- toplam denetimi protokolünü elle çalıştırmak ve IP = PSPACE olduğunu ispatlamak;
- PCP teoremini ispatlamak ve ondan, P ≠ NP ise bazı problemlerin yaklaşım şeması olmadığını elde etmek.

## Bu kitap kimler için

Kitap, F5 Hesaplanabilirlik, D4 Olasılıksal Yöntem ve D12 Algoritmalar'ı bitirmiş, yüksek lisansın birinci yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de yazılmıştır. Sonraki altı cilt onu doğrudan kullanır. Bunlar kısıt sağlama üzerine A22, tensör rankı üzerine A28, kuantum hesaplama üzerine C38, sözde rastgelelik üzerine D16, devreler ve ispatlar üzerine D24 ve kesin üsler üzerine D26'dır.

Fiziğe, kodlama teorisine, Fourier analizine ya da F2'nin ötesinde mantığa ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- F5'ten: Turing makineleri üzerine Bölüm 2, evrensel makine ve indirgemeler üzerine Bölüm 6 ve 7 ve zaman üzerine Bölüm 14. Ayrıca Kısım 8.1 ve 8.2, niceleyiciler ve kâhinler üzerine Kısım 10.1-10.5 ve palindromlar üzerine Kısım 12.6.
- D12'den: P, NP ve ilk NP-tam problemler üzerine Bölüm 11 ve 12. Özet fonksiyonları üzerine Kısım 4.6, küme örtüsü üzerine Kısım 7.6 ve iki dinamik program üzerine Kısım 8.4 ve 8.6 bir ya da iki kez kullanılır.
- D4'ten: ortalamalar üzerine Kısım 1.2 ve parasız algoritmalar ile ikişer ikişer bağımsızlık üzerine Kısım 11.1, 11.2 ve 11.5.
- P1'den: Bölüm 1, 2, 4 ve 5 ve Kısım 10.3. En çok Markov eşitsizliği, Chebyshev eşitsizliği ve Hoeffding eşitsizliği kullanılır.
- A1'den: determinantlar üzerine Bölüm 7, bir çizgedeki yürüyüşler üzerine Kısım 3.8, iç çarpımlar üzerine Kısım 10.1 ve 10.2 ve simetrik matrisler üzerine Kısım 12.1, 12.2 ve 12.6.
- F2'den: doğruluk atamaları üzerine Kısım 1.4 ve normal biçimler ile sağlanabilirlik üzerine Kısım 2.1, 2.2 ve 2.7.
- D3'ten: bir çizgenin matrisleri üzerine Bölüm 10.
- P3'ten: ikişer ikişer bağımsızlık ve Kolmogorov'un sıfır-bir yasası üzerine Kısım 3.3 ve 3.5.
- F1'den: bir asal modülüne göre aritmetik üzerine Bölüm 9.

Bu kitabın ön koşullarının ön koşulları arasında D1, F3, G1, N1, N2, N3 ve N6 ile okul ciltleri de vardır. Önce @sec:d14-are-you-ready içindeki testi çözün. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmı belirtir, dolayısıyla yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün cevapladığı, aklınızda tutabileceğiniz bir örnek üzerinde bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Bunlarda tanımlar, tam ispatlı teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, kelimelerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, Savitch'in az bellekli araması, toplam denetimi protokolü ve bir kuantum bilgisayarın küçük bir simülatörüdür. Programlar kitabın kaynağındaki `examples/D14` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Turing makineleri, bir makinenin polinom zamanda hesapladığı fonksiyonların bir tanımı, permanent ve Schwartz ile Zippel'in lemması vardır. Onda P ya da NP sınıfını, bir hiyerarşi teoremini, Boole devrelerini ve PCP teoremini bulamadık. Demek ki bu kitabın teoremlerinin çoğu Mathlib'de hâlâ bir ispat bekliyor. Her bölümde Lean'de bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular ve cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, birçoğu özgün makalelerdendir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları kendi başına bir kitap gerektirir. Bunlardan ikisi, Raz'ın paralel tekrar teoremi ve Håstad'ın doğrusal denklemler üzerine teoremidir. Metin bunların her birini “ifade etmek” sözüyle işaretler ve kaynağını belirtir. Tam ispatlı hiçbir sonuç böyle bir teoreme dayanmaz. Birkaç sonuç ise dayanır, örneğin Kısım 12.6'daki küme örtüsünün zorluğu. Bunların her biri ifade edilen teoremi ilk sözlerinde belirtir.

Birçok sonuç, bugün kimsenin ispatlayamadığı, P ≠ NP gibi bir varsayım gerektirir. O zaman varsayım sonucun ilk sözlerindedir. Metin bir sorunun açık olduğunu söylediğinde bir tarih verir.

Bölüm 3 ve 4 dışında her bölümün son kısmı, bölümün başka bir ciltle nerede buluştuğunu gösterir. Bu kısmın başlığı ya da ilk satırları cildi belirtir. Bu kitabın sonraki hiçbir kısmı böyle bir kısmı kullanmaz.

## Nasıl okunur

Makineler hakkında bir ispatı bir sembol listesi gibi okumayın. Önce, çalışmanın bir anında her şeritte ne yazılı olduğunu ya da bellekte ne tutulduğunu sorun. Bunu bildiğinizde sınırı bulmak sık sık kolaydır. Sonra üç soru sorun.

1. İspat hangi kaynağı harcar, hangisinden tasarruf eder? Savitch teoreminin ispatı bellekten tasarruf eder ve çok zaman harcar.
2. İspat bir makinenin içine mi bakar, yoksa makineyi yalnızca çalıştırıp cevabını mı kullanır? Yalnızca makineleri çalıştıran bir ispat, bütün makinelere aynı kâhin verildiğinde de doğru kalır. Bölüm 9, böyle bir ispatın P = NP olup olmadığına neden karar veremeyeceğini gösterir.
3. Sonuç her girdi için mi, yoksa girdilerin çoğu için mi geçerlidir? Bu kitapta rastgele bir algoritmanın hata sınırı her girdi için geçerlidir. Olasılık paralar üzerindendir.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni tanımı onlar üzerinde deneyin.

- SAT, sağlanabilir formüllerin kümesi. NP için tamdır, sayımı #P için tamdır ve niceleyicili biçimi PSPACE için tamdır.
- Yol problemi: yönlü bir çizgede $s$'den $t$'ye bir yol var mıdır? NL için tamdır.
- Permanent, işaretsiz bir determinant. Kesin olarak hesaplanması zordur ve hiçbir eleman negatif değilse yaklaşık olarak hesaplanabilir.
- Bir genişletici: az ayrıtlı, kısa bir rastgele yürüyüşün neredeyse düzgün dağılımlı bir yere vardığı bir çizge. Bölüm 11'de bir aralığı büyütür, Bölüm 12'de paralardan tasarruf eder.
- Sonlu bir cisim üzerinde düşük dereceli bir polinom. Farklı iki tanesi az sayıda noktada uyuşur, dolayısıyla rastgele tek bir nokta onları birbirinden ayırt eder.

## Gösterim

Metin başka bir alfabe belirtmiyorsa girdi, $\{0, 1\}$ üzerinde bir $x$ kelimesidir ve $n$ onun uzunluğudur. Bölüm 11 ve 12'de $n$ harfi değişkenlerin ya da köşelerin sayısı da olur ve metin bunu söyler. Bir problem, kelimelerden oluşan bir kümedir. Bütün logaritmalar 2 tabanındadır. Doğal logaritma $\ln$'dir.

Bir sınıfın adı, $\mathrm{P}$, $\mathrm{NP}$ ve $\mathrm{PSPACE}$ gibi dik yazılır. $\mathrm{DTIME}(T)$ sınıfında, birkaç şeritli bir makinenin $O(T(n))$ zamanda karar verdiği kümeler vardır. F5'te $\mathrm{TIME}(T)$ sınıfı tek şeritli makineler içindir ve Kısım 1.2 ikisini karşılaştırır. $\mathrm{NTIME}(T)$, $\mathrm{SPACE}(S)$ ve $\mathrm{NSPACE}(S)$ sınıfları nondeterministik zaman ve bellek için olanlardır. Bellek için girdi şeridi yalnızca okunur ve sayılmaz. Metin başka bir şey söylemedikçe bir zaman sınırı en az $n + 1$, bir bellek sınırı en az $\log n$'dir.

Polinom zamanlı bir indirgeme, D12'deki gibi, $\le_p$ ile, logaritmik alanlı bir indirgeme $\le_{\ell}$ ile gösterilir. Polinom hiyerarşisinin $\Sigma_k^p$ ve $\Pi_k^p$ sınıflarının bir $p$ üst indisi vardır, F5'teki aritmetik hiyerarşinin sınıflarının ise yoktur. $\mathrm{P}^A$ sınıfı, $A$ kâhinine soru sorabilen makinelere aittir.

Kısım 5.6'dan başlayarak bir çizgenin ilmekleri ve paralel ayrıtları olabilir. D3'te bunlar yoktur. Bir matrisin permanentı $\operatorname{perm} M$'dir. Bir kuantum bilgisayarın durumu $\lvert \psi \rangle$'dir ve bu gösterim yalnızca Bölüm 8'dedir. Olasılıklar makinenin paraları üzerindendir ve beklenen değer, üstel zamanın $\mathrm{E}$ sınıfı değil, $\mathbb{E}$'dir. “D12, Kısım 12.2” gibi bir gönderme D12'nin bir kısmını gösterir.

## Dört kesim

Bölüm 1-4'ten oluşan Kesim I zaman ve bellek üzerinedir. Bölüm 1, daha çok zamanı olan bir makinenin daha çok kümeye karar verdiğini ispatlar ve ispatın iyi bir simülasyon gerektirdiği yeri tam olarak bulur. Bölüm 2, P ve NP'ye geri döner. P ≠ NP durumunda bunların arasında problemler olduğunu ve hiçbir seyrek kümenin NP-tam olmadığını ispatlar. Bölüm 3 bellek üzerinedir. Teoremleri, Savitch'in, Immerman ile Szelepcsényi'nin ve 2025'te $t$ zamanının yalnızca yaklaşık $\sqrt{t}$ bellek gerektirdiğini ispatlayan Williams'ın teoremleridir. Bölüm 4, P içindeki bir problemin önüne niceleyiciler koyar ve P ve NP sorusuna karşıt cevaplar veren iki kâhin gösterir.

Bölüm 5-8'den oluşan Kesim II makineye bir şey daha verir. Bölüm 5'te makinenin paraları vardır ve bölüm açık bir genişletici çizge ailesi kurar. Bölüm 6'da girdinin her uzunluğu için yeni bir devre vardır. Bölüm 7'de makine kaç sertifika olduğunu öğrenir ve bu sayı, polinom hiyerarşisinin her kümesine karar vermek için yeterlidir. Bölüm 8'de makine bir kuantum bilgisayardır.

Bölüm 9'dan oluşan Kesim III, P'nin NP'ye eşit olmadığını neden kimsenin ispatlamadığını sorar. Her biri ispatlı üç neden verir: birçok yöntem görelileşir, birçoğu doğaldır ve birçoğu cebirselleşir.

Bölüm 10-12'den oluşan Kesim IV ispatlar ve yaklaşım üzerinedir. Bölüm 10'da zayıf bir doğrulayıcı güçlü bir ispatlayıcıyla konuşur ve PSPACE içindeki her problem hakkında gerçeği öğrenir. Bölüm 11'de ispat, doğrulayıcının birkaç bitini okuduğu uzun bir kelimedir ve bölüm PCP teoremini ispatlar. Bölüm 12, bazı zor problemlere ne kadar iyi yaklaşılabildiğini ve bunun nerede bittiğini bulur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı bütün kısımları içerir ve @fig:d14-chapter-graph resminin programı bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışından bir sonucu da ifade eder ya da karşılaştırmak için birini anar. Orada ifade yeterlidir.

- Dönüm noktası: Kısım 1.2, 5.7, 5.8, 6.2, 11.2-11.9, 12.2 ve 12.3.
- Bellek: Kısım 1.2-1.5, 3.2-3.5, 3.8 ve 3.9.
- Konuşmayla ispatlar: Kısım 1.2-1.6, 2.2, 3.2, 3.6, 3.8, 5.2, 5.3, 7.2, 10.2, 10.6 ve 10.7.
- Sayma: Kısım 1.2-1.6, 2.2, 4.2, 4.4, 5.2, 5.3 ve 7.1-7.7.
- Kuantum bilgisayarlar, aynı zamanda C38 Kuantum Hesaplama'ya giden yol: Kısım 1.2-1.6, 2.2, 4.2, 4.4, 5.2, 5.3 ve 7.2 ile Bölüm 8.
- D24 Devre ve İspat Karmaşıklığı'na giden yol: Kısım 1.2-1.6, 2.2, 3.2, 3.3, 3.6, 4.2-4.4, 4.8, 5.2 ve 5.3. Sonra Bölüm 6'yı ve Kısım 9.4-9.8'i okuyun.
- D16 Sözderastgelelik'e giden yol: Kısım 1.2-1.6, 2.2, 3.2, 3.3, 5.2, 5.3, 5.6-5.9, 6.2 ve 6.3. Sonra Kısım 11.2-11.9 ve 12.2-12.4'ü okuyun.
- A22 Kısıt Sağlama'ya giden yol: Kısım 1.2, 5.7, 5.8, 6.2, 11.2-11.9, 12.2, 12.3, 12.5, 12.8 ve 12.9.
- Bir dönemlik bir ders: Kısım 1.2-1.6, 2.2, 2.4, 3.2-3.6, 3.8, 4.2-4.4, 4.8 ve 5.2-5.5. Sonra Kısım 6.2, 6.4, 6.5, 7.1-7.4, 10.2, 10.6 ve 10.7'yi okuyun.
