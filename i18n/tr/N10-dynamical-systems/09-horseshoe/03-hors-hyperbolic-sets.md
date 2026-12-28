---
title: Hiperbolik kümeler
source: content/N10-dynamical-systems/09-horseshoe/03-hors-hyperbolic-sets.md
source_hash: "3f168aec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hiperbolik bir sabit noktanın kararlı ve kararsız bir yönü vardır (@def:hgr-hyperbolic-fixed-point). At nalının $\Lambda$ kümesinin her noktasında böyle yönler vardır ve bunlar bütün noktalarda aynıdır: türev düşey vektörleri üçte birine daraltır, yatay vektörleri $3$ katına uzatır. Bu kısım fikri bir değişmez küme için kesin hâle getirir, koniler ile bir test verir ve testi at nalına ve kedi dönüşümüne uygular.

## Tanım

$f$, $\mathbb{R}^n$ içindeki açık bir $U$ kümesinden açık bir küme üzerine bir difeomorfizma olsun, ya da türevi bir yükseltmenin türevi olan bir $T^2$ simit difeomorfizması olsun (@def:sst-cat-map). Her $n \in \mathbb{Z}$ için $Df^n(p)$, $f^n$'nin $p$'deki türevi olsun. Böylece $Df^{-n}(p)$, $f^{-n}$'nin $p$'deki türevidir.

::: definition def:hors-hyperbolic-set (Hiperbolik küme)
$f(\Lambda) = \Lambda$ olan kompakt bir $\Lambda \subset U$ kümesi verilsin. $C \ge 1$ ve $0 < \lambda < 1$ sabitleri ve her $p \in \Lambda$ için aşağıdakileri sağlayan bir $\mathbb{R}^n = E^s_p \oplus E^u_p$ ayrışımı varsa $\Lambda$ kümesine $f$'nin bir **hiperbolik küme**si (hyperbolic set) denir:

1. $Df(p) E^s_p = E^s_{f(p)}$ ve $Df(p) E^u_p = E^u_{f(p)}$,
2. $v \in E^s_p$ ve $n \ge 0$ için $\lVert Df^n(p) v \rVert \le C \lambda^n \lVert v \rVert$,
3. $v \in E^u_p$ ve $n \ge 0$ için $\lVert Df^{-n}(p) v \rVert \le C \lambda^n \lVert v \rVert$.
:::

@thm:hgr-adapted-norm gereğince hiperbolik bir $p$ sabit noktası $\{ p \}$ hiperbolik kümesini verir. Bir dönüşümün hiperbolik periyodik noktasının yörüngesi de (@def:hgr-hyperbolic-fixed-point) aynı biçimde bir hiperbolik kümedir. $C$ sabiti norma bağlıdır. Koşul norma bağlı değildir, çünkü $\mathbb{R}^n$ üzerindeki bütün normlar denktir.

At nalında $\Lambda$'nın her noktasındaki türev, elemanları $\pm 3$ ve $\pm \frac13$ olan köşegen matristir. Kısım 9.1'deki pürüzsüz bükümle $f$, $\Lambda$'nın yakınında, $V_0$ ve $V_1$'in komşuluklarında @eq:hors-map eşitliğindeki afin formüllerle verilen bir difeomorfizmadır. Böylece $\Lambda$ bir hiperbolik kümedir: $E^u_p$ yatay, $E^s_p$ düşey, $C = 1$ ve $\lambda = \frac13$'tür.

::: theorem thm:hors-hyperbolic (Hiperbolik kümenin ayrışımı)
$\Lambda$, $f$'nin bir hiperbolik kümesi olsun.

