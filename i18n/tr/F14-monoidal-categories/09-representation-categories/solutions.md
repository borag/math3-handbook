---
title: Çözümler
source: content/F14-monoidal-categories/09-representation-categories/solutions.md
source_hash: "b1ecddf7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rphf-opening
1. Her iki bileşke de $v \otimes w$'yi $gw \otimes gv$'ye gönderir.
2. $D_4$ içinde altı tane vardır: $1$, $r^2$ ve dört yansıma. $Q_8$ içinde iki tane vardır: $1$ ve $-1$.
3. Simetriler ortogonal matrislerdir. $D_4$ için olduğu gibi, ortonormal bir tabanda $e_1 \otimes e_1 + e_2 \otimes e_2$ değişmezdir.
:::

::: answer chk:rphf-modules
1. Üzerinde her $g \in G$'nin 1 olarak etki ettiği $K$ doğrusu, yani aşikâr temsil.
2. $K_-$'yi $k$ gersin. $\Delta(x) = 1 \otimes x + x \otimes g$ gereğince $x (e_0 \otimes k) = -e_1 \otimes k$ ve $x (k \otimes e_0) = k \otimes e_1$ elde ederiz. Her iki durumda da $x$ öbür taban vektörünü 0'a gönderir.
3. $x$ ilkel ise $x (v \otimes w) = xv \otimes w + v \otimes xw$ olur. Grup benzeri ise $x (v \otimes w) = xv \otimes xw$ olur.
:::

::: answer chk:rphf-comodules
1. $\rho(e_1) = e_1 \otimes 1$ ve $\rho(e_2) = e_1 \otimes x + e_2 \otimes 1$ ile $K^2$ uzayı. Köşedeki eleman için @eq:rphf-coefficients, $\Delta(x) = 1 \otimes x + x \otimes 1$ ve $\varepsilon(x) = 0$ olduğunu söyler. Öbür elemanlar açıktır.
2. $\Delta(x^2) = x^2 \otimes 1 + 2 x \otimes x + 1 \otimes x^2$'dir. Karakteristik 2'den farklı ise bu alt kocebir $1$, $x$ ve $x^2$'nin gerdiği uzaydır. Karakteristik 2'de $1$ ve $x^2$'nin gerdiği uzaydır.
3. İspat $C$'nin bir tabanını alır ve katsayıları karşılaştırır. Bir halka üzerindeki bir modülün tabanı olmayabilir.
:::

::: answer chk:rphf-fusion
1. $s \otimes V$ çarpımı indirgenemezdir, çünkü onun bir alt temsili $V$'nin bir alt temsilini verir. Boyutu 2'dir ve $V$ bu boyuttaki tek indirgenemez temsildir.
2. Bunlar, $1, s, V$ sırasıyla karakter tablosunun sütunlarıdır: özdeğeri $2$ olan $(1, 1, 2)$, özdeğeri $0$ olan $(1, -1, 0)$ ve özdeğeri $-1$ olan $(1, 1, -1)$.
3. $s$ işaret temsili için $\mathbb{Z}[s] / (s^2 - 1)$'dir.
:::

::: answer chk:rphf-indicators
1. Yine bir karakter olan $\chi^2$'nin ortalamasıdır. Demek ki $\chi^2 = 1$ ise $\nu = 1$, değilse $\nu = 0$'dır.
2. Birim eleman ve üç transpozisyon. İki 3-devrin kareleri 3-devirdir. Demek ki $\nu = \frac{1}{6} (4 \cdot 2 + 2 \cdot (-1)) = 1$ olur.
3. $\sigma \circ \varphi_{V, V}^{-1} = \varphi_{V, V}^{-1} \circ F(\sigma)$ eşitliğinde. Bu eşitlik işareti bir kategoriden öbürüne taşır.
:::

