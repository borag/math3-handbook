---
title: Çözümler
source: content/G2-classical-geometry/02-plane-isometries/solutions.md
source_hash: "527ecbc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ipl-isometries
1. Hayır. $(0, 0)$ ve $(0, 1)$ noktalarının uzaklığı $1$'dir, görüntüleri $(0, 0)$ ve $(0, 2)$ noktalarının uzaklığı ise $2$'dir. Dönüşüm doğrusal bir birebir örten dönüşümdür, bu yüzden @lem:ipl-lines-to-lines lemmasının üç maddesini de sağlar. Lemma izometrileri karakterize etmez.
2. $f(3, 5) = (3, 5)$. Üç nokta aynı doğru üzerinde değildir, bu yüzden @thm:ipl-three-point gereğince $f$ birim dönüşümdür.
3. $Q - P = (2, 4)$ ve $\lVert Q \rVert^2 - \lVert P \rVert^2 = 34 - 2 = 32$. $2X \cdot (2, 4) = 32$ denklemi $x + 2y = 8$ olur. $(2, 3)$ orta noktası bu denklemi sağlar.
:::

::: answer chk:ipl-reflections
1. $(x, y) \mapsto (x, 2 - y)$. @def:ipl-reflection tanımında $P = (0, 1)$ ve $\mathbf{n} = (0, 1)$ alın.
2. $(0, 0)$ ve $(2, 2)$ noktalarının orta dikmesi, yani $x + y = 2$ doğrusu.
3. $g_1$ dönüşümü $A$'yı sabit bırakır ve uzaklıkları korur, bu yüzden $|A\, g_1(B)| = |g_1(A)\, g_1(B)| = |AB|$ olur. Böylece $A$, $g_1(B)$'ye ve $B$'ye aynı uzaklıktadır ve @lem:ipl-bisector gereğince bunların orta dikmesi üzerindedir.
:::

::: answer chk:ipl-affine
1. $\rho_{P, \pi/2}(x) = R_{\pi/2} x + (P - R_{\pi/2} P)$. Burada $R_{\pi/2} P = (-2, 1)$ olduğundan $A = R_{\pi/2}$ ve $b = (3, 1)$ bulunur.
2. Hayır. Determinantı $-9/25 - 16/25 = -1$'dir. Bu matris, $\cos 2\varphi = 3/5$ ve $\sin 2\varphi = 4/5$ olan $S_\varphi$'dir. Sabit vektörler $-\frac{2}{5} u_1 + \frac{4}{5} u_2 = 0$ denklemini çözer, bu yüzden ayna, $O$'dan geçen ve yönü $(2, 1)$ olan doğrudur, yani $y = x/2$.
3. Çarpım kuralına göre bu dönüşüm $(R_{\pi/2}, R_{\pi/2}(0, 1) + (1, 0)) = (R_{\pi/2}, (0, 0))$ olur, yani $O$ etrafında $\pi/2$ kadar dönmedir.
:::

::: answer chk:ipl-classification
1. $\ell$ doğrusundan $m$ doğrusuna giden vektör $(3, 0)$'dır. Böylece $\sigma_m \sigma_\ell = \tau_{(6, 0)}$ ve $\sigma_\ell \sigma_m = \tau_{(-6, 0)}$ olur.
2. Matris $\mathrm{diag}(-1, 1)$'dir, determinantı $-1$'dir ve $b = (2, 3)$'tür. $Ab + b = (0, 6) \ne 0$ olduğundan bu bir kayan yansımadır. Vektörü $(0, 3)$'tür ve $f - (0, 3)$ dönüşümü $(x, y) \mapsto (-x + 2, y)$ olup $x = 1$ doğrusuna göre yansımadır. Dolayısıyla eksen $x = 1$'dir.
3. Hayır, dört yansımanın çarpımı @cor:ipl-orientation gereğince yön korur, kayan yansıma ise yön değiştirir. Evet: $m$ ve $n$ kesişiyorsa $\sigma_\ell \sigma_\ell \sigma_n \sigma_m$ çarpımı $\sigma_n \sigma_m$ dönmesidir.
:::

::: answer chk:ipl-composition
1. $\tau_{2(P - Q)}$ ötelemesi. Gerçekten $\rho_{P, \pi}(x) = 2P - x$ olduğundan çarpım $x$'i $2P - (2Q - x) = x + 2(P - Q)$ noktasına götürür.
2. $g$ dönüşümü yön değiştirir ve $g(0, 1) = (0, -1)$ olur, bu yüzden @prop:ipl-conjugation gereğince eşlenik $\rho_{(0, -1), -\pi/2}$ dönüşümüdür.
3. Hayır. $\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}}$ kuvvetlerinin hepsi farklıdır, bu yüzden $\tau_{\mathbf{v}}$ dönüşümünü içeren bir grup sonsuzdur.
:::

