---
title: Notlar
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/notes.md
source_hash: "7350a86c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

M. R. Hestenes ve E. Stiefel, CG yöntemini 1952'de yayımladı [@hestenes1952]. Yayında enerji normunun minimumu, sonlu adımda sonlanma ve @exr:cgm-hestenes alıştırmasındaki 2-normunun azalması vardı. Aynı yıl C. Lanczos [@lanczos1952], 1950 tarihli makalesindeki [@lanczos1950] süreçle doğrusal denklem sistemlerini çözdü. @thm:cgm-lanczos-cg, iki yöntemin aynı yöntem olduğunu söyler. Polinomların kökeni P. L. Chebyshev'e uzanır [@chebyshev1854]. S. Kaniel [@kaniel1966] ve J. W. Daniel [@daniel1967], 1960'larda @cor:cgm-kappa-bound sonucundaki sınırı ispatladı.

Yirmi yıl boyunca CG, kayan noktada başarısız olan bir doğrudan yöntem olarak görüldü. Yinelemeli bir yöntem olarak kullanımı 1970'lerde, seyrek matrislerle ve ön koşullandırıcılarla birlikte yaygınlaştı. C. C. Paige ve M. A. Saunders, 1975'te SYMMLQ ve MINRES yöntemlerini [@paige1975], 1982'de LSQR yöntemini [@paige1982] verdi. A. van der Sluis ve H. A. van der Vorst [@vandersluisvandervorst1986], 1986'da süperlineer yakınsamayı Ritz değerleriyle açıkladı. A. Greenbaum [@greenbaum1989], 1989'da @thm:cgm-greenbaum teoremini ispatladı. Z. Strakoš ve P. Tichý [@strakostichy2002], @thm:cgm-error-estimate teoremindeki kestirimin kayan noktada da işlediğini gösterdi. G. Meurant ve Strakoš [@meurantstrakos2006] konunun tamamını derledi.

## Buradan nereye

Bölüm 13, ön koşullandırma ile $\kappa$ sayısını değiştirir. CG pratikte böyle kullanılır. @prop:cgm-steps önermesi, ön koşullandırılmış matris için adım sayısını sayar. C4 Optimizasyon cildinde, hızlandırılmış gradyan yöntemleri pürüzsüz dışbükey fonksiyonlar için aynı $\sqrt{\kappa}$ hızına ulaşır ve doğrusal olmayan CG, yöntemi ikinci dereceden fonksiyonların ötesine taşır. C10, kısmi diferansiyel denklemlerden gelen doğrusal sistemleri çözmek için CG'yi ve çok ızgaralı yöntemleri kullanır. C26, büyük en küçük kareler problemlerini, ön koşullandırıcı olarak rastgele taslaklar kullanarak çözer.

## Başka kitaplar

Greenbaum [@greenbaum1997], bu bölümdeki sınırları ve kayan nokta sonuçlarını özenle ispatlar. Liesen ve Strakoš [@liesen2013], CG yöntemini momentler ve Gauss kuadratürü üzerinden geliştirir. Saad [@saad2003], algoritmaları pek çok çeşidiyle verir. Björck [@bjorck1996], en küçük kareler problemleri için CGLS ve LSQR yöntemlerini ele alır. Golub ve Van Loan [@golubvanloan2013] ile Trefethen ve Bau [@trefethenbau1997] daha kısa anlatımlar verir. Higham [@higham2002] ise yinelemeli yöntemlerin yuvarlama hatalarını tartışır.
