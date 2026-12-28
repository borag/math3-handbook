---
title: "Bu kitap nasıl kullanılır"
source: content/G13-schemes/00-front/01-g13-how-to-use.md
source_hash: "0586c7ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 1$ denkleminin katsayıları tam sayıdır, dolayısıyla çözümlerini her değişmeli halkada arayabilirsiniz. $\mathbb{R}$ üzerinde bir çember oluştururlar. $\mathbb{F}_5$ cismi üzerinde 4, $\mathbb{F}_7$ üzerinde 8 ve 8 modülünde 16 çözüm vardır. $\mathbb{F}_2$ üzerinde başka bir şey olur: $x^2 + y^2 - 1$ polinomu $(x + y + 1)^2$ karesidir. Demek ki çözümler bir doğru oluşturur ve denklem bu doğrunun her noktasını iki kez sayar.

G7 Cebirsel Varyeteler her seferinde tek bir cebirsel kapalı cisim üzerinde çalışır ve yalnızca sıfırların kümesini tutar. Bu yüzden bu çözümleri birçok ayrı nesne olarak ele alır ve doğrunun iki kez sayıldığını göremez. Bir şema bunların hepsini tek bir nesnede tutar. $x^2 + y^2 = 1$ denkleminin şeması $\mathbb{Z}$'nin spektrumunun, yani noktaları asal sayılar ve $\mathbb{Q}$ cismi için bir nokta daha olan uzayın üzerinde durur. Şemanın 5 asalı üzerindeki kısmı $\mathbb{F}_5$ üzerindeki eğridir, 2 asalı üzerindeki kısmı ise çift katlı doğrudur.

$(3/5, 4/5)$ noktası çemberin üzerindedir ve 5 dışındaki her asal modülünde bir değeri vardır. 5'te düzlemden çıkar. Şimdi sonsuzdaki noktaları ekleyin ve $x^2 + y^2 = z^2$ denklemini alın. Nokta $(3 : 4 : 5)$ olur ve 5 modülünde $(3 : 4 : 0)$'dır, yani sonsuzdaki bir noktadır. Böylece her rasyonel noktanın her asal modülünde bir değeri vardır, dolayısıyla hiçbir nokta kaybolmaz. Bu, kitabın dönüm noktasının özel bir durumudur: projektif morfizmalar hastır. @fig:g13-chapter-graph, kitabın on iki bölümünü ve onları okumanın dört yolunu gösterir.

