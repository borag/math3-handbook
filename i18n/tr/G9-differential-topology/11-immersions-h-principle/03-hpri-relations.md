---
title: Bağıntılar ve biçimsel çözümler
source: content/G9-differential-topology/11-immersions-h-principle/03-hpri-relations.md
source_hash: "48f97171"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Daldırma olmak, bir dönüşümün birinci türevleri üzerine bir koşuldur. Bu türden başka koşullar hakkında ne söyleyebiliriz? Bu kısım bu koşulları ortak bir dille ifade eder ve biçimsel çözümlerden gerçek çözümlere geçiş adımının bazen işe yaradığını, bazen de başarısız olduğunu gösterir.

## Jetlerin bir kümesi olarak koşul

$J^1(M, N)$ uzayının bir noktası, $x \in M$, $y \in N$ ve bir $L \colon T_xM \to T_yN$ doğrusal dönüşümü ile verilen bir $(x, y, L)$ üçlüsüdür (@def:trnv-jet). Pürüzsüz bir $f \colon M \to N$ dönüşümü $j^1f(x) = (x, f(x), df_x)$ noktalarını verir.

::: definition def:hpri-relation (Birinci mertebeden bağıntılar) {lean="none: Mathlib has no manifold of jets, so it has no relations as sets of jets"}
$M$'den $N$'ye dönüşümler için birinci mertebeden bir **kısmi diferansiyel bağıntı** (partial differential relation), bir $\mathcal{R} \subseteq J^1(M, N)$ alt kümesidir. $\mathcal{R}$'nin bir *çözümü*, bütün $x \in M$ için $j^1f(x) \in \mathcal{R}$ olan pürüzsüz bir $f$ dönüşümüdür.

$\mathcal{R}$'nin bir *biçimsel çözümü*, pürüzsüz bir $f \colon M \to N$ dönüşümü ile $f$ üzerinde pürüzsüz bir $A \colon TM \to TN$ demet homomorfizmasından oluşan ve bütün $x \in M$ için $(x, f(x), A_x) \in \mathcal{R}$ koşulunu sağlayan bir $F = (f, A)$ ikilisidir. $f$'ye $F$'nin *taban dönüşümü* deriz. $A_x = df_x$ ise $F$ ikilisi $x$'te *holonomdur*. Bir *biçimsel çözümler homotopisi*, $(x, t)$'ye pürüzsüz biçimde bağlı olan bir $(f_t, A_t)$ biçimsel çözümler ailesidir.
:::

Her noktada holonom olan bir biçimsel çözüm, bir çözümle aynı şeydir. $\mathcal{R}$, $J^1(M, N)$'nin açık bir alt kümesi ise bağıntı *açıktır*.

Bazı bağıntıların adları vardır. Daldırmaların $\mathcal{R}_{\mathrm{imm}}$ bağıntısında $L$ dönüşümü birebirdir ve bu bağıntının biçimsel çözümleri biçimsel daldırmalardır. Batırmalarda $L$ örtendir. Kritik noktası olmayan $f \colon M \to \mathbb{R}$ fonksiyonlarında $L \neq 0$ olur. Bu üç bağıntı açıktır. $M$ ve $N$ üzerinde [[riemannian-metric|Riemann metrikleri]] varsa, bütün $v \neq 0$ için $|L(v)| < |v|$ koşulu da açıktır ve çözümleri *kısa* dönüşümlerdir. $|L(v)| = |v|$ koşulu açık değildir. Çözümleri, her eğrinin uzunluğunu koruyan dönüşümlerdir.

::: definition def:hpri-h-principle (h-ilkesi) {lean="none: Mathlib has no jets and no statement on homotopies of formal solutions"}
$\mathcal{R}$'nin her biçimsel çözümü, biçimsel çözümlerin bir homotopisiyle holonom bir biçimsel çözüme birleştirilebiliyorsa, $\mathcal{R}$ bağıntısı **h-ilkesi**ni (h-principle) sağlar.

