---
title: Matrisler
source: content/A1-linear-algebra/03-matrices/index.md
source_hash: "eece7514"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar oyunu ekrana bir ev çiziyor. Oyuncu evi döndürüyor, eğiyor ve büyütüyor. Bu hareketlerin her biri resmin her $(x, y)$ noktasını yeni bir noktaya gönderir ve program her saniye milyonlarca yeni nokta hesaplamak zorundadır. Bu bölümdeki hareketlerde yeni noktanın elemanları, $x$ ve $y$'nin katlarının toplamlarıdır. Örneğin @fig:matrices-opening ile gösterilen $(x, y) \mapsto (2x - y, x + y)$ hareketi düzlemi hem döndürür hem de uzatır. Dört sayı bu hareketi tamamen belirler ve bu sayıları bir tabloya, bir matrise yazarız.

::: figure fig:matrices-opening {fig=a1-matrices-opening width=0.95}
Tek bir matris bütün düzleme etki eder. (a) Izgara, birim kare ve $\mathbf{e}_1$ ile $\mathbf{e}_2$ vektörleri. (b) $(x, y) \mapsto (2x - y, x + y)$ dönüşümünden sonra: ızgara çizgileri düz, paralel ve eşit aralıklı kalır; birim kare, $(2, 1)$ ve $(-1, 1)$ üzerine kurulu paralelkenara gider. Matrisin iki sütunu bu iki vektördür.
:::

Bölüm 2'de matris, bir denklem sistemini yazmanın kısa bir yoluydu. Bu bölümde matris kendi başına bir nesnedir ve etki eder: bir vektör alır ve bir vektör verir. Sonra üç soru gelir. Bir hareketi yapıp ardından başka bir hareketi yaptığımızda ne olur? Bir hareketi geri alabilir miyiz? Zor bir hareketi kolay hareketlere ayırabilir miyiz? Cevaplar matrislerin çarpımı, bir matrisin tersi ve yok etmenin çarpım olarak yazılmış hâli olan $A = LU$ ayrışımıdır. Son kısım, tek bir matrisin kuvvetleriyle bir ağdaki yürüyüşleri sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matrisi $\mathbb{R}^n$ üzerinde bir dönüşüm olarak okumak; düzlemin bir dönmesinin, yansımasının, kaymasının, uzatmasının ya da izdüşümünün matrisini bulmak ve çizmek;
- matrisleri dört yolla çarpmak ve genel olarak $AB$ ile $BA$'nın neden farklı olduğunu açıklamak;
- bir kare matrisin tersinir olup olmadığına karar vermek ve tersini Gauss-Jordan yok etmesiyle bulmak;
- bir satır işlemini elemanter matris olarak, tersinir bir matrisi de elemanter matrislerin çarpımı olarak yazmak;
- devriğin kurallarını kullanmak ve matrisleri bloklar hâlinde çarpmak;
- bir matrisi $A = LU$ ya da $PA = LU$ biçiminde ayrıştırmak ve çarpanları kullanarak tek bir yok etmeyle birçok sistemi çözmek;
- bir çizgenin komşuluk matrisinin kuvvetleriyle verilen uzunluktaki yürüyüşleri saymak.

## Ön koşullar

Bölüm 1'deki [[vector|vektörleri]] ve [[linear-combination|doğrusal bileşimleri]]; Bölüm 2'deki [[matrix-vector-product|matris-vektör çarpımını]], [[row-operation|satır işlemlerini]] ve [[reduced-echelon-form|indirgenmiş basamak biçimini]] bilmeniz gerekir. Bu bölüm, bu cilde eşlik eden ispat cildinden [[function>|fonksiyonları]], bunların bileşkesini ve terslerini, ayrıca tümevarımla ispatları kullanır.
