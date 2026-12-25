---
title: Birinci varyasyon
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/07-isop-first-variation.md
source_hash: "864673c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yuvar, hacmi için en küçük çevreye sahiptir. Farklı bir soru da hangi kümelerin *kritik* olduğudur: hacmi koruyan küçük bir değişiklik, çevreyi birinci mertebede değiştirmez. Bir kümeyi bir alanla hareket ettirir ve türevi buluruz.

Tersinir bir $M$ matrisi için $\operatorname{cof} M = \det M \cdot M^{-T}$ kofaktörlerin matrisi olsun. $M$, birim normali $\nu$ olan bir düzlemin küçük bir parçasını başka bir parçaya götürüyorsa, $|\operatorname{cof} M \, \nu|$ alan için çarpandır.

::: lemma lem:isop-image (Bir görüntünün çevresi)
$P(E) < \infty$ olsun. $\Phi \colon \mathbb{R}^n \to \mathbb{R}^n$, $\det D\Phi > 0$ olan ve kompakt bir kümenin dışında özdeşlik olan bir $C^1$ difeomorfizması olsun. O zaman
$$ P(\Phi(E)) = \int_{\partial^*E} |\operatorname{cof} D\Phi \; \nu_E| \, d\mathcal{H}^{n-1} . $$ {#eq:isop-image}
:::

::: proof
$Y \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ ve $|Y| \le 1$ olsun, ayrıca $Z = \det D\Phi \, (D\Phi)^{-1} (Y \circ \Phi)$ olsun. Bu alan süreklidir ve kompakt desteklidir. $\varphi \in C_c^1(\mathbb{R}^n)$ ve $\psi = \varphi \circ \Phi^{-1}$ olsun. O zaman $\nabla \varphi = D\Phi^T \, (\nabla \psi) \circ \Phi$ olur. Böylece değişken değiştirme ile (@thm:cvar-change-of-variables)
$$ \int Z \cdot \nabla \varphi \, dx = \int \big( (Y \cdot \nabla \psi) \circ \Phi \big) \det D\Phi \, dx = \int Y \cdot \nabla \psi \, dy = - \int \psi \operatorname{div} Y \, dy = - \int \varphi \, d \, dx $$
elde ederiz; burada $d = (\operatorname{div} Y) \circ \Phi \, \det D\Phi$. $\varphi = \rho_\varepsilon(x - \cdot)$ alalım. $\operatorname{div} (Z * \rho_\varepsilon) = d * \rho_\varepsilon$ olduğunu görürüz. $\varepsilon \to 0$ için $Z * \rho_\varepsilon$ alanları ve diverjansları düzgün olarak $Z$'ye ve $d$'ye yakınsar ve bütün destekler aynı kompakt kümenin içindedir. Böylece $Z * \rho_\varepsilon$ için Gauss-Green formülü limitte şunu verir:
$$ \int_{\Phi(E)} \operatorname{div} Y \, dy = \int_E d \, dx = \int_{\partial^*E} Z \cdot \nu_E \, d\mathcal{H}^{n-1} = \int_{\partial^*E} (Y \circ \Phi) \cdot (\operatorname{cof} D\Phi \; \nu_E) \, d\mathcal{H}^{n-1} . $$ {#eq:isop-moved-field}
Sol tarafın $Y$ üzerinden supremumu $P(\Phi(E))$'dir. $|\eta| \le 1$ olan her $\eta \in C_c(\mathbb{R}^n; \mathbb{R}^n)$, bu türden $Y \circ \Phi$ alanlarının düzgün limitidir: $\eta \circ \Phi^{-1}$'i yumuşatın. Böylece @eq:hcov-variation-sup gereğince sağ tarafın supremumu, $(\operatorname{cof} D\Phi \; \nu_E) \, \mathcal{H}^{n-1} \llcorner \partial^*E$ vektör ölçüsünün toplam değişimidir. Bu, @eq:isop-image eşitliğinin sağ tarafıdır.
:::

$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ için $\Phi_t(x) = x + t X(x)$ olsun. $|t| \sup \lVert DX \rVert < 1$ ise $x \mapsto y - t X(x)$ her $y$ için bir büzülme dönüşümüdür. Böylece $\Phi_t$ birebir örtendir ve @lem:isop-image içindeki varsayımları sağlar.

::: theorem thm:isop-first-variation (Çevrenin birinci varyasyonu)
$P(E) < \infty$ ve $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ olsun ve $\partial^*E$ üzerinde $\operatorname{div}_E X = \operatorname{div} X - \nu_E \cdot DX \, \nu_E$ yazalım. O zaman
$$ \frac{d}{dt} P(\Phi_t(E)) \Big|_{t=0} = \int_{\partial^*E} \operatorname{div}_E X \, d\mathcal{H}^{n-1} . $$ {#eq:isop-first-variation}
$|E| < \infty$ ise
$$ \frac{d}{dt} |\Phi_t(E)| \, \Big|_{t=0} = \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} . $$ {#eq:isop-volume-variation}
:::

::: proof
Bir $M$ matrisi için, sınırlı bir kümedeki $M$'ler için düzgün olarak, $\det(I + tM) = 1 + t \operatorname{tr} M + O(t^2)$ ve $(I + tM)^{-T} = I - t M^T + O(t^2)$ olur. Böylece $M = DX$ ile
$$ |\operatorname{cof}(I + tM) \, \nu| = \big| \nu + t (\operatorname{tr} M \; \nu - M^T \nu) + O(t^2) \big| = 1 + t (\operatorname{tr} M - \nu \cdot M \nu) + O(t^2) . $$ {#eq:isop-cofactor}
$\mathcal{H}^{n-1}(\partial^*E) = P(E)$ ölçüsü sonludur. İntegral alın ve @eq:isop-image eşitliğini kullanın. Hacim için $|\Phi_t(E)| = \int_E \det(I + t DX)$ ifadesinin türevi $\int_E \operatorname{div} X$'tir ve @cor:fper-gauss-green, @eq:isop-volume-variation eşitliğini verir.
:::

$\operatorname{div}_E X$ sayısı *teğetsel diverjans*tır. Normal yönündeki uzatmayı dışarıda bırakır; bu uzatma alanı değiştirmez.

$0 < |E| < \infty$ ve $P(E) < \infty$ olsun. $\int_{\partial^*E} \operatorname{div}_E X = 0$ eşitliği, $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ ve $\int_{\partial^*E} X \cdot \nu_E = 0$ olan bütün $X$'ler için sağlanıyorsa, $E$'ye izoperimetrik problem için *kritik* deriz.

::: corollary cor:isop-critical (Çarpan)
$0 < |E| < \infty$ ve $P(E) < \infty$ olsun.

1. $P(E) \le P(\Phi(E))$ eşitsizliğinin, $|\Phi(E)| = |E|$ ve $X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$ olan, $|X| + \lVert DX \rVert$ değeri de yeterince küçük olan bütün $\Phi = \mathrm{id} + X$ dönüşümleri için sağlandığını varsayalım. O zaman $E$ kritiktir.
2. $E$ ancak ve ancak şu koşulu sağlayan bir $\lambda$ sayısı varsa kritiktir:
$$ \int_{\partial^*E} \operatorname{div}_E X \, d\mathcal{H}^{n-1} = \lambda \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} \qquad \text{şunların hepsi için: } X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n) . $$ {#eq:isop-critical}
3. $E$ kritik ve sınırlıysa $\lambda = \frac{(n-1) P(E)}{n |E|}$ olur.
:::

::: proof
@thm:isop-inequality gereğince $P(E) > 0$ olur. Böylece $\int_{\partial^*E} Y \cdot \nu_E = 1$ olan bir $Y$ alanı vardır.

*Madde 1.* $\int_{\partial^*E} X \cdot \nu_E = 0$ olsun. $E$'nin $\mathrm{id} + sX + tY$ altındaki görüntüsünün $F(s, t)$ hacmi, $0$ yakınında $s$ ve $t$'nin bir polinomudur ve $0$'da $\partial_s F = 0$ ve $\partial_t F = 1$ olur. @thm:bder-implicit-function gereğince $t(0) = 0$, $t'(0) = 0$ ve $F(s, t(s)) = |E|$ olan bir $C^1$ fonksiyonu $t(s)$ vardır. Böylece $X_s = sX + t(s) Y$, $C^1$ normunda $sX + o(s)$'dir. $\mathrm{id} + X_s$ altındaki görüntünün çevresinin $s = 0$'daki türevi, @eq:isop-image ve @eq:isop-cofactor gereğince $\int \operatorname{div}_E X$'tir. Çevre $s = 0$ için en küçüktür, bu yüzden türev $0$'dır.

*Madde 2.* $E$ kritikse $\lambda = \int_{\partial^*E} \operatorname{div}_E Y$ olsun ve tanımı $X - \big( \int_{\partial^*E} X \cdot \nu_E \big) Y$ alanı için kullanın. Karşıtı açıktır.

*Madde 3.* $E$'nin kapanışı yakınında $X(x) = x$ alın. O zaman $\operatorname{div}_E X = n - 1$ ve $\int_{\partial^*E} x \cdot \nu_E = n |E|$ olur.
:::

## Sabit ortalama eğrilik

$E$ sınırlı ve açık olsun, sınırı da $C^2$ sınıfından olsun. O zaman dış normalin, $\partial E$'nin bir komşuluğuna $|N| = 1$ olan bir $C^1$ genişlemesi $N$ vardır. $|N|^2 = 1$ eşitliğinden bütün $w$ vektörleri için $N \cdot DN \, w = 0$ elde ederiz. Böylece $\partial E$ üzerinde $\operatorname{div} N = \operatorname{div}_E N$ olur. Bu, $\partial E$'nin asli eğriliklerinin toplamıdır. Burada ona $H$ deriz. Yarıçapı $r$ olan yuvar için $N = \frac{x}{|x|}$ alabiliriz, bu yüzden $H = \frac{n-1}{r}$ olur. $\eta \in C_c^1$ olmak üzere $X = \eta N$ için $\nabla \eta$ içeren terimler birbirini götürür ve
$$ \operatorname{div}_E (\eta N) = \eta H + \nabla \eta \cdot N - (N \cdot N)(\nabla \eta \cdot N) = \eta H . $$ {#eq:isop-curvature}
$E$ kritikse bütün $\eta$'lar için $\int_{\partial E} \eta (H - \lambda) = 0$ olur. Böylece $H = \lambda$ olur: *kritik bir kümenin sınırının ortalama eğriliği sabittir*. Fizikçiler bunu sabun köpüklerinden bilir. Bir köpüğün içindeki basınç sabittir ve zarın gerilimiyle dengededir.

Hangi kümeler kritiktir? Yarıçapları eşit ve kapanışları ayrık olan iki yuvarın birleşimi $\lambda = \frac{n-1}{r}$ ile kritiktir, ama çevresi en küçük değildir. İki teoremi ispatsız ifade ediyoruz.

- *Alexandrov*: $\mathbb{R}^n$'de sınırı bağlantılı, $C^2$ sınıfından ve sabit ortalama eğrilikli olan sınırlı, bağlantılı bir açık küme bir yuvardır [@alexandrov1962].
- *Delgadino ve Maggi*: hacmi sonlu ve çevresi sonlu olan kümeler arasında kritik kümeler, eşit yarıçaplı ayrık yuvarların sonlu birleşimleridir ve yalnızca bunlardır [@delgadinomaggi2019]. Yuvarlar birbirine değebilir.

İkinci teorem hiçbir pürüzsüzlük varsaymaz. Demek ki sonlu çevreli bir küme, bu soruyu sormak için yeterince genel bir nesnedir ve cevapta sürpriz yoktur.

::: check chk:isop-first-variation
1. $B(0, r)$ yuvarı ve yuvarın yakınında $X(x) = x$ olan bir alan için @thm:isop-first-variation içindeki her iki türevi bulun.
2. Düzlemdeki $\{1 < |x| < 2\}$ halkası kritik midir?
3. Ayrık iki yuvarın yarıçapları $1$ ve $2$'dir. Birleşimlerinin kritik olmadığını gösteren bir alan verin.
:::
