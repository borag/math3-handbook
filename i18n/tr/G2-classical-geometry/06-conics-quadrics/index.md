---
title: Kuadratik formlarla konikler ve kuadrikler
source: content/G2-classical-geometry/06-conics-quadrics/index.md
source_hash: "c00a4e60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir el fenerini bir duvara tutun. Işık bir koniyi doldurur ve duvar koniyi bir eğri boyunca keser. Feneri doğrudan duvara doğrultursanız eğri bir çemberdir. Feneri eğdiğinizde çember bir elipse dönüşür. Biraz daha eğdiğinizde elips açılarak bir parabole, sonra bir hiperbolün bir koluna dönüşür. @fig:cnq-opening içindeki resim dört kesiti gösterir.

::: figure fig:cnq-opening {fig=g2-cnq-opening width=0.95}
Dört düzlemle kesilen bir çift koni. (a) Eksene dik bir düzlem çember verir. (b) Eğik bir düzlem elips verir. (c) Koninin bir doğrusuna paralel bir düzlem parabol verir. (d) Dik eğimli bir düzlem koninin iki yarısını da keser ve hiperbolün iki kolunu verir.
:::

Yunanlılar bu eğrileri bir koninin kesitleri olarak inceledi. Koordinatlarda bunların her biri, $x$ ve $y$ cinsinden ikinci dereceden bir polinomun sıfır kümesidir. Böyle bir polinom $(x, y, 1)$ değişkenlerinde bir kuadratik formdur, bu yüzden simetrik bir $3 \times 3$ matrisi vardır. Bundan sonra işi A1 ve A2 ciltlerinin doğrusal cebiri yapar: spektral teorem eksenleri, imza ise türü bulur. Uzayda aynı yöntem on yedi kuadrik yüzey türü verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir koniğin odağını, doğrultmanını ve dış merkezliğini bulmak ve Dandelin küreleriyle bir düzlemin bir koniyi bir konik boyunca kestiğini ispatlamak;
- bir koniğin matrisini yazmak ve determinantından koniğin bir doğru çifti olup olmadığına karar vermek;
- bir koniği bir izometriyle normal biçime taşımak ve eksenlerini değişmezlerden bulmak;
- konikleri ve kuadrikleri iki matrisin imzalarıyla afin dönüşümlere göre sınıflandırmak;
- tek kanatlı bir hiperboloit üzerindeki ve bir eyer üzerindeki iki doğru ailesini bulmak;
- beş noktadan geçen koniği ve dört noktadan geçen konik demetini hesaplamak.

## Ön koşullar

A1'den kuadratik formları, spektral teoremi ve @sec:principal-axes kısmındaki esas eksenleri bilmeniz gerekir (@def:quadratic-form, @thm:spectral-real, @cor:principal-axes). A2'den kongrüent matrisleri, [[signature|imzayı]] ve Sylvester'in eylemsizlik yasasını bilmeniz gerekir (@def:form-congruent, @def:form-signature, @thm:form-sylvester). Bölüm 5'ten afin dönüşümleri bilmeniz gerekir (@def:afg-affine-map). [[ellipse|Elipsi]], [[hyperbola|hiperbolü]] ve [[parabola|parabolü]], S24'ün öğrettiği gibi bir [[focus-of-conic|odak]] ve bir [[directrix|doğrultman]] ile okuldan bilirsiniz.