- Her $(f, A)$ biçimsel çözümü ve her sürekli $\delta \colon M \to (0, \infty)$ için böyle bir homotopinin $f_t$ taban dönüşümleri $|f_t(x) - f(x)| < \delta(x)$ olacak şekilde seçilebiliyorsa, ilke *taban dönüşümünün yakınında* geçerlidir. Burada $N$, bir $\mathbb{R}^K$'nin altmanifoldudur ve alt küme olarak kapalıdır.
- Kapalı bir $C \subseteq M$ kümesinin bir komşuluğunun bütün noktalarında holonom olan her biçimsel çözüm için homotopi $C$ yakınında sabit seçilebiliyorsa, ilke *kapalı kümelere göre bağıl olarak* geçerlidir.
- Her $P$ manifoldu için şu doğruysa, ilke *parametrelerle* geçerlidir. $F_p$, $p \in P$, $(p, x)$'e göre pürüzsüz olan bir biçimsel çözümler ailesi olsun. O zaman $F_{p,0} = F_p$'den holonom $F_{p,1}$'e giden ve $(p, x, t)$'ye göre pürüzsüz olan $F_{p,t}$ homotopileri vardır. Bağıl biçimde $C$, $P \times M$'nin kapalı bir alt kümesidir.
:::

h harfi homotopi sözcüğünün yerine geçer. İlke, türevler hakkındaki bir soruyu sürekli dönüşümler hakkındaki bir soruya indirger. $P = \mathbb{R}$ parametreleri için ilke, @sec:hpri-immersions kısmında gösterildiği gibi, iki çözümün ne zaman çözümler içinden birleştirilebileceğini söyler.

## İlkenin geçerli olduğu iki bağıntı

::: example ex:hpri-line (Doğru üzerinde $f' \neq 0$ olan fonksiyonlar)
Bir biçimsel çözüm, $\mathbb{R}$ üzerinde pürüzsüz fonksiyonlardan oluşan bir $(f, a)$ ikilisidir; burada $a$'nın sıfırı yoktur. $g(x) = f(0) + \int_0^x a(s) \, ds$ olsun. O zaman $g' = a$ olur, dolayısıyla $(g, a)$ holonomdur. $\bigl( (1 - t) f + t g, \ a \bigr)$ homotopisi $(f, a)$'yı ona birleştirir. Demek ki h-ilkesi geçerlidir. Formül parametrelerle de işe yarar. Ama ilke taban dönüşümünün yakınında geçerli değildir. $f(x) = x^2$ ve $a = 1$ alın. Her çözüm monotondur, bu yüzden hiçbir çözüm $f$'ye $1$ uzaklığından yakın kalmaz.
:::

::: example ex:hpri-circle-plane (Çemberin düzleme daldırmaları)
$S^1$'in $\mathbb{C}$'ye bir biçimsel daldırması, $S^1 \to \mathbb{C}$ pürüzsüz fonksiyonlarından oluşan bir $(f, a)$ ikilisidir; burada $a$'nın sıfırı yoktur. $k$, $a/|a|$ ilmeğinin derecesi olsun. $\operatorname{tn}(c) = k$ olan regüler bir kapalı $c$ eğrisi alın (@ex:hpri-turning). Her ikisi de bir periyot boyunca $2\pi k$ kadar artan açılarla $a = |a| e^{i\alpha}$ ve $c' = |c'| e^{iu}$ yazın. O zaman $(1 - t)\alpha + tu$ da $2\pi k$ kadar artar. Dolayısıyla
$$ f_t = (1 - t) f + t c, \qquad a_t = |a|^{1 - t} |c'|^t e^{i((1 - t)\alpha + tu)} $$
ifadesi, $(f, a)$'dan holonom $(c, c')$ ikilisine giden bir biçimsel daldırmalar homotopisidir. h-ilkesi geçerlidir.

Aynı formül ve @lem:fgrp-degree-homotopy gereğince, $(f_0, a_0)$ ve $(f_1, a_1)$ biçimsel daldırmaları ancak ve ancak iki derece eşit ise homotoptur. Demek ki @thm:hpri-whitney-graustein şunu söyler: çemberin düzleme iki daldırması, ancak ve ancak diferansiyelleri biçimsel daldırmalar olarak homotop ise düzenli homotoptur.
:::

