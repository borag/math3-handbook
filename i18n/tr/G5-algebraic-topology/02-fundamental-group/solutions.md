---
title: "Çözümler"
source: content/G5-algebraic-topology/02-fundamental-group/solutions.md
source_hash: "40cc7a79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fgrp-examples
1. $\omega_3(s) = e^{6\pi i s} = \omega_1(s)^3$. $\omega_{-2}$ ilmeği, $-4\pi s$ sayısı $\pi$'nin bir tek sayı katı olduğunda, yani $s = \tfrac14$ ve $s = \tfrac34$'te $(-1, 0)$'dadır: iki kez.
2. Hayır. $H(1, t) = f(1 - t)$'dir ve bu yalnızca $f(1 - t) = x_0$ olduğunda $x_0$'dır. Uç nokta $f$ boyunca geri gider.
3. $s \mapsto q(s, s)$ köşegeni, $m = n = 1$ ile $(\omega_1, \omega_1)$ ilmeğidir.
:::

::: answer chk:fgrp-path-homotopy
1. Evet: $\mathbb{R}^2$ dışbükeydir. Doğru homotopisi $t = \tfrac12$'de $s \mapsto (\cos \pi s, 0)$'dır ve bu, $s = \tfrac12$'de $0$'dan geçer. Demek ki $\mathbb{R}^2 \setminus \{ 0 \}$'dan çıkar.
2. Hayır. $s = \tfrac12$'de $(f \cdot g) \cdot h$ yolu $g(1) = z$'dedir, $f \cdot (g \cdot h)$ ise $f(1) = y$'dedir. Sınıfları değil, hızları farklıdır.
3. $\psi(s) = \min(2s, 1)$. $[0, \tfrac12]$ üzerinde $f(\psi(s)) = f(2s)$, $[\tfrac12, 1]$ üzerinde $f(\psi(s)) = f(1) = y = c_y(2s - 1)$ olur.
:::

::: answer chk:fgrp-group
1. Bir nokta için tek ilmek sabittir, dolayısıyla grup aşikârdır. Yarıklı düzlem $(1, 0)$'a göre yıldız biçimlidir. $(1, 0)$'dan yarıklı düzlemin bir $x$ noktasına giden doğru parçası, ikinci koordinatı $t x_2$ olan $(1 - t, 0) + t x$ noktalarından oluşur. $x_2 \ne 0$ ise doğru parçası $x$ eksenini yalnızca $(1, 0)$'da keser. $x_2 = 0$ ise $x_1 > 0$ olur ve bütün doğru parçası pozitif $x$ ekseni üzerindedir. İki durumda da çıkarılan yarım doğruyla kesişmez, bu yüzden @exr:fgrp-star-shaped gereğince grup aşikârdır.
2. $\beta_h[f] = [c_{x_0} \cdot f \cdot c_{x_0}] = [f]$, dolayısıyla $\beta_h$ birim dönüşümdür.
3. $X$ yol bağlantılı değildir, dolayısıyla basit bağlantılı değildir. Ama $x_0$'daki bir ilmeğin görüntüsü bağlantılıdır ve bu görüntü, $x_0$'ı içeren disktedir. O disk dışbükeydir, bu yüzden $\pi_1(X, x_0)$ her noktada aşikârdır.
:::

::: answer chk:fgrp-functor
1. $f \circ \gamma$ sabit ilmektir, dolayısıyla $f_*$ aşikâr homomorfizmadır.
2. $i_*$, aşikâr $\pi_1(\mathbb{R}^2)$ grubuna gider, dolayısıyla aşikârdır. Bundan $\pi_1(S^1)$ hakkında hiçbir şey çıkmaz: aşikâr bir homomorfizma herhangi bir gruptan başlayabilir. Yalnızca bir retraksiyon $i_*$'ı birebir olmaya zorlardı ve $S^1$, $\mathbb{R}^2$'nin bir retraktı değildir.
3. $h(t) = e^{2\pi i t}$, $\omega_1$ ilmeğidir. 1. madde $\mathrm{id} = \beta_{\omega_1} \circ \mathrm{id}$ verir, dolayısıyla $\beta_{\omega_1}$ birim dönüşümdür. $\pi_1(S^1) \cong \mathbb{Z}$ değişmeli olduğundan bu, $\beta_{\omega_1}[f] = [\omega_1]^{-1} [f] [\omega_1]$ formülüyle uyumludur.
:::

