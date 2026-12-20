---
title: Notlar
source: content/C3-numerical-linear-algebra/02-backward-stability/notes.md
source_hash: "88df9ad3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Wilkinson, geri hata analizini sayısal doğrusal cebirin standart aracı hâline getirdi. Matrislerin tersini almaya dair makalesi [@wilkinson1961], pivotlamalı yok etmenin yakın bir sistemi çözdüğünü gösterdi. 1963 tarihli kitabı [@wilkinson1963] aynı işi temel işlemler için yaptı. Bunu @eq:bks-model modeliyle ve @lem:bks-gamma-rules içinde toplanan sınırlarla yaptı. W. Givens, özdeğer problemleri için ters hata fikrini birkaç yıl önce kullanmıştı ama Wilkinson bu fikri bir yönteme dönüştürdü.

W. Oettli ve W. Prager, bir yaklaşık çözümün yalnızca verilen toleranslar içinde bilinen verilerle ne zaman uyumlu olduğunu sordu ve @thm:bks-oettli-prager sonucunu buldu [@oettli1964]. J. Rigal ve J. Gaches, norm bazındaki soruyu üç yıl sonra yanıtladı [@rigal1967]. Her iki makale de ölçüm hataları olan veriler için yazılmıştı. Bu sonuçların hesaplanmış çözümleri sınamak için kullanılması daha sonra geldi.

B. Welford, varyans için güncelleme yöntemini kısa bir notta verdi [@welford1962]. T. Chan, G. Golub ve R. LeVeque varyans algoritmalarını karşılaştırdı, @eq:bks-variance-kappa koşul sayısını tanımladı ve düzeltilmiş iki geçişli algoritmayı önerdi [@chan1983]. V. Strassen yöntemini 1969'da yayımladı [@strassen1969]. Yöntemin hata analizi daha sonra, diğerlerinin yanı sıra R. Brent ve W. Miller tarafından yapıldı. @prop:bks-strassen ise Higham'ın kitabındaki biçimdir.

W. Kahan'ın baş mimar olduğu 1985 tarihli IEEE standardı, ikili biçimleri ve eşitlikte çifte giden en yakına yuvarlamayı belirledi. 2008 tarihli gözden geçirmesi FMA'yı ve yarım duyarlık biçimini ekledi. 2019 sürümü ise güncel olandır [@ieee2019]. Bfloat16 makine öğrenmesi donanımından geldi. N. Higham ve T. Mary, @prop:bks-probabilistic içindeki olasılıksal sınırları ispatladı [@highammary2019]. Stokastik yuvarlama 1950'lere dayanır. Sinir ağlarının düşük duyarlıkla eğitilmesi buna olan ilgiyi yeniledi ve M. Connolly, N. Higham ve T. Mary onun olasılıksal hata analizini verdi [@connollyhighammary2021].

## Buradan nereye

Bölüm 3, bu bölümün araçlarını Gauss yok etmesine uygular: LU'nun geri hatası büyüme çarpanına bağlıdır ve karma duyarlıkta yinelemeli iyileştirme, @fig:bks-oettli-prager ile gösterildiği gibi bileşen bazında geri hatayı azaltır. Bölüm 4, Householder QR'ın norm bazında geriye doğru kararlı olduğunu, normal denklemler yönteminin ise olmadığını ispatlar. Bölüm 6 ve 7, @exr:bks-eigen-backward içindeki gibi özdeğerlerin geri hatalarını artıkla ölçer.

Bölüm 9 ile 13 arasındaki yinelemeli yöntemler, bir geri hata küçük olduğunda durur. $\lVert r \rVert \le \mathrm{tol} \, (\lVert A \rVert \, \lVert x \rVert + \lVert b \rVert)$ testi, kılık değiştirmiş @thm:bks-rigal-gaches sonucudur. Yürüyen hata sınırları, yinelemeli çözücülerin hata kestirimlerinde yeniden karşımıza çıkar.

## Başka kitaplar

N. Higham [@higham2002, Bölüm 1 ile 4 arası, 7 ve 8] bu bölüm için standart kaynaktır: model, $\gamma_n$ sabitleri, toplamlar ve iç çarpımlar, doğrusal sistemlerin ve üçgen sistemlerin geri hataları. Kitabının Bölüm 23'ü Strassen yöntemini ele alır. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 2] kayan nokta modelini ve matris çarpımının hatasını kısa biçimde verir. L. Trefethen ve D. Bau [@trefethenbau1997, Ders 13 ile 15 arası ve 17], kararlılığı ve geriye doğru kararlılığı $O(\epsilon_{\text{machine}})$ gösterimiyle tanımlar ve Ders 17 geriye doğru yerine koymanın geriye doğru kararlılığını ispatlar.
