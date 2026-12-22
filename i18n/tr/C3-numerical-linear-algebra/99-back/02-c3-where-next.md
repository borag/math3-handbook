---
title: Sonraki adım
source: content/C3-numerical-linear-algebra/99-back/02-c3-where-next.md
source_hash: "21b8c25f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir vektörün, bir matrisin ve bir hatanın büyüklüğünü ölçebilir, bir problemin koşul sayısını bulabilir ve geriye doğru kararlı bir algoritmayı kararsız olandan ayırabilirsiniz. Bir doğrusal denklem sistemini LU ya da Cholesky ile, bir en küçük kareler problemini QR ile, kötü konulmuş bir problemi de tekil değer ayrışımı ve Tikhonov düzenlileştirmesi ile çözebilirsiniz. Matris değiştiğinde bir özdeğerin ne kadar kayabileceğini sınırlayabilirsiniz ve QR algoritmasının yoğun bir matrisin bütün özdeğerlerini nasıl bulduğunu bilirsiniz. Seyrek bir matrisi saklayabilir, çarpanları seyrek kalacak biçimde sıralayabilir ve büyük bir seyrek sistemi bir yinelemeyle çözebilirsiniz: klasik bir yöntemle, GMRES ile ya da ön koşullandırıcılı eşlenik gradyan yöntemiyle. Eşlenik gradyan yönteminin sınırını Chebyshev polinomlarıyla ispatlayabilir ve onunla adım sayısını önceden kestirebilirsiniz. Bu beceriler birkaç yol açar.

## C10 Sayısal KDD

Bölüm 8, 9, 12 ve 13'ün model problemi, kare bir ızgara üzerindeki ayrık Laplasyendir. C10, sonlu farklar, sonlu elemanlar ve spektral yöntemlerle birçok kısmi diferansiyel denklemden böyle sistemler kurar ve çözümlerinin denklemin çözümüne yakınsadığını ispatlar. Ayrık sistemi ele alan bölümü, bu sistemleri eşlenik gradyan yöntemi ve çok ızgaralı yöntemle çözer. Çok ızgaralı yöntem bu kitabın Bölüm 9 ve 13'ünde anılır ve ızgaranın boyutuyla büyümeyen bir adım sayısı verir. Bölüm 13'ün eyer noktası sistemleri C10'da karma sonlu eleman yöntemleri olarak geri gelir. C10 için bu kitabın yanında N11 Eliptik Denklemler de gerekir.

## C5 Veri Analizi

Bir veri tablosu bir matristir ve C5'in yöntemleri, bu kitabın ayrışımlarının ona uygulanmasıdır. En küçük kareler regresyonu Bölüm 4'tür. Temel bileşen analizi, Bölüm 5'teki kesik tekil değer ayrışımıdır ve temeli Eckart ile Young'ın teoremidir. Ridge regresyonu, Bölüm 5'teki Tikhonov düzenlileştirmesidir. Spektral kümeleme, bir çizge Laplasyeninin özvektörlerini kullanır ve bunları Bölüm 10'daki Lanczos yöntemi bulur. C5 için bu kitabın yanında P2 İstatistik, C4 Optimizasyon ve D3 Çizge Teorisi de gerekir.

## C6 Sinyal İşleme

Bir filtre, yapısı olan bir matristir: bir Toeplitz matrisi ya da hızlı Fourier dönüşümünün köşegenleştirdiği bir dolaşımlı matris. C6 bu yapıları kullanarak bir filtreyi $O(n \log n)$ işlemle uygular. Filtre tasarlamak ve gürültüyü gidermek için Bölüm 4 ve 5'teki en küçük kareleri ve tekil değer ayrışımını kullanır. Dönüm noktası olan, seyrek bir vektörün $\ell_1$ minimizasyonuyla kesin olarak geri elde edilmesi, satırlardan çok daha fazla sütunu olan bir matrisin tekil değerlerini ve Bölüm 5'in sınırlarını gerektirir. C6 dördüncü yılın kitabıdır ve bu kitabın yanında N8 Fourier Analizi, P1 Olasılık ve C4 Optimizasyon da gerekir.

## C26 Rastgele Sayısal Doğrusal Cebir

Bölüm 5, A2, Kısım 14.5'teki rastgele tekil değer ayrışımını ifade eder ve Bölüm 10, bir blok yöntemin kullandığı Krylov alt uzaylarını kurar. C26, büyük bir matrisin rastgele bir taslağının neden ihtiyaç duyduğumuz bilgiyi koruduğunu ispatlar. Rastgele görüntü kümesi bulucu için Halko, Martinsson ve Tropp'un sınırını ispatlar, en küçük kareler problemlerini QR'den daha hızlı çözmek için alt uzay gömmelerini kullanır ve Laplasyen sistemleri için hızlı çözücüleri verir. Bir araştırma cildidir ve bu kitabın yanında P8 Yüksek Boyutlu Olasılık da gerekir.

## Bu kitabın yanında

C4 Optimizasyon aynı yılın kitabıdır. C4'teki Newton yöntemi ve iç nokta yöntemleri her adımda bir doğrusal denklem sistemi çözer, çoğu kez pozitif tanımlı bir sistemi ya da bir eyer noktası sistemini. Bunun için Bölüm 3, 12 ve 13'ün yöntemlerini kullanırlar. Eşlenik gradyan yönteminin sınırı ve C4'teki Nesterov yönteminin hızı, koşul sayısı $\kappa$'ya aynı biçimde bağlıdır. İkisinde de adım sayısı $\kappa$ gibi değil, $\sqrt{\kappa}$ gibi büyür. D3 Çizge Teorisi, Bölüm 8'in seyrek bir matrisin deseninden çizdiği çizgeler gibi çizgeleri inceler. Çizgeler ve matrisler üzerine olan bölümü, model problemin matrisinin yakın bir akrabası olan çizge Laplasyeninin özdeğerlerini sınırlar.
