---
title: Yapısal kararlılık
source: content/N10-dynamical-systems/04-structural-stability/index.md
source_hash: "4ff66fa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x' = 1 - x^2$, $y' = xy$ sisteminin $(-1, 0)$ ve $(1, 0)$ noktalarında iki eyeri vardır. Aralarındaki doğru parçası, bir eyerden çıkıp ötekine giren bir yörüngedir. @fig:sst-opening içindeki gibi ikinci denkleme bir $\varepsilon$ sabiti ekleyin. $\varepsilon \ne 0$ olduğunda, ne kadar küçük olursa olsun, ilk eyerden çıkan yörünge ikinci eyeri ıskalar. Yolun yarısında bu sapma $\pi\varepsilon$ kadardır. Faz portresi değişmiştir ve ikinci eyerin üstünde biten yörüngeler artık onun altında biter. Ölçülen her katsayı biraz yanlış olduğundan, böyle bir yörüngesi olan bir modele güvenilemez. Hangi sistemler, her küçük değişiklikte portrelerini korur?

::: figure fig:sst-opening {fig=n10-sst-opening panels=3 width=1.0}
$x' = 1 - x^2$, $y' = xy + \varepsilon$ sistemi; iki eyeri (noktalar), sol eyerin kararsız manifoldu (vurgulu) ve sağ eyerin kararlı manifoldu (kesik çizgi) ile gösterilmiştir. $x = -1$ ve $x = 1$ düşey doğruları öteki ayırıcı eğrilerdir: sol eyerin kararlı manifoldu ve sağ eyerin kararsız manifoldu. (b) $\varepsilon = 0$ için bunlar bir eyer bağlantısında çakışır. (a) $\varepsilon = -0.15$ ve (c) $\varepsilon = 0.15$ için bağlantı kopar ve dallar arasındaki gri yörüngeler sağ eyerin farklı taraflarına gider.
:::

Bu bölüm, bu soruyu düşük boyutlu dönüşümler ve akışlar için yanıtlar. Bir sistem, kendisine yakın olan ve türevleri de kendisininkilere yakın olan her sisteme eşlenik olduğunda yapısal kararlıdır. İlk koşul yereldir: Bölüm 2'deki büzülmenin bir kez daha gösterdiği gibi, hiperbolik sabit noktalar küçük değişikliklerde varlığını sürdürür. Bununla, hiperbolik sabit noktaları olan aralık difeomorfizmalarının kararlı olduğunu ispatlarız. Simidin kedi dönüşümünün ve çemberin genişleyen dönüşümlerinin sonsuz sayıda periyodik noktası vardır ve bunlar da kararlıdır. Kedi dönüşümü, periyodik dönüşümler uzayındaki Hartman-Grobman büzülmesiyle kararlıdır. Genişleyen dönüşümler, ikili basamaklardan kurulan bir eşleniklikle $x \mapsto dx$ dönüşümüne eşleniktir. Yüzeylerdeki akışlar için Andronov, Pontryagin ve Peixoto teoremi koşulları verir: denge noktaları ve periyodik yörüngeler hiperbolik olmalı, eyer bağlantısı olmamalı ve başka bir yinelenme (recurrence) bulunmamalıdır. Morse-Smale sistemleri bu koşulları bütün boyutlara genişletir. Bunlar Palis ve Smale teoremi gereğince kararlıdır, ama kararlı sistemler yalnızca bunlar değildir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki dönüşümün $C^1$ uzaklığını hesaplamak ve $C^0$ uzaklığının kararlılık için neden çok zayıf olduğunu açıklamak;
- hiperbolik bir sabit noktanın küçük $C^1$ değişikliklerinde varlığını sürdürdüğünü ispatlamak, ne kadar kaydığını tahmin etmek ve bir ailede onu izlemek;
- bir aralığın, hiperbolik sabit noktaları olan artan bir difeomorfizmasının yapısal kararlı olduğunu ispatlamak;
- kedi dönüşümünün periyodik noktalarını saymak ve @alg:sst-cat-period algoritmasındaki gibi bir $N \times N$ ızgara üzerindeki periyodunu hesaplamak;
- kedi dönüşümünün yapısal kararlı ve ekspansif olduğunu, kararlı ve kararsız doğrularının yoğun olduğunu ispatlamak;
- çemberin genişleyen bir dönüşümünün $x \mapsto dx$ dönüşümüne eşlenik olduğunu ispatlamak ve eşlenikliği @alg:sst-circle-conjugacy algoritmasıyla hesaplamak;
- düzlemsel bir akışın yapısal kararlı olup olamayacağına denge noktalarına, periyodik yörüngelerine ve eyer bağlantılarına bakarak karar vermek;
- simit üzerindeki bir gradyan akışının Morse-Smale sistemi olup olmadığını kontrol etmek.

## Ön koşullar

Bölüm 1'den eşleniklik (@def:orb-conjugacy, @thm:orb-conjugacy-keeps), çember dönüşümlerinin yükseltmeleri ve dereceleri (@def:orb-lift, @def:orb-degree) ve çemberin dönmeleri (@thm:orb-irrational-rotation) gerekir. Bölüm 2'den hiperbolik sabit noktalar (@def:hgr-hyperbolic-fixed-point), uyarlanmış norm (@thm:hgr-adapted-norm), iki pertürbasyonun eşlenikliği (@lem:hgr-unique) ve bir periyodik yörüngenin çarpanları (@prop:hgr-cycle-multipliers) gerekir. Bölüm 3'ten transversal kesişimler (@def:stm-transverse) gerekir. N4'ten akışların eşlenikliği (@def:lzn-conjugate), limit kümeleri (@def:pbt-omega-limit), Poincaré-Bendixson teoremi (@thm:pbt-poincare-bendixson) ve gradyan sistemleri (@def:lyap-gradient-system) gerekir. N3'ten büzülme dönüşümü teoremi (@thm:cmap-banach) ve kapalı fonksiyon teoremi (@thm:bder-implicit-function) gerekir. G1'den karenin bölüm uzayı olarak simit (@fig:spq-torus) gerekir.
