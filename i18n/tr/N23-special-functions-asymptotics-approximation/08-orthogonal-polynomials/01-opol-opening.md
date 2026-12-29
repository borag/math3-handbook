---
title: Üç nokta yeter
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/01-opol-opening.md
source_hash: "41932e25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$I = \int_{-1}^1 e^x \, dx$'i fonksiyonun üç değerinden bulmak istiyoruz. Cevabı biliyoruz: $I = e - \frac1e = 2.350402387$. Demek ki hatayı ölçebiliriz. Simpson kuralı iki ucu ve ortayı alır:
$$ \tfrac13 \big( e^{-1} + 4 e^0 + e^1 \big) = 2.362053757 . $$
Hata $1.17 \cdot 10^{-2}$'dir. Şimdi başka üç nokta ve başka ağırlıklar alırız:
$$ \tfrac59 \, e^{-\sqrt{3/5}} + \tfrac89 \, e^0 + \tfrac59 \, e^{\sqrt{3/5}} = 2.350336929 . $$ {#eq:opol-three-point}
Hata $6.5 \cdot 10^{-5}$'tir. Fonksiyonu aynı sayıda kez çağırdık ve hata 178 kat daha küçük. @fig:opol-simpson resminin (a) kısmı iki kuralın düğümlerini gösterir.

(b) kısmı nedenini gösterir. İki kural da $x$'in düşük kuvvetleri için kesindir, ama ikinci kural bunların daha fazlası için kesindir. $m$ tek sayı ise iki kural da doğru değeri, yani 0'ı verir. $m = 4$ için Simpson kuralı $\frac25$ yerine $\frac23$ verir. @eq:opol-three-point kuralı, derecesi en çok 5 olan bütün polinomlar için kesindir. $e^x$ için değerin çoğunu ilk kuvvetler taşır.

## Neden bu noktalar

$x_1$, $x_2$, $x_3$ üç farklı nokta ve $q(x) = (x - x_1)(x - x_2)(x - x_3)$ olsun. Noktaların her seçimi için, derecesi en çok 2 olan bütün $f$ polinomları için
$$ \int_{-1}^1 f(x) \, dx = \sum_{k=1}^3 w_k f(x_k) $$ {#eq:opol-rule-three}
eşitliğini sağlayan $w_1$, $w_2$, $w_3$ ağırlıkları vardır: interpolasyon polinomunun integralini alırız. Şimdi $f$'nin derecesi 5'e kadar olsun. $q$'ya böleriz. Demek ki $g$ ve $r$'nin dereceleri en çok 2 olmak üzere $f = q g + r$'dir. $q(x_k) = 0$ olduğundan kural birinci parçayı görmez:
$$ \sum_{k=1}^3 w_k f(x_k) = \sum_{k=1}^3 w_k r(x_k) = \int_{-1}^1 r \, dx = \int_{-1}^1 f \, dx - \int_{-1}^1 q g \, dx . $$

Demek ki @eq:opol-rule-three, 5. dereceye kadar bütün polinomlar için ancak ve ancak şu koşul sağlanıyorsa geçerlidir:
$$ \int_{-1}^1 q(x) \, g(x) \, dx = 0 \qquad \text{derecesi en çok 2 olan bütün } g \text{ polinomları için.} $$ {#eq:opol-orthogonal-three}
Bu yalnızca $q$ üzerine bir koşuldur. $q$'nun daha düşük dereceli bütün polinomlara ortogonal olduğunu söyler. $q(x) = x^3 - \frac35 x$ polinomu bunu sağlar. Fonksiyonlar tek fonksiyon olduğundan $q$'nun ve $x^2 q$'nun integralleri 0'dır ve
$$ \int_{-1}^1 x \, q(x) \, dx = \frac25 - \frac35 \cdot \frac23 = 0 . $$
Sıfırları $0$ ve $\pm\sqrt{3/5}$'tir. Ağırlıklar 1 ve $x^2$ kuvvetlerinden çıkar: dıştaki düğümlerde eşit $w$ ağırlıklarıyla $2w + w_2 = 2$ ve $2w \cdot \frac35 = \frac23$'tür. Demek ki $w = \frac59$ ve $w_2 = \frac89$'dur.

$q$ polinomu yeni değildir. @def:frob-legendre-poly içindeki $P_3(x) = \frac12(5x^3 - 3x)$ Legendre polinomu $\frac52 q$'dur ve @thm:frob-legendre-orthogonal onun $P_0$, $P_1$ ve $P_2$'ye ortogonal olduğunu söyler. İyi düğümler $P_3$'ün sıfırlarıdır.

## Sorular

Bu düşünce birçok soru bırakır. İntegralin bir ağırlığı varsa, örneğin $\int e^{-x^2} f(x) \, dx$ ise, ya da integral sonsuz sayıda nokta üzerinden bir toplamsa, $P_3$'ün yerini ne alır? Sıfırlar her zaman gerçek ve farklı mıdır ve ağırlığın yaşadığı yerde mi bulunurlar? Ağırlıklar pozitif midir? Hata ne kadar büyüktür? Basamak kaybetmeden 100 düğümü nasıl buluruz?

Hepsinin tek bir cevabı vardır. Momentleri sonlu olan her pozitif ölçü için, birbirine ortogonal olan bir $p_0, p_1, p_2, \dots$ polinomlar dizisi vardır. Bunlar üç terimli bir indirgeme bağıntısını sağlar ve bu bağıntının sayıları bir matris oluşturur. Matris her şeyi bilir: özdeğerleri düğümlerdir, özvektörleri ağırlıkları verir ve girdileri sınırlıysa ölçüyü sabit bir çarpan farkıyla belirler. Legendre, Hermite, Laguerre ve Jacobi'nin klasik polinomları, bütün sayılar için formüllerimizin de olduğu durumlardır.

::: check chk:opol-opening
1. Simpson kuralı ve @eq:opol-three-point kuralı $\int_{-1}^1 x^4 \, dx$ için hangi değerleri verir? İkinci kural $\int_{-1}^1 x^6 \, dx$ için hangi değeri verir?
2. $[0, 2]$ üzerinde üç düğümlü ve 5. dereceye kadar kesin olan bir kuralın düğümleri ve ağırlıkları nedir?
3. $[-1, 1]$ üzerinde üç düğümlü hiçbir kural neden 6. dereceden bütün polinomlar için kesin olamaz?
:::
