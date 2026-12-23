---
title: "Notlar"
source: content/G8-riemannian-geometry/04-curvature/notes.md
source_hash: "d9249a1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, herhangi boyutlu bir manifoldun eğriliğini 1854'teki dersinde, @cor:rcur-riemann-meaning içindeki yüzeylerle tanıttı [@riemann1868]. Christoffel, dört indisli sembolleri kuadratik formlardaki değişken değişimlerini incelerken buldu [@christoffel1869], Ricci ile Levi-Civita ise onları bir tensör hesabının parçası yaptı [@riccilevicivita1900]. Schur'un makalesi [@schur1886] kaynağıdır. $W$ tensörü, Weyl'in konform değişimler üzerine çalışmasında ortaya çıkar [@weyl1918]. O'Neill, @thm:rcur-oneill teoremini 1966'da buldu [@oneill1966]. Gray'in küçük yuvarların hacmi üzerine makalesi [@gray1973] kaynağıdır.

Chern, Gauss-Bonnet teoremini, boyutu çift sayı olan kapalı yönlendirilmiş Riemann manifoldları için bir gömme kullanmadan ispatladı [@chern1944]. @exr:rcur-chern bunu $2$ boyutta yapar.

## Buradan nereye

Bölüm 5, Jacobi denklemindeki $R$ ile, jeodeziklerin birbirinden nasıl uzaklaştığını ölçer ve hacim yoğunluğunu $\operatorname{Ric}$ ile sınırlar. Bölüm 7, $\operatorname{Ric}$'in pozitif bir alt sınırı olduğunda tam bir manifoldun çapını sınırlar. Bölüm 10 sabit eğrilikli bütün tam manifoldları bulur, Bölüm 11 ise simetrik uzayların eğriliğini hesaplar. G11, Gauss-Bonnet-Chern teoremini çift sayı olan boyutlarda ispatlar.

## Başka kitaplar

[@lee2018, Bölüm 7 ve 8] ve [@docarmo1992, Bölüm 4 ve 6] eğriliği ve altmanifoldları ele alır. [@petersen2016, Bölüm 3 ve 4] içinde hesaplanmış birçok örnek vardır. [@oneill1983, Bölüm 3, 4 ve 7] herhangi imzalı metriklerle çalışır. Önce $R$'nin işaretlerini karşılaştırın (@pit:rcur-sign).

Mathlib'de Levi-Civita koneksiyonu vardır, ama bir koneksiyonun eğrilik tensörü henüz yoktur [@mathlib2026].
