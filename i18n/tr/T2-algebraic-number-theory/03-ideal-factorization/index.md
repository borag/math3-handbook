---
title: "Tam sayılar halkalarında ideallerin çarpanlara ayrılması"
source: content/T2-algebraic-number-theory/03-ideal-factorization/index.md
source_hash: "525fba6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1 bir çözümü açıklamasız bıraktı. $y^2 + 26 = x^3$ denkleminin $1 + 26 = 27$ çözümü vardır ve $\mathbb{Z}[\sqrt{-26}]$ içinde tek türlü çarpanlamayla yapılan ispat onu bulmaz. Orada $27$ hem $3 \cdot 3 \cdot 3$'tür hem de $(1 + \sqrt{-26})(1 - \sqrt{-26})$'dır ve bu sayıların hiçbiri daha fazla çarpanlarına ayrılmaz. Ama iki çarpım, sayıların arkasında birbiriyle uyuşur. Altı idealin çarpımı $27$'dir ve iki ayrılış, bu idealleri gruplamanın iki yoludur (@fig:idfn-opening).

::: figure fig:idfn-opening {fig=t2-idfn-opening width=0.8}
$\beta = 1 + \sqrt{-26}$ ve $\beta' = 1 - \sqrt{-26}$ olmak üzere, $\mathbb{Z}[\sqrt{-26}]$ içinde $27$ sayısı. $(27)$ idealinin altı asal çarpanı vardır: $\mathfrak{q} = (3, \beta)$ ve $\mathfrak{q}' = (3, \beta')$, her biri üç kez. Sütunlar $\mathfrak{q}\mathfrak{q}' = (3)$ çiftleridir ve $27 = 3 \cdot 3 \cdot 3$'ü verir. Satırlar $\mathfrak{q}^3 = (\beta)$ ve $\mathfrak{q}'^3 = (\beta')$'dür ve $27 = \beta\beta'$'nü verir.
:::

Bu bölüm, herhangi bir $K$ sayı cismi için $\mathcal{O}_K$ halkasının idealleriyle çalışır. A7, sıfırdan farklı her idealin tek bir biçimde asal ideallerin çarpımı olduğunu ispatlar. Biz buna bir büyüklük, yani bir idealin normunu, ve ideallerle tam sayı matrisleri olarak hesap yapmanın bir yolunu ekliyoruz. Sonra bunun ne kadarının sayılara geri döndüğünü soruyoruz. Cevabı sınıf grubu verir ve eski ispatın hangi adımının yanlış olduğunu gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathcal{O}_K$'nin ideallerini çarpanlarına ayırmak ve bölünebilmeyi, toplamları ve kesişimleri üslerden okumak;
- bir idealin normunu bir tabandan, bir üreteçten ya da çarpanlara ayrılışından hesaplamak;
- idealleri, Hermite normal biçimindeki tam sayı matrisleri olarak çarpmak, toplamak ve karşılaştırmak;
- sanal kuadratik bir cismin bir idealinin esas olup olmadığına karar vermek ve sınıfını bulmak;
- sınıf grubunun mertebesi $2$ olduğunda, sayıların çarpanlara ayrılması üzerine hangi olguların korunduğunu ve hangilerinin bozulduğunu söylemek;
- $y^2 + 5 = x^3$ gibi denklemleri ideallerle çözmek ve yöntemin durduğu noktanın adını koymak.

## Ön koşullar

[[integral-basis|Tam tabanı]] olan [[ring-of-integers|tam sayılar halkası]] (Bölüm 1) ve $d_K$ diskriminantı (Bölüm 2) gerekir. Bir sayının normu A5'ten, $\mathbb{Z}^n$'nin bir alt grubunun indeksinin bir determinant olması ise A3'ten (@prop:fab-index-det) gelir. A7, Bölüm 10'dan [[dedekind-domain|Dedekind bölgeleri]], [[fractional-ideal|kesirli idealler]] ve [[ideal-class-group|ideal sınıf grubu]] gerekir. A4'ten [[quotient-ring|bölüm halkaları]] (Bölüm 2) ve [[stacked-bases|uyumlu tabanlar]] (Bölüm 9), A6'dan ise [[hermite-normal-form|Hermite normal biçimi]] (Bölüm 4) gerekir.