::: answer chk:ipl-similarities
1. Oran $|2| = 2$'dir ve sabit nokta $3/(1 - 2) = -3$'tür.
2. $\delta_{C, 3}(z) = C + 3(z - C) = 3z - 2C = 3z - 2 - 2i$.
3. Hayır. @prop:ipl-complex-form gereğince bu dönüşüm yön değiştirir, sarmal benzerlik ise yön korur.
:::

::: answer chk:ipl-compute
1. Matris koordinatların yerini değiştirir, determinantı $-1$'dir ve $b = (1, 1)$'dir. O zaman $Ab + b = (2, 2) \ne 0$ olur, yani $f$ bir kayan yansımadır. Vektörü $(1, 1)$, ekseni $y = x$ doğrusudur.
2. Önce $g(O) = (2, 0)$ olur ve $r_1$, $x = 1$ doğrusuna göre yansımadır. Sonra $r_1 \tau_{(2, 0)}$ dönüşümü $(x, y) \mapsto (-x, y)$ olur, bu $\mathbf{e}_1$'i $(-1, 0)$ noktasına götürür ve $r_2$, $x = 0$ doğrusuna göre yansımadır. Artık $g$ birim dönüşümdür ve liste $\sigma_{x = 1}, \sigma_{x = 0}$ olur.
3. $\det A = -1$ ise $A \ne I$ olur. Yön değiştiren iki tür, yani yansıma ve kayan yansıma, yalnızca $f$'nin karesiyle ayrılır.
:::

## Alıştırmalar

::: solution exr:ipl-reflection-matrix
Doğru üzerinde $P = (0, 1)$ noktasını ve birim normal olarak $\mathbf{n} = (2, -1)/\sqrt{5}$ vektörünü alın. O zaman $(x - P) \cdot \mathbf{n} = (2x - y + 1)/\sqrt{5}$ olur ve
$$\sigma(x, y) = (x, y) - \tfrac{2}{5}(2x - y + 1)(2, -1) = \Big( \frac{-3x + 4y - 4}{5}, \frac{4x + 3y + 2}{5} \Big).$$
$(0, 1)$ noktasında bu $(0, 5/5) = (0, 1)$ verir, $(1, 3)$ noktasında ise $(5/5, 15/5) = (1, 3)$ verir.
:::

::: solution exr:ipl-two-meeting
$\sigma_\ell$ dönüşümü $(x, y) \mapsto (x, -y)$'dir ve $\sigma_m$ koordinatların yerini değiştirir. Böylece $\sigma_m \sigma_\ell(x, y) = (-y, x)$ olur, bu $O$ etrafında $\pi/2$ kadar dönmedir, ve $\sigma_\ell \sigma_m(x, y) = (y, -x)$ olur, bu da $-\pi/2$ kadar dönmedir. $\ell$ doğrusundan $m$ doğrusuna açı $\pi/4$ olduğundan bu, @prop:ipl-two-reflections ile uyumludur.
:::

::: solution exr:ipl-type
1. $\varphi = \pi/4$ için @prop:ipl-o2 gereğince $y = x$ doğrusuna göre yansıma.
2. Matris $-I = R_\pi$'dir, yani bu bir yarım dönüştür. Sabit noktası $x = -x + 4$ ve $y = -y + 2$ denklemlerini çözer, bu yüzden dönüşüm $\rho_{(2, 1), \pi}$'dir.
3. Matris koordinatların yerini değiştirir ve $b = (2, 0)$'dır. O zaman $Ab + b = (2, 2) \ne 0$ olur, yani bu, vektörü $(1, 1)$ olan bir kayan yansımadır. $f - (1, 1)$ dönüşümü $(x, y) \mapsto (y + 1, x - 1)$ olur ve sabit doğrusu $y = x - 1$'dir. Eksen budur.
4. $\tau_{(1, -3)}$ ötelemesi.
:::

::: solution exr:ipl-glide-three
Dönüşüm, $x$ ekseni $\ell$ için $\tau_{(2, 0)} \sigma_\ell$'dir ve @prop:ipl-two-reflections gereğince $\tau_{(2, 0)} = \sigma_{x = 1} \sigma_{x = 0}$'dır. Böylece $f = \sigma_{x = 1} \sigma_{x = 0} \sigma_{y = 0}$ olur. Dönüşüm yön değiştirir, bu yüzden @cor:ipl-orientation gereğince iki yansımanın ya da hiç yansımanın çarpımı değildir. Sabit noktası yoktur, bu yüzden tek bir yansıma da değildir.

