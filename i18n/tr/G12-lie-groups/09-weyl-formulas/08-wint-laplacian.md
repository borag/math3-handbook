---
title: "Laplace operatörü ve bayrak manifoldu"
source: content/G12-lie-groups/09-weyl-formulas/08-wint-laplacian.md
source_hash: "6cbc4a18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V(\lambda)$'nın matris katsayıları $G$ üzerindeki bir diferansiyel operatörün özfonksiyonlarıdır ve bunların bazıları $V(\lambda)$'nın bir kopyasını oluşturur.

## Casimir operatörü

$\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım ve ortonormal bir $X_1, \dots, X_d$ tabanı seçin. İç çarpımın ötelemeleri $G$ üzerinde iki yanlı değişmez bir Riemann metriği verir. Bir $X \in \mathfrak{g}$ vektörü, pürüzsüz fonksiyonlar üzerinde sol değişmez bir alan olarak, $s = 0$'da $(Xf)(g) = \frac{d}{ds}f(g\exp sX)$ ile etki eder. Casimir operatörü şudur:
$$ \Omega f = \sum_{k=1}^d X_k(X_kf) . $$ {#eq:wint-omega}
Bu operatör tabana bağlı değildir, çünkü bir ortonormal tabandan ötekine geçiş matrisi ortogonaldir. Metriğin [[laplace-beltrami|Laplace-Beltrami operatörüdür]]: $X_k$'nin akışı, Haar ölçüsünü koruyan sağ ötelemelerden oluşur, dolayısıyla $\operatorname{div} X_k = 0$'dır ve @prop:sutw-casimir önermesinin ispatı geçerlidir. İç çarpım, @eq:mtor-form ile birlikte, $i\mathfrak{t}$ ve $i\mathfrak{t}^*$ üzerinde iç çarpımlar verir. Bu kısımda $|\mu|^2 = (\mu, \mu)$ yazarız.

::: proposition prop:wint-laplacian (Laplace operatörünün özdeğerleri) {lean="none: the statement uses the Laplace operator of a compact Lie group, which Mathlib does not have"}
$V(\lambda)$'nın her $\varphi$ matris katsayısı şunu sağlar:
$$ -\Omega\varphi = c_\lambda\varphi , \qquad c_\lambda = |\lambda + \rho|^2 - |\rho|^2 = |\lambda|^2 + 2(\lambda, \rho) . $$ {#eq:wint-casimir}
Ayrıca $\lambda \ne 0$ için $c_\lambda > 0$'dır.
:::

::: proof
$\varphi(g) = \langle v, gw \rangle$ için $X\varphi(g) = \langle v, gXw \rangle$'dir. Demek ki $\Omega\varphi$, $V(\lambda)$ üzerinde $C = \sum_k X_k^2$ olmak üzere, $v$ ve $Cw$'nin katsayısıdır. $g \in G$ için $\operatorname{Ad}(g)X_k$ elemanları da ortonormal bir tabandır, dolayısıyla $gCg^{-1} = C$'dir. Schur lemması gereğince $C$ bir sayıdır. Onu, ağırlığı $\lambda$ olan bir $v_\lambda \ne 0$ vektörü üzerinde hesaplarız.

*Simit.* $H_1, \dots, H_r$, $i\mathfrak{t}$'nin ortonormal bir tabanı olsun. $iH_j$'ler $\mathfrak{t}$'nin ortonormal bir tabanıdır ve $\sum_j (iH_j)^2v_\lambda = -\sum_j \lambda(H_j)^2v_\lambda = -|\lambda|^2v_\lambda$'dır.

*Kökler.* $\mathfrak{t}$'nin ortogonal tümleyeni, $\alpha \in \Phi^+$ olan $\mathfrak{g} \cap (\mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha})$ düzlemlerinin ortogonal toplamıdır. $E = Y + iZ$ ve $F = -\sigma E = -Y + iZ$'yi @thm:mtor-su2-root teoremindeki gibi alın. İç çarpımın $B$ çift doğrusal genişlemesi için $B(E, E) = 0$'dır, çünkü $\operatorname{Ad}(T)$, $B$'yi korur ve $2\alpha \ne 0$'dır. Demek ki $Y \perp Z$ ve $|Y| = |Z|$'dir. Teoremin ispatı $|Y|^2 + |Z|^2 = 2/(\alpha, \alpha)$ verir. Bu nedenle $\sqrt{(\alpha, \alpha)}\,Y$ ve $\sqrt{(\alpha, \alpha)}\,Z$ düzlemin ortonormal bir tabanıdır. $Y = \frac12(E - F)$ ve $Z = \frac1{2i}(E + F)$ ile $Y^2 + Z^2 = -\frac12(EF + FE)$ elde ederiz. Şimdi $Ev_\lambda = 0$'dır, çünkü $\lambda + \alpha$ bir ağırlık değildir. Demek ki $EFv_\lambda = [E, F]v_\lambda = \lambda(\alpha^\vee)v_\lambda$'dır ve düzlemin katkısı şudur:
$$ (\alpha, \alpha)(Y^2 + Z^2)v_\lambda = -\tfrac12(\alpha, \alpha)\lambda(\alpha^\vee)v_\lambda = -(\lambda, \alpha)v_\lambda . $$
Bütün düzlemler üzerinden toplam $-2(\lambda, \rho)v_\lambda$'dır. Bu, $c_\lambda$'yı verir. $\lambda$ baskın olduğundan $(\lambda, \rho) \ge 0$'dır. Demek ki $c_\lambda \ge |\lambda|^2$'dir.
:::

@thm:pewe-peter-weyl gereğince katsayılar $L^2(G)$'nin yoğun bir alt uzayını gerer. Demek ki $c_\lambda$ sayıları $-\Omega$'nın bütün özdeğerleridir ve $V(\lambda)$, $c_\lambda$'nın katlılığına $d_{V(\lambda)}^2$ katkısını yapar.

::: example ex:wint-casimir ($SU(2)$ ve $SU(3)$)
$\langle X, Y \rangle = -2\operatorname{tr}(XY)$ alın. O zaman her kök için $(\alpha, \alpha) = 1$'dir. $SU(2)$ ve $\lambda = m\frac\alpha2$ için, @prop:sutw-casimir önermesindeki gibi, $c_\lambda = \frac14(m + 1)^2 - \frac14 = \frac14m(m + 2)$ elde ederiz. $SU(3)$ ve $\lambda = a\omega_1 + b\omega_2$ için
$$ c_\lambda = \tfrac13(a^2 + ab + b^2) + a + b . $$ {#eq:wint-casimir-su3}
Boyutu $3$, $8$, $6$, $10$ ve $27$ olan temsiller için $c_\lambda$ sayısı sırasıyla $\frac43$, $3$, $\frac{10}3$, $6$ ve $8$'dir. $0$ dışındaki en küçük özdeğer $\frac43$'tür; katlılığı, $V(1, 0)$ ve $V(0, 1)$'den gelen $9 + 9 = 18$'dir.
:::

## Bir fonksiyonlar uzayı olarak temsil

$\lambda \in X^*(T)$ için $\Gamma(\lambda)$, şunları sağlayan pürüzsüz $f \colon G \to \mathbb{C}$ fonksiyonlarının uzayı olsun:
$$ f(gt) = e^{-\lambda}(t)f(g) \;\; (t \in T) , \qquad Zf = 0 \;\; (Z \in \mathfrak{g}_{-\alpha}, \; \alpha \in \Phi^+) . $$ {#eq:wint-sections}
Burada $(X + iY)f = Xf + i(Yf)$'dir. Grup $(af)(g) = f(a^{-1}g)$ ile etki eder.

::: theorem thm:wint-borel-weil (Borel-Weil teoremi) {lean="none: the statement uses holomorphic sections of line bundles on the flag manifold, which Mathlib does not have"}
$\lambda$ baskın ise $\Gamma(\lambda) \cong V(\lambda)$'dır. $\lambda$ baskın değilse $\Gamma(\lambda) = 0$'dır.
:::

::: proof
$V = V(\mu)$ olsun. @thm:pewe-frobenius gereğince $V$'den birinci koşulu sağlayan fonksiyonlara her $G$-dönüşümü, $w \in V$ olmak üzere $u \mapsto f_u$, $f_u(g) = \langle w, g^{-1}u \rangle$ biçimindedir. $T$ üzerindeki koşul $tw = e^\lambda(t)w$ der. $X \in \mathfrak{g}$ için $Xf_u(g) = \langle w, -Xg^{-1}u \rangle = \langle Xw, g^{-1}u \rangle$ elde ederiz. İç çarpım birinci yerde eşlenik doğrusal olduğundan $Zf_u(g) = \langle (\sigma Z)w, g^{-1}u \rangle$'dur. $g^{-1}u$'lar $V$'yi gerer ve $\sigma\mathfrak{g}_{-\alpha} = \mathfrak{g}_\alpha$'dır. Bu nedenle bütün $f_u$'lar ancak ve ancak $w$'nin ağırlığı $\lambda$ ise ve her $\alpha \in \Phi^+$ için $\mathfrak{g}_\alpha w = 0$ ise $\Gamma(\lambda)$'dadır.

$w \ne 0$ böyle bir vektör olsun. @prop:wint-laplacian önermesinin ispatında $v_\lambda$ yerine $w$'yi alabiliriz, dolayısıyla $C$, $w$ üzerinde $-(|\lambda + \rho|^2 - |\rho|^2)$ ile etki eder. Ama $C$, $-(|\mu + \rho|^2 - |\rho|^2)$ sayısıdır. Demek ki $|\lambda + \rho| = |\mu + \rho|$'dur. $E$, $w$ vektörünü sıfırlar; dolayısıyla $w$'nin, $SU(2)$'nin $\alpha$'ya ait temsilindeki ağırlığı $\lambda(\alpha^\vee) \ge 0$'dır. Demek ki $\lambda$ baskındır. $\kappa = \mu - \lambda$ olsun. O zaman $\kappa \ge 0$ ve $|\mu + \rho|^2 = |\lambda + \rho|^2 + 2(\lambda + \rho, \kappa) + |\kappa|^2$'dir. Son iki terim $\ge 0$'dır, dolayısıyla $\kappa = 0$'dır. Bu nedenle $\Gamma(\lambda)$, $\lambda$ baskın ise $V(\lambda)$'yı bir kez içerir ve başka hiçbir $V(\mu)$'yü içermez.

$\Gamma(\lambda)$'nın başka elemanı olmadığını göstermek kalır. $f \in \Gamma(\lambda)$ olsun. $V = V(\mu)$ için $f_V = d_V\int_G \overline{\chi_V(a)}\,(af) \, da$ fonksiyonu da $\Gamma(\lambda)$'dadır, çünkü iki koşul da doğrusaldır ve etkiyle değişmelidir. Bu fonksiyon, $f$'nin $\mathcal{M}(\overline V)$'deki parçasıdır; $\mathcal{M}(\overline V)$, $G$'nin etkisi altında $V$'nin kopyalarının bir toplamıdır (@thm:pewe-plancherel). Demek ki $\mu \ne \lambda$ için $f_V = 0$'dır ve $f$, $V(\lambda)$'nın kopyasındadır ya da $0$'dır.
:::

::: example ex:wint-borel-weil (Polinomlar)
$G = SU(2)$ ve $\lambda = m\frac\alpha2$ olsun, dolayısıyla $e^\lambda(d(t)) = e^{imt}$'dir. $g$'nin birinci sütununu ikinci sütun olan $z \in S^3$ belirler, dolayısıyla $G$ üzerindeki bir fonksiyon $S^3$ üzerindeki bir $h(z)$ fonksiyonudur. Birinci koşul $h(e^{-it}z) = e^{-imt}h(z)$'dir. $\mathfrak{g}_{-\alpha}$ uzayını $F$ gerer. $z_1, z_2$'nin, $\bar z_1, \bar z_2$'yi içermeyen bir $h$ polinomu, $SL(2, \mathbb{C})$ üzerinde de, $g$ matrisinin holomorf bir fonksiyonudur. Demek ki $Ff(g)$, $h$'nin $g\exp(sF)$ boyunca $s = 0$'daki türevidir. Bu matrisin ikinci sütunu $g$'ninkiyle aynıdır, dolayısıyla $Ff = 0$'dır. Derecesi $m$ olan homojen polinomlar iki koşulu da sağlar ve boyutları $m + 1$'dir. Teoreme göre bunlar $\Gamma(\lambda)$'nın tamamıdır. $h(a^{-1}z)$ etkisi @eq:sutw-action içindekidir. Demek ki $\Gamma(\lambda)$, Bölüm 6'nın $V_m$ uzayıdır. $m < 0$ için böyle polinom yoktur ve $\Gamma(\lambda) = 0$'dır.
:::

Birinci koşul, Kısım 7.8'deki gibi, $f$'nin $G/T$ üzerindeki bir doğru demetinin kesiti olduğunu söyler. $G/T$ manifolduna bayrak manifoldu denir, çünkü $U(n)$ için noktaları, $\dim L_k = k$ olan alt uzayların $L_1 \subset \dots \subset L_n = \mathbb{C}^n$ zincirleridir. Teoremin alışılmış biçiminin ne söylediğini ispatsız veririz (Knapp [@knapp2023], Bröcker ve tom Dieck [@broeckertomdieck1985]). $G/T$ manifoldunun ve doğru demetinin karmaşık yapıları vardır ve ikinci koşul, kesitin holomorf olduğunu söyler. Demek ki $V(\lambda)$, holomorf kesitlerin uzayıdır.

::: check chk:wint-laplacian
1. $SO(3)$ ve $3 \times 3$ matrislerin, $(\alpha, \alpha) = 1$ olan $-\frac12\operatorname{tr}(XY)$ iç çarpımı için $c_\lambda$'yı bulun. Her özdeğerin $L^2(SO(3))$ üzerindeki katlılığını da bulun.
2. $\Gamma(0)$ nedir?
3. $\mathfrak{g}$ üzerindeki iç çarpım $s > 0$ ile çarpılırsa @prop:wint-laplacian önermesinde ne değişir?
:::