::: figure fig:g13-chapter-graph {fig=g13-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla, dört kesim için dört kuşakta. Her sütunda bir satırın, bölümün her kısmı için, soldan sağa sırayla bir karesi vardır. Dolu bir kare, sütunun adlandırdığı okuma yolunun bir kısmıdır; boş bir kare ise yolun dışarıda bıraktığı bir kısımdır. Her bölüm kendinden önceki bölümü kullanır, bu yüzden her yolu yukarıdan aşağıya okuyun.
:::

## Neden okumalı

Bir düzlem eğrisinin noktaları ve üzerinde toplayıp çarpabileceğiniz fonksiyonlar vardır. Tam sayılar da toplanıp çarpılabilir ve asal sayılar biraz noktalara benzer. 90'ın $p$ asalı modülündeki sınıfı, bir fonksiyonun $p$'deki değeri gibidir. Bu fonksiyon 2, 3 ve 5'te sıfırdır ve 3'te iki kez sıfırdır. On dokuzuncu yüzyılda Dedekind ve Weber, sayı cisimleri ile eğriler arasındaki bu benzerliği kullandı. Grothendieck'in yaklaşık 1958'den başlayarak kurduğu şemalar dili onu bir teoreme dönüştürür: iki taraf da aynı türden uzaydır.

Bir şema bir varyeteden üç yönden ayrılır. Her asal ideal için bir noktası vardır, dolayısıyla indirgenemez bir eğrinin kendisi tek bir noktanın kapanışıdır. Fonksiyonları nilpotent olabilir, dolayısıyla bir teğet doğrunun bir eğriyle iki kez kesiştiğini hatırlar. Herhangi bir halka üzerinde yaşayabilir, dolayısıyla $\mathbb{Z}$ üzerindeki tek bir denklem, her asal sayı için bir eğrisi olan bir ailedir. Bu üçünün her biri, G7'nin bir önermesini kısaltır ve sayı teorisinin bir önermesini geometrik yapar.

Kitabın dönüm noktası, projektif morfizmaların has olduğu teoremidir. Sonlu tipli bir morfizma, limitler var olduğunda, biricik olduğunda ve taban her değiştirildikten sonra da böyle kaldığında hastır. İspat, bu limitleri yalnızca değerleme halkaları üzerinde isteyen, haslık için değerleme ölçütünü kullanır. $\mathbb{Z}$ üzerinde teorem, homojen denklemlerin bir rasyonel çözümünün her asal sayı modülünde indirgenebileceğini söyler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- aritmetikten ya da geometriden gelen bir halkanın spektrumunun noktalarını, topolojisini ve fonksiyonlarını betimlemek;
- şemaları ve morfizmaları yapıştırmak ve bir şemanın afin olup olmadığına karar vermek;
- lif çarpımlarını ve lifleri hesaplamak ve $\mathbb{Z}$ üzerindeki bir denklemin kötü asallarını bulmak;
- bir morfizmanın afin, sonlu, kuazi sonlu, sonlu tipli, ayrılmış ya da has olup olmadığına karar vermek;
- değerleme ölçütlerini kullanmak ve bir cisim üzerindeki bir noktayı bir değerleme halkası üzerindeki bir noktaya genişletmek;
- dereceli bir halkanın Proj'unu kurmak ve bir projektif morfizmanın has olduğunu ispatlamak;
- modüller ile kuazi koherent demetler arasında ve dereceli modüller ile projektif uzay üzerindeki demetler arasında geçiş yapmak;
- sınıf gruplarını ve Picard gruplarını hesaplamak ve kesitleriyle birlikte bir doğru demetini $\mathbb{P}^n$'ye bir morfizmaya dönüştürmek;
- diferansiyelleri hesaplamak ve bir morfizmanın pürüzsüz ya da étale olup olmadığına karar vermek;
- düz aileleri tanımak ve bir ailenin düz limitini bir Gröbner tabanıyla hesaplamak;
- bir funktörü bir şemayla temsil etmek ve bir teğet uzayı dual sayılarla hesaplamak;
- Hartshorne'un kitabının, Stacks Project'in ve Mathlib'in tanımlarını okumak.

## Bu kitap kimin için

Kitap, G7 Cebirsel Varyeteler ve F6 Kategori Teorisi kitaplarını bitirmiş, lisansüstü öğreniminin birinci yılındaki öğrenciler içindir. Kendi başına, arkadaşlarıyla ya da bir çalışma grubunda öğrenen yetişkinler için de yazılmıştır. Sonraki kitaplardan ikisi doğrudan bu kitaptan yola çıkar: G14 Şemaların Kohomolojisi ve X6 Yoğunlaşmış Matematik. Başka birçok kitap ona G14 üzerinden ihtiyaç duyar.

Manifoldlara, türetilmiş funktörlere, demet kohomolojisine ya da cebirsel sayı teorisine ihtiyacınız yok. Önceki kitapların şu parçalarına ihtiyacınız var.

- G7'den: bu kitaba giden yolu. Bu, Bölüm 1-8, Kısım 9.1-9.4 ve Bölüm 12'dir. Bölüm 12 için Grassmann varyetesi üzerine Kısım 10.1 ve 10.2'yi de okuyun.
- F6'dan: funktörler, denklikler ve dualiteler, Yoneda lemması, limitler ve eşlenik funktörler için Bölüm 1-6. Abel kategorilerindeki tam diziler için Bölüm 9'u, demetler, saplar ve demetleştirme için Bölüm 12'yi de okuyun.
- A7'den: Bölüm 1-9, Kısım 10.1-10.6 ve Bölüm 11. Bunlar G7'nin gerektirdiğine yalnızca kesirli idealleri ve ideal sınıf grubunu ekler. Bölüm 8, 9 ve 11 için düzlük üzerine Bölüm 12'yi, Kısım 5.9, 7.9 ve 11.10 için Gröbner tabanları üzerine Bölüm 13'ü de okuyun.
- A6'dan: tam diziler için Bölüm 2, projektif modüller için Bölüm 3, modüllerin ve cebirlerin tensör çarpımları için Bölüm 5 ve Nakayama lemması için Kısım 12.3.

Bu kitabın kapanışında A1-A5, F1, F3, G1, N1 ve N3 ile S22 dışındaki okul ciltleri de vardır. Önce @sec:g13-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten kısmı adlandırır; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler. @sec:g13-recall, ilk dört bölümün önceki ciltlerden hatırlattıklarını listeler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve G7'nin cevaplayamadığı bir soru. Soru çoğu zaman çift katlı bir nokta, bir aile ya da $\mathbb{Z}$ üzerindeki bir denklem hakkındadır.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Yeni bir fikir önce sayılarla bir örnekte görülür. Sonra tanımlar, tam ispatlı teoremler ve daha fazla örnek gelir. Morfizmaların bir özelliğinin tanımı, afin parçalar üzerinde bir testle, bir örnekle ve bu özelliği taşımayan bir morfizmayla birlikte gelir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarla algoritmalar verir. Örnekler, bir denklemin asallar üzerindeki lifleri, bir rasyonel noktanın indirgemeleri, bir düz limitin ideali ve bir Grassmann varyetesinin sonlu bir cisim üzerindeki noktalarıdır. Programlar kitabın kaynağındaki `examples/G13` klasöründedir; yanlarındaki testler sayılarını kontrol eder.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de şemalar, lif çarpımları, değerleme ölçütleri, kuazi koherent demetler ve düz morfizmalar vardır. Her bölüm, teoremlerini, orada bulundukları yerde Mathlib'e bağlar ve hangilerinin orada olmadığını söyler. Her bölümde Lean ile bir alıştırma vardır. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonunda.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bazıları klasik makalelerden ve kitaplardandır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Bazı teoremler ispatsız verilir, çünkü ispatları kohomolojiyi ya da bütün bir cebir kitabını gerektirir. Düzenli yerel halkaların tek türlü çarpanlama bölgesi olduğu bunlardan biridir, Zariski ana teoremi bir başkasıdır. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Doğal bir sonraki sorunun kohomoloji gerektirdiği yerde bir cümle G14'ün adını anar. Kısım 10.11, biricik “Bağlantı” kısmıdır. Pürüzsüz morfizmaların G4 Manifoldlar'ın batırmalarıyla nerede buluştuğunu gösterir ve başka hiçbir kısım onu kullanmaz.

## Nasıl okunur

İspatlar bu kitabın asıl içeriğidir. Her ispatı kurşun kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Şemalar üzerine bir önerme çoğu zaman iki adımda halkalar üzerine bir önermeye dönüşür. Önce sorunun yerel olduğunu gösterirsiniz, sonra onu bir afin parça için A7 ile cevaplarsınız. İki adımı ayrı satırlara yazın. Hataların çoğu birinci adımda olur, çünkü bu adım, varsayımların izin verdiği bir örtü gerektirir. Metin bir teoremde “Noether” ya da “kuazi kompakt” sözünü ispat onu kullandığında yazar ve teoremin onsuz ne zaman geçerli olduğunu söyler.

Resimler çizin, ama her seferinde resmin neyi dışarıda bıraktığını sorun. $\operatorname{Spec}\mathbb{Z}[x]$'in bir resmi birkaç asalı ve bunların her birinin üzerindeki birkaç noktayı gösterir. Bir jenerik noktayı gerçek yerindeki bir nokta olarak gösteremez, çünkü bu nokta bütün bir eğride yoğundur. Metin, bir resmin hangi noktaları dışarıda bıraktığını söyler.

Birkaç şema birçok bölümde geri gelir. Her yeni tanımı ve her teoremi onlar üzerinde test edin.

- $\operatorname{Spec}\mathbb{Z}$ doğrusu ve onun üzerindeki $\operatorname{Spec}\mathbb{Z}[i]$ eğrisi. 2 üzerinde çift katlı bir nokta, 3 üzerinde kalan sınıfı cismi daha büyük olan tek bir nokta, 5 üzerinde ise iki nokta vardır.
- Noktaları $\mathbb{Z}[x]$'in asal idealleri olan, $\mathbb{Z}$ üzerindeki afin doğru.
- Yönlü nokta, yani $\varepsilon^2 = 0$ olmak üzere $\operatorname{Spec} k[\varepsilon]$. Ondan bir şemaya giden bir dönüşüm, bir teğet vektörüyle birlikte bir noktadır.
- Bir limitin biricik olmadığı iki orijinli doğru ve afin olmayan, orijini çıkarılmış düzlem.
- $xy = t$ ailesi: $t \neq 0$ için bir hiperbol, $t = 0$ için iki doğru.
- $\mathbb{Z}$ üzerindeki $x^2 + y^2 = z^2$ koniği; bu, 2 üzerinde çift katlı bir doğrudur.
- Düzlemin bir noktadaki, lifleri tek bir noktadan bir doğruya sıçrayan patlatması.
- Üzerindeki bir doğrunun tek bir denklemle verilmediği $uv = w^2$ konisi.

İki yolla hesap yapın. Bu kitabın birçok önermesi bir sayımdır ve bir program onları sonlu bir halka üzerinde kontrol edebilir. $\mathbb{Z}/4$ üzerindeki projektif doğrunun 6 noktası, $\operatorname{GL}_2(\mathbb{Z}/4)$ grubunun 96 elemanı vardır. Bölümün programını çalıştırmadan önce küçük bir durumu elle yapın.

## Gösterim

Metin başka türlü demedikçe halkalar değişmelidir ve 1 birim elemanını içerir. $A$ ve $B$ halkalar, $M$ ve $N$ modüller, $\mathfrak{p}$ ve $\mathfrak{q}$ asal idealler, $\mathfrak{m}$ ise bir maksimal idealdir. $k$, karakteristiği ne olursa olsun bir cisimdir. G7'de cebirsel kapalıydı; burada yalnızca metnin söylediği yerde öyledir.

$X$, $Y$ ve $Z$ şemalar, $S$ ise bir taban şemasıdır. A7, $S$'yi çarpımsal bir küme için, G7 bir polinom halkası için kullanır. Burada dereceli bir halka $S_\bullet$'tur. $x$, $y$ ve $\eta$ şemaların noktalarıdır ve $\eta$ bir jenerik noktadır. $\mathcal{F}$ ve $\mathcal{G}$ demetler, $\mathcal{L}$ bir doğru demeti, $\mathcal{I}$ bir ideal demetidir. $\mathcal{F}$'nin bir $U$ açık kümesi üzerindeki kesitleri $\mathcal{F}(U)$'yu oluşturur; bu, $\Gamma(U, \mathcal{F})$ diye de yazılır. $\mathcal{O}_X$, $X$'in yapı demetidir. $\mathcal{O}_{X, x}$, $x$ noktasındaki yerel halka, $\mathfrak{m}_x$ onun maksimal ideali, $\kappa(x)$ ise onun kalan sınıfı cismidir.

Bir $f : X \to Y$ morfizmasının, çoğu kitabın $f^\sharp$ diye yazdığı bir $f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X$ demet dönüşümü vardır. F6, $\mathcal{F}^{\#}$'yi bir ön demetin demeti için kullanır. F6'daki gibi $f_\ast$ direkt görüntü, $f^{-1}$ ise bir demetin ters görüntüsüdür. $f^\ast$, bir modül demetinin geri çekmesidir. G7'de aynı $f^\ast$ işareti fonksiyonların geri çekmesiydi.

$D(f)$ ve $V(I)$, $\operatorname{Spec} A$'nın temel açık kümeleri ve kapalı kümeleridir. $D_+(f)$ ve $V_+(I)$, $\operatorname{Proj} S_\bullet$'unkilerdir. $S_{(f)}$ halkası, $f$ tersinir yapılmış $S_\bullet$'un derecesi 0 olan kısmıdır. $\widetilde{M}$, bir $M$ modülünün demetidir. $\mathbb{A}^n_S$ ve $\mathbb{P}^n_S$, $S$ üzerindeki $n$ boyutlu afin ve projektif uzaydır; $(x_0 : \dots : x_n)$ projektif uzayın bir noktasıdır ve G7 onu köşeli parantezle yazar. $X(T)$, $T \to X$ dönüşümlerinin kümesi, $X(A)$ ise $\operatorname{Spec} A \to X$ dönüşümlerinin kümesidir. $X_s$, bir $s$ noktası üzerindeki lif, $X_T$ ise $T$'ye taban değişimidir.

Bölüm 1, 6, 7 ve 12'de $R$ bir değerleme halkası, $K$ onun kesirler cismidir. $K(X)$, bir tamlık şemasının fonksiyon cismidir; G7 onu $k(X)$ diye yazar. Argümanı olmayan $D$ bir bölendir, $\operatorname{Cl}(X)$ sınıf grubu, $\operatorname{Pic}(X)$ Picard grubudur. $\Omega_{X/S}$ diferansiyeller demeti, $\omega_X$ kanonik demet, $K_X$ bir kanonik bölendir. $\mathcal{O}_X(D)$, bir $D$ böleninin demeti, $\mathcal{L}^\vee$, bir doğru demetinin duali, $\mathcal{H}om_{\mathcal{O}_X}$ ise homomorfizma demetidir. $\mathbb{P}(\mathcal{E})$, noktaları $\mathcal{E}$'nin bölüm doğru demetleri olan projektif lif demetidir. “A7, Kısım 1.5” gibi bir gönderme A7'nin bir kısmına işaret eder.

## Dört kesim

Kesim I, yani Bölüm 1-3, demetler, halkalar ve şemalar hakkındadır. Bölüm 1, F6'nın demetlerini alır ve fonksiyon halkalarını ve bunların noktalardaki değerlerini ekler. Bölüm 2, bir halkanın spektrumuna bir halka demeti koyar; böylece bir halka, bir uzay üzerindeki fonksiyonların halkası olur. Bölüm 3 böyle uzayları şemalara yapıştırır, herhangi bir halka üzerinde projektif uzayı kurar ve G7'nin varyetelerinin şema olduğunu gösterir.

Kesim II, yani Bölüm 4-7, morfizmalar hakkındadır ve dönüm noktasını içerir. Bölüm 4 lif çarpımlarını ve onlarla birlikte bir asal modülünde indirgemeyi, cismin genişletilmesini ve bir morfizmanın liflerini kurar. Bölüm 5 morfizmaları liflerine ve görüntülerine göre sınıflandırır ve boyutu ve normalleştirmeyi inceler. Bölüm 6 ayrılmış ve has morfizmaları tanımlar ve ikisinin de değerleme halkaları üzerinde test edilebileceğini ispatlar. Bölüm 7 dereceli bir halkadan bir şema kurar, dönüm noktasını ispatlar ve kapalı bir alt şemayı patlatır.

Kesim III, yani Bölüm 8 ve 9, modül demetleri hakkındadır. Bölüm 8, modüller halkalar için ne ise kuazi koherent demetlerin de şemalar için o olduğunu gösterir ve projektif uzay üzerindeki bir koherent demetin bir burgudan sonra yeterince kesiti olduğunu ispatlar. Bölüm 9, rankı 1 olan demetleri inceler. Bunlar sayı teorisinin ideal sınıflarını geometrinin bölenleriyle birleştirir ve projektif uzaya giden bütün dönüşümleri betimler.

Kesim IV, yani Bölüm 10-12, aileler ve funktörler hakkındadır. Bölüm 10 türevleri limitsiz tanımlar ve hangi morfizmaların pürüzsüz olduğunu bulur. Bölüm 11 hangi şema ailelerinin iyi olduğunu söyler ve küçük bir cisim üzerindeki nesneleri daha büyük bir cisim üzerindeki nesnelerden yeniden kurar. Bölüm 12 bir şemayı bütün halkalardaki noktalarıyla betimler ve bunu Grassmann varyetelerini, grup şemalarını ve teğet uzayları kurmak için kullanır.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:g13-chapter-graph resminin programı bunu kısım kısım kontrol eder.

- Dönüm noktası: Bölüm 1-4 ve Kısım 5.1-5.4, 6.1-6.7 ve 7.1-7.6.
- G14 Şemaların Kohomolojisi'ne giden yol: Bölüm 1-11.
- X6 Yoğunlaşmış Matematik'e giden yol: Bölüm 1-4 ve Kısım 8.2-8.4, 11.2, 11.8 ve 12.1-12.3. Kısım 11.2'de düzenli bir eğri, A7'deki gibi, kapalı noktalardaki yerel halkaları ayrık değerleme halkası olan bir eğridir.
- Bir dönemlik ders: Bölüm 1-7 ve Kısım 8.1-8.7 ve 9.1-9.5.
