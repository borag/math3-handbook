---
title: "Değişken katsayılar"
source: content/N11-elliptic-equations/07-lp-estimates/05-ecz-variable.md
source_hash: "1a45358c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Güçlü çözümler

$U \subseteq \mathbb{R}^n$ açık olsun ve
$$ Lu = -\sum_{i,j} a_{ij} \, \partial_{ij} u + b \cdot \nabla u + cu $$ {#eq:ecz-operator}
diverjans dışı biçimde bir operatör olsun. Bu kısımda $A = (a_{ij})$ matrisi simetriktir, @eq:ewk-elliptic koşulunu sağlar ve düzgün süreklidir. $\omega$ onun [[modulus-of-continuity|süreklilik modülü]] olsun: $s \to 0$ için $\omega(s) \to 0$ olmak üzere $|A(x) - A(y)| \le \omega(|x - y|)$'dir; burada $|A|$, elemanların karelerinin toplamının köküdür. $b$ ve $c$ fonksiyonları yalnızca ölçülebilirdir ve $|b| + |c| \le \Lambda$'dır.

$Lu = f$'nin bir **güçlü çözüm**ü (strong solution), her açık $V \Subset U$ için $W^{2,p}(V)$'de olan ve $U$'da hemen her yerde $Lu = f$'yi sağlayan bir $u$ fonksiyonudur. $C^2$'de olan klasik çözümler ile Bölüm 3'ün, diverjans biçimini gerektiren zayıf çözümleri arasında durur.

Bu kısmın kestirimleri, $\lVert D^2 u \rVert_p$'nin $f$'nin ve $u$'nun normlarıyla sınırlı olduğunu söyler. Bölüm 6'daki gibi $A$'yı bir noktada dondururuz. Tek bir fark vardır. Schauder kestirimi için katsayıların Hölder sürekli olması gerekiyordu, çünkü hatalarının yarıçapın bir kuvvetinden küçük olması gerekiyordu. Burada hatanın yalnızca küçük olması gerekir. Demek ki süreklilik yeter.

::: lemma lem:ecz-small-support (Desteği küçük olan fonksiyonlar)
$1 < p < \infty$ olsun. Yalnızca $n$, $p$, $a_0$, $a_1$ ve $\omega$'ya bağlı, şu özelliği olan bir $r_0 > 0$ yarıçapı vardır. $Q$, kenarı en çok $2 r_0$ olan bir küp olsun. $v \in W^{2,p}(\mathbb{R}^n)$, $Q \subset U$ olmak üzere $Q$'nun dışında $0$ olsun. Ya da $v \in W^{2,p}(\mathbb{R}^n_+)$, $Q \cap \mathbb{R}^n_+ \subset U$ olmak üzere $Q$'nun dışında $0$ olsun ve $\{ x_n = 0 \}$ üzerindeki izi $0$ olsun. O zaman
$$ \lVert D^2 v \rVert_p \le 2 C_0 \, \lVert A : D^2 v \rVert_p , $$ {#eq:ecz-small-support}
burada $C_0$, @eq:ecz-constant ve @eq:ecz-half-space içindeki sabittir.
:::

::: proof
$x_0$, $Q$'nun $U$'daki bir noktası ve $A_0 = A(x_0)$ olsun. $Q \cap U$ üzerinde $|A - A_0| \le \omega(2 r_0 \sqrt n)$'dir. $A_0 : D^2 v = A : D^2 v + (A_0 - A) : D^2 v$'den ve @eq:ecz-constant ya da @eq:ecz-half-space eşitsizliğinden
$$ \lVert D^2 v \rVert_p \le C_0 \lVert A : D^2 v \rVert_p + C_0 \, \omega(2 r_0 \sqrt n) \, \lVert D^2 v \rVert_p . $$
$C_0 \, \omega(2 r_0 \sqrt n) \le \frac12$ olan bir $r_0$ seçin. Sağdaki norm sonludur, dolayısıyla yutulabilir.
:::

@lem:esm-interpolation lemmasına da açık bir sabitle ihtiyacımız vardır. Onu bir döşeme verir. Bir küpü ya da bir kutuyu küçük küplere kesin ve lemmayı her biri üzerinde kullanın.

::: lemma lem:ecz-tiling (Küpler üzerinde interpolasyon)
$1 \le p < \infty$ olsun. $E$, kenarı $2r$ olan bir küp ya da, merkezi $\{ x_n = 0 \}$ üzerindeyse, onun $x_n > 0$ olan yarısı olsun. $0 < \varepsilon \le r$ ve $u \in W^{2,p}(E)$ için
$$ \lVert \nabla u \rVert_{L^p(E)} \le \varepsilon \, \lVert D^2 u \rVert_{L^p(E)} + \frac C\varepsilon \, \lVert u \rVert_{L^p(E)} , $$ {#eq:ecz-tiling}
burada $C$ yalnızca $n$ ve $p$'ye bağlıdır.
:::

::: proof
$\frac\varepsilon2 \le \frac rm \le \varepsilon$ olan bir $m$ tam sayısı alın. O zaman $E$, kenarı $\delta = \frac rm$ olan ve ortak iç noktaları olmayan $E_k$ küplerinin birleşimidir. Birim küp için $\varepsilon = 1$ ile @lem:esm-interpolation ve bir ölçek değişikliği gereğince
$$ \lVert \nabla u \rVert_{L^p(E_k)} \le \delta \lVert D^2 u \rVert_{L^p(E_k)} + \frac C\delta \lVert u \rVert_{L^p(E_k)} . $$
$p$'inci kuvvetleri alın, $k$ üzerinden toplayın ve toplam için Minkowski eşitsizliğini kullanın.
:::

## İçeride

::: theorem thm:ecz-interior (İç kestirim)
$1 < p < \infty$ olsun, $V$ ve $U$ açık, $V$'nin $U$'nun tümleyenine uzaklığı $d > 0$ olsun ve $u \in L^p(U)$, $f \in L^p(U)$ ile $U$'da $Lu = f$'nin bir güçlü çözümü olsun. O zaman
$$ \lVert u \rVert_{W^{2,p}(V)} \le C \big( \lVert u \rVert_{L^p(U)} + \lVert f \rVert_{L^p(U)} \big) , $$ {#eq:ecz-interior}
burada $C$ yalnızca $n$, $p$, $a_0$, $a_1$, $\Lambda$, $\omega$ ve $d$'ye bağlıdır.
:::

::: proof
*Tek bir küp.* Bir $x_0$ noktası ve $s > 0$ için $Q_s$, merkezi $x_0$ ve kenarı $2s$ olan küp olsun. $\bar Q_r \subset U$ ile $r \le \min(r_0, 1)$ olsun ve $\frac12 \le s < t \le \frac34$ olsun. $Q_{sr}$ üzerinde $\zeta = 1$, $|\nabla \zeta| \le \frac{C}{(t - s) r}$ ve $|D^2 \zeta| \le \frac{C}{(t - s)^2 r^2}$ olan bir $\zeta \in C_c^\infty(Q_{tr})$ alın. O zaman
$$ A : D^2 (\zeta u) = \zeta \, A : D^2 u + 2 A \nabla \zeta \cdot \nabla u + u \, A : D^2 \zeta , \qquad A : D^2 u = b \cdot \nabla u + cu - f . $$ {#eq:ecz-cutoff}
$v = \zeta u$ için @lem:ecz-small-support ve $(t - s) r \le 1$ ile
$$ \lVert D^2 u \rVert_{L^p(Q_{sr})} \le C \lVert f \rVert_{L^p(Q_r)} + \frac{C_1}{(t - s) r} \lVert \nabla u \rVert_{L^p(Q_{tr})} + \frac{C}{(t - s)^2 r^2} \lVert u \rVert_{L^p(Q_r)} . $$
@lem:ecz-tiling lemmasını $Q_{tr}$ üzerinde $\varepsilon = \frac{(t - s) r}{2 C_1}$ ile kullanın; burada $C_1 \ge 1$ olduğunu varsayabiliriz. $h(s) = \lVert D^2 u \rVert_{L^p(Q_{sr})}$ fonksiyonu şunu sağlar:
$$ h(s) \le \tfrac12 h(t) + C (t - s)^{-2} \big( \lVert f \rVert_{L^p(Q_r)} + r^{-2} \lVert u \rVert_{L^p(Q_r)} \big) \qquad \text{şunlar için: } \tfrac12 \le s < t \le \tfrac34 . $$
@lem:esc-absorb gereğince $h(\frac12)$, parantezin bir katıyla sınırlıdır. $Q_{r/2}$ üzerinde @lem:ecz-tiling ile gradyan da sınırlıdır:
$$ \lVert u \rVert_{W^{2,p}(Q_{r/2})} \le C r^{-2} \big( \lVert u \rVert_{L^p(Q_r)} + \lVert f \rVert_{L^p(Q_r)} \big) . $$ {#eq:ecz-one-cube}

*Bütün küpler.* $r = \min \big( r_0, 1, \frac{d}{2\sqrt n} \big)$ olsun. $\mathbb{R}^n$'yi, kenarı $r$ olan kapalı küplerin bir ızgarasıyla örtün ve $x_0$, bunlardan $V$ ile kesişenlerin merkezlerini dolaşsın. O zaman $\bar Q_r(x_0) \subset U$'dur ve her nokta daha büyük küplerin en çok $3^n$ tanesindedir. @eq:ecz-one-cube eşitsizliğinin $p$'inci kuvvetini alın ve toplayın.
:::

## Sınıra kadar

@def:esb-lipschitz-domain içindeki $\psi$ fonksiyonları $C^2$ sınıfından seçilebiliyorsa bir sınır *$C^2$ sınıfındandır*.

::: theorem thm:ecz-global (Global kestirim)
$U$ sınırlı ve sınırı $C^2$ sınıfından olsun ve $1 < p < \infty$ olsun. $A$, $\bar U$ üzerinde sürekli olsun. Bütün $u \in W^{2,p}(U) \cap W_0^{1,p}(U)$ için
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \big( \lVert u \rVert_{L^p(U)} + \lVert Lu \rVert_{L^p(U)} \big) , $$ {#eq:ecz-global}
burada $C$ yalnızca $U$, $p$, $a_0$, $a_1$, $\Lambda$ ve $\omega$'ya bağlıdır.
:::

::: proof
$f = Lu$ olsun. @thm:esc-global için olduğu gibi yarım yuvara, düzleştiren dönüşüme ve bir örtüye ihtiyacımız vardır.

*Bir yarım küp.* $Q_r$'nin $x_0$ merkezi $\{ x_n = 0 \}$ üzerinde olsun, $Q_s^+ = \{ x \in Q_s : x_n > 0 \}$ olsun ve $u \in W^{2,p}(Q_r^+)$'nın düz yüz üzerindeki izi $0$ olsun. Son ispattaki $\zeta u$ fonksiyonunun $\{ x_n = 0 \}$ üzerindeki izi $0$'dır. Şimdi @lem:ecz-small-support, @lem:ecz-tiling ve @lem:esc-absorb, aynı ispatla, $Q_{r/2}^+$ ve $Q_r^+$ için @eq:ecz-one-cube eşitsizliğini verir.

*Düzleştirme.* $x_0 \in \partial U$ olsun ve $\Phi$, @eq:edq-flatten içindeki dönüşüm olsun. $C^2$ sınıfındandır ve $\Psi = \Phi^{-1}$ de öyledir. $w = u \circ \Phi$ olsun. $u$ ve türevleri için @prop:esb-change gereğince $w \in W^{2,p}$'dir ve @eq:esc-chain formülü hemen her yerde geçerlidir. Demek ki @eq:esc-flat-operator katsayılarıyla $\tilde L w = f \circ \Phi$'dir. $\tilde a_{kl}$'ler süreklidir, çünkü içlerinde $\Psi$'nin yalnızca birinci türevleri vardır. $\Psi$'nin ikinci türevleri $\tilde b$'dedir ve sınırlıdır. Bütün ihtiyacımız budur. $w$'nin düz yüz üzerindeki izi @thm:esb-trace-kernel gereğince $0$'dır.

*Örtü.* Kompaktlık gereğince sonlu sayıda $\Phi(Q_{r/2}^+)$ kümesi, $U$'nun $\partial U$'ya uzaklığı belirli bir $d > 0$'dan küçük olan parçasını örter. Bunların her biri üzerinde $u$, $W^{2,p}$'de @eq:ecz-global eşitsizliğinin sağ tarafıyla sınırlıdır. $U$'nun geri kalanı, @thm:ecz-interior teoremindeki gibi bir $V$ kümesidir.
:::

İki teorem de *a priori* kestirimdir. $u$'nun varlığı hakkında hiçbir şey söylemezler. Bölüm 6'daki gibi, homojen problemin sıfırdan farklı bir çözümü varsa $\lVert u \rVert_p$ terimi gereklidir. Yoksa terim atılabilir.

::: corollary cor:ecz-uniqueness ($u$'lu terim yok)
@thm:ecz-global teoreminde $W^{2,p}(U) \cap W_0^{1,p}(U)$'da $Lu = 0$ olan biricik fonksiyon $u = 0$ olsun. O zaman şunu sağlayan bir $C$ sabiti vardır:
$$ \lVert u \rVert_{W^{2,p}(U)} \le C \, \lVert Lu \rVert_{L^p(U)} \qquad \text{şunların hepsi için: } u \in W^{2,p}(U) \cap W_0^{1,p}(U) . $$ {#eq:ecz-uniqueness}
:::

::: proof
Böyle bir sabit yoksa bu uzayda $\lVert u_k \rVert_{W^{2,p}} = 1$ ve $\lVert L u_k \rVert_p \to 0$ olan $u_k$'ler vardır. $u_k$ için @thm:esm-rellich-kondrachov gereğince bir alt dizi $L^p(U)$'da yakınsar. $u_k - u_l$ farkları için @eq:ecz-global gereğince bu, $W^{2,p}(U)$'da bir Cauchy dizisidir. $u$ limiti bu uzaydadır, $Lu = 0$ ve $\lVert u \rVert_{W^{2,p}} = 1$'dir. Bu, varsayımla çelişir.
:::

Bu ispat $C$ için bir değer vermez. $c \ge 0$ için varsayım doğrudur. Genel katsayılar ve $p \ge n$ için ispat, güçlü çözümler için bir maksimum ilkesiyle, Bölüm 10'da gelir.

::: pitfall pit:ecz-discontinuous (Katsayılarda sıçramalar)
$A$'nın sürekliliği atılamaz. $A(x) = I + \beta \, \frac{x \otimes x}{|x|^2}$ olsun; burada $\beta > -1$'dir ve bu matrisin yalnızca $0$'da bir sıçraması vardır. $u = |x|^\alpha$ için $A : D^2 u = \alpha \, |x|^{\alpha - 2} \big( (1 + \beta)(\alpha - 1) + n - 1 \big)$'dir. Bu, $\alpha = 1 - \frac{n-1}{1+\beta}$ için $0$'dır. $\beta$ büyükse $\alpha$, $(0, 1)$'dedir ve $1$'e yakındır. Demek ki $u$ ve $1$ sabiti, $B_1$'de $A : D^2 u = 0$'ın sınır değerleri aynı olan iki çözümüdür ve $p < \frac{n}{2-\alpha}$ için ikisi de $W^{2,p}(B_1)$'dedir. Bu $p$'ler için teklik yitirilir ve @eq:ecz-uniqueness de öyle.
:::

::: check chk:ecz-variable
1. @thm:ecz-interior $A$, $b$ ve $c$ üzerinde hangi varsayımları gerektirir, @thm:esc-interior hangilerini gerektirir?
2. @pit:ecz-discontinuous içindeki $A : D^2 u$ formülünü doğrulayın.
3. @pit:ecz-discontinuous içinde $n = 3$ ve $\beta = 7$ olsun. Hangi $p$ için $u \in W^{2,p}(B_1)$'dir?
4. @thm:ecz-global teoreminin ispatı, $u$'nun izinin $0$ olduğunu nerede kullanır?
:::
