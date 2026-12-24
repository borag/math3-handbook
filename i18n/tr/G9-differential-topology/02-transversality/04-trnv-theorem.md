---
title: Transversallik teoremi
source: content/G9-differential-topology/02-transversality/04-trnv-theorem.md
source_hash: "c785d9f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $f \colon M \to \mathbb{R}^K$ dönüşümü için $f + \mathbf{s}$ ötelemeleri transversal bir aile oluşturur. Bir $N$ manifoldunda ise $\mathbb{R}^K$ içinde öteleme yapar ve sonucu $N$'ye geri iteriz. Bu bölümdeki **transversallik için homotopi teoremi** (transversality homotopy theorem) $f$'yi her yerde hareket ettirir. Buna karşılık **transversallik için genişleme teoremi** (transversality extension theorem) $f$'yi iyi olduğu yerde korur.

## Aile

$N \subseteq \mathbb{R}^K$ alt küme olarak kapalı olsun ve @lem:trnv-retraction ile verilen $\rho \colon U \to N$ retraksiyonunu alalım. $f \colon X \to N$ pürüzsüz ve $\delta \colon X \to (0, \infty)$ sürekli olsun. @eq:trnv-eta ile verilen pürüzsüz $\eta > 0$ fonksiyonunu alalım: $|u - f(x)| \leq \eta(x)$ ise $u \in U$ ve $|\rho(u) - f(x)| < \delta(x)$ olur. $B$, $\mathbb{R}^K$'nin açık birim yuvarı olsun ve şunu tanımlayalım:
$$ F \colon X \times B \to N , \qquad F(x, \mathbf{s}) = \rho\bigl( f(x) + \eta(x) \mathbf{s} \bigr) . $$ {#eq:trnv-family}
O zaman $F(x, \mathbf{0}) = f(x)$ olur. $x$'i sabit tutalım. $\mathbf{s} \mapsto F(x, \mathbf{s})$ dönüşümü bir batırmadır, çünkü bir benzerlik dönüşümünün ardından $\rho$ uygulanarak elde edilir. Böylece $F$ ve $\partial F$ batırmadır ve $N$'nin her altmanifolduna transversaldir.

::: theorem thm:trnv-homotopy (Transversallik için homotopi teoremi) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$f \colon X \to N$ pürüzsüz olsun ve $Z_1, Z_2, \dots$, $N$'nin sonlu ya da sayılabilir sayıda altmanifoldu olsun. $\delta \colon X \to (0, \infty)$ sürekli olsun. Öyle bir pürüzsüz $g \colon X \to N$ dönüşümü vardır ki $g$, $|H(x, t) - f(x)| < \delta(x)$ koşulunu sağlayan bir $H$ homotopisiyle $f$'ye pürüzsüz homotoptur ve $g$ ile $\partial g$ her $Z_i$'ye transversaldir.
:::

::: proof
@thm:trnv-parametric gereğince $F(\cdot, \mathbf{s})$ ve $\partial F(\cdot, \mathbf{s})$ dönüşümleri, hemen her $\mathbf{s} \in B$ için her $Z_i$'ye transversaldir. Böyle bir $\mathbf{s}$ seçelim. @lem:pou-step ile verilen $h$ adımını kullanarak $g = F(\cdot, \mathbf{s})$ ve $H(x, t) = F(x, h(t) \mathbf{s})$ alalım.
:::

Sürekli bir $f$, önce @thm:trnv-whitney-approximation ile pürüzsüz hâle getirilir. $Z_i$ altmanifoldlarının kapalı olması gerekmez ve bunlar birbiriyle kesişebilir.

## İyi olanı korumak

Birçok ispatta bir dönüşüm kapalı bir $C$ kümesi üzerinde, sık sık da sınır üzerinde, zaten iyidir ve orada değişmemelidir. Önce dönüşümün $C$ yakınında iyi olduğunu bilmemiz gerekir.

::: lemma lem:trnv-open-points (İyi noktalar açık bir küme oluşturur) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$Z \subseteq N$, kapalı bir alt küme olan bir altmanifold olsun ve $f \colon X \to N$ pürüzsüz olsun. $X$'in, $f$'nin $Z$'ye transversal olduğu noktalarının kümesi $X$'te açıktır. $\partial X$'in, $\partial f$'nin $Z$'ye transversal olduğu noktalarının kümesi $\partial X$'te açıktır.
:::

::: proof
$f$, $x$ noktasında $Z$'ye transversal olsun. $f(x) \notin Z$ ise $f$, $x$ yakınında $Z$ ile kesişmez, çünkü $Z$ kapalıdır. $f(x) \in Z$ ise @thm:trnv-preimage-boundary ispatındaki gibi, $Z \cap V = \Phi^{-1}(\mathbf{0})$ olan bir $\Phi \colon V \to \mathbb{R}^k$ batırması alalım. Orada $f$, $f^{-1}(Z \cap V)$ kümesinin bir $x'$ noktasında $Z$'ye ancak ve ancak $d(\Phi \circ f)_{x'}$'nün rankı $k$ ise transversaldir. Örten bir doğrusal dönüşüm küçük bir değişiklikten sonra da örten kalır, bu yüzden bu, $x$ yakınındaki bütün $x'$ noktaları için geçerlidir. $\partial f$ için olan iddia, $\partial X$ manifoldu için aynı iddiadır.
:::

