---
title: "Lie cebirleri ve örnekler"
source: content/A9-lie-algebras/01-lie-algebras/index.md
source_hash: "96f4c359"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küpü $x$ ekseni etrafında, sonra $y$ ekseni etrafında küçük bir $t$ açısıyla döndürün. Sonra iki dönmeyi öteki sırayla yapın. İki sonuç arasındaki fark, $z$ eksenine yakın bir eksen etrafında, $t^2$'ye yakın açılı bir dönmedir (@fig:lalg-opening). Demek ki iki küçük dönmenin değişmeli olmaması, küçük bir dönmedir. Bu çarpım hangi kurallara uyar?

::: figure fig:lalg-opening {fig=a9-lalg-opening width=0.9}
$t = 0.5$ açısıyla $x$ ekseni, sonra $y$ ekseni etrafında döndürülmüş bir küp (solda) ve öteki sırayla döndürülmüş hâli (ortada). Yukarıdan birlikte bakıldığında (sağda) aralarındaki fark, $z$ eksenine yakın bir eksen etrafında $0.245$ açılı bir dönmedir; bu açı $t^2 = 0.25$'e yakındır.
:::

Cevap Lie cebiridir: $[x, x] = 0$ olan ve Jacobi özdeşliğini sağlayan, çift doğrusal bir $[x, y]$ çarpımıyla birlikte bir vektör uzayı. $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$ klasik cebirleri, $GL_n$, $SL_n$, $O_n$ ve $Sp_{2n}$ matris gruplarının birim elemandaki teğet vektörleridir. $\mathbb{C}$ üzerindeki en küçük basit cebir $\mathfrak{sl}_2$'dir ve cildin geri kalanı ondan büyür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lie cebirinin aksiyomlarını yapı sabitlerinden kontrol etmek;
- klasik cebirleri ve boyutlarını yazmak;
- küçük bir Lie cebirinin ideallerini ve merkezini bulmak ve $\mathfrak{sl}_2$'nin basit olduğunu ispatlamak;
- $\mathfrak{so}_3 \cong \mathbb{R}^3$ ve $\mathfrak{so}_4(\mathbb{C}) \cong \mathfrak{sl}_2(\mathbb{C}) \times \mathfrak{sl}_2(\mathbb{C})$ gibi izomorfizmalar kurmak;
- türetmeleri ve adjoint temsili hesaplamak;
- bir matris grubundan üstel ile onun Lie cebirine geçmek.

## Ön koşullar

A1'den [[cross-product|vektörel çarpım]] (Bölüm 1), [[transpose|devrikler]] ve [[symmetric-matrix|simetrik matrisler]] (Bölüm 3) ve $\mathbb{R}$ dışındaki [[field|cisimler]] (Bölüm 4) gerekir. Ayrıca [[trace|iz]] ve [[eigenvalue|özdeğerler]] (Bölüm 8) ile [[matrix-exponential|matris üsteli]] (Bölüm 9) gerekir. A2'den bir cismin [[characteristic|karakteristiği]] (Bölüm 1) ve birinci izomorfizma teoremiyle birlikte [[quotient-space|bölüm uzayları]] (Bölüm 2) gerekir. Ayrıca [[triangularizable|üçgenleştirilebilir]] operatörler (Bölüm 4), [[bilinear-form|çift doğrusal formlar]] ve [[alternating-form|alterne formlar]] (Bölüm 10) ve [[complexification|karmaşıklaştırma]] ile birlikte [[tensor-product|tensör çarpımı]] (Bölüm 11) gerekir. A6'dan [[left-module|sol modüller]] (Bölüm 1) ve [[algebra-over-ring|bir halka üzerinde cebirler]] (Bölüm 5) gerekir.
