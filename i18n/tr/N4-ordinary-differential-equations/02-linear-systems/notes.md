---
title: Notlar
source: content/N4-ordinary-differential-equations/02-linear-systems/notes.md
source_hash: "b6130f2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler, 1743'te basılan bir makalede, sabit katsayılı ve sağ tarafı sıfır olan her mertebeden doğrusal denklemi çözdü [@euler1743]. Problemi bir cebirsel denklemin köklerine indirdi. Bu denklem, @sec:lsys-order-n kısmındaki karakteristik denklemdir.

Michael Deakin, Laplace dönüşümünün izini Euler'den Gustav Doetsch'e kadar sürer. Euler 1737'de diferansiyel denklemlerin çözümlerini integral biçiminde aramıştı. Dönüşüm bugünkü biçimini Doetsch'in çalışmasında aldı [@deakin1981; @deakin1982]. Pierre-Simon Laplace, 1812 tarihli Théorie analytique des probabilités adlı kitabını üreteç fonksiyonlar üzerine kurdu ve bu türden dönüşümler orada olasılığın araçları olarak görünür [@laplace1812]. Deakin daha sonraki bir makalede, @def:lsys-laplace içindeki dönüşümün bugünkü biçimiyle ilk kez 1910'da Harry Bateman tarafından kullanıldığını ve Doetsch'in onu 1920'lerde düzenlediğini gösterir. O yıllarda mühendisler başlangıç değer problemlerini hâlâ Oliver Heaviside'ın operasyonel hesabıyla çözüyordu ve dönüşüm onun yerini ancak sonra aldı [@deakin1992].

E. J. Putzer yöntemini 1966'da, “Avoiding the Jordan canonical form in the discussion of linear systems with constant coefficients” başlığıyla yayımladı [@putzer1966]. Başlık, @prop:lsys-putzer önermesinin amacını söyler: yalnızca özdeğerlere ve Cayley-Hamilton teoremine ihtiyaç duyan bir $e^{tA}$ formülü.

Cleve Moler ve Charles Van Loan, 1978'de bir matrisin üstelini hesaplama yollarını inceleyen bir derleme yazdı ve yirmi beş yıl sonra konuya geri döndü [@molervanloan2003]. Seri ve özvektörlere ya da Jordan biçimine dayanan yöntemler bazı matrisler için başarısız olur; @exr:lsys-dubious bunu seri için gösterir. Sonuçları, Padé yaklaşımıyla ölçekleme ve kare alma yönteminden yanadır.

## Buradan nereye

Bölüm 3, doğrusal olmayan sistemler için varlık ve teklik teoremini Picard yinelemesiyle ispatlar. @exr:lsys-picard-series bunun doğrusal durumudur. Bölüm 5, değişken katsayılı doğrusal sistemleri ele alır. Orada üstel artık işe yaramaz (@pit:lsys-variable-coefficients bunu gösterir) ve onun yerini temel matris ile Wronskiyen alır. Bölüm 7, sınır değer problemlerini Green fonksiyonlarıyla çözer. Green fonksiyonları sınır koşulları için, darbe yanıtının başlangıç değerleri için yaptığını yapar. Bölüm 9, doğrusal olmayan bir sistemi bir denge noktasında doğrusallaştırır. Sınırda olmayan türler için @thm:lsys-classification sınıflandırması, denge noktası yakınındaki portreyi anlatır. Bölüm 10, kararlılığı Lyapunov fonksiyonlarıyla inceler ve @sec:lsys-planar kısmındaki kararlı doğrusal sistemler onun ilk örneklerini verir. C1, $e^{tA}$ ifadesini kayan noktalı sayılarla hesaplar. N9, ısı denklemini sonsuz boyutlu bir doğrusal sistem olarak ele alır ve onu Laplace operatörünün bir üsteliyle çözer.

## Başka kitaplar

[@hirsch2013, Bölüm 2 ile 6 arası] düzlemsel doğrusal sistemleri, faz portrelerini ve iz-determinant düzlemini, sonra da Jordan biçimiyle yüksek boyutları geliştirir. [@teschl2012, Bölüm 3] matris üstelini, doğrusal otonom sistemleri ve $n$. mertebeden denklemleri Jordan biçimiyle birlikte verir. [@molervanloan2003], $e^{tA}$ için algoritmaları karşılaştırır. Mathlib'de bir matrisin üsteli `NormedSpace.exp` ile verilir. Bölümde kullanılan olgular `Matrix.exp_diagonal`, `Matrix.exp_blockDiagonal`, `Matrix.exp_add_of_commute` ve `hasDerivAt_exp_smul_const` olgularıdır. Sonuncusu $t \mapsto e^{tA}$ fonksiyonunun türevidir. Bir matrisle bir vektörün çarpımı `Matrix.mulVec` ile verilir. Mathlib'de düzlemsel sistemlerin sınıflandırması, Putzer formülü ve $[0, \infty)$ üzerindeki fonksiyonların Laplace dönüşümü yoktur [@mathlib2026].
