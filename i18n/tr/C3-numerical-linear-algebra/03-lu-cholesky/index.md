---
title: LU ayrışımı, pivotlama ve Cholesky
source: content/C3-numerical-linear-algebra/03-lu-cholesky/index.md
source_hash: "b008cf34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısmi pivotlamalı Gauss yok etmesi, yoğun bir doğrusal denklem sistemi için her kütüphanenin kullandığı yöntemdir. Geri hatası büyüme çarpanıyla sınırlıdır ve büyüme çarpanı $2^{n - 1}$ kadar büyük olabilir. C1'de karşılaştığımız 60. mertebeden bir matriste bu sınıra ulaşılır ve çift duyarlıkta hesaplanan çözümün altı elemanı, cevap 1 iken 0 çıkar. Buna karşın uygulamadaki matrislerde büyüme küçük kalır ve LAPACK, kullanıcı daha fazlasını istemedikçe satırlara göre pivotlama yapar.

::: figure fig:luc-growth-wilkinson {fig=c3-luc-growth-wilkinson width=0.9}
Wilkinson matrisi $W_n$ için büyüme çarpanının $n$'ye göre değişimi, logaritmik ölçekte. Kısmi pivotlama (renkli noktalar) $2^{n - 1}$ doğrusunu izler ve $n = 54$'te $1/u = 2^{53}$ değerine ulaşır. Kale pivotlama ve tam pivotlama (gri) her $n$ için 2 büyümesini verir.
:::

@fig:luc-growth-wilkinson sınır ile diğer stratejiler arasındaki farkı gösteriyor. Bu bölüm döngüleri bloklar ve BLAS içinde düzenler, üç pivotlama stratejisini karşılaştırır ve Schur tümleyeni üzerinde çalışır. Simetrik belirsiz matrisleri ele alır, koşul sayısını $O(n^{2})$ işlemle kestirir ve çarpanları tek duyarlıkta tutarak bir çözümü iyileştirir. Programlar `examples/C3/lu/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Wilkinson matrisinin kısmi pivotlamayı neden yendiğini açıklamak; büyüme çarpanının $2^{n - 1}$, koşul sayısının ise $n$ olduğunu ispatlamak;
- LU'yu dış çarpım biçiminde ve bloklu bir algoritma olarak yazmak; 3. düzey BLAS'ın işlem sayısının veri sayısına oranı sayesinde neden hızlı olduğunu açıklamak;
- kısmi, kale ve tam pivotlamayı maliyet ve büyüme bakımından karşılaştırmak;
- bir determinantı hesaplamak için Schur tümleyenini kullanmak; onun pozitif tanımlılığı ve köşegen baskınlığı koruduğunu ispatlamak;
- bir LDLᵀ ayrışımı hesaplamak; simetrik belirsiz bir matrisin neden 2. mertebeden pivotlara ihtiyaç duyduğunu söylemek;
- $\lVert A^{-1} \rVert_1$ değerini Hager yöntemiyle kestirmek ve yöntemin hiçbir zaman olduğundan büyük kestirmediğini ispatlamak;
- çarpanlar düşük bir duyarlıkta tutulduğunda yinelemeli iyileştirmenin $u_f \kappa(A)$ küçükken yakınsadığını ispatlamak ve bunu ölçmek.

## Ön koşullar

A1'den [[lu-factorization|LU ayrışımı]] (@def:lu-factorization, @thm:lu, @alg:lu), yok etmenin maliyeti (@prop:elimination-count), üçgen bir matrisin [[determinant|determinant]]ı, [[positive-definite|pozitif tanımlı]] matrisler ve [[cholesky-factorization|Cholesky ayrışımı]] (@thm:cholesky, @alg:cholesky) gerekir. C1'den [[partial-pivoting|kısmi pivotlama]], [[pivot-growth-factor|büyüme çarpanı]] (@def:dls-growth-factor, @prop:dls-growth-bound), [[complete-pivoting|tam pivotlama]], yok etmenin (@thm:dls-wilkinson) ve Cholesky ayrışımının (@thm:dls-cholesky-stable) geri hatası, [[strictly-diagonally-dominant|köşegen baskınlık]] (@thm:dls-diagonal-dominance) ve [[iterative-refinement|yinelemeli iyileştirme]] (@thm:dls-refinement) gerekir. Bölüm 1'den [[condition-number|koşul sayısı]] ve bir matrisin 1-normunun en büyük sütun toplamı olması (@sec:cond-matrix-norms) gerekir. Bölüm 2'den $\gamma_n$, tek ve yarım duyarlık ile [[mixed-precision|karma duyarlık]] (@sec:bks-precision) gerekir.