## İlkenin başarısız olduğu bir bağıntı

::: example ex:hpri-circle-functions (Çember üzerinde $f' \neq 0$ olan fonksiyonlar)
$M = S^1$ ve $N = \mathbb{R}$ olsun, bağıntı da $f' \neq 0$ olsun. Sabit fonksiyonlardan oluşan $(0, 1)$ ikilisi bir biçimsel çözümdür. Ama hiçbir çözüm yoktur, çünkü çember üzerinde pürüzsüz bir fonksiyonun bir maksimumu vardır ve orada $f' = 0$ olur. h-ilkesi başarısız olur.

@ex:hpri-circle-plane ile aradaki fark, izin verilen türevlerin kümesindedir. Düzlemde bu küme $\mathbb{C} \setminus \{0\}$'dır. Bu kümedeki bir ilmeğin ortalaması $0$ olabilir ve çember üzerindeki bir fonksiyonun türevinin ortalaması $0$ olmak zorundadır. Buradaki örnekte küme $\mathbb{R} \setminus \{0\}$'dır. Bu kümedeki bir ilmek $0$'ın bir tarafında kalır, bu yüzden ortalaması $0$ değildir. Sonraki kısımlar bu gözlemi bir teoreme dönüştürür.
:::

::: pitfall pit:hpri-principle (h-ilkesi çözümlerin var olduğunu söylemez)
İlke, biçimsel çözümler varsa çözümlerin de var olduğunu söyler. Hiç biçimsel çözüm olmayabilir. $S^2$'nin $\mathbb{R}^2$'ye bir daldırması için $x$'e pürüzsüz biçimde bağlı olan $T_xS^2 \to \mathbb{R}^2$ izomorfizmaları gerekir ve böyle izomorfizmalar $TS^2$'yi aşikâr yapardı. Bu demet aşikâr değildir (@thm:vbd-ts2-nontrivial).
:::

## Sürekli biçimsel çözümler yeterlidir

Homotopiler çoğu zaman topolojiden gelir ve o zaman yalnızca süreklidirler. Açık bağıntılar için bunun bir zararı yoktur.

::: lemma lem:hpri-smoothing (Pürüzsüz biçimsel çözümler) {lean="none: Mathlib has no jets and no approximation theorem for maps into a manifold"}
$\mathcal{R} \subseteq J^1(M, N)$ açık olsun.

1. $(f, A)$, sürekli bir dönüşüm ile sürekli bir demet homomorfizmasından oluşan ve değerleri $\mathcal{R}$'de olan bir ikili olsun. Bu ikili kapalı bir $C \subseteq M$ kümesinin yakınında pürüzsüz olsun. O zaman ikili, değerleri $\mathcal{R}$'de olan sürekli ikililer içinden pürüzsüz bir biçimsel çözüme birleştirilebilir. Bu homotopi $C$ yakınında sabit ve verilen bir sürekli $\delta \colon M \to (0, \infty)$ için $|f_t - f| < \delta$ olacak şekilde seçilebilir.
2. İki biçimsel çözüm, değerleri $\mathcal{R}$'de olan sürekli bir homotopiyle birleştirilebiliyorsa, @def:hpri-relation içindeki anlamda bir biçimsel çözümler homotopisiyle de birleştirilebilir.
:::

::: proof
*Plan.* $A$'yı bir matris olarak yazarız, böylece $(f, A)$ bir manifolda giden bir dönüşüm olur. Bu dönüşüme yaklaşırız ve sonucu teğet uzaylar arasındaki dönüşümlere geri izdüşürürüz.

1. @thm:msrd-whitney gereğince $M \subseteq \mathbb{R}^k$ ve $N \subseteq \mathbb{R}^K$ kümelerini alt küme olarak kapalı altmanifoldlar olarak alabiliriz. $\pi_x$, $\mathbb{R}^k \to T_xM$ ortogonal izdüşümü, $\kappa_y$ de $\mathbb{R}^K$'den $T_yN$ üzerine ortogonal izdüşüm olsun. Bunlar $x$'e ve $y$'ye pürüzsüz biçimde bağlıdır. $E$, $\mathbb{R}^k \to \mathbb{R}^K$ doğrusal dönüşümlerinin uzayı olsun. $(f, A)$ ikilisi şu sürekli dönüşümü verir:
$$ \Psi \colon M \to N \times E, \qquad \Psi(x) = (f(x), A_x \circ \pi_x) , $$
Bu dönüşüm $C$ yakınında pürüzsüzdür. $(x, y, B) \in M \times N \times E$ için $r(x, y, B) = \bigl( x, y, \kappa_y \circ B|_{T_xM} \bigr) \in J^1(M, N)$ olsun. $r$ dönüşümü pürüzsüzdür ve $r(x, \Psi(x)) = (x, f(x), A_x)$ olur. Dolayısıyla $r^{-1}(\mathcal{R})$ açık kümesi $\Psi$'nin grafiğini içerir. $M$'nin her noktasının öyle bir $V_i$ komşuluğu ve öyle bir $c_i > 0$ sayısı vardır ki $x \in V_i$ ve $|z - \Psi(x)| < c_i$ ise $(x, z) \in r^{-1}(\mathcal{R})$ olur. Ayrıca $V_i$ üzerinde $c_i \leq \delta$ alabiliriz. @lem:trnv-small-function gereğince $\eta \leq \delta$ olan öyle bir sürekli $\eta \colon M \to (0, \infty)$ vardır ki $|z - \Psi(x)| < \eta(x)$ olan bütün $z \in N \times E$ için $(x, z) \in r^{-1}(\mathcal{R})$ olur. Şimdi @thm:trnv-whitney-approximation teoremini $\Psi$'ye, $\eta$ fonksiyonu ve kapalı $C$ kümesi ile uygulayın. Teorem, $\Psi$'den pürüzsüz bir dönüşüme giden ve $C$ yakınında sabit olan bir $\Psi_t$ homotopisi verir. $r(x, \Psi_t(x))$ jetleri $\mathcal{R}$'de yatar ve istediğimiz homotopi bunlardır.

2. $(f_t, A_t)$ sürekli homotopi olsun. @cor:trnv-smooth-homotopy içindeki gibi, onu $t \leq 1/3$ için ve $t \geq 2/3$ için sabit yaparız ve bütün $t \in \mathbb{R}$ değerlerine genişletiriz. $M \times \mathbb{R}$ manifoldunu ve $(x, y, L|_{T_xM}) \in \mathcal{R}$ koşulunu sağlayan bütün $((x, t), y, L)$ üçlülerinin $\mathcal{R}'$ bağıntısını ele alın. Bu bağıntı açıktır. $f_t(x)$ dönüşümlerinin, $T_xM$ üzerinde $A_t$ ve $t$ yönünde $0$ ile birlikte, değerleri $\mathcal{R}'$'dedir. Bunlar $t \leq 0$ ya da $t \geq 1$ olan kapalı kümenin yakınında pürüzsüzdür. Madde 1, değerleri $\mathcal{R}'$'de olan ve uçları aynı olan pürüzsüz bir ikili verir. Bu ikilinin $T_xM$ uzaylarına kısıtlamaları istediğimiz homotopidir.
:::

::: check chk:hpri-relations
1. $f \colon \mathbb{R}^2 \to \mathbb{R}$ için $\partial f / \partial x_1 > 0$ bağıntısını jetlerin bir kümesi olarak yazın. Bu bağıntı açık mıdır? h-ilkesi geçerli midir?
2. $S^2 \to \mathbb{R}$ batırmaları bağıntısının bir biçimsel çözümünü verin ya da neden hiç biçimsel çözüm olmadığını açıklayın.
3. @lem:hpri-smoothing içindeki madde 1'in hangi adımı $|L(v)| = |v|$ bağıntısı için başarısız olur?
:::
