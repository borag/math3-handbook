---
title: "Evrensel zarf cebiri ve PBW teoremi"
source: content/A9-lie-algebras/10-enveloping-pbw/index.md
source_hash: "bb9c8be7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $L$ Lie cebirinde bir $[x, y]$ parantezi vardır, ama bir $xy$ çarpımı yoktur. $L$'nin bir modülü üzerinde elemanlar doğrusal dönüşümlerle etki eder ve bunlar çarpılabilir. Bu bölüm, bütün modüllerin çarpımlarını aynı anda barındıran tek bir birleşmeli $U(L)$ cebiri kurar (@fig:pbw-opening).

::: figure fig:pbw-opening {fig=a9-pbw-opening width=0.95}
$T(L)$ tensör cebirinin iki bölüm cebiri. Solda $xy = yx$ bağıntısı $S(L)$ simetrik cebirini, yani polinomları verir. Sağda $xy = yx + [x, y]$ bağıntısı $U(L)$ evrensel zarf cebirini verir. $\mathfrak{sl}_2$ için ikisinin de her derecede aynı sayıda taban tek terimlisi vardır.
:::

Poincaré, Birkhoff ve Witt teoremi, $U(L)$'nin olabileceği kadar büyük olduğunu söyler. Çarpımı değişmeli olmasa da, bir polinom cebiri gibi, sıralı tek terimlilerden oluşan bir tabanı vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $U(L)$ evrensel zarf cebirini tanımlamak, evrensel özelliğini ispatlamak ve $L$ üzerindeki modülleri $U(L)$ üzerindeki sol modüllere ve geriye dönüştürmek;
- bir cebiri filtrelemek, ilişkili dereceli cebirini bulmak ve $\operatorname{gr} U(L)$'yi $S(L)$ simetrik cebiriyle karşılaştırmak;
- Poincaré-Birkhoff-Witt teoremini herhangi bir cisim üzerinde ve herhangi bir boyutta ispatlamak;
- $U(\mathfrak{sl}_2)$'nin bir elemanını $f^a h^b e^c$ tabanına getirmek ve $U(\mathfrak{sl}_2)$'nin merkezinin bir değişkenli bir polinom halkası olduğunu ispatlamak;
- bir küme üzerindeki serbest Lie cebirini kurmak ve homojen parçalarının boyutlarını Witt formülüyle bulmak;
- bir Lie cebirini üreteçler ve bağıntılarla sunmak;
- karakteristik $p$'de $U(\mathfrak{sl}_2)$'nin yeni merkezî elemanlarını bulmak.

## Ön koşullar

Bölüm 1'den [[lie-subalgebra|alt cebirler]], [[lie-ideal|idealler]] ve [[quotient-lie-algebra|bölüm cebirleri]], [[lie-algebra-homomorphism|homomorfizmalar]], [[lie-module|modüller]] ve $\operatorname{ad} x$ dönüşümü gerekir. Bölüm 2'den $\mathfrak{sl}_2$'nin $V(m)$ modülleri ve $c$ operatörü gerekir. A6'dan [[left-module|sol modüller]] ve [[weyl-algebra|Weyl cebiri]] (Bölüm 1) ile iki cebirin tensör çarpımı (Bölüm 5) gerekir. A6'nın Bölüm 8'inden [[tensor-algebra|tensör cebiri]], [[free-algebra|serbest cebir]] ve [[symmetric-algebra|simetrik cebir]] gerekir. Kısım 10.7, A3, Bölüm 11'deki grup [[group-presentation|sunumlarını]] kopyalar.

## Gösterim kuralları

Bu bölümde $k$ herhangi bir cisimdir ve bir kısım daha fazlasına ihtiyaç duyduğunda bunu söyler. Burada bir Lie cebiri sonsuz boyutlu olabilir, çünkü Kısım 10.6'daki serbest Lie cebirleri öyledir. Cebir, $k$ üzerinde $1$ birim elemanı olan birleşmeli bir cebirdir ve bir cebir homomorfizması $1$'i $1$'e gönderir. Her birleşmeli cebirde $[a, b] = ab - ba$ yazarız. @prop:lalg-associative gereğince bu, cebiri bir Lie cebiri yapar.
