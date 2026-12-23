---
title: "İlk sonuçlar"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/04-hori-consequences.md
source_hash: "2a9fc956"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hangi manifoldlar tamdır?

Kompakt ve bağlantılı bir manifold tamdır, dolayısıyla herhangi iki noktası arasında bir en kısa jeodezik vardır. Kompakt olmayan birçok manifold da tamdır.

::: proposition prop:hori-homogeneous (Homojen manifoldlar)
Her homojen $M$ Riemann manifoldu tamdır.
:::

::: proof
$p \in M$ olsun. $\exp_p$, $B_{2\varepsilon}(0) \subset T_pM$ üzerinde tanımlı olacak biçimde bir $\varepsilon > 0$ vardır. $\varphi(p) = q$ olan bir $\varphi$ izometrisi jeodezikleri jeodeziklere götürür, dolayısıyla $\exp_q$, her $q$ için aynı $\varepsilon$ ile, $B_{2\varepsilon}(0) \subset T_qM$ üzerinde tanımlıdır. Demek ki bir $t$ anında tanımlı olan birim hızlı bir jeodezik $t + \varepsilon$ anına kadar ve geriye doğru $t - \varepsilon$ anına kadar tanımlıdır. Dolayısıyla en büyük aralığının sonlu bir ucu yoktur.
:::

Sol değişmez bir metrik bir Lie grubunu homojen yapar, dolayısıyla tamdır.

::: proposition prop:hori-submanifold (Kapalı altmanifoldlar)
$M$ tam bir Riemann manifoldu olsun ve $N \subseteq M$, kapalı bir alt küme olan gömülü bir altmanifold olsun. O zaman $N$, indüklenen metrikle tamdır.
:::

::: proof
$N$'nin bir bileşeni $N$'de kapalıdır, dolayısıyla $M$'de kapalıdır. Demek ki $N$'yi ve $M$'yi bağlantılı alabiliriz. $N$ içindeki bir eğri, $M$ içinde aynı uzunlukta bir eğridir, dolayısıyla $N$ üzerinde $d_M \le d_N$'dir. $(x_k)$, $d_N$ için bir Cauchy dizisi olsun. $d_M$ için de bir Cauchy dizisidir, dolayısıyla bir $x \in M$ limiti vardır. $N$ kapalı olduğundan $x \in N$'dir. $N$'nin topolojisi $M$'nin indüklediği topolojidir ve bunu $d_N$ verir (@thm:tlie-distance-metrizes). Dolayısıyla $d_N(x_k, x) \to 0$'dır. @thm:hori-hopf-rinow gereğince $N$ tamdır.
:::

Demek ki $\mathbb{R}^3$'teki bir paraboloit tamdır. Karşıtı geçersizdir (@exr:hori-closed-subset).

Bir $c \colon [0, \infty) \to M$ eğrisi için, her kompakt $K \subseteq M$ için $t \ge T$ iken $c(t) \notin K$ olan bir $T$ zamanı varsa, eğri her kompakt kümeyi terk eder.

::: proposition prop:hori-divergent (Her kompakt kümeyi terk eden eğriler)
Bağlantılı bir $M$ Riemann manifoldu ancak ve ancak her kompakt kümeyi terk eden her parçalı pürüzsüz $c \colon [0, \infty) \to M$ eğrisinin uzunluğu sonsuzsa tamdır.
:::

Uzunluğu sonlu olan bir eğri bir kapalı yuvarda kalır. Tersine, duran bir jeodezik her kompakt kümeyi terk eder ve uzunluğu sonludur. @exr:hori-divergent ayrıntıları sorar.

## Kompakt Lie grupları

::: corollary cor:hori-group-exp (Kompakt bir grubun üstel dönüşümü)
$G$ kompakt ve bağlantılı bir Lie grubu olsun. O zaman $\exp \colon T_eG \to G$ örtendir: her eleman tek parametreli bir alt grubun üzerindedir.
:::

::: proof
@prop:rmet-biinvariant gereğince $G$'nin iki yanlı değişmez bir metriği vardır. @prop:rgeo-lie-group gereğince bu metriğin $e$'den geçen jeodezikleri $t \mapsto \exp(tX)$ eğrileridir. $G$ kompakt olduğundan metrik tamdır. @thm:hori-hopf-rinow gereğince her $g \in G$, $e$'den geçen bir jeodeziğin üzerindedir, dolayısıyla bir $X$ için $g = \exp(X)$'tir.
:::

