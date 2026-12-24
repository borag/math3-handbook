---
title: Sonlu çevreli kümeler
source: content/N20-geometric-measure-theory/06-finite-perimeter/index.md
source_hash: "f3daf844"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir resmin siyah piksellerinin kümesinin, bir sıvının doldurduğu bölgenin ve bir kristalin içinin her birinin bir hacmi ve bir yüzeyi vardır. Hacim, her ölçülebilir küme için anlamlıdır. Bu bölüm her ölçülebilir kümeye bir yüzey de verir. @fig:fper-opening bunun özen istediğini gösterir: bir disk ile onun ekrandaki resimleri neredeyse aynı kümedir, ama sınırlarının uzunlukları farklıdır.

::: figure fig:fper-opening {fig=n20-fper-opening width=0.95}
Yarıçapı $1$ olan bir disk ve $h = \frac14$ ile $h = \frac18$ kenarları için merkezleri diskin içinde olan pikseller. Diskin sınırının uzunluğu $2\pi = 6.283$'tür. Her iki piksel kümesinin de sınırının uzunluğu $8$'dir.
:::

Çevre, vektör alanları üzerinden alınan bir supremumla tanımlanır. Bu tanım limitler altında iyi davranır, bu yüzden en küçük çevreli kümeleri bulabiliriz. Sonra De Giorgi yapı teoremi bize çevrenin sonuçta bir alan olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin çevresini tanımdan ve sınırının alanıyla hesaplamak;
- bir limitin çevresinin, çevrelerin alt limitinden büyük olmadığını ispatlamak;
- sonlu çevreli bir kümeye pürüzsüz kümelerle yaklaşmak ve çevreleri sınırlı olan kümelerin limitlerini bulmak;
- sınırlı değişimli bir fonksiyon için koalan formülünü kullanmak;
- bir yuvarın bir parçasının hacmini yuvarın içindeki çevreyle sınırlamak;
- bir kümenin indirgenmiş sınırını, yoğunluğun $\frac12$ olduğu noktaları ve esas sınırını bulmak;
- bir kümenin, indirgenmiş sınırının bir noktası yakınında bir yarı uzaya benzediğini ispatlamak;
- Gauss-Green formülünü pürüzsüz sınırı olmayan kümeler için kullanmak;
- en küçük çevreli kümelerin var olduğunu ispatlamak ve bir ızgara üzerinde böyle bir küme hesaplamak.

## Ön koşullar

N6'dan: Tonelli teoremi (@thm:fub-tonelli), yakınsaklık teoremleri (@thm:mct-fatou, @thm:mct-dominated), yoğunluk noktaları (@thm:ldiff-density, @thm:ldiff-lebesgue-differentiation) ve Cantor ölçüsü (@prop:omeas-cantor-measure). N11'den: yumuşatılmış fonksiyonlar ve zayıf türevler (@prop:esb-constant), Lipschitz bölgeleri (@def:esb-lipschitz-domain, @lem:esb-one-chart), Rellich ve Kondrachov teoremi (@thm:esm-rellich-kondrachov) ve $p = 1$ için Sobolev ve Poincaré eşitsizlikleri (@cor:esm-sobolev-poincare, @prop:esm-isoperimetric). N3'ten: Cantor fonksiyonu (@prop:bv-cantor-function), kapalı fonksiyon teoremi (@thm:bder-implicit-function) ve Stone ve Weierstrass teoremi (@thm:sw-stone-weierstrass). G4'ten: Sard teoremi (@thm:pou-sard).

Bölüm 1'den: vektör ölçüleri, bunların toplam değişimi ve zayıf yıldız limitleri (@sec:hcov-vector-measures), bir Radon ölçüsü için Lebesgue noktaları (@cor:hcov-lebesgue-points) ve yoğunluklar (@thm:hcov-density-comparison, @cor:hcov-density-bounds). Bölüm 3'ten: bir grafiğin alanı (@prop:arco-surfaces), bir Lipschitz fonksiyonunun düzey kümeleri (@prop:arco-level-sets) ve kutupsal koordinatlar (@eq:arco-polar). Bölüm 4'ten: doğrultulabilir kümeler (@def:rcfb-rectifiable), yaklaşık teğet düzlemler (@def:rcfb-tangent-plane) ve düz büyütmelerin doğrultulabilirliği gerektirdiğini söyleyen teorem (@thm:rcfb-measure).

$\mathcal{H}^{n-1}$ ölçüsü @def:hcov-hausdorff ile verilen normalleştirmeyi taşır ve $n = 1$ için noktaları sayar. Lebesgue ölçüsü için $|A|$, simetrik fark için $A \Delta B$, $A$ üzerinde $1$ ve başka her yerde $0$ olan fonksiyon için $1_A$ yazarız. $B(x, r)$ açık yuvar, $\overline{B}(x, r)$ kapalı yuvardır. Birim yuvarın hacmi $\omega_n$'dir ve $\mu \llcorner A$, bir $\mu$ ölçüsünün $A$'ya kısıtlamasıdır. Bir $\rho_\varepsilon$ yumuşatıcısı, integrali $1$ ve desteği $\overline{B}(0, \varepsilon)$ içinde olan, pürüzsüz ve çift bir $\rho_\varepsilon \ge 0$ fonksiyonudur. Çevresi bir sınıf içinde minimum olan bir kümeye *en küçük çevreli küme* deriz.
