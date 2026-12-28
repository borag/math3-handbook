---
title: Bu kitap nasıl kullanılır
source: content/C3-numerical-linear-algebra/00-front/01-c3-how-to-use.md
source_hash: "507e02d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x + y = 2$ ve $x + (1 + 10^{-10})\,y = 2 + 10^{-10}$ denklemlerinin çözümü $(1, 1)$'dir. İkinci denklemin sağ tarafını $10^{-10}$ kadar değiştirip $2$ yapın, çözüm $(2, 0)$ olur. $10^8 + 4$, $10^8 + 7$, $10^8 + 13$ ve $10^8 + 16$ sayılarının varyansı $30$'dur. Veriler üzerinden tek geçişle çalışan formül çift duyarlıkta $29.33$ verir. $10^9 + 4$, $10^9 + 7$, $10^9 + 13$ ve $10^9 + 16$ sayıları için ise $-170.67$ verir, yani negatif bir varyans. Her kütüphanenin kullandığı yöntem olan kısmi pivotlamalı Gauss yok etmesi, elemanları $1$, $0$ ve $-1$ olan ve koşul sayısı $\kappa_\infty$ yalnızca $60$ olan 60. mertebeden bir matrisle karşılaşır. Bu matrisin $U$ çarpanında $2^{59}$ yani yaklaşık $5.8 \cdot 10^{17}$ değerinde bir eleman vardır ve hesaplanan çözümün hiçbir basamağı doğru değildir. Köşegenin üstünde birler bulunan 16. mertebeden bir matrisin bütün özdeğerleri $0$'dadır. Bir elemanı $10^{-16}$ kadar değiştirin, özdeğerler yarıçapı $0.1$ olan bir çembere kayar. 100'e 100 noktalık bir ızgaradaki Laplace denkleminin matrisinin $10^8$ elemanı vardır ve bunların yalnızca $49\,600$ tanesi sıfırdan farklıdır. Bu kitap bu olguların her birini açıklar. Doğrusal denklem sistemlerini, en küçük kareler problemlerini ve özdeğer problemlerini uygulamada çözen yöntemleri, doğruluklarının ve maliyetlerinin ispatlarıyla birlikte verir. Kitabın dönüm noktası, eşlenik gradyan yönteminin hızının ardındaki teoremdir. Koşul sayısı $\kappa$ olan simetrik pozitif tanımlı bir matris için $\sigma = (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ alın. $k$ adım sonra enerji normundaki hata, ilk hatanın en çok $2\sigma^k$ katıdır ve bu türden kesin en iyi sınırı Chebyshev polinomları verir. @fig:c3-chapter-graph kitabın beş kesimini ve bunların birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:c3-chapter-graph {fig=c3-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarla beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I diğerlerinin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Oklardan oluşan bir yol bir kesimden başka bir kesime varıyorsa, ikinci kesim birinciyi de kullanır. Bu yüzden Kesim V, Kesim III ve IV üzerinden Kesim II'yi kullanır.
:::

## Neden okumalı

A1 Doğrusal Cebir, doğrusal denklem sistemlerini yok etmeyle çözdü, QR ayrışımını ve tekil değer ayrışımını kurdu, koşul sayısını tanımladı. A2 İleri Doğrusal Cebir, Schur biçimini ve Gershgorin, Weyl ve Bauer-Fike teoremlerini ispatladı, hesaplamaya ilk bir bölüm ayırdı. C1 Sayısal Analiz, bir bilgisayarın yuvarlama hatasını modelledi, pivotlu yok etmenin uygulamada geriye doğru kararlı olduğunu ispatladı, yinelemeli yöntemlerin ve QR algoritmasının ilk sürümlerini verdi. Bu kitap, bu yöntemlerin her birini kullanıldığı biçime getirir. Önceki kitapların yalnızca andığı hata sınırlarını ispatlar. Diferansiyel denklemlerden, ağlardan ve verilerden gelen büyük seyrek matrisleri ele alır ve milyonlarca bilinmeyenli sistemleri çözen Krylov alt uzayları yöntemlerini kurar. Her yöntem; doğruluğunun ve maliyetinin ispatıyla, ispatı iş başında gösteren gerçek sayılarla bir çalıştırmayla ve çalıştırıp değiştirebileceğiniz bir programla birlikte gelir.

