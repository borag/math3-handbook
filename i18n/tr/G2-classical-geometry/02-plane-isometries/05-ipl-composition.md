---
title: Bileşke ve eşleme
source: content/G2-classical-geometry/02-plane-isometries/05-ipl-composition.md
source_hash: "e5afd1ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:ipl-two-reflections içindeki serbestlik, izometrilerin çarpımlarını doğrularla oynanan bir oyuna dönüştürür. İlk örnek, farklı noktalar etrafındaki iki dönmenin çarpımıdır.

::: proposition prop:ipl-rotation-product (İki dönmenin çarpımı) {lean="none: the proof is long and is left to a later pass"}
$P \ne Q$ olsun ve $\alpha$ ile $\beta$, $0$ ile $2\pi$ arasında ve ikisinden de farklı açılar olsun.

1. $\alpha + \beta$ sayısı $2\pi$ değilse, $\rho_{Q, \beta} \rho_{P, \alpha}$ bir $R$ noktası etrafında $\alpha + \beta$ kadar dönmedir. $\alpha + \beta < 2\pi$ ise $R$, $P$ ve $Q$ köşelerindeki açıları $\alpha/2$ ve $\beta/2$ olan bir $PQR$ üçgeninin üçüncü köşesidir.
2. $\alpha + \beta = 2\pi$ ise $\rho_{Q, \beta} \rho_{P, \alpha}$ bir ötelemedir.
:::

::: proof
$\ell$, $PQ$ doğrusu olsun. @prop:ipl-two-reflections gereğince $\rho_{P, \alpha} = \sigma_\ell \sigma_m$ yazabiliriz. Burada $m$ doğrusu $P$'den geçer ve $m$'den $\ell$'ye olan açı $\alpha/2$'dir. Aynı biçimde $\rho_{Q, \beta} = \sigma_n \sigma_\ell$ olur. Burada $n$ doğrusu $Q$'dan geçer ve $\ell$'den $n$'ye olan açı $\beta/2$'dir. O zaman
$$\rho_{Q, \beta} \rho_{P, \alpha} = \sigma_n \sigma_\ell \sigma_\ell \sigma_m = \sigma_n \sigma_m.$$
$m$ ve $n$ doğruları, @fig:ipl-rotations içindeki resimde olduğu gibi $\ell$ ile $\alpha/2$ ve $\beta/2$ açıları yapar. Bu doğrular ancak ve ancak $\alpha/2 + \beta/2 = \pi$ ise paraleldir ve o zaman çarpım bir ötelemedir. Aksi durumda bir $R$ noktasında kesişirler ve $m$'den $n$'ye olan açı $\alpha/2 + \beta/2$ olur. Böylece çarpım, $R$ etrafında $\alpha + \beta$ kadar dönmedir.
:::

::: figure fig:ipl-rotations {fig=g2-ipl-rotations width=0.6}
İki dönmenin çarpımı. $P$'den geçen $m$ doğrusu $PQ$ doğrusuyla $\alpha/2$ açısı yapar, $Q$'dan geçen $n$ doğrusu ise $\beta/2$ açısı yapar. $\rho_{P, \alpha}$ dönmesi $\sigma_\ell \sigma_m$'dir, $\rho_{Q, \beta}$ ise $\sigma_n \sigma_\ell$'dir. Çarpımları $\sigma_n \sigma_m$, $R$ etrafında $\alpha + \beta$ kadar dönmedir.
:::

Şimdi eşleme yapalım. Bir grupta $h$'nin $g$ ile eşleniği $g h g^{-1}$'dir. İzometriler için bu, $h$'nin $g$ üzerinden görülmüş hâlidir: $h$'nin $P$'de yaptığını $g(P)$'de yapar.

::: proposition prop:ipl-conjugation (İzometrilerin eşlenikleri) {lean="none: this library has not stated it yet"}
$g(x) = Ax + b$ bir izometri olsun.

