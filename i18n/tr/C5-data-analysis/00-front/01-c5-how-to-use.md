---
title: "Bu kitap nasıl kullanılır"
source: content/C5-data-analysis/00-front/01-c5-how-to-use.md
source_hash: "6909a667"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fisher ve Anderson'ın 150 iris çiçeğinin her biri için santimetre cinsinden dört ölçüm vardır [@fisher1936; @anderson1935]. Dört ölçümün örneklem kovaryans matrisinin özdeğerleri $4.2282$, $0.2427$, $0.0782$ ve $0.0238$'dir. Toplam varyans, matrisin izi olan $4.5730$'dur ve bunun $\%92.46$'sı birinci özdeğerdedir. Dört vücut ölçümünün hepsi bilinen 342 Palmer pengueninin [@gorman2014] bu ölçümlerini standartlaştırın; özdeğerlerin payları $\%68.84$, $\%19.31$, $\%9.13$ ve $\%2.71$ olur. $n$ noktanın $k$ boyuta rastgele bir izdüşümü, $k \ge 4 \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$ olduğunda, noktalar arasındaki bütün ikili uzaklıkların karelerini, pozitif bir olasılıkla, $1 \pm \varepsilon$ çarpanı içinde korur. Bu, Dasgupta ve Gupta'nın sınırıdır. $1797$ el yazısı rakam ve $\varepsilon = 0.5$ için sağ taraf $359.7$'dir, yani $k = 360$ boyut yeter. $8$'e $8$ piksellik rakamların zaten $64$ koordinatı vardır, bu yüzden sınır orada hiçbir şey vermez. Bölüm 10 bu nedenle aynı rakamları $32$'ye $32$ piksellik bit eşlemler olarak kullanır; orada $360$ koordinat $1024$ koordinatın yerini alır.

Kitabın programları bu sayıların her birini veri dosyalarından hesaplar, bu kitap da onları açıklar. Kitap bir veri tablosunu bir matris olarak ele alır ve ona A1, P2, C3, C4 ve D3'ün en küçük kareler, temel bileşenler, tekil değer ayrışımı, dışbükey dualite ve çizge spektrumları üzerine teoremlerini uygular. Dönüm noktası Eckart, Young ve Mirsky teoremidir: kesik tekil değer ayrışımı, her üniter değişmez normda daha düşük ranklı en iyi yaklaşımı verir. @fig:c5-chapter-graph içindeki resim kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:c5-chapter-graph {fig=c5-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Okuma yollarını üç kullanım belirler: Bölüm 6, Bölüm 5'i; Kısım 8.6, Bölüm 6'yı; Kısım 11.7 ise Bölüm 10'u kullanır. Kümelemeye ve C30'a giden yollar Bölüm 2 ve 4'ü dışarıda bırakır.
:::

## Neden okumalı

Bu kitap bu teoremleri şarapların, tümörlerin, rakamların ve otomobillerin gerçek tablolarına götürür. Hangi sütunların önemli olduğunu, satırların kaç grup oluşturduğunu ve bir uyumun yeni bir satırı öngörüp öngörmediğini sorar. Her cevabı, yöntemin görmediği veriler üzerinde kontrol eder.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir veri tablosunu yüklemek, değişkenlerini kodlamak, tabloyu merkezleyip ölçeklemek ve onun için bir uzaklık seçmek;
- taban açılımlarıyla, Huber kaybıyla ya da bir kantil kaybıyla doğrusal bir model uydurmak ve tanılarını okumak;
- temel bileşenleri hesaplamak, sayılarını seçmek, Eckart, Young ve Mirsky teoremini her üniter değişmez normda ispatlamak ve klasik ölçeklemeyle noktaları bir uzaklık tablosundan yerleştirmek;
- ridge regresyonunu ve lassoyu uydurmak, lasso yolunu izlemek ve lassonun gerçek desteği ne zaman bulduğunu söylemek;
- diskriminant analiziyle, lojistik regresyonla ya da en yakın komşularla bir sınıflandırıcı kurmak ve onu bir karışıklık matrisi ve bir ROC eğrisiyle ölçmek;
- çapraz doğrulamayla, Mallows'un $C_p$ ölçütüyle, AIC ile ya da BIC ile bir model seçmek ve her seçimin yanlılığını ve varyansını açıklamak;
- veriyi k-ortalamalar, k-ortalamalar++, hiyerarşik kümeleme, EM ile uydurulan bir Gauss karışımı ve bir çizge Laplasyeninin özvektörleriyle kümelemek;
- verinin boyutunu, bozulması için ispatlanmış bir sınırı olan rastgele bir izdüşümle düşürmek ve en küçük kareleri bir taslak üzerinde çözmek;
- bir çekirdek kullanarak doğrusal olmayan regresyonu, bir destek vektör makinesini ve çekirdek temel bileşenlerini uydurmak;
- düşük ranklı bir matrisi, birkaç elemanından nükleer normla tamamlamak.

