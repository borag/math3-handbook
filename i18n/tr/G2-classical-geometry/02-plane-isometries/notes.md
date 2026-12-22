---
title: Notlar
source: content/G2-classical-geometry/02-plane-isometries/notes.md
source_hash: "b18aa35d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid, I. Kitap'ın 4. Önermesi olan ilk eşlik teoremini bir üçgeni ötekinin üzerine yerleştirerek ispatlar. Thomas Heath'in çevirisi bu üst üste getirme yöntemini uzun uzun tartışır [@heath1908]. Öklid'in adını koymadan kullandığı hareketler, bu bölümün izometrileridir. Michel Chasles 1830'da uzaydaki katı bir cismin her yer değiştirmesinin bir vida hareketi olduğunu, yani bir eksen etrafındaki bir dönmenin ardından bu eksen boyunca bir ötelemenin geldiğini gösterdi [@chasles1830]. Bunun düzlemdeki biçimi @thm:ipl-chasles teoremi, uzaydaki biçimi @exr:ipl-chasles-motion alıştırmasıdır.

Stanisław Mazur ve Stanisław Ulam 1932'de, bir gerçek normlu uzaydan bir başkasının üzerine giden her izometrinin afin olduğunu ispatladı [@mazurulam1932]. İç çarpımlı düzlemde @thm:ipl-affine teoreminin ispatı daha kısadır. Hermann Weyl, 1952'de simetri üzerine verdiği derslerde, düzlem izometrilerinin sonlu gruplarının listesine Leonardo da Vinci'nin adını verdi [@weyl1952]. Leonardo bu grupları, merkezî bir yapının çevresine şapelleri yerleştirmek için kullanmıştı. Weyl'in kitabı, Bölüm 4'te gelecek olan frizleri ve duvar kâğıdı desenlerini de ele alır.

## Buradan nereye

Bölüm 3, uzayın izometrilerini bulur. Orada en çok dört yansımanın çarpımı gerekir ve @exr:ipl-chasles-motion alıştırmasındaki vida hareketleri ortaya çıkar. Bölüm 4, iki yönde ötelemeleri olan düzlem izometrilerinin ayrık gruplarını, yani on yedi duvar kâğıdı grubunu bulur. Bölüm 5, $A$ üzerindeki ortogonallik koşulunu bırakır ve $x \mapsto Ax + b$ biçimindeki bütün afin dönüşümleri inceler. Bölüm 7, kürenin izometrilerini inceler; bunlar $O(3)$'ün elemanlarıdır. Bölüm 11, doğrulara göre yansımalara çembere göre evirtimleri ekler ve Möbius dönüşümlerini elde eder. Bunlar @prop:ipl-complex-form önermesindeki karmaşık biçimi genişletir. Bölüm 12, üç yansıma teoreminin hiperbolik ve eliptik düzlemlerde de geçerli olduğunu gösterir.

## Başka kitaplar

[@armstrong1988], düzlemin izometrilerini ve sonlu simetri gruplarını grup teorisi açısından ele alır. [@martin1982], düzlem geometrisini yansımaların çarpımları üzerine kurar ve @sec:ipl-composition kısmındaki tarzda çok sayıda alıştırma verir. [@hartshorne2000, Kısım 17], “Rigid Motions and SAS”, düzlemin katı hareketlerini kenar-açı-kenar eşlik aksiyomuna bağlar. Mathlib'de [@mathlib2026] bir afin alt uzaya göre yansıma `EuclideanGeometry.reflection` ile gösterilir ve yanında `EuclideanGeometry.reflection_reflection` ile `EuclideanGeometry.dist_reflection` bulunur. Mazur ve Ulam teoremi `IsometryEquiv.toRealAffineIsometryEquiv` olarak yazılır. Matrislerin $O(n)$ ve $SO(n)$ grupları `Matrix.orthogonalGroup` ve `Matrix.specialOrthogonalGroup` ile gösterilir. Bir homoteti `AffineMap.homothety` ile yazılır.