::: answer chk:rphf-integrals
1. Çünkü $th = ht = \varepsilon(h) t$'dir.
2. $\sum a_i \otimes \Delta(b_i) = \sum a_i \otimes b_i \otimes 1$ eşitliği, ortadaki çarpana $\varepsilon$'u uygularsak, $\sum a_i \otimes b_i \in H \otimes 1$ verir. Demek ki kodeğişmezler $H \otimes 1$'dir ve $\Phi((a \otimes 1) \otimes h) = \sum a h_1 \otimes h_2$ olur. Bu bir kayma dönüşümüdür ve $H$'nin bir antipodu olduğundan tersinirdir.
3. Burada $\sum t_1 \otimes S(t_2) = \sum_g \delta_g \otimes \delta_g$'dir. Demek ki $\bar{\pi}(m) = \sum_g \delta_g \pi(\delta_g m)$ olur. $\pi$'nin dereceyi koruyan parçasını tutar ve geri kalanını atar.
:::

::: answer chk:rphf-r-matrices
1. $r = (\varepsilon \otimes 1)(R)$ ile sol yan $R$, sağ yan $(1 \otimes r) R$ olur. $R$ tersinir olduğundan $r = 1$'dir.
2. O zaman $A \otimes A$ değişmelidir, dolayısıyla $\Delta(a) R = \Delta^{\mathrm{op}}(a) R$ ve $\Delta = \Delta^{\mathrm{op}}$ olur.
3. $R = 1 \otimes 1$ için. Öbürü $-1$ verir.
:::

## Alıştırmalar

::: solution exr:rphf-fourth-power
$V^3 = 1 + s + 3V$'den $V^4 = V + sV + 3V^2 = 2V + 3 (1 + s + V) = 3 + 3s + 5V$ elde ederiz. Boyut $3 + 3 + 10 = 16 = 2^4$'tür.
:::

::: solution exr:rphf-function-integrals
Her $a$ için $\lambda(\delta_a) = 1$ olduğundan sol yan $\sum_b \delta_b \, \lambda(\delta_{b^{-1} a}) = \sum_b \delta_b = 1$, sağ yan $\lambda(\delta_a) 1 = 1$'dir. $\lambda(1) = |G|$'dir. Bu, ancak ve ancak $K$'nin karakteristiği $|G|$'yi bölüyorsa 0'dır. $K[G]$ duali için @thm:rphf-maschke gereğince bunlar, $K[G]$'nin yarı basit olmadığı cisimlerdir.
:::

::: solution exr:rphf-laurent
$C$ kocebiri, $n \in \mathbb{Z}$ için $x^n$'lerle $K[\mathbb{Z}]$'dir. @ex:rphf-comodules gereğince bir komodül $\mathbb{Z}$-dereceli bir uzaydır. Boyutu 2 olan bir komodül, taban vektörlerinin $a \leq b$ olan iki derecesiyle verilir. Dereceleri $a, b$ olan $V$ için $V \otimes V$ komodülünün dereceleri $2a, a + b, a + b, 2b$'dir ve $S(x) = x^{-1}$ olduğundan $V^*$'ın dereceleri $-a, -b$'dir.
:::

::: solution exr:rphf-cyclic-ring
İndirgenemez karakterler, $\zeta = e^{2 \pi \mathrm{i} / 3}$ ile $j = 0, 1, 2$ için $\chi_j(k) = \zeta^{jk}$'dir ve $\chi_i \chi_j = \chi_{i + j}$ olur. Demek ki $y = \chi_1$ ile $R(\mathbb{Z}/3) = \mathbb{Z}[y] / (y^3 - 1)$'dir. $y$ için matris şudur:
$$ N = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix} . $$
Karakter tablosunun sütunları $k = 0, 1, 2$ için $(1, \zeta^k, \zeta^{2k})$'dir ve $N$ böyle bir sütunu $\zeta^k$ ile çarpar.
:::

