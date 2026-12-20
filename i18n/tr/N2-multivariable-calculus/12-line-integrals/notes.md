---
title: Notlar
source: content/N2-multivariable-calculus/12-line-integrals/notes.md
source_hash: "fe4dd9cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$P \, dx + Q \, dy$ ifadesinin tam olup olmadığını sınayan $\partial P / \partial y = \partial Q / \partial x$ koşulu, vektör alanlarından daha eskidir. Bu koşul, Clairaut'nun 1739 ve 1740 tarihli diferansiyel denklemler üzerine yazılarında görülür [@katz1981]. Orada koşul, $P \, dx + Q \, dy = 0$ denkleminin $f(x, y) = \text{sabit}$ biçiminde bir çözümü olup olmadığını belirler. Eğriler boyunca alınan integraller on dokuzuncu yüzyılda başlı başına bir araç oldu. Green, Cauchy ve Riemann bunları düzlemdeki integraller için kullandı ve bu integraller, kütle çekimi ile elektriğin potansiyel teorisinin bir parçasıdır. Gradyanı bir kuvvet olan fonksiyon için potansiyel sözcüğü 1828'de Green'e, 1840'ta Gauss'a dayanır [@green1828; @gauss1840].

@thm:poincare-lemma teoreminin bir merkezden çıkan doğru parçaları boyunca alınan integralle ispatı, diferansiyel formlar için Poincaré lemmasının standart ispatıdır. Poincaré, çift katlı integraller üzerine 1886 ve 1887 tarihli yazılarında yüzeyler üzerindeki bu türden integralleri inceledi [@poincare1887]. Vito Volterra lemmayı $n$ boyutta 1889'da ifade etti ve ispatladı [@volterra1889; @samelson2001]. Açı alanı, tam olmayan bir kapalı alanın ilk örneğidir. Bir açık küme üzerinde bu türden bağımsız örneklerin sayısı o kümenin deliklerini ölçer ve bu fikir yirminci yüzyılın de Rham kohomolojisine dönüştü.

Gauss'un 1799 tarihli tezi, cebirin temel teoreminin düzlem eğrilerinin geometrisine dayanan bir ispatını verdi [@gauss1799]. Polinomun gerçek ve sanal kısımlarının 0 olduğu eğrilere orijinden uzakta ve büyük bir çemberin içinde baktı ve bu eğrilerin kesişmesi gerektiğini savundu. Bu eğrilerin davranışına dair bazı adımlar, kendi zamanının ölçütlerine göre bile ispatlanmamıştı [@smale1981]. Alexander Ostrowski bu boşluğu 1920'de kapattı [@ostrowski1920]. @exr:li-fta ispatı, dolanım sayısı ve eğrilerin bir homotopisi ile aynı fikrin modern biçimidir. 1799 tarihli tez, Gauss'un ilk ispatıdır. 1816'da başka yöntemlerle iki ispat daha verdi, 1849'da da ilkinin eğrilerine geri dönen dördüncü bir ispat verdi.

## Buradan nereye

Bölüm 13, düzlemsel bir bölgenin sınırı boyunca alınan eğrisel integrali bölge üzerinde bir çift katlı integrale dönüştüren Green teoremini ispatlar. Bu teorem @exr:li-ellipse-circulation ve @ex:li-square örneklerini açıklar ve basit bir kapalı eğrinin dolanım sayısını hesaplar. Bölüm 14 ve 15 yüzeyler üzerinde integral alır ve uzayda Stokes ve Gauss teoremlerini ispatlar. Bölüm 16 $P \, dx + Q \, dy$ ifadesini 1. dereceden bir diferansiyel form olarak, bu bölümün kapalı alanlarını kapalı formlar olarak, korunumlu alanları da tam formlar olarak yazar. Karmaşık analiz üzerine bir cilt, karmaşık düzlemde eğrisel integralleri kullanır ve dolanım sayısı argüman ilkesini ve rezidü teoremini verir. Topolojide dolanım sayısı, çemberin kendisine bir dönüşümünün derecesidir ve noktası çıkarılmış düzlemde bazı ilmeklerin bir noktaya büzülemeyeceğini gösterir.

## Başka kitaplar

[@fulton1995, Kesim I], düzlem kümelerinin eğrisel integralleri ve dolanım sayıları üzerine kurulu ilk bir topoloji dersi oluşturur ve bunlarla cebirin temel teoremini ve Jordan eğri teoremini ispatlar. [@spivak1965, Bölüm 4], aynı doğru parçaları boyunca alınan integralle yıldız biçimli kümeler üzerinde her dereceden formlar için Poincaré lemmasını ispatlar. [@munkres1991, Bölüm 6] ve [@hubbard2015, Bölüm 6], eğrisel integralleri formların eğriler üzerindeki integralleri olarak ele alır ve lemmayı aynı biçimde ispatlar. Mathlib'de bir yol boyunca $1$-formun eğrisel integrali `curveIntegral` olarak, bir parametreye göre integralin türevi ise `hasFDerivAt_integral_of_dominated_of_fderiv_le` olarak bulunur [@mathlib2026].
