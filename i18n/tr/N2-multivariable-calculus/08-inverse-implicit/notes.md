---
title: Notlar
source: content/N2-multivariable-calculus/08-inverse-implicit/notes.md
source_hash: "068703b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kapalı fonksiyonlar, kalkülüs kadar eskidir. Newton ve Leibniz, $F(x, y) = 0$ eğrisinin eğimini, @eq:inv-implicit-derivative eşitliğindeki gibi denklemin türevini alarak buldu ve bir $y = \varphi(x)$ fonksiyonunun var olup olmadığını sormadı. Krantz ve Parks'ın kitabı teoremin tarihçesini anlatır [@krantz2013, Bölüm 2]. Cauchy, kuvvet serisiyle verilen fonksiyonlar için ilk varlık ispatını verdi. Dini, 1870'lerde Pisa'daki derslerinde, @thm:implicit-function-two-variables teoremindeki $F_y \ne 0$ varsayımıyla, $C^1$ sınıfından gerçek fonksiyonlar için olan sürümü verdi. Jacobi, 1841'de $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantını inceledi [@jacobi1841]. Bu determinantın, ancak ve ancak fonksiyonlar bağımlı ise, yani biri diğerlerinin fonksiyonu ise sıfır olduğunu gösterdi. Bu determinant, ters fonksiyon teoreminin koşuludur.

@sec:inv-inverse kısmındaki ispat, bir denklemi ardışık yaklaşımlarla çözer. Goursat bu yöntemi 1903'te, kapalı fonksiyon teoremini kuvvet serisi kullanmadan ispatlamak için kullandı [@goursat1903]. Banach, 1922 tarihli tezinde büzülme ilkesini tam bir normlu uzayda ifade etti [@banach1922] ve @thm:contraction-rn teoremindeki ilke şimdi onun adını taşır.

Sistemler için Newton yöntemi, Newton ve Raphson'un tek denklem için geliştirdiği yöntemlere dayanır. Kantorovich 1948'de, başlangıçtaki koşulların, önceden bilinen bir çözüm olmadan bir çözümü ve yöntemin yakınsamasını verdiğini ispatladı [@kantorovich1948]. Bu, @exr:inv-kantorovich alıştırmasındaki teoremdir. Cayley 1879'da, karmaşık düzlemde hangi başlangıç noktalarının Newton yöntemini hangi köke götürdüğünü sordu [@cayley1879]. İkinci dereceden durumu çözdü, üçüncü dereceden durumu ise zor buldu. @fig:inv-newton-basins içindeki resim gibi havza resimleri, bir yüzyıl sonra bilgisayarla geldi.

## Buradan nereye

Bölüm 9, Lagrange çarpanlarını temellendirmek için kapalı fonksiyon teoremini kullanır: bir regüler değerin düzey kümesinde, @prop:tangent-space-kernel önermesindeki teğet uzay, hareket edebileceğiniz yönlerin kümesidir. Bir ekstremumda fonksiyonun gradyanı bu uzaya diktir. Bölüm 11, katlı integralde değişken değiştirmeyi bir difeomorfizmayla yapar ve ters fonksiyon teoremi bir dönüşümün ne zaman difeomorfizma olduğunu söyler. Regüler değerlerin düzey kümeleri, diferansiyel geometrinin ana nesneleri olan manifoldların ilk örnekleridir ve ters fonksiyon teoremi ile kapalı fonksiyon teoremi, manifold teorisini işleten araçlardır. Sistemler için Newton yöntemi, sayısal analizde doğrusal olmayan denklemlerin standart çözücüsüdür ve optimizasyon ile diferansiyel denklemler ciltlerinde yeniden karşımıza çıkar.

## Başka kitaplar

[@rudin1976, Bölüm 9], iki teoremi de büzülme ilkesiyle birkaç sayfada ispatlar. [@spivak1965, Bölüm 2] daha da kısadır. [@munkres1991, Bölüm 2] ve [@apostol1974, Bölüm 13], bu bölümün düzeyinde tam ispatlar verir. [@hubbard2015, Bölüm 2], ters fonksiyon teoremini Kantorovich'in Newton yöntemi üzerine teoreminden ispatlar. Bu yaklaşım, $V$ ve $W$ kümelerinin büyüklükleri için açık değerler verir. [@krantz2013], kapalı fonksiyon teoremi üzerine, tarihçesi ve sonsuz boyutlardaki sürümleriyle birlikte yazılmış bütün bir kitaptır. [@ortega2000], denklem sistemleri için Newton yöntemi ve öteki yinelemeli yöntemler üzerine standart metindir.
