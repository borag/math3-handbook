---
title: "Hahn-Banach teoremi"
source: content/N7-functional-analysis/04-hahn-banach/index.md
source_hash: "01f73c9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde $M$ birinci eksen ve $f(t, 0) = t$ olsun. $\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ normlarının her biri için $\lVert (t, 0) \rVert = |t|$'dir, dolayısıyla $f$'nin $M$ üzerindeki normu $1$'dir. Bütün düzlem üzerindeki $F(x, y) = x + c y$ fonksiyonellerinden hangileri $f$'yi aynı $1$ normuyla genişletir? Yanıt norma bağlıdır. @fig:hahn-opening içindeki resim bunu gösteriyor.

::: figure fig:hahn-opening {fig=n7-hahn-opening width=0.95}
$\lVert \cdot \rVert_1$, $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ normlarının birim yuvarları ve $(1, 0)$ noktasından geçip yuvarı bir yanda bırakan $x + c y = 1$ doğruları. $\lVert \cdot \rVert_1$ için her $c \in [-1, 1]$ böyle bir doğru verir. Öteki iki norm için yalnızca $c = 0$ verir. Gri doğrular $c = \pm\frac12$ doğrularıdır.
:::

$F$ fonksiyonelinin normu, ancak ve ancak $F = 1$ doğrusu birim yuvara $(1, 0)$ noktasında değiyor ve onu kesip geçmiyorsa $1$'dir. Yuvarın bir köşesi, $c$ değerlerinden oluşan bütün bir doğru parçasına izin verir. Her durumda en az bir genişleme vardır.

Bu bölüm, her normlu uzayın her alt uzayında, aynı normlu bir genişlemenin her zaman var olduğunu ispatlar. Bu, Hahn-Banach teoremidir. Teoremin, bir fonksiyoneli bir alt doğrusal fonksiyonelin altında kalarak genişleten bir analitik biçimi ve iki dışbükey kümeyi kapalı bir hiperdüzlemle ayıran bir geometrik biçimi vardır. Bu iki biçim, sonraki bölümlerdeki dualitenin büyük kısmını verir. Bir normlu uzayın, noktalarını ayırmaya yetecek kadar fonksiyoneli olduğunu, bir uzayın kendi ikinci duali içinde izometrik olarak yer aldığını ve $\ell^\infty$'un, $\ell^1$'in vermediği bir fonksiyoneli olduğunu gösterirler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu boyutlu bir uzayda, bir fonksiyonelin aynı normlu bütün genişlemelerini, bir adımlık genişlemenin aralığıyla bulmak;
- Hahn-Banach teoremini Zorn lemmasıyla, ayrılabilir bir uzayda ise onsuz ispatlamak;
- bir vektörün normuna ulaşan bir fonksiyonel bulmak ve kapalı bir alt uzaya uzaklığı, alt uzayın sıfırlayanından hesaplamak;
- bir normlu uzayı ikinci duali içine izometrik olarak gömmek ve tamlamasını orada bir kapanış olarak elde etmek;
- dışbükey bir kümenin Minkowski fonksiyonelini hesaplamak ve iki dışbükey kümeyi kapalı bir hiperdüzlemle ayırmak;
- bir Banach limiti kurmak ve onu kullanarak $\ell^\infty$'un dualinin $\ell^1$'den daha büyük olduğunu göstermek.

## Ön koşullar

A2'den Zorn lemması (@thm:fld-zorn), dual uzaylar ve ikinci duale değerlendirme dönüşümü (@def:dual-space, @def:dual-evaluation-map) ve sıfırlayanlar (@def:dual-annihilator) gerekir. N3'ten normlu uzaylar, sınırlı doğrusal dönüşümler ve operatör normu (@def:nsp-normed-space, @def:nsp-bounded-operator, @def:nsp-operator-norm) gerekir. Ayrıca @cor:nsp-finite-dim içindeki sonlu boyut olguları gerekir. Bölüm 1'den $\ell^p$, $c$ ve $c_0$ uzayları, tamlama (@thm:bsp-completion) ve tümlenmiş alt uzaylar (@def:bsp-complemented) gerekir. Bölüm 3'ten bir normlu uzayın $X^*$ duali (@def:bop-dual) ve $\ell^1$, $\ell^p$ ve $c_0$ uzaylarının dualleri gerekir.

Kısım 4.2'nin karmaşık uzaylar üzerine olan parçası dışında, önceki bölümlerdeki gibi skalerler gerçektir. Bir normlu uzay üzerindeki fonksiyonel, doğrusal fonksiyonel demektir; sınırlı olduğunda bunu belirtiriz.
