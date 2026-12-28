---
title: Bu kitap nasıl kullanılır
source: content/P2-statistics/00-front/01-p2-how-to-use.md
source_hash: "d15c22a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1908 yılında Dublin'deki bir bira fabrikasında çalışan bir kimyager, iki uyku ilacını denemiş on hastayla ilgili bir çalışma yayımladı. İlaçlardan birinde hastalar ortalama olarak ötekine göre 1.58 saat daha fazla uyudu ve on farkın örneklem standart sapması 1.23 saat çıktı. Fark gerçek miydi, yoksa şans mıydı? On sayıyla P1'deki normal yaklaşım yeterince iyi değildir. Kimyager W. S. Gosset, bu sorunun gerektirdiği dağılımı buldu. Olasılık bir modelden başlar ve verinin nasıl görüneceğini hesaplar. İstatistik ters yönde gider: veriden başlar ve modelin ne olabileceğini sorar. Bu kitap, bu adımı güvenilir kılan teoremleri ve onlardan çıkan yöntemleri verir. @fig:p2-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:p2-chapter-graph {fig=p2-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, dört kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir bant olarak çizilmiştir. Bir kesimden ötekine giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Kesim II'yi Kesim III ve IV kullanır, Kesim III'ü de Kesim IV kullanır.
:::

## Neden okumalı

Bir şeyi ölçen her bilim istatistik kullanır. Bir klinik deney, bir seçim öncesi anket, bir fabrikada yeni bir parçanın testi ve makine öğrenmesinde bir modelin eğitimi aynı soruları sorar. Bilinmeyen bir sayı için iyi bir tahmin nedir? Tahmin gerçek değerden ne kadar uzak olabilir? Veriler bir iddiayla uyuşuyor mu, yoksa iddiaya karşı mı konuşuyor? Bu kitap bu soruları ispatlarla yanıtlar ve her yanıtın gerçek veride nasıl hesaplandığını gösterir.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- bir örneklemi sıra istatistikleri, kantilleri, ampirik dağılım fonksiyonu ve çekirdek yoğunluk kestirimi ile betimlemek ve Glivenko-Cantelli teoremini ispatlamak;
- ki-kare, $t$ ve $F$ dağılımlarını türetmek ve normal bir örneklemin ortalamasıyla varyansının bağımsız olduğunu ispatlamak;
- büyük örneklemlerin istatistikleri için Slutsky teoremini ve delta yöntemini kullanmak;
- bir kestiriciyi yanlılığı, varyansı, hata kareler ortalaması ve tutarlılığı ile değerlendirmek ve yeterli bir istatistikle iyileştirmek;
- en çok olabilirlik kestiricilerini hesaplamak, Cramér-Rao alt sınırını ispatlamak ve en çok olabilirlik kestiricisinin normal yaklaşımını kullanmak;
- pivotlardan, olabilirlikten ve bir oran için güven aralıkları kurmak ve kapsamalarının ne anlama geldiğini söylemek;
- testler tasarlamak, Neyman-Pearson lemmasını ispatlamak, p-değerlerini ve gücü hesaplamak ve bir p-değerinin ne anlama gelmediğini söylemek;
- eşlenik bir önseli sonsala dönüştürmek ve sonsal ortalamaları, inanılır aralıkları ve öngörü dağılımlarını hesaplamak;
- parametrik bir modele güvenmediğinizde rank testlerini, permütasyon testlerini ve bootstrap'ı kullanmak ve bootstrap'ın ne zaman başarısız olduğunu bilmek;
- doğrusal bir modeli en küçük kareler ile uydurmak, artıklar ve şapka matrisi ile kontrol etmek ve varyans analizi yapmak;
- Gauss-Markov teoremini ve Cochran teoremini ispatlamak ve bunlardan doğrusal bir hipotezin kesin $F$ testini elde etmek.

## Bu kitap kimler için

