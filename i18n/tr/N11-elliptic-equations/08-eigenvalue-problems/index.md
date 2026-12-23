---
title: "Özdeğer problemleri"
source: content/N11-elliptic-equations/08-eigenvalue-problems/index.md
source_hash: "f6ee621e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir davulun yarısına bir kurşun şerit yapıştırın ve davula vurun. Ton daha pestir, bu kadarı açık. Ama davulun sonsuz sayıda tonu vardır. Bunlar hâlâ sonsuza giden bir liste oluşturur mu? Her biri alçalır mı? Ve zar nerede hareketsizdir?

N9 böyle soruları $-\Delta u = \lambda u$ için cevapladı. Bu bölüm onları genel operatörler için cevaplıyor. Birinci parçada sürpriz yoktur: operatör simetrikse, katsayılar sıçrasa bile, N7'nin teoremleri tam bir özfonksiyonlar sistemi verir.

::: figure fig:eei-opening {fig=n11-eei-opening width=0.95}
Sol yarısındaki yoğunluğu $1$, sağ yarısındaki yoğunluğu $4$ olan $(0, 1)^2$ kare davulu. (a) Birinci özfonksiyonun düzey eğrileri. Kesikli çizgi yarıları ayırır. (b) $y = \frac12$ boyunca kesiti, kesiksiz, ve homojen bir davul için $\sin \pi x$ kesiti, kesikli. En büyük değer ağır yarıya, $x = 0.626$'ya kayar.
:::

Sonra simetrik durumdan ayrılıyoruz. Bir ırmaktaki mürekkep damlası yayılır ve akıntıyla birlikte gider; operatörün bir $b \cdot \nabla u$ terimi vardır. $uv$'nin integrali onu simetrik yapmaz, genel olarak başka hiçbir iç çarpım da yapmaz ve özdeğerlerin çoğu karmaşık olabilir. Ama bunlardan biri her zaman gerçektir, özfonksiyonu pozitiftir ve maksimum ilkesinin geçerli olup olmadığını o belirler. Bölüm 5'in maksimum ilkesiyle Bölüm 6'nın kestirimleri burada buluşur.

Son parçada denklemin kendisi doğrusal değildir: $-\Delta u = f(u)$. Bir minimum pozitif bir çözüm verir, bir integral özdeşliği bazı denklemlerin böyle bir çözümü olmadığını gösterir ve düzlemde De Giorgi'nin bir sanısının bir durumunu ispatlarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki problemin özdeğerlerini min-max formülüyle karşılaştırmak;
- sürüklenmesi olan bir operatörün esas özdeğerini bulmak ve maksimum ilkesini onunla test etmek;
- bir özfonksiyonun düğüm bölgelerini saymak ve sayılarını sınırlamak;
- bölge hareket ettiğinde bir özdeğerin nasıl değiştiğini hesaplamak;
- $-\Delta u = |u|^{p-2} u$'nun pozitif çözümlerini bulmak ve hangi $p$ için böyle bir çözümün olmadığını göstermek;
- $-\Delta u = f(u)$'nun bir çözümünün kararlı olup olmadığına karar vermek.

## Ön koşullar

Bölüm 1-4'ten: sıfır sınır değerleri (@prop:esb-zero-rules), kompaktlık (@thm:esm-rellich-kondrachov), zayıf çözümler (@def:ewk-weak-solution) ve pürüzsüz çözümler (@cor:edq-smooth). Bölüm 5'ten: Hopf lemması (@lem:emx-hopf), @cor:emx-positive biçimindeki güçlü maksimum ilkesi ve pozitif üst çözümler (@prop:emx-supersolution). Bölüm 6'dan: @thm:esc-solvability, @cor:esc-fredholm ve @prop:esc-semilinear. Bölüm 7'den: @thm:ecz-solvability. N7'den: spektral teorem (@thm:cst-spectral), min-max ilkesi (@thm:cst-min-max) ve Schauder sabit nokta teoremi (@thm:fred-schauder-fixed-point). N9, Bölüm 7'den: $-\Delta$'nın özfonksiyonları (@thm:psv-eigenfunctions).

İndissiz $\lVert \cdot \rVert$ normu $L^2(U)$'nun normudur. Karmaşık olduklarını söylediğimiz yerler dışında bütün fonksiyonlar gerçek değerlidir.