Kitap her algoritma hakkında iki soru sorar. Hesaplanan cevabın hatası ne kadar büyüktür ve bunun sorumlusu problem midir, algoritma mıdır? Bir yineleme ne kadar hızlı yakınsar ve hızı matristeki hangi özellik belirler? Birinci soru koşul sayılarına ve geri hata analizine, ikinci soru matrisin spektrumunda küçük olan polinomlara götürür.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- vektör ve matris normlarını hesaplayıp karşılaştırmak, bir doğrusal sistemin norm bazında ve bileşen bazında koşul sayılarını bulmak, bir matrisin en yakın tekil matrise uzaklığını bulmak;
- iç çarpımlar, matris çarpımları ve üçgen sistemler için hata sınırlarını ispatlamak, hesaplanan bir çözümün norm bazında ve bileşen bazında geri hatalarını hesaplamak;
- LU, LDLᵀ ve Cholesky ayrışımları için bir pivotlama stratejisi seçmek, büyüme çarpanını açıklamak, bir koşul sayısını ucuz yoldan kestirmek, bir çözümü karma duyarlıkta iyileştirmek;
- Householder QR'nin geriye doğru kararlı olduğunu ispatlamak, klasik Gram-Schmidt yönteminin neden ortogonalliği kaybettiğini açıklamak, kötü koşullu ya da rank eksikli en küçük kareler problemlerini çözmek;
- tekil değer ayrışımını Golub, Kahan ve Reinsch yöntemiyle hesaplamak, kesik tekil değer ayrışımını, Tikhonov düzenlileştirmesini ve toplam en küçük kareleri kullanmak;
- bir pertürbasyon altında özdeğerlerin, özvektörlerin ve değişmez alt uzayların değişimini sınırlamak, sözde spektrumları ve değer alanlarını çizmek;
- QR algoritmasını Hessenberg indirgemesi, Francis çift kaydırmaları ve deflasyonla çalıştırmak, simetrik üç köşegenli matrisler için böl ve fethet yöntemini çalıştırmak;
- bir seyrek matrisi saklamak, çizgesini okumak, bir Cholesky çarpanının dolgusunu yok etme ağacından öngörmek, dolguyu azaltmak için bilinmeyenleri sıralamak;
- ardışık aşırı gevşetme için Young teoremini ve M-matrislerin düzenli parçalanışlarının yakınsamasını ispatlamak;
- büyük bir matrisin birkaç özdeğerini Lanczos ve Arnoldi süreçleriyle bulmak ve kayan noktada bu süreçlere ne olduğunu söylemek;
- simetrik olmayan sistemleri GMRES ve akrabalarıyla çözmek, yakınsamalarını özdeğerlerle, değer alanıyla ya da sözde spektrumlarla sınırlamak;
- eşlenik gradyanlar için Chebyshev sınırını en iyi sabitiyle ispatlamak ve yöntemin neden sıklıkla sınırdan daha hızlı olduğunu açıklamak;
- bir ön koşullandırıcı seçip çözümlemek: köşegen ölçekleme, eksik ayrışımlar, SSOR, seyrek yaklaşık tersler ve eyer noktası sistemleri için blok ön koşullandırıcılar.

## Bu kitap kimler için

Kitap, C1 Sayısal Analiz kitabını bitirmiş, dolayısıyla N1 Analiz, N2 Çok Değişkenli Analiz, A1 Doğrusal Cebir, A2 İleri Doğrusal Cebir ve F1 İspatlar kitaplarını bitirmiş üçüncü sınıf üniversite öğrencileri içindir. LAPACK'ı, bir seyrek çözücüyü ya da bir özdeğer paketini çağıran mühendisler, bilim insanları ve programcılar için de yazılmıştır. Programın ne hesapladığını, cevabın ne kadar doğru olduğunu ve neden bazen başarısız olduğunu öğrenebilirler. C5 Veri Analizi, C6 Sinyal İşleme, C10 Sayısal KDD ve C26 Rastgele Sayısal Doğrusal Cebir bu kitaptan başlar.

