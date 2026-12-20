---
title: Notlar
source: content/C1-numerical-analysis/08-iterative-methods/notes.md
source_hash: "8cbc621a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Doğrusal denklem sistemleri için yinelemeli yöntemler, yok etme kadar eskidir. C. G. J. Jacobi [@jacobi1845], 1845'te bir en küçük kareler probleminin normal denklemlerini, önce matrisi güçlü biçimde köşegen baskın yapan, sonra yineleyen bir yöntemle çözdü. P. L. von Seidel [@seidel1874] ise yeni değerleri hemen kullanan yöntemi 1874'te yayımladı, bu da en küçük kareler için idi. L. F. Richardson [@richardson1911], 1910'da bir taş barajdaki gerilmeler için yinelemeyi sabit bir adımla ve bir adım dizisiyle kullandı.

Elektronik bilgisayar bilinmeyenlerin sabit bir sıralanışını gerektirdi ve teori de bununla birlikte geldi. S. P. Frankel [@frankel1950] ve D. M. Young, 1950 tarihli ve 1954'te yayımlanan tezinde [@young1954], sabit çarpanlı aşırı gevşetmeyi ortaya koydu ve tutarlı sıralı matrisler için en iyi çarpanı buldu. E. Reich [@reich1949], 1949'da Gauss-Seidel yönteminin simetrik pozitif tanımlı matrisler için yakınsadığını ispatladı. A. M. Ostrowski [@ostrowski1954] bunu 1954'te SOR'a genişletti. W. Kahan [@kahan1958] ise 1958 tarihli tezinde $\rho(G_\omega) \ge \lvert \omega - 1 \rvert$ sınırını ispatladı. R. S. Varga'nın 1962 tarihli kitabı [@varga2000] bu teoriyi bir araya topladı ve negatif olmayan matrislerin Perron-Frobenius teorisi bu teorinin ana aracı oldu.

L. V. Kantorovich [@kantorovich1948], eşitsizliğini 1948'de fonksiyonel analiz ve sayısal yöntemler üzerine uzun bir makalede ispatladı ve onu en dik iniş yönteminin hızı için kullandı. M. R. Hestenes ve E. Stiefel [@hestenes1952], eşlenik gradyan yöntemini 1952'de $n$ adımda biten bir yöntem olarak yayımladı. Yuvarlama hataları sonlu bitişi bozdu ve yöntem yirmi yıl boyunca az kullanıldı. 1970'lerde J. A. Meijerink ve H. A. van der Vorst [@meijerink1977] onu eksik Cholesky ön koşullandırıcısıyla birleştirince yinelemeli bir yöntem olarak geri döndü. Y. Saad ve M. H. Schultz [@saad1986], 1986'da simetrik olmayan sistemler için GMRES'i verdi. Eşlenik gradyan yönteminin kayan noktadaki davranışını 1980'lerden itibaren A. Greenbaum, Z. Strakoš ve başkaları açıkladı [@greenbaum1997; @meurantstrakos2006].

## Buradan nereye

Model problem, kısmi diferansiyel denklemler cildinde geri döner. Orada onu $O(n)$ işlemle çözen çok ızgaralı yöntemlerle ve ızgarayı birçok işlemci arasında bölen alan ayrıştırmasıyla karşılaşırsınız. C3 cildi, Sayısal Doğrusal Cebir, Krylov yöntemlerini bütünüyle işler: GMRES'i ve normal olmayan matrisler için yakınsamasını, çift eşlenik gradyan ailesini, MINRES'i, Lanczos sürecini ve ön koşullandırıcıların analizini. Bölüm 9 aynı Krylov uzaylarını özdeğerleri bulmak için kullanır. Bölüm 12 ise kapalı yöntemlerin doğrusal sistemlerini çözer. Sistemler büyük olduğunda bunlar için ön koşullandırılmış Krylov yöntemleri standart seçimdir.

## Başka kitaplar

Saad [@saad2003], Krylov yöntemleri ve ön koşullandırıcılar üzerine standart kaynaktır. Varga [@varga2000], Jacobi, Gauss-Seidel ve SOR'un klasik teorisi için hâlâ başvuru kitabıdır. Greenbaum [@greenbaum1997], kayan noktadaki eşlenik gradyan yöntemi dahil, yakınsama teorisini işler. Meurant ve Strakoš'un derlemesi [@meurantstrakos2006] bu yönde daha da ileri gider. Trefethen ve Bau [@trefethenbau1997], Arnoldi, GMRES, Lanczos ve eşlenik gradyan yöntemlerinin kısa ve açık bir anlatımını verir. Golub ve Van Loan [@golubvanloan2013] ise algoritmaları verir.
