---
title: Notlar
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/notes.md
source_hash: "c6408964"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

C. Lanczos yöntemini 1950'de yayımladı [@lanczos1950]. Yöntem simetrik ve simetrik olmayan matrisler içindi ve operatörlerin karakteristik polinomunu ve özdeğerlerini bulmanın bir yoluydu. W. E. Arnoldi [@arnoldi1951] ertesi yıl simetrik olmayan matrisler için ortogonal biçimi verdi ve birkaç adımın bazı özdeğerler için iyi yaklaşımlar verebileceğini fark etti. Yirmi yıl boyunca iki yöntem de tam $n$ mertebesinde bir üç köşegenli matrise ya da Hessenberg matrisine indirgeme olarak kullanıldı. Ortogonallik kaybı Lanczos yöntemini kararsız gösterdi. Yoğun matrislerde onların yerini Householder yansımaları aldı.

C. C. Paige bunu 1971 tarihli tezinde değiştirdi [@paige1971]. @thm:arn-paige içindeki bağıntıları ispatladı ve yöntemin, $n$. adımdan çok önce duran bir yinelemeli yöntem olarak yararlı olduğunu gösterdi. 1980'de konuya geri döndü [@paige1980] ve yakınsamış bir Ritz değerinin, ortogonallik kaybından sonra bile bir özdeğere yakın olduğunu ispatladı. S. Kaniel [@kaniel1966] 1966'da ilk yakınsama sınırlarını verdi ve Paige bunları düzeltti. Y. Saad [@saad1980] bunları diğer Ritz değerlerine ve blok yöntemlerine genişletti. B. N. Parlett ve D. S. Scott [@parlettscott1979] seçici yeniden ortogonalleştirmeyi, H. D. Simon [@simon1984] ise kısmi yeniden ortogonalleştirmeyi ortaya koydu.

G. H. Golub ve W. Kahan [@golub1965] tekil değer ayrışımı için iki köşegenleştirmeyi verdi. Bölüm 12 bunu LSQR için kullanır. D. C. Sorensen [@sorensen1992] 1992'de kapalı yeniden başlatmayı ortaya koydu ve R. B. Lehoucq ve C. Yang ile birlikte ARPACK'ı yazdı [@lehoucq1998]. G. W. Stewart [@stewart2002] on yıl sonra Krylov-Schur yöntemini önerdi.

## Buradan nereye

Arnoldi bağıntısı, Bölüm 11'deki GMRES'in temelidir. GMRES, $A x = b$ için artığı en küçük olan $\mathcal{K}_k$ vektörünü seçer. Simetrik pozitif tanımlı $A$ için Lanczos süreci, Bölüm 12'deki eşlenik gradyan yöntemidir. Golub ve Kahan'ın iki köşegenleştirmesi orada LSQR'yi verir. @thm:arn-gauss-quadrature içindeki Gauss kuralı CG için hata kestirimlerini verir ve @sec:arn-finite içindeki kayan noktalı aritmetik çözümlemesi CG'nin gecikmeli yakınsamasını açıklar. Bölüm 13, ön koşullandırıcıları seçmek ve değerlendirmek için uç özdeğerlerin Lanczos kestirimlerini kullanır.

## Başka kitaplar

Parlett [@parlett1998], simetrik problem üzerine klasik metindir ve Lanczos sürecinin kayan noktalı sayılarla tam teorisini içerir. Meurant ve Strakoš [@meurantstrakos2006], Lanczos ve CG'nin sonlu duyarlıktaki davranışını gözden geçirir. Golub ve Meurant [@golubmeurant2010], momentlerle ve Gauss kuadratürüyle olan bağı geliştirir. Golub ve Van Loan [@golubvanloan2013] ile Trefethen ve Bau [@trefethenbau1997] algoritmalarla birlikte daha kısa anlatımlar verir. ARPACK kılavuzu [@lehoucq1998], kapalı yeniden başlatılan Arnoldi yöntemini uygulamada kullanıldığı biçimiyle anlatır. Saad [@saad2003] ise Arnoldi sürecini doğrusal sistemler için Krylov yöntemleri arasına yerleştirir.