C1'e ve onun aracılığıyla N1, N2, A1, A2 ve F1'e ihtiyacınız var. Bu kitap onların bazı bölümlerini daha çok kullanır. C1'den kayan nokta aritmetiği ve koşullanma üzerine Bölüm 1'i, Chebyshev polinomları üzerine Bölüm 4'ü, doğrudan yöntemler, yinelemeli yöntemler ve özdeğerler üzerine Bölüm 7 ile 9 arasını kullanır. A1'den yok etme ve LU ayrışımı üzerine Bölüm 2 ve 3'ü, ortogonallik, en küçük kareler, simetrik matrisler ve tekil değer ayrışımı üzerine Bölüm 10 ile 13 arasını kullanır. A2'den Schur biçimi üzerine Bölüm 9'u, matris normları, spektral yarıçap ve özdeğer sınırları üzerine Bölüm 13'ü ve ilk sayısal doğrusal cebir üzerine Bölüm 14'ü kullanır. N2'den normlar üzerine Bölüm 1'i kullanır. Birçok okuyucu D1 Ayrık Matematik ile N3 Gerçek Analiz kitaplarını da okumuştur ya da C4 Optimizasyon kitabını aynı anda okur. Bu kitap onlara ihtiyaç duymaz ama onlarla nerede buluştuğunu söyler. Önce @sec:c3-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap becerinin öğretildiği kısmı belirtir, bu yüzden yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Her kısım, elle ya da kısa bir programla izleyebileceğiniz küçük bir hesapla başlar: 2'ye 2'lik bir sistem, düzlemde bir yansıma, küçük bir ızgaranın seyrek matrisi. Sonra tanımları, algoritmaları, tam ispatlı teoremleri ve daha çok örneği verir. Uzun bir ispat, numaralı adımlar hâlinde planıyla başlar. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı belirtir.
5. Algoritmalar. Her algoritma sözde kodla ve Go dilinde bir program olarak yazılır. Programlar kitabın kaynağındaki `examples/C3` klasöründedir. Her paketin, programları kesin cevaplara, birbirlerine ve teoremlerin hata sınırlarına karşı kontrol eden testleri vardır. Bir bölümün metnindeki her sayı bu programlardan gelir ya da kesindir ve bir testle kontrol edilmiştir. Programlar yalnızca Go'nun standart kütüphanesini kullanır, bu yüzden çalıştırmak için başka bir şeye ihtiyacınız yoktur.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte ve yazılımda nereye gittikleri ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. (Hesaplama) ile işaretli alıştırmalar bölümün bir programını çalıştırmanızı, değiştirmenizi ve gördüğünüzü açıklamanızı ister. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Her bölümde, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir. Lean kütüphanesi Mathlib'de matris normları, Schur tümleyeni, Cholesky ayrışımı, Gershgorin teoremi, spektral teorem, tekil değerler ve Chebyshev polinomları vardır. Mathlib'de kayan nokta aritmetiğinin bir modeli ve Householder QR, QR algoritması ya da eşlenik gradyanlar gibi algoritmalar yoktur, bu yüzden bunlarla ilgili teoremlerin birçoğunun henüz bir Lean ispatı yoktur.

## Nasıl okunmalı

Sayısal doğrusal cebirin bir algoritmasında anlaşılması gereken üç şey vardır: ne hesapladığı, hatasının ne kadar büyük olduğu ve neye mal olduğu. Bir ispatı okumadan önce algoritmayı kısmın küçük örneği üzerinde çalıştırın ve sayıları izleyin. Bir ayrışım için çarpanların çarpımını matrisle karşılaştırın. Bir yineleme için artığın normunu adım adım izleyin ve hızı teoremin öngördüğü hızla karşılaştırın. Bir ispatı okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Sonra Go programını çalıştırın ve ölçtüğü değerleri teoremin söylediğiyle karşılaştırın. Bu kitabın şekillerinin çoğu gerçek çalıştırmaların grafikleridir. Bazıları hataları ve artıkları logaritmik ölçekte, teoremin sınırı yanlarında çizilmiş olarak gösterir. Spy grafikleri bir matrisin sıfırdan farklı elemanlarının nerede olduğunu gösterir. Düzlemdeki resimler yansımaları, dönmeleri, elipsleri ve özdeğerleri içeren bölgeleri gösterir. Bir hata sınırı sıklıkla ölçülen hatanın çok üstündedir. Metin bunun nedenini söyler ve alıştırmalar sınıra ulaşılan durumları bulmanızı ister.

## Gösterim

Kitap, $x$'e en yakın kayan noktalı sayı için $\operatorname{fl}(x)$, çift duyarlıkta $2^{-53}$ olan birim yuvarlama için $u$ ve C1'deki gibi $\gamma_n = nu/(1 - nu)$ yazar. $\lVert x \rVert_p$ bir vektörün $p$-normudur ve $\lVert A \rVert_p$ onun verdiği matris operatör normudur. $\lVert A \rVert_F$ Frobenius normudur ve $\lVert x \rVert_A = (x^{\mathsf{T}} A x)^{1/2}$ simetrik pozitif tanımlı bir $A$ matrisinin enerji normudur. $\kappa(A) = \lVert A \rVert \lVert A^{-1} \rVert$, A1'deki gibi koşul sayısıdır ve önemli olduğunda norm alt indisle belirtilir, örneğin $\kappa_2(A)$. $\lvert A \rvert$, $A$'nın elemanlarının mutlak değerlerinden oluşan matristir ve $\lvert E \rvert \le \varepsilon \lvert A \rvert$ gibi matrisler arası bir eşitsizlik eleman eleman geçerlidir. $\operatorname{cond}(A) = \lVert \lvert A^{-1} \rvert \lvert A \rvert \rVert_\infty$ Skeel koşul sayısıdır. $\sigma_1 \ge \sigma_2 \ge \dots$ bir matrisin tekil değerleridir ve $\sigma_{\min}(A)$ en küçüğüdür. $\Lambda(A)$ özdeğerler kümesi, $\rho(A)$ spektral yarıçap, $\Lambda_\varepsilon(A)$ $\varepsilon$-sözde spektrum ve $W(A)$ değer alanıdır. $\mathcal{K}_k(A, b)$, A2'deki gibi $b, Ab, \dots, A^{k-1} b$ tarafından gerilen Krylov alt uzayıdır. $H_k$ Arnoldi sürecinin Hessenberg matrisi, $\widetilde{H}_k$ bir satırı fazla olan aynı matris ve $\theta_1, \dots, \theta_k$ Ritz değerleridir.

