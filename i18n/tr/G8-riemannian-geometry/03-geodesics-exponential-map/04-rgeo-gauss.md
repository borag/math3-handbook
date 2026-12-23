---
title: "Kısa bir süre için en kısa"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/04-rgeo-gauss.md
source_hash: "431f98cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normal koordinatlar $p$'den çıkan her ışının uzunluğunu korur. Öbür yönlerdeki uzunlukları değiştirirler, ama bir ışın ile o yönler arasındaki dik açıyı korurlar. Bu, Gauss lemmasıdır ve hangi eğrilerin en kısa olduğunu belirler.

::: theorem thm:rgeo-gauss-lemma (Gauss lemması)
$v \in \mathcal{E}_p$ ve $w \in T_pM$ olsun ve $A = d(\exp_p)_v \colon T_pM \to T_{\exp_p v}M$ olsun. O zaman
$$ \langle A v, A w \rangle = \langle v, w \rangle . $$ {#eq:rgeo-gauss}
:::

::: proof
$\mathcal{E}_p$ kümesi açık ve yıldız biçimlidir, dolayısıyla $f(s, t) = \exp_p(t(v + sw))$, $0 \le t \le 1$ ve küçük $|s|$ için tanımlıdır. Sabit tutulan bir $s$ için bu, $t = 0$'daki hız vektörü $v + sw$ olan bir jeodeziktir. $(s, t) = (0, 1)$'de $\partial_t f = Av$ ve $\partial_s f = Aw$'dir. $s = 0$'da $h(t) = \langle \partial_t f, \partial_s f \rangle$ olsun. Koneksiyon metriktir, $D_t \partial_t f = 0$'dır ve @eq:lcc-symmetry gereğince $D_t \partial_s f = D_s \partial_t f$'dir. Dolayısıyla
$$ h'(t) = \langle \partial_t f, D_s \partial_t f \rangle = \tfrac12 \, \partial_s |\partial_t f|^2 = \tfrac12 \, \partial_s |v + sw|^2 \big|_{s = 0} = \langle v, w \rangle . $$
Burada bir jeodeziğin hızının sabit olduğunu kullandık. $f(s, 0) = p$ olduğundan $h(0) = 0$'dır. Dolayısıyla $\langle Av, Aw \rangle = h(1) = \langle v, w \rangle$'dir.
:::

$U = \exp_p(B_\rho(0))$ bir normal yuvar olsun. $U$ üzerinde $r(\exp_p v) = |v|$ tanımlayın ve $U \setminus \{p\}$ üzerinde $\partial_r$, $p$'den çıkan birim hızlı jeodeziklerin hız alanı olsun. $\exp_p v$ noktasında bu $A(v/|v|)$'dir. Bu noktadaki bir $u = Aw$ teğet vektörü için $dr(u) = \langle v, w \rangle / |v| = \langle \partial_r, u \rangle$'dur. Dolayısıyla
$$ \operatorname{grad} r = \partial_r , \qquad |\partial_r| = 1 . $$ {#eq:rgeo-grad-r}
$p$'den çıkan jeodezikler, @fig:rgeo-gauss içindeki gibi, $r = \text{sabit}$ jeodezik kürelerini dik açıyla keser.

::: figure fig:rgeo-gauss {fig=g8-rgeo-gauss width=1.0}
Jeodezik çemberler ve radyal jeodezikler. (a) Yarı eksenleri $2$, $1.5$ ve $1$ olan elipsoidin bir noktası çevresinde, $0.3, 0.6, \dots, 1.5$ yarıçaplarıyla. (b) Yarı düzlemde $p = (0, 1)$ çevresinde, $0.4, 0.8, 1.2$ yarıçaplarıyla. Bunlar merkezleri başka olan Öklid çemberleridir. İki resimde de iki aile dik açıyla kesişir.
:::

::: theorem thm:rgeo-locally-shortest (Radyal jeodezikler en kısadır)
$U = \exp_p(B_\rho(0))$ bir normal yuvar olsun ve $|v| < \rho$ ile $q = \exp_p v$ olsun.

1. $M$ içinde $p$'den $q$'ya giden her parçalı pürüzsüz eğrinin uzunluğu en az $|v|$'dir. Uzunluk yalnızca, $\tau$'nun $0$'dan $1$'e gittiği ve hiçbir yerde azalmadığı $\exp_p(\tau v)$ eğrileri için buna eşittir. Dolayısıyla $d(p, q) = |v|$'dir.
2. $U$, $d(p, q') < \rho$ olan bütün $q' \in M$ noktalarının kümesidir.
:::

::: proof
$v = 0$ için 1\. madde açıktır. $v \ne 0$ ve $R = |v|$ olsun ve $c \colon [0, 1] \to M$, $p$'den $q$'ya giden bir eğri olsun. $b$, $c$'nin $\exp_p(B_R(0))$'ın dışında olduğu ilk an olsun. O zaman $c(b)$, $\exp_p(\overline{B_R(0)}) \subset U$ kompakt kümesindedir ve $\exp_p(B_R(0))$'da değildir, dolayısıyla $r(c(b)) = R$'dir. $a < b$, $b$'den önce $c(a) = p$ olan son an olsun. $(a, b)$ üzerinde eğri $U \setminus \{p\}$ içindedir ve
$$ L(c) \ge \int_a^b |c'| \, dt \ge \int_a^b \langle c', \partial_r \rangle \, dt = \int_a^b (r \circ c)' \, dt = R . $$ {#eq:rgeo-shortest}

$L(c) = R$ olduğunu varsayalım. O zaman $c$, $[0, a]$ ve $[b, 1]$ üzerinde sabittir, dolayısıyla $c(b) = q$'dur. Ayrıca $(a, b)$ üzerinde $|c'| = \langle c', \partial_r \rangle$'dir, dolayısıyla $\lambda = |c'| \ge 0$ ile $c' = \lambda \partial_r$'dir. $c = \exp_p(\tilde{c})$ yazın. O zaman $\tilde{c}' = \lambda \tilde{c}/|\tilde{c}|$'dir, dolayısıyla $\tilde{c}/|\tilde{c}|$ yönü sabittir. $b$ anında bu yön $v/|v|$'dir. Demek ki $\tau = |\tilde{c}|/R$ ile $\tilde{c} = \tau v$'dir ve $\tau' = \lambda/R \ge 0$'dır.

2 için: 1\. madde gereğince $U$'nun noktalarının uzaklığı $\rho$'dan küçüktür. $q' \notin U$ olsun. $p$'den $q'$'ye giden bir eğri, her $R < \rho$ için $\exp_p(B_R(0))$'dan çıkar. İspatın ilk kısmı bütün bu $R$'ler için $L(c) \ge R$ verir, dolayısıyla $d(p, q') \ge \rho$'dur.
:::

Bundan sonra $B_\rho(p)$, $d$ uzaklığının yuvarıdır. 2\. madde, normal yuvar var olduğunda bunun normal yuvar olduğunu söyler.

::: corollary cor:rgeo-shortest-is-geodesic (Jeodezikler ve en kısa eğriler)
1. $\gamma \colon I \to M$ bir jeodezik ve $t_0 \in I$ olsun. $t_0$'a yeterince yakın $t_1 < t_2$ için $\gamma$, $\gamma(t_1)$'den $\gamma(t_2)$'ye giden bir en kısa eğridir.
2. Sabit hızlı ve uçları arasında bir en kısa eğri olan parçalı pürüzsüz bir eğri bir jeodeziktir. Özel olarak pürüzsüzdür.
:::

::: proof
@lem:rgeo-uniformly-normal içindeki $W$'yi ve $\varepsilon$'u $\gamma(t_0)$ noktası için alın. 1 için, $t_1 < t_2$ zamanları $t_0$'a, $q = \gamma(t_1) \in W$ ve $(t_2 - t_1)|\gamma'| < \varepsilon$ olacak kadar yakın olsun. O zaman $\gamma(t_2) = \exp_q((t_2 - t_1)\gamma'(t_1))$, $q$ çevresindeki $\varepsilon$ yarıçaplı normal yuvarın içindedir ve @thm:rgeo-locally-shortest uygulanır.

2 için, $c$ bu eğri olsun ve $W$'yi $c(t_0)$ noktası için alın. $t_0$'a yakın $t_1 \le t_0 \le t_2$ için $c(t_1)$ de $c(t_2)$ de $W$'dedir. $c$'nin bunlar arasındaki parçası en kısadır, çünkü aksi hâlde daha kısa bir parça toplamda daha kısa bir eğri verirdi. $c(t_2)$ noktası $c(t_1)$ çevresindeki bir normal yuvarın içindedir, dolayısıyla teorem gereğince bu parça, azalmayan bir $\tau$ ile $\exp(\tau v)$'dir. Hız sabittir, dolayısıyla $\tau$ doğrusaldır ve $c$, $t_0$'ın yakınında bir jeodeziktir. $t_0$ aralığın bir ucuysa $t_1 = t_0$ ya da $t_2 = t_0$ alın.
:::

Sonuç, bir en kısa eğrinin var olduğunu söylemez. $\mathbb{R}^2 \setminus \{0\}$ içinde $(-1, 0)$'dan $(1, 0)$'a giden hiçbir en kısa eğri yoktur. Bölüm 6 varlık için bir koşul verir.

## İnjektiflik yarıçapı

::: definition def:rgeo-injectivity-radius (İnjektiflik yarıçapı)
$p$'deki **injektiflik yarıçapı** (injectivity radius) $\operatorname{inj}(p) \in (0, \infty]$, $\exp_p$'nin $B_\rho(0)$ üzerinde tanımlı olduğu ve onu görüntüsü üzerine difeomorf olarak götürdüğü bütün $\rho > 0$ sayılarının supremumudur. $M$'nin injektiflik yarıçapı $\operatorname{inj}(M) = \inf_{p} \operatorname{inj}(p)$'dir.
:::

$d(p, q) < \operatorname{inj}(p)$ ise $p$'den $q$'ya, parametresi farkıyla, yalnız bir en kısa jeodezik vardır.

::: proposition prop:rgeo-injectivity-compact (Kompakt manifoldlar)
$M$ kompakt ise $\operatorname{inj}(M) > 0$'dır.
:::

::: proof
Her $p \in M$ için @lem:rgeo-uniformly-normal içindeki $W_p$'yi ve $\varepsilon_p$'yi alın. O zaman her $q \in W_p$ için $\operatorname{inj}(q) \ge \varepsilon_p$'dir. $W_p$ kümelerinden sonlu sayıda tanesi $M$'yi örter ve $\operatorname{inj}(M)$ en az bunların $\varepsilon_p$'lerinin en küçüğüdür.
:::

::: example ex:rgeo-injectivity (Dört injektiflik yarıçapı)
*Birim küre* için $\operatorname{inj} = \pi$'dir. @eq:rgeo-exp-sphere gereğince, $|v| < \pi$ olan $q = \exp_p v \ne \pm p$ noktası $|v| = \arccos \langle p, q \rangle$ değerini ve $v/|v|$ yönünü geri verir; bu yön, $q - \langle p, q \rangle p$ boyunca birim vektördür. Demek ki $\exp_p$, $|v| < \pi$ için birebirdir ve türevinin çarpanları ışın boyunca $1$, ona dik yönde $\sin|v|/|v| > 0$'dır. $|v| = \pi$ olan bütün $v$'ler $-p$'ye gider.

*Projektif uzay* $\mathbb{RP}^n$ için $\operatorname{inj} = \frac{\pi}{2}$'dir. $|v|, |w| < \frac{\pi}{2}$ olan $v$ ile $w$'nin aynı noktayı verdiğini varsayalım. O zaman $S^n$ üzerinde $\exp_p v = \pm \exp_p w$'dir. $p$ ile çarpımlar $\cos|v| > 0$ ve $\pm\cos|w|$'dir, dolayısıyla işaret $+$'dır ve $v = w$'dir. Ama $|v| = \frac{\pi}{2}$ olan $v$ ile $-v$, $S^n$'nin antipodal noktalarını verir; bunlar $\mathbb{RP}^n$'nin aynı noktasıdır.

*Kare simit* $\mathbb{R}^2/\mathbb{Z}^2$ için $\operatorname{inj} = \frac12$'dir. $|v|, |w| < \frac12$ için $|v - w| < 1$'dir, dolayısıyla fark yalnızca $v = w$ ise $\mathbb{Z}^2$'dedir. $(\pm\frac12, 0)$ vektörleri aynı noktayı verir.

*Karmaşık projektif uzay* $\mathbb{CP}^n$ için $\operatorname{inj} = \frac{\pi}{2}$'dir. Bunu @ex:rgeo-cpn örneğinde gösteriyoruz.
:::

::: pitfall pit:rgeo-injectivity-zero (İnfimum sıfır olabilir)
Her $\operatorname{inj}(p)$ pozitiftir, ama $M$ kompakt değilse $\operatorname{inj}(M)$, $0$ olabilir. $\mathbb{R}^2$'nin açık birim diskinde $\exp_p$, yalnızca $\rho \le 1 - |p|$ için $B_\rho(0)$ üzerinde tanımlıdır. Dolayısıyla $\operatorname{inj}(p) = 1 - |p|$'dir. Bu, $\mathbb{R} \times S^1$ üzerindeki $dr^2 + e^{-2r} d\theta^2$ metriğinde olduğu gibi, bütün jeodezikler bütün zamanlar için tanımlı olduğunda da olabilir (@exr:rgeo-cylinder).
:::

::: check chk:rgeo-gauss
1. $\mathbb{R}^n$'de Gauss lemması aşikârdır. Neden?
2. $p \in S^2$, $|v| = 1$ ve $w \perp v$ için Gauss lemmasındaki $|Aw|^2$'yi hesaplayın. $A$ bir izometri midir?
3. $\mathbb{R}^2/(\mathbb{Z} \oplus 3\mathbb{Z})$'nin injektiflik yarıçapını bulun.
:::
