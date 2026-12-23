---
title: "Hacim"
source: content/G8-riemannian-geometry/01-riemannian-metrics/08-rmet-volume.md
source_hash: "3449f193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yönlendirilmiş bir manifold üzerinde metrik, pozitif ortonormal tabanlar üzerindeki değeri $1$ olan $dV_g$ hacim formunu verir (@def:stk-riemannian-volume). Projektif düzlemin yönlendirmesi yoktur, dolayısıyla hacim formu da yoktur. Ama bir alanı vardır ve bir alan işaret gerektirmez.

Her $p$ noktasında şöyle olsun:
$$ |dV_g|(v_1, \dots, v_n) = \sqrt{\det \big( \langle v_i, v_j \rangle \big)} \qquad \text{şu vektörler için: } v_1, \dots, v_n \in T_pM . $$ {#eq:rmet-density}
Bu, vektörlerin gerdiği paralelyüzün hacmidir (@thm:wedge-gram-volume). Her ortonormal taban üzerinde $1$'dir ve $T_pM$'nin doğrusal bir $A$ dönüşümü onu $|\det A|$ ile çarpar; bir $n$-formda ise çarpan $\det A$'dır. $|dV_g|$ fonksiyonuna $g$'nin **Riemann yoğunluğu** (Riemannian density) denir. Yönlendirilmiş bir manifold üzerinde $dV_g$'nin mutlak değeridir ve her durumda onun için $dV_g$ yazarız. Bir haritada $|dV_g|(\partial_1, \dots, \partial_n) = \sqrt{\det(g_{ij})}$'dir.

::: proposition prop:rmet-density (Yoğunluğa göre integral alma)
$(M, g)$, bağlantılı olan ya da olmayan, yönlendirilmiş olan ya da olmayan bir Riemann manifoldu olsun. Kompakt destekli sürekli fonksiyonlar üzerinde, her $x \colon U \to \mathbb{R}^n$ haritası ve desteği $U$ içinde olan her $f$ için aşağıdaki eşitliği sağlayan tek bir $f \mapsto \int_M f \, dV_g$ doğrusal dönüşümü vardır:
$$ \int_M f \, dV_g = \int_{x(U)} \big( f \sqrt{\det(g_{ij})} \big) \circ x^{-1} \, dx^1 \cdots dx^n . $$ {#eq:rmet-density-chart}
$f \ge 0$ için integral $\ge 0$'dır. $F \colon N \to M$ bir izometri ise $\int_N (f \circ F) \, dV = \int_M f \, dV$'dir. $M$ yönlendirilmiş ve $f$ pürüzsüz ise bu, $f \, dV_g$ formunun integralidir.
:::

::: proof
*İki harita uyuşur.* $f$'nin desteği $x$ ve $y$ haritalarının tanım kümelerinin içinde olsun ve $J = \big( \frac{\partial x^i}{\partial y^j} \big)$ olsun. @eq:rmet-change gereğince $\sqrt{\det(\tilde{g}_{ij})} = |\det J| \sqrt{\det(g_{ij})}$'dir. $\mathbb{R}^n$'de değişken değiştirmede de aynı $|\det J|$ çarpanı vardır (@thm:change-of-variables). Demek ki @eq:rmet-density-chart eşitliğinin sağ tarafı iki haritada da aynıdır.

*Varlık.* $f$'nin desteği kompakt $K$ kümesi olsun. $M$'yi örten $U_\alpha$ açık kümeleri üzerinde $x_\alpha$ haritalarını ve $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$ olan bir $(\rho_\alpha)$ birimin ayrışımını alın (@thm:pou-partition-exists). $K$ üzerinde özdeş olarak $0$ olmayan yalnızca sonlu çoklukta $\rho_\alpha$ vardır. Şöyle tanımlayın:
$$ \int_M f \, dV_g = \sum_\alpha I_\alpha(\rho_\alpha f) , $$ {#eq:rmet-density-sum}
burada $I_\alpha$, @eq:rmet-density-chart eşitliğinin $x_\alpha$ haritası için sağ tarafıdır. Bu, $f$'ye göre doğrusaldır ve $f \ge 0$ için $\ge 0$'dır. $f$'nin desteği, integrali $I$ olan bir $x$ haritasının tanım kümesinin içindeyse birinci adıma göre $I_\alpha(\rho_\alpha f) = I(\rho_\alpha f)$'dir. Toplam $I(\sum_\alpha \rho_\alpha f) = I(f)$'dir ve bu, @eq:rmet-density-chart eşitliğidir.

*Teklik.* @eq:rmet-density-chart eşitliğini sağlayan bir doğrusal dönüşümün $\rho_\alpha f$ üzerindeki değeri $I_\alpha(\rho_\alpha f)$'dir, dolayısıyla $f = \sum_\alpha \rho_\alpha f$ üzerindeki değeri @eq:rmet-density-sum toplamıdır. Demek ki toplam, haritalara ve ayrışıma bağlı değildir.

*Son iki iddia.* $F$ bir izometri ve $x$, $M$'nin bir haritası ise $x \circ F$, $N$'nin, metriğin bileşenleri aynı olan bir haritasıdır. Demek ki $f \mapsto \int_N (f \circ F) \, dV$, @eq:rmet-density-chart eşitliğini sağlar ve teklik uygulanır. $M$ yönlendirilmişse $f \, dV_g$ formunun integrali @eq:stk-volume-chart gereğince @eq:rmet-density-chart eşitliğini sağlar. Negatif bir haritada hem form hem integral işaret değiştirir.
:::

Kompakt bir $M$'nin hacmi $\mathrm{vol}(M) = \int_M 1 \, dV_g$'dir. Bir açık küme ya da kompakt olmayan bir manifold için $\mathrm{vol}$, kompakt destekli, $0 \le f \le 1$ olan sürekli fonksiyonların integrallerinin supremumudur ve $\infty$ olabilir. $S^2$'deki bir çember gibi, her haritada ölçüsü sıfır olan bir küme hesaba katılmaz (@lem:stk-null-sets ile karşılaştırın).

$\pi \colon \tilde{M} \to M$ bir yerel izometri ve $k$ yapraklı bir örtü ise, destekleri düzgün örtülen haritalarda olan bir birimin ayrışımı sayesinde $\mathrm{vol}(\tilde{M}) = k \, \mathrm{vol}(M)$'dir. Demek ki $\mathrm{vol}(\mathbb{R}P^2) = \frac12 \cdot 4\pi = 2\pi$'dir. Bir hücre üzerinde integral alarak $\mathrm{vol}(\mathbb{R}^n/\Lambda) = |\det(v_1, \dots, v_n)|$ bulunur.

## Bükülmüş çarpımlar ve batırmalar

$\dim F = m$ olan bir $B \times_f F$ bükülmüş çarpımının bir çarpım haritasında $g$'nin matrisinin blokları $g_B$ ve $f^2 g_F$'dir. Demek ki determinantı $f^{2m} \det g_B \det g_F$'dir ve kompakt $F$ için
$$ dV_g = f^m \, dV_{g_B} \, dV_{g_F} , \qquad \mathrm{vol}(B \times_f F) = \mathrm{vol}(F) \int_B f^m \, dV_{g_B} $$ {#eq:rmet-warped-volume}
olur. $B$ kompakt değilse integral yine bir supremumdur. Bir dönel metrik için, merkezin çevresindeki $R$ yarıçaplı yuvarın hacmi $\mathrm{vol}(S^{n-1}) \int_0^R f(r)^{n-1} \, dr$'dir.

::: proposition prop:rmet-submersion-volume (Hacim ve batırmalar)
$\pi \colon M \to N$, kompakt manifoldlar arasında, bütün liflerinin hacmi $c$ olan bir Riemann batırması olsun. O zaman $\mathrm{vol}(M) = c \cdot \mathrm{vol}(N)$'dir.
:::

::: proof
$p \in M$'nin yakınında, $M$'nin, $\pi$'nin $(x, y) \mapsto x$ olduğu bir $(x, y)$ haritasını alın (@cor:sie-local-forms). $X_i$, $N$'nin $\partial_{x^i}$ koordinat alanının yatay yükseltmesi olsun. $M$'de $\partial_{x^i} - X_i$ düşeydir, dolayısıyla $\partial_{y^k}$'ların bir bileşimidir. Demek ki $(\partial_{x^i}, \partial_{y^k})$ tabanından $(X_i, \partial_{y^k})$ tabanına geçişin determinantı $1$'dir. $X_i$'ler $\partial_{y^k}$'lara diktir, dolayısıyla $\det(g) = (\det(h) \circ \pi) \cdot \det(g_{\text{lif}})$'tir.

Fubini teoremine göre, desteği bu haritada olan sürekli bir $f$ için
$$ \int_M f \, dV_g = \int_N \Big( \int_{\pi^{-1}(q)} f \, dV \Big) dV_h(q) . $$ {#eq:rmet-coarea}
Bir birimin ayrışımı sayesinde bu, $M$ üzerindeki her sürekli $f$ için geçerlidir. $f = 1$ için içteki integral $c$'dir.
:::

::: example ex:rmet-cpn-volume (Karmaşık projektif uzayın hacmi)
$S^{2n+1} \to \mathbb{C}P^n$'nin lifleri, uzunluğu $2\pi$ olan büyük çemberlerdir. $\mathbb{R}^{2n+2}$ içindeki birim yuvarın hacmi $\frac{\pi^{n+1}}{(n+1)!}$'dir (@thm:volume-ball) ve sınırının hacmi, kutupsal koordinatlara göre, bunun $2n + 2$ katıdır. Demek ki
$$ \mathrm{vol}(S^{2n+1}) = \frac{2\pi^{n+1}}{n!} , \qquad \mathrm{vol}(\mathbb{C}P^n) = \frac{\mathrm{vol}(S^{2n+1})}{2\pi} = \frac{\pi^n}{n!} . $$
$n = 1$ için bu, yarıçapı $\frac12$ olan kürenin alanı olan $\pi$'dir. $n = 2$ için $\mathrm{vol}(S^5) = \pi^3 = 31.0063$ ve $\mathrm{vol}(\mathbb{C}P^2) = \frac{\pi^2}{2} = 4.93480$'dir. @eq:rmet-fs-chart yoğunluğuyla $200\,000$ rastgele nokta üzerinden alınan bir toplam, $\mathbb{C}P^1$ için $3.1460$, $\mathbb{C}P^2$ için $4.9375$ verir.
:::

::: check chk:rmet-volume
1. $\mathbb{R}P^3$'ün hacmini hesaplayın.
2. $\mathbb{H}^2$ içindeki $R$ yarıçaplı diskin alanını bulun.
3. Yarı düzlemin $y \ge 1$, $0 \le x \le 1$ parçasının hacmi nedir?
:::
