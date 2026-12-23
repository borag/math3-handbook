---
title: "Tek bir türevden bütün ikinci türevler"
source: content/N11-elliptic-equations/07-lp-estimates/01-ecz-opening.md
source_hash: "d3e70504"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karesel ortalama kesindir

$u \in C_c^\infty(\mathbb{R}^n)$ için iki kısmi integrasyon $\int \partial_{ij} u \, \partial_{ij} u \, dx$'i $\int \partial_{ii} u \, \partial_{jj} u \, dx$'e dönüştürür. $i$ ve $j$ üzerinden toplam, @lem:ewk-hessian lemmasındaki gibi, şunu verir:
$$ \int |D^2 u|^2 \, dx = \int (\Delta u)^2 \, dx . $$ {#eq:ecz-l2}
Yalnızca $n$ ve $p$'ye bağlı, şunu sağlayan bir $C$ sabiti isteriz:
$$ \lVert D^2 u \rVert_p \le C \, \lVert \Delta u \rVert_p \qquad \text{şunların hepsi için: } u \in C_c^\infty(\mathbb{R}^n) . $$ {#eq:ecz-question}
Ölçekleme bunu yasaklamaz. $v(x) = u(\lambda x)$ için iki taraf da $\lambda^{2 - n/p}$ çarpanını alır (@exr:ecz-scaling). Demek ki soru küçük ya da büyük fonksiyonlarla ilgili değildir. $u$'nun biçimiyle ilgilidir.

## İki uç da bozulur

@fig:ecz-opening, $p = \infty$ durumunu belirleyen fonksiyonu gösteriyor. $g = \log r$ ile @eq:esc-product-laplacian gereğince
$$ \Delta (xy \log r) = \frac{4xy}{r^2} , \qquad \partial_{12} (xy \log r) = \log r + 1 - \frac{2x^2y^2}{r^4} . $$ {#eq:ecz-log}
Birincisi mutlak değerce en çok $2$'dir. İkincisi $-\infty$'a gider. $p = 1$ için $\Phi$ temel çözümü aynı şeyi integrallerle yapar. Laplasyeni, $1$ sayılan bir nokta kütlesidir, ikinci türevlerinin büyüklüğü ise $|x|^{-n}$'dir ve bu, $0$'da integrallenebilir değildir.

::: proposition prop:ecz-endpoint (Uç noktalarda eşitsizlik yok)
$p = 1$ için ve $p = \infty$ için @eq:ecz-question eşitsizliğini sağlayan hiçbir $C$ sabiti yoktur. Daha kesin olarak, $\lVert \partial_{12} u \rVert_\infty / \lVert \Delta u \rVert_\infty$ ve $\lVert \partial_{12} u \rVert_1 / \lVert \Delta u \rVert_1$ oranlarının ikisi de $C_c^\infty(\mathbb{R}^n)$ üzerinde sınırsızdır.
:::

::: proof
Önce $n = 2$ olsun. $\zeta \in C_c^\infty(B_1)$, $B_{1/2}$ üzerinde $\zeta = 1$ ile verilsin ve $\rho_\varepsilon$, yalnızca $|x|$'e bağlı ve $\varepsilon < \frac14$ olmak üzere $B_\varepsilon$'un dışında $0$ olan bir yumuşatıcı olsun.

*$p = \infty$.* $v = \zeta \, xy \log r$ olsun. $C^1$ sınıfındandır, $0$'ın dışında pürüzsüzdür ve ikinci türevleri integrallenebilirdir. @prop:esc-counterexample önermesinin ispatındaki gibi, bunlar aynı zamanda zayıf ikinci türevlerdir. @eq:ecz-log gereğince hemen her yerde $|\Delta v| \le M$'dir. $v_\varepsilon = v * \rho_\varepsilon$ fonksiyonları $C_c^\infty(\mathbb{R}^2)$'dedir ve $|\Delta v_\varepsilon| = |(\Delta v) * \rho_\varepsilon| \le M$'dir. Ama $\partial_{12} v_\varepsilon(0)$, $\partial_{12} v$'nin $B_\varepsilon$ üzerinde $\rho_\varepsilon$ ağırlığıyla bir ortalamasıdır, dolayısıyla en çok $1 + \log \varepsilon$'dur.

*$p = 1$.* $\Phi_\varepsilon = \Phi * \rho_\varepsilon$ olsun. O zaman $-\Delta \Phi_\varepsilon = \rho_\varepsilon$'dur ve ortalama değer özelliği gereğince $B_\varepsilon$'un dışında $\Phi_\varepsilon = \Phi$'dir. $v_\varepsilon = \zeta \Phi_\varepsilon$ olsun. Laplasyeni $B_{1/2}$ üzerinde $-\rho_\varepsilon$'dur ve $B_{1/2}$'nin dışında $\varepsilon$'a bağlı değildir. Demek ki $\lVert \Delta v_\varepsilon \rVert_1 \le 1 + C$'dir. $\Phi = -\frac{1}{2\pi} \log r$ olduğundan $\partial_{12} \Phi = \frac{xy}{\pi r^4}$'tür ve
$$ \int_{B_{1/2} \setminus B_\varepsilon} |\partial_{12} \Phi| \, dx = \frac1\pi \int_0^{2\pi} |\cos\theta \sin\theta| \, d\theta \int_\varepsilon^{1/2} \frac{dr}{r} = \frac2\pi \log \frac{1}{2\varepsilon} . $$ {#eq:ecz-log-integral}
Bu, $\varepsilon \to 0$ için sonsuza gider.

$n \ge 3$ için bir $\eta \in C_c^\infty(\mathbb{R}^{n-2})$, $\eta \ne 0$ fonksiyonunu sabit tutun ve $v_\varepsilon$'u $\eta(x_3, \dots, x_n)$ ile çarpın. Laplasyene $v_\varepsilon \, \Delta \eta$ terimi eklenir ve bu, ele alınan durumun normunda sınırlıdır.
:::

İki başarısızlık birdir. $T$, $\Delta u \mapsto \partial_{12} u$ dönüşümüyse $\int (Tf) g \, dx = \int f \, (Tg) \, dx$'tir ve $T$ için $L^1$'de bir sınır, $L^\infty$'da bir sınır olurdu. İki durumda da logaritma ölçekleri sayar: her $2^{-k-1} < r < 2^{-k}$ halkası aynı miktarı verir ve sonsuz sayıda halka vardır.

$1 < p < \infty$ için halkalar elbirliği yapamaz. Ama bunu hiçbir doğrudan kestirim göstermez: $|x|^{-n}$ fonksiyonu ne $0$'ın yakınında ne de sonsuzda integrallenebilirdir, dolayısıyla $\int \partial_{ij} \Phi(x - y) \, f(y) \, dy$'nin içindeki mutlak değerler her şeyi yitirir. İspat, $\partial_{ij} \Phi$'nin işaretlerini kullanmalıdır. Planının üç adımı vardır.

1. *$p = 1$ için bir zayıf sınır.* $|D^2 u| > t$ olan kümenin ölçüsü en çok $C \lVert \Delta u \rVert_1 / t$'dir. @prop:ecz-endpoint önermesinin olanaklı bıraktığı budur.
2. *İnterpolasyon.* $p = 1$ için bir zayıf sınır ve $p = 2$ için olan sınır, aralarındaki bütün $p$'leri verir.
3. *Dualite.* $p$ için olan sınır, $p'$ için olan sınırı verir.

::: check chk:ecz-opening
1. $\partial_{11} (xy \log r)$ ve $\partial_{22} (xy \log r)$'yi hesaplayın. Sınırlı mıdırlar?
2. @eq:ecz-log içindeki birinci formülü doğrulayın ve $|\Delta (xy \log r)| = 2$ olan noktaları bulun.
3. $u \in C_c^\infty(\mathbb{R}^2)$ için @eq:ecz-l2 eşitliğinden $\lVert \partial_{12} u \rVert_2 \le \frac12 \lVert \Delta u \rVert_2$ olduğunu gösterin.
4. 1\. adımın zayıf sınırı @eq:ecz-log-integral ile çelişir mi? $|\partial_{12} \Phi| > t$ olan kümeye bakın.
:::