Evet, aynalar $x$ ekseninden kaçınabilir. $\sigma_{x = 0} \sigma_{y = 0}$ çarpımı $O$ etrafında yarım dönüştür, $\sigma_{y = x} \sigma_{y = -x}$ de öyledir. Böylece $f = \sigma_{x = 1} \sigma_{y = x} \sigma_{y = -x}$ olur. Kontrol: $(x, y) \mapsto (-y, -x) \mapsto (-x, -y) \mapsto (x + 2, -y)$.
:::

::: solution exr:ipl-conj-translation
$\tau_{\mathbf{v}}$ ötelemesi yön korur ve $O$'yu $\mathbf{v}$'ye götürür, bu yüzden @prop:ipl-conjugation gereğince $\tau_{\mathbf{v}} \rho_{O, \theta} \tau_{\mathbf{v}}^{-1} = \rho_{\mathbf{v}, \theta}$ olur. $\mathbf{v} \ne 0$ ise ve $\theta$, $2\pi$'nin katı değilse bu dönme $O$'yu $\mathbf{v} - R_\theta \mathbf{v} \ne O$ noktasına götürür, yani $O$ etrafında bir dönme değildir. Böylece $O$ etrafındaki dönmelerin alt grubu normal değildir.
:::

::: solution exr:ipl-rotation-centre
$\rho_{O, \pi/2}$ dönmesi $(x, y) \mapsto (-y, x)$'tir ve $\rho_{(1, 0), \pi/2}(x, y) = (1, 0) + R_{\pi/2}(x - 1, y) = (1 - y, x - 1)$'dir. Çarpım $(x, y)$ noktasını önce $(-y, x)$ noktasına, sonra $(1 - x, -y - 1)$ noktasına götürür. Matrisi $-I$'dir ve sabit noktası $(1/2, -1/2)$'dir. Yani bu, $(1/2, -1/2)$ etrafında yarım dönüştür.

@prop:ipl-rotation-product önermesinde $\alpha = \beta = \pi/2$ ve $\alpha + \beta = \pi$'dir. $O$'dan geçen $m$ doğrusu $x$ ekseniyle, açı $m$'den ölçüldüğünde, $\pi/4$ açısı yapar, yani $m$ doğrusu $y = -x$'tir. $(1, 0)$'dan geçen $n$ doğrusu $y = x - 1$'dir. Bunlar $(1/2, -1/2)$ noktasında kesişir ve köşeleri $O$, $(1, 0)$, $(1/2, -1/2)$ olan üçgenin $O$ ve $(1, 0)$ köşelerindeki açıları $\pi/4$'tür.
:::

::: solution exr:ipl-similarity-fixed
$1 + i = \sqrt{2}\, e^{i\pi/4}$ yazın. Oran $\sqrt{2}$, açı $\pi/4$'tür. Merkez $2/(1 - (1 + i)) = 2/(-i) = 2i$'dir. Böylece dönüşüm $\delta_{2i, \sqrt{2}}\, \rho_{2i, \pi/4}$'dir. Kontrol: $2i + (1 + i)(z - 2i) = (1 + i)z + 2i - 2i + 2 = (1 + i)z + 2$.
:::

::: solution exr:ipl-segment-isometries
Uç noktalar, $s$ üzerinde aralarındaki uzaklık $2$ olan tek nokta çiftidir, bu yüzden $f$ onları uç noktalara götürür. @lem:ipl-lines-to-lines gereğince $f$, $O$ orta noktasını sabit bırakır. $f$ iki uç noktayı da sabit bırakıyorsa $O$ ve $(1, 0)$ noktalarını sabit bırakır ve @exr:ipl-two-fixed gereğince birim dönüşümdür ya da $x$ eksenine göre yansımadır. $f$ uç noktaların yerini değiştiriyorsa, $\sigma$ $y$ eksenine göre yansıma olmak üzere $\sigma f$ onları sabit bırakır, bu yüzden $f$ ya $\sigma$ ya da $O$ etrafında yarım dönüştür. Bu dört dönüşümün hepsi $s$'yi $s$'nin üzerine götürür.

$s$'yi $s$'nin üzerine götüren izometriler bir grup oluşturur, çünkü çarpımlar ve tersler bu özelliği korur. Dört elemanın her biri kendi tersidir, yani bu, $4$ elemanlı $D_2$ dihedral grubudur.
:::

