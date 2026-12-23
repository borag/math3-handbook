---
title: "Sınırda"
source: content/N11-elliptic-equations/04-l2-regularity/05-edq-boundary.md
source_hash: "c25cd066"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düz bir sınır

Sınır $\{ y_n = 0 \}$ düzlemiyse düzlem boyunca bir kaydırma sınır değerini korur. Demek ki $1, \dots, n - 1$ yönlerindeki fark bölümlerine hâlâ izin vardır. O zaman yalnız bir ikinci türev eksik kalır ve onu denklemin kendisi verir.

$R > 0$ için $B_R^+ = \{ y \in \mathbb{R}^n : |y| < R, \ y_n > 0 \}$ olsun. Her $\zeta \in C_c^\infty(B_R)$ için $\zeta w \in H_0^1(B_R^+)$ ise $w \in H^1(B_R^+)$ fonksiyonunun *düz yüz üzerinde sıfır* olduğunu söyleriz.

::: lemma lem:edq-half-ball (Düz bir sınırda düzenlilik)
$k \ge 0$ bir tam sayı ve $0 < r < R$ olsun. $\tilde A$, $B_R^+$ üzerinde @eq:ewk-elliptic koşulunu sağlasın; $k = 0$ için Lipschitz, $k \ge 1$ için $B_R^+$'nın kapanışı üzerinde $C^{k+1}$ sınıfından olsun. $g \in H^k(B_R^+)$ olsun ve $w \in H^1(B_R^+)$, düz yüz üzerinde sıfır olsun ve $B_R^+$'da $-\operatorname{div}(\tilde A \nabla w) = g$'nin bir zayıf çözümü olsun. O zaman $w \in H^{k+2}(B_r^+)$'dır ve
$$ \lVert w \rVert_{H^{k+2}(B_r^+)} \le C \big( \lVert g \rVert_{H^k(B_R^+)} + \lVert w \rVert_{H^1(B_R^+)} \big) , $$
burada $C$, $w$'ye ve $g$'ye bağlı değildir.
:::

::: proof
*$k = 0$ durumu, sınır boyunca.* $l < n$ olsun ve $\zeta \in C_c^\infty(B_R)$, $B_r$ üzerinde $\zeta = 1$ ile verilsin. Küçük $|h|$ için $v = -D_l^{-h}(\zeta^2 D_l^h w)$ fonksiyonu, $\eta \in C_c^\infty(B_R)$ olmak üzere, $\eta w$ fonksiyonlarının ve bunların düzlem boyunca kaydırılmışlarının bir toplamıdır. Demek ki $v \in H_0^1(B_R^+)$'dır. @thm:edq-interior teoreminin ispatı, $W$'nin yerine $B_R^+$ konarak, sözcüğü sözcüğüne işler: @eq:edq-easy içindeki, düzleme paralel doğru parçaları yarım yuvarın içinde kalır. Demek ki, lemmadaki sınırla, $\partial_l \nabla w \in L^2(B_r^+)$'dır.

