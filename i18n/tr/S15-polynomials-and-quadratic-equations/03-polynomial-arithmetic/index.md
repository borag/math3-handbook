---
title: Polinomları toplamak ve çarpmak
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/index.md
source_hash: "c5956112"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

30 cm uzunluğunda ve 20 cm genişliğinde bir karton alın. Her köşeden kenarı $x$ cm olan bir kare kesin ve dört kanadı yukarı katlayarak üstü açık bir kutu yapın (@fig:poly-opening). Kutunun tabanı $30 - 2x$ cm uzunluğunda ve $20 - 2x$ cm genişliğindedir, kutunun yüksekliği de $x$ cm'dir. Bu yüzden kutunun cm³ cinsinden hacmi şudur:
$$ V = x(30 - 2x)(20 - 2x). $$
$x = 1$ için hacim $1 \cdot 28 \cdot 18 = 504$ cm³, $x = 5$ için $5 \cdot 20 \cdot 10 = 1000$ cm³'tür. Hangi kesim en büyük kutuyu verir?

::: figure fig:poly-opening {fig=s15-poly-opening width=1}
(a) Her köşesinden kenarı $x$ olan bir kare kesilmiş 30 cm × 20 cm boyutlarında bir karton. Kesik çizgiler katlama yerleridir. (b) Üstü açık kutu: tabanı $30 - 2x$ ile $20 - 2x$, yüksekliği $x$'tir.
:::

$V$ formülü üç çarpanın çarpımıdır. Çarpımı açarsak şunu elde ederiz:
$$ V = 4x^3 - 100x^2 + 600x. $$
Bu bir polinomdur: her biri bir sayı çarpı $x$'in bir kuvveti olan terimlerin toplamı. Polinomlar bu kitabın ana konusudur. Bu bölümde polinomların parçalarına ad vereceğiz, onları toplamayı, çıkarmayı ve çarpmayı öğreneceğiz. Ayrıca bir polinomun, onluk tabanda yazılmış bir doğal sayı gibi davrandığını göreceğiz.

::: note {for=teachers}
Bu bölüm, S11'in cebirini tek harfli polinomların teorisine dönüştürür. Öğrenciler benzer terimleri toplamayı ve bir parantezi açmayı bilir. Burada yeni olan fikirler derece, baş katsayı ve standart biçimdir; bir de derece hakkında iki önerme vardır (@prop:poly-degree-sum ve @prop:poly-degree-product). Bu önermeler Bölüm 6'da yeniden karşımıza çıkar ve ikinci dereceden bir denklemin en çok iki kökü olduğunu göstermekte kullanılır. Kısım 5 polinomları basamak değerine bağlar; bir açılımı hızlıca kontrol etmenin yollarını da verir. Sık görülen hatalar şunlardır: çıkarmada kaybolan eksi işareti (@pit:poly-subtract), bir çarpımda eksik kalan terim (@pit:poly-missing-term) ve $x$'in tek bir değeriyle yapılan kontrolün bir açılımı ispatladığı inancı (@pit:poly-one-value).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir ifadenin tek terimli mi yoksa polinom mu olduğunu söylemek; derecesini, katsayılarını ve baş katsayısını bulmak;
2. bir polinomu standart biçimde yazmak ve verilen bir sayı için değerini bulmak;
3. polinomları toplamak ve çıkarmak, bu sırada dereceye ne olduğunu söylemek;
4. polinomları ızgara yöntemiyle çarpmak ve bir çarpımın derecesinin derecelerin toplamı olduğunu ispatlamak;
5. bir polinomun $x = 10$ için değerini onluk tabandaki bir sayıya bağlamak ve bir açılımı $x$'in değerleriyle kontrol etmek.

## Başlamadan önce

Bölüm 1'deki doğal sayı üsler için üs kurallarına, özellikle $x^m x^n = x^{m+n}$ kuralına ihtiyacınız var. S11 cebirinden terimleri, katsayıları ve benzer terimleri, dağılma özelliğini ve bir parantezin açılımını bilmeniz gerekir. Ayrıca bir harfin yerine bir sayı koymayı ve bir ifadenin değerini bulmayı bilmelisiniz.
