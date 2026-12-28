---
title: "Yükseltme ölçütü"
source: content/G5-algebraic-topology/04-covering-spaces/03-covr-criterion.md
source_hash: "6739e3e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yol her zaman yükselir, ama $S^1$'in birim dönüşümünün $\mathbb{R}$'ye yükseltmesi yoktur, çünkü $\omega_1$'in yükseltmesi bir ilmek değildir. Bu kısım temel gruplarla ifade edilen bir test verir.

## Ölçüt

G1'den hatırlayın: her noktanın her komşuluğu, noktanın yol bağlantılı bir açık komşuluğunu içeriyorsa uzay yerel yol bağlantılıdır (@def:tcon-locally-path-connected). Yerel yol bağlantılı bir uzayın örtü uzayı yerel yol bağlantılıdır, çünkü her yaprak tabanın açık bir alt kümesine homeomorftur.

::: theorem thm:covr-lifting-criterion (Yükseltme ölçütü)
$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ bir örtü dönüşümü ve $f \colon (Y, y_0) \to (X, x_0)$, $Y$ yol bağlantılı ve yerel yol bağlantılı olmak üzere bir dönüşüm olsun. $f$'nin bir $\tilde{f} \colon (Y, y_0) \to (\tilde{X}, \tilde{x}_0)$ yükseltmesi, ancak ve ancak şu koşul sağlanıyorsa vardır:
$$ f_* \pi_1(Y, y_0) \subseteq p_* \pi_1(\tilde{X}, \tilde{x}_0) . $$ {#eq:covr-criterion}
Yükseltme varsa tektir.
:::

::: proof
$\tilde{f}$ varsa @eq:fgrp-functor funktör kuralı gereğince $f_* = p_* \tilde{f}_*$ olur, bu yüzden $f_*$'ın görüntüsü $p_*$'ın görüntüsünün içindedir. $Y$ bağlantılı olduğundan teklik @prop:covr-unique-lift önermesinden çıkar.

Şimdi @eq:covr-criterion koşulunu varsayalım ve $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$ yazalım. *$\tilde{f}$'nin tanımı.* $y \in Y$ olsun. $Y$'de $y_0$'dan $y$'ye bir $\gamma$ yolu alın ve $\tilde{f}(y)$, $f \circ \gamma$'nın $\tilde{x}_0$'dan başlayan yükseltmesinin bitiş noktası olsun. $\tilde{f}(y)$'nin $\gamma$'ya bağlı olmadığını gösterelim. $\gamma'$, $y_0$'dan $y$'ye ikinci bir yol olsun. $y_0$'daki $\gamma \cdot \bar{\gamma}'$ ilmeğinin $\pi_1(Y, y_0)$ içinde bir sınıfı vardır, bu yüzden $(f \circ \gamma) \cdot (f \circ \bar{\gamma}')$ yolunun sınıfı $H$ içindedir. @prop:covr-injective gereğince bu ilmeğin $\tilde{x}_0$'dan başlayan yükseltmesi bir ilmektir. Bu yükseltme, $f \circ \gamma$'nın $\tilde{x}_0$'dan başlayan ve bir $e$ noktasında biten yükseltmesi ile ardından $f \circ \bar{\gamma}'$'nün $e$'den başlayan ve $\tilde{x}_0$'da biten bir $\lambda$ yükseltmesidir. $\bar{\lambda}$ ters yolu $f \circ \gamma'$'yü yükseltir ve $\tilde{x}_0$'da başlar. Bu yüzden $f \circ \gamma'$'nün $\tilde{x}_0$'dan başlayan yükseltmesidir ve $e$'de biter. Demek ki iki yol da $e$ noktasını verir. $y = y_0$ ise sabit yol $\tilde{f}(y_0) = \tilde{x}_0$ verir ve her durumda $p(\tilde{f}(y)) = f(y)$ olur.