Kitap, P1 Olasılık, N2 Çok Değişkenli Analiz ve A2 İleri Doğrusal Cebir kitaplarını bitirmiş, üniversitenin ikinci yılındaki öğrenciler içindir. Kendi başına öğrenen ve istatistik yöntemlerinin neden işe yaradığını bilmek isteyen yetişkinler için de yazılmıştır. S22 İstatistik'in ilk fikirlerini bilen okurlar bu fikirlerle burada ispatlarıyla yeniden karşılaşacak. P7 Matematiksel İstatistik bu kitaptan başlar, istatistik ve veriden öğrenme üzerine sonraki kitaplar da öyle.

P1'den Bölüm 3-11 gerekir: rastgele değişkenler, beklenen değer ve varyans, klasik dağılımlar, ortak dağılımlar, koşullu beklenen değer, üreten fonksiyonlar, büyük sayılar yasaları ve merkezî limit teoremi. A1'den Bölüm 10-12 gerekir: izdüşümler, en küçük kareler, spektral teorem ve pozitif tanımlı matrisler. A2'den Bölüm 9'daki pozitif operatörler ve onların karekökleri gerekir. N2'den Hesse matrisi, Bölüm 7'deki kritik noktalar ve Bölüm 11'deki katlı integralde değişken değiştirme gerekir. Önce @sec:p2-are-you-ready kısmındaki testi çözün. Yaklaşık 45 dakika sürer. Her yanıt, o beceriyi öğreten P1, A1, A2, N1 ya da N2 kısmının adını verir; böylece yanlış bir yanıt, başlamadan önce ne okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım bir veri kümesi ya da bir resimle başlar, sonra tanımlar, tam ispatlı teoremler ve sayılı örnekler verir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır ve bu hataların birçoğu yayımlanmış çalışmalarda da yapılmıştır.
5. Algoritmalar. Birçok kısım, Go dilinde yazılmış bir programla birlikte bir algoritma verir. Programlar, kitabın kaynağındaki `examples/P2` klasöründedir ve onları kontrol eden testlerle birlikte gelir. Programlar $t$, ki-kare ve $F$ dağılımlarını hesaplar, modelleri en çok olabilirlik ve en küçük kareler ile uydurur, rank testlerini, permütasyon testlerini ve bootstrap'ı çalıştırır.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, yanıtları bölümün sonundadır.
7. Notlar: fikirlerin tarihçesi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan alınmıştır. Her alıştırmanın bölüm sonunda bir çözümü ya da ipucu vardır. Her bölümde ayrıca (Hesaplayın) ile işaretlenmiş ve bir program isteyen bir alıştırma bulunur.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitaptaki teoremlerin birçoğu, serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.

## Nasıl okunur

İspatlar bu kitabın yarısıdır, veriler öbür yarısıdır. Her ispatı elinizde kalemle okuyun. Bir ispatı okumadan önce birkaç dakika fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Her yöntemi küçük veri kümelerinde elle deneyin. Üç ya da dört sayılık bir örneklem fikirlerin çoğunu gösterir: bütün yeniden örneklemlerini, bütün permütasyonlarını ve bütün ranklarını listeleyebilirsiniz. Sonra yöntemi büyük bir örneklemde bir programla çalıştırın ve yanıtı teoremle karşılaştırın. Bir simülasyon teoremi ispatlamaz, ama yanlış bir teoremi çabuk bulur.

Kitabın veri kümeleri iki türlüdür. Gosset'in uyku verileri ve at tepmesiyle ölen askerlerin sayıları gibi gerçek veriler, adı verilen kaynaktan kopyalanmıştır. Simülasyon verileri sabit bir tohumla bir programdan gelir, böylece onları yeniden üretebilirsiniz. Metin, her veri kümesinin hangi türden olduğunu söyler.

## Gösterim

