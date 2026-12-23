---
title: "Eşlenik noktalar ve en kısa eğriler"
source: content/G8-riemannian-geometry/07-second-variation/03-svar-jacobi.md
source_hash: "8d6b1cab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $\gamma \colon [0, b] \to M$, $p = \gamma(0)$'dan çıkan birim hızlı bir jeodeziktir. Eşlenik nokta olmadığı sürece Jacobi alanları bir minimum problemini çözer.

## İndeks lemması

::: lemma lem:svar-index-lemma (İndeks lemması)
$0 < t \le b$ olan hiçbir $\gamma(t)$ noktasının $\gamma$ boyunca $p$'ye eşlenik olmadığını varsayalım. $V$, $\gamma$ boyunca $V \perp \gamma'$ olan parçalı pürüzsüz bir alan olsun ve $J$, $J(0) = V(0)$ ve $J(b) = V(b)$ olan Jacobi alanı olsun. O zaman
$$ I(J, J) \le I(V, V) , $$ {#eq:svar-index-lemma}
eşitlik yalnızca $V = J$ için sağlanır. Özel olarak $\mathcal{V}$'deki her $V \ne 0$ için $I(V, V) > 0$'dır.
:::

::: proof
*Plan: $V$'yi, sabitlerin değişimi yöntemiyle, $0$'da başlayan Jacobi alanlarıyla karşılaştırın. İntegrand, bir kare ile bir türevin toplamı olur.*

$J$ alanı @exr:jac-boundary-values gereğince vardır ve biriciktir. @eq:jac-tangential gereğince $\langle J, \gamma' \rangle$, $t$'ye göre doğrusaldır ve iki uçta da $0$'dır, dolayısıyla $J \perp \gamma'$'dür.

*$V(0) = 0$ durumu.* $\gamma'$'ye ortogonal uzayın paralel ve ortonormal bir $E_1, \dots, E_{n-1}$ çatısında, bir $v$ vektör fonksiyonuyla $V = \sum_a v_a E_a$'dır. $r$, $R_\gamma$'nın matrisi, $A$ ise @eq:jac-matrix içindeki matris olsun; dolayısıyla $A'' + rA = 0$, $A(0) = 0$ ve $A'(0) = 1$'dir. Eşlenik nokta yoktur, dolayısıyla $0 < t \le b$ için $A(t)$ tersinirdir ve $w = A^{-1}v$ ile $v = Aw$ yazarız. $w$ fonksiyonu $(0, b]$ üzerinde parçalı pürüzsüzdür. $0$'da da pürüzsüzdür: orada $A$ ve $v$ pürüzsüzdür ve sıfır olur, dolayısıyla pürüzsüz $B$ ve $v_1$ ile $A(t) = tB(t)$ ve $v(t) = tv_1(t)$'dir ve $B(0) = A'(0) = 1$'dir. Demek ki $0$ yakınında $w = B^{-1} v_1$'dir.

$v' = A'w + Aw'$'dür. @eq:jac-lagrange gereğince $\langle Aw, A'w' \rangle = \langle A'^{\mathsf{T}} A w, w' \rangle = \langle A^{\mathsf{T}} A' w, w' \rangle = \langle A'w, Aw' \rangle$'dür. Dolayısıyla $\langle Aw, A'w \rangle' = |A'w|^2 + 2 \langle A'w, Aw' \rangle - \langle rAw, Aw \rangle$'dir ve
$$ |v'|^2 - \langle rv, v \rangle = |Aw'|^2 + \langle Aw, A'w \rangle' . $$ {#eq:svar-square}
$\langle Aw, A'w \rangle$ fonksiyonu süreklidir ve $t = 0$'da $0$'dır. Dolayısıyla
$$ I(V, V) = \int_0^b |Aw'|^2 \, dt + \langle v(b), A'(b) w(b) \rangle . $$ {#eq:svar-index-square}
$J$ alanı için $w$'nin yerinde sabit $w(b)$ fonksiyonu vardır, çünkü $Aw(b)$, $0$'daki ve $b$'deki değerleri doğru olan bir Jacobi alanı verir. Demek ki $I(V, V) - I(J, J) = \int_0^b |Aw'|^2 \, dt \ge 0$'dır. Bu $0$ ise $w' = 0$'dır, dolayısıyla $w = w(b)$ ve $V = J$'dir. $V(b) = 0$ için $J = 0$'dır ve son iddia elde edilir.

*Genel durum.* $W = V - J$ alanı $\mathcal{V}$'dedir. @eq:svar-parts gereğince $I(J, W) = 0$'dır, dolayısıyla $I(V, V) = I(J, J) + I(W, W)$'dir. Birinci durum gereğince $I(W, W) \ge 0$'dır ve eşitlik yalnızca $W = 0$ için sağlanır.
:::

Karışık terimler bir türevdir, çünkü $A'^{\mathsf{T}} A$ simetriktir. Bölüm 9 lemmayı $V(0) = 0$ için kullanır.

## İlk eşlenik noktadan önce

::: proposition prop:svar-near (Yakındaki eğriler arasında en kısa)
$0 < t \le b$ olan hiçbir $\gamma(t)$'nin $\gamma$ boyunca $p$'ye eşlenik olmadığını varsayalım. O zaman öyle bir $\varepsilon > 0$ vardır ki $\gamma(0)$'dan $\gamma(b)$'ye giden ve bütün $t$'ler için $d(c(t), \gamma(t)) < \varepsilon$ olan her parçalı pürüzsüz $c \colon [0, b] \to M$ eğrisi için $L(c) \ge b$'dir.
:::

::: proof
*Plan: yakındaki eğrileri teğet uzaya yükseltin ve Gauss lemmasını orada kullanın.* $\xi = \gamma'(0)$ olsun ve $\exp_p$'nin tanım kümesindeki $u$'lar için $\Phi(t, u) = (t, \exp_p u)$ olsun. @thm:jac-conjugate-critical gereğince $\exp_p$'nin türevi, $0 \le t \le b$ olan her $t\xi$'de tersinirdir. Dolayısıyla $\Phi$, kompakt $C = \{(t, t\xi) : 0 \le t \le b\}$ kümesinin her noktasında bir yerel difeomorfizmadır ve $C$ üzerinde birebirdir.

O zaman $\Phi$, $C$'yi içeren bir açık küme üzerinde birebirdir. Değilse, $\Phi(x_k) = \Phi(y_k)$ olan ve $C$'ye uzaklıkları $0$'a giden $x_k \ne y_k$ noktaları vardır. Bir alt dizi için $x_k \to x \in C$ ve $y_k \to y \in C$'dir. Dolayısıyla $\Phi(x) = \Phi(y)$ ve $x = y$'dir. Ama $\Phi$, $x$'in yakınında birebirdir; bu bir çelişkidir. Demek ki $\Phi$, bir $U \supset C$ açık kümesini bir $W$ açık kümesi üzerine difeomorf olarak götürür. $W$ kümesi, $(t, \gamma(t))$ noktalarının kompakt kümesini içerir. Dolayısıyla bir $\varepsilon > 0$ için, $0 \le t \le b$ ve $d(q, \gamma(t)) < \varepsilon$ olan bütün $(t, q)$'ları içerir.

İddiadaki gibi bir $c$ eğrisi için $(t, u(t)) = \Phi^{-1}(t, c(t))$ olsun. O zaman $u$, $T_pM$'de $c = \exp_p \circ \, u$, $u(0) = 0$ ve $u(b) = b\xi$ olan parçalı pürüzsüz bir eğridir. $u \ne 0$ olan yerde Gauss lemması, @thm:rgeo-locally-shortest teoreminin ispatındaki gibi, $|c'| \ge \big| |u|' \big|$ verir. $u$'nun son sıfırından sonra $|u|$ fonksiyonu $0$'dan $b$'ye gider, dolayısıyla $L(c) \ge b$'dir.
:::

“Yakındaki” sözcüğü gereklidir. $S^1 \times \mathbb{R}$ silindiri üzerinde hiçbir jeodeziğin eşlenik noktası yoktur. Ama silindirin çevresinin yarısından fazlasını dolaşan bir çember yayı, öbür taraftaki yoldan uzundur.

## İlk eşlenik noktadan sonra

::: theorem thm:svar-jacobi (Jacobi)
$0 < t_0 < b$ ile $\gamma(t_0)$, $\gamma$ boyunca $\gamma(0)$'a eşlenik olsun. O zaman her $\varepsilon > 0$ için, $\gamma(0)$'dan $\gamma(b)$'ye giden, $\gamma$'dan kısa olan ve bütün $t$'ler için $d(c(t), \gamma(t)) < \varepsilon$ koşulunu sağlayan bir $c$ eğrisi vardır. Özel olarak $d(\gamma(0), \gamma(b)) < b$'dir.
:::

::: proof
*Plan: $t_0$'a kadar bir Jacobi alanını izleyen ve sonra $0$ olan bir alan için $I = 0$'dır ve alanın bir köşesi vardır. Köşeyi keserek kazanırız.*

$J \ne 0$, $J(0) = 0$ ve $J(t_0) = 0$ olan bir Jacobi alanı olsun. $\gamma'$'ye ortogonaldir ve $J \ne 0$ olduğundan $J'(t_0) \ne 0$'dır. $[0, t_0]$ üzerinde $V = J$ ve $[t_0, b]$ üzerinde $V = 0$ olsun. O zaman $V \in \mathcal{V}$'dir ve biricik sıçraması $\Delta V'(t_0) = -J'(t_0)$'dır. @eq:svar-parts gereğince $W \in \mathcal{V}$ için $I(V, W) = \langle J'(t_0), W(t_0) \rangle$'dır ve dolayısıyla $I(V, V) = 0$'dır. $W(t_0) = -J'(t_0)$ olan bir $W \in \mathcal{V}$ seçin. O zaman $I(V + \eta W, V + \eta W) = -2\eta \, |J'(t_0)|^2 + \eta^2 I(W, W)$'dir ve bu, küçük $\eta > 0$ için negatiftir. @cor:svar-minimum gereğince küçük $s \ne 0$ için $\exp(s(V + \eta W))$ eğrileri $\gamma$'dan kısadır. $s \to 0$ iken $t$'ye göre düzgün olarak $\gamma$'ya giderler.
:::

Küre üzerinde bu akıl yürütme gözle görülür (@fig:svar-corner). Başka bir yarım büyük çember boyunca $-p$'ye gidin ve sonra $\gamma$ boyunca devam edin. Bu kırık eğri $\gamma$ ile aynı uzunluktadır ve $-p$'deki köşesini kesebiliriz.

::: figure fig:svar-corner {fig=g8-svar-corner width=1.0}
(a) $S^2$ üzerinde uzunluğu $4$ olan $\gamma$ jeodeziği $-p$ eşlenik noktasından geçer. Kesikli eğri $-p$'ye, $\gamma$ ile $0.5$ açısını yapan başka bir yarım çember boyunca gider. $\gamma$'nın geri kalanıyla birlikte onun uzunluğu da $4$'tür. Kestirme onu daha kısa yapar. (b) $\gamma$ boyunca ve ona dik yöndeki koordinatlarda köşe, üç parçanın uzunluklarıyla.
:::

Eşlenik noktanın kendisinde, yani $b = t_0$ için, hiçbir şey belirlenmez. $S^2$ üzerinde yarım bir büyük çember bir en kısa eğridir. Ama bir yüzey ve ilk eşlenik nokta $c(\alpha)$'ya $\rho(\alpha)$ uzaklığının $\rho'(\alpha) \ne 0$ olduğu bir $\alpha$ yönü alın. @eq:jac-envelope gereğince komşu bir jeodezik, ardından eşlenik noktalar kümesinin bir parçası $c(\alpha)$'ya götürür ve uzunluğu aynı $\rho(\alpha)$'dır. Eşlenik noktalar kümesi orada bir jeodezik değildir: öyle olsaydı ona değen bütün jeodezikler aynı olurdu. Demek ki bu eğri kısaltılabilir ve $\gamma_\alpha$, $c(\alpha)$'ya kadar yakındaki eğriler arasında en kısa değildir.

::: check chk:svar-jacobi
1. $\mathbb{R}^n$ için indeks lemmasında $A(t) = t$'dir. $[0, 1]$ üzerinde $V(t) = t^2 E$ için $w$ nedir, $I(V, V)$ ve $I(J, J)$ nedir?
2. $\mathbb{C}P^2$'de birim hızlı bir jeodeziğin uzunluğu $1.6$'dır. Bu bir en kısa eğri midir?
3. Tam bir manifoldda $K \le 0$'dır. İçindeki bir jeodezik, uçları arasında en kısa olmayabilir mi? Yakındaki eğriler arasında en kısa olmayabilir mi?
:::
