---
title: Notlar
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/notes.md
source_hash: "1386cd6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

QR algoritması 1960 dolaylarında iki kez bulundu. J. Francis onu, ikincisinde gerçek matrisler için çift kaydırma da bulunan iki makalede yayımladı [@francis1961; @francis1962]; V. Kublanovskaya da aynı yinelemeyi Leningrad'da buldu [@kublanovskaya1962]. Algoritma, H. Rutishauser'in LR algoritmasından doğdu. LR algoritması ortogonal çarpanlar yerine üçgen çarpanlar kullanıyordu ve daha az kararlıydı. C. Lanczos kendi yöntemini 1950'de [@lanczos1950], W. Arnoldi ise kendininkini 1951'de [@arnoldi1951] anlattı. M. Hestenes ve E. Stiefel eşlenik gradyan yöntemini 1952'de yayımladı [@hestenes1952]. Bu üç yöntem önce $n$ adımda biten doğrudan yöntemler olarak görüldü ve yuvarlama onları bozuyor gibi göründü. Ancak 1970 dolaylarında C. Paige, Lanczos yönteminin bir yineleme olarak iyi çalıştığını, J. Reid de eşlenik gradyan yönteminin büyük seyrek sistemlerde iyi çalıştığını gösterdi.

Yuvarlama hatalarının çözümlemesini J. Wilkinson kurdu. 1961 tarihli makalesi [@wilkinson1961] yok etmenin geri hata çözümlemesini ve büyüme çarpanının rolünü verdi. Kitapları [@wilkinson1963; @wilkinson1965] bu yöntemi standart hâle getirdi. Düşük ranklı yaklaşım için rastgele yöntemler çok daha sonra geldi; N. Halko, P.-G. Martinsson ve J. Tropp'un derlemesi [@halko2011] teoriyi ve uygulamayı bir araya topladı.

## Buradan nereye

Bu bölümün yöntemleri, LAPACK ve ARPACK gibi kütüphanelerin ve bilimsel hesaplama için kullanılan her sistemdeki doğrusal cebirin çekirdeğidir. Sayısal analizde ön koşullandırma, @eq:nla-cg-bound hızlı yakınsama versin diye $Ax = b$ sistemini koşul sayısı daha küçük olan bir sisteme dönüştürür. GMRES, simetrik olmayan matrisler için eşlenik gradyan yönteminin Arnoldi benzeridir. Ortogonalliğin kaybolduğu ve Ritz değerlerinin tekrarlandığı kayan noktalı aritmetikte Lanczos yönteminin çözümlemesi başlı başına bir alandır. Matrislerin rastgele eskizleri artık veri biliminin ve makine öğrenmesinin standart araçlarıdır. Hikâyeyi sürdüren bu el kitabının ciltlerini @sec:nla-next sayar.

## Başka kitaplar

L. Trefethen ve D. Bau [@trefethenbau1997] bu bölümün tamamını kırk kısa derste işler ve bu bölümün sırası onların sırasını izler. G. Golub ve C. Van Loan [@golubvanloan2013] algoritmalar için standart başvuru kaynağıdır. N. Higham [@higham2002] yuvarlama hataları ve kararlılık için başvuru kaynağıdır.
