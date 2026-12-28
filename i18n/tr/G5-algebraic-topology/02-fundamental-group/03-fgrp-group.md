---
title: "Temel grup"
source: content/G5-algebraic-topology/02-fundamental-group/03-fgrp-group.md
source_hash: "5b9aa7b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x_0$'daki iki ilmeğin çarpımı yine $x_0$'da bir ilmektir. Bu yüzden @prop:fgrp-path-laws içindeki kurallar, tek bir noktadaki ilmeklerin yol sınıflarını bir grup yapar. Bu kısım bu grubu tanımlar, izomorfizma farkıyla taban noktasına bağlı olmadığını gösterir ve onu dışbükey kümeler için hesaplar.

## İlmekler grubu

::: definition def:fgrp-fundamental-group (Temel grup)
$x_0 \in X$ olsun. $x_0$'daki $f$ ilmeklerinin $[f]$ yol sınıflarının, $[f] [g] = [f \cdot g]$ çarpımıyla birlikte oluşturduğu kümeye **temel grup** (fundamental group) denir ve bu küme $\pi_1(X, x_0)$ ile gösterilir.
:::

::: lean def:fgrp-fundamental-group
:::

::: theorem thm:fgrp-group (Temel grup bir gruptur)
$\pi_1(X, x_0)$ bir gruptur. Birim elemanı $c_{x_0}$ sabit ilmeğinin sınıfıdır ve $[f]$'nin tersi $[\bar{f}]$'dir.
:::

::: proof
Çarpım @lem:fgrp-product-classes gereğince iyi tanımlıdır; $f$ ile $g$, $x_0$'da ilmek ise $f \cdot g$ de $x_0$'da bir ilmektir. @prop:fgrp-path-laws önermesinin 1. maddesi birleşme özelliğini verir, 2. maddesi $[c_{x_0}]$'ın birim eleman olduğunu, 3. maddesi de $[\bar{f}]$'nin $[f]$'nin tersi olduğunu söyler.
:::

::: lean thm:fgrp-group
:::

Bir ilmek sınıfının kuvvetleri, birkaç kez gidilen ilmeklerin sınıflarıdır. Örneğin @exr:fgrp-power-degree gereğince $n \ge 1$ için $\pi_1(S^1, (1, 0))$'da $[\omega_1]^n = [\omega_n]$ olur. Grup değişmeli olmak zorunda değildir. Bölüm 3, sekiz şeklinin grubunda iki çemberin verdiği sınıfların değişmeli olmadığını gösterir.

::: example ex:fgrp-convex (Dışbükey kümeler)
$C \subseteq \mathbb{R}^n$ dışbükey ve $x_0 \in C$ olsun. $x_0$'daki herhangi iki ilmek, @sec:fgrp-path-homotopy kısmındaki doğru homotopisiyle yol homotoptur. Yani $\pi_1(C, x_0)$ aşikâr gruptur. Bu, $\mathbb{R}^n$ ve $D^n$ diskleri için geçerlidir.
:::

## Taban noktası değişimi

$h$, $x_0$'dan $x_1$'e bir yol olsun. $x_0$'daki bir $f$ ilmeği, $x_1$'de $\bar{h} \cdot f \cdot h$ ilmeğini verir: $h$ boyunca $x_0$'a geri gidin, $f$'yi dolaşın ve $h$ boyunca dönün (@fig:fgrp-basepoint). @prop:fgrp-path-laws önermesinin 1. maddesi gereğince, birkaç yolun çarpımındaki parantezler sınıfı değiştirmez, bu yüzden onları yazmayız.

::: figure fig:fgrp-basepoint {fig=g5-fgrp-basepoint width=0.7}
$x_0$'dan $x_1$'e giden bir $h$ yolu boyunca taban noktası değişimi. $x_0$'daki bir $f$ ilmeği, bir dairesel halkanın deliğinin çevresinde dolanır. $x_1$'deki $\bar{h} \cdot f \cdot h$ ilmeği, $x_1$'den $x_0$'a $\bar{h}$'yi, sonra $f$'yi, sonra da $x_1$'e geri $h$'yi gider. $h$ boyunca iki gidiş görülebilsin diye ilmek $h$'nin biraz yanına çizilmiştir.
:::

::: theorem thm:fgrp-basepoint (Taban noktası değişimi)
$h$, $x_0$'dan $x_1$'e bir yol olsun. Şu kural
$$ \beta_h [f] = [\bar{h} \cdot f \cdot h] $$
iyi tanımlı bir $\beta_h \colon \pi_1(X, x_0) \to \pi_1(X, x_1)$ izomorfizmasıdır. Yalnızca $h$'nin yol sınıfına bağlıdır.
:::

