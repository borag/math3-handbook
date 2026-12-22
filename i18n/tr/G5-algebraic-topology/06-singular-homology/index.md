---
title: "Simpleksel ve tekil homoloji"
source: content/G5-algebraic-topology/06-singular-homology/index.md
source_hash: "db82158e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir simidin üzerine küçük bir çember çizin. Bu çember bir diski kesip ayırır, dolayısıyla yüzeyin bir parçasının sınırıdır. Şimdi tüpün çevresinde bir kez dolanan çemberi çizin (@fig:shom-opening). Bu çember hiçbir parçayı kesip ayırmaz: onun boyunca kestiğimizde simit bağlantılı kalır. Homoloji bu farkı cebire dönüştürür. Kapalı bir eğri bir çevrim, bir yüzey parçasının kenarı bir sınırdır ve homoloji grubu, sınırlar modülünde çevrimlerin grubudur.

::: figure fig:shom-opening {fig=g5-shom-opening width=0.8}
Simit üzerinde iki kapalı eğri. $z_1$ eğrisi boyalı diskin kenarıdır, dolayısıyla bir sınırdır. $z_2$ eğrisi tüpün çevresinde bir kez dolanır. Yüzeyin hiçbir parçasının kenarı değildir ve $H_1(T^2) \cong \mathbb{Z}^2$'de mertebesi sonsuz olan bir sınıf verir.
:::

Bölüm 2'nin temel grubu ilmekleri deformasyon farkıyla ölçer ve grupları çoğu zaman değişmeli değildir ve zor hesaplanır. Homoloji, ilmekleri çarpmak yerine zincirleri toplar. Grupları değişmelidir, her boyutta vardır ve sonlu bir kompleks için tam sayı matrislerinden Smith normal biçimiyle elde edilir. Bunun bedeli, homolojinin daha az şey görmesidir: Kısım 6.6, $H_1$'in $\pi_1$'in değişmelileştirmesi olduğunu gösterir.

Kısım 6.1 köşeleri, ayrıtları ve yüzleri sayar ve hangi kapalı eğrilerin sınır olduğunu sorar. Kısım 6.2 zincir komplekslerini, zincir dönüşümlerini ve zincir homotopilerini tanımlar ve homolojiyi matrislerden hesaplar. Kısım 6.3 uzayları simplekslere böler ve simidin, $\mathbb{R}P^2$'nin ve Klein şişesinin homolojisini hesaplar. Kısım 6.4 her uzay için tekil homolojiyi tanımlar. Kısım 6.5 homotop dönüşümlerin homolojide aynı dönüşümü indüklediğini ispatlar. Kısım 6.6 $H_1$'i $\pi_1$ ile karşılaştırır. Kısım 6.7 simpleksel ve tekil homolojiyi karşılaştırır ve Betti sayılarını tanımlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu üreteçli serbest Abel gruplarının bir zincir kompleksinin homolojisini, sınır matrislerinin Smith normal biçimlerinden, elle ve Go paketi `homology` ile hesaplamak;
- zincir dönüşümlerinin homolojide dönüşümler indüklediğini ve zincir homotop dönüşümlerin aynı dönüşümü indüklediğini ispatlamak;
- simit, $\mathbb{R}P^2$, Klein şişesi ve simplekslerden yapıştırılan başka uzaylar için bir Delta kompleksi yazmak ve onun simpleksel homolojisini hesaplamak;
- tekil homolojinin tanımını ifade etmek ve $H_0$'ı ve bir noktanın homolojisini hesaplamak;
- homotopi değişmezliğini kullanarak büzülebilir uzayların ve onlara homotopi denk olan uzayların homolojisini hesaplamak;
- yol bağlantılı bir uzayın $H_1$'ini Hurewicz teoremiyle temel grubundan bulmak;
- bir uzayın Betti sayılarını ve burulmasını okumak ve bunları Euler karakteristiğiyle ilişkilendirmek.

## Ön koşullar

Bölüm 5'ten CW komplekslerine (@def:cw-complex), bir CW kompleksinin grubunun sunumuna (@prop:cw-presentation), $\mathbb{R}P^2 \# \mathbb{R}P^2$ olarak Klein şişesine (@prop:cw-klein-rp2) ve @fig:cw-triangulation içindeki üçgenlenmiş simide ihtiyacınız var. Bölüm 4'ten projektif uzayların ve mercek uzaylarının gruplarına (@cor:covr-rpn, @prop:covr-lens) ihtiyacınız var. Bölüm 3'ten yüzeylerin gruplarına ve onların değişmelileştirmelerine (@prop:svk-surfaces, @cor:svk-abelianization-distinguishes) ihtiyacınız var. Bölüm 2'den yollara, yol homotopisine ve yolların kurallarına (@def:fgrp-path-homotopy, @prop:fgrp-path-laws) ve çemberin grubuna (@thm:fgrp-circle) ihtiyacınız var. Bölüm 1'den homotopi denkliklerine ve büzülebilir uzaylara (@def:htpy-equivalence, @def:htpy-contractible) ve dışbükey kümelere giden dönüşümlere (@prop:htpy-convex) ihtiyacınız var. A3'ten serbest Abel gruplarına ve onların alt gruplarına (@def:fab-rank, @thm:fab-subgroup-free), bir tam sayı matrisinin Smith biçimine (@thm:fab-smith) ve değişmelileştirmeye (@prop:hom-abelianization) ihtiyacınız var. A4 her esas ideal bölgesi üzerinde Smith normal biçimini (@thm:snf-smith), A2 ise tam dizileri (@def:quo-exact-sequence) verir.