::: solution exr:rphf-sweedler-dual
1. $(gf)(v) = f(gv)$'dir, dolayısıyla $g e^0 = e^0$ ve $g e^1 = -e^1$ olur. Sonra $(x e^1)(e_0) = e^1(gx e_0) = e^1(-e_1) = -1$ olur ve $x e^0$ ile $x e^1$'in bütün öbür değerleri 0'dır. Demek ki $x e^1 = -e^0$ ve $x e^0 = 0$'dır.
2. $P$ içinde $g$'nin, $x$'in 0'a göndermediği her özvektörünün özdeğeri 1'dir. $P^*$ içinde $e^1$ vektörü 0'a gönderilmez ve özdeğeri $-1$'dir. Demek ki modüller izomorf değildir. $P \otimes K_-$ içinde $g (e_0 \otimes k) = -e_0 \otimes k$, $g(e_1 \otimes k) = e_1 \otimes k$ ve $x (e_0 \otimes k) = -e_1 \otimes k$'dir. Demek ki $e^1 \mapsto e_0 \otimes k$, $e^0 \mapsto e_1 \otimes k$ bir izomorfizmadır.
3. $S^2(x) = S(gx) = S(x) S(g) = gxg = gxg^{-1}$'dir, dolayısıyla, @prop:rphf-dual önermesinden sonra gördüğümüz gibi, $v \mapsto \widehat{gv}$ bir izomorfizmadır. Alışılmış dönüşüm izomorfizma değildir, çünkü $S^2(x) = -x$'tir ve $h \hat{v}$, $S^2(h) v$'nin görüntüsüdür. $h = x$ ve $v = e_0$ için iki yanın işareti farklıdır.
:::

::: solution exr:rphf-fusion-d4
$E$ dört doğrunun toplamı olsun. O zaman $V^2 = E$ ve $E V = 4V$ olur. Tümevarımla, $m \geq 1$ için $V^{2m} = 4^{m - 1} E$ ve $V^{2m - 1} = 4^{m - 1} V$ elde edilir. Demek ki üssü çift sayı olan bir kuvvette her doğrunun katlılığı $4^{m - 1}$'dir ve $V$ geçmez; üssü tek sayı olan bir kuvvette ise yalnızca $V$ geçer.
:::

::: solution exr:rphf-subcomodule
1. Birinci yasa gereğince $\Delta(\varphi_f(v)) = \sum f(v_0) v_1 \otimes v_2 = \sum \varphi_f(v_0) \otimes v_1 = (\varphi_f \otimes 1)(\rho(v))$ olur. İkinci yasa gereğince $\varepsilon(\varphi_f(v)) = f\bigl( \sum v_0 \varepsilon(v_1) \bigr) = f(v)$ olur.
2. $e^1, \dots, e^n$ dual tabanı için $v \mapsto (\varphi_{e^1}(v), \dots, \varphi_{e^n}(v))$ bir komodül dönüşümüdür. $v$, 0'a gidiyorsa bütün $i$ için $e^i(v) = \varepsilon(\varphi_{e^i}(v)) = 0$ olur, dolayısıyla $v = 0$'dır. İkinci iddia için $f \neq 0$ alın. O zaman $\varphi_f \neq 0$'dır ve bir cisim üzerindeki bir dönüşüm için alışılmış argümanla çekirdeği bir alt komodüldür. Demek ki çekirdek 0'dır.
:::

::: solution exr:rphf-tensor-coefficients
$c_{ij}$ katsayısı, @exr:rphf-subcomodule içinde $f = e^i$ için $\varphi_f(e_j)$'dir. Demek ki $C(V)$, $f \in V^*$ ve $v \in V$ olmak üzere bütün $\varphi_f(v)$'lerin gerdiği uzaydır ve taban gerekmez. $V$ ve $W$'nin tabanlarından oluşan bir $V \oplus W$ tabanının katsayıları $V$'ninkiler, $W$'ninkiler ve sıfırlardır. @eq:rphf-comodule-tensor gereğince $\rho(e_j \otimes e'_l) = \sum_{i, k} e_i \otimes e'_k \otimes c_{ij} c'_{kl}$ olur. Demek ki $V \otimes W$'nin katsayıları $c_{ij} c'_{kl}$ çarpımlarıdır ve bunlar, $ab$ çarpımlarının bütün doğrusal bileşimlerinin uzayını gerer.
:::