::: theorem thm:trnv-extension (Transversallik için genişleme teoremi) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$Z \subseteq N$, kapalı bir alt küme olan bir altmanifold olsun, $C \subseteq X$ kapalı olsun ve $f \colon X \to N$ pürüzsüz olsun. $f$'nin $C$'nin noktalarında, $\partial f$'nin de $C \cap \partial X$'in noktalarında $Z$'ye transversal olduğunu varsayalım. $\delta \colon X \to (0, \infty)$ sürekli olsun. Öyle bir pürüzsüz $g \colon X \to N$ ve $f$'den $g$'ye $|H(x, t) - f(x)| < \delta(x)$ koşulunu sağlayan öyle bir pürüzsüz $H$ homotopisi vardır ki şunlar geçerlidir:

1. $g \pitchfork Z$ ve $\partial g \pitchfork Z$;
2. bütün $t$'ler ve $C$'nin bir komşuluğundaki bütün $x$'ler için $H(x, t) = f(x)$ olur, dolayısıyla orada $g = f$ olur.
:::

@fig:trnv-extension yöntemi bir aralık üzerinde gösteriyor: itme, $C$ yakınında kapatılır.

::: figure fig:trnv-extension {fig=g9-trnv-extension width=1.0}
Bir $X$ aralığı üzerinde bir $f$ fonksiyonu ve $Z = \{0\}$. (a) $C$ üzerinde grafik $0$ seviyesini bir açıyla keser. $C$ dışında bu seviyeye bir noktada değer. (b) $\gamma$ çarpanı $C$ yakınında $0$, $C$'den belli bir uzaklıkta $1$'dir. (c) $g = f + s\gamma^2$ fonksiyonu $C$ yakınında $f$'ye eşittir ve her yerde $Z$'ye transversaldir. Kesikli eğri $f$'nin grafiğidir.
:::