*Süreklilik.* $y \in Y$ olsun, $U$, $f(y)$'nin düzgün örtülen bir komşuluğu ve $V$, $U$'nun üzerinde $\tilde{f}(y)$'yi içeren yaprak olsun. $f$ sürekli ve $Y$ yerel yol bağlantılı olduğundan $y$'nin $f(N) \subseteq U$ olan yol bağlantılı bir $N$ açık komşuluğu vardır. $y' \in N$ olsun, $y_0$'dan $y$'ye bir $\gamma$ yolu ve $N$ içinde $y$'den $y'$'ye bir $\eta$ yolu alın ve $\tilde{f}(y')$'yü hesaplamak için $\gamma \cdot \eta$ yolunu kullanın. $f \circ (\gamma \cdot \eta)$'nın yükseltmesi, $f \circ \gamma$'nın $\tilde{f}(y)$'de biten yükseltmesi ile ardından $f \circ \eta$'nın $\tilde{f}(y)$'den başlayan yükseltmesidir. $f \circ \eta$ yolu $U$ içindedir, bu yüzden $\tilde{f}(y)$'den başlayan yükseltmesi $(p|_V)^{-1} \circ f \circ \eta$'dır. Demek ki $\tilde{f}(y') = (p|_V)^{-1}(f(y'))$ olur. Böylece $N$ üzerinde $\tilde{f} = (p|_V)^{-1} \circ f$ olur ve $\tilde{f}$, $y$'de süreklidir.
:::

::: lean thm:covr-lifting-criterion
:::

Teoremin verdiği test **yükseltme ölçütü**dür (lifting criterion). Yerel yol bağlantılılık yalnızca süreklilik için kullanılır. @exr:covr-warsaw, $\pi_1(Y)$'si aşikâr olan yol bağlantılı bir $Y$ uzayı ve $\mathbb{R}$'ye yükseltmesi olmayan bir $Y \to S^1$ dönüşümü verir.

::: corollary cor:covr-simply-connected-lift (Basit bağlantılı bir uzaydan çıkan dönüşümler)
$p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ bir örtü dönüşümü olsun ve $Y$ basit bağlantılı ve yerel yol bağlantılı olsun. Her $f \colon (Y, y_0) \to (X, x_0)$ dönüşümünün $\tilde{f}(y_0) = \tilde{x}_0$ olan tek bir $\tilde{f}$ yükseltmesi vardır.
:::

::: proof
$\pi_1(Y, y_0)$ grubu aşikârdır, bu yüzden @eq:covr-criterion sağlanır.
:::

::: lean cor:covr-simply-connected-lift
:::

Örneğin $n \ge 2$ olsun. O zaman $S^n$ basit bağlantılıdır (@prop:fgrp-sphere), bu yüzden her $f \colon S^n \to S^1$ dönüşümü bir $\tilde{f} \colon S^n \to \mathbb{R}$ dönüşümüne yükselir. Doğru büzülebilirdir, bu yüzden $\tilde{f}$ ve $f = p \circ \tilde{f}$ sıfıra homotoptur.

## Üç uygulama

::: example ex:covr-roots (Çember dönüşümlerinin kökleri)
$f \colon S^1 \to S^1$, $f(1) = 1$ olan ve derecesi $d$ olan bir dönüşüm ve $n \ge 1$ olsun. $f$'nin ne zaman $n$. dereceden bir kökü, yani $g(1) = 1$ olan ve her $z$ için $g(z)^n = f(z)$ olan bir $g \colon S^1 \to S^1$ dönüşümü olduğunu soruyoruz. Böyle bir $g$, $f$'nin $p_n(z) = z^n$ örtüsü boyunca bir yükseltmesidir. @ex:covr-sheets-examples gereğince $(p_n)_* \pi_1(S^1)$, $n \mathbb{Z}$'dir ve $f_* \pi_1(S^1)$, $d \mathbb{Z}$'dir. @thm:covr-lifting-criterion gereğince $g$ ancak ve ancak $d \mathbb{Z} \subseteq n \mathbb{Z}$ ise, yani $n$, $d$'yi bölüyorsa vardır. O zaman $g$ tektir ve derecesi $d / n$'dir.
:::

::: example ex:covr-logarithm (Sürekli bir logaritma)
$\exp \colon \mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ dönüşümü bir örtü dönüşümüdür. $\mathbb{C} \setminus \{ 0 \} \cong (0, \infty) \times S^1$ altında, $x \mapsto e^x$ homeomorfizması ile $y \mapsto e^{i y}$ örtüsünün çarpımıdır. $\Omega \subseteq \mathbb{C} \setminus \{ 0 \}$ basit bağlantılı bir açık küme ve $z_0 \in \Omega$ olsun. @cor:covr-simply-connected-lift gereğince $\Omega$'nın içerme dönüşümünün bir $L \colon \Omega \to \mathbb{C}$ yükseltmesi vardır; burada $L(z_0)$, $z_0$'ın istenen herhangi bir logaritması olarak seçilebilir. O zaman $\Omega$ üzerinde $e^{L(z)} = z$ olur, yani $L$, $\Omega$ üzerinde sürekli bir logaritmadır.
:::

Üçüncü uygulama, @prop:svk-surfaces gereğince $\pi_1(\mathbb{R}P^2)$'nin mertebesinin $2$ olmasını kullanır.

::: proposition prop:covr-rp2-circle (Projektif düzlemden çembere dönüşümler) {lean="none: the proof needs the fundamental group of the projective plane, which this library has not stated yet"}
Her $f \colon \mathbb{R}P^2 \to S^1$ dönüşümü sıfıra homotoptur.
:::

::: proof
$\mathbb{R}P^2$ uzayı $S^2$'nin görüntüsü olduğundan yol bağlantılıdır ve $S^2 \to \mathbb{R}P^2$ yerel bir homeomorfizma olduğundan (@ex:covr-sphere-projective) yerel yol bağlantılıdır. Bir $y_0$ taban noktası seçin ve çemberi $f(y_0) = (1, 0)$ olacak biçimde döndürün. $f_* \pi_1(\mathbb{R}P^2, y_0)$ görüntüsü, $\mathbb{Z}$'nin en çok $2$ elemanlı bir alt grubudur. Böyle tek alt grup $0$'dır, çünkü $\mathbb{Z}$'nin mertebesi $2$ olan elemanı yoktur. Demek ki @eq:covr-criterion, $p \colon \mathbb{R} \to S^1$ örtüsü için sağlanır ve $f$'nin bir $\tilde{f} \colon \mathbb{R}P^2 \to \mathbb{R}$ yükseltmesi vardır. $(y, t) \mapsto p((1 - t) \tilde{f}(y))$ homotopisi $f$'den sabit bir dönüşüme gider.
:::

@fig:covr-sphere-rp2 içindeki ilmek sıfıra homotop değildir. Kuzey kutbundan başlayan yükseltmesi güney kutbunda biter, bu yüzden @prop:covr-injective gereğince sınıfı $p_*$'ın aşikâr görüntüsünde değildir.

## İzomorf örtü uzayları

$p_2 \circ \varphi = p_1$ olan bir $\varphi \colon \tilde{X}_1 \to \tilde{X}_2$ homeomorfizması varsa $p_1 \colon \tilde{X}_1 \to X$ ve $p_2 \colon \tilde{X}_2 \to X$ örtü uzayları izomorftur. $z \mapsto z^2$ dönüşümü ile @ex:covr-sphere-projective içindeki $S^1 \to \mathbb{R}P^1$ dönüşümü, bir $\mathbb{R}P^1 \cong S^1$ homeomorfizmasıyla izomorftur.

::: proposition prop:covr-isomorphic (İki örtü uzayı ne zaman izomorftur) {lean="none: this library has not stated it yet"}
$X$ yol bağlantılı ve yerel yol bağlantılı olsun; $p_1 \colon (\tilde{X}_1, \tilde{x}_1) \to (X, x_0)$ ve $p_2 \colon (\tilde{X}_2, \tilde{x}_2) \to (X, x_0)$, $\tilde{X}_1$ ve $\tilde{X}_2$ yol bağlantılı olmak üzere örtü dönüşümleri olsun. $\varphi(\tilde{x}_1) = \tilde{x}_2$ olan bir $\varphi$ izomorfizması, ancak ve ancak şu eşitlik sağlanıyorsa vardır:
$$ p_{1*} \pi_1(\tilde{X}_1, \tilde{x}_1) = p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2) . $$ {#eq:covr-same-subgroup}
Taban noktaları olmadan, $\tilde{X}_1$ ile $\tilde{X}_2$ ancak ve ancak bu iki alt grup $\pi_1(X, x_0)$ içinde eşlenik ise izomorftur.
:::

::: proof
$\tilde{X}_1$ ve $\tilde{X}_2$ uzayları, $X$'in örtü uzayları olarak yerel yol bağlantılıdır. $\varphi$ varsa $p_{1*} = p_{2*} \varphi_*$ ve $p_{2*} = p_{1*} (\varphi^{-1})_*$ olur, bu yüzden iki görüntü eşittir. Tersine, @eq:covr-same-subgroup eşitliğini varsayalım. @thm:covr-lifting-criterion gereğince $p_1$'in $p_2$ boyunca $\varphi(\tilde{x}_1) = \tilde{x}_2$ olan bir $\varphi \colon \tilde{X}_1 \to \tilde{X}_2$ yükseltmesi, $p_2$'nin de $p_1$ boyunca $\psi(\tilde{x}_2) = \tilde{x}_1$ olan bir $\psi \colon \tilde{X}_2 \to \tilde{X}_1$ yükseltmesi vardır. $\psi \circ \varphi$ dönüşümü, $p_1$'in $p_1$ boyunca $\tilde{x}_1$'i sabit bırakan bir yükseltmesidir ve $\tilde{X}_1$'in birim dönüşümü de böyle bir yükseltmedir. @prop:covr-unique-lift gereğince $\psi \circ \varphi$ birim dönüşümdür. Aynı biçimde $\varphi \circ \psi$ de birim dönüşümdür, dolayısıyla $\varphi$ bir homeomorfizmadır.

İkinci iddia için, bir $\varphi$ izomorfizması $\tilde{x}_1$'i $p_2^{-1}(x_0)$ lifinin bir noktasına gönderir. @lem:covr-conjugate gereğince bu lifin noktalarındaki alt gruplar $p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2)$'nin eşlenik sınıfını oluşturur. Demek ki $\tilde{X}_1 \cong \tilde{X}_2$ ancak ve ancak $\tilde{X}_1$'in alt grubu bu alt gruplardan biri ise geçerlidir.
:::

Demek ki yol bağlantılı bir örtü uzayı, izomorfizma farkıyla, $\pi_1(X, x_0)$'ın eşleniklik farkıyla belirli bir alt grubuyla belirlenir. Kısım 4.5, $X$ üzerinde hafif bir koşul daha varken her alt grubun ortaya çıktığını gösterir.

::: check chk:covr-criterion
1. $f(1) = 1$ olan hangi $f \colon S^1 \to S^1$ dönüşümleri, $z \mapsto z^4$ boyunca, $1$'i $i$'ye gönderen bir dönüşüme yükselir?
2. $f \colon S^1 \to S^1 \times S^1$, $f(z) = (z^2, z^3)$ olsun. $f$, $\mathbb{R}^2$'ye yükselir mi? Sabit değerli $S^2 \to S^1 \times S^1$ dönüşümü yükselir mi?
3. Çemberin $z \mapsto z^2$ dönüşümü ile $2$ yapraklı $S^1 \times \{ 0, 1 \} \to S^1$ aşikâr örtüsünün neden izomorf olmadığını açıklayın.
:::