1. Her $p \in \Lambda$ için $E^s_p$, $n \to \infty$ iken $Df^n(p) v$'nin sınırlı kaldığı $v$ vektörlerinin kümesidir. $E^u_p$ ise $Df^{-n}(p) v$'nin sınırlı kaldığı vektörlerin kümesidir. Özel olarak ayrışım tektir.
2. $E^s_p$ ve $E^u_p$ alt uzayları $p \in \Lambda$ noktasına sürekli olarak bağlıdır.
3. Öyle bir $K$ sabiti vardır ki $v = v_s + v_u$, $v_s \in E^s_p$, $v_u \in E^u_p$ ve $p \in \Lambda$ olduğunda her zaman $\lVert v_s \rVert \le K \lVert v \rVert$ ve $\lVert v_u \rVert \le K \lVert v \rVert$ olur.
:::

::: proof
1. $v = v_s + v_u$ yazın. O zaman $Df^n(p) v_s \to 0$. $u_n = Df^n(p) v_u$ vektörü $E^u_{f^n(p)}$ içindedir ve $Df^{-n}(f^n(p)) u_n = v_u$ olduğundan $\lVert u_n \rVert \ge C^{-1} \lambda^{-n} \lVert v_u \rVert$ olur. Demek ki $Df^n(p) v$ ancak ve ancak $v_u = 0$ ise sınırlı kalır. $E^u_p$ için iddia, $f^{-1}$ ile aynı biçimde gösterilir.

2. İki alt uzayın uzaklığını, üzerlerine ortogonal izdüşümlerin farkının normuyla ölçün. O zaman her boyuttaki alt uzaylar kompakt bir uzay oluşturur. $\Lambda$ içinde $p_k \to p$ olsun. Bir alt diziye geçince $E^s_{p_k}$'nın boyutları sabit bir $d$ olur ve $E^s_{p_k}$, $d$ boyutlu bir $E$ alt uzayına yakınsar. Her $v \in E$, $v_k \in E^s_{p_k}$ vektörlerinin limitidir ve sabit bir $m \ge 0$ için
$$ \lVert Df^m(p) v \rVert = \lim_k \lVert Df^m(p_k) v_k \rVert \le C \lambda^m \lVert v \rVert , $$
çünkü $Df^m$ süreklidir. 1. madde gereğince $E \subset E^s_p$ olur. Aynı biçimde $E^u_{p_k}$'nın, $E^u_p$ içinde $n - d$ boyutlu bir $E'$ limiti vardır. $\dim E^s_p + \dim E^u_p = n$ olduğundan iki içerme de eşitliktir. Her alt dizinin bu limitlere sahip bir alt dizisi vardır, bu yüzden $E^s_{p_k} \to E^s_p$ ve $E^u_{p_k} \to E^u_p$.

3. $P_p$, $E^u_p$ boyunca $E^s_p$ üzerine izdüşüm olsun. $E^s_{p_k}$ ve $E^u_{p_k}$ için, $E^s_p$ ve $E^u_p$ tabanlarına yakınsayan tabanlar alın. Bu sütunlardan oluşan matris tersinir bir matrise yakınsar, bu yüzden tersi de yakınsar ve $P_{p_k} \to P_p$ olur. Böylece $p \mapsto \lVert P_p \rVert$, kompakt $\Lambda$ kümesinde süreklidir ve bir $K_0$ sınırı vardır. $v_u = v - P_p v$ olduğundan $K = K_0 + 1$ alın.
:::

Teoremin 3. maddesi, $E^s_p$ ile $E^u_p$ arasındaki açının $0$'dan uzak kaldığını söyler. O olmasaydı, birbirine çok yakın iki yön, türevin zıt biçimlerde işlediği vektörler taşıyabilirdi.

## Koni testi

Ayrışımları doğrudan bulmak zordur ama değişmez konileri (@def:stm-cone) kontrol etmek çoğu zaman kolaydır. Düzlemde $\lVert v \rVert = \max(\lvert v_1 \rvert, \lvert v_2 \rvert)$ normuyla $C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$ ve $C^s = \{ \lvert v_1 \rvert \le \lvert v_2 \rvert \}$ konilerini alın.