::: solution exr:rphf-modular
1. $\varepsilon(t) = p = 0$ ve $t^2 = \varepsilon(t) t = 0$'dır. $y = g - 1$ olsun. $K[z]$ içinde $(z - 1)^p = z^p - 1$'dir, dolayısıyla $(z - 1)^{p - 1} = (z^p - 1) / (z - 1) = 1 + z + \dots + z^{p - 1}$ olur. Şimdi $z = g$ koyun.
2. Cebir, $1, y, \dots, y^{p - 1}$ tabanıyla $K[y] / (y^p)$'dir. $a \neq 0$, $N$ alt modülünün içinde ve $y^i$, $a$'daki en düşük kuvvet olsun. O zaman $y^{p - 1 - i} a$, $y^{p - 1} = t$'nin sıfırdan farklı bir katıdır. $N$, $K t$'nin bir tümleyeni ise $N \neq 0$'dır, dolayısıyla $t \in N$ olur; bu bir çelişkidir.
:::

::: solution exr:rphf-z2-matrices
$p_i$'ler $p_0 + p_1 = 1$, $p_i^2 = p_i$ ve $p_0 p_1 = 0$ eşitliklerini sağlar. $V_i \otimes W_j$ üzerinde $R$ elemanı $r_{ij}$ ile etki eder. $a + b$, $\mathbb{Z}/2$ içinde olmak üzere koçarpım $\Delta(p_i) = \sum_{a + b = i} p_a \otimes p_b$'dir. @eq:rphf-r-hexagons içinde $p_a \otimes p_b \otimes p_c$'nin katsayıları şunlardır:
$$ r_{a + b, c} = r_{ac} \, r_{bc} , \qquad r_{a, b + c} = r_{ac} \, r_{ab} . $$
$R$ tersinir olduğundan hiçbir $r_{ij}$ 0 değildir. Demek ki $r_{0c} = r_{0c}^2$, $r_{0c} = 1$ verir ve aynı biçimde $r_{a0} = 1$ olur. Son olarak $r_{11}^2 = r_{01} = 1$'dir, dolayısıyla $r_{11} = 1$ ya da $r_{11} = -1$ olur. Her ikisi de eşitlikleri sağlar ve cebir değişmeli ve kodeğişmeli olduğundan @eq:rphf-r-intertwiner geçerlidir. İki eleman $1 \otimes 1$ ve @eq:rphf-super elemanıdır.
:::

