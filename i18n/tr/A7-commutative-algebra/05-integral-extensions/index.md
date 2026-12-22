---
title: "Tam genişlemeler, yukarı çıkma ve aşağı inme"
source: content/A7-commutative-algebra/05-integral-extensions/index.md
source_hash: "c98792b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\omega = (1 + \sqrt{-3})/2$ sayısı $\mathbb{Z}[\sqrt{-3}]$ içinde değildir, yine de bir tam sayı gibi davranır. $\sqrt{-3}$ nasıl $x^2 + 3$'ün bir köküyse, o da katsayıları tam sayılar olan monik bir polinomun, $x^2 - x + 1$'in bir köküdür. $\mathbb{Z}[\omega]$ halkası $\mathbb{Z}[\sqrt{-3}]$'ü indeksi $2$ olacak biçimde içerir (@fig:intx-opening). A4, tek türlü çarpanlamanın küçük halkada geçersiz, büyük halkada geçerli olduğunu gösterdi. Hangi sayılar tam sayı diye anılmayı hak eder ve büyük halkanın asalları küçük halkanınkilerin üzerinde nasıl görünür?

::: figure fig:intx-opening {fig=a7-intx-opening width=0.6}
$\omega = (1 + \sqrt{-3})/2$ olmak üzere, karmaşık düzlemde $\mathbb{Z}[\omega]$ kafesi. Dolu noktalar, indeksi $2$ olan $\mathbb{Z}[\sqrt{-3}]$ alt kafesini oluşturur. $\omega$'nın kendisi gibi içi boş noktalar, $b$'si tek sayı olan $a + b\omega$ sayılarıdır.
:::

Bu bölümün yanıtı tam olmadır. Bir eleman, bir halka üzerindeki monik bir polinomun kökü olduğunda o halka üzerinde tamdır. Tam elemanlar bir halka oluşturur ve bir tamlık bölgesi, kesirler cisminin bütün tam elemanlarını zaten içerdiğinde tam kapalıdır. Bir tam genişleme üzerinde asallar, $\mathbb{Z} \subset \mathbb{Z}[i]$ için davrandıkları gibi davranır. Her asalın üstünde bir asal vardır, zincirler yukarıya doğru yükseltilir ve tam kapalı bir taban üzerinde aşağıya doğru da yükseltilir. Demek ki iki halkanın boyutu aynıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir elemanın tam olup olmadığına, monik bir polinomla ya da sonlu bir modülle karar vermek ve determinant hilesini kullanmak;
- $\mathbb{Z}$'nin bir $\mathbb{Q}(\sqrt d)$ kuadratik cismi içindeki ve $k[x^2, x^3]$'ün $k(x)$ içindeki tam kapanışını bulmak;
- bir tek türlü çarpanlama bölgesinin tam kapalı olduğunu ve tam kapalı olmanın yerel bir özellik olduğunu ispatlamak;
- üstte bulunmayı, yukarı çıkmayı, karşılaştırılamazlığı ve aşağı inmeyi ifade edip ispatlamak ve bir tam genişlemenin boyutu koruduğunu çıkarmak;
- $\mathbb{Z}[i]$'nin $2$, $3$ ve $5$ üzerindeki asallarını bu teoremlerin bir örneği olarak okumak;
- sonlu ayrılabilir bir genişlemedeki tam kapanışın sonlu bir modül olduğunu iz formuyla ispatlamak ve kuadratik bir halkanın diskriminantını hesaplamak.

## Ön koşullar

A4'ten [[quadratic-integer-ring|kuadratik tam sayılar halkaları]] ve [[ring-norm|norm]] (Bölüm 3) ve Gauss asallarıyla birlikte [[unique-factorization-domain|tek türlü çarpanlama bölgeleri]] (Bölüm 4) gerekir. [[noetherian-module|Noether modülleri]] de gerekir (A4, Bölüm 11). A4'ten ayrıca maksimal ideallerin varlığı (Bölüm 2), $k[x, y]$ içinde tek türlü çarpanlama (Bölüm 5) ve Çin kalan teoremi (Bölüm 7) gerekir. Smith normal biçimi ve serbest modüllerin alt modülleri A4, Bölüm 9'dan gelir. A5'ten [[element-minimal-polynomial|minimal polinom]] ve [[field-trace|cisim izi]] (Bölüm 1) ve [[primitive-element-theorem|ilkel eleman teoremi]] ile birlikte [[separable-extension|ayrılabilir genişlemeler]] (Bölüm 4) gerekir. A6'dan, arkasındaki [[adjugate|ek matris]] ile birlikte değişmeli bir halka üzerinde Cayley-Hamilton teoremi (Bölüm 8) ve yerelleştirmenin tam (exact) olduğu (Bölüm 7) gerekir. Bu kitaptan [[prime-spectrum|spektrum]] ve [[krull-dimension|Krull boyutu]] (Bölüm 1) ve [[local-property|yerel özellikler]] ve [[ring-map-fibre|lifler]] ile birlikte [[ring-localization|yerelleştirme]] (Bölüm 2) gerekir.