::: proposition prop:hors-cones (Koni testi)
$\Lambda \subset U \subset \mathbb{R}^2$ kompakt olsun, $f(\Lambda) = \Lambda$ olsun ve $\mu > 1$ olsun. Her $p \in \Lambda$ için şunların sağlandığını varsayın:

- (U) $v \in C^u$ ve $w = Df(p) v$ ise $w \in C^u$ ve $\lvert w_1 \rvert \ge \mu \lvert v_1 \rvert$;
- (S) $v \in C^s$ ve $w = Df^{-1}(p) v$ ise $w \in C^s$ ve $\lvert w_2 \rvert \ge \mu \lvert v_2 \rvert$.

O zaman $\Lambda$ bir hiperbolik kümedir; maksimum normunda $C = 1$ ve $\lambda = 1/\mu$'dür, ayrıca $E^u_p \subset C^u$ ve $E^s_p \subset C^s$.
:::

::: proof
$p \in \Lambda$ ve $n \ge 0$ için $K_n(p) = Df^n(f^{-n}(p))\, C^u$ olsun. $f^{-n-1}(p)$ noktasındaki (U) koşulu $K_{n+1}(p) \subset K_n(p)$ verir ve $K_0(p) = C^u$'dur. Her $K_n(p)$, $0$'dan geçen doğruların kapalı bir birleşimidir ve $C^u$ içindeki böyle her doğru $\{ v_1 = 1 \}$ doğrusunu tek bir noktada keser. Bu yüzden $K_n(p) \cap \{ v_1 = 1 \}$ kümeleri kompakttır, boş değildir ve iç içedir. Dolayısıyla $E^u_p = \bigcap_n K_n(p)$ bir doğru içerir.

