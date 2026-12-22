---
title: Alıştırmalar
source: content/G2-classical-geometry/09-projective-maps/exercises.md
source_hash: "2cef3a68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pmap-cross-ratio-example {level=1}
Gerçek projektif doğru üzerinde $(0, 1; \infty, 2)$ çapraz oranını hesaplayın. Hangi $D$ noktası $(0, 1; \infty, D) = -1$ verir?
:::

::: exercise exr:pmap-diagonal {level=1}
$[\operatorname{diag}(1, 2, 3)]$ dönüşümünün $\mathbf{P}^2(\mathbb{R})$ içinde sabit bıraktığı noktaları ve doğruları bulun.
:::

::: exercise exr:pmap-polar-example {level=1}
$(2, 0)$ noktasının birim çembere göre kutup doğrusunu bulun. Bu doğrunun çemberi kestiği iki noktayı bulun ve bu noktalardaki teğet doğruların $(2, 0)$ noktasından geçtiğini kontrol edin.
:::

::: exercise exr:pmap-six-values-example {level=2}
$\mathbb{C}$ içinde hangi $\lambda \ne 0, 1$ değerleri için @thm:pmap-six-values teoremindeki altı değerin en az ikisi birbirine eşittir? Bu değerlerden hangileri gerçektir?
:::

::: exercise exr:pmap-fourth-harmonic {level=2}
$A$, $B$, $C$, $\mathbf{P}^2(F)$ içindeki bir $\ell$ doğrusunun farklı noktaları olsun ve $\operatorname{char} F \ne 2$ olsun. $\ell$ üzerinde olmayan bir $P$ noktası seçin ve $PC$ doğrusu üzerinde $P$ ile $C$'den farklı bir $R$ noktası seçin. $Q = PA \cap RB$, $S = PB \cap RA$ ve $D = QS \cap \ell$ olsun. $(A, B; C, D) = -1$ olduğunu ispatlayın. $D$ noktasının $R$ ve $P$ seçimine bağlı olmadığı sonucunu çıkarın.
:::

::: exercise exr:pmap-three-fixed {level=2}
$A$, $[A]$ dönüşümü $\mathbf{P}^1(F)$'nin üç farklı noktasını sabit bırakan tersinir bir $2 \times 2$ matris olsun. Özvektörler kullanarak $A$'nın $I$'nın bir katı olduğunu ispatlayın. Sonra gerçek doğrunun $0$ ve $\infty$ noktalarını sabit bırakan bütün projektif dönüşümlerini ve $\infty$ noktasını sabit bırakıp başka hiçbir noktayı sabit bırakmayanların hepsini bulun.
:::

::: exercise exr:pmap-affine-types {level=2}
$x^2 + y^2 = z^2$ çemberini $x^2 - y^2 = z^2$ koniğine götüren bir projektif dönüşüm ve onu $xz = y^2$ koniğine götüren bir projektif dönüşüm bulun. $z = 1$ haritasında görüntüler bir hiperbol ve bir paraboldür. Her durumda hangi doğru sonsuzdaki doğruya gider ve bu doğru çemberi kaç noktada keser?
:::

::: exercise exr:pmap-pappus {level=2}
$\mathbf{P}^2(\mathbb{R})$ içinde $A$, $C$, $E$, $x = 0$ doğrusunun noktaları; $B$, $D$, $F$ ise $z = 0$ doğrusunun noktaları olsun ve hepsi $[0 : 1 : 0]$ noktasından farklı olsun. $xz = \varepsilon y^2$ koniği üzerinde, $\varepsilon \to 0$ iken $A, \dots, F$ noktalarına yakınsayan $A_\varepsilon, \dots, F_\varepsilon$ noktalarını bulun. Altı nokta ve altıgenin doğruları farklı olduğunda bu noktalar için @thm:rpp-pappus teoremini elde etmek üzere @thm:pmap-pascal teoremini ve vektörel çarpımı kullanın.
:::

::: exercise exr:pmap-conjugation {level=2}
$\mathbf{P}^2(\mathbb{C})$'nin $[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$ kolineasyonunun bir projektif dönüşüm olmadığını ispatlayın. Standart çatıyı kullanın.
:::

::: exercise exr:pmap-pgl-count {level=3}
$\mathbf{P}^2(\mathbb{F}_q)$'nin sıralı çatılarını sayın: dört noktayı birer birer seçin. Sonra $\mathrm{GL}_3(\mathbb{F}_q)$ grubunu sütunları birer birer seçerek sayın ve @prop:pmap-pgl-kernel önermesindeki çekirdeğin eleman sayısına bölün. İki sayımın da $q^3(q^3 - 1)(q^2 - 1)$ verdiğini kontrol edin.
:::

::: exercise exr:pmap-perspectivity-fixed {level=3}
$\ell \ne m$, $\mathbf{P}^2(F)$'nin $X_0$ noktasında kesişen iki doğrusu olsun ve $\varphi \colon \ell \to m$, $\varphi(X_0) = X_0$ olan bir projektif dönüşüm olsun. $\varphi$'nin bir perspektivite olduğunu ispatlayın.
:::