$X_1, \dots, X_n$ bir örneklemdir: hepsinin dağılımı aynı olan bağımsız rastgele değişkenler. Küçük harfli $x_1, \dots, x_n$ gözlenen değerlerdir. Büyük harfler rastgeledir, küçük harfler verilerdir ve kitap bu kurala uyar. $\bar X_n$ örneklem ortalaması, $S_n^2 = \frac{1}{n-1} \sum_i (X_i - \bar X_n)^2$ örneklem varyansıdır. $X_{(1)} \le \dots \le X_{(n)}$ sıra istatistikleridir ve $F_n$ ampirik dağılım fonksiyonudur.

İstatistiksel model, $\{P_\theta : \theta \in \Theta\}$ biçiminde bir dağılımlar ailesidir. $E_\theta$ ve $\operatorname{Var}_\theta$, $P_\theta$ altındaki ortalama ve varyanstır. $\theta$ için bir kestirici $\hat\theta$ ya da $\hat\theta_n$ ile yazılır. $L_n(\theta)$ olabilirlik fonksiyonu, $\ell_n(\theta) = \ln L_n(\theta)$ ve $I(\theta)$ tek bir gözlemin Fisher bilgisidir. $z_\alpha$ standart normal dağılımın üst $\alpha$ noktasıdır, yani $\Phi(z_\alpha) = 1 - \alpha$. Aynı biçimde $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ ve $F_{m,n,\alpha}$ sırasıyla $t$, ki-kare ve $F$ dağılımlarının üst $\alpha$ noktalarıdır. $N_p(\mu, \Sigma)$, $\mathbb{R}^p$ üzerinde ortalaması $\mu$ ve kovaryans matrisi $\Sigma$ olan normal dağılımdır.

Doğrusal bir modelde $X$, $n \times p$ boyutlu tasarım matrisidir, $\beta$ katsayı vektörüdür ve $H = X(X^\top X)^{-1} X^\top$ şapka matrisidir. $\hat Y = HY$ uyum değerleri, $e = Y - \hat Y$ artıklardır; $\mathrm{RSS} = \|e\|^2$ ve $s^2 = \mathrm{RSS}/(n - p)$ olarak tanımlanır. Bölüm 7'de $\pi(\theta)$ bir önsel, $\pi(\theta \mid x)$ bir sonsaldır. “P1, Kısım 11.7” gibi bir gönderme, P1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ve 2, örneklemlerle ilgilidir. Bölüm 1 bir örneklemi sayılarla ve resimlerle betimler ve ampirik dağılım fonksiyonunun gerçek dağılım fonksiyonuna yakınsadığını ispatlar. Bölüm 2 normal bir örneklemin istatistiklerinin dağılımlarını, yani ki-kare, $t$ ve $F$ dağılımlarını bulur ve büyük örneklemler için araçları verir. Kesim II, Bölüm 3 ile 5 arası, kestirimle ilgilidir: bir kestiriciyi iyi yapan nedir, en çok olabilirlik yöntemi ve güven aralıkları. Kesim III, Bölüm 6 ile 9 arası, çıkarımla ilgilidir: testler ve p-değerleri, Bayes çıkarımı, rank ve permütasyon testleri ve bootstrap. Kesim IV, Bölüm 10 ile 12 arası, doğrusal modellerle ilgilidir: en küçük kareler regresyonu, varyans analizi ve Gauss-Markov ile Cochran teoremlerini içeren normal doğrusal model.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Bir dönemlik çekirdek yol: Bölüm 1 ile 6 arası ve Bölüm 10.
- Veri analizi yolu: Bölüm 1, 2, 3, 5, 6, 9 ve 10. Kısım 5.5 ve 5.6 Bölüm 4'ü kullanır, bu yüzden bu yolda onları atlayın.
- Bayesçi yol: Bölüm 1 ile 4 arası ve Bölüm 7.
- Dağılımdan bağımsız yol: Bölüm 1, Kısım 6.1 ve 6.2 ve Bölüm 8 ve 9.
- Doğrusal modeller yolu: Bölüm 2 ve Bölüm 10 ile 12 arası.
- P7 Matematiksel İstatistik'e giden yol: Bölüm 2 ile 7 arası ve Bölüm 12.