$v \in E^u_p$ olsun. Her $n$ için $Df^{-n}(p) v$ vektörü $C^u$ içindedir ve (U)'nun $n$ kez uygulanması $\lvert v_1 \rvert \ge \mu^n \lvert (Df^{-n}(p) v)_1 \rvert$ verir. $C^u$ içinde norm birinci koordinattır, bu yüzden
$$ \lVert Df^{-n}(p) v \rVert \le \mu^{-n} \lVert v \rVert \qquad (v \in E^u_p , \ n \ge 0) . $$ {#eq:hors-cone-bound}
$E^u_p$ iki bağımsız vektör içerseydi, @eq:hors-cone-bound eşitsizliği ve doğrusallık her $w \in \mathbb{R}^2$ için, özellikle $e_2 = (0, 1)$ için $Df^{-n}(p) w \to 0$ verirdi. Ama $e_2 \in C^s$ ve (S) gereğince $\lVert Df^{-n}(p) e_2 \rVert \ge \mu^n$. Demek ki $E^u_p$ bir doğrudur. $Df(p) K_n(p) = K_{n+1}(f(p))$ ve $Df(p)$ birebir örten olduğundan $Df(p) E^u_p = E^u_{f(p)}$.

Aynı akıl yürütme $f^{-1}$, (S) ve $C^s$ ile, $Df(p) E^s_p = E^s_{f(p)}$ olan ve $v \in E^s_p$ için $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$ sağlayan bir $E^s_p \subset C^s$ doğrusu verir (@exr:hors-cones). İki doğru farklıdır, çünkü ikisinde de olan bir vektör $Df^{-n}(p)$ altında hem küçülür hem büyürdü. Böylece $\mathbb{R}^2 = E^s_p \oplus E^u_p$.
:::

At nalı testi $\mu = 3$ ile geçer. Kısım 9.5 testi Hénon dönüşümüne uygular. Orada türev noktadan noktaya değişir ve hiçbir ayrışım açıkça yazılamaz.

## Anosov difeomorfizmaları

::: definition def:hors-anosov (Anosov difeomorfizması)
$T^2$ simidinin ya da herhangi bir kompakt manifoldun bir $f$ difeomorfizması için bütün uzay $f$'nin bir hiperbolik kümesi ise $f$'ye **Anosov difeomorfizması** (Anosov diffeomorphism) denir.
:::

::: proposition prop:hors-cat-anosov (Kedi dönüşümü Anosov'dur)
Kedi dönüşümü $T^2$'nin bir Anosov difeomorfizmasıdır. Öklid normunda $C = 1$ ve $\lambda = (3 - \sqrt5)/2 = 0.382$ alınabilir; $E^u_p$ ve $E^s_p$ her $p$ noktasında $A$'nın özdoğrularıdır.
:::

::: proof
Kedi dönüşümünün türevi her noktada $A$'dır. $S = (\sqrt5 - 1)/2 = 0.618$ olsun, böylece $S^2 + S = 1$. O zaman $e_u = (1, S)$ için $A e_u = (2 + S, 1 + S) = \lambda^{-1} e_u$ olur, çünkü $\lambda^{-1} = 2 + S$ ve $(2 + S) S = 1 + S$. $e_s = (1, -1/S)$ vektörü de aynı biçimde $A e_s = \lambda e_s$ sağlar. Her $p$ için $E^u_p = \mathbb{R} e_u$ ve $E^s_p = \mathbb{R} e_s$ alın. Bunlar değişmezdir, $A$, $E^s_p$ vektörlerini $\lambda$ ile çarpar ve $A^{-1}$, $E^u_p$ vektörlerini $\lambda$ ile çarpar. Böylece koşullar $C = 1$ ile sağlanır.
:::

$A$ matrisi simetriktir, bu yüzden $e_u$ ve $e_s$ ortogonaldir. @fig:hors-cat içindeki (a) paneli bunu gösterir. (b) paneli @prop:hors-cones içindeki koni mekanizmasını iş başında gösterir: $A$, $\{ v_1, v_2 \ge 0 \}$ kadranını kendi içine, $(2, 1)$ ile $(1, 1)$ arasındaki koninin üzerine taşır. $A^2$ ise onu $(5, 3)$ ile $(3, 2)$ arasındaki koninin üzerine taşır. İç içe koniler, eğimi $S$ olan ve $\frac35$ ile $\frac23$ eğimleri arasında kalan $e_u$ doğrusuna doğru daralır.

::: figure fig:hors-cat {fig=n10-hors-cat panels=2 width=1.0}
Kedi dönüşümü Anosov'dur. (a) Simidin noktalarında kararsız $e_u$ yönü ve kararlı $e_s$ yönü. Bunlar her noktada aynıdır. (b) $C$ kadranı ile $AC$ ve $A^2 C$ görüntüleri. Bunlar kesikli çizgiyle gösterilen kararsız doğruya doğru daralır.
:::

Anosov, her Anosov difeomorfizmasının yapısal kararlı olduğunu ispatladı [@anosov1967]. Kedi dönüşümü için bu, @thm:sst-cat-map ile verilen teoremdir ve onun ispatı yalnızca $A$'nın hiperbolikliğini kullanmıştı. Genel ispat [@katok1995, Bölüm 18] içindedir. Kısım 9.4, bütün uzay olmayan bir hiperbolik küme için bundan neyin kaldığını gösterir.

::: check chk:hors-hyperbolic-sets
1. $\{ (0, 0) \}$ kümesinin at nalının bir hiperbolik kümesi olduğunu kontrol edin ve $E^s$, $E^u$, $C$ ile $\lambda$ değerlerini verin.
2. $(x, y) \mapsto (2x, y)$ doğrusal dönüşümü $\{ 0 \} \times [0, 1]$ doğru parçasının her noktasını sabit bırakır. Bu doğru parçası bir hiperbolik küme midir? Hangi koşul sağlanmaz?
3. $A$'nın $(2, 1)$ ile $(1, 1)$ arasındaki koniyi $(5, 3)$ ile $(3, 2)$ arasındaki koninin üzerine taşıdığını gösterin.
:::
