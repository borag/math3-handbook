---
title: "Sınıra kadar"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/05-edg-boundary.md
source_hash: "5068cb1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İnce olmayan bir tümleyen

Bir sınır noktasının yakınında bir çözüm sınır değerini almayabilir. @ex:pgn-spine örneğinin dikeni, Laplace operatörü için bir örnektir. @sec:edg-oscillation kısmının ispatı neye ihtiyacımız olduğunu gösterir. Orada yuvarın yarısında büyük değerler olmamalıydı. $\partial U$ üzerinde $u = 0$ ise ve $u$'yu $0$ ile genişletirsek $U$'nun tümleyeninde büyük değerler yoktur. Demek ki tümleyenin belirli bir büyüklüğünün olması yeter.

Şunu sağlayan $\theta > 0$ ve $r_0 \in (0, 1]$ varsa, $U$ sınırlı açık kümesinin *kalın bir tümleyeni olduğunu* söyleriz:
$$ |B_r(x) \setminus U| \ge \theta \, r^n \qquad \text{şunların hepsi için: } x \in \partial U \text{ ve } 0 < r \le r_0 . $$ {#eq:edg-density}
Bütün Lipschitz bölgelerinin ve bütün dışbükey bölgelerin bu özelliği vardır (@fig:edg-density).

::: figure fig:edg-density {fig=n11-edg-density width=0.9}
Gölgeli bir $U$ bölgesinin üç $x$ sınır noktası. (a) Bir köşede tümleyen, her küçük yuvarın sabit bir parçasını doldurur. (b) $U$'nun dışını gösteren bir sivri noktanın ucunda tümleyen neredeyse bütün yuvarı doldurur. (c) Sivri nokta $U$'nun içini gösterirse tümleyenin payı $0$'a gider ve @eq:edg-density sağlanmaz.
:::

::: lemma lem:edg-boundary-levels (Sınırın iki yanında düzey eşitsizlikleri)
$U$ sınırlı olsun, $f \in L^{q/2}(U)$ ve $F \in L^q(U; \mathbb{R}^n)$ olsun ve ikisi de $0$ ile genişletilsin. $u, g \in H^1(U)$ olsun, $g$, $\bar U$ üzerinde sürekli olsun, $u - g \in H_0^1(U)$ ve $U$'da $-\operatorname{div}(A \nabla u) \le f - \operatorname{div} F$ olsun. $B_r$ bir yuvar olsun ve $\bar U \cap B_r$ üzerinde $k_0 \ge g$ olsun. O zaman
$$ w = (u - k_0)_+ \ \text{\ şurada: } B_r \cap U , \qquad w = 0 \ \text{\ şurada: } B_r \setminus U , $$
fonksiyonu $H^1(B_r)$'dedir ve $B_r$'de @eq:edg-levels düzey eşitsizliklerini $N_r$ sayısıyla sağlar.
:::

::: proof
$\eta \in C_c^\infty(B_r)$ olsun. Önce $\eta (u - k_0)_+ \in H_0^1(U)$ olduğunu gösteriyoruz. $H^1(U)$'da $\varphi_j \to u - g$ olan $\varphi_j \in C_c^\infty(U)$'lar alın ve $w_j = (\varphi_j + g - k_0)_+$ olsun. $B_r$'de, $\varphi_j = 0$ olan her yerde $w_j = 0$'dır, çünkü orada $g \le k_0$'dır. Demek ki $\eta w_j$, $U$'nun kompakt bir alt kümesinin dışında sıfırdır ve @prop:esb-local-approximation önermesinin 2. maddesi gereğince $H_0^1(U)$'dadır. Dizi $H^1(U)$'da sınırlıdır ve $L^2(U)$'da $\eta (u - k_0)_+$'ya gider. $H_0^1(U)$ kapalı alt uzayındaki sınırlı bir dizinin, $H_0^1(U)$'da bir zayıf limiti olan bir alt dizisi vardır (@thm:wtop-reflexive-ball) ve bu limit $\eta (u - k_0)_+$'dır.

$H_0^1(U)$'daki bir fonksiyonun $0$ ile genişletmesi $H^1(\mathbb{R}^n)$'dedir. Demek ki her $\eta$ için $\eta w \in H^1(\mathbb{R}^n)$'dir ve $\nabla w$, $\{ u > k_0 \} \cap U$ üzerinde $\nabla u$, başka yerlerde $0$'dır. Bu $L^2(B_r)$'dedir, dolayısıyla $w \in H^1(B_r)$'dir. $k \ge 0$ için $k_0 + k$ ile aynı akıl yürütme, $v = \eta^2 (w - k)_+$'nın $H_0^1(U)$'da olduğunu gösterir. Demek ki @eq:edg-subsolution içinde $v$'ye izin vardır ve @lem:edg-caccioppoli lemmasının ispatı sözcüğü sözcüğüne geçer.
:::

::: theorem thm:edg-boundary (Kapanış üzerinde Hölder süreklilik)
$U$'nun kalın bir tümleyeni ve $0 < \sigma \le 1$ olsun. $g \in H^1(U)$, $\bar U$ üzerinde $|g(x) - g(y)| \le L |x - y|^\sigma$ ile sürekli olsun. $q > n$, $f \in L^{q/2}(U)$, $F \in L^q(U; \mathbb{R}^n)$ olsun ve $u \in H^1(U)$, $U$'da $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin $u - g \in H_0^1(U)$ olan zayıf çözümü olsun. O zaman $u$, $\bar U$ üzerinde süreklidir, $\partial U$ üzerinde $u = g$'dir ve
$$ |u(x) - u(y)| \le C S \, |x - y|^\gamma \quad \text{şunun üzerinde: } \bar U , \qquad S = \lVert u \rVert + \max_{\bar U} |g| + L + \lVert f \rVert_{L^{q/2}(U)} + \lVert F \rVert_{L^q(U)} . $$ {#eq:edg-boundary}
$\gamma \in (0, 1)$ ve $C$ sayıları yalnızca $n$, $q$, $a_0$, $a_1$, $\sigma$, $\theta$ ve $r_0$'a bağlıdır.
:::

::: proof
*$|u|$ için bir sınır.* $1$ yarıçaplı bir yuvar ve $k_0 = \max |g|$ için @lem:edg-boundary-levels ve @thm:edg-bounded, $\frac12$ yarıçaplı yuvarda $w \le C (\lVert u \rVert + N_1)$ verir. Aynısı $-u$ için de geçerlidir. Demek ki $U$'da $|u| \le CS$'dir.

*$\partial U$ üzerinde.* $x_0 \in \partial U$ olsun, bütün yuvarların merkezi $x_0$ olsun ve $r \le r_0$ olsun. $M(r) = \sup_{B_r \cap U} u$ ve $k_0 = \sup_{\bar U \cap B_r} g$ olsun, böylece $g(x_0) \le k_0 \le g(x_0) + L r^\sigma$'dır. Önce $h = M(r) - k_0 > 0$ olduğunu varsayın. @lem:edg-boundary-levels lemmasının $\frac wh$ fonksiyonu en çok $1$'dir, $B_{r/2} \setminus U$ üzerinde $0$'dır ve düzey eşitsizliklerini $\frac{N_r}{h}$ sayısıyla sağlar. @eq:edg-density gereğince @lem:edg-oscillation uygulanır. $N_r \le \eta h$ ise $M(\frac r4) - k_0 \le (1 - \eta) h$ olan bir $\eta$ verir. $N_r > \eta h$ ise $M(\frac r4) - k_0 \le h < \frac1\eta N_r$'dir. Bütün durumlarda, $h \le 0$ için de,
$$ M(\tfrac r4) \le k_0 + (1 - \eta) \big( M(r) - k_0 \big)_+ + \tfrac1\eta N_r . $$
$\omega(r) = (M(r) - g(x_0))_+$ olsun. $g(x_0)$'ı çıkarır ve $k_0$ için olan iki sınırı da kullanırız:
$$ \omega(\tfrac r4) \le (1 - \eta) \, \omega(r) + L r^\sigma + \tfrac1\eta N_r , \qquad N_r \le S r^\delta . $$
$\min(\sigma, \delta)$ ile @lem:edg-decay, $\omega(r) \le C S r^\gamma$ verir. Aynısı $-u$ ve $-g$ için de geçerlidir ve şunu elde ederiz:
$$ |u(x) - g(x_0)| \le C S \, |x - x_0|^\gamma \qquad \text{hemen her nokta için: } x \in U \text{ ve } |x - x_0| < r_0 . $$ {#eq:edg-boundary-decay}

*İkisi birlikte.* Burada ve @thm:edg-holder teoreminde, $\gamma \le \delta$ ile, aynı $\gamma$'yı alabiliriz. $x, y \in U$, $t = |x - y|$ olsun, $d$, $x$'in $\partial U$'ya uzaklığı olsun ve $y$'nin uzaklığı en çok $d$ olsun. $|u|$ için olan sınır gereğince $t \le \frac{r_0}{8}$ olduğunu varsayabiliriz.

$t \ge \frac d2$ ise $x$ ve $y$'ye en yakın $x_0$ ve $y_0$ sınır noktalarını seçin. Aralarındaki uzaklık en çok $5t$'dir. @eq:edg-boundary-decay gereğince
$$ |u(x) - u(y)| \le |u(x) - g(x_0)| + |g(x_0) - g(y_0)| + |g(y_0) - u(y)| \le C S \, t^\gamma . $$
$t < \frac d2$ ise $B_d(x) \subset U$'da @eq:edg-holder kestirimini kullanın. $d < \frac{r_0}{2}$ için $m = g(x_0)$ alın. @eq:edg-boundary-decay gereğince $m_2(u - m, B_d(x)) \le C S d^\gamma$ ve $N_d \le S d^\delta$'dır. Demek ki $|u(x) - u(y)| \le C (\frac td)^\gamma \, S d^\gamma = C S t^\gamma$'dır. $d \ge \frac{r_0}{2}$ için $m = 0$ ve $\min(d, 1)$ yarıçaplı bir yuvar alın. Demek ki $u$, $U$'da düzgün süreklidir. $\bar U$'ya genişler ve @eq:edg-boundary-decay gereğince genişletme $\partial U$ üzerinde $g$'dir.
:::

@eq:edg-density koşulu yeterlidir, ama gerekli değildir. Düzlemde, $0$'dan $e_1$'e giden doğru parçası çıkarılmış diski alın. Doğru parçasının iç noktalarının yakınında tümleyenin ölçüsü $0$'dır. Ama @exr:pgn-exterior-cone, doğru parçasının bütün noktalarının Laplace operatörü için düzenli olduğunu gösterir. @sec:edg-green bu soruya döner.

## Özfonksiyonlar

N9 bir soruyu açık bıraktı: $-\Delta$'nın özfonksiyonları sınıra kadar sürekli midir? Pürüzsüz $U$ için cevabı Bölüm 4 verdi. Şimdi hiçbir pürüzsüzlüğe ihtiyacımız yoktur.

::: proposition prop:edg-eigenfunctions (Özfonksiyonlar sınırlıdır)
$U$ sınırlı olsun, $V \colon U \to \mathbb{R}$, $|V| \le \Lambda$ ile ölçülebilir olsun ve $u \in H_0^1(U)$, $-\operatorname{div}(A \nabla u) = V u$'nun bir zayıf çözümü olsun. O zaman
$$ \sup_U |u| \le C \Lambda^{n/4} \, \lVert u \rVert , $$ {#eq:edg-eigenfunctions}
burada $C$ yalnızca $n$ ve $a_0$'a bağlıdır. $U$'nun kalın bir tümleyeni varsa $u$, $\bar U$ üzerinde Hölder süreklidir ve $\partial U$ üzerinde $u = 0$'dır.
:::

::: proof
$k > 0$, $w_k = (u - k)_+$ ve $S_k = \{ u > k \}$ olsun. $w_k$ test fonksiyonu şunu verir:
$$ a_0 \lVert \nabla w_k \rVert^2 \le \Lambda \int_{S_k} (w_k + k) \, w_k \, dx \le \Lambda \big( \lVert w_k \rVert^2 + k |S_k|^{1/2} \lVert w_k \rVert \big) . $$
$s = 2$ ile @lem:edg-volume gereğince $\lVert w_k \rVert^2 \le C_1 \Lambda |S_k|^{2/n} \big( \lVert w_k \rVert^2 + k |S_k|^{1/2} \lVert w_k \rVert \big)$'dir. $C_1 \Lambda |S_k|^{2/n} \le \frac12$ ise sağdaki birinci terim sol tarafa gider ve
$$ \lVert w_k \rVert \le 2 C_1 \Lambda \, k \, |S_k|^{\frac12 + \frac2n} . $$ {#eq:edg-level-measure}
$k_j = k (2 - 2^{-j})$ ve $y_j = |S_{k_j}|$ olsun. $S_{k_{j+1}}$ üzerinde $w_{k_j} > 2^{-j-1} k$'dir. Demek ki @eq:edg-level-measure, $y_{j+1} \le C \Lambda^2 \, 4^j \, y_j^{1 + 4/n}$ verir. Yalnızca $n$ ve $a_0$'a bağlı küçük bir $c$ ile $y_0 \le c \Lambda^{-n/2}$ ise @lem:edg-fast-convergence gereğince $y_j \to 0$'dır. Bu, bütün $j$'ler için $C_1 \Lambda |S_{k_j}|^{2/n} \le \frac12$ olmasını da verir. Şimdi $y_0 = |S_k| \le k^{-2} \lVert u \rVert^2$'dir, dolayısıyla $k = c^{-1/2} \Lambda^{n/4} \lVert u \rVert$ yeterince büyüktür ve $u \le 2k$'dir. Aynısı $-u$ için de geçerlidir. Son iddia için $f = Vu$ ve $g = 0$ ile @thm:edg-boundary teoremini kullanın.
:::

::: example ex:edg-corner (İçeriyi gösteren bir köşede bir özfonksiyon)
$U$, kapalı bir çeyreği çıkarılmış birim disk olsun. Merkezin yakınında birinci özfonksiyon $r^{2/3} \sin \frac{2\theta}{3}$ gibi, @prop:edq-corner önermesinin köşe fonksiyonu gibi davranır. $\bar U$ üzerinde $\frac23$ üssüyle Hölder süreklidir ve Lipschitz değildir. @prop:edg-eigenfunctions önermesinde, $A = I$ için bile, daha çoğunu isteyemememizin nedeni budur.
:::

::: check chk:edg-boundary
1. Düzlemde bir kare ve bir disk için @eq:edg-density içindeki bir $\theta$ bulun.
2. $U$, $\mathbb{R}^3$'te merkezi çıkarılmış bir yuvar olsun. @eq:edg-density nerede sağlanmaz? Orada ne olur?
3. @lem:edg-boundary-levels lemmasının ispatı $k_0 \ge g$'yi nerede kullanır?
4. $u(x)$'ten $u(2x)$'e geçersek @eq:edg-eigenfunctions eşitsizliğinin iki tarafı nasıl değişir?
:::
