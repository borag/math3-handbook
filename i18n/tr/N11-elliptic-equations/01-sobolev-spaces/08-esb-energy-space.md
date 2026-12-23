---
title: "Yeniden enerji uzayı"
source: content/N11-elliptic-equations/01-sobolev-spaces/08-esb-energy-space.md
source_hash: "e299fd75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir uzayın iki adı

N9, Dirichlet problemini @def:psv-energy tanımının $V(U)$ enerji uzayında çözdü ve daha iyi bir betimleme sözü verdi. İşte o betimleme.

::: proposition prop:esb-energy-space (Enerji uzayı)
Her $U$ açık kümesi için $V(U) = H_0^1(U)$'dur ve N9'un gradyanı zayıf gradyandır.
:::

::: proof
$u \in V(U)$ olsun ve $v_j$ test fonksiyonlarıyla $L^2(U)$'da $v_j \to u$ ve $\partial_i v_j \to g_i$ olsun. @thm:esb-complete teoreminin ispatındaki ikinci adım gereğince $g_i$, $\partial_i u$ zayıf türevidir. Demek ki $H^1(U)$'da $v_j \to u$ ve $u \in H_0^1(U)$'dur. Tersine, $H^1(U)$'daki yakınsama, fonksiyonların ve birinci türevlerinin $L^2(U)$'daki yakınsamasıdır.
:::

Bundan böyle $H_0^1(U)$ yazarız. N9'un $V(U)$ üzerine bütün sonuçları onun için geçerlidir. Özellikle, sınırlı $U$ için $\int_U |\nabla u|^2 \, dx$ integrali, $H^1(U)$'nun normuna denk olan bir normun karesidir (@prop:psv-poincare).

## Kesmek ve karşılaştırmak

::: proposition prop:esb-zero-rules (Sıfır sınır değerleri için kurallar)
$1 \le p < \infty$ olsun.

1. $W^{1,p}(U)$'da $u_j \to u$ ise $W^{1,p}(U)$'da $(u_j)_+ \to u_+$'dır.
2. $u \in W_0^{1,p}(U)$ ise $u_+$, $u_-$ ve $|u|$, $W_0^{1,p}(U)$'dadır; $k \ge 0$ için $(u - k)_+$ ve $\min(u, k)$ da öyledir.
3. $v \in W^{1,p}(U)$ ve $u \in W_0^{1,p}(U)$ olmak üzere hemen her yerde $0 \le v \le u$ ise $v \in W_0^{1,p}(U)$'dur.
:::

::: proof
*Madde 1.* Her alt dizinin bir alt dizisi için böyle bir yakınsama bulmak yeter. Demek ki hemen her yerde $u_j \to u$ olduğunu varsayabiliriz. $|s_+ - t_+| \le |s - t|$ olduğundan fonksiyonlar $L^p(U)$'da yakınsar. Gradyanlar için @lem:esb-truncation şunu verir:
$$ \nabla (u_j)_+ - \nabla u_+ = \mathbf{1}_{\{u_j > 0\}} (\nabla u_j - \nabla u) + \big( \mathbf{1}_{\{u_j > 0\}} - \mathbf{1}_{\{u > 0\}} \big) \nabla u . $$
Birinci terim $L^p(U)$'da $0$'a yakınsar. İkincisi en çok $|\nabla u|$'dur. $u \ne 0$ olan yerde $0$'a yakınsar ve $\{ u = 0 \}$ üzerinde hemen her yerde $0$'dır, çünkü orada $\nabla u = 0$'dır. Baskın yakınsaklık ispatı tamamlar.

*Madde 2.* $\varphi_j$, $\varphi_j \to u$ olan test fonksiyonları olsun. O zaman 1. madde gereğince $(\varphi_j)_+ \to u_+$'dır ve $(\varphi_j)_+$ kompakt bir kümenin dışında $0$ olduğundan @prop:esb-local-approximation gereğince $(\varphi_j)_+ \in W_0^{1,p}(U)$'dur. Demek ki $u_+ \in W_0^{1,p}(U)$'dur ve aynısı $u_- = (-u)_+$ ve $|u| = u_+ + u_-$ için de geçerlidir. $(\varphi_j - k)_+$ fonksiyonları da $\varphi_j$'nin desteğinin dışında $0$'dır ve $(u - k)_+$'ya yakınsarlar. Gradyanlar, $0$'ın yerine $k$ ile, 1. maddedeki gibi yakınsar. Son olarak $\min(u, k) = u - (u - k)_+$'dır.