::: exercise exr:pmap-five-points {level=3}
$\operatorname{char} F \ne 2$ olsun. $\mathbf{P}^2(F)$'nin hiçbir üçü bir doğru üzerinde olmayan beş noktasının tek bir projektif konik üzerinde bulunduğunu ispatlayın. Noktalardan ikisini $P$ ve $Q$ olarak alıp @thm:pmap-steiner teoremini ve @exr:pmap-perspectivity-fixed alıştırmasının dualini kullanın.
:::

::: exercise exr:pmap-polar-ruler {level=3}
$P$, bir $C$ koniği üzerinde olmayan bir nokta olsun. $P$'den, $C$'yi $A$, $B$ ve $C'$, $D'$ noktalarında kesen iki doğru çizin. $AC' \cap BD'$ ve $AD' \cap BC'$ noktalarının $P$'nin kutup doğrusu üzerinde bulunduğunu ispatlayın. Önce kutup doğrusunun $AB$ doğrusunu, $P$'nin $A$ ve $B$'ye göre harmonik eşleniğinde kestiğini gösterin. Bu, kutup doğrusunu pergel kullanmadan yalnızca cetvelle verir.
:::

::: exercise exr:pmap-rectify {level=3 compute=true}
Bir fotoğraf, köşeleri $(0, 0)$, $(2, 0)$, $(2, 1)$, $(0, 1)$ olan dikdörtgen bir tabakayı gösteriyor. Fotoğrafta köşeler $(0, 0)$, $(4, 0)$, $(3, 2)$, $(1, 2)$ noktalarındadır. Tabakadan fotoğrafa giden $H$ projektif dönüşümünü ve tersini bulmak için $\mathbb{R}$ üzerinde @alg:pmap-four-points algoritmasını kullanın. Tabakanın merkezi fotoğrafta nerededir? Bunun köşegenlerin kesişimi olduğunu kontrol edin. Sonsuzdaki doğrunun görüntüsünü, yani fotoğrafın ufkunu bulun.
:::

::: exercise exr:pmap-pascal-hexagram {level=4 source=pascal1640}
Bir koniğin altı farklı noktası, her sırayla alındığında $6!$ altıgen verir. İki sıralamadan biri ötekinden bir dönme ya da ters çevirmeyle elde ediliyorsa ikisi aynı altıgeni verir. $60$ altıgen olduğunu ve dolayısıyla $60$ Pascal doğrusu bulunduğunu gösterin. Gerçek bir elipsin altı noktasını alın ve $60$ doğruyu bir programla hesaplayın. Bu doğrulardan üç ya da daha fazlası üzerinde bulunan noktaları bulun ve sayın.
:::

::: exercise exr:pmap-von-staudt {level=4 source=staudt1847}
Von Staudt, gerçek doğrunun bir projektivitesini, harmonik dörtlüleri harmonik dörtlülere götüren birebir örten bir dönüşüm olarak tanımladı. $f$, $\mathbf{P}^1(\mathbb{R})$'nin $f(\infty) = \infty$, $f(0) = 0$ ve $f(1) = 1$ olan böyle bir birebir örten dönüşümü olsun. $f$'nin orta noktaları orta noktalara götürdüğünü göstermek için @ex:pmap-midpoint örneğini kullanın ve $f(x + y) = f(x) + f(y)$ eşitliğini çıkarın. $x > 0$ için $(x, -x; 1, x^2)$ harmonik dörtlüsünü kullanarak $f(x^2) = f(x)^2$ olduğunu gösterin. $f$'nin $\mathbb{R}$'deki sıralamayı koruduğu ve dolayısıyla $f$'nin birim dönüşüm olduğu sonucuna varın.
:::

::: exercise exr:pmap-poncelet-reciprocal {level=4 source=poncelet1822}
Poncelet, bir çemberle ilgili teoremleri, sabit bir çemberin kutup doğrularıyla koniklerle ilgili teoremlere dönüştürdü. Sabit çember olarak birim çemberi alın ve $K$, $r > 0$ olmak üzere $(x - c)^2 + y^2 = r^2$ çemberi olsun. $K$ çemberinin noktalarının kutup doğrularının bir koniğin teğet doğruları olduğunu ispatlayın. Bu koniğin $z = 1$ haritasında $|c| < r$, $|c| = r$ ya da $|c| > r$ olduğunda sırasıyla bir elips, bir parabol ya da bir hiperbol olduğunu ispatlayın.
:::

## Konuşalım

- Bir projektif dönüşüm bir çemberi bir hiperbole götürebilir. Bir fotoğraftaki bir şeklin hangi özelliklerine güvenebilirsiniz, hangilerine güvenemezsiniz?
- Pascal teoreminin koordinatlarla birkaç satırlık bir ispatı vardır, Pascal'ın ise koordinatları yoktu. Koordinatlarla yapılan bir ispat size ne söyler, neyi gizler?
