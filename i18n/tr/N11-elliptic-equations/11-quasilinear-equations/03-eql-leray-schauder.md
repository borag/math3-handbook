---
title: "Bir kestirimle bir sabit nokta"
source: content/N11-elliptic-equations/11-quasilinear-equations/03-eql-leray-schauder.md
source_hash: "ec67245c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sınırdan bir çözüme

$Qu = 0$'ı çözmek için katsayıları dondururuz. Bir $v$ fonksiyonu alın ve şu *doğrusal* problemi çözün:
$$ - \sum_{i,j} a_{ij}(\nabla v) \, \partial_{ij} u = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U . $$ {#eq:eql-frozen-problem}
Çözüme $Tv$ deyin. Problemimizin bir çözümü bir $u = Tu$ sabit noktasıdır. Schauder teoremi (@thm:fred-schauder-fixed-point), $T$'nin kendi içine gönderdiği kapalı, sınırlı ve dışbükey bir küme gerektirir. Böyle bir küme bulmak zordur: $v$ dikse doğrusal problemin eliptikliği zayıftır ve $Tv$, $v$'den daha dik olabilir. Bir sonraki teorem çok daha azını ister.

::: theorem thm:eql-leray-schauder (Leray-Schauder teoremi)
$X$ bir Banach uzayı olsun ve $T \colon X \to X$ sürekli ve her sınırlı $D$ kümesi için $T(D)$ göreli kompakt olsun. Şunu sağlayan bir $M$ sayısının bulunduğunu varsayın:
$$ x \in X , \ t \in [0, 1] , \ x = t \, T(x) \quad \Longrightarrow \quad \lVert x \rVert \le M . $$ {#eq:eql-a-priori}
O zaman $T$'nin bir sabit noktası vardır.
:::

Bu, **Leray-Schauder teoremi**dir (Leray-Schauder theorem). Sözle: bütün $x = tT(x)$ problemlerinin bütün olası çözümleri aynı yuvarın içindeyse $t = 1$ için bir çözüm vardır. Sınır, başka $x$ elemanları için değil, yalnızca çözümler için gerekir. @fig:eql-homotopy doğru üzerinde iki örnek gösteriyor.

::: proof
$R = M + 1$ ve $D = \{ x \in X : \lVert x \rVert \le R \}$ olsun. $\lVert y \rVert \le R$ için $\rho(y) = y$ ve $\lVert y \rVert > R$ için $\rho(y) = \frac{R}{\lVert y \rVert} \, y$ dönüşümü $X$'ten $D$'ye süreklidir. $T^* = \rho \circ T$ olsun. Süreklidir ve $D$'yi kendi içine gönderir. $T^*(D)$ kümesi, kompakt bir kümenin sürekli görüntüsü olarak kompakt olan $\rho \big( \overline{T(D)} \big)$'nin bir alt kümesidir. Demek ki @thm:fred-schauder-fixed-point, $x = T^*(x)$ olan bir $x \in D$ verir.

$\lVert T(x) \rVert \le R$ ise $x = T(x)$'tir ve iş bitmiştir. $\lVert T(x) \rVert > R$ ise $t = \frac{R}{\lVert T(x) \rVert} < 1$ ile $x = t \, T(x)$ ve $\lVert x \rVert = R > M$'dir. Bu, @eq:eql-a-priori ile çelişir.
:::

::: figure fig:eql-homotopy {fig=n11-eql-homotopy width=0.95}
Doğru üzerinde $x = t \, T(x)$'in çözümleri; $t$ yatay eksendedir. (a) $T(x) = 2 \cos x$. Bütün çözümler $|x| \le 2$ şeridindedir ve $(0, 0)$'dan çıkan eğri $t = 1$'e ulaşır. (b) $T(x) = x + 1$. $x = \frac{t}{1 - t}$ çözümlerinin ortak bir sınırı yoktur ve $t = 1$ için çözüm yoktur.
:::

$t$ parametresi, çözebildiğimiz $x = 0$ problemini çözmek istediğimiz probleme bağlar. @thm:esc-continuity teoremindeki süreklilik yöntemi aynısını doğrusal problemler için yaptı. Orada $t$'den $t + \varepsilon$'a giden adım, operatörlerin tersleri olmasını kullandı. Burada hiçbir ters gerekmez ve tek bir $t$ için birkaç çözüm olabilir. Gereken şey kompaktlıktır ve eliptik denklemlerde o vardır: çözüm operatörü türev kazandırır.

## Dirichlet problemi

::: theorem thm:eql-reduction (Gradyan için bir sınır yeterlidir)
$U$ pürüzsüz olsun, $Q$, @def:eql-quasilinear tanımındaki gibi olsun ve $g \in C^\infty(\bar U)$ olsun. Her $t \in [0, 1]$ ve her $u \in C^2(\bar U)$ için aşağıdaki koşulu sağlayan $\gamma \in (0, 1)$ ve $M$ bulunduğunu varsayın:
$$ Qu = 0 \ \text{ şurada: } U , \quad u = tg \ \text{ şurada: } \partial U \quad \Longrightarrow \quad \lVert u \rVert_{C^{1,\gamma}(\bar U)} \le M . $$ {#eq:eql-gradient-bound}
O zaman $U$'da $Qu = 0$, $\partial U$ üzerinde $u = g$ probleminin yalnız bir $u \in C^2(U) \cap C(\bar U)$ çözümü vardır ve $u \in C^\infty(\bar U)$'dur.
:::

::: proof
*Plan.* @thm:eql-leray-schauder teoremini $X = C^{1,\gamma}(\bar U)$'da, @eq:eql-frozen-problem doğrusal probleminin $T$ dönüşümüne uygularız.

*$T$ dönüşümü.* $v \in X$, $\lVert v \rVert_X \le R$ ile verilsin. $\nabla v$'nin değerleri $|p| \le R$ yuvarındadır. Orada $a_{ij}$ fonksiyonları Lipschitz'dir ve $(a_{ij}(p))$'nin en küçük özdeğerinin pozitif bir alt sınırı vardır. Demek ki $a_{ij}(\nabla v)$ katsayıları $C^{0,\gamma}(\bar U)$'dadır ve $a_0$ ve $\Lambda$ sınırları yalnızca $R$'ye bağlıdır. @thm:esc-solvability gereğince yalnız bir $u = Tv \in C^{2,\gamma}(\bar U)$ çözümü vardır ve $\lVert u \rVert_{C^{2,\gamma}} \le C(R) \, \lVert g \rVert_{C^{2,\gamma}}$'dir.

*Kompaktlık.* Demek ki $T$, $X$'teki $R$ yarıçaplı yuvarı $C^{2,\gamma}(\bar U)$'nun sınırlı bir kümesine gönderir. @prop:esc-compact gereğince bu kümedeki her dizinin $C^2(\bar U)$'da yakınsayan bir alt dizisi vardır. $C^2(\bar U)$'da yakınsama, her $p$ için $W^{2,p}(U)$'da yakınsamayı, dolayısıyla $p \ge \frac{n}{1 - \gamma}$, $p > n$ ile @thm:esm-embedding gereğince $X$'te yakınsamayı gerektirir. Demek ki küme $X$'te göreli kompakttır.

*Süreklilik.* $X$'te $v_j \to v$ ve $u_j = T v_j$ olsun. $u_j$'nin bir alt dizisi $C^2(\bar U)$'da ve $X$'te bir $u$ fonksiyonuna yakınsar. @prop:esc-rules gereğince $u \in C^{2,\gamma}(\bar U)$'dur. Limitte $u$, $v$ için @eq:eql-frozen-problem problemini çözer. Çözüm biriciktir, dolayısıyla $u = Tv$'dir. $u_j$'nin her alt dizisinin bu limiti olan bir alt dizisi daha bulunduğundan $X$'te $T v_j \to T v$'dir.

*Sınır.* $t \in [0, 1]$ ile $u = t \, Tu$ olsun. O zaman $u \in C^{2,\gamma}(\bar U)$, $- \sum a_{ij}(\nabla u) \, \partial_{ij} u = 0$ ve $\partial U$ üzerinde $u = tg$'dir. Bu, $Qu = 0$ der. @eq:eql-gradient-bound gereğince $\lVert u \rVert_X \le M$'dir. Demek ki $T$'nin bir $u$ sabit noktası vardır ve $u$, $C^{2,\gamma}(\bar U)$'da bir çözümdür. @cor:eql-unique gereğince başka çözüm yoktur.

*Pürüzsüzlük.* $k \ge 1$ ve $u \in C^{k+1,\gamma}(\bar U)$ olsun. $k = 1$ için bu bilinmektedir. O zaman $a_{ij}(\nabla u)$ katsayıları $C^{k,\gamma}(\bar U)$'dadır. @thm:esc-higher teoreminin 2. maddesi gereğince $u \in C^{k+2,\gamma}(\bar U)$'dur. Demek ki tümevarımla $u \in C^\infty(\bar U)$'dur.
:::

$g$ yerine $tg$ konan problem aynı türdendir. Demek ki yalnızca $g$'nin büyüklüğüne bağlı bir a priori kestirim, bütün $t$'ler için aynı anda geçerlidir.

::: example ex:eql-one-step (Yassı bir tel için tek bir adım)
$U$ birim disk ve küçük bir $\varepsilon$ ile $g = \varepsilon (x^2 - y^2)$ olsun. @eq:eql-lagrange biçimindeki minimal yüzey denklemi için $u = Tg$'yi, yani $v = g$'den başlayan ilk adımı hesaplarız. $g_x = 2 \varepsilon x$ ve $g_y = -2 \varepsilon y$ ile doğrusal problem şudur:
$$ \Delta u + 4 \varepsilon^2 \big( y^2 u_{xx} + 2xy \, u_{xy} + x^2 u_{yy} \big) = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U . $$
$u = g + \varepsilon^3 \psi$ koyun. $\varepsilon^3$ mertebesindeki terimler, çember üzerinde $\psi = 0$ ile, $\Delta \psi = 8 (x^2 - y^2)$ verir. Düzlemde $2$. dereceden harmonik bir $q$ polinomu için $\Delta (|x|^2 q) = 4q + 8q = 12q$'dur. Demek ki $\psi = - \frac23 (1 - |x|^2)(x^2 - y^2)$ ve
$$ Tg = g \, \Big( 1 - \tfrac23 \varepsilon^2 \, (1 - |x|^2) \Big) + O(\varepsilon^5) . $$ {#eq:eql-one-step}
Zar ortada, harmonik fonksiyondan biraz daha yassıdır. $\varepsilon = 0.1$ için değişim en çok $\varepsilon$'un $\%0.17$'sidir.
:::

::: check chk:eql-leray-schauder
1. $\mathbb{R}$ üzerinde $T(x) = x + 1$ için @thm:eql-leray-schauder teoreminin hangi koşulu sağlanmaz?
2. $T$ teoremdeki gibi ve $T(X)$ sınırlı olsun. Neden her zaman bir sabit nokta vardır?
3. İspat neden $R = M$ değil de $R = M + 1$ alır?
4. @thm:eql-reduction teoreminin ispatı $U$'nun pürüzsüz olmasını nerede kullanır?
:::