1. $g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$.
2. $g \sigma_\ell g^{-1} = \sigma_{g(\ell)}$.
3. $g$ yön koruyorsa $g \rho_{P, \theta} g^{-1} = \rho_{g(P), \theta}$, $g$ yön değiştiriyorsa $\rho_{g(P), -\theta}$ olur.
4. Ekseni $\ell$ ve vektörü $\mathbf{v}$ olan bir kayan yansımanın eşleniği, ekseni $g(\ell)$ ve vektörü $A\mathbf{v}$ olan bir kayan yansımadır.
:::

::: proof
(1) Ters dönüşüm $g^{-1}(x) = A^{-1}(x - b)$ olduğundan $g \tau_{\mathbf{v}} g^{-1}(x) = A(A^{-1}(x - b) + \mathbf{v}) + b = x + A\mathbf{v}$ bulunur.

(2) $h = g \sigma_\ell g^{-1}$ dönüşümü, determinantlar nedeniyle yön değiştirir. $X$ noktası $\ell$ üzerindeyken her $g(X)$ noktasını sabit bırakır. Bu noktalar, @lem:ipl-lines-to-lines gereğince ve $g$ birebir örten olduğu için $g(\ell)$ doğrusunu oluşturur. Sabit noktalardan oluşan bir doğrusu olan yön değiştiren bir izometri, @thm:ipl-chasles gereğince bir yansımadır. Dolayısıyla $h = \sigma_{g(\ell)}$.

(3) $h = g \rho_{P, \theta} g^{-1}$ dönüşümü yön korur ve $g(P)$'yi sabit bırakır, yani $g(P)$ etrafında bir dönmedir. Doğrusal kısmı $A R_\theta A^{-1}$'dir. $A$ bir dönme matrisiyse bu $R_\theta$'dır, çünkü dönme matrisleri değişmelidir. $A$ bir yansıma matrisiyse bu $R_{-\theta}$'dır, çünkü $S_\beta S_\alpha = R_{2(\beta - \alpha)}$ formülünden $S_\varphi R_\theta S_\varphi = R_{-\theta}$ çıkar.

(4) Kayan yansımayı $\tau_{\mathbf{v}} \sigma_\ell$ olarak yazın ve (1) ve (2) ile birlikte $g \tau_{\mathbf{v}} \sigma_\ell g^{-1} = (g \tau_{\mathbf{v}} g^{-1})(g \sigma_\ell g^{-1})$ eşitliğini kullanın. $A\mathbf{v}$ vektörü $g(\ell)$'ye paraleldir.
:::

Önerme, $E(2)$'nin [[conjugacy-class|eşlenik sınıflarını]] verir. Her doğru, bir $g$ izometrisi için $g(\ell)$ biçimindedir, dolayısıyla bütün yansımalar eşleniktir. İki öteleme, ancak ve ancak vektörlerinin uzunlukları aynıysa eşleniktir. $\theta$ ve $\theta'$ kadar iki dönme, $\theta$ sayısı $2\pi$'nin katı değilken, ancak ve ancak $2\pi$'nin katları farkıyla $\theta' = \pm\theta$ ise eşleniktir. İki kayan yansıma, ancak ve ancak vektörlerinin uzunlukları aynıysa eşleniktir. Her durumda sınıfın koruduğu nicelik bir uzaklık ya da bir açıdır. Bu, Bölüm 12'deki bir ilkenin ilk izidir: bir geometrinin değişmezleri, grubunun koruduğu niceliklerdir.

Şimdi $E(2)$'nin sonlu alt gruplarını bulalım. Bir çiçek ya da bir binanın planı gibi sınırlı bir şeklin simetri grubu hiç öteleme içermez ve çoğu zaman sonludur. Her nokta, sonlu sayıda noktanın ağırlık merkezidir ve izometriler ağırlık merkezlerini korur, çünkü afindirler: toplamı $1$ olan $\lambda_i$ ağırlıkları için
$$g\Big(\sum_i \lambda_i x_i\Big) = A \sum_i \lambda_i x_i + b = \sum_i \lambda_i (A x_i + b) = \sum_i \lambda_i\, g(x_i).$$

::: theorem thm:ipl-leonardo (İzometrilerin sonlu grupları) {lean="none: the proof is long and is left to a later pass"}
$G$, $E(2)$'nin $n$ elemanlı sonlu bir alt grubu olsun. O zaman $G$'nin bütün elemanları bir $c$ noktasını sabit bırakır ve şunlardan biri geçerlidir:

1. $G$, $c$ etrafında $2\pi/n$'nin katları kadar dönmelerden oluşan devirli gruptur;
2. $n = 2k$ ve $G$, bir $D_k$ [[dihedral-group|dihedral grubudur]]: $c$ etrafında $2\pi/k$'nin katları kadar olan $k$ dönmeyi ve $c$'den geçen $k$ doğruya göre yansımaları içerir.
:::

::: proof
Bir $x_0$ noktası alın ve $c$, görüntülerinin ağırlık merkezi olsun: $c = \frac{1}{n} \sum_{h \in G} h(x_0)$. $G$'den alınan $g$ için ağırlık merkezi kuralı $g(c) = \frac{1}{n} \sum_{h} gh(x_0) = c$ verir, çünkü $h \mapsto gh$, $G$'nin birebir örten bir dönüşümüdür. $c$ noktasını bir ötelemeyle $O$'ya taşıyın. Bu, $G$'nin eşleniğini verir ve @prop:ipl-conjugation gereğince dönmeler dönme, yansımalar yansıma olarak kalır. Böylece $G$'nin $O$'yu sabit bıraktığını varsayabiliriz. O zaman $G$, $O(2)$'nin bir alt grubudur.

$G$'nin dönmeleri, $m$ elemanlı bir $H$ alt grubu oluşturur. $m = 1$ ise $\theta = 2\pi$ olsun. Aksi durumda $\theta$, $H$ içindeki $R_\theta$ dönmelerinin $(0, 2\pi)$ aralığındaki açılarının en küçüğü olsun. $H$ içindeki her $R_\psi$ için $\psi = q\theta + r$ yazın, burada $0 \le r < \theta$ olsun. O zaman $R_r = R_\psi R_\theta^{-q}$, $H$ içindedir. $\theta$'nın seçimi gereğince $r = 0$ olur. Demek ki $H$, $R_\theta$ tarafından üretilen devirli gruptur ve $\theta = 2\pi/m$.

$G = H$ ise bu, 1. durumdur. Aksi durumda $G$'nin bir $s$ yansıması vardır. $G$ içindeki yön değiştiren her $g$ için $s^{-1} g$ çarpımı $H$ içindedir. Dolayısıyla $G = H \cup sH$ ve $n = 2m$ olur. $sH$'nin elemanları $O$'yu sabit bırakan yön değiştiren matrislerdir: $O$'dan geçen $m$ doğruya göre yansımalar. $R_\theta$ dönmesi ve $s$ yansıması, @prop:ipl-conjugation gereğince $s R_\theta s = R_\theta^{-1}$ eşitliğini sağlar, dolayısıyla $G$, @def:grp-dihedral tanımındaki $D_m$ dihedral grubudur.
:::

Teorem, Leonardo da Vinci'nin (1452-1519) adını taşır. Hermann Weyl, 1952 tarihli simetri derslerinde Leonardo'nun merkezî bir yapının sahip olabileceği simetrileri sıraladığını ve devirli ile dihedral grupları bulduğunu anlatır [@weyl1952]. @fig:ipl-leonardo içindeki resim her türden birer desen gösterir.

::: figure fig:ipl-leonardo {fig=g2-ipl-leonardo width=0.7}
(a) Grubu mertebesi $5$ olan devirli grup olan bir desen: $72^\circ$'nin katları kadar dönmeler vardır, ayna yoktur. (b) Grubu mertebesi $10$ olan dihedral grup olan bir desen: merkezden geçen beş ayna vardır.
:::

::: check chk:ipl-composition
1. $P \ne Q$ olan iki nokta için $\rho_{P, \pi} \rho_{Q, \pi}$ nedir?
2. $\ell$, $x$ ekseni ve $g = \sigma_\ell$ olsun. $g \rho_{(0, 1), \pi/2} g^{-1}$ dönüşümünü bulun.
3. İzometrilerin sonlu bir grubu, $\mathbf{v} \ne 0$ olan bir $\tau_{\mathbf{v}}$ ötelemesi içerebilir mi?
:::