*Madde 3.* $\varphi_j \to u$ test fonksiyonlarıyla $w_j = \min(v, (\varphi_j)_+) = v - (v - (\varphi_j)_+)_+$ olsun. Her $w_j$, $W^{1,p}(U)$'dadır ve kompakt bir kümenin dışında $0$'dır, dolayısıyla $w_j \in W_0^{1,p}(U)$'dur. 1\. madde gereğince $w_j \to v - (v - u)_+ = v$'dir.
:::

Bu kurallar, iki fonksiyonu herhangi bir açık kümenin sınırında karşılaştırmamızı sağlar. $u, v \in W^{1,p}(U)$ için, $(u - v)_+ \in W_0^{1,p}(U)$ ise *$\partial U$ üzerinde* $u \le v$ deriz. @thm:esb-trace-kernel ve @exr:esb-max gereğince bir Lipschitz bölgesi için bu, $\partial U$ üzerinde hemen her yerde $Tu \le Tv$ demektir. Bölüm 5 tanımı, iz operatörü olmayan bölgelerde kullanır.

## Sınırda sıfır olan sürekli fonksiyonlar

@prop:psv-classical, $C^2$ sınıfından fonksiyonlar için, sınırdaki $0$ değerinin onları enerji uzayına koyduğunu gösterdi. Kesme lemması bunu bütün fonksiyonlar için ve bütün sınırlı açık kümelerde verir.

::: proposition prop:esb-zero-boundary (Her sınır noktasında sıfır değeri)
$U$ sınırlı ve açık olsun ve $1 \le p < \infty$ olsun. $u \in W^{1,p}(U)$, $\bar U$ üzerinde sürekliyse ve $\partial U$ üzerinde $u = 0$ ise $u \in W_0^{1,p}(U)$'dur.
:::

::: proof
$\varepsilon > 0$ olsun. $K = \{ x \in \bar U : u(x) \ge \varepsilon \}$ kümesi kompakttır ve $\partial U$ ile kesişmez. $(u - \varepsilon)_+$ fonksiyonu $K$'nin dışında $0$'dır, dolayısıyla @prop:esb-local-approximation gereğince $W_0^{1,p}(U)$'dadır. $\varepsilon \to 0$ olsun. O zaman düzgün olarak $(u - \varepsilon)_+ \to u_+$'dır ve gradyanı $\mathbf{1}_{\{u > \varepsilon\}} \nabla u$, baskın yakınsaklık gereğince $L^p(U)$'da $\mathbf{1}_{\{u > 0\}} \nabla u = \nabla u_+$'ya yakınsar. Demek ki $u_+ \in W_0^{1,p}(U)$'dur. $-u$ için aynı ispat $u_-$'yi verir ve $u = u_+ - u_-$'dir.
:::

::: example ex:esb-distance (Sınıra uzaklık)
$U$ herhangi bir sınırlı açık küme ve $d(x)$, $x$'in $\partial U$'ya uzaklığı olsun. O zaman $|d(x) - d(y)| \le |x - y|$'dir, dolayısıyla hemen her yerde $|\nabla d| \le 1$'dir ve $\partial U$ üzerinde $d = 0$'dır. @prop:esb-zero-boundary gereğince, sınır ne kadar yabani olursa olsun, bütün $p < \infty$ için $d \in W_0^{1,p}(U)$'dur. Demek ki $H_0^1(U)$'nun her zaman, $U$'nun tamamında pozitif olan fonksiyonları vardır.
:::

::: pitfall pit:esb-point (Karşıtı yanlıştır)
$n \ge 2$ olan $\mathbb{R}^n$'de $U = B_1 \setminus \{0\}$ olsun. $0$ noktası $\partial U$'ya aittir. $\varphi(0) = 1$ olan bir $\varphi \in C_c^\infty(B_1)$ alalım. O zaman, $\varphi$ bir sınır noktasında $1$ olduğu hâlde, $\varphi \in H_0^1(U)$'dur (@exr:esb-point-capacity). $H_0^1$ uzayı, tek başına duran bir noktayı görmez. Bir Lipschitz bölgesinde bu olamaz: @thm:esb-trace-kernel gereğince $H_0^1(U)$'da olan ve $\bar U$ üzerinde sürekli olan bir fonksiyon her sınır noktasında $0$'dır.
:::

::: check chk:esb-energy-space
1. $1 - |x|$, $H_0^1(B_1)$'de midir? $\sqrt{1 - |x|}$ öyle midir?
2. $u \in H_0^1(U)$ ve $u \ge 0$ olsun. $H^1(U)$'da $\varphi_j \to u$ olan, $C_c^\infty(U)$'da $\varphi_j \ge 0$'lar bulunduğunu gösterin.
3. $1$ boyutta $U = (-1, 1) \setminus \{0\}$ olsun. $1 - |x|$ fonksiyonu $H_0^1(U)$'da mıdır?
:::
