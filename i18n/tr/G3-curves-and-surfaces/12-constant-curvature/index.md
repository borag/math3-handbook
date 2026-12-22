---
title: "Sabit eğrilikli yüzeyler ve Hilbert teoremi"
source: content/G3-curves-and-surfaces/12-constant-curvature/index.md
source_hash: "3c44c235"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlem, silindir ve küre sabit Gauss eğriliğine sahiptir ve her birinin küçük bir parçası, gerilmeden yüzey üzerinde kayabilir. Bu bölümde sabit eğriliğe sahip başka hangi yüzeylerin olduğunu ve bu yüzeylerin ne kadar büyük olabileceğini soruyoruz. $K = 1$ için küreden başka iğ biçimli ve şişkin yüzeyler vardır. $K = -1$ için psödoküre vardır. Bu yüzey, bir traktrisin süpürdüğü yüzeydir ve @fig:ccs-opening içindeki resim onun bazı jeodeziklerini gösterir. Minding teoremi, aynı sabit eğriliğe sahip iki yüzeyin yerel olarak izometrik olduğunu söyler. Böylece psödokürenin her küçük parçası tek bir modelin, yani hiperbolik düzlemin bir parçasıdır. Hiperbolik düzlemi, $(du^2 + dv^2)/v^2$ metriğiyle üst yarı düzlem olarak yazarız.

::: figure fig:ccs-opening {fig=g3-ccs-opening width=1.0}
Solda: psödoküre ve bazı jeodezikleri. Sağda: aynı jeodezikler hiperbolik düzlemin $v > 1$ yarı düzleminde. Burada jeodezikler merkezleri $u$ ekseni üzerinde olan yarım çemberler ve düşey doğrulardır. İki resim arasındaki dönüşüm uzunlukları ve açıları korur.
:::

Bölümün ikinci yarısı globaldir. Liebmann teoremi, sabit eğriliğe sahip kompakt ve bağlantılı bir yüzeyin küre olduğunu söyler. Asli eğriliklerin ekstremum değerleri üzerine bir Hilbert lemması kısa bir ispat verir. Hilbert teoremi, uzayda $K = -1$ olan tam bir yüzeyin bulunmadığını söyler. Yani hiperbolik düzlem $\mathbb{R}^3$ içinde bir yüzey değildir ve psödokürenin bir kenarı olmak zorundadır. İspat asimptotik eğrileri izler. Bu eğriler, açısı sine-Gordon denklemini çözen eşkenar dörtgenlerden bir ağ oluşturur. İspat ayrıca iki alanı karşılaştırır. Son kısım Hilbert'ten sonra gelenleri adlandırır: $K \le -\delta < 0$ için Efimov teoremi ve yalnızca $C^1$ olan izometrik gömmeler veren Nash-Kuiper teoremi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $1$, $0$ ya da $-1$ sabit eğriliğine sahip bütün dönel yüzeyleri bulmak, traktrisi ve psödoküreyi hesaplamak;
- Minding teoremini jeodezik kutupsal koordinatlarla ispatlamak ve aynı sabit eğriliğe sahip yüzeyler arasında yerel izometrileri açık formüllerle yazmak;
- hiperbolik yarı düzlemin eğriliğini, jeodeziklerini ve üçgenlerinin alanlarını hesaplamak ve psödokürenin bu düzleme dönüşümünü kurmak;
- Hilbert lemmasını, Liebmann teoremini ve $K > 0$ ile sabit ortalama eğriliğe sahip kompakt bir yüzeyin küre olduğu teoremini ispatlamak;
- $K = -1$ olan bir yüzeyin asimptotik eğrilerinin, açısı sine-Gordon denklemini çözen bir Chebyshev ağı oluşturduğunu ve ağın her dörtgeninin alanının $2\pi$'den küçük olduğunu ispatlamak;
- Hilbert teoreminin ispatını izlemek ve hangi adımların ispatsız verildiğini söylemek;
- sine-Gordon denklemini bir ızgara üzerinde çözmek, çözümden $K = -1$ olan yüzeyi kurmak ve eğriliğini bilgisayarla kontrol etmek.

## Ön bilgiler

Dönel yüzeyleri ve onların Gauss eğriliği $K = -\varphi''/\varphi$ formülünü (@prop:gcv-revolution), birinci temel formu (@def:ffm-first-fundamental-form) ve yerel izometrileri (@def:ffm-local-isometry, @thm:ffm-isometry-criterion) bilmeniz gerekir. Bölüm 5'ten asli eğrilikleri (@def:gmap-principal-curvatures), göbek noktalarını (@thm:gmap-umbilical) ve asimptotik eğrileri (@def:gmap-asymptotic) bilmeniz gerekir. Bölüm 7'den Christoffel sembollerini, Codazzi-Mainardi denklemlerini (@thm:egr-codazzi), Brioschi formülünü (@thm:egr-brioschi), ortogonal ve izotermal koordinatlarda $K$ formüllerini (@thm:egr-orthogonal, @thm:egr-isothermal) ve soyut yüzeyleri (@def:egr-abstract-metric) bilmeniz gerekir. Bölüm 8'den jeodezikleri (@def:geo-geodesic), üstel dönüşümü (@def:geo-exponential-map) ve @thm:geo-jacobi-polar denklemiyle jeodezik kutupsal koordinatları bilmeniz gerekir. Üçgenler yerel Gauss-Bonnet teoremini (@thm:lgb-angle-sum) kullanır. N1'den [[hyperbolic-cosine|hiperbolik kosinüsü]] ve [[hyperbolic-sine|sinüsü]], N2'den [[surface-of-revolution|dönel yüzeyleri]], [[mixed-partial-derivative|karışık kısmi türevleri]] ve [[surface-area|yüzey alanını]] bilmeniz gerekir.
