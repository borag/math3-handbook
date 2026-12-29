---
title: Neumann problemi ve dış bölge
source: content/N24-integral-equations/05-boundary-integral-equations/06-layr-neumann.md
source_hash: "33d561e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Neumann probleminde kenardan geçen akış verilir: $\Omega$'da harmonik olan ve $\partial_n^{\mathrm{in}} u = g$ olan $u$'yu bulun. Hiçbir hesap yapmadan iki şey bilinir. @eq:layr-energy-inside gereğince bir çözüm ancak $\int_\Gamma g \, ds = 0$ ise vardır: kaynaksız durağan bir akışta ne kadar girerse o kadar çıkar. Ayrıca $u$ ile birlikte, her $c$ sabiti için $u + c$ de bir çözümdür.

Normal türevi bilindiğinden bir tek tabaka potansiyeli bu probleme uyar. @eq:layr-single-jump gereğince, aşağıdaki denklem sağlanıyorsa $u = S_0\psi$ bir çözümdür:
$$ \big( K' + \tfrac12 \big) \psi = g . $$ {#eq:layr-neumann}
Bu kez $g = 0$ olan denklemin 0'dan farklı bir çözümü vardır. Gerçekten de Gauss lemması gereğince $(K + \frac12) 1 = 0$'dır ve $K + \frac12$ ile $K' + \frac12$'nin sıfır uzaylarının boyutu aynıdır.

::: theorem thm:layr-neumann (Neumann problemi) {lean="none: the library has no layer potentials and no integral equations on a curve"}
1. $(K + \frac12)\varphi = 0$'ın $\varphi \in C(\Gamma)$ çözümleri sabitlerdir. $(K' + \frac12)\psi = 0$'ın $\psi \in C(\Gamma)$ çözümleri, $\int_\Gamma \psi_0 \, ds = 1$ olan bir $\psi_0$ fonksiyonunun katlarıdır.
2. $g \in C(\Gamma)$ için $(K' + \frac12)\psi = g$ denkleminin ancak ve ancak $\int_\Gamma g \, ds = 0$ ise bir çözümü vardır. O zaman tam olarak bir çözüm için $\int_\Gamma \psi \, ds = 0$'dır.
3. $g \in C(\Gamma)$ olsun. $\Omega$'da $\partial_n^{\mathrm{in}} u = g$ normal türevli bir $u$ harmonik fonksiyonu ancak ve ancak $\int_\Gamma g \, ds = 0$ ise vardır. O zaman bütün çözümler $S_0\psi + c$ fonksiyonlarıdır; burada $\psi$, $(K' + \frac12)\psi = g$'nin bir çözümü ve $c$ bir sabittir.
:::