Bazı simgelerin bu kitaptaki anlamı, serinin diğer kitaplarındaki anlamından farklıdır. Bölüm 10 ve 11'de $T_k$, Lanczos sürecinin üç köşegenli matrisidir. Bölüm 9 ve 12'de, C1'deki gibi $T_k$, $k$. dereceden Chebyshev polinomudur. İki anlam bir bölümde hiç karşılaşmaz. $\sigma$ harfi Bölüm 1-5'te bir tekil değerdir, Bölüm 9, 12 ve 13'te ise $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ oranıdır. Her bölüm hangisi olduğunu söyler. Vektörler küçük harfle, matrisler büyük harfle yazılır ve kitap vektörleri kalın yazmaz. Sözde kod dizileri 1'den, Go programları 0'dan indisler. Bir kısım aksini söylemedikçe bütün hesaplar IEEE çift duyarlıktadır. “C1, Kısım 7.3” gibi bir gönderme C1'in bir kısmını gösterir.

## Beş kesim

Bölüm 1 ve 2'den oluşan Kesim I, kitabın iki aracını verir. Bölüm 1 vektörleri ve matrisleri normlarla ölçer ve bir problemin koşulunu norm bazında ve eleman eleman tanımlar. Bölüm 2 kayan nokta aritmetiğini çeşitli duyarlıklarda modeller, geriye doğru kararlılığı tanımlar ve sonraki her kararlılık ispatının dayandığı çarpımların ve üçgen sistemlerin hata sınırlarını ispatlar. Bölüm 3-5'ten oluşan Kesim II, yoğun matrislerin üç ayrışımını verir. Bunlar pivotlu LU ve Cholesky, yansımalar ve dönmelerle QR ve en küçük kareler, tekil değer ayrışımı ile onun düşük rank ve kötü konulmuş problemlerdeki kullanımlarıdır. Bölüm 6 ve 7'den oluşan Kesim III özdeğerler hakkındadır. Bölüm 6, matris değiştiğinde özdeğerlerin ve değişmez alt uzayların ne kadar kaydığını sınırlar, Bölüm 7 QR algoritmasını LAPACK'ta çalıştığı biçimiyle kurar. Bölüm 8 ve 9'dan oluşan Kesim IV seyrek matrislere döner: saklanmaları ve çizgeleri, çarpanları seyrek tutan sıralamalar ve Young teorisiyle klasik yinelemeler. Bölüm 10-13'ten oluşan Kesim V, Krylov alt uzayları yöntemlerini kurar. Bunlar özdeğerler için Arnoldi ve Lanczos süreçleri, simetrik olmayan sistemler için GMRES ve akrabaları ve kitabın dönüm noktası olan teoremiyle birlikte eşlenik gradyanlardır. Ön koşullandırıcılar hepsini hızlı yapar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Her okuyucu için çekirdek: Bölüm 1-4.
- Yoğun özdeğer problemleri: Bölüm 1, 2, 5, 6 ve 7.
- Seyrek ve yinelemeli yöntemler: Bölüm 1, sonra Bölüm 8-13.
- C10 Sayısal KDD'ye giden yol: Bölüm 1, 3, 8, 9, 12 ve 13.
- C5 Veri Analizi ve C26 Rastgele Sayısal Doğrusal Cebir kitaplarına giden yol: Bölüm 1, 2, 4, 5, 6 ve 10.
- Bilim insanları ve mühendisler için: Bölüm 1, 3, 4, 5, 8, 11, 12 ve 13, her (Hesaplama) alıştırmasıyla birlikte.
- Bir dönemlik ders: Bölüm 1-5, 7 ve 12.