*Son türev.* $\partial_{nn} w$ dışındaki bütün ikinci türevler bir $l < n$ indisi içerir. @thm:edq-interior gereğince @eq:edq-pointwise, $B_R^+$'da hemen her yerde sağlanır ve onu $\partial_{nn} w$ için çözeriz:
$$ \partial_{nn} w = -\frac{1}{\tilde a_{nn}} \Big( g + \sum_{(i,j) \ne (n,n)} \tilde a_{ij} \, \partial_{ij} w + \sum_{i,j} (\partial_i \tilde a_{ij}) \, \partial_j w \Big) . $$ {#eq:edq-last}
$\xi = e_n$ ile eliptiklik $\tilde a_{nn} \ge a_0$ verir. Demek ki aynı sınırla $\partial_{nn} w \in L^2(B_r^+)$'dır.

*Tümevarım.* $k \ge 1$ olsun ve lemma, $k - 1$ ve bütün yarıçaplar için doğru olsun. $r < s < R$ olsun. O zaman $w \in H^{k+1}(B_s^+)$'dır. $l < n$ için $w_l = \partial_l w$ fonksiyonu düz yüz üzerinde sıfırdır. Gerçekten de $\zeta \in C_c^\infty(B_s)$ için $\zeta D_l^h w$ fonksiyonları $H_0^1(B_s^+)$'dadır, orada sınırlıdır ve $L^2$'de $\zeta w_l$'ye yakınsar. Bir alt dizi $H_0^1(B_s^+)$'da zayıf yakınsar ve limiti $\zeta w_l$'dir. @eq:edq-differentiated içindeki gibi, $w_l$, $g_l \in H^{k-1}(B_s^+)$ ile $-\operatorname{div}(\tilde A \nabla w_l) = g_l$'nin bir zayıf çözümüdür. Demek ki $w_l \in H^{k+1}(B_r^+)$'dır.

Buradan, yönlerin en az biri $n$ değilse, $w$'nin $k + 2$ mertebeli bütün türevleri $L^2(B_r^+)$'dadır. @eq:edq-last eşitliğine $\partial_n^k$ uygulayın. Sağ taraf yalnızca $\partial_n^k g$'yi, böyle türevleri ve mertebesi en çok $k + 1$ olan türevleri içerir. Demek ki $\partial_n^{k+2} w \in L^2(B_r^+)$'dır. Bütün adımlar sınırlarıyla birlikte gelir.
:::

## Eğri bir sınır

$n \ge 2$ olsun; $n = 1$ için denklemin kendisi $u''$'yü verir. @def:esb-lipschitz-domain içindeki $\psi$ fonksiyonları $C^m$ sınıfından seçilebiliyorsa $\partial U$'nun, $m \ge 1$ ile, *$C^m$ sınıfından* olduğunu söyleriz. Böyle bir harita için
$$ \Phi(y) = \big( y', \, y_n + \psi(y') \big) , \qquad \Phi^{-1}(x) = \big( x', \, x_n - \psi(x') \big) $$ {#eq:edq-flatten}
dönüşümü tersiyle birlikte $C^m$ sınıfındandır ve $\{ y_n > 0 \}$ yarı uzayını grafiğin üstündeki kümeye götürür (@fig:edq-flatten). $\Phi$'nin *sınırı düzleştirdiğini* söyleriz. $D\Phi$'nin determinantı $1$'dir.

::: figure fig:edq-flatten {fig=n11-edq-flatten width=0.95}
Sınırı düzleştirmek. (a) Bölge $\psi$'nin grafiğinin üstünde kalır. Eğriler düz ızgaranın görüntüleridir. (b) Düz yüzü eksen üzerinde olan, $y$ koordinatlarındaki yarım yuvar. Eksen boyunca fark bölümlerine izin vardır.
:::

Denkleme ne olur? $u$, sınır noktasının yakınında $-\operatorname{div}(A \nabla u) = g$'nin bir zayıf çözümü olsun ve $w = u \circ \Phi$ olsun. @prop:esb-change gereğince $\nabla w = D\Phi^T (\nabla u \circ \Phi)$'dir. Aynısı bir $v$ test fonksiyonu ve $\tilde v = v \circ \Phi$ için de geçerlidir. Demek ki
$$ \int A \nabla u \cdot \nabla v \, dx = \int \tilde A \nabla w \cdot \nabla \tilde v \, dy , \qquad \tilde A = D\Phi^{-1} \, (A \circ \Phi) \, D\Phi^{-T} . $$ {#eq:edq-transformed}
Böylece $w$, sağ tarafı $g \circ \Phi$ olan aynı türden bir denklemi çözer. Yeni matris eliptiktir: $D\Phi$ sınırlı olduğundan, $c > 0$ ile $\tilde A \xi \cdot \xi \ge a_0 |D\Phi^{-T} \xi|^2 \ge c |\xi|^2$'dir. Sınırlıdır, çünkü $D\Phi^{-1}$ de sınırlıdır. Laplace operatörü için bile $\tilde A$ sabit değildir. Bu, baştan beri değişken katsayılarla çalışmanın bir nedenidir.

::: theorem thm:edq-boundary (Sınıra kadar düzenlilik)
$U \subset \mathbb{R}^n$ sınırlı ve sınırı $C^2$ sınıfından olsun. $L$ sınırlı katsayılı ve düzgün eliptik olsun, $A$, $U$ üzerinde Lipschitz olsun ve $f \in L^2(U)$ olsun. $u \in H_0^1(U)$, $Lu = f$'nin bir zayıf çözümüyse $u \in H^2(U)$'dur ve
$$ \lVert u \rVert_{H^2(U)} \le C \big( \lVert f \rVert + \lVert u \rVert \big) , $$ {#eq:edq-global}
burada $C$ yalnızca $U$'ya ve $L$'nin katsayılarına bağlıdır. $Lu = 0$'ın $H_0^1(U)$'daki biricik zayıf çözümü $u = 0$ ise $\lVert u \rVert_{H^2(U)} \le C \lVert f \rVert$'dir.
:::

::: proof
$g = f - b \cdot \nabla u - cu \in L^2(U)$ koyun. $x_0 \in \partial U$ olsun ve $x_0$'da, $\Phi$ dönüşümüyle birlikte bir harita alın. Bir ötelemeden sonra $\Phi(0) = x_0$'dır. $\Phi$, $B_R^+$'nın kapanışını haritanın yuvarının içine gönderecek biçimde bir $R > 0$ seçin. $D\Phi$'nin elemanları $C^1$ sınıfındandır, dolayısıyla $\tilde A$, $B_R^+$ üzerinde Lipschitz'dir.

$w = u \circ \Phi$ fonksiyonu düz yüz üzerinde sıfırdır: $u_j \in C_c^\infty(U)$, $H^1(U)$'da $u$'ya yakınsasın. O zaman $\zeta \, (u_j \circ \Phi)$'nin desteği $B_R^+$ içinde kompakttır, dolayısıyla @prop:esb-local-approximation gereğince $H_0^1(B_R^+)$'dadır ve $\zeta w$'ye yakınsar. Şimdi $k = 0$ ile @lem:edq-half-ball, $w \in H^2(B_{R/2}^+)$ verir. $\Phi^{-1}$, $C^2$ sınıfından olduğundan zincir kuralı $u = w \circ \Phi^{-1} \in H^2(\Phi(B_{R/2}^+))$ verir.

$\Phi(B_{R/2})$ kümeleri açıktır ve kompakt $\partial U$ kümesini örter. Bunların sonlu sayıda olanı, bir $V \Subset U$ kümesiyle birlikte $\bar U$'yu örter. $V$ üzerinde @thm:edq-interior teoremini kullanın. Demek ki bütün ikinci türevler $L^2(U)$'dadır ve $\lVert u \rVert_{H^2(U)} \le C (\lVert g \rVert + \lVert u \rVert_{H^1(U)})$'dur. @lem:ewk-energy gereğince $\frac{a_0}{2} \lVert \nabla u \rVert^2 \le \int_U f u \, dx + C \lVert u \rVert^2$'dir ve @eq:edq-global çıkar. Çözüm biricikse $\lVert u \rVert$ için @thm:ewk-fredholm teoreminin 4. maddesini kullanın.
:::

Bu, **sınır düzenliliği**dir (boundary regularity). Daha pürüzsüz veriler için lemma daha fazlasını verir.

::: corollary cor:edq-smooth (Sınıra kadar pürüzsüz)
$k \ge 0$ olsun. $\partial U$, $C^{k+2}$ sınıfından, $a_{ij}$, $b_i$, $c$, $\bar U$ üzerinde $C^{k+1}$ sınıfından ve $f \in H^k(U)$ olsun. $u \in H_0^1(U)$, $Lu = f$'nin bir zayıf çözümüyse $u \in H^{k+2}(U)$ ve $\lVert u \rVert_{H^{k+2}(U)} \le C ( \lVert f \rVert_{H^k(U)} + \lVert u \rVert )$'dir. $\partial U$, katsayılar ve $f$ sınıra kadar $C^\infty$ sınıfındansa $u$ da öyledir.
:::

::: proof
$k$ üzerinde tümevarım. $k = 0$ durumu @thm:edq-boundary teoremidir. $k \ge 1$ olsun ve iddia $k - 1$ için doğru olsun. O zaman $u \in H^{k+1}(U)$'dur, dolayısıyla $g = f - b \cdot \nabla u - cu \in H^k(U)$'dur. $\Phi$ dönüşümü $C^{k+2}$ sınıfındandır, dolayısıyla $\tilde A$, $C^{k+1}$ sınıfındandır ve $g \circ \Phi \in H^k$'dir. Sınırda @lem:edq-half-ball lemmasını, içeride @thm:edq-interior-smooth teoremini kullanın. O teoremin ispatı her adımda @eq:edq-interior kestirimini kullanır, dolayısıyla bir sınır da verir. Son cümle @thm:esm-embedding teoreminden çıkar.
:::

::: check chk:edq-boundary
1. Yarım yuvarda $n$ yönündeki fark bölümünü neden kullanamayız?
2. Düzlemde $\psi(y_1) = \frac12 y_1^2$ ile $A = I$ için $\tilde A$'yı hesaplayın. $y = 0$'da birim matris midir?
3. Teorem $\partial U$'nun $C^2$ sınıfından olmasını ister. Bu nerede kullanılır ve gradyanı Lipschitz olan bir $\psi$ yeterli olur muydu?
4. $U$ bir disk ve $f \in L^2(U)$ olsun. Hangi $\gamma$ için $u \in C^{0,\gamma}(\bar U)$ olduğu kesindir?
:::