::: proof
@lem:trnv-open-points gereğince, $f$'nin $Z$'ye transversal olduğu noktaların $T$ kümesi açıktır. $\partial X$'in, $\partial f$'nin transversal olmadığı noktalarının $L$ kümesi $\partial X$'te kapalıdır, dolayısıyla $X$'te de kapalıdır. Buna göre $O = T \setminus L$ açıktır ve $C \subseteq O$ olur. $C$'nin bir komşuluğunda $0$, kapalı $X \setminus O$ kümesi üzerinde $1$ olan pürüzsüz bir $\gamma \colon X \to [0, 1]$ seçelim. @eq:trnv-family ile verilen $F$'yi kullanarak şunu tanımlayalım:
$$ G(x, \mathbf{s}) = F(x, \gamma(x)^2 \mathbf{s}) . $$ {#eq:trnv-family-fixed}
$G$ ve $\partial G$'nin $X \times B$ üzerinde $Z$'ye transversal olduğunu gösterelim. $\gamma(x) \neq 0$ ise $\mathbf{s} \mapsto G(x, \mathbf{s})$ bir batırmadır, bu yüzden $G$ ve $\partial G$, $(x, \mathbf{s})$ noktasında her altmanifolda transversaldir. $\gamma(x) = 0$ ise $\gamma^2$'nin $x$ noktasındaki türevi $0$'dır, bu yüzden $(x, \mathbf{s})$ noktasında $dG$, $(v, \mathbf{w})$'yi $df_x(v)$'ye gönderir. Böyle bir $x$, $O$ içindedir. Dolayısıyla $f$, $x$ noktasında $Z$'ye transversaldir; $x \in \partial X$ ise $\partial f$ de öyledir. Buna göre $G$ ve ikinci durumda $\partial G$, $(x, \mathbf{s})$ noktasında $Z$'ye transversaldir.

@thm:trnv-parametric gereğince bir $\mathbf{s} \in B$, $g \pitchfork Z$ ve $\partial g \pitchfork Z$ olan bir $g = G(\cdot, \mathbf{s})$ verir. Homotopi $H(x, t) = G(x, h(t) \mathbf{s})$ ile verilir. $\gamma = 0$ olan yerde homotopi sabittir.
:::

::: corollary cor:trnv-fixed-boundary (Sınır sabit kalır) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$Z \subseteq N$, kapalı bir alt küme olan bir altmanifold olsun ve $f \colon X \to N$, $\partial f \pitchfork Z$ olan pürüzsüz bir dönüşüm olsun. O zaman $f$, $g \pitchfork Z$ olan bir $g$ dönüşümüne, $\partial X$ yakınında sabit olan bir homotopiyle pürüzsüz homotoptur.
:::

::: proof
$\partial X$'in bir noktasında $f$ dönüşümü $Z$'ye transversaldir, çünkü $\partial f$ transversaldir. Dolayısıyla @thm:trnv-extension, $C = \partial X$ ile uygulanır.
:::

::: example ex:trnv-not-closed ($Z$ neden kapalı olmalıdır)
$f(x) = e^{-1/x^2} \sin(1/x)$ fonksiyonu, $f(0) = 0$ alınırsa, $\mathbb{R}$ üzerinde pürüzsüzdür. $0$'a istediğimiz kadar yakın noktalarda pozitif değerli yerel maksimumları vardır ve bunların değerleri $0$'a yakınsar. $Z \subset \mathbb{R}$ bu değerlerin kümesi olsun. Bu kümenin biricik yığılma noktası olan $0$, $Z$'de değildir. Bu yüzden $Z$, boyutu $0$ olan bir altmanifolddur ama kapalı değildir. $C = \{0\}$ olsun. $f(0) \notin Z$ olduğundan $f$ dönüşümü $C$'nin noktalarında $Z$'ye transversaldir. Ama $f$, $0$'a istediğimiz kadar yakın noktalarda $Z$'ye transversal değildir. Dolayısıyla $C$ yakınında $f$ ile aynı olan hiçbir dönüşüm $Z$'ye transversal değildir. Bu kısmın ilk teoremi yine de uygulanır: $f$'ye yakın bir dönüşüm $Z$'ye transversaldir ve $0$'a istediğimiz kadar yakın noktalarda $f$'den farklıdır.
:::

::: pitfall pit:trnv-homotopy-members (Transversal bir homotopi kötü dönüşümlerden geçebilir)
Bir $H$ homotopisi, bir $H(\cdot, t)$ dönüşümü $Z$'ye transversal olmasa bile, $X \times [0, 1]$ üzerinde bir dönüşüm olarak $Z$'ye transversal olabilir. $\mathbb{R}$ üzerinde $H(x, t) = x^2 - \tfrac12 + t$ ve $Z = \{0\}$ alın. $t$'ye göre türev $1$'dir, bu yüzden $H \pitchfork Z$ olur. Ama $H(x, \tfrac12) = x^2$, $Z$'ye transversal değildir. Bu, @fig:trnv-opening içindeki, parabolün tepe noktasından geçerek hareket eden doğrudur. Noktaların sayısı böyle bir homotopi boyunca değişebilir; burada $2$'den $0$'a iner.
:::

::: check chk:trnv-theorem
1. $f \colon S^1 \to N$ pürüzsüz olsun ve $Z \subset N$'nin koboyutu $2$ olsun. @thm:trnv-homotopy ne verir?
2. @thm:trnv-extension ispatı neden $\gamma$ yerine $\gamma^2$ kullanır?
3. $f, g \colon M \to N$, her ikisi de $Z$'ye transversal olan ve birbirine homotop olan pürüzsüz dönüşümler olsun ve $Z$ kapalı olsun. $M \times [0, 1]$ üzerinde bir dönüşüm olarak $Z$'ye transversal olan bir homotopi bulun.
:::
