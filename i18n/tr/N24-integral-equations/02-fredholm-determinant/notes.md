---
title: Notlar
source: content/N24-integral-equations/02-fredholm-determinant/notes.md
source_hash: "1f6a6e5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ivar Fredholm 1899'da Paris'te Dirichlet problemi üzerinde çalıştı. İntegral denklemleri üzerine ilk raporunu 1900'de, teorinin tamamını 1903'te yayımladı [@fredholm1903]. $D(\lambda)$ serisini orada ortaya koydu ve onu nasıl bulduğunu söylemedi. Seri, Helge von Koch'un 1892'de sonsuz matrisler için kullandığı bir seriye benzer [@vonkoch1892]. Bunu [@bornemann2010] içindeki derlemeden alıyoruz. Fredholm'ün kestirimleri, Jacques Hadamard'ın 1893'te yayımladığı determinant eşitsizliğine ihtiyaç duyar [@hadamard1893b]. Hadamard aynı yıl, sonlu mertebeli tam fonksiyonlar üzerine teoremini, yani bu bölümün öteki aracını yayımladı [@hadamard1893].

David Hilbert bu çalışmayı 1904 ile 1910 arasında altı makaleyle sürdürdü. İlki, @sec:fdet-opening kısmındaki gibi dikdörtgen kuralıyla, seriyi sonlu matrislerin determinantlarından türetir ve yakınsaklığı ispatlar [@hilbert1904]. Köşegeninde 0 olan seri de oradadır. Torsten Carleman, $L^2$'deki çekirdekler için $\prod_j (1 - \lambda \mu_j) e^{\lambda \mu_j}$ çarpımını inceledi [@carleman1921]; bu yüzden $\det_2$ fonksiyonu sık sık ikisinin adıyla anılır. Carleman 1918'de, operatörü iz sınıfında olmayan sürekli bir çekirdek de bulmuştu [@carleman1918].

Einar Hille ve Jacob Tamarkin pürüzsüz çekirdeklerin özdeğerleri için [@hilletamarkin1931], Frank Smithies tekil değerler için sınırlar verdi [@smithies1938]. $\det(I + T)$'nin, hepsi aynı sayıyı veren birkaç tanımı vardır. Barry Simon'ın makalesi $T$'nin dış kuvvetlerinin izlerini kullanır [@simon1977], @sec:fdet-trace-class kısmı ise $\det_2$ üzerinden gider. Folkmar Bornemann, matrislerin determinantlarının iyi bir sayısal yöntem de olduğunu gösterdi [@bornemann2010].

## Buradan nereye

Bölüm 3, bir çekirdeğin tekil değerlerinin ve özdeğerlerinin büyüklüğünü inceler. Bölüm 5, @sec:fdet-alternative kısmının alternatifini potansiyel teorisinin integral denklemleri için kullanır. Bölüm 7, aynı teoremi Cauchy çekirdekli denklemler için kullanır.

@sec:fdet-trace-class kısmının kuralları Bölüm 10 ve 11'de geri gelir. Orada operatör, iki Hankel operatörünün bir çarpımı ya da büyüyen bir aralık üzerinde bir operatördür ve determinant bir parametrenin fonksiyonudur. Bölüm 12, @alg:fdet-matrix algoritmasına döner ve yakınsama hızını bulur.

## Başka kitaplar

[@lax2002], Fredholm'ün teorisini fonksiyonel analizin bir parçası olarak ele alır; iz sınıfı ve Lidskii teoremi de vardır. [@kress2014, Bölüm 2-4] içinde kompakt operatörlerin, zayıf tekilliği olan çekirdeklerin ve $C(X)$ ile $L^2(X)$'in yerine bir uzay çifti konmuş alternatifin teorisi vardır. Determinantlara ihtiyaç duymaz. [@simon2005, Bölüm 3 ve 9], $\det(I + T)$ ve $\det_2$ için başvuru eseridir. [@bornemann2010] bu bölümden sonra kolay okunur.

Mathlib'de [@mathlib2026] kompakt bir operatör `IsCompactOperator`'dır ve kompakt operatörlerin bir limiti `isCompactOperator_of_tendsto` gereğince kompakttır. Alternatif `IsCompactOperator.hasEigenvalue_or_mem_resolventSet`'tir ve `IsCompactOperator.hasEigenvalue_iff_mem_spectrum`, 0'dan farklı bir spektral değerin bir özdeğer olduğunu söyler. @lem:fdet-sylvester lemması `Matrix.det_one_sub_mul_comm`'dur, artı işareti için ise `Matrix.det_one_add_mul_comm` vardır. $\det(I + tA)$'nın $t = 0$'daki türevi `Matrix.derivative_det_one_add_X_smul`'dur ve iz, `Matrix.trace_eq_sum_roots_charpoly` gereğince özdeğerlerin toplamıdır. Bir determinantın büyüklüğü için, $n^{n/2}$ ile değil, $n!$ çarpanıyla `Matrix.det_le` vardır. Mathlib'de determinantlar için Hadamard eşitsizliği, Hilbert-Schmidt operatörleri ya da iz sınıfı operatörler, Fredholm determinantı ve $\det_2$ yoktur.
