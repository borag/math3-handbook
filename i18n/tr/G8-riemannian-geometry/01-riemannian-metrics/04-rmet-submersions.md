---
title: "Riemann batırmaları"
source: content/G8-riemannian-geometry/01-riemannian-metrics/04-rmet-submersions.md
source_hash: "d055356d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'ü $z$ ekseni çevresinde döndürün ve her çemberi tek bir noktaya gönderin. Eksen dışındaki noktalar, $r > 0$ olan $(r, z)$ ikililerinin yarı düzlemine gider. $dr^2 + r^2 d\theta^2 + dz^2$ düz metriği $d\theta$'lı terimi yitirir ve geriye $dr^2 + dz^2$ kalır.

$\pi \colon M \to N$ manifoldlar arasında bir batırma olsun ve $M$'nin bir metriği olsun. $p$'den geçen lif, teğet uzayı $V_p = \ker d\pi_p$ olan bir altmanifolddur; $V_p$ düşey uzaydır. Yatay uzay $H_p = V_p^\perp$'dir. Demek ki $T_pM = V_p \oplus H_p$'dir ve $d\pi_p$, $H_p$'yi $T_{\pi(p)}N$ üzerine izomorf olarak gönderir.

::: definition def:rmet-submersion (Riemann batırması)
$(M, g)$ ve $(N, h)$ Riemann manifoldları olsun. Bir $\pi \colon M \to N$ batırması, her $p \in M$ için aşağıdaki koşulu sağlıyorsa bir **Riemann batırması**dır (Riemannian submersion):
$$ \langle d\pi_p v, d\pi_p w \rangle_h = \langle v, w \rangle_g \qquad \text{şu vektörlerin her biri için: } v, w \in H_p . $$ {#eq:rmet-submersion}
$w \in T_qN$ ve $p \in \pi^{-1}(q)$ olsun. $w$ için $p$'ye **vektörün yatay yükseltmesi** (horizontal lift of a vector), $d\pi_p \bar{w} = w$ olan $\bar{w} \in H_p$ vektörüdür.
:::

@fig:rmet-submersion içindeki resim ilk örneği gösterir. Her $B \times_f F$ bükülmüş çarpımı için $B \times F \to B$ izdüşümü bir Riemann batırmasıdır, çünkü yatay uzay $T_bB$'dir.

::: figure fig:rmet-submersion {fig=g8-rmet-submersion width=0.95}
$(x, y, z) \mapsto (r, z)$ Riemann batırması. (a) Bir lif, yani eksen çevresinde bir çember, ve iki noktasındaki yatay düzlemler. Her düzlemde $w$ vektörünün yatay yükseltmesi vardır. (b) Lifin görüntüsü tek bir $q$ noktasıdır; $w$ ve onun $|w|$ yarıçaplı çemberi çizilmiştir.
:::

## Yükseltmeler ve uzaklıklar

$N$ üzerindeki pürüzsüz bir $X$ vektör alanının $\bar{X}$ yatay yükseltmesi vardır; $\bar{X}(p)$, $X(\pi(p))$'nin $p$'ye yatay yükseltmesidir. Pürüzsüzdür. Bunu görmek için $\pi$'nin $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$ olduğu bir harita kullanın (@cor:sie-local-forms). Bileşenleri $X^1, \dots, X^n, 0, \dots, 0$ olan alan pürüzsüzdür ve $X$'e gider. @prop:rmet-frames önermesini $\partial_{n+1}, \dots, \partial_m, \partial_1, \dots, \partial_n$'ye uygulayın. Çatının ilk $m - n$ alanı $V$'yi gerer. Alanın onlar boyunca olan bileşenini çıkarın.

$v^V$ ve $v^H$, $v \in T_pM$'nin $V_p$ ve $H_p$'deki bileşenleri olmak üzere $v = v^V + v^H$ olsun. O zaman $|d\pi_p v| = |v^H| \le |v|$'dir. Demek ki $\pi$ bir eğriyi uzatmaz ve $d(\pi(p), \pi(q)) \le d(p, q)$'dur. Bir $\gamma$ eğrisi ile görüntüsünün uzunlukları ancak ve ancak $\gamma$'nın hız vektörü her anda yatay ise aynıdır.

## Taban üzerinde bir metrik

Şimdi yalnızca $M$'nin bir metriği olsun. $N$ üzerindeki bir metrik, $\pi$'yi yalnızca $w$'nin, lifinin bütün noktalarına yükseltmelerinin uzunluğu aynıysa bir Riemann batırması yapar. Lifler boyunca hareket ettiren bir grup bunu garanti eder.

::: theorem thm:rmet-quotient-metric (Taban üzerindeki metrik)
$\pi \colon M \to N$, bağlantılı olan ya da olmayan pürüzsüz manifoldlar arasında örten bir batırma olsun ve $M$'nin bir $g$ Riemann metriği olsun. $G$, $(M, g)$'nin, $\pi$'nin her lifini kendisine gönderen ve her lif üzerinde geçişli olan bir izometri grubu olsun. O zaman $N$'nin, $\pi$'yi bir Riemann batırması yapan tek bir $h$ Riemann metriği vardır.
:::

::: proof
$q \in N$ ve $w_1, w_2 \in T_qN$ için @eq:rmet-submersion eşitliği şunu zorunlu kılar:
$$ h_q(w_1, w_2) = \langle \bar{w}_1, \bar{w}_2 \rangle_g , $$ {#eq:rmet-quotient-metric}
burada yükseltmeler, $q$ üzerindeki, boş olmayan lifin herhangi bir $p$ noktasına alınır. Demek ki $h$ biriciktir. $h$'yi @eq:rmet-quotient-metric ile tanımlar ve $p$ seçiminin önemli olmadığını gösteririz.

$p, p' \in \pi^{-1}(q)$ olsun. $\varphi(p) = p'$ olan bir $\varphi \in G$ vardır. $\varphi$ her lifi kendisine gönderdiğinden $\pi \circ \varphi = \pi$'dir ve dolayısıyla $d\pi_{p'} \circ d\varphi_p = d\pi_p$'dir. Bu nedenle $d\varphi_p$, $V_p$'yi $V_{p'}$'nün içine, boyutlar eşit olduğundan da onun üzerine gönderir. $d\varphi_p$ iç çarpım uzaylarının bir izometrisidir, dolayısıyla $H_p = V_p^\perp$'yi $H_{p'}$ üzerine gönderir. $\bar{w}$, $w$'nin $p$'ye yatay yükseltmesi ise $d\varphi_p \bar{w}$ yataydır ve $w$'ye gider, dolayısıyla $w$'nin $p'$'ye yatay yükseltmesidir. $d\varphi_p$ iç çarpımları koruduğundan $p$'ye ve $p'$'ye yükseltmeler @eq:rmet-quotient-metric içinde aynı sayıyı verir.

$h_q$ formu çift doğrusal, simetrik ve pozitif tanımlıdır, çünkü $w \mapsto \bar{w}$ doğrusal ve birebirdir. Geriye $h$'nin pürüzsüz olduğunu göstermek kalır. $X, Y$, $N$'nin bir açık kümesi üzerinde pürüzsüz alanlar olsun ve $\sigma \colon U \to M$, $\pi$'nin bu kümedeki pürüzsüz bir yerel kesiti olsun. Böyle $U$ kümeleri $N$'yi örter (@thm:sie-submersion-sections). $U$ üzerinde $h(X, Y) = \langle \bar{X}, \bar{Y} \rangle_g \circ \sigma$'dır. $\bar{X}, \bar{Y}$ yükseltmeleri pürüzsüzdür, dolayısıyla $h(X, Y)$ pürüzsüzdür.
:::

İspat $G$ üzerinde hiçbir topoloji kullanmaz ve etkinin serbest olması gerekmez. Bölüm 11 teoremi, sağ ötelemelerle etki eden kompakt bir $K$ grubuyla $\pi \colon G \to G/K$'ye uygular. $K$'nin yörüngeleri $gK$ lifleridir, dolayısıyla bu ötelemelerin $G$'nin izometrileri olması yeter.

## Fubini-Study metriği

$\mathbb{C}^{n+1}$'in karmaşık iç çarpımı için $\langle z, w \rangle = \sum_j \bar{z}_j w_j$ yazın. Gerçek kısmı $\mathbb{R}^{2n+2}$'nin standart iç çarpımıdır. $\pi(z) = [z]$ olan $\pi \colon S^{2n+1} \to \mathbb{C}P^n$ dönüşümü, lifleri $\{ \lambda z : |\lambda| = 1 \}$ çemberleri olan örten bir batırmadır (@exr:sie-hopf-cpn). $|\lambda| = 1$ olan $z \mapsto \lambda z$ dönüşümleri kürenin izometrileridir, dolayısıyla @thm:rmet-quotient-metric varsayımını sağlar.

::: definition def:rmet-fubini-study (Fubini-Study metriği)
$\mathbb{C}P^n$ üzerindeki **Fubini-Study metriği** (Fubini-Study metric), $S^{2n+1}$, $\mathbb{C}^{n+1}$ içindeki birim küre olmak üzere, $\pi \colon S^{2n+1} \to \mathbb{C}P^n$'yi bir Riemann batırması yapan metriktir.
:::

$z \in S^{2n+1}$'de düşey uzay $\mathbb{R} \, iz$, yatay uzay ise $\{ v \in \mathbb{C}^{n+1} : \langle z, v \rangle = 0 \}$'dır. Aynı formül $\pi$'yi $\mathbb{C}^{n+1}$ içindeki bütün $z \ne 0$'lar için tanımlar. $z$'deki bir $u$ vektörü, küreye giderken $\frac{1}{|z|}$ ile ölçeklenir ve $\mathbb{C}z$ boyunca olan bileşeni $0$'a gider. Demek ki görüntüsünün uzunluğu şudur:
$$ |d\pi_z u|^2 = \frac{|u|^2 |z|^2 - |\langle z, u \rangle|^2}{|z|^4} . $$ {#eq:rmet-fubini-study}

::: example ex:rmet-fs-chart (Bir afin haritada metrik)
$w \mapsto [1 : w_1 : \dots : w_n]$ haritasında $z = (1, w)$ ve $v \in \mathbb{C}^n$ ile $u = (0, v)$ alın. O zaman @eq:rmet-fubini-study şunu verir:
$$ |v|_{w}^2 = \frac{(1 + |w|^2) |v|^2 - |\langle w, v \rangle|^2}{(1 + |w|^2)^2} . $$ {#eq:rmet-fs-chart}
$n = 1$ için $|\langle w, v \rangle|^2 = |w|^2 |v|^2$'dir, dolayısıyla metrik $\frac{|dw|^2}{(1 + |w|^2)^2}$'dir. Bu, @eq:tlie-round-metric yuvarlak metriğinin $\frac14$'üdür. Demek ki $\mathbb{C}P^1$, yarıçapı $\frac12$ olan $S^2(\frac12)$ küresine izometriktir ve eğriliği $4$'tür.
:::

@eq:sie-hopf-chart gereğince $H(z_1, z_2) = (2z_1\bar{z}_2, |z_1|^2 - |z_2|^2)$ olan $H \colon S^3 \to S^2$ Hopf dönüşümü, stereografik haritada $z_1/z_2$'dir. Demek ki $\frac12 H$, $S^3$'ten $S^2(\frac12)$ üzerine bir Riemann batırmasıdır. @fig:rmet-hopf içindeki resim bazı lifleri ve yatay bir eğriyi gösterir.

::: figure fig:rmet-hopf {fig=g8-rmet-hopf width=1.0}
$\frac12 H \colon S^3 \to S^2(\frac12)$ Riemann batırması. (a) Taban üzerinde $30$ derecelik enlem çemberi ve sekiz nokta. (b) Bu noktaların üzerindeki lifler, stereografik izdüşümle $\mathbb{R}^3$ içinde. İnce koyu çember, koyu noktanın üzerindeki liftir. Noktadan noktaya giden kalın eğri, çemberin bir yatay yükseltmesidir. Her lifi dik açıyla keser ve kapanmaz.
:::

::: example ex:rmet-hopf-lift (Kapanmayan bir yükseltme)
$c = \frac{\sqrt3}{2}$, $s = \frac12$ ve $0 \le t \le 2\pi$ için $z(t) = (c \, e^{i s^2 t}, s \, e^{-i c^2 t})$ olsun. O zaman $H(z(t)) = (2cs \, e^{it}, \frac12)$, $30$ derecelik enlem çemberinin çevresinde bir kez dolaşır. $\langle z, z' \rangle = i(s^2c^2 - c^2s^2) = 0$ olduğundan $z$ eğrisi bir yatay yükseltmedir. Ama $z(2\pi) = i \, z(0)$'dır: aynı lif üzerinde bir çeyrek tur ileride. Bölüm 2 böyle bir dönmeye holonomi der.
:::

::: check chk:rmet-submersions
1. $\pi \colon \mathbb{R}^2 \to \mathbb{R}$, $\pi(x, y) = x + y$ olsun. $\mathbb{R}$ üzerindeki hangi $c \, dt^2$ metriği $\pi$'yi bir Riemann batırması yapar?
2. $S^{2n+1} \to \mathbb{C}P^n$'nin liflerinin uzunluğu nedir?
3. $\frac{dx^2 + dy^2}{y^2}$ metriğini taşıyan yarı düzlemden $\mathbb{R}$'ye giden $(x, y) \mapsto x$ izdüşümü bir batırmadır. $\mathbb{R}$ üzerinde, onu bir Riemann batırması yapan bir metrik var mıdır?
:::