::: proof
*Madde 1.* $(K' + \frac12)\psi = 0$ ve $\int_\Gamma \psi \, ds = 0$ olsun. $\psi = 0$ olduğunu gösterelim. $v = S_0\psi$ potansiyeli için $\partial_n^{\mathrm{in}} v = K'\psi + \frac12 \psi = 0$'dır. @lem:layr-parallel içindeki madde 1 gereğince $v$, $\Omega$'da bir $c$ sabitidir ve süreklilik gereğince $\Gamma$ üzerinde de öyledir. Dışarıdan $\partial_n^{\mathrm{ex}} v = K'\psi - \frac12 \psi = - \psi$'dir. Toplam yük 0'dır, dolayısıyla @lem:layr-parallel içindeki madde 2 şunu söyler:
$$ \int_{\Omega'} |\nabla v|^2 \, dx = \int_\Gamma \bar v \, \psi \, ds = \bar c \int_\Gamma \psi \, ds = 0 . $$
Demek ki $v$, $\Omega'$'da sabittir ve $\psi = - \partial_n^{\mathrm{ex}} v = 0$'dır.

Buradan, $\psi \mapsto \int_\Gamma \psi \, ds$ doğrusal dönüşümü $K' + \frac12$'nin sıfır uzayı üzerinde birebirdir ve bu uzayın boyutu en çok 1'dir. $K + \frac12$'nin sıfır uzayı sabitleri içerir. $-2k$ çekirdeği için @thm:fdet-alternative gereğince iki boyut eşittir. Demek ki ikisi de 1'dir. $K' + \frac12$'nin sıfır uzayında 0'dan farklı bir fonksiyon vardır ve integrali 0 değildir. İntegrale böler ve $\psi_0$'ı elde ederiz.

*Madde 2.* Denklem $\psi + 2K'\psi = 2g$'dir. @thm:fdet-alternative içindeki madde 2 gereğince, ancak ve ancak $\varphi + 2K\varphi = 0$ olan bütün $\varphi$'ler için, yani sabit $\varphi$ için, $\int_\Gamma g \varphi \, ds = 0$ ise çözülebilir. İki çözümün farkı $\psi_0$'ın bir katıdır. $\psi$ bunlardan biriyse, integrali 0 olan tek çözüm $\psi - (\int_\Gamma \psi \, ds) \, \psi_0$'dır.

*Madde 3.* Bir $u$ çözümü varsa @eq:layr-energy-inside gereğince $\int_\Gamma g \, ds = 0$'dır. Tersine, $\int_\Gamma g \, ds = 0$ olsun ve $\psi$ madde 2'deki gibi olsun. O zaman @eq:layr-single-jump gereğince $S_0\psi$ bir çözümdür. İki çözümün $v$ farkı için $\partial_n^{\mathrm{in}} v = 0$'dır, dolayısıyla $v$, @lem:layr-parallel gereğince sabittir.
:::

Bir programda $K' + \frac12$'nin matrisi neredeyse tekildir, çünkü operatörün 0'dan farklı bir sıfır uzayı vardır. Sol tarafa $\int_\Gamma \psi \, ds$ sayısını ekleriz: şu denklemin
$$ \big( K' + \tfrac12 \big) \psi + \int_\Gamma \psi \, ds = g $$ {#eq:layr-neumann-program}
her $g$ için tam olarak bir çözümü vardır. Bunu görmek için $\Gamma$ üzerinde integral alın. @eq:layr-adjoint-charge gereğince birinci terim 0 verir, dolayısıyla $|\Gamma| \int_\Gamma \psi \, ds = \int_\Gamma g \, ds$'dir. $g = 0$ için $\psi$'nin integrali 0'dır ve o zaman teoremin 2. maddesi gereğince $\psi = 0$'dır. Şimdi $-2k(y, x) - 2$ çekirdeği için @thm:fdet-alternative içindeki madde 3'ü kullanın. $\int_\Gamma g \, ds = 0$ ise çözüm, $\int_\Gamma \psi \, ds = 0$ olan çözümdür. Elipsimizde $e^{x_1} \cos x_2$ için, $g$ olarak kesin normal türevle, 64 düğümlü program $x = (.5, .3)$'te $S_0\psi(x) = e^{x_1} \cos x_2 - 1.90291$ bulur ve hata $10^{-11}$'den küçüktür. Sabite @sec:layr-neumann-poincare kısmında döneceğiz.

## Dış Dirichlet problemi

Bir eğrinin dışında Dirichlet problemi sonsuzda bir koşul gerektirir. Birim çemberin dışında $\log|x|$ ile 0'ın sınır değerleri aynıdır. Sınırlı bir çözüm isteriz. $D\varphi$ fonksiyonu orada sınırlıdır, ama sonsuzda 0'a yakınsar ve bu fazla güçlüdür: $f = 1$ için çözüm 1'dir. Bu yüzden bir sabit ekleriz ve onun için $\int_\Gamma \varphi \, ds$ toplamını alırız.

::: theorem thm:layr-exterior (Dış Dirichlet problemi) {lean="none: the library has no layer potentials and no integral equations on a curve"}
$f \in C(\Gamma)$ olsun. Şu denklemin
$$ \big( K + \tfrac12 \big) \varphi + \int_\Gamma \varphi \, ds = f $$ {#eq:layr-exterior}
tam olarak bir $\varphi \in C(\Gamma)$ çözümü vardır. Şu fonksiyon,
$$ u = D\varphi + \int_\Gamma \varphi \, ds \text{ şurada: } \Omega' , \qquad u = f \text{ şunun üzerinde: } \Gamma , $$
$\Omega' \cup \Gamma$ üzerinde sınırlı ve sürekli, $\Omega'$'da harmonik ve $\Gamma$ üzerinde $f$'ye eşit olan tek fonksiyondur. Sonsuzda bir limiti vardır ve
$$ \lim_{|x| \to \infty} u(x) = \int_\Gamma \varphi \, ds = \int_\Gamma f \psi_0 \, ds . $$ {#eq:layr-exterior-limit}
:::

::: proof
*Denklem.* $\varphi$ bir çözüm olsun. @eq:layr-exterior denklemini $\psi_0$ ile çarpar ve integral alırız. @eq:layr-pairing gereğince birinci terim $\int_\Gamma \varphi \, (K' + \frac12)\psi_0 \, ds = 0$ verir. Demek ki $\int_\Gamma \varphi \, ds = \int_\Gamma f \psi_0 \, ds$'dir. $f = 0$ için $\int_\Gamma \varphi \, ds = 0$ ve $(K + \frac12)\varphi = 0$ çıkar. O zaman $\varphi$, @thm:layr-neumann içindeki madde 1 gereğince sabittir ve 0'dır. Denklemin biçimi $\varphi - L\varphi = 2f$'dir; burada $L$'nin çekirdeği sürekli $-2k(x, y) - 2$ fonksiyonudur. @thm:fdet-alternative içindeki madde 3 gereğince her $f$ için tam olarak bir çözüm vardır.

*Fonksiyon.* @thm:layr-double-jump gereğince $u$, $\Omega' \cup \Gamma$ üzerinde süreklidir ve $\Omega'$'da harmoniktir. @eq:layr-double-decay gereğince sınırlıdır ve sonsuzdaki limiti $\int_\Gamma \varphi \, ds$'dir.

*Teklik.* $w$, sınırlı iki çözümün farkı olsun, $|w| \le M$. $w$'nin gerçek olduğunu varsayabiliriz. $\Omega$'da bir $\{ |x - z| \le \rho \}$ kapalı diski seçin. $\varepsilon > 0$ için
$$ h(x) = w(x) - \varepsilon \log \frac{|x - z|}{\rho} , \qquad x \in \Omega' \cup \Gamma . $$
olsun. Bu fonksiyon $\Omega'$'da harmoniktir ve $\Gamma$ üzerinde en çok 0'dır. $R$ büyükse $|x - z| = R$ çemberi üzerinde de en çok 0'dır, çünkü $w \le M$'dir ve logaritma sonsuza ıraksar. $\Omega'$'nın bu çemberin içindeki noktalarının her bağlantılı parçası üzerinde kullanılan @thm:harm-maximum gereğince orada $h \le 0$'dır. Bu, bütün büyük $R$'ler için doğrudur, dolayısıyla $\Omega'$'da $w(x) \le \varepsilon \log \frac{|x - z|}{\rho}$'dur. $\varepsilon \to 0$ iken $w \le 0$ elde ederiz. $-w$ için aynı ispat $w = 0$ verir.
:::

::: example ex:layr-exterior-ellipse (Bir dış problem)
$\Gamma$ yarı eksenleri 2 ve 1 olan elips ve $f(x) = x_1^2$ olsun. 64 düğümlü program sonsuzdaki limiti 2, $u(3, 0) = 2.60612$ ve $u(3, 2) = 2.09983$ bulur. Bir formül bunu kontrol eder. $|\zeta| \ge 1$ olan $\zeta \in \mathbb{C}$ için $x_1 + i x_2 = \frac12 \big( 3\zeta + \frac1\zeta \big)$ koyun. $\zeta = e^{it}$ için bu, $(2 \cos t, \sin t)$ noktasıdır ve orada $f = 4 \cos^2 t = 2 + 2 \cos 2t$'dir. Demek ki $u = 2 + 2 \operatorname{Re} \zeta^{-2}$'dir. $(3, 0)$ noktası için $\zeta = 1 + \sqrt{2/3}$ ve $u = 2 + 2 \zeta^{-2} = 2.60612$'dir.
:::

## Dış Neumann problemi

Dört problemden biri kalıyor. @thm:layr-dirichlet teoreminin ispatındaki 1-3. adımlar onu zaten çözmüştür.

::: proposition prop:layr-outer-neumann (Dış Neumann problemi) {lean="none: the library has no layer potentials and no integral equations on a curve"}
$g \in C(\Gamma)$ olsun.

1. $(K' - \frac12)\psi = g$ denkleminin tam olarak bir $\psi \in C(\Gamma)$ çözümü vardır. $u = S_0\psi$ fonksiyonu $\Omega'$'da harmoniktir, $\partial_n^{\mathrm{ex}} u = g$'dir ve
$$ \int_\Gamma \psi \, ds = - \int_\Gamma g \, ds , \qquad u(x) = \frac{1}{2\pi} \Big( \int_\Gamma g \, ds \Big) \log|x| + O \Big( \frac{1}{|x|} \Big) . $$ {#eq:layr-outer-flux}
2. $\Omega'$'da, dışarıdan normal türevi $g$ olan sınırlı bir harmonik fonksiyon ancak ve ancak $\int_\Gamma g \, ds = 0$ ise vardır. Böyle iki fonksiyonun farkı bir sabittir.
:::

::: proof
*Madde 1.* $\psi = 2K'\psi$'nin yalnızca 0 çözümünün olduğunu gördük. Demek ki @thm:fdet-alternative, $\psi - 2K'\psi = -2g$'nin tam olarak bir $\psi$ çözümünü verir. Normal türev @eq:layr-single-jump ile bulunur. Denklemin $\Gamma$ üzerinde integralini @eq:layr-adjoint-charge ile alır ve $-\int_\Gamma \psi \, ds = \int_\Gamma g \, ds$ buluruz. O zaman @eq:layr-single-infinity son formülü verir.

*Madde 2.* $\int_\Gamma g \, ds = 0$ ise $S_0\psi$, $\Omega'$'da sınırlıdır. Tersine, $v$ sınırlı ve $\partial_n^{\mathrm{ex}} v = g$ olsun. $v$'nin sınır değerleri için @thm:layr-exterior gereğince $v = D\varphi + c$ olan bir $\varphi$ ve bir $c$ sabiti vardır. Demek ki @eq:layr-double-decay gereğince $v - c$, @lem:layr-parallel içindeki madde 2'deki, sonsuzdaki sınırları sağlar. O lemmanın ikinci formülü $\int_\Gamma g \, ds = 0$ olduğunu söyler. $v$ iki çözümün farkıysa $g = 0$'dır ve birinci formül $v - c$'nin sabit olduğunu söyler.
:::

@fig:layr-diagram ve tablo sonuçları bir araya getiriyor. Dört operatör iki devrik operatör çiftidir ve her çift, bir problemi içeriden, bir problemi dışarıdan alır.

::: figure fig:layr-diagram {fig=n24-layr-diagram width=0.9}
Dört problem ve dört operatör. Yatay bir çizgi, birbirinin devriği olan iki operatörü birleştirir. Bunların sıfır uzaylarının boyutu aynıdır: birinci satırda 0, ikinci satırda 1.
:::

| problem | çözüm | denklem | koşul |
| --- | --- | --- | --- |
| iç Dirichlet | $D\varphi$ | $(K - \frac12)\varphi = f$ | yok |
| dış Neumann | $S_0\psi$ | $(K' - \frac12)\psi = g$ | yok, $\int g = 0$ ise sınırlı |
| iç Neumann | $S_0\psi + c$ | $(K' + \frac12)\psi = g$ | $\int g = 0$ |
| dış Dirichlet | $D\varphi + \int\varphi$ | $(K + \frac12)\varphi + \int\varphi = f$ | yok |

::: check chk:layr-neumann
1. $\Gamma$ birim çember ve $g = \cos\theta$ olsun. $(K' + \frac12)\psi = g$'nin integrali 0 olan $\psi$ çözümünü ve iç Neumann probleminin bütün çözümlerini bulun.
2. $\Gamma$ birim çember ve $f = 1 + \cos\theta$ olsun. Dışarıdaki sınırlı çözümü tahmin edin. Sonsuzdaki limiti nedir?
3. $\Gamma$ birim çember ve $g = 1$ olsun. $(K' - \frac12)\psi = g$'yi çözün. Dışarıda $S_0\psi$ nedir?
:::