::: example ex:hori-sl2 (SL(2, R) grubu)
@prop:hori-homogeneous gereğince $SL(2, \mathbb{R})$ üzerindeki her sol değişmez metrik tamdır. Demek ki her eleman $1$ birim elemanından geçen bir jeodeziğin üzerindedir. Ama grubun üstel dönüşümü örten değildir (@prop:lgp-sl2-not-onto). Şu elemanı alalım:
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -\frac12 \end{pmatrix} , $$
ve $g = \exp(X)$ olduğunu varsayalım. O zaman $h = \exp(\frac12 X)$, $h^2 = g$ olan gerçek bir matristir. $g$ ile değişmelidir ve $g$ iki farklı özdeğeri olan köşegen bir matristir, dolayısıyla $h$ köşegendir. İlk elemanı $a$, $a^2 = -2$ eşitliğini sağlar; bu olanaksızdır.

Demek ki $1$'den geçen bütün jeodeziklerin tek parametreli alt gruplar olduğu bir sol değişmez metrik yoktur. Özel olarak, @exr:rmet-sl2 içindeki gibi, grubun iki yanlı değişmez bir metriği yoktur.
:::

## Bir metriği tam yapan çarpan

Metriğin önündeki bir çarpan, @ex:hori-powers örneğinde düz yarı düzlem için $1/y^2$'nin yaptığı gibi, eksik noktaları sonsuza taşıyabilir. @fig:hori-conformal bunu disk için gösteriyor.

::: theorem thm:hori-nomizu-ozeki (Nomizu ve Ozeki)
$(M, g)$ bağlantılı bir Riemann manifoldu olsun.

1. $M$ üzerinde $f^2 g$'nin tam olduğu pürüzsüz bir $f > 0$ fonksiyonu vardır.
2. $M$ üzerinde $f^2 g$'nin uzaklığının sınırlı olduğu pürüzsüz bir $f > 0$ fonksiyonu vardır.
:::

::: proof
$M$ üzerindeki sürekli bir $\kappa \ge 0$ fonksiyonu için pürüzsüz bir $f > \kappa$ fonksiyonu vardır. Destekleri kompakt olan bir $(\psi_i)$ birim ayrışımı (@thm:pou-partition-exists), $c_i > \max_{\operatorname{supp} \psi_i} \kappa$ sabitleri ve $f = \sum_i c_i \psi_i$ alın.

*Madde 1.* $g$ tamsa $f = 1$ alın. $g$ tam olmasın. $p \in M$ için $\rho(p)$, $\bar{B}_r(p)$'nin kompakt olduğu bütün $r > 0$ sayılarının supremumu olsun. Pozitiftir, çünkü küçük kapalı yuvarlar kompakttır. Sonludur: aksi hâlde $p$ çevresindeki bütün kapalı yuvarlar kompakt olur, dolayısıyla her kapalı ve sınırlı küme kompakt ve $g$ tam olur.

$\rho$ fonksiyonu $|\rho(p) - \rho(q)| \le d(p, q)$ eşitsizliğini sağlar. Gerçekten, $0 < r < \rho(p) - d(p, q)$ ise $\bar{B}_r(q)$, kompakt olan $\bar{B}_{r + d(p, q)}(p)$'nin kapalı bir alt kümesidir. Dolayısıyla $\rho(q) \ge \rho(p) - d(p, q)$'dur. Demek ki $\rho$ süreklidir, ama köşeleri olabilir. Pürüzsüz bir $f > 1/\rho$ seçin ve $d'$, $g' = f^2 g$'nin uzaklığı olsun. Şunu iddia ediyoruz:
$$ d'(p, q) < \tfrac13 \quad \Longrightarrow \quad d(p, q) < \tfrac12 \rho(p) . $$ {#eq:hori-third}
$c$, $p$'den çıkan, $g$-uzunluğu $\ell = \frac12 \rho(p)$ olan bir eğri olsun. $c$ üzerinde $\rho \le \rho(p) + \ell = \frac32 \rho(p)$'dir, dolayısıyla $f > \frac{2}{3\rho(p)}$'dir. Demek ki $c$'nin $g'$-uzunluğu $\frac{2}{3\rho(p)} \cdot \frac{\rho(p)}{2} = \frac13$'ten büyüktür. $g$-uzunluğu $\ell$'den büyük olan bir eğrinin böyle bir parçası vardır. Dolayısıyla $p$'den $q$'ya giden, $g'$-uzunluğu $\frac13$'ten küçük olan bir eğrinin $g$-uzunluğu $\frac12\rho(p)$'den küçüktür. Bu, @eq:hori-third iddiasını ispatlar.