::: solution exr:rphf-sweedler-r
1. $p_0, p_1$, @exr:rphf-z2-matrices içindeki gibi olmak üzere $R_0 = p_0 \otimes 1 + p_1 \otimes g$'dir. Şimdi $xg = -gx$, $(1 \otimes x) R_0 = p_0 \otimes x - p_1 \otimes gx$ verir. $p_0 g = p_0$ ve $p_1 g = -p_1$ olduğundan bu, $R_0 (g \otimes x)$'tir. Öbür eşitlik ayna görüntüsüdür, çünkü $R_0 = 1 \otimes p_0 + g \otimes p_1$'dir. $R_0$, $g \otimes 1$ ve $1 \otimes g$ ile değişmeli olduğundan, onları $(g \otimes x) R_0 = R_0 (1 \otimes x)$ ve $(x \otimes g) R_0 = R_0 (x \otimes 1)$ biçimlerinde de kullanırız.
2. $a = g$ için: $R_0$ ve $u$, $g \otimes g$ ile değişmelidir. $a = x$ için
$$ R_0 \, \Delta(x) = R_0 (1 \otimes x) + R_0 (x \otimes g) = (g \otimes x + x \otimes 1) R_0 = \Delta^{\mathrm{op}}(x) R_0 . $$
Ayrıca her terim $x^2$'yi ya da $x g x = -g x^2$'yi içerdiğinden $u \, \Delta(x) = 0 = \Delta(x) u$ olur. Demek ki $R_b \Delta(x) = R_0 \Delta(x) = R_0 \Delta(x) (1 \otimes 1 + bu) = \Delta^{\mathrm{op}}(x) R_b$ olur. $\Delta$ ve $\Delta^{\mathrm{op}}$ homomorfizma olduğundan, @eq:rphf-r-intertwiner eşitliğini sağlayan $a$ elemanları bir alt cebir oluşturur ve $g$ ile $x$, $H$'yi üretir.
3. $R_0$ için eşitlikler, @prop:rphf-super gereğince, $K[\mathbb{Z}/2]$'nin tensör kuvvetlerinde geçerlidir. $w = x \otimes g \otimes gx$ olsun. O zaman $(\Delta \otimes 1)(u) = u_{23} + w$ ve, $\Delta(gx) = g \otimes gx + gx \otimes 1$ olduğundan, $(1 \otimes \Delta)(u) = w + u_{12}$ olur. Madde 1 gereğince $(1 \otimes gx) R_0 = R_0 (g \otimes gx)$'tir, dolayısıyla $u_{13} (R_0)_{23} = (R_0)_{23} w$ olur. Aynı biçimde $u_{13} (R_0)_{12} = (R_0)_{12} w$ olur. Buradan şu elde edilir:
$$ \begin{aligned} (R_b)_{13} (R_b)_{23} &= (R_0)_{13} (R_0)_{23} (1 + bw) (1 + b u_{23}) , \\ (R_b)_{13} (R_b)_{12} &= (R_0)_{13} (R_0)_{12} (1 + bw) (1 + b u_{12}) . \end{aligned} $$
Burada $(gx)^2 = 0$ olduğundan $w u_{23} = 0$ ve $x^2 = 0$ olduğundan $w u_{12} = 0$'dır. Demek ki her iki çarpım da @eq:rphf-r-hexagons eşitliklerinin istediğidir. Son iddia için: $R_0$ takas altında değişmez ve $R_0^2 = 1$'dir. Madde 1 gereğince
$$ (gx \otimes x) R_0 = (gx \otimes 1) R_0 (g \otimes x) = R_0 (gx \otimes g) (g \otimes x) = R_0 (gxg \otimes gx) = -R_0 u . $$
Demek ki $u^2 = 0$ olduğundan $(R_b)_{21} R_b = R_0 (1 + b \, gx \otimes x) R_0 (1 + bu) = R_0^2 (1 - bu) (1 + bu) = 1$ olur. Bu eşitliğe takası uygularsak $R_b (R_b)_{21} = 1$ elde ederiz, dolayısıyla $R_b$ tersinirdir.
:::

::: solution exr:rphf-taft
1. $t = \sum_{j = 0}^{n - 1} g^j x^{n - 1}$ olsun. O zaman $gt = t = \varepsilon(g) t$ olur. $gx = qxg$ bağıntısı $x g^j = q^{-j} g^j x$ verir, dolayısıyla $xt = \sum_j q^{-j} g^j x^n = 0 = \varepsilon(x) t$ olur. $ht = \varepsilon(h) t$ olan $h$ elemanları bir alt cebir oluşturur ve $g$ ile $x$, $H$'yi üretir. Demek ki $t$ bir sol integraldir. 0 değildir, çünkü $g^j x^{n - 1}$'ler farklı taban elemanlarının katlarıdır. $n \geq 2$ olduğundan $\varepsilon(t) = 0$'dır ve @thm:rphf-maschke uygulanır.
2. $M$ basit bir modül olsun. $x$'in $M$ üzerindeki çekirdeği bir alt modüldür, çünkü $xv = 0$, $x g v = q^{-1} g x v = 0$ verir. $x^n = 0$ olduğundan çekirdek 0 değildir. Demek ki $M$'dir. $H$ yarı basit olsaydı $H$, basit modüllerin bir toplamı olurdu ve $x$ onun üzerinde 0 ile etki ederdi. Ama $x \cdot 1 = x \neq 0$'dır.
:::

