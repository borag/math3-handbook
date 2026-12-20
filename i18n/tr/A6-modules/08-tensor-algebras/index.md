---
title: Tensör, simetrik ve dış cebirler
source: content/A6-modules/08-tensor-algebras/index.md
source_hash: "316829bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölüm, bir $M$ modülünün bütün $M \otimes \dots \otimes M$ tensör kuvvetlerini tek bir $T(M)$ cebirine koyar. Bu cebirin çarpımı bir tensörü ardından diğerini yazar. $x, y$ tabanıyla $M = R^2$ için çarpımlar $x$ ve $y$ harflerinden oluşan kelimelerdir ve $xy \neq yx$ olur (@fig:talg-opening). $xy = yx$ yaparsak $R[x, y]$ polinom halkasını elde ederiz. $x^2 = 0$ yaparsak dış cebiri elde ederiz. Dış cebir, herhangi bir değişmeli halka üzerinde determinantı ve Fitting ideallerini verir. $x^2 = q(x)$ yaparsak Clifford cebirlerini elde ederiz. $\mathbb{C}$ ve kuaterniyonlar bunların arasındadır.

::: figure fig:talg-opening {fig=a6-talg-opening width=0.95}
$R^2$'nin tensör cebiri. $k$. satır, $T^k(R^2)$ için bir taban olan, uzunluğu $k$ olan $2^k$ kelimeyi içerir. Oklar $x \cdot yx = xyx$ çarpımını gösterir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tensör cebirinin ve serbest cebirin evrensel özelliğini kullanmak;
- $M$ serbest olmadığında da $S(M)$ ve $\Lambda(M)$ içinde hesap yapmak;
- değişmeli bir halka üzerinde determinantı kullanmak: ek matris, Cayley-Hamilton ve örten endomorfizmalar;
- bir sunum matrisinden Fitting ideallerini hesaplamak;
- bir Clifford cebirinde hesap yapmak.

## Ön koşullar

Şunlara ihtiyacınız var: [[tensor-product-modules|modüllerin tensör çarpımı]] ve [[algebra-over-ring|cebirler]] (@def:tnsm-tensor-product, @def:tnsm-algebra), [[polynomial-ring|polinom halkaları]] (@prop:pring-universal), [[module-presentation|sunum matrisleri]] (@def:modh-presentation), bir vektör uzayının [[exterior-algebra|dış cebiri]] (@thm:wedge-basis), [[quadratic-form-field|kuadratik formlar]] ve A1'deki determinant ile ek matris (@prop:adjugate).
