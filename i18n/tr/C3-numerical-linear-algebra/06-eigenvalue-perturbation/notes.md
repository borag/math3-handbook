---
title: Notlar
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/notes.md
source_hash: "d1e252c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

H. Weyl, Hermitsel matrislerin toplamının özdeğerleri için eşitsizliklerini 1912'de ispatladı [@weyl1912]. O. Toeplitz 1918'de değerler alanının sınırının dışbükey olduğunu gösterdi [@toeplitz1918], F. Hausdorff ise 1919'da kümenin tamamının dışbükey olduğunu ispatladı [@hausdorff1919]. S. Gershgorin, daire teoremini 1931'de yayımladı [@gershgorin1931].

A. Hoffman ve H. Wielandt, normal matrisler için teoremlerini 1953'te ispatladı [@hoffman1953]. Bunun için G. Birkhoff'un çift stokastik matrisler üzerindeki teoreminden yararlandılar [@birkhoff1946]. F. Bauer ve C. Fike sınırlarını 1960'ta verdi [@bauerfike1960]. P. Henrici 1962'de normallikten sapmayı tanımladı ve normal olmayan bir matrisin spektral değişimini onunla sınırladı [@henrici1962a]. G. Temple ve T. Kato, bir özdeğeri Rayleigh bölümü ve artık ile sınırladı [@temple1928; @kato1949]. C. Davis ve W. Kahan 1970'te sin teta teoremini ispatladı [@davis1970]. J. Wilkinson 1972'de, katlı bir özdeğeri olan bir matrise olan uzaklığı koşul sayılarıyla sınırladı [@wilkinson1972].

H.-O. Kreiss, fark şemalarının kararlılığını incelemek için matris teoremini 1962'de ispatladı [@kreiss1962]. R. LeVeque ve L. N. Trefethen sabiti $2 e n$ değerine indirdi [@leveque1984], M. Spijker ise $e n$ sınırını ispatladı [@spijker1991]. Sözde spektrumlar, 1960'lardan itibaren birkaç yazar tarafından birbirinden bağımsız olarak bulundu. Trefethen ve Embree bu hikâyeyi anlatır [@trefethen2005].

## Buradan nereye

Bölüm 7, geriye doğru kararlılığı bu sınırlarla birleşen QR algoritmasını geliştirir. Bölüm 10, Ritz değerleri için artık sınırını kullanır (@prop:arn-residual). Bölüm 11, GMRES'i değerler alanı ve sözde spektrumlarla sınırlar. C10 Sayısal KDD, fark şemalarının kararlılığında geçici büyümeyle karşılaşır.

## Başka kitaplar

L. N. Trefethen ve M. Embree [@trefethen2005], sözde spektrumlar üzerine temel eserdir. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 7] simetrik olmayan özdeğer probleminin pertürbasyon teorisini, B. Parlett [@parlett1998] ise simetrik olanı ele alır. R. Horn ve C. Johnson [@hornjohnson2013; @hornjohnson1991], Gershgorin teoremini, Hoffman-Wielandt teoremini ve değerler alanını işler. J. Wilkinson [@wilkinson1965, Bölüm 2] örnekler bakımından zengindir.