::: solution exr:ipl-two-fixed
$PQ$ doğrusunun dışında bir $C$ noktası alın. $f(C) = C$ ise @thm:ipl-three-point gereğince $f$ birim dönüşümdür. Değilse, $f$ onları sabit bıraktığından $P$ ve $Q$ noktalarının $C$'ye ve $f(C)$'ye uzaklıkları aynıdır. @lem:ipl-bisector gereğince ikisi de $C$ ve $f(C)$ noktalarının orta dikmesi üzerindedir, yani bu orta dikme $PQ$ doğrusudur. O zaman @prop:ipl-reflection-facts gereğince $\sigma_{PQ}$, $C$'yi $f(C)$'ye götürür ve $P$, $Q$, $C$ noktalarında $f$ ile aynıdır. Dolayısıyla @thm:ipl-three-point gereğince $f = \sigma_{PQ}$ olur.
:::

::: solution exr:ipl-three-concurrent
@prop:ipl-two-reflections gereğince $\sigma_n \sigma_m$, $m$'den $n$'ye açı $\theta$ olmak üzere $P$ etrafında $2\theta$ kadar dönmedir. $k$, $P$'den geçen ve $\ell$'den açısı $\theta$ olan doğru olsun. O zaman $\sigma_k \sigma_\ell$ aynı dönmedir, bu yüzden
$$\sigma_n \sigma_m \sigma_\ell = \sigma_k \sigma_\ell \sigma_\ell = \sigma_k.$$
Üç paralel doğru için $\sigma_n \sigma_m = \tau_{2\mathbf{w}}$ olur, burada $\mathbf{w}$, $m$'den $n$'ye giden vektördür. $k = \ell + \mathbf{w}$ olsun. O zaman $\sigma_k \sigma_\ell = \tau_{2\mathbf{w}}$ olur ve çarpım yine $\sigma_k$'dir.
:::

::: solution exr:ipl-chasles-synthetic
$f = \sigma_n \sigma_m \sigma_\ell$ olsun. Önce $m$ ve $n$ doğruları bir $Q$ noktasında kesişsin. Çifti $Q$ etrafında döndürün: $\sigma_n \sigma_m = \sigma_{n'} \sigma_{m'}$, burada $m'$, $Q$'dan geçen ve $\ell$'ye dik olan doğrudur. $R$, $m'$ doğrusunun $\ell$ ile kesiştiği nokta olsun. $\sigma_{m'} \sigma_\ell$ çarpımı $R$ etrafında yarım dönüştür, bu yüzden $R$'den geçen her dik doğru çifti $p$, $q$ için $\sigma_p \sigma_q$'ya eşittir. $p$'yi $n'$'ye dik, $q$'yu $n'$'ye paralel seçin. O zaman
$$f = \sigma_{n'} \sigma_p \sigma_q = \sigma_p \sigma_{n'} \sigma_q,$$
çünkü dik doğrulara göre yansımalar değişmelidir. $\sigma_{n'} \sigma_q$ çarpımı $n'$'ye dik, yani $p$'ye paralel bir öteleme olduğundan $f$, ekseni $p$ olan bir kayan yansımadır.

Öteleme birim dönüşüm değildir. $q = n'$ ise $n'$ doğrusu $R$ ve $Q$ noktalarından geçer. $R \ne Q$ için bu $n' = m'$ verir, yani $\sigma_n \sigma_m = \mathrm{id}$ ve $m = n$ olur, o zaman $\ell$, $m$, $n$ ya aynı noktadan geçer ya da hepsi paraleldir. $R = Q$ için $\ell$ doğrusu $Q$'dan geçer ve üç doğru da $Q$'dan geçer. İki durum da dışarıda bırakılmıştır.

$m$ ve $n$ paralelse, üç doğru birden paralel olmadığından $\ell$ ve $m$ kesişir. İlk durumu $f^{-1} = \sigma_\ell \sigma_m \sigma_n$ için uygulayın. $\tau_{\mathbf{v}} \sigma_k$ kayan yansımasının tersi, $\tau_{-\mathbf{v}} \sigma_k$ kayan yansımasıdır.
:::

::: solution exr:ipl-dihedral-mirrors
Dönme yönünü, $\ell$'den $m$'ye açı $\pi/k$ olacak biçimde seçin. O zaman $\rho = \sigma_m \sigma_\ell$, $O$ etrafında $2\pi/k$ kadar dönmedir ve kuvvetleri $k$ elemanlı devirli bir $H$ grubu oluşturur. $\sigma_m = \rho \sigma_\ell$ olduğundan $\sigma_\ell$ ve $\sigma_m$ ile üretilen $G$ grubu $\rho$ ve $\sigma_\ell$ ile üretilir. @prop:ipl-conjugation gereğince $\sigma_\ell \rho \sigma_\ell = \rho^{-1}$ olur, bu yüzden $\sigma_\ell H = H \sigma_\ell$ ve $H \cup \sigma_\ell H$ çarpımlar altında kapalıdır. Böylece $G = H \cup \sigma_\ell H$ olur. $\sigma_\ell H$ elemanları yön değiştirir ve $O$'yu sabit bırakır, yani $O$'dan geçen doğrulara göre $k$ yansımadır. Böylece $G$'nin $2k$ elemanı vardır, tıpkı @thm:ipl-leonardo teoreminin 2. durumunda olduğu gibi.
:::

::: solution exr:ipl-finite-order
@thm:ipl-chasles teoremindeki türleri sırayla gözden geçirin. $\mathbf{v} \ne 0$ olan bir $\tau_{\mathbf{v}}$ ötelemesi için $\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}} \ne \mathrm{id}$ olur. Vektörü $\mathbf{v}$ olan bir $g$ kayan yansıması için $g^{2n} = \tau_{2n\mathbf{v}} \ne \mathrm{id}$ ve $g^{2n + 1}$ yön değiştirir, yani hiçbir kuvvet birim dönüşüm değildir. Bir yansımanın mertebesi $2$'dir. Bir dönme için $\rho_{P, \theta}^n = \rho_{P, n\theta}$ olur ve bu, ancak ve ancak $n\theta$, $2\pi$'nin katıysa, yani bir $j$ tam sayısı için $\theta = 2\pi j/n$ ise birim dönüşümdür.
:::