## Bu kitap kimler için

Kitap, P2 İstatistik, C3 Sayısal Doğrusal Cebir, C4 Optimizasyon ve D3 Çizge Teorisi'ni bitirmiş üniversite üçüncü sınıf öğrencileri içindir. Bunlar aracılığıyla A1, A2, C1, D1, F1, N1, N2, N3 ve P1'i ve S22 dışındaki okul ciltlerini de kullanır. C3'ten Bölüm 1, 2, 4, 5, 6 ve 10'u kullanır; Bölüm 6, Kısım 3.5 ve 9.6'daki Davis ve Kahan teoremi içindir. C4'ten çekirdeği, yani Bölüm 1-4 ve 6'yı, sonra Bölüm 7, 10 ve 11'i ve Kısım 12.1-12.3 ile 12.6'yı kullanır. Kitap ayrıca bir kütüphaneyle model uyduran ve kütüphanenin cevabının neyi garanti ettiğini bilmek isteyen bilim insanları, analistler ve programcılar içindir. Önce @sec:c5-are-you-ready testini çözün. Yaklaşık 45 dakika sürer ve @sec:c5-answers içindeki her cevap, o beceriyi öğreten önceki kitabın kısmını belirtir.

## Dört kural ve nasıl kullanılacakları

1. Her yöntem, bir teoremle karşılaşmadan önce gerçek veriyle karşılaşır. @sec:c5-data dokuz veri kümesinin kaynağını, lisansını ve büyüklüğünü verir. İspatı okumadan önce bir kısmın programını o kısmın verisi üzerinde çalıştırın.
2. Her teoremi veri üzerinde bir kontrol izler: program, teoremin sınırladığı niceliği ve sınırı yazdırır. İspatı okumadan önce teoremin ne öngördüğünü söyleyin. İki taraf birbirinden uzak olduğunda, bu veri için hangi varsayımın gevşek olduğunu sorun.
3. Öngörüyle ilgili her iddia, uyumun görmediği veriler üzerinde, ayırma ve tohum verilerek kontrol edilir. Tohumu değiştirin ve programı yeniden çalıştırın. Tohumla çok oynayan bir sonuç, göründüğünden daha zayıftır.
4. Her şekli `figs/C5/` içindeki bir program çizer ve her sayı `examples/C5/` içindeki bir programdan gelir. Yöntem başarısız olsaydı her şeklin nasıl görüneceğini sorun.

Yapabiliyorsanız bir grupla çalışın. İki arkadaş bir programı iki tohumla çalıştırıp sonuçları karşılaştırır. Bir ispattan sonra kitabı kapatın, ispatı yeniden yazın ve her varsayımın nerede kullanıldığını soran bir arkadaşınıza onu açıklayın.

## Bir bölüm nasıl ilerler

1. Bir veri kümesinin resmi ve bölümün cevapladığı bir soru.
2. Hedefler ve bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
3. Yedi kısım. Birincisi soruyu tek bir veri kümesi üzerinde sorar. Sonrakiler tanımları, yöntemleri, tam ispatlarıyla teoremleri ve veri üzerindeki kontrolleri verir. Uzun bir ispat, numaralı adımlarla yazılmış planıyla başlar. “Lean'de” adlı bir kutu, üstündeki ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır ve F1, Kısım 1.6'dan başlayarak onun nasıl okunacağını öğretir. Son kısım, bölümün neyi ele almadığını ve bunun nerede ele alındığını söyler.
4. Her yöntem sözde kodla ve Go dilinde bir program olarak.
5. Her kısmın sonunda “Kendinizi sınayın” soruları; cevapları bölümün sonundadır.
6. Fikirlerin tarihini ve başka kitapları veren notlar ve bir özet.
7. On sekiz alıştırma. Bir yıldız (★) bir kısmın doğrudan kullanımıdır, iki yıldız (★★) iki kısım ya da bir yöntem seçimi gerektirir, üç yıldız (★★★) bir fikir gerektirir, dört yıldız (★★★★) ise araştırma makalelerinden gelir. (Hesaplayın) işaretli alıştırmalar, bir programı bir veri kümesi üzerinde çalıştırmanızı ve değiştirmenizi ister. Bir alıştırma Lean'dedir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Kısım 8.7 ve 10.7, P3 Olasılık Teorisi'ne, Kısım 11.3 ise N6 Ölçü'ye işaret eder. Bunlar, ön koşul olmayan kitaplara giden Bağlantı kısımlarıdır ve sonraki hiçbir şey onlara dayanmaz.

