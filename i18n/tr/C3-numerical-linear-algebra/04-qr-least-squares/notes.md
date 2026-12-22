---
title: Notlar
source: content/C3-numerical-linear-algebra/04-qr-least-squares/notes.md
source_hash: "4193ba41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. Schmidt ortogonalleştirme yöntemini 1907'de, integral denklemleri üzerine bir çalışmada fonksiyonlar için verdi [@schmidt1907]. 1958'de A. Householder bir matrisi yansımalarla üçgenleştirdi [@householder1958], W. Givens ise aynı işi düzlem dönmeleriyle yaptı [@givens1958]. G. Golub, 1965'te en küçük kareler problemlerini normal denklemler olmadan çözmek için Householder yansımalarını kullandı [@golub1965b]. Aynı yıl P. Businger ve G. Golub, @sec:qrl-pivoting içindeki sütun pivotlamalı programı yayımladı [@businger1965].

Å. Björck 1967'de, değiştirilmiş Gram-Schmidt yönteminin en küçük kareler problemlerini doğru çözdüğünü gösterdi. Ancak bu yöntemde $Q$'nun ortogonalliği $\kappa$ ile orantılı olarak kaybolur [@bjorck1967]. Å. Björck ve C. Paige 1992'de bunu @thm:qrl-mgs-householder içindeki doldurulmuş matrisle açıkladı [@bjorckpaige1992]. L. Giraud, J. Langou, M. Rozložník ve J. van den Eshof klasik Gram-Schmidt için $u \kappa^{2}$ sınırını ispatladı ve iki geçişin $u$ civarında bir ortogonallik verdiğini gösterdi [@giraud2005; @giraud2005b]. P.-Å. Wedin, @thm:qrl-ls-perturbation sonucunun arkasındaki sözde tersin ve en küçük karelerin pertürbasyon teorisini verdi [@wedin1973].

C. Bischof ve C. Van Loan 1987'de bir yansıma çarpımının WY biçimini ortaya koydu [@bischofvanloan1987]. R. Schreiber ve C. Van Loan, $Y$'nin yanında yalnızca üçgen $T$'yi saklayan @eq:qrl-wy sıkıştırılmış biçimini verdi [@schreibervanloan1989]. P. Läuchli, normal denklemlerin başarısızlığını göstermek için 1961'de @exr:qrl-lauchli içindeki matrisi kullandı [@lauchli1961]. W. Kahan, @def:qrl-kahan-matrix içindeki matrisi 1966'da verdi [@kahan1966]. T. Chan, rank belirleyen QR ayrışımına 1987'de bu adı verdi [@chan1987]. M. Gu ve S. Eisenstat ise 1996'da $R_{11}^{-1} R_{12}$ için bir sınır içeren güçlü biçimi verdi [@gu1996].

## Buradan nereye

Bölüm 5, $m \gg n$ olduğunda bir QR ayrışımından sonra, $A$'yı iki yandan yansımalarla iki köşegenli biçime indirger. Bölüm 7 bir matrisi yansımalarla Hessenberg biçimine indirger ve QR algoritmasını @sec:qrl-givens içindeki dönmelerle çalıştırır: @exr:qrl-hessenberg-rq içindeki $R Q$ çarpımı, kaydırmasız bir adımdır. Bölüm 10, Krylov alt uzaylarının ortonormal tabanlarını değiştirilmiş Gram-Schmidt ile ya da iki kez çalıştırılan klasik Gram-Schmidt ile kurar ve @sec:qrl-gram-schmidt içindeki ortogonallik kaybı orada yeniden karşımıza çıkar. Bölüm 11, GMRES'in küçük Hessenberg en küçük kareler problemini her adımda tek bir yeni dönmeyle çözer.

## Başka kitaplar

N. Higham [@higham2002, Bölüm 19 ve 20] Householder QR, Givens QR ve değiştirilmiş Gram-Schmidt yöntemlerinin kararlılığını ispatlar; en küçük kareler için pertürbasyon teorisini ve yöntemleri ele alır. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 5] yansımaları, dönmeleri, WY biçimlerini, sütun pivotlamayı ve yöntemlerin maliyetlerini verir. L. Trefethen ve D. Bau [@trefethenbau1997, Ders 7 ile 11 arası ve Ders 16 ile 19 arası] kısa bir anlatım sunar. Å. Björck [@bjorck1996, Bölüm 1 ve 2] en küçük kareler problemini genişletilmiş sistemle ve değiştirilmiş Gram-Schmidt analiziyle bütün ayrıntısıyla ele alır.
