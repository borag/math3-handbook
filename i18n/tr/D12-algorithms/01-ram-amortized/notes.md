---
title: Notlar
source: content/D12-algorithms/01-ram-amortized/notes.md
source_hash: "86d7fa2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

C. A. R. Hoare 1969'da programlar hakkındaki ispatlar için bir kural kümesi verdi [@hoare1969]. Onun döngü kuralı, @sec:amz-invariants içindeki yöntemdir: gövdenin doğru bıraktığı bir iddia, döngü bittiğinde, döngü koşulunun değillemesiyle birlikte geçerlidir. Bu kural yalnızca kısmi doğruluğu, yani döngünün durması hâlindeki sonucu ispatlar. Sonlanma için ayrı bir argüman gerekir.

E. W. Dijkstra, 1976 tarihli *A Discipline of Programming* kitabında programları ispatlarıyla birlikte geliştirdi [@dijkstra1976]. Onun döngülerinde bir değişmez ve her geçişte küçülen bir tam sayı fonksiyonu bulunur. Bu bölümün diliyle bu fonksiyon bir döngü varyantıdır. Kitabın Bölüm 14'ü, @alg:amz-dutch-flag ile çözülen Hollanda bayrağı problemidir.

S. A. Cook ve R. A. Reckhow 1973'te rastgele erişimli makineyi ve hesaplarının maliyetini tanımladı [@cook1973]. Hem her işlem için 1 maliyeti hem de sayıların uzunluğuyla büyüyen bir maliyeti incelediler. @def:amz-word-ram ile verilen kelime RAM bu ikisinin arasında yer alır: maliyet birimdir, ama yalnızca $w$ bitlik sayılar için.

R. E. Tarjan 1985'te amortize analize adını verdi ve onun iki görünümünü anlattı [@tarjan1985]. Bankacının görünümü, @sec:amz-accounting içindeki gibi yapının içinde kredi saklar. Fizikçinin görünümü ise @sec:amz-potential içindeki gibi bir potansiyel kullanır. @exr:amz-splay-path ile bunların aynı sınırları ispatladığını görebilirsiniz. Tarjan yöntemi kendini ayarlayan yapılar için geliştirdi. @exr:amz-splay-path içindeki splay ağaçları bunlara örnektir: tek tek işlemleri yavaş olabilir ama işlem dizileri hızlıdır.

D. E. Knuth, *The Art of Computer Programming* kitabının ilk cildinde en büyük değeri arama işlemini çözümledi [@knuth1968, Kısım 1.2.10]. Mevcut en büyük değerin ortalamada $H_n - 1$ kez değiştiğini buldu. Bu sayı, @thm:amz-records içindeki rekor sayısından ilk rekorun çıkarılmış hâlidir. 1976'da D1'in kullandığı $\Omega$ ve $\Theta$ anlamlarını önerdi [@knuth1976]. @exr:amz-knuth-omega bunları $\Omega$'nın daha eski anlamıyla karşılaştırır.

## Buradan nereye

Bölüm 2 karşılaştırmaları sayar, sıralamanın alt sınırı için $\log_2 n! = n \log_2 n - \Theta(n)$ eşitliğini kullanır ve hızlı sıralamanın beklenen maliyetini gösterge değişkenleriyle hesaplar. Bölüm 3 büyük sayıları @sec:amz-ram içindeki bit modelinde çarpar. Potansiyel yöntemi, Bölüm 4'te büyüyen yığınlar ve özet tabloları için, Bölüm 5'te ters Ackermann sınırlı birleştir-bul yapısı için, Bölüm 10'da da bir dizginin önek fonksiyonu için yeniden karşımıza çıkar. Beklenen değer ve gösterge değişkenleri P1'in Bölüm 4 ve 5'inde işlenir.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022], döngü değişmezlerini ve RAM'i Bölüm 2'de, işe alım problemini ve gösterge değişkenlerini Bölüm 5'te, amortize analizin üç yöntemini de Bölüm 16'da ele alır. Örnekleri ikili sayaç, multipop işlemli yığıt ve dinamik tablodur. Knuth [@knuth1968, Kısım 1.2.10] bir algoritmayı bütün ayrıntılarıyla çözümler. Maliyetinin ortalamasını, varyansını ve uç durumlarını verir.