::: solution exr:rphf-faithful
$a_1 = \chi(1), a_2, \dots, a_m$, $\chi$'nin değerleri ve $\psi$ bir indirgenemez karakter olsun. $\psi$'nin $V^{\otimes n}$ içindeki katlılığı, $s_k = \sum_{\chi(g) = a_k} \overline{\psi(g)}$ ile $\frac{1}{|G|} \sum_k a_k^n s_k$'dir. Bunun $n = 0, \dots, m - 1$ için 0 olduğunu varsayın. Bunlar $s_1, \dots, s_m$ için $m$ doğrusal denklemdir ve bunların $(a_k^n)$ matrisi, birbirinden farklı $a_k$'lerle bir Vandermonde matrisidir, dolayısıyla tersinirdir. Buna göre $s_1 = 0$ olur. $\chi(g)$ sayısı, $\chi(1)$ tane birim kökün, yani $g$'nin özdeğerlerinin toplamıdır. $\chi(1)$'e eşitse bunların hepsi 1'dir. $g$, köşegenleştirilebilir bir matrisle etki ettiğinden birim dönüşüm olarak etki eder ve $g = 1$'dir. Demek ki $s_1 = \overline{\psi(1)} \neq 0$ olur; bu bir çelişkidir.
:::

::: hint exr:rphf-sub-hopf
Bütün $f \in A$ için $f(g) = f(h)$ ise $g \sim h$ yazın. Önce $A$'nın, bir sınıf üzerinde 1, başka yerde 0 olan fonksiyonu içerdiğini gösterin.
:::

::: solution exr:rphf-sub-hopf
*Cebir.* Her $f \in A$, $\sim$'nin sınıfları üzerinde sabittir. $C$ ve $D$ farklı sınıflar olsun. $f(C) \neq f(D)$ olan bir $f \in A$ vardır ve o zaman $(f - f(D)) / (f(C) - f(D))$, $A$'nın, değeri $C$ üzerinde 1, $D$ üzerinde 0 olan bir elemanıdır. Sabit bir $C$ için bu fonksiyonları bütün $D \neq C$ üzerinden çarpın. Çarpım $C$ üzerinde 1, başka yerde 0'dır. Demek ki $A$, sınıflar üzerinde sabit olan bütün fonksiyonların uzayıdır.

*Grup.* $f \in A$ için, $f_1, f_2 \in A$ ile $\Delta(f) = \sum f_1 \otimes f_2$ yazın. O zaman $f(gk) = \sum f_1(g) f_2(k)$ olur. Demek ki $g \sim g'$ ve $k \sim k'$, $gk \sim g'k'$ verir. $N$, $1$'in sınıfı olsun. Çarpım altında kapalıdır ve $G$ sonlu olduğundan bir alt gruptur. $n \in N$ için $gng^{-1} \sim g 1 g^{-1} = 1$'dir, dolayısıyla $N$ normaldir. Son olarak $g \sim h$, ancak ve ancak $g^{-1} h \sim 1$ ise geçerlidir, dolayısıyla sınıflar $N$'nin yan kümeleridir. Buna göre $A$, $G/N$ üzerindeki fonksiyonların uzayıdır ve $\dim A = |G| / |N|$ olur.
:::

::: solution exr:rphf-lean
Metindeki üç dönüşümün bileşkesi şu sırayla alınır: $\Delta$, sonra iki etki, sonra $f \otimes g$.

```lean
import Mathlib.RingTheory.Bialgebra.Basic
import Mathlib.RingTheory.Coalgebra.GroupLike
import Mathlib.RingTheory.TensorProduct.Maps
import Mathlib.Algebra.Algebra.Bilinear
open scoped TensorProduct

variable (K A V W : Type*) [Field K] [Ring A] [Bialgebra K A]
  [AddCommGroup V] [Module K V] [Module A V] [IsScalarTower K A V]
  [AddCommGroup W] [Module K W] [Module A W] [IsScalarTower K A W]

noncomputable def tensorAction : A →ₐ[K] Module.End K (V ⊗[K] W) :=
  (Module.endTensorEndAlgHom.comp
    (Algebra.TensorProduct.map (Algebra.lsmul K K V) (Algebra.lsmul K K W))).comp
    (Bialgebra.comulAlgHom K A)

example (g : A) (hg : IsGroupLikeElem K g) (v : V) (w : W) :
    tensorAction K A V W g (v ⊗ₜ w) = (g • v) ⊗ₜ (g • w) := by
  simp only [tensorAction, AlgHom.comp_apply, Bialgebra.comulAlgHom_apply,
    hg.comul_eq_tmul_self]
  rfl
```
:::
