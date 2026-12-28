---
title: Notlar
source: content/S23-vectors-and-complex-numbers/08-polar-form/notes.md
source_hash: "d12db7db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Karmaşık sayıların ilk geometrik resmi Norveçli haritacı Caspar Wessel'den geldi. Makalesini 1797'de Danimarka Kraliyet Akademisi'ne sundu ve makale 1799'da basıldı [@oconnor2000w]. Wessel, düzlemdeki yönlü doğru parçalarıyla çalıştı. Bunları Bölüm 1'deki gibi uç uca ekledi, çarpmak için de uzunlukları çarptı ve açıları topladı [@nahin2010]. Bu, @thm:polar-product teoremidir.

Wessel Danca yazdı ve makalesinin pek az okuru oldu. Jean-Robert Argand aynı resmi 1806'da buldu ve Carl Friedrich Gauss onu 1831'de yayımladı [@oconnor2000w]. Wessel'in çalışması ancak 1895'te, neredeyse bir yüzyıl sonra tanındı ve bir Fransızca çeviri 1897'de çıktı [@oconnor2000w]. Bu nedenle birçok kitap karmaşık düzleme Argand diyagramı der.

## Buradan nereye

Bölüm 9, bir sayıyı kendisiyle birçok kez çarpar. @thm:polar-product sayesinde kuvvetlerin basit bir kutupsal biçimi olur. Bu da De Moivre formülünü ve $e^{i\theta}$ üstel biçimini verir. Bölüm 10, $z^n = 1$ denklemini çözer ve düzgün çokgenlerin köşelerini tek bir sayının kuvvetleri olarak bulur. Bölüm 11, derecesi en az 1 olan her polinomun bir kökü olduğunu ispatlamak için bir polinomun argümanını bir çember boyunca izler.

A1 Doğrusal Cebir kitabında, düzlemin $0$ noktası etrafındaki bir dönmesi doğrusal bir dönüşümdür ve matrisi şöyledir:
$$ \begin{bmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{bmatrix}. $$
$\cos\alpha + i\sin\alpha$ ile çarpmak aynı dönüşümdür; yalnızca tek bir karmaşık sayıyla yazılmıştır.

Bu kitabın Lean kütüphanesinde esas argüman, Mathlib'deki `Complex.arg` ile verilir. Mathlib bunun $(-\pi, \pi]$ aralığında olduğunu ispatlar ve modülü $\lVert z \rVert$ olarak yazar. Mathlib, bir çarpımın argümanı için kuralı, açıları mod $2\pi$ alarak, @rem:polar-arg-product açıklamasındaki gibi ifade eder.

## Başka kitaplar

Needham [@needham2023, Bölüm 1], çarpmayı bir dönme ve bir uzatma olarak birçok resimle açıklar ve bunu karmaşık analiz boyunca kullanır. Andreescu ve Andrica [@andreescu2005], dönmeler ve düzgün çokgenler üzerine birçok problemle birlikte, kutupsal biçime bir bölüm ayırır. Nahin [@nahin2010], Wessel ve Argand'ın hikâyesini ayrıntılı olarak anlatır. Stillwell [@stillwell2010], geometrik resmi cebir tarihi içine yerleştirir. Coxeter ve Greitzer [@coxeter1967], @exr:polar-napoleon alıştırmasındaki Napolyon teoremini düzlem geometrisiyle ispatlar.
