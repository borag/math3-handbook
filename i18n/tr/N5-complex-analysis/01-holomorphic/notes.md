---
title: Notlar
source: content/N5-complex-analysis/01-holomorphic/notes.md
source_hash: "41ca7cb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Norveçli bir harita mühendisi olan Caspar Wessel, 1797'de Danimarka Kraliyet Akademisi'nde bir bildiri okudu. Bu bildiri karmaşık sayıları düzlemin yönlü doğru parçaları olarak çiziyordu. İki doğru parçasını, uzunluklarını çarpıp açılarını toplayarak çarpıyordu, @prop:hol-polar-product ile gösterildiği gibi [@wessel1799]. Bildiri Danimarka dışında bir yüzyıl boyunca bilinmedi. Jean-Robert Argand aynı fikri 1806'da, üzerinde adı olmayan küçük bir kitapta yayımladı [@argand1806]. Gauss, dördüncü dereceden (bikuadratik) kalanlar üzerine çalışmasında karmaşık sayılar için düzlemin noktalarını kullandı. 1831 tarihli duyurusunda $a + bi$ sayılarını bir kafesin noktaları olarak açıkladı ve onlara karmaşık sayılar adını verdi [@gauss1831].

@thm:hol-cauchy-riemann içindeki denklemler d'Alembert ve Euler'in akışkanlar ve integraller üzerine çalışmalarında görülür. Cauchy da bu denklemleri sınırları karmaşık olan integralleri incelerken kullandı. Riemann, 1851 tarihli tezinde bu denklemleri karmaşık değişkenli bir fonksiyonun tanımı olarak aldı. Böyle bir fonksiyonun açıları koruduğunu gösterdi ve fonksiyonu, Laplace denklemini sağlayan gerçek ve sanal kısımlar üzerinden inceledi [@riemann1851]. @thm:hol-cr-sufficient içindeki koşul, sürekli kısmi türevlerle verilen koşuldur ve çoğu kitapta bu koşul geçer. Looman 1923'te yalnızca kısmi türevlerin varlığı bilindiğinde neyin kaldığını sordu ve @exr:hol-looman örneğini verdi [@looman1923]. Hurwitz 1898'de $\mathbb{R}^n$ üzerinde $|xy| = |x||y|$ özelliğini taşıyan bir çarpımın yalnızca $n = 1, 2, 4, 8$ için var olduğunu ispatladı [@hurwitz1898]. Kuaterniyonlar ve oktonyonlar $n = 4$ ve $n = 8$ için böyle çarpımlar verir. @exr:hol-no-three ise $n = 3$ durumunu ispatlar.

## Buradan nereye

Bölüm 2, bir karmaşık sayının üstelini, sinüsünü ve kosinüsünü kuvvet serileriyle tanımlar ve $e^{i\theta} = \cos\theta + i\sin\theta$ olduğunu ispatlar. Logaritmayı negatif gerçek eksen boyunca kesilmiş düzlemde bulur. Bu düzlemde @prop:hol-arg-continuous logaritmanın sanal kısmını verir. Bölüm 3 holomorf fonksiyonların eğriler boyunca integralini alır. Bölüm 4, holomorf fonksiyonların her mertebeden türevi olduğunu ispatlar. Bu yüzden @cor:hol-harmonic-parts içindeki ikinci türevler her zaman vardır. Bölüm 8 bu sonuçtan başlar ve diskte Dirichlet problemini çözer. Bölüm 9, Möbius dönüşümleri için Riemann küresini kullanır ve @exr:hol-inversion-sphere bu dönüşümleri $1/z$ ile tanıtır. N15, Cauchy-Riemann denklemlerinin her değişkende geçerli olduğu, birkaç karmaşık değişkenli fonksiyonları inceler.

## Başka kitaplar

[@ahlfors1979, Bölüm 1] karmaşık sayıları, küreyi ve düzlemin geometrisini ele alır. [@ahlfors1979, Bölüm 2] ise analitik fonksiyonları ve Cauchy-Riemann denklemlerini ele alır. [@steinshakarchi2003, Bölüm 1] aynı konuları daha az sayfada işler ve kuvvet serilerine geçer. [@needham2023], karmaşık türevi küçük bir dönme ve uzatma olarak çizer, @fig:hol-small-square içindeki gibi, ve bütün kitap boyunca böyle resimler kullanır. Mathlib'de karmaşık sayılar `Complex` ile gösterilir ve `Complex.normSq`, `Complex.mul_conj` ve `Complex.conj_conj` bulunur. Modül normdur ve `norm_mul` ile `norm_add_le` bulunur. Esas argüman `Complex.arg` ile gösterilir ve `Complex.neg_pi_lt_arg`, `Complex.arg_le_pi` ve `Complex.norm_mul_exp_arg_mul_I` bulunur. Genişletilmiş düzlem `OnePoint ℂ` ile gösterilir ve `onePointEquivSphereOfFinrankEq` ile `stereographic'` küreyi ve izdüşümü verir. Karmaşık türev `HasDerivAt` ve `DifferentiableAt` ile gösterilir. `HasDerivAt.real_of_complex` ve `HasDerivAt.complexToReal_fderiv` ise @thm:hol-cauchy-riemann içindeki gerçek türevi verir. Holomorf ve tam fonksiyonlar `DifferentiableOn` ve `Differentiable` ile gösterilir. `conformalAt_iff_differentiableAt_or_differentiableAt_comp_conj` ise açıları koruyan bir dönüşümün holomorf ya da antiholomorf olduğunu söyler. Mathlib'de @thm:hol-cr-sufficient ya da @thm:hol-stereographic-circles teoreminin bir biçimi yoktur [@mathlib2026].
