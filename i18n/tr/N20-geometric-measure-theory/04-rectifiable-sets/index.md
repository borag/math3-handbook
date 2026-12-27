---
title: Doğrultulabilir kümeler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/index.md
source_hash: "872081cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bükülmüş bir telin, bir sabun baloncuğunun zarının ve bir toz bulutunun her birinin bir büyüklüğü vardır. İlk ikisi için hemen hemen her noktada bir yön de biliriz: teğet doğru ya da teğet düzlem. Tozun ise böyle bir yönü yoktur. @fig:rcfb-opening, sonsuz uzunlukta bir eğriyi ve böyle bir tozun inşasının üç adımını gösteriyor. Bu bölüm, her ikisine de sahip olan kümeleri sorar: sonlu bir ölçü ve hemen hemen her noktada bir teğet düzlem.

::: figure fig:rcfb-opening {fig=n20-rcfb-opening width=0.95}
(a) Koch eğrisinin beşinci aşaması. (b) ile (d) arası: dört köşeli kümenin $F_1$, $F_2$ ve $F_3$ aşamaları. $F$ kümesinin uzunluğu $1.34$ ile $1.42$ arasındadır, ama küme hiçbir yay içermez.
:::

Bunlar doğrultulabilir kümelerdir. Pürüzsüz, kapalı ya da bağlantılı olmaları gerekmez, yine de alan ve koalan formülleri bu kümeler üzerinde geçerlidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğrultulabilir bir kümeyi, bir sıfır kümesi farkıyla, $C^1$ sınıfından yüzeylerle örtmek;
- yaklaşık teğet düzlemleri bulmak ve bunların hemen her yerde var olduğunu ispatlamak;
- alan formülünü ve koalan formülünü doğrultulabilir bir küme üzerinde kullanmak;
- bir kümenin ya da bir ölçünün doğrultulabilir olduğunu teğet düzlemlerinden göstermek;
- sonlu ölçülü bir kümeyi doğrultulabilir bir parçaya ve tamamen doğrultulamaz bir parçaya ayırmak;
- dört köşeli kümenin hemen hemen bütün izdüşümlerinin sıfır kümesi olduğunu ispatlamak;
- sonlu uzunluklu, kompakt ve bağlantılı bir kümeyi bir eğriyle betimlemek ve uzunluğun böyle kümeler üzerinde alttan yarı sürekli olduğunu ispatlamak;
- beta sayılarını hesaplamak ve bunların eğriler hakkında ne söylediğini ifade etmek.

## Ön koşullar

N6'dan: Lipschitz dönüşümleri ve benzerlikler altında Hausdorff ölçüsü (@prop:haus-lipschitz, @prop:haus-scaling), boyut (@thm:haus-jump) ve kendine benzer kümeler (@thm:haus-self-similar). Yine N6'dan: içten düzenlilik (@prop:rmk-inner-finite), yoğunluk noktaları (@thm:ldiff-density), baskın yakınsaklık (@thm:mct-dominated) ve Radon ile Nikodym'in teoremi (@thm:radn-radon-nikodym). Bir örnek bağımsız basamakları (@prop:fub-independent-sequences), Markov eşitsizliğini (@prop:lint-markov) ve Borel ile Cantelli'nin lemmasını (@prop:mct-borel-cantelli) kullanır. N3'ten: bağlantılı kümelerin görüntüleri olarak aralıklar (@cor:mcon-ivt), Hausdorff uzaklığı (@def:cmap-hausdorff-distance, @thm:cmap-hausdorff-complete), kompaktlık (@thm:cpt-sequential-equivalence) ve Arzelà ile Ascoli'nin teoremi (@thm:asc-arzela-ascoli). Yine N3'ten: ters fonksiyon teoremi ve kapalı fonksiyon teoremi (@thm:bder-inverse-function, @thm:bder-implicit-function) ve bir alıştırma için toplam değişim (@def:bv-bounded-variation, @prop:bv-additive).

Bölüm 1'den: sabitiyle birlikte Hausdorff ölçüsü (@eq:hcov-hausdorff), zayıf yıldız limitler (@def:hcov-weak-star, @prop:hcov-weak-limits, @thm:hcov-weak-compactness), ölçülerin türevlenmesi (@thm:hcov-differentiation) ve yoğunluklar (@sec:hcov-densities, @thm:hcov-density-comparison, @cor:hcov-density-bounds). Bölüm 2'den: Lipschitz dönüşümlerinin genişletilmesi (@thm:lipf-kirszbraun), Rademacher teoremi (@thm:lipf-rademacher), $C^1$ sınıfından dönüşümlerle yaklaşım (@thm:lipf-lusin) ve bir düzey kümesi üzerinde türev (@exr:lipf-level). Bölüm 3'ten: Jacobi determinantları (@def:arco-jacobian), değişken değiştirmesiyle birlikte alan formülü (@thm:arco-area, @cor:arco-change), bir Lipschitz eğrisinin uzunluğu (@prop:arco-surfaces), Eilenberg eşitsizliği (@thm:arco-eilenberg) ve koalan formülü (@thm:arco-coarea).

$\mathcal{H}^s$ ölçüsü @def:hcov-hausdorff içindeki normalleştirmeyi taşır. $\mathbb{R}^n$'nin $m$ boyutlu doğrusal alt uzaylarının kümesi için $\mathbf{G}(n, m)$, $T$ üzerine ortogonal izdüşüm için $P_T$, ortogonal tümleyen için $T^\perp$ yazarız. $\mu \llcorner E$ ölçüsü $A \mapsto \mu(A \cap E)$ kısıtlamasıdır ve $\omega_m$, $\mathbb{R}^m$'nin birim yuvarının hacmidir. Bir $A$ kümesinin Lebesgue ölçüsü $|A|$'dır. $U \subset T$ olmak üzere $\varphi \colon U \to T^\perp$ dönüşümünün grafiği, $u + \varphi(u)$ noktalarının kümesidir.