## Gösterim

$X$ veri matrisi $n$'ye $p$ boyutludur; her gözlem için bir satırı, her değişken için bir sütunu vardır. Satırları $i = 1$'den $n$'ye kadar $x_i^{\mathsf T}$'dir. A1 aynı matris için $N$'ye $d$ yazar. $X_c$ merkezlenmiş veri, $y \in \mathbb{R}^n$ yanıt, $\beta \in \mathbb{R}^p$ ise bir katsayı vektörüdür. Şapka, $\hat\beta$'da olduğu gibi, bir kestirimi gösterir. $S = X_c^{\mathsf T} X_c / (n - 1)$, A1'deki gibi, örneklem kovaryans matrisidir. $H = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$, P2'nin şapka matrisidir. $y$'ye göre doğrusal olan bir uyum için $S_\lambda$, $\hat y = S_\lambda y$ eşitliğini sağlayan düzleştirme matrisidir. $\lambda \ge 0$, $\lVert y - X\beta \rVert^2 / (2n) + \lambda \lVert \beta \rVert_1$ lasso amaç fonksiyonunda olduğu gibi, bir cezanın ağırlığıdır. İndisli $\lambda_j$ ise bir özdeğerdir; özdeğerler bir kovaryans matrisinde en büyükten, bir Laplasyende en küçükten başlayarak numaralanır.

$\sigma_j$, bir matrisin azalan sırada $j$. tekil değeridir ve $\lVert A \rVert_* = \sum_j \sigma_j$ nükleer normdur. $K$, bir $k$ çekirdeğinin Gram matrisidir; elemanları $K_{ij} = k(x_i, x_j)$'dir. Ağırlık matrisi $W$ ve derecelerin köşegen matrisi $D$ olan bir çizge için $L = D - W$ Laplasyen, $L_{\mathrm{sym}} = D^{-1/2} L D^{-1/2}$ normalleştirilmiş Laplasyen, $L_{\mathrm{rw}} = D^{-1} L$ ise rastgele yürüyüş Laplasyenidir. $\varphi(G)$, $G$ çizgesinin iletkenliğidir. “P2, Teorem 10.2” gibi bir gönderme P2'nin bir teoremini gösterir. Go programları dizileri 0'dan başlayarak indisler.

## Dört kesim

Kesim I, yani Bölüm 1-4, bir tabloyu matrise dönüştürür, doğrusal modeller uydurur, dönüm noktasını ispatlar ve uyumu küçültür. Kesim II, yani Bölüm 5 ve 6, sınıflandırıcılar kurar ve bir model seçer. Kesim III, yani Bölüm 7-9, etiketsiz veride gruplar bulur. Kesim IV, yani Bölüm 10-12, rastgele izdüşümleri, çekirdekleri ve matris tamamlamayı ele alır.

## Programlar

Go programları `examples/C5` içinde, `github.com/tamnd/math3-handbook/examples` modülündedir. Her bölüm için bir paket ve `examples/C5/data` içindeki dosyaları okuyan `dataset` paketi vardır. Programlar yalnızca Go'nun standart kütüphanesini kullanır; testleri onları teoremlere ve elle bulunan cevaplara karşı kontrol eder.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri kapalıdır: bir yoldaki her kısım yalnızca aynı yoldaki kısımları kullanır.

- Her okur için çekirdek: Bölüm 1-6.
- Dönüm noktasına giden yol: Bölüm 1 ve 3.
- Öngörü: çekirdek, sonra Kısım 11.1-11.6.
- Kümeleme: Bölüm 1, 3 ve 7, Kısım 8.1-8.5 ve 8.7 ile Bölüm 9. Kısım 8.6, Bölüm 6'nın ölçütlerini kullanır, bu yüzden bu yol onu dışarıda bırakır.
- Yüksek boyutlar: çekirdek, sonra Bölüm 10, 11 ve 12.
- C12 Makine Öğreniminin Matematiği'ne giden yol: bütün bölümler. C12 için en önemlileri Bölüm 5, 6, 10 ve 11'dir.
- C30 Topolojik Veri Analizi'ne giden yol: Bölüm 1, 3, 7 ve 9.
- Bir yarıyıllık ders: Bölüm 1-7 ve 9.
