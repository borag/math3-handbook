---
title: Notlar
source: content/A5-galois-theory/02-splitting-fields/notes.md
source_hash: "dbb3c411"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Newton'un 1707 tarihli Arithmetica Universalis adlı kitabı [@newton1707], bir denklemin köklerinin kuvvetlerinin toplamlarını denklemin katsayılarından hesaplayan kuralı verdi. Bu kural, @prop:splf-newton-identities içindeki özdeşliklerdir. Newton bir ispat vermedi. Simetrik polinomlar üzerine temel teoremin (@thm:splf-symmetric-fundamental) genel bir ispatı bulunmadan çok önce bu kural kullanılıyordu. @exr:splf-newton-arithmetica, kuralın ruhuna uygun bir ispat verir.

1770 ve 1771 yıllarında iki makale denklemlerin incelenmesini değiştirdi. Lagrange'ın Réflexions adlı makalesi [@lagrange1771], üçüncü ve dördüncü dereceden denklemler için bilinen formüllerin neden işe yaradığını sordu. Onun cevabı şuydu: her formül, kökler permüte edildiğinde az sayıda değer alan, köklerden oluşan bir ifadeye dayanır. @exr:splf-lagrange içindeki $t^3$ küpü böyle bir ifadedir ve iki değer alır. Böyle bir ifade, düşük dereceli bir polinomun köküdür. Bu polinomun katsayıları simetriktir ve bu yüzden bilinir. Beşinci dereceden denklem için bu türden bir ifade bulamadı ve var olduğundan şüphe etti. Vandermonde'un 1770'te Paris Akademisi'nde okunan makalesi [@vandermonde1771] de köklerin simetrik fonksiyonlarını inceledi ve $x^{11} - 1 = 0$ denklemini köklerle çözdü. İkisi de kökleri, grupların bir adı bile yokken, simetriyle permüte edilen soyut nicelikler olarak ele aldı.

Köklerin yine de bir yerde yaşaması gerekiyordu. Lagrange ve Gauss için kökler karmaşık sayılardı. Kronecker [@kronecker1887], bir kökü seçmeden onunla hesap yapmak istedi ve @thm:splf-existence içindeki $K[x]/(p)$ cismini, her seferinde bir kök ekleyerek kurdu. Onun kurulumu her cisim üzerinde işler ve bununla parçalanma cismi analizin değil cebirin bir nesnesi oldu. Steinitz'in soyut cisim teorisinde [@steinitz1910] parçalanma cismi başlı başına bir nesnedir ve @thm:splf-uniqueness içindeki gibi izomorfizma farkıyla tanımlanır.

## Buradan nereye

Bölüm 3, küpün cetvel ve pergelle ikiye katlanamayacağını ispatlamak için derece sınırını ve kule yasasını kullanır. Bölüm 4, bir polinomun köklerinin ne zaman farklı olduğunu sorar; kökler farklıysa @thm:splf-aut-bound içindeki sınır bir eşitlik olur. Ayrıca bir genişlemenin ne zaman bir parçalanma cismi olduğunu sorar. Bunlar ayrılabilir ve normal genişlemelerdir. Bölüm 5, $\mathbb{F}_p$ üzerinde $x^{p^n} - x$ polinomunun parçalanma cisminin $p^n$ elemanlı tek cisim olduğunu gösterir. Bölüm 6, kökleri farklı olan bir parçalanma cismi için $\operatorname{Aut}(L/K)$ grubunun alt gruplarının ara cisimlere karşılık geldiğini gösterir; tıpkı $V_4$ grubunun alt gruplarının $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin beş alt cismine karşılık gelmesi gibi. Bölüm 10, diskriminantları ve rezolventleri, onlarla birlikte Galois gruplarını hesaplamak için bu bölümdeki simetrik fonksiyonları kullanır.

`symmetric` paketi Bölüm 10'da yeniden kullanılır. Mathlib'de [@mathlib2026] parçalanan bir polinom `Polynomial.Splits`, parçalanma cismi `Polynomial.SplittingField`, parçalanma cismi olma özelliği ise `Polynomial.IsSplittingField` ile gösterilir. Teklik teoremi `Polynomial.IsSplittingField.algEquiv` adını taşır. $L$ cisminin K-otomorfizmaları `L ≃ₐ[K] L` grubunu oluşturur. Simetrik polinomlar `MvPolynomial.IsSymmetric`, temel simetrik polinomlar `MvPolynomial.esymm` ve kuvvet toplamları `MvPolynomial.psum` ile gösterilir. Resültant `Polynomial.resultant` adını taşır.

## Başka kitaplar

[@dummitfoote2004, Kısım 13.4], parçalanma cisimlerini ve tekliklerini $x^3 - 2$, $x^4 - 2$ ve $x^p - 1$ örnekleriyle ele alır. Aynı kitabın Kısım 14.6'sı simetrik fonksiyonları ve diskriminantları işler.
