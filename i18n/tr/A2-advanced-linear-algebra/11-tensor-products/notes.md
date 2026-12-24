---
title: Notlar
source: content/A2-advanced-linear-algebra/11-tensor-products/notes.md
source_hash: "ea96ea6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kronecker çarpımı, kendi adından daha eskidir. J. G. Zehfuss 1858'de $\det(A \otimes B) = (\det A)^m (\det B)^n$ formülünü ispatladı. K. Hensel ise bu çarpımı, derslerinde kullanan L. Kronecker'e atfetti. H. V. Henderson, F. Pukelsheim ve S. R. Searle, adın nasıl kalıcı olduğunu anlatır [@henderson1983].

Koordinatsız, evrensel bir özellikle yapılan tanım daha sonra geldi. H. Whitney 1938'de iki değişmeli grubun tensör çarpımını, bir serbest grubun çift doğrusallık bağıntılarına göre bölüm grubu olarak tanımladı [@whitney1938]; bu, @sec:tp-construction kısmındaki yapıdır. N. Bourbaki bunu 1940'larda modüller için standart tanım yaptı ve S. Lang'ın *Algebra* kitabı onu bu biçimiyle verir [@lang2002, Bölüm XVI].

F. L. Hitchcock 1927'de, birkaç indisli bir tensörün rankını, onu veren bir toplamdaki en az çarpım sayısı olarak tanımladı [@hitchcock1927].

V. Strassen'in 1969 tarihli makalesi “Gaussian elimination is not optimal” başlığını taşır [@strassen1969]: Strassen hızlı matris çarpımıyla doğrusal denklem sistemlerini çözmeyi ve matrislerin tersini almayı da $O(n^{2.81})$ işlemle yaptı. S. Winograd 1971'de, $2 \times 2$ matrisler için yedi çarpımın gerekli olduğunu ispatladı [@winograd1971]. Bunu izleyen $\omega$ arayışı, yani D. Bini ve arkadaşlarının 1979'daki yaklaşık algoritmalarından 2024 ve 2025 sınırlarına kadar uzanan süreç [@vassilevskawilliams2024; @almanduan2025], @fig:tp-omega-bounds içindeki resmin anlattığı hikâyedir.

## Buradan nereye

Bölüm 12, dış cebiri $V \otimes \dots \otimes V$ tensör kuvvetlerinin içinde, @exr:tp-sym-alt alıştırmasındaki alterne tensörler olarak kurar ve determinantı, bir operatörün en üst dış kuvvet üzerindeki etkisi olarak verir. Bölüm 14, ızgaralardan doğan matrislerin Kronecker yapısını kullanır; @exr:tp-kronecker-eigen alıştırmasındaki Laplace matrisi bunun bir örneğidir. Halkalar üzerindeki modüllerin tensör çarpımları, yani tabanların bulunmayabildiği ve tensör çarpımının elemanları sıfıra götürebildiği durumlar, A4 ve A6'da ele alınır. @sec:tp-extension kısmındaki skalerlerin genişletilmesi, cebirsel geometrinin ve sayı teorisinin her yerde kullandığı baz değişiminin ilk örneğidir.

## Başka kitaplar

S. Roman'ın *Advanced Linear Algebra* kitabı [@roman2008, Bölüm 14], vektör uzaylarının tensör çarpımını bu bölümle aynı anlayışla, önce evrensel özellikle ele alır ve tensör cebirlerine geçer. J. M. Landsberg'in *Tensors: Geometry and Applications* kitabı [@landsberg2012], tensörlerin rankı ve sınır rankı ile matris çarpımının karmaşıklığı için başvurulacak kitaptır. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 12] sayısal hesaplamada Kronecker çarpımını ve vec özdeşliğini işler, N. Higham [@higham2002, Bölüm 23] ise hızlı matris çarpımının hatalarını çözümler.
