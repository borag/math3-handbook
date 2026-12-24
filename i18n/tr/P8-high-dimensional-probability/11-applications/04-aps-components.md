---
title: Birinci temel bileşen
source: content/P8-high-dimensional-probability/11-applications/04-aps-components.md
source_hash: "54c91f5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temel bileşenler analizi, verinin en büyük yayılıma sahip olduğu yönü arar. $X$'in beklenen değeri $0$ olsun. O zaman bu yön, $\Sigma$'nın en büyük özdeğeri için bir $v$ birim özvektörüdür. Örneklemden $\Sigma_N$'nin bir $v_N$ özvektörünü hesaplarız. $\Sigma_N$'nin hatası, $\Sigma$'nın birinci özdeğerinden sonraki boşluğa kıyasla küçükse bu ikisi birbirine yakındır.

::: proposition prop:aps-components (Birinci bileşenin hatası) {lean="none: not in Mathlib"}
$n \ge 2$ olsun ve $\lambda_1 \ge \lambda_2 \ge \cdots$, $\Sigma$'nın özdeğerleri olsun; burada $\gamma = \lambda_1 - \lambda_2 > 0$. $v$, $\Sigma$'nın $\lambda_1$ için bir birim özvektörü olsun. $\Sigma_N$'nin en büyük özdeğeri için her $v_N$ birim özvektörü şunu sağlar:
$$ \min_{\sigma \in \{-1, 1\}} \lvert v - \sigma v_N \rvert \le \frac{2 \sqrt2}{\gamma} \, \lVert \Sigma_N - \Sigma \rVert . $$ {#eq:aps-components}
$X$, @eq:aps-relative koşulunu sağlıyorsa, sol tarafın bütün $v_N$ seçimleri üzerinden en büyük değerinin beklenen değeri en çok $C K^2 \frac{\lVert \Sigma \rVert}{\gamma} \big( \sqrt{n/N} + n/N \big)$ olur.
:::

İspat @exr:aps-components alıştırmasıdır. $\Sigma_N$ matrisinin en büyük özdeğerinin birkaç özvektörü olabilir ve sınır bunların hepsi için geçerlidir. $\lVert \Sigma \rVert/\gamma$ çarpanı, küçük bir boşluğun daha çok örnek gerektirdiğini söyler.

::: example ex:aps-groups (Bir bulutta iki grup)
$u \in \mathbb{R}^n$ bir vektör ve $X = \varepsilon_0 u + g$ olsun; burada $\varepsilon_0$ rastgele bir işaret, $g$ ise ondan bağımsız bir standart Gauss vektörüdür. Noktalar, merkezleri $u$ ve $-u$ olan iki gruptan gelir. Noktaları görürüz ama işaretleri görmeyiz. Burada şunlar geçerlidir:
$$ \Sigma = I + u u^{\mathsf T} , \qquad \lambda_1 = 1 + \lvert u \rvert^2 , \quad \lambda_2 = \cdots = \lambda_n = 1 , \quad v = u/\lvert u \rvert . $$
Birinci bileşen merkezlerin yönüdür ve boşluk $\lvert u \rvert^2$'dir. $\langle X, x \rangle$'in $\psi_2$ normu en çok $\frac{\lvert \langle u, x \rangle \rvert}{\sqrt{\log 2}} + \sqrt{\frac83} \lvert x \rvert$ olur, bu yüzden Cauchy ve Schwarz eşitsizliği gereğince $K = 2.1$, @eq:aps-relative koşulunu sağlar. $\lvert u \rvert$ büyükse $\langle X, v \rangle = \varepsilon_0 \lvert u \rvert + \langle g, v \rangle$ izdüşümü grupları ayırır. Bu yüzden noktaları $\langle X_i, v_N \rangle$'nin işaretine göre ayırırız. @fig:aps-components düzlemde bir durumu gösteriyor.

$\mathbb{R}^{50}$ içinde $\lvert u \rvert = 2$ iken $N = 400$ noktalık bir örneklem $\lvert \langle v, v_N \rangle \rvert = 0.978$ verdi ve işaret $9$ nokta için yanlıştı. Kesin $v$ ile her noktanın işareti $\mathbb{P}(g_1 > 2) = 0.023$ olasılıkla yanlıştır, bu da ortalama $9.1$ nokta eder.
:::

::: figure fig:aps-components {fig=p8-aps-components width=0.6}
$u = (2, 1)$ için düzlemde $200$ noktalık bir örneklem. Dolu noktaların işareti $\varepsilon_0 = 1$, içi boş noktaların işareti $\varepsilon_0 = -1$'dir. Düz çizgi: örneklemin birinci bileşeni $v_N$. Kesikli çizgi: $u$'nun yönü. Noktalı çizgi: $\langle x, v_N \rangle = 0$ olan $x$ noktaları; bu çizgi, ayrılan iki grubu birbirinden ayırır.
:::

$X$'in yayılımının büyük kısmı az sayıda yöndeyse, @eq:aps-covariance içindeki tam boyut fazla büyüktür. Orada doğru sayı etkin ranktır.

::: theorem thm:aps-effective-rank (Etkin rank ile sınır) {lean="none: not in Mathlib"}
$X$, @eq:aps-relative koşulunu sağlasın ve $\Sigma \ne 0$ olsun; $r = r(\Sigma)$ etkin rank olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^4 \Big( \sqrt{\frac rN} + \frac rN \Big) \lVert \Sigma \rVert . $$ {#eq:aps-effective-rank}
:::

Geriye hiçbir boyut kalmaz, bir logaritmanın içinde bile. İspat, bütün küre için bir tek ağdan daha ince bir yöntem gerektirir, çünkü $\Sigma^{1/2} S^{n-1}$ elipsoidi yönlerin büyük kısmında incedir. Sonucu burada ispatsız veriyoruz; Bölüm 12 onu Kısım 12.7'de jenerik zincirleme yöntemiyle ispatlar.

::: example ex:aps-decay (Azalan özdeğerler)
$\Sigma = \operatorname{diag}(1, \frac14, \frac19, \ldots, \frac1{n^2})$ olsun. O zaman her $n$ için $r(\Sigma) < \frac{\pi^2}{6} < 1.65$ olur. Sabit sayıda örnek, bütün boyutlarda aynı göreli doğruluğu verir. $\Sigma = I + uu^{\mathsf T}$ için etkin rank $(n + \lvert u \rvert^2)/(1 + \lvert u \rvert^2)$'dir. Bu sayı yalnızca $\lvert u \rvert^2$, $n$ mertebesinde ya da daha büyükse küçüktür.
:::

::: check chk:aps-components
1. @eq:aps-components eşitsizliğinde neden iki işaret üzerinden bir minimum vardır?
2. @ex:aps-groups örneğinde $u = 0$ için ne olur?
3. Rankı $k$ olan bir $\Sigma$ matrisi için @eq:aps-covariance ile @eq:aps-effective-rank sınırlarını karşılaştırın.
:::