$(x_k)$, $d'$ için bir Cauchy dizisi olsun. Öyle bir $m$ vardır ki bütün $k \ge m$ için $d'(x_m, x_k) < \frac13$'tür. @eq:hori-third gereğince bu $x_k$'ler, $x_m$ çevresinde $\frac12\rho(x_m)$ yarıçaplı kapalı $g$-yuvarındadır ve bu yuvar kompakttır. Dolayısıyla bir alt dizi yakınsar ve $(x_k)$ yakınsar. İki uzaklık da $M$'nin topolojisini verir, dolayısıyla bu $d'$ için de geçerlidir. @thm:hori-hopf-rinow gereğince $g'$ tamdır.

*Madde 2.* 1\. madde gereğince $g$'yi tam alabiliriz, çünkü iki çarpanın çarpımı yine bir çarpandır. $p \in M$'yi sabit tutun ve bütün $x$'ler için $h(x) > d(p, x)$ olan pürüzsüz bir $h$ fonksiyonu seçin. $f = e^{-h}$ olsun. $x \in M$ için $\gamma \colon [0, r] \to M$, $p$'den $x$'e giden birim hızlı bir en kısa $g$-jeodeziği olsun. O zaman $d(p, \gamma(t)) = t$'dir, dolayısıyla $\gamma$'nın $f^2 g$ için uzunluğu şudur:
$$ \int_0^r e^{-h(\gamma(t))} \, dt \le \int_0^r e^{-t} \, dt < 1 . $$ {#eq:hori-bounded}
Demek ki $f^2 g$ için herhangi iki nokta arasındaki uzaklık $2$'den küçüktür.
:::

::: figure fig:hori-conformal {fig=g8-hori-conformal width=1.0}
İki metriğiyle birim disk. Merkezden çıkan sekiz ışın üzerinde her $1$ uzunluğunu bir nokta işaretler. (a) Düzlemin metriği. Her ışın $1$ uzunluğunda durur. Çemberin yarıçapı $\frac12$'dir. (b) $4|dx|^2/(1 - |x|^2)^2$ metriği, merkezden $1$, $2$, $3$ ve $4$ uzaklıklarındaki çemberlerle. Her ışının uzunluğu sonsuzdur.
:::

::: example ex:hori-bounded (Düzlem üzerinde sınırlı bir metrik)
$\mathbb{R}^2$ üzerinde $g = |dx|^2/(1 + |x|^2)^2$ olsun. $0$'dan çıkan bir ışın, parametresi farkıyla, uzunluğu $\int_0^\infty \frac{ds}{1 + s^2} = \frac{\pi}{2}$ olan bir jeodeziktir. Demek ki herhangi iki nokta arasındaki uzaklık $\pi$'den küçüktür ve $g$ tam değildir. @prop:tlie-round-metric gereğince $4g$, stereografik haritada birim kürenin yuvarlak metriğidir. Demek ki $(\mathbb{R}^2, g)$, tek bir noktası çıkarılmış $\frac12$ yarıçaplı küredir.
:::

::: check chk:hori-consequences
1. $\mathbb{R}^n \setminus \{0\}$, $|dx|^2/|x|^2$ metriğiyle homojen midir? Tam mıdır?
2. $M$ kompakt ve $g$, $M$ üzerinde bir metrik olsun. Hangi $f^2 g$ metrikleri tamdır?
3. $y > 0$ düz yarı düzlemi için $\rho$ ve $f > 1/\rho$ olan bir $f$ çarpanı nedir?
:::
