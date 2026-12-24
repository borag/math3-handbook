---
title: Notlar
source: content/T4-elliptic-curves/01-plane-cubics/notes.md
source_hash: "8338029e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bachet'nin 1621 tarihli basımı [@bachet1621] *Arithmetica*'yı Latince okunabilir kıldı ve şerhi, $y^2 = x^3 + c$ eğrisinin bir rasyonel noktasının iki katını veren bir kural verdi. Bu bölümün diliyle kural, @prop:cubc-fermat-tangent içindeki teğettir. @exr:cubc-fermat-tangent içindeki $x' = (x^4 - 8cx)/(4y^2)$ formülüne bugün de Bachet'nin ikiye katlama formülü denir.

Fermat, Bachet'nin basımını okudu ve gözlemlerini kenar boşluğuna yazdı. Eski çözümlerden yeni çözümler üretmek için teğetleri ve kirişleri kullandı. Problemin tam sayılardaki tek çözümünün $25 + 2 = 27$ olduğunu ileri sürdü. Eğriler için teğet yöntemi, ölümünden sonra derlenen yazılarda yer alır [@fermat1679]. Weil bu yöntemi Fermat'nın mektuplarında ve Euler'in çalışmalarında izler [@weil1984, Bölüm II]. Euler, Fermat'nın $y^2 = x^3 - 2$ hakkındaki iddiası için $a + b\sqrt{-2}$ biçimindeki sayıları kullanan bir argüman verdi. T1 aynı fikirle iddiayı ispatladı (@prop:dio-mordell-minus-two).

Newton'un 1704'te Opticks ile birlikte basılan *Enumeratio linearum tertii ordinis* adlı eseri [@newton1704] gerçek düzlem kübiklerini sınıflandırdı. Her kübiği, biri $y^2 = ax^3 + bx^2 + cx + d$ olan birkaç biçimden birine getirdi ve 72 tür saydı. Ayrıca her kübiğin, beş ıraksak parabolden birinin izdüşümü olduğunu gördü. @exr:cubc-newton içindeki beş biçim onundur.

Poincaré'nin 1901 tarihli, cebirsel eğrilerin aritmetiği üzerine uzun makalesi [@poincare1901] kiriş-teğet kuralını bir yapıya dönüştürdü. Bir kübiğin rasyonel noktalarını kuralın altında kapalı bir küme olarak inceledi ve diğer bütün noktaların kendilerinden elde edildiği en az nokta sayısını sordu. Bölüm 4'teki rank, serbest kısmın üreteçlerinin sayısıdır. Mordell 1922'de sonlu sayıda noktanın yettiğini ispatladı.

## Buradan nereye

Bölüm 2, kiriş-teğet kuralının, tekil olmayan bir Weierstrass kübiğinin noktalarını $O$ sıfır olmak üzere bir değişmeli grup yaptığını ispatlar. Birleşme özelliğinin ispatı, iki kübiğin kesiştiği dokuz noktayı kullanır; bu, @rem:cubc-bezout içindeki $d = e = 3$ durumudur. $O$ noktasıyla birlikte tekil olmayan bir Weierstrass kübiği bir [[elliptic-curve|eliptik eğri]]dir ve $\mathbb{C}$ üzerinde N5'teki karmaşık tordur. Bölüm 4, @exr:cubc-chord-sequence içindeki paydaların büyümesini bir noktanın yüksekliğiyle ölçer.

Genel hâliyle Bézout teoremi ve bir eğrinin cinsi, cebirsel geometriye aittir. Tekil olmayan bir düzlem kübiğinin cinsi 1'dir. Bu yüzden hiçbir tekil olmayan düzlem kübiği hiçbir cisim üzerinde rasyonel değildir. $y^2 = x^3 - x$ eğrisinin kendisi ise karakteristik 2'de tekildir.

Mathlib'de [@mathlib2026] `WeierstrassCurve`, bir halka üzerinde bir Weierstrass denklemidir ve `WeierstrassCurve.Affine.Equation` bir noktanın onun üzerinde olduğunu söyler. `WeierstrassCurve.Affine.Nonsingular` ve `WeierstrassCurve.Affine.nonsingular_iff`, @thm:cubc-singular-test içindeki gradyan testidir. @sec:cubc-chord-tangent içindeki formüller `WeierstrassCurve.Affine.slope`, `WeierstrassCurve.Affine.addX` ve `WeierstrassCurve.Affine.negY` olarak yer alır. Projektif biçim `WeierstrassCurve.Projective` olarak yer alır.

## Başka kitaplar

[@silvermantate2015, Bölüm 1 ve Ek A] aynı konuları kapsar: kiriş-teğet kuralı, Weierstrass kübikleri üzerindeki formüller, projektif düzlem ve ispatıyla birlikte Bézout teoremi. Weil [@weil1984], Diofantos'tan Euler'e uzanan tarihi anlatır ve kübiklerin aritmetiğini Fermat'nın mektuplarında ele alır.