::: answer chk:fgrp-circle
1. $\tilde{f}(s) = 3 + s^2$. O zaman $\deg f = 4 - 3 = 1$ olur.
2. Bir $\tilde{f}$ yükseltmesi $I$'yı $p^{-1}(U_+)$ içine, yani $(k - \tfrac12, k + \tfrac12)$ ayrık açık aralıklarının birleşimine gönderir. $I$ bağlantılı olduğundan $\tilde{f}(I)$ bunlardan birinin içindedir. Demek ki $\tilde{f}(1) - \tilde{f}(0)$, büyüklüğü $1$'den küçük bir tam sayıdır ve bu $0$'dır.
3. $(1, 0) + (0, 1) - (1, 0) = (0, 1)$, yani $b$'nin sınıfı.
4. Adımlar $\sigma((1, 0), (0, 1)) = \tfrac{\pi}{2}$, $\sigma((0, 1), (-1, -1)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$ ve $\sigma((-1, -1), (1, 0)) = \operatorname{atan2}(1, -1) = \tfrac{3\pi}{4}$'tür. Toplam $2\pi$'dir, dolayısıyla derece $1$'dir.
5. $(1, 0)$ köşesi pozitif eksen üzerindedir ve bu köşedeki iki kenar da eksene orada değer. Kuralla, $(0, -1)$'den $(1, 0)$'a giden kenar $-1 < 0 \le 0$ olduğundan ekseni yukarı doğru keser, $(1, 0)$'dan $(0, 1)$'e giden kenar ise kesmez. Sayım $1$'dir, yani derecedir. İki kenar da sayılsaydı sayım $2$, hiçbiri sayılmasaydı $0$ olurdu.
:::

::: answer chk:fgrp-applications
1. Hayır. $x \mapsto -x$ dönüşümü dairesel halkayı kendisine gönderir ve orada sabit noktası yoktur.
2. Burada $c_1 = 0$ ve $c_0 = 1$'dir, bu yüzden her $R > 1$ işe yarar, örneğin $R = 2$.
3. İki delinmiş uzay da, yani $\mathbb{R}^3 \setminus \{ y \} \simeq S^2$ ve $\mathbb{R}^4 \setminus \{ y \} \simeq S^3$, basit bağlantılıdır. Grupları aynıdır, bu yüzden ispat bir çelişki vermez.
:::

::: answer chk:fgrp-link-n2
1. Kısım 2.7'deki önerme gereğince $w(\boldsymbol{\gamma}, \mathbf{p})$, $\hat{\gamma}$'nın derecesidir. $(\tfrac12, 0)$'dan $0$'a giden doğru parçası çemberle kesişmez, bu yüzden o önermeden sonraki paragraf gereğince iki nokta aynı değeri verir. $\mathbf{p} = 0$ için $\hat{\gamma}$ ilmeği birim çemberin çevresinde iki kez dolanır, dolayısıyla $w = 2$ olur. $\mathbf{p} = (2, 0)$ için $\hat{\gamma}$'nın birinci koordinatı en çok $1 - 2 < 0$'dır. Bu yüzden $\hat{\gamma}$ sol yarı düzlemdedir ve @exr:fgrp-punctured-plane çözümündeki gibi derecesi $0$'dır.
2. $f \circ \gamma = \omega_3$'ün derecesi $3$'tür. Argüman ilkesi, $f$'nin çemberin içinde, katlılıklarıyla sayıldığında $3$ sıfırı olduğunu söyler: $0$'daki $3$ katlı sıfır.
:::

## Alıştırmalar

::: solution exr:fgrp-star-shaped
$f$, $a$'da bir ilmek olsun. $H(s, t) = (1 - t) f(s) + t a$ alın. $H(s, t)$ noktası $a$'dan $f(s)$'ye giden doğru parçası üzerindedir, dolayısıyla $A$'dadır. $H(0, t) = H(1, t) = a$ olur. Bu yüzden $H$, $f$'den $c_a$'ya bir yol homotopisidir ve $\pi_1(A, a)$ aşikârdır. $a$'dan çıkan doğru parçaları $a$'yı her noktaya bağladığından $A$ yol bağlantılıdır. Başka bir $x_0$ noktası için $\pi_1(A, x_0)$ grubu, @thm:fgrp-basepoint gereğince $\pi_1(A, a)$'ya izomorftur.
:::

::: solution exr:fgrp-power-degree
Derece bir homomorfizma olduğundan, parantezleri sağda olan $\omega_1 \cdot \omega_1 \cdots \omega_1$ çarpımı $n$ dereceli bir ilmektir. @thm:fgrp-circle gereğince $(1, 0)$'daki aynı dereceli iki ilmek yol homotoptur, dolayısıyla bu çarpım $\omega_n$'ye yol homotoptur. Karmaşık gösterimle $g(\omega_1(s)) = e^{2\pi i n s} = \omega_n(s)$ olur. $k$ dereceli bir $f$ ilmeği için $[f] = [\omega_1]^k$ olur, dolayısıyla $g_*[f] = [\omega_n]^k$'dir ve bunun derecesi $n k$'dir. Demek ki $g_*$, $n$ ile çarpmadır ve $\mathbb{Z}$'nin bir izomorfizması olması ancak ve ancak $n = \pm 1$ ise geçerlidir.
:::

::: solution exr:fgrp-torus-meridian
@cor:fgrp-torus gereğince $(\omega_m, \omega_n) \simeq_p a$ ancak ve ancak $(m, n) = (1, 0)$ ise geçerlidir. $s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$ ilmeğinin ikinci koordinatının yükseltmesi $2s(1 - s)$'dir. Bu yükseltme $0$'da başlar ve $0$'da biter, dolayısıyla ikinci koordinatın derecesi $0$'dır. Birinci koordinatın derecesi $1$'dir, bu yüzden ilmek $a$'ya yol homotoptur. $a \cdot b \cdot \bar{b}$'nin sınıfı $(1, 0) + (0, 1) - (0, 1) = (1, 0)$'dır.
:::

::: solution exr:fgrp-punctured-plane
Elipsten birim çembere giden $(1 - t)\gamma(s) + t \omega_1(s) = ((3 - 2t) \cos 2\pi s, \sin 2\pi s)$ doğru homotopisi hiçbir zaman $0$'dan geçmez. Normalleştirilmiş ilmeklere uygulanan @lem:fgrp-degree-homotopy gereğince elipsin derecesi $1$'dir. $\gamma - (5, 0)$ ilmeğinin birinci koordinatı $3 \cos 2\pi s - 5 \le -2$'dir. Bu yüzden ilmek sol yarı düzlemdedir; orada açının, değerleri $(\tfrac{\pi}{2}, \tfrac{3\pi}{2})$ içinde olan sürekli bir dalı vardır. Bir yükseltme $\tfrac12$ uzunluğunda bir aralıkta kalır, dolayısıyla derece $0$'dır. Son iddia için: $r(x) = x / |x|$ radyal retraksiyonu, @prop:htpy-punctured-space ve @thm:fgrp-homotopy-invariance gereğince bir $\pi_1(\mathbb{R}^2 \setminus \{ 0 \}, (1, 0)) \to \pi_1(S^1, (1, 0))$ izomorfizması indükler. $0$ etrafındaki derece $\deg \circ \, r_*$'dır; bu, @thm:fgrp-circle gereğince $\mathbb{Z}$'ye bir izomorfizmadır. Demek ki iki ilmek ancak ve ancak dereceleri aynıysa aynı sınıftadır.
:::

::: solution exr:fgrp-lean-circle
Mathlib teoremi, `p > 0` olan her `AddCircle p` çemberi için `AddCircle.windingNumberIso` olarak ispatlar. `0 < p` koşulu, bizim verdiğimiz bir `Fact` örneği olarak aktarılır. İzomorfizma bir ispat değil, bir fonksiyondur, bu yüzden ifade onu `Nonempty` içine sarar.

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  have : Fact ((0 : ℝ) < 1) := ⟨one_pos⟩
  exact ⟨AddCircle.windingNumberIso x⟩
```

Mathlib'in dolanım sayısı `AddCircle.windingNumber` ile yazılır ve `AddCircle.windingNumber_zsmulLoop`, $\deg \omega_n = n$ gibi, $n$ kez dolanan ilmeğin dolanım sayısının $n$ olduğunu söyler.
:::

::: solution exr:fgrp-basepoint-iso
$x_0$'daki bir $f$ ilmeği için $\beta_{h \cdot k}[f] = [\overline{h \cdot k} \cdot f \cdot h \cdot k]$ olur. Formüllerin doğrudan kontrolünün gösterdiği gibi $h \cdot k$'nin ters yolu $\bar{k} \cdot \bar{h}$'dir. Demek ki $\beta_{h \cdot k}[f] = [\bar{k} \cdot (\bar{h} \cdot f \cdot h) \cdot k] = \beta_k \beta_h [f]$ olur; burada parantezler @prop:fgrp-path-laws önermesinin 1. maddesiyle, yani bir yeniden parametrizasyonun verdiği bir yol homotopisiyle taşınır. $h$, $h \simeq_p c_{x_0}$ olan bir ilmek ise @lem:fgrp-product-classes gereğince $\bar{h} \cdot f \cdot h \simeq_p c_{x_0} \cdot f \cdot c_{x_0}$ olur ve @prop:fgrp-path-laws önermesinin 2. maddesi gereğince bu $\simeq_p f$'dir. Şimdi 3. madde gereğince $h \cdot \bar{h} \simeq_p c_{x_0}$ olur. Bu yüzden $\beta_{\bar{h}} \beta_h = \beta_{h \cdot \bar{h}} = \mathrm{id}$ ve aynı biçimde $\beta_h \beta_{\bar{h}} = \beta_{\bar{h} \cdot h} = \mathrm{id}$ elde edilir.
:::

::: solution exr:fgrp-product-group
Dönüşüm iyi tanımlıdır: $\gamma$'dan $\gamma'$'ye bir $F$ yol homotopisi, $\mathrm{pr}_X \circ F$ ve $\mathrm{pr}_Y \circ F$ yol homotopilerini verir. Bir homomorfizmadır, çünkü @eq:fgrp-product gereğince dönüşümler olarak $\mathrm{pr}_X \circ (\gamma \cdot \delta) = (\mathrm{pr}_X \circ \gamma) \cdot (\mathrm{pr}_X \circ \delta)$ olur ve aynısı $\mathrm{pr}_Y$ için geçerlidir. $x_0$'daki $\alpha$ ve $y_0$'daki $\beta$ ilmekleri için $s \mapsto (\alpha(s), \beta(s))$ ilmeği @thm:spq-product-universal gereğince süreklidir ve $([\alpha], [\beta])$'ya gider. Demek ki dönüşüm örtendir. $\gamma = (\alpha, \beta)$, $(1, 1)$'e gitsin; $H$, $\alpha$'dan $c_{x_0}$'a ve $G$, $\beta$'dan $c_{y_0}$'a yol homotopileri olsun. O zaman $(s, t) \mapsto (H(s, t), G(s, t))$, @thm:spq-product-universal gereğince süreklidir. $t = 0$'da $\gamma$'dır, $t = 1$'de sabittir ve $s = 0$ ile $s = 1$'de $(x_0, y_0)$'dır. Demek ki $[\gamma] = 1$ olur ve çekirdek aşikârdır. Tümevarımla $\pi_1((S^1)^n) \cong \mathbb{Z}^n$ olur. Sonra @prop:fgrp-sphere gereğince $\pi_1(S^1 \times S^2) \cong \mathbb{Z} \times \{ 1 \} \cong \mathbb{Z}$ olur; $D^2$ ve $I$ dışbükey olduğundan $\pi_1(S^1 \times D^2) \cong \mathbb{Z}$ ve $\pi_1(S^1 \times I) \cong \mathbb{Z}$ olur. Bu uzayların hiçbiri basit bağlantılı değildir.
:::

::: solution exr:fgrp-abelian-basepoint
@thm:fgrp-basepoint teoreminden sonraki formül gereğince, $\gamma = [\bar{h} \cdot h'] \in \pi_1(X, x_1)$ ile $\beta_{h'}[f] = \gamma^{-1} \beta_h[f] \gamma$ olur. Grup değişmeli ise $\pi_1(X, x_1) \cong \pi_1(X, x_0)$ da değişmeli olduğundan $\beta_{h'} = \beta_h$ olur. Tersine, $x_1 = x_0$, $h = c_{x_0}$ ve $h'$ olarak $x_0$'daki herhangi bir ilmeği alın. O zaman $\beta_h$ birim dönüşümdür ve $\beta_{h'}$, $[h']$ ile eşlemedir. Bunlar her $h'$ için aynıysa, her eleman her $[h']$ ile değişmelidir, dolayısıyla grup değişmelidir.
:::

::: solution exr:fgrp-topological-group
$f \ast g$ çarpımı, $G \times G \to G$ çarpma işleminin $(f, g)$ ile bileşkesi olarak süreklidir. $F$, $f$'den $f_1$'e ve $G'$, $g$'den $g_1$'e yol homotopileri ise $e e = e$ olduğundan $F \ast G'$, $f \ast g$'den $f_1 \ast g_1$'e bir yol homotopisidir. Şimdi $(f \cdot c_e) \ast (c_e \cdot g)$, $[0, \tfrac12]$ üzerinde $f(2s) e = f(2s)$ ve $[\tfrac12, 1]$ üzerinde $e \, g(2s - 1)$'dir; bu $f \cdot g$'dir. $f \cdot c_e \simeq_p f$ ve $c_e \cdot g \simeq_p g$ olduğundan $f \cdot g \simeq_p f \ast g$ elde ederiz. Aynı biçimde $(c_e \cdot f) \ast (g \cdot c_e) = g \cdot f$ olur, dolayısıyla $g \cdot f \simeq_p f \ast g$ de geçerlidir. Böylece $[f][g] = [g][f]$ olur. Bu, $S^1 \subseteq \mathbb{C}$ için $\pi_1(S^1) \cong \mathbb{Z}$ ile, her çarpandaki çarpımla bir topolojik grup olan $S^1 \times S^1$ simidi için de $\mathbb{Z}^2$ ile uyumludur.
:::

::: solution exr:fgrp-simply-connected-paths
$X$ basit bağlantılı olsun ve $f$ ile $g$, $x_0$'dan $x_1$'e giden yollar olsun. O zaman $f \cdot \bar{g}$, $x_0$'da bir ilmektir, dolayısıyla $f \cdot \bar{g} \simeq_p c_{x_0}$ olur. @prop:fgrp-path-laws gereğince $f \simeq_p f \cdot \bar{g} \cdot g \simeq_p c_{x_0} \cdot g \simeq_p g$ olur. Tersine, uçları aynı olan herhangi iki yol yol homotop ise $x_0$'daki her ilmek $c_{x_0}$'a yol homotoptur; $X$ ise varsayım gereğince yol bağlantılıdır.
:::

::: solution exr:fgrp-mobius-boundary
@ex:htpy-mobius örneğindeki modelde $y = 1$ kenarı $(0, 1)$'den, $(0, -1)$'e yapıştırılan $(1, 1)$'e gider. $y = -1$ kenarı $(0, -1)$'den, $(0, 1)$'e yapıştırılan $(1, -1)$'e gider. $g(s, 1) = e^{\pi i s}$ ve $g(s, -1) = -e^{\pi i s}$ alın. $g(0, 1) = 1 = g(1, -1)$ ve $g(0, -1) = -1 = g(1, 1)$ olduğundan bu, yapıştırmaya uyar. Bu yüzden kompakt bir uzaydan Hausdorff bir uzaya giden sürekli ve birebir örten bir $E \to S^1$ dönüşümü verir (@thm:spq-quotient-universal) ve @thm:tcpt-homeomorphism gereğince $E \cong S^1$ olur. $e$ önce $y = 1$ kenarını, sonra $y = -1$ kenarını gitsin: $[0, \tfrac12]$ üzerinde $e(s) = (2s, 1)$ ve $[\tfrac12, 1]$ üzerinde $e(s) = (2s - 1, -1)$ olsun. O zaman $g \circ e = \omega_1$ olur, dolayısıyla $[e]$, $\pi_1(E) \cong \mathbb{Z}$'yi üretir.

@ex:htpy-mobius örneğindeki $H$ homotopisi $e$'yi, $1 - t$ ve $-(1 - t)$ yükseklikleri boyunca giden $H_t \circ e$ ilmekleri üzerinden hareket ettirir. $t = 1$'de ilmek $C$ boyunca, aynı yönde iki kez dolanır. @thm:fgrp-homotopy-invariance teoreminin 1. maddesi gereğince $e$'nin $\pi_1(M)$'deki sınıfı, bu ilmeğin sınıfının bir eşleniğidir. $\pi_1(M) \cong \pi_1(C) \cong \mathbb{Z}$ değişmeli olduğundan eşlenik, sınıfın kendisidir ve bu, bir üretecin $2$ katıdır. Demek ki $i \colon E \to M$ içerme dönüşümü $\pm 2$ ile çarpmayı indükler. Bir $\rho \colon M \to E$ retraksiyonu $\mathbb{Z}$ üzerinde $\rho_* i_* = \mathrm{id}$ verirdi, dolayısıyla $2 \rho_*(1) = \pm 1$ olurdu; bunun $\mathbb{Z}$'de çözümü yoktur.
:::

::: solution exr:fgrp-compute-polygons
Paketin testleri şu sonuçları verir.

| çokgen | derece | açı toplamı | yukarı | aşağı |
| --- | --- | --- | --- | --- |
| kare, saat yönünde | $-1$ | $-2\pi$ | $0$ | $1$ |
| beş köşeli yıldız | $2$ | $4\pi$ | $2$ | $0$ |
| bir köşesi $(1, 0)$'da olan beş köşeli yıldız | $2$ | $4\pi$ | $2$ | $0$ |
| $\omega_3$, $12$ köşe | $3$ | $6\pi$ | $3$ | $0$ |
| $\omega_{-2}$, $9$ köşe | $-2$ | $-4\pi$ | $0$ | $2$ |
| $0$'ın sağındaki kare | $0$ | $0$ | $1$ | $1$ |

$\omega_n$'nin çokgeninin köşeleri $2\pi k n / m$ açılarındadır. Her adım, $2\pi n / m$ açısının $(-\pi, \pi)$ içine indirgenmiş hâlidir. $m > 2|n|$ ise $|2\pi n / m| < \pi$ olur, indirgeme yapılmaz ve toplam $2\pi n$'dir. $m = 2|n|$ ise adım $\pm \pi$'dir ve her kenar $0$'dan geçer; paket bunu $4$ köşeli $\omega_2$ için bildirir. $m < 2|n|$ ise adım, $j \ne 0$ olmak üzere $2\pi n / m - 2\pi j$'dir ve derece $n - j m \ne n$'dir. $3$ köşeli $\omega_2$ için paket $-1$ derecesini bulur.
:::

::: solution exr:fgrp-homotopy-lifting
Kare kompakttır, bu yüzden $F$ düzgün süreklidir ve $\delta$ vardır. $z \in I \times I$ için $z_k$ noktaları, dışbükey karede $(0, 0)$'dan $z$'ye giden doğru parçası üzerindedir ve $|z_{k+1} - z_k| = |z| / N \le \sqrt{2} / N < \delta$ olur. Demek ki $|F(z_{k+1}) - F(z_k)| < 2$ ve $F(z_{k+1}) \ne -F(z_k)$ olur. $\operatorname{atan2}$, $\{ (x, 0) : x \le 0 \}$ yarım doğrusunun dışında sürekli olduğundan, $\sigma(u, v)$ fonksiyonu $v \ne -u$ olan yerde süreklidir. Bu yüzden her terim, dolayısıyla $\tilde{F}$, $z$'ye göre süreklidir. $F(z_{k+1})$ birim vektörü, $F(z_k)$'nin $\sigma(F(z_k), F(z_{k+1}))$ açısıyla döndürülmüş hâlidir. Demek ki $F(z)$, $F(0, 0) = p(\tilde{x}_0)$'ın bu açıların toplamı kadar döndürülmüş hâlidir ve bu $p(\tilde{F}(z))$'dir. Son olarak $\tilde{F}(0, 0) = \tilde{x}_0$ olur, çünkü o zaman bütün $z_k$ noktaları $(0, 0)$ ve her $\sigma$ $0$'dır.
:::

::: solution exr:fgrp-borsuk-ulam
1. $\tilde{f}$, $h \circ \omega_1$'in bir yükseltmesi olsun. $s \in [0, \frac12]$ için $p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = h(\omega_1(s)) = p(\tilde{f}(s))$ olur. Demek ki $\tilde{f}(s + \frac12) - \tilde{f}(s)$, $[0, \frac12]$ üzerinde tam sayı değerli sürekli bir fonksiyondur ve @lem:fgrp-unique-lift ispatındaki gibi bir $k$ sabitidir. O zaman $\deg h = (\tilde{f}(1) - \tilde{f}(\frac12)) + (\tilde{f}(\frac12) - \tilde{f}(0)) = 2k$ olur. Karmaşık gösterimle $z \mapsto z^2$ dönüşümü çifttir ve derecesi $2$'dir (@exr:fgrp-power-degree).
2. $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ izdüşümü, kapalı üst yarım küreden $D^2$ üzerine sürekli ve birebir örten bir dönüşümdür; sürekli tersi $(x_1, x_2) \mapsto (x_1, x_2, \sqrt{1 - x_1^2 - x_2^2})$'dir. Bu yüzden $g$'nin bu tersle bileşkesi, $S^1$ üzerinde $h$ ile aynı değeri alan bir $D^2 \to S^1$ dönüşümüdür. Böylece $h$, $D^2$'ye genişler ve @prop:htpy-nullhomotopic-extends gereğince sıfıra homotoptur. $h$'den bir sabite giden bir $H$ homotopisi, @lem:fgrp-degree-homotopy lemmasının koşulunu sağlayan $(s, t) \mapsto H(\omega_1(s), t)$ dönüşümünü verir. Demek ki $\deg h = 0$ olur ve bu çifttir.
3. $d(x, F)$ uzaklığı için $F \ne \emptyset$ gerekir. $F_1$ ve $F_2$'nin ikisi de boşsa $F_3 = S^2$ olur ve $F_3$ her $x$, $-x$ çiftini içerir. Bunlardan biri boşsa onun yerine ötekini koyun. Üç küme yine $S^2$'yi örter ve yeni kümelerden birindeki bir antipodal çift, eski kümelerden birindedir. O hâlde $F_1$ ve $F_2$ boş olmasın ve $f(x) = (d(x, F_1), d(x, F_2))$ olsun; bu, sürekli bir $S^2 \to \mathbb{R}^2$ dönüşümüdür. @thm:fgrp-borsuk-ulam-two gereğince $f(x) = f(-x)$ olan bir $x$ vardır. $d(x, F_1) = 0$ ise $F_1$ kapalı olduğundan $x \in F_1$ olur ve $d(-x, F_1) = 0$, dolayısıyla $-x \in F_1$ olur. Aynısı $F_2$ için geçerlidir. Aksi hâlde ne $x$ ne de $-x$, $F_1 \cup F_2$'dedir, dolayısıyla ikisi de $F_3$'tedir.
:::

::: solution exr:fgrp-sphere
$n \ge 1$ için $\mathbb{R}^{n+1} \setminus \{ 0 \}$ yol bağlantılıdır: @ex:mcon-line-plane örneğindeki gibi, $x$ ile $y$'yi, $0$'dan geçmiyorsa doğru parçasıyla, geçiyorsa $x$ ve $y$'den geçen doğrunun dışındaki bir nokta üzerinden birleştirin. $x \mapsto x / |x|$ dönüşümü onu $S^n$ üzerine gönderir, dolayısıyla $S^n$ yol bağlantılıdır.

$f$, $x_0$'da bir ilmek olsun. $v \in S^n$ için $U_v = \{ x \in S^n : x \cdot v > 0 \}$ açık yarım küreleri $S^n$'yi örter. @thm:cpt-lebesgue-number gereğince öyle $0 = s_0 < s_1 < \dots < s_m = 1$ sayıları vardır ki her $f([s_{j-1}, s_j])$ bir $U_{v_j}$ yarım küresinin içindedir. $c(x) = x / (x \cdot v_j)$ merkezî izdüşümü $U_{v_j}$ üzerinde süreklidir ve değerleri $L = \{ y : y \cdot v_j = 1 \}$ düzlemindedir. Tersi $y \mapsto y / |y|$'dir, dolayısıyla $L$ üzerine bir homeomorfizmadır. $U_{v_j}$'nin $0$'dan geçen bir düzlemle kesişimi olan, $U_{v_j}$ içindeki büyük çember yayını $L$'nin bir doğru parçasına gönderir. $g_j$, $f(s_{j-1})$'den $f(s_j)$'ye giden yay olsun; $c$ altındaki görüntüsü, uçlarının görüntüleri arasındaki doğru parçasıdır. $f$'nin $[s_{j-1}, s_j]$'ye kısıtlaması, $I$ üzerinde gidildiğinde, $U_{v_j}$ içinde $g_j$'ye yol homotoptur, çünkü $c$, dışbükey $L$ kümesindeki doğru homotopisini $U_{v_j}$'ye geri taşır. Demek ki bir yeniden parametrizasyon farkıyla (@lem:fgrp-reparametrize) $f \simeq_p g_1 \cdot g_2 \cdots g_m$ olur.

Her büyük çember, $2$ boyutlu bir $V$ düzlemi için $S^n \cap V$'dir. $n \ge 2$ için $V \ne \mathbb{R}^{n+1}$ olur, dolayısıyla $S^n \cap V$ kapalıdır ve $S^n$'deki içi boştur: $V$'nin her noktasının yakınında $S^n$'nin $V$ dışında noktaları vardır. İçi boş olan kapalı kümelerin sonlu bir birleşiminin içi boştur, dolayısıyla bu birleşim $S^n$'nin tamamı değildir. $N$, yeni ilmeğin dışında bir nokta olsun. O zaman ilmek $S^n \setminus \{ N \}$ içindedir; bu uzay, $N$'den stereografik izdüşümle $\mathbb{R}^n$'ye homeomorftur ($N$'yi kuzey kutbuna taşıyan bir dönmeden sonra @prop:tcpt-sphere ispatı). @ex:fgrp-convex gereğince ilmek orada, dolayısıyla $S^n$'de de, $c_{x_0}$'a yol homotoptur.
:::

::: solution exr:fgrp-no-fixed-point
$H(z, t) = ((1 - t) g(z) - t z) / |(1 - t) g(z) - t z|$ alın. Payda hiçbir zaman $0$ değildir. $(1 - t) g(z) = t z$ ise uzunluklar $1 - t = t$ verir, dolayısıyla $t = \tfrac12$ ve $g(z) = z$ olur; bu ise dışlanmıştı. Demek ki $H$, $g$'den $z \mapsto -z$'ye bir homotopidir ve $g(z)$'yi, $g(z)$'den $-z$'ye giden ve $z$'den kaçınan kısa yay boyunca hareket ettirir. Antipodal dönüşüm $I$ üzerinde $\omega_1(s + \tfrac12)$'dir ve yükseltmesi $s + \tfrac12$'dir, dolayısıyla derecesi $1$'dir. @lem:fgrp-degree-homotopy gereğince $\deg g = 1$ olur. Demek ki derecesi $1$'den farklı olan bir dönüşümün bir sabit noktası olmak zorundadır.
:::

::: solution exr:fgrp-poincare
$\gamma$, $\mathbb{C} \setminus \{ 0 \}$'da $1$'deki bir ilmek olsun ve $\gamma = |\gamma| e^{2\pi i \tilde{u}}$ yazın; burada $\tilde{u}$, $\gamma / |\gamma|$'nın $\tilde{u}(0) = 0$ olan yükseltmesidir. $L(s) = \log|\gamma(s)| + 2\pi i \tilde{u}(s)$ fonksiyonu süreklidir, $e^{L(s)} = \gamma(s)$ koşulunu sağlar ve $0$'dan başlar. Demek ki $\log z$'nin $\gamma$ boyunca sürdürülmesidir ve $L(1) = 2\pi i \tilde{u}(1) = 2\pi i \deg \gamma$'da biter. Aynı biçimde $\sqrt{\gamma(s)}$, $e^{L(s)/2}$ olarak sürer ve $e^{\pi i \deg \gamma} = (-1)^{\deg \gamma}$'da biter. $[\gamma] \mapsto \deg \gamma$ ve $[\gamma] \mapsto (-1)^{\deg \gamma}$ dönüşümleri $\mathbb{Z}$ ve $\{ \pm 1 \}$ üzerine homomorfizmalardır. Genel olarak bir yol homotopisi, @fig:fgrp-lifting-square içindeki gibi küçük karelere bölünebilir ve her küçük karede sürdürülen değerler değişmez. Bu yüzden değerlerin değişimi yalnızca ilmeğin sınıfına bağlıdır ve çarpımlara uyar. Bu, $\pi_1$'den Poincaré'nin değişimler grubu üzerine bir homomorfizma verir; bu grup böylece $\pi_1$'in bir bölüm grubudur.
:::

::: solution exr:fgrp-borsuk-antipodes
Merkezi $0$ olan düzgün bir dörtyüzlünün köşeleri, $0$'dan bakıldığında birbirinden $\arccos(-\tfrac13)$ açısı uzaklıktadır. $0$'dan bakıldığında her yüz, yüzün $v$ merkezine en çok $\arccos(\tfrac13) < \tfrac{\pi}{2}$ açısı uzaklıktadır. Bu yüzden izdüşümü, iki antipodal nokta içermeyen $\{ x : x \cdot v > 0 \}$ açık yarım küresindedir. İzdüşürülmüş dört yüz kapalıdır ve $S^2$'yi örter. Demek ki dört kapalı küme, bir antipodal çifti zorunlu kılmaya yetmez. Son iddia için: @thm:fgrp-borsuk-ulam-two, $f(x) = f(-x) = -f(x)$ olan bir $x$ verir, dolayısıyla $f(x) = 0$ olur.
:::
