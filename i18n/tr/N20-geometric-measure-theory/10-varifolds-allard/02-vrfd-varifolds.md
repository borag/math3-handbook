---
title: Varifoldlar
source: content/N20-geometric-measure-theory/10-varifolds-allard/02-vrfd-varifolds.md
source_hash: "d9a85cef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbf{G}(n, m)$, $\mathbb{R}^n$ uzayının $m$ boyutlu alt uzaylarının kümesi olsun. $S \in \mathbf{G}(n, m)$ için $P_S$, $S$ üzerine ortogonal izdüşüm olsun. $S$'yi $P_S$ matrisiyle özdeşleştiririz. $P^T = P$, $P^2 = P$ koşullarını sağlayan ve izi $m$ olan $P$ matrisleri, matrislerin kapalı ve sınırlı bir kümesini oluşturur, bu yüzden $\mathbf{G}(n, m)$ kompakt bir metrik uzaydır. $|A| = \sqrt{\operatorname{tr}(A^T A)}$ normunu kullanırız. O zaman $|P_S|^2 = m$ olur ve
$$ |P_S - P_T|^2 = 2m - 2 \operatorname{tr}(P_S P_T) = 2 \operatorname{tr}(P_S P_{T^\perp}) . $$ {#eq:vrfd-plane-distance}
Düzlemde aralarındaki açı $\beta$ olan iki doğru için bu değer $2 \sin^2 \beta$'dır.

::: definition def:vrfd-varifold (Varifold) {lean="none: Mathlib has no varifolds"}
$U$ içinde $m$ boyutlu bir **varifold**, $U \times \mathbf{G}(n, m)$ üzerinde bir $V$ Radon ölçüsüdür. Onun *ağırlığı*, $U$ üzerinde şu eşitliği sağlayan $\lVert V \rVert$ Radon ölçüsüdür:
$$ \lVert V \rVert(A) = V(A \times \mathbf{G}(n, m)) . $$ {#eq:vrfd-weight}
Her $\psi \in C_c(U \times \mathbf{G}(n, m))$ için $\int \psi \, dV_j \to \int \psi \, dV$ ise $V_j$ dizisi $V$'ye yakınsar.
:::

Bir kümenin ağırlığı, onun *kütlesidir*. $\lVert V \rVert$ ölçüsünün desteği, $U$ içinde ağırlığı taşıyan en küçük göreli kapalı kümedir. $\mathbf{G}(n, m)$ çarpanı kompakttır, bu yüzden $V_j \to V$ olduğunda zayıf yıldız anlamında $\lVert V_j \rVert \to \lVert V \rVert$ olur: $S$'ye bağlı olmayan $\psi$ fonksiyonlarını alın.

Yüzeyler varifold verir. $M \subset U$ kümesi $m$-doğrultulabilir olsun ve $\theta \colon M \to (0, \infty)$ ölçülebilir olup her kompakt $K \subset U$ için $\int_{M \cap K} \theta \, d\mathcal{H}^m < \infty$ koşulunu sağlasın. $M$ kümesinin hemen her noktada bir teğet düzlemi vardır. Bunu görmek için $M$'yi, $U$'nun kompakt alt kümelerinde bulunan ve bir $i$ için $\theta \ge \frac1i$ koşulunu sağlayan sayılabilir sayıda parçaya ayırın. Her parçanın ölçüsü sonludur ve @thm:rcfb-tangent ona uygulanır; @cor:rcfb-locality gereğince parçalar örtüştükleri yerde aynı düzlemlere sahiptir.

::: definition def:vrfd-rectifiable (Doğrultulabilir varifoldlar ve integral varifoldlar) {lean="none: Mathlib has no varifolds"}
$M$ ve $\theta$ yukarıdaki gibi olsun. Şu eşitliği sağlayan $V = \mathbf{v}(M, \theta)$ ölçüsünü alalım:
$$ \int \psi \, dV = \int_M \psi(x, T_xM) \, \theta(x) \, d\mathcal{H}^m(x) \qquad \text{şunlar için: } \psi \in C_c(U \times \mathbf{G}(n, m)) $$ {#eq:vrfd-rectifiable}
Bu ölçüye, *katlılığı* $\theta$ olan bir **doğrultulabilir varifold** (rectifiable varifold) denir. $\mathcal{H}^m$-hemen her $x \in M$ için $\theta(x)$ pozitif bir tam sayıysa bu ölçü bir *integral varifolddur*. $\theta = 1$ için $\mathbf{v}(M)$ yazarız.
:::

Ağırlık $\lVert V \rVert = \theta \, \mathcal{H}^m \llcorner M$ ölçüsüdür. Ağırlık varifoldu belirler. @thm:rcfb-tangent ve $\theta$'nın Lebesgue noktaları gereğince, @def:hcov-density ile tanımlanan $\Theta^m(\lVert V \rVert, x)$ yoğunluğu hemen her $x \in M$ noktasında $\theta(x)$'tir. Demek ki $M$, bir sıfır kümesi farkıyla, yoğunluğu pozitif olan noktaların kümesidir. Doğrultulabilir bir varifold, katlılıkları olan bir yüzeyden daha fazlasını içermez. Genel bir varifold ise daha fazlasını içerir ve limitler böyle varifoldlara götürür.

::: example ex:vrfd-zigzag (Zikzakların limiti)
$Z_k \subset \mathbb{R}^2$, @fig:vrfd-zigzag içindeki gibi, eğimleri $\pm 1$ olan ve yüksekliği $\frac{1}{2k}$ olan $k$ dişli zikzak fonksiyonunun $[0, 1]$ üzerindeki grafiği olsun. $S_+$ ve $S_-$, $0$'dan geçen ve açıları $45°$ ve $-45°$ olan doğrular olsun. $Z_k$ kümeleri $I = [0, 1] \times \{0\}$ doğru parçasına yaklaşır. Her birinin uzunluğu $\sqrt2$'dir; bunun yarısı $S_+$ yönünde, yarısı $S_-$ yönündedir. $\psi \in C_c(\mathbb{R}^2 \times \mathbf{G}(2, 1))$ için şunu elde ederiz:
$$ \int \psi \, d\mathbf{v}(Z_k) \to \int_I \sqrt2 \cdot \frac{\psi(x, S_+) + \psi(x, S_-)}{2} \, d\mathcal{H}^1(x) , $$ {#eq:vrfd-zigzag}
çünkü $\psi$ düzgün süreklidir. Demek ki $V$ limitinin ağırlığı $\sqrt2 \, \mathcal{H}^1 \llcorner I$'dır ve $V$, $I$'nın her noktasında eşit paylarla $S_+$ ve $S_-$ yönlerinin ikisine birden sahiptir. $\sqrt2$ sayısı ve iki yön zikzakları hatırlar. Limit doğrultulabilir değildir, çünkü doğrultulabilir bir varifoldun hemen her noktada yalnız bir yönü vardır, o da kümesinin teğetidir. Burada bu yön $I$'nın yönü olurdu, onun payı ise $0$'dır.
:::

::: figure fig:vrfd-zigzag {fig=n20-vrfd-zigzag width=0.95}
$2$, $4$ ve $8$ dişli, eğimleri $\pm 1$ olan üç zikzak ve limitleri. Kümeler doğru parçasına yaklaşır ama her zikzağın uzunluğu $\sqrt2$'dir. Limitte doğru parçasının her noktası her iki yönü de taşır.
:::

Bunu başka limitlerle karşılaştırın. Zikzağın fonksiyonu düzgün olarak $0$'a yakınsar ve türevinin yalnızca zayıf bir limiti vardır. Sonlu çevreli kümeler olarak, zikzakların altındaki bölgeler $I$'nın altındaki bölgeye yakınsar ve limitin çevresi $\sqrt2$ kat daha küçüktür. Bir varifold kütlenin tamamını korur. Kompakt $K \subset U$ ve açık $W \Subset U$ için @prop:hcov-weak-limits şunu verir:
$$ \limsup_j \lVert V_j \rVert(K) \le \lVert V \rVert(K) , \qquad \liminf_j \lVert V_j \rVert(W) \ge \lVert V \rVert(W) , $$ {#eq:vrfd-weights-limit}
kümenin sınırının $V$ için ağırlığı $0$ ise her iki durumda da eşitlik vardır.

::: pitfall pit:vrfd-cancel (Varifoldlar birbirini götürmez)
Bir diski, iki zıt yönlendirmeyle iki kez alın. İki akımın toplamı $0$'dır. İki varifoldun toplamı ise katlılığı $2$ olan disktir. Bu, iki katmanlı bir zar için doğru olandır. Bunun bedeli, bir varifoldun sınır operatörünün olmamasıdır. Bir varifoldun kenarını, sonraki kısımda, birinci varyasyonuyla buluruz.
:::

## Bir difeomorfizma altında görüntü

$\varphi \colon U \to U'$, $C^1$ sınıfından bir difeomorfizma olsun. Bir $x$ noktasında $S$ düzlemini $D\varphi(x) S$ düzlemine götürür ve $S$ içindeki $m$ boyutlu hacmi şu sayıyla çarpar:
$$ J_S \varphi(x) = \sqrt{\det \big( D\varphi(x) \tau_i \cdot D\varphi(x) \tau_j \big)_{i, j \le m}} , $$ {#eq:vrfd-jacobian}
burada $\tau_1, \dots, \tau_m$, $S$'nin bir ortonormal tabanıdır (@def:arco-jacobian). $\varphi_\# V$ *görüntüsü*, $U'$ içinde şu eşitliği sağlayan varifolddur:
$$ \int \psi \, d(\varphi_\# V) = \int \psi \big( \varphi(x), D\varphi(x) S \big) \, J_S \varphi(x) \, dV(x, S) . $$ {#eq:vrfd-image}

::: proposition prop:vrfd-image (Yüzeylerin görüntüleri) {lean="none: Mathlib has no varifolds"}
$V = \mathbf{v}(M, \theta)$ doğrultulabilir ise $\varphi_\# V = \mathbf{v}(\varphi(M), \theta \circ \varphi^{-1})$ olur.
:::

::: proof
$M$'yi, $U$'nun kompakt alt kümelerinde bulunan, sonlu ölçülü, sayılabilir sayıda parçaya ayırın. Her parça üzerinde $\varphi$ Lipschitz'dir ve $\mathbb{R}^n$ üzerinde bir Lipschitz dönüşümüne genişler (@thm:lipf-kirszbraun). Demek ki $\varphi(M)$ kümesi $m$-doğrultulabilirdir ve her parça üzerinde alan formülünü kullanabiliriz. @thm:rcfb-c1 gereğince $M$'yi, bir sıfır kümesi farkıyla, $C^1$ sınıfından sayılabilir sayıda $M_i$ altmanifolduyla örtebiliriz. @thm:rcfb-tangent gereğince $M$'nin teğet düzlemi hemen her $x \in M \cap M_i$ noktasında $T_xM_i$'dir. $\varphi(M_i)$ altmanifoldunun $\varphi(x)$ noktasındaki teğet düzlemi $D\varphi(x) T_xM_i$'dir. Demek ki hemen her $x \in M$ için $\varphi(M)$'nin $\varphi(x)$ noktasındaki teğet düzlemi $D\varphi(x) T_xM$'dir. $S = T_xM$ için $J_S\varphi(x)$ sayısı, @thm:rcfb-area içindeki $J^M\varphi(x)$ Jacobi determinantıdır. $\varphi$ birebir olduğundan, bu teoremin $h(x) = \theta(x) \psi(\varphi(x), D\varphi(x)T_xM)$ için ifadesi iddianın kendisidir; her iki işareti de alan bir $\psi$ fonksiyonu için pozitif ve negatif kısımlarını kullanın.
:::

$\eta_{x,r}(y) = \frac{y - x}{r}$ homotetisi için düzlemler aynı kalır ve $J_S \eta_{x,r} = r^{-m}$ olur. $(\eta_{x,r})_\# V$ varifoldları, $V$'nin $x$ noktasındaki büyütülmüş resimleridir.

::: check chk:vrfd-varifolds
1. Düzlemde birbirine dik iki doğru için $|P_S - P_T|$ değerini bulun. $m = 1$ için daha büyük bir değer mümkün müdür?
2. Zikzakların eğimleri $\pm 1$ yerine $\pm a$ olsun. Limitin kütlesi nedir?
3. $V = \mathcal{H}^1 \llcorner I \otimes \delta_S$ varifoldunun ağırlığı @ex:vrfd-zigzag içindeki $I$ doğru parçası, her noktadaki yönü ise düşey $S$ doğrusudur. Bu bir varifold mudur? Doğrultulabilir midir?
:::
