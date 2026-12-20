---
title: "Jeodezikler"
source: content/G3-curves-and-surfaces/08-geodesics/index.md
source_hash: "85805326"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir düzlemde düz doğrular en kısa yollardır ve direksiyonunu düz tutan bir araba bunlardan birini izler. Eğri bir yüzeyde düz doğru yoktur, ama ikinci tanım yine de anlamlıdır. İvmesinin yüzey boyunca hiçbir bileşeni olmayan bir eğri, yüzeyden bakıldığında dönmez. Böyle bir eğri bir jeodeziktir. Bir kürenin büyük çemberleri jeodeziktir, bir silindirin helisleri de öyledir. @fig:geo-opening içindeki resim, bir simidin hepsi aynı noktadan başlayan jeodeziklerini gösterir.

::: figure fig:geo-opening {fig=g3-geo-opening width=1.0}
$A = 2$ ve $R = 0.8$ olan simidin, uzunluğu $4.5$ olan ve $\mathbf{p} = \mathbf{x}(0, 0.6)$ noktasından eşit açılı yönlerde çıkan on iki jeodeziği. Bazıları borunun üstünden, bazıları dışından, bazıları da deliğin içinden geçer. Bilgisayar bunları jeodezik denklemlerinden buldu, @sec:geo-numeric içindeki gibi.
:::

Bir eğri boyunca bir vektör alanının türevinin teğet kısmı kovaryant türevdir. Formülü yalnızca Bölüm 7'deki Christoffel sembollerine ihtiyaç duyar, bu yüzden içseldir. Onunla bir teğet vektörü döndürmeden bir eğri boyunca taşırız ve kapalı bir eğri boyunca taşınan bir vektörün kendine geri dönmesinin gerekmediğini görürüz. Jeodezikler, hız vektörü bu biçimde taşınan eğrilerdir. Her noktadan her doğrultuda tek bir jeodezik geçer ve bir dönel yüzeyde Clairaut bağıntısı, jeodezik denklemlerinin bir ilk integralini verir. Bir noktadan çıkan jeodezikler üstel dönüşümü ve $E = 1$, $F = 0$ olan jeodezik kutupsal koordinatları verir. Bunlarla jeodeziklerin, birbirine yakın noktalar arasındaki en kısa eğriler olduğunu ispatlarız. Gauss eğriliği, küçük bir jeodezik çemberin düzlemdeki bir çemberden ne kadar kısa olduğunu ölçer ve $K = 0$ olan bir yüzey yerel olarak düzleme izometriktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir teğet alanının bir eğri boyunca kovaryant türevini Christoffel sembolleriyle hesaplamak ve bir vektörü bir eğri boyunca taşımak;
- bir yüzey üzerindeki bir eğrinin eğriliğini jeodezik ve normal eğrilik olarak ayırmak ve jeodezik eğriliği Liouville formülüyle hesaplamak;
- jeodezik denklemlerini bir haritada yazmak, jeodeziklerin var ve tek olduğunu ispatlamak ve düzlemin, kürenin ve silindirin jeodeziklerini bulmak;
- bir dönel yüzeyin jeodeziklerini betimlemek için Clairaut bağıntısını kullanmak;
- üstel dönüşümü ve jeodezik kutupsal koordinatları tanımlamak ve Gauss lemmasını ispatlamak;
- jeodeziklerin yerel olarak en kısa eğriler olduğunu ve en kısa eğrilerin jeodezik olduğunu ispatlamak;
- Gauss eğriliğini küçük jeodezik çemberlerin uzunluğu ve alanıyla ilişkilendirmek ve $K = 0$ olmasının yüzeyi yerel olarak düzleme izometrik yaptığını ispatlamak;
- jeodezikleri hesaplamak, iki nokta arasında bir jeodezik için atış yapmak ve vektörleri Runge-Kutta yöntemiyle taşımak.

## Ön koşullar

Bölüm 4'ten birinci temel formu, eğri uzunluklarını ve yerel izometrileri (@def:ffm-first-fundamental-form, @def:ffm-length, @thm:ffm-isometry-criterion), Bölüm 5'ten normal eğriliği (@def:gmap-normal-curvature) bilmeniz gerekir. Bölüm 7'den Christoffel sembollerini (@def:egr-christoffel, @prop:egr-christoffel-formulas), ortogonal koordinatlarda eğriliği (@thm:egr-orthogonal) ve soyut yüzeyleri (@def:egr-abstract-metric) bilmeniz gerekir. Bölüm 1'den sistemler için Picard-Lindelöf teoremine (@thm:scv-picard-lindelof) ve doğrusal sistemlere (@thm:scv-linear-ode), Bölüm 3'ten yüzeylerde ters fonksiyon teoremine (@thm:rsf-inverse-function) ihtiyacınız var. N2'den [[surface-of-revolution|dönel yüzeyler]], [[arc-length|yay uzunluğu]] ve [[frenet-frame|Frenet çatısı]], N1'den [[newton-method|Newton yöntemi]] gerekir.
