---
title: Düzlemin ötesi
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/07-pbt-next.md
source_hash: "162ad2e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Poincaré-Bendixson teoremi, düzlemdeki bir sistemin sınırlı çözümlerinin basit bir geleceği olduğunu söyler: çözümler denge noktalarında, periyodik yörüngelerde ya da denge noktalarından ve yörüngelerden oluşan zincirlerde yerleşir. Teoremin ispatı Jordan eğri teoremine dayanır. Bu kısım, bu teoremin geçerli olmadığı ve sonucun da onunla birlikte geçersiz olduğu iki sistemi gösterir.

## Simit üzerinde bir akış

$\mathbb{T}^2 = \mathbb{R}^2 / \mathbb{Z}^2$ simidi, karşılıklı kenarları yapıştırılmış $[0, 1]^2$ karesidir. Her iki değişkende $1$ periyotlu periyodik olan $\mathbb{R}^2$ üzerindeki bir alan, simit üzerinde bir akış tanımlar. Sabit alanı alın:
$$ \theta_1' = 1 , \qquad \theta_2' = a , $$
çözümleri $(\theta_1 + t, \theta_2 + a t)$ olup $1$ modülüne göre alınır. Bu akışın denge noktası yoktur. $a = p/q$ rasyonel ise her yörünge $q$ periyotludur. $a$ irrasyonel ise hiçbir yörünge periyodik değildir ve her yörünge simitte yoğundur. Yörüngenin $t = 0, 1, 2, \dots$ anlarındaki noktaları, $\theta_1 = \theta_1(0)$ çemberi üzerinde, $1$ modülüne göre $\theta_2(0) + k a$ yüksekliklerinde bulunur. @exr:pbt-torus gereğince bu yükseklikler $[0, 1]$ içinde yoğundur. Dolayısıyla her $\boldsymbol{\xi}$ için $\omega(\boldsymbol{\xi})$ bütün simittir. Bu, denge noktası içermeyen ve periyodik yörünge olmayan kompakt bir değişmez kümedir.

@thm:pbt-monotone teoreminin ispatı burada çöker. $\theta_1 = 0$ çemberi, her yörüngenin birim zamanda bir kez kestiği bir transversaldır. Ama bir yörünge yayından ve bu çemberin bir parçasından oluşan kapalı bir eğri simidi ikiye ayırmaz. Bu yüzden yörünge çembere, önceki kesişimlerinin herhangi bir yanından geri dönebilir ve kesişim noktalarının monoton olması gerekmez.

## Üç boyut

$\mathbb{R}^3$ içinde kapalı bir eğri uzayı hiç ayırmaz ve sınırlı çözümler çok daha karmaşık olabilir. $\sigma = 10$, $\beta = 8/3$ ve $\rho = 28$ için @eq:dep-lorenz Lorenz sisteminin, @prop:dep-lorenz-bounded gereğince sınırlı çözümleri vardır. Üç denge noktasının hepsi kararsızdır ve hesaplanan çözümler ne bir denge noktasında yerleşir ne de bir periyodik yörüngeye yaklaşır. Çözümler, sıfır hacimli bir kümeye, yani Lorenz çekicisine yakın kalır: iki aşikâr olmayan denge noktasından birinin etrafında birkaç kez dolanır, rastgele görünen bir sırayla diğerine geçer. Yakın çözümler, Bölüm 4'te gösterildiği gibi, üstel hızla birbirinden ayrılır. Tucker 2002'de bilgisayar destekli bir ispatla çekicinin var olduğunu ve bu hassas bağımlılığı taşıdığını ispatladı.

Böylece teorem, otonom sistemlerin sınırlı çözümlerinin uysal olduğu düzlemle, kaosun mümkün olduğu yüksek boyutlar arasındaki sınırı belirler. $x'' + b x' + \sin x = A \cos \omega t$ gibi zorlanmış bir osilatör düzlemde bir sistemdir ama otonom değildir. Zamanı üçüncü bir değişken olarak eklemek onu üç boyutta otonom yapar ve çözümleri kaotik olabilir.

## Sonraki adım

Bu, N4'ün son bölümüdür. Konularını sürdüren ciltler şunlardır.

- N10 Dinamik Sistemler (N4 ve G1'den sonra), akışları ve dönüşümleri nesne olarak inceler. Konuları arasında yapısal kararlılık, çatallanmalar, yüksek boyutlarda Poincaré dönüşümü, at nalı, Lorenz çekicisi ve simit üzerindeki akışlar vardır.
- N9 Kısmi Diferansiyel Denklemler (N4 ve N8'den sonra), klasik denklemleri Bölüm 8'deki Sturm-Liouville problemlerine ayırır ve birinci mertebeden denklemlerin karakteristikleri için Bölüm 3'teki varlık teorisini kullanır.
- N23 Özel Fonksiyonlar (N4 ve N8'den sonra), Bessel, Legendre, Hermite ve Airy fonksiyonlarını, Bölüm 6'daki seri çözümlerinden asimptotik biçimleriyle birlikte geliştirir.
- C8 Klasik Mekanik (N4 ve G4'ten sonra), hareket denklemlerini Bölüm 11'deki korunum yasalarıyla ve Bölüm 10'daki kararlılık teorisiyle Hamilton sistemleri olarak yazar.
- C1 Sayısal Analiz, @sec:foe-numerics kısmındaki yöntemleri adım uzunluğunun denetimi, katı denklemler ve periyodik yörüngelerin hesaplanmasıyla birlikte derinlemesine ele alır.
- N5, Bölüm 6'daki seri yöntemini karmaşık tanım bölgesinde sürdürür.

::: check chk:pbt-next
1. Simit üzerindeki, $a = 2/3$ olan akışta her yörüngenin periyodu nedir ve $\omega(\boldsymbol{\xi})$ nedir?
2. @thm:pbt-poincare-bendixson teoreminin ispatının hangi adımı simit üzerinde çöker?
3. Poincaré-Bendixson teoremi zorlanmış sarkaç için kaosu neden dışlamaz?
:::