::: hint exr:ipl-decompose-random
Rastgele çarpımları, `TestRandomProducts` içindeki gibi `Product` ve küçük tam sayı noktaları ile normallerle oluşturun. `len(Decompose(f))` değerini `Classify(f)` ile indekslenen bir tabloyla karşılaştırın. Rastgele verilerde bir yansıma her zaman yansıma verir, iki yansıma aynalar paralel olmadıkça dönme verir, üç yansıma ise aynalar aynı noktada kesişmedikçe ya da paralel olmadıkça kayan yansıma verir. Küçük tam sayı verilerinde bu özel durumlar saymaya değecek kadar sık çıkar.
:::

::: hint exr:ipl-chasles-motion
Önce $\det(A - I) = 0$ olduğunu gösterin: $A^{\mathsf{T}} A = I$ olduğundan, $3$ boyutta $\det(A - I) = \det(I - A^{\mathsf{T}}) = \det(I - A) = -\det(A - I)$ olur. Böylece $A$ bir $\mathbf{u}$ birim vektörünü sabit bırakır ve $\mathbf{u}$'ya dik düzlemde $SO(2)$'nin bir elemanı olarak etki eder. $b = s\mathbf{u} + b'$ yazın, burada $b'$, $\mathbf{u}$'ya diktir. $A \ne I$ ise @thm:ipl-chasles ispatının yön koruyan durumu, $c = Ac + b'$ olan bir $c$ noktası verir.
:::

::: hint exr:ipl-bounded-orbit
$X$ yörüngesi sınırlıdır ve $G$'deki her $g$, $X$'i $X$'in üzerine götürür. $X$'i içeren, en küçük $r$ yarıçaplı ve merkezleri farklı iki kapalı disk varsa $X$ bunların kesişiminde yer alır. Bu kesişim, merkezlerin orta noktası etrafında yarıçapı $r$'den küçük bir diskin içindedir. Böylece en küçük disk tektir. Her $g$ onu $X$'i içeren $r$ yarıçaplı bir diske götürür, bu yüzden $g$ onun merkezini sabit bırakır.
:::

::: hint exr:ipl-napoleon
$P$, $Q$, $R$, sırasıyla $AB$, $BC$, $CA$ üzerindeki üçgenlerin merkezleri olsun ve $ABC$'nin yönünü, $2\pi/3$ kadar $\rho_P$, $\rho_Q$, $\rho_R$ dönmeleri $A \mapsto B$, $B \mapsto C$ ve $C \mapsto A$ yapacak biçimde seçin. $\rho_R \rho_Q \rho_P$ çarpımının açısı $2\pi$'dir ve $A$'yı sabit bırakır, yani birim dönüşümdür. O zaman $\rho_Q \rho_P = \rho_R^{-1} = \rho_{R, 4\pi/3}$ olur. Şimdi @prop:ipl-rotation-product, $PQR$ üçgeninin $P$ ve $Q$ köşelerindeki açılarının $\pi/3$ olduğunu söyler.
:::
