---
title: Notlar
source: content/C3-numerical-linear-algebra/13-preconditioning/notes.md
source_hash: "be156a07"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. van der Sluis, 1969'da köşegen ölçeklemenin neredeyse en iyi olduğunu ispatladı [@vandersluis1969]. J. A. Meijerink ve H. A. van der Vorst, 1977'de M-matrislerin eksik ayrışımlarının var olduğunu ispatladı. IC(0) ile yaptıkları CG testleri, CG'yi yinelemeli bir yöntem olarak yeniden gündeme getirdi [@meijerink1977]. I. Gustafsson, 1978'de değiştirilmiş eksik Cholesky ayrışımını ortaya koydu ve $h^{-1}$ mertebesini ispatladı. Bunu yaparken Dupont, Kendall ve Rachford'un (1968) köşegen telafisinden yararlandı [@gustafsson1978; @dupont1968]. O. Axelsson'ın kitabı, matris parçalanışlarının ve eksik ayrışımların teorisini bir araya getirdi [@axelsson1994].

Y. Saad, 1993'te esnek GMRES yöntemini ortaya koydu [@saad1993]. Kitabı ILUT'a ve dolgu düzeylerine standart biçimlerini verdi [@saad2003]. M. J. Grote ve T. Huckle, 1997'de uyarlanabilir desenlerle seyrek yaklaşık tersleri kullanışlı hâle getirdi [@grote1997]. M. F. Murphy, G. H. Golub ve A. J. Wathen, 2000'de @thm:pcd-saddle-three içindeki üç özdeğeri buldu [@murphy2000]. M. Benzi 2002'de bu alanı derledi [@benzi2002]. Benzi, Golub ve J. Liesen ise 2005'te eyer noktası problemlerini derledi [@benzigolubliesen2005].

## Buradan nereye

C10 Sayısal KDD, bu bölümün adını andığı ön koşullandırıcıları kurar: $h$'ye bağlı olmayan bir $\kappa$ veren çok ızgaralı yöntem ve kaba uzaylı bölge ayrıştırma. Orada @thm:pcd-equivalence içindeki spektral denklik, sonlu eleman matrisleri için kuadratik formlarının karşılaştırılmasıyla ispatlanır. C4 Optimizasyon'da ön koşullandırılmış CG, büyük problemlerin Newton sistemlerini çözer. @sec:pcd-saddle kısmındaki eyer noktası sistemleri ise eşitlik kısıtlı kuadratik programların optimallik koşullarıdır.

## Başka kitaplar

Saad [@saad2003], eksik ayrışımları ve Krylov yöntemlerini ön koşullandırılmış biçimleriyle ayrıntılı olarak verir. Axelsson [@axelsson1994], MIC ve SSOR için sınırları ispatlar. Greenbaum [@greenbaum1997], ön koşullandırıcıları Krylov yöntemlerinin teorisi içinde ele alır. Varga [@varga2000] ise M-matrislerin ve düzenli parçalanışların teorisini verir. Golub ve Van Loan [@golubvanloan2013], birçok kaynak göstererek kısa bir anlatım sunar.
