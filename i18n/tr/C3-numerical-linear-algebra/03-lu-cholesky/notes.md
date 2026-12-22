---
title: Notlar
source: content/C3-numerical-linear-algebra/03-lu-cholesky/notes.md
source_hash: "8f43555d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Fransız subay ve jeodezici A.-L. Cholesky, harita ölçümü dengelemesindeki normal denklemler için yöntemini buldu. E. Benoit bu yöntemi 1924'te, Cholesky'nin Birinci Dünya Savaşı'nda ölümünden sonra yayımladı [@benoit1924]. A. Turing 1948'de yok etmeyi üçgen matrislere bir ayrışım olarak tanımladı ve yuvarlama hatalarını inceledi [@turing1948]. J. Wilkinson, büyüme çarpanıyla yok etmenin geri hata sınırını ispatladı, tam pivotlama için @eq:luc-complete-bound sınırını verdi ve kısmi pivotlamada $2^{n - 1}$ sınırının keskin olduğunu göstermek için $W_n$ matrisini kullandı [@wilkinson1961].

Gerçek matrisler için tam pivotlamada $\rho_n \le n$ olduğu sanılıyordu. N. Gould, sayısal eniyileme ile 13. mertebeden bir karşı örnek buldu [@gould1991]. A. Edelman verilerde küçük bir değişiklik yaptıktan sonra bu örneği kesin aritmetikte doğruladı [@edelman1992]. Kale pivotlama için sınır 1997'de ispatlandı [@foster1997]. L. Trefethen ve R. Schreiber rastgele matrislerin büyümesini ölçtü ve $n^{2/3}$ ile $n^{1/2}$ hızlarını buldu [@trefethenschreiber1990].

J. Bunch ve B. Parlett, 1971'de bütün etkin bloğu tarayarak 2. mertebeden pivotlar kullandı [@bunchparlett1971]. J. Bunch ve L. Kaufman taramayı iki sütuna indirdi ve @eq:luc-alpha içindeki $\alpha$ sabitini kullandı [@bunch1977]. C. Ashcraft, R. Grimes ve J. Lewis, Bunch-Kaufman pivotlamada $L$ çarpanının sınırsız olabileceğini gösterdi ve sınırlı türevler önerdi. LAPACK şimdi özgün türün yanında bir kale türü de sunuyor [@ashcraft1998].

1\. düzey BLAS 1979'da [@lawson1979], 2. düzey BLAS 1988'de [@dongarra1988], 3. düzey BLAS ise 1990'da [@dongarra1990] ortaya çıktı. LAPACK, 3. düzey işlemler üzerine kuruldu ve bloklu LU algoritması @sec:luc-lu içindeki algoritmadır. W. Hager, @sec:luc-estimate içindeki kestirimi 1984'te önerdi [@hager1984]. N. Higham onu LAPACK'ın kullandığı koda dönüştürdü [@higham1988]. C. Moler, artığı genişletilmiş duyarlıkta hesaplayan yinelemeli iyileştirmeyi analiz etti [@moler1967]. E. Carson ve N. Higham, üç duyarlıklı analizi verdi. Bu analiz, çarpanları yarım duyarlıkta olan iyileştirmeyi uygulanabilir kıldı [@carsonhigham2018].

## Buradan nereye

Bölüm 4, yok etmenin yerine büyüme çarpanı olmayan ortogonal dönüşümleri koyar. Maliyet iki katına çıkar. Bölüm 11, @sec:luc-refinement içindeki hikâyeyi tamamlar: düşük duyarlıklı çarpanlarla ön koşullandırılmış GMRES, $u_f \kappa(A) > 1$ olan matrisler için düzeltme denklemini çözer. Bölüm 13, tamamlanmamış LU ve tamamlanmamış Cholesky çarpanlarını ön koşullandırıcı olarak kullanır. @sec:luc-schur içindeki Schur tümleyenleri de bu tür çarpanların ne zaman var olduğunu söyler.

## Başka kitaplar

N. Higham [@higham2002, Bölüm 9 ile 12 arası ve Bölüm 15] bu bölümü eksiksiz işler: LU ve büyüme çarpanları, Cholesky ve simetrik belirsiz durum, yinelemeli iyileştirme ve koşul kestirimi. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 3 ve 4] döngü sıralarını, bloklu algoritmaları ve simetrik ayrışımları maliyetleriyle birlikte verir. L. Trefethen ve D. Bau [@trefethenbau1997, Ders 20 ile 23 arası], @fig:luc-growth-random içindeki rastgele büyümeyle birlikte LU'yu, pivotlamayı, yok etmenin kararlılığını ve Cholesky'yi kısaca anlatır.
