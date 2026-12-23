---
title: "Bir eğri boyunca"
source: content/G8-riemannian-geometry/02-levi-civita-connection/03-lcc-curves.md
source_hash: "0146d461"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir koneksiyon, yalnızca bir eğrinin noktalarında tanımlı olan bir vektörün de türevini alır. “Türev $0$'dır” denklemi doğrusaldır ve çözümleri, @fig:lcc-transport içindeki gibi, vektörleri liften life taşır.

## Bir eğri boyunca türev

$c \colon I \to M$ pürüzsüz bir eğri olsun. $E$'nin $c$ boyunca bir kesiti, $s(t) \in E_{c(t)}$ olan pürüzsüz bir $s \colon I \to E$ dönüşümüdür.

::: theorem thm:lcc-along-curve (Bir eğri boyunca kovaryant türev)
$\nabla$, $E \to M$ üzerinde bir koneksiyon ve $c \colon I \to M$ pürüzsüz bir eğri olsun. $c$ boyunca kesitlerden $c$ boyunca kesitlere giden, toplamsal olan ve şu özellikleri taşıyan tek bir $D_t$ dönüşümü vardır:

1. $I$ üzerindeki gerçek ya da, karmaşık bir demet için, karmaşık her pürüzsüz $f$ fonksiyonu için $D_t(fs) = f' s + f D_t s$'dir;
2. $M$'nin bir açık kümesi üzerinde $E$'nin bir $\tilde{s}$ kesiti için $s(t) = \tilde{s}(c(t))$ ise $D_t s = \nabla_{c'(t)} \tilde{s}$'dir.
:::

$D_t$ dönüşümüne **eğri boyunca kovaryant türev** (covariant derivative along a curve) denir.

::: proof
Teklik. 1. kurala ve, @lem:lcc-local içindeki gibi, $I$ üzerindeki bir tümsek fonksiyonuna göre $(D_t s)(t_0)$ değeri yalnızca $s$'nin $t_0$ yakınındaki değerlerine bağlıdır. $c(t_0)$'ın yakınında $E$'nin, koneksiyon formları $\omega^i_j$ olan bir $s_1, \dots, s_r$ çatısını alın ve $t_0$'ın yakınındaki $t$'ler için $s(t) = y^j(t) \, s_j(c(t))$ yazın. Eğri, çatının tanım kümesinden çıkabilir. Bu yüzden her $s_j$'yi, $M$ üzerinde, $c(t_0)$'ın yakınında $1$ olan bir tümsek fonksiyonuyla çarpın ve çarpım için 2. kuralı kullanın. $t_0$'ın yakınında kurallar şunu zorunlu kılar:
$$ D_t s = \big( \dot{y}^i + \omega^i_j(c'(t)) \, y^j \big) \, s_i(c(t)) . $$ {#eq:lcc-along-curve}

Varlık. $c$'nin bir çatının tanım kümesinin içine gönderdiği bir aralık üzerinde $D_t s$'yi @eq:lcc-along-curve ile tanımlayın. Toplamsaldır ve 1. kural çarpım kuralıdır. 2. kural, @eq:lcc-local-formula ve zincir kuralıdır. Böyle iki aralığın kesişiminde tanımlar, teklik nedeniyle, uyuşur.
:::

$M$'nin bir haritasında, bir $V = V^k \partial_k$ vektör alanının $c$ boyunca türevi şudur:
$$ D_t V = \big( \dot{V}^k + \Gamma^k_{ij} \, \dot{c}^i V^j \big) \partial_k . $$ {#eq:lcc-along-chart}
Eğri yerinde durabilir. Sabit bir eğri boyunca $s$, tek bir vektör uzayında bir eğridir ve $D_t s$ onun alışılmış türevidir. @ex:lcc-projection örneğindeki izdüşümle koneksiyon için $D_t V$, $V'(t)$'nin $T_{c(t)}M$'ye izdüşümüdür.

## Paralel taşıma

::: definition def:lcc-parallel (Paralel kesit)
$c$ boyunca bir **paralel kesit** (parallel section), $c$ boyunca $D_t s = 0$ olan bir $s$ kesitidir. Parçalı pürüzsüz bir eğri boyunca bu, her pürüzsüz parça üzerinde paralel olan sürekli bir kesittir. $E$'nin bir açık küme üzerindeki bir $s$ kesiti, her $X$ vektör alanı için $\nabla_X s = 0$ olduğunda paraleldir.
:::

::: figure fig:lcc-transport {fig=g8-lcc-transport width=1.0}
Yarı eksenleri $2$, $1.5$ ve $1$ olan elipsoit üzerinde taşıma. (a) Kapalı bir eğri ve onun çevresinde okun yönünde taşınan bir vektör. (b) Eğrinin başlayıp bittiği noktadaki teğet düzlem. Vektör $37.6^\circ$ dönmüş olarak geri gelir.
:::

::: theorem thm:lcc-parallel-transport (Paralel taşıma)
$\nabla$, $E$ üzerinde bir koneksiyon, $c \colon [a, b] \to M$ parçalı pürüzsüz bir eğri ve $v \in E_{c(a)}$ olsun. $c$ boyunca $s(a) = v$ olan tek bir $s$ paralel kesiti vardır. $P_c(v) = s(b)$ olan $P_c \colon E_{c(a)} \to E_{c(b)}$ dönüşümü doğrusal bir izomorfizmadır.
:::

::: proof
$[a, b]$ kompakt olduğundan sonlu çoklukta $[t_{m-1}, t_m]$ aralığının birleşimidir ve bunların her biri üzerinde $c$ pürüzsüzdür ve bir çatının tanım kümesinde kalır. Orada $D_t s = 0$ şunu söyler:
$$ \dot{y}(t) = -\omega(c'(t)) \, y(t) . $$ {#eq:lcc-parallel-equation}
Matris kompakt bir aralık üzerinde süreklidir, dolayısıyla sağ taraf $y$'ye göre Lipschitz'dir. @thm:cmap-picard-lindelof gereğince her başlangıç değeri için $[t_{m-1}, t_m]$'nin tamamında tek bir çözüm vardır. Her aralığın sonundaki değer, sonraki aralığın başlangıç değeridir.

Çözümlerin doğrusal bir bileşimi bir çözümdür, dolayısıyla $P_c$ doğrusaldır. Ters yönde dolaşılan eğri boyunca taşıma $P_c$'nin tersidir, çünkü $s(a + b - t)$ onun boyunca paraleldir.
:::

$P_c$ dönüşümü, G3'te yüzeyler için olduğu gibi (@def:geo-parallel-transport), $c$ boyunca paralel taşımadır. Bir parametre değişimi @eq:lcc-parallel-equation denkleminin iki tarafını da aynı çarpanla çarpar, dolayısıyla $P_c$ yalnızca yola ve onun yönüne bağlıdır. $c$'yi $c_1$ izliyorsa ikisi boyunca taşıma $P_{c_1} P_c$'dir. Çözüm, katsayılardaki parametrelere pürüzsüz olarak bağlıdır. Bunu görmek için $t$'yi ve parametreleri, türevleri $1$ ve $0$ olan bilinmeyenler olarak ekleyin. O zaman @eq:lcc-parallel-equation bir vektör alanı olur ve bu alanın akışı açık bir tanım kümesi üzerinde pürüzsüzdür (@thm:vff-fundamental-flows). Denklem doğrusaldır, dolayısıyla her çözüm aralığın sonuna ulaşır ve tanım kümesi bütün bu anları içerir.

::: proposition prop:lcc-from-transport (Taşımasından koneksiyon)
$c$, $c(0) = p$ ve $c'(0) = v$ olan pürüzsüz bir eğri, $P_t$ de $c$ boyunca $E_p$'den $E_{c(t)}$'ye taşıma olsun. $E$'nin $p$ yakınındaki her $s$ kesiti için
$$ \nabla_v s = \frac{d}{dt} \Big|_{t = 0} P_t^{-1} \big( s(c(t)) \big) . $$ {#eq:lcc-from-transport}
:::

::: proof
$E_p$'nin bir tabanını $c$ boyunca taşıyın. Bu, $E_{c(t)}$'nin bir tabanını oluşturan $u_1(t), \dots, u_r(t)$ paralel kesitlerini verir. $s(c(t)) = y^i(t) \, u_i(t)$ yazın. O zaman $D_t u_i = 0$ olduğundan $D_t(s \circ c) = \dot{y}^i u_i$'dir. Ayrıca $P_t^{-1}(s(c(t))) = y^i(t) \, u_i(0)$'dır ve bunun $0$'daki türevi $\dot{y}^i(0) \, u_i(0) = \nabla_v s$'dir.
:::

## Bir enlem çemberinin çevresinde

::: example ex:lcc-latitude (Enlem çemberleri)
Birim küre üzerinde izdüşümle koneksiyonu ve $\theta = t$ ile $\varphi = \text{sabit}$ çemberini alın. @eq:lcc-sphere-forms gereğince bir paralel alanın $e_1, e_2$ çatısındaki bileşenleri $\dot{y}^1 = \cos\varphi \, y^2$ ve $\dot{y}^2 = -\cos\varphi \, y^1$'i sağlar. Demek ki vektör çatıya göre sabit $\cos\varphi$ hızıyla, $e_2$'den $e_1$'e doğru döner. Bir turdan sonra $-2\pi\cos\varphi$ dönmüştür ve bu, şu açıyla dönmenin aynısıdır:
$$ 2\pi (1 - \cos\varphi) . $$ {#eq:lcc-latitude-angle}
$\varphi = 60^\circ$ için açı $\pi$'dir: her vektör kendi negatifi olarak geri gelir. $\varphi = 30^\circ$ için açı $0.8418$, yani $48.2^\circ$'dir. Ekvatorda $2\pi$'dir, ki bu dönme olmaması demektir. Bu açı, @thm:lgb-holonomy teoreminin $K = 1$ için söylediği gibi, çemberin içindeki kalotun alanıdır. @fig:lcc-latitude içindeki resim üç çemberi gösterir.
:::

::: figure fig:lcc-latitude {fig=g8-lcc-latitude width=1.0}
Kutuptan $30^\circ$, $60^\circ$ ve $90^\circ$ uzaktaki üç enlem çemberinin çevresinde taşıma. Vektör önde başlar, kuzeyi gösterir ve çemberin çevresinde doğuya gider. Kalın ok, vektörün geri geldiğindeki hâlidir: $48.2^\circ$, $180^\circ$ ve $0$ dönmüştür.
:::

Açıyı denklem olmadan görebilirsiniz. Küreye çember boyunca değen koninin orada teğet düzlemleri aynıdır, dolayısıyla aynı taşımayı verir. Tepesi çıkarılmış bir koni düzleme açılır ve düzlemde paralel bir vektör sabittir. Koninin yan uzunluğu $\tan\varphi$, çemberin uzunluğu $2\pi\sin\varphi$'dir. Demek ki koni, açısı $2\pi \sin\varphi / \tan\varphi = 2\pi\cos\varphi$ olan bir dilime açılır (@fig:lcc-cone).

::: figure fig:lcc-cone {fig=g8-lcc-cone width=1.0}
Aynı taşıma düz bir kâğıt parçası üzerinde. (a) Kutuptan $60^\circ$ uzaktaki çember boyunca küreye değen koni. (b) Kalın çizgi boyunca kesilip açılmış koni: açısı $2\pi\cos 60^\circ = \pi$ olan bir dilim. Oklar düzlemde paraleldir. İlk kenarda ok tepeyi, son kenarda ise tepenin karşıt yönünü gösterir.
:::

::: check chk:lcc-curves
1. $c$ sabit olsun, $c(t) = p$, ve $u, v \in E_p$ ile $s(t) = (\cos t) u + (\sin t) v$ olsun. $D_t s$'yi hesaplayın. $c$ boyunca hangi kesitler paraleldir?
2. Kutuptan hangi $\varphi$ açılarındaki enlem çemberlerinde, bir turdan sonra her vektör kendisine geri gelir? İki turdan sonra?
3. Bir $\alpha$ $1$-formu için $\nabla_X s = Xs + \alpha(X) s$ ile $E = M \times \mathbb{R}$ olsun. Bir $c$ eğrisi için $P_c$'yi hesaplayın.
:::