::: proof
@lem:fgrp-product-classes gereğince $[\bar{h} \cdot f \cdot h]$ sınıfı yalnızca $[f]$ ve $[h]$'ye bağlıdır. @prop:fgrp-path-laws gereğince
$$ \beta_h [f] \, \beta_h [g] = [\bar{h} \cdot f \cdot h \cdot \bar{h} \cdot g \cdot h] = [\bar{h} \cdot f \cdot c_{x_0} \cdot g \cdot h] = [\bar{h} \cdot f \cdot g \cdot h] = \beta_h ([f] [g]) , $$
yani $\beta_h$ bir homomorfizmadır. Aynı kurallar $\beta_{\bar{h}} \beta_h [f] = [h \cdot \bar{h} \cdot f \cdot h \cdot \bar{h}] = [f]$ verir ve aynı biçimde $\beta_h \beta_{\bar{h}}$, $\pi_1(X, x_1)$'in birim dönüşümüdür. Demek ki $\beta_h$, tersi $\beta_{\bar{h}}$ olan bir izomorfizmadır.
:::

::: lean thm:fgrp-basepoint
:::

$\beta_h$ izomorfizmasına **taban noktası değişimi** (change of basepoint) denir. $X$ yol bağlantılıysa bütün noktalardaki $\pi_1(X, x_0)$ grupları izomorftur ve çoğu zaman bunlardan herhangi biri için $\pi_1(X)$ yazarız. İzomorfizma $h$'nin sınıfına bağlıdır. $h'$, $x_0$'dan $x_1$'e başka bir yol ve $\gamma = [\bar{h} \cdot h']$, $x_1$'de bir ilmek sınıfı ise $\beta_{h'}[f] = \gamma^{-1} \, \beta_h[f] \, \gamma$ olur. Yani $\beta_h$ ile $\beta_{h'}$ bir eşlemeyle ayrılır; grup değişmeli olduğunda bu eşleme birim dönüşümdür (@exr:fgrp-abelian-basepoint).

## Basit bağlantılı uzaylar

::: definition def:fgrp-simply-connected (Basit bağlantılı uzay)
$X$ yol bağlantılıysa ve bir $x_0$ noktası için, dolayısıyla @thm:fgrp-basepoint gereğince her nokta için, $\pi_1(X, x_0)$ aşikârsa $X$'e **basit bağlantılı uzay** (simply connected space) denir.
:::

::: lean def:fgrp-simply-connected
:::

Dışbükey kümeler @ex:fgrp-convex gereğince basit bağlantılıdır, yıldız biçimli kümeler de öyledir (@exr:fgrp-star-shaped). Basit bağlantılı bir uzayda uçları aynı olan herhangi iki yol, yol homotoptur (@exr:fgrp-simply-connected-paths). Kısım 2.4 her büzülebilir uzayın basit bağlantılı olduğunu gösterir. Kısım 2.6, $n \ge 2$ için $S^n$ kürelerinin de öyle olduğunu ifade eder. Kısım 2.5'te ispatlandığı gibi çember ve simit basit bağlantılı değildir.

Grup yalnızca taban noktasının yol bileşenini görür. $C$, $X$'in $x_0$'a bir yolla bağlanan noktalarının kümesi olsun. $x_0$'daki bir ilmeğin görüntüsü yol bağlantılıdır ve $x_0$'ı içerir, bu yüzden görüntü $C$ içindedir. $I \times I$ yol bağlantılı olduğundan aynısı, böyle ilmeklerin bir yol homotopisi için de geçerlidir. Demek ki $x_0$'daki her ilmek $C$ içindedir ve $X$'te büzülen bir ilmek $C$'de de büzülür. Böylece $C$'nin içerme dönüşümü, $\pi_1(C, x_0)$'dan $\pi_1(X, x_0)$ üzerine bir izomorfizma indükler. Örneğin $X$, bir çember ile onun dışındaki bir $y$ noktasının birleşimi olsun. O zaman $\pi_1(X, y)$ aşikârdır ve Kısım 2.5, çember üzerindeki $x_0$ için $\pi_1(X, x_0) \cong \mathbb{Z}$ olduğunu gösterir.

Bir uzayın, bütün nokta çiftleri arasındaki bütün yol sınıfları, @prop:fgrp-path-laws gereğince @eq:fgrp-product içindeki çarpımla bir grupoit oluşturur. Buna $X$'in temel grupoidi denir ve F6 onu bir grupoit örneği olarak ele alır. $\pi_1(X, x_0)$ grubu, bu grupoidin $x_0$'dan $x_0$'a giden oklarından oluşur ve $\beta_h$, $[h]$ okuyla eşlemedir. Grupoit bütün taban noktalarının bilgisini bir arada tutar ve Bölüm 3 onu van Kampen teoremi için kullanır.

::: check chk:fgrp-group
1. $X$ bir nokta olduğunda $\pi_1(X, x_0)$ nedir? $X = \mathbb{R}^2 \setminus \{ (x, 0) : x \le 0 \}$ olduğunda nedir?
2. $h$, $x_0$'daki sabit yol olsun. $\beta_h$ nedir?
3. $X$, düzlemdeki iki ayrık kapalı diskin birleşimi olsun. $X$ basit bağlantılı mıdır? $\pi_1(X, x_0)$ her noktada aşikâr mıdır?
:::
