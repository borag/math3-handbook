---
title: Özet
source: content/N2-multivariable-calculus/14-surfaces/summary.md
source_hash: "96a4b311"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Parametrize yüzey, düzlemdeki bir $D$ bölgesinden $\mathbb{R}^3$'e giden, $C^1$ sınıfından bir $\mathbf{r}(u, v)$ dönüşümüdür (@def:parametrized-surface). Grafikler, küreler, silindirler, koniler, simitler ve dönel yüzeylerin hepsinin böyle parametrizasyonları vardır.
- Bir yamanın normal vektörü $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ ile verilir (@def:normal-vector). Yama birebir ise ve $D$ içinde $\mathbf{N} \ne \mathbf{0}$ ise yama regülerdir (@def:regular-surface-patch). O zaman $\mathbf{N}$, $\mathbf{r}_u$ ve $\mathbf{r}_v$ tarafından gerilen teğet düzleme ortogonaldir. Bir grafik için $\mathbf{N} = (-f_x, -f_y, 1)$, $a$ yarıçaplı küre için $\mathbf{N} = a \sin\varphi \, \mathbf{r}$ olur.
- Bir yüzeyin alanı, $dS$ alan elemanının integrali olan $\iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$ ifadesidir (@def:surface-area). Kürenin alanı $4\pi a^2$, bir grafiğin alanı $\iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA$, bir simidin alanı $4\pi^2 a R$ olur (@prop:sphere-area, @prop:graph-surface-area).
- İçine çizilen çokyüzlüler alanı tanımlamaz: bir silindirin içindeki Schwarz fenerlerinin alanları $\ge 2\pi$ olan her sayıya yakınsayabilir ya da sonsuza ıraksayabilir, çünkü yüzleri teğet düzlemlere yaklaşmak zorunda değildir (@prop:schwarz-lantern).
- Bir fonksiyonun yüzey integrali $\iint_S f \, dS = \iint_D f(\mathbf{r}) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$ ifadesidir (@def:surface-integral-scalar). Kabukların kütlelerini, ortalamalarını ve kütle merkezlerini verir.
- Bir yönlendirme, $\mathbf{n}$ birim normalinin sürekli bir seçimidir (@def:orientation-surface). Küreler, simitler ve grafikler yönlendirilebilirdir, Möbius şeridi ise yönlendirilebilir değildir (@prop:mobius-not-orientable).
- $\mathbf{F}$ vektör alanının yönlendirilmiş bir yüzeyden akısı $\iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) \, dA = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS$ olur (@def:flux-integral). Uzaklığın karesiyle ters orantılı alanın, orijin çevresindeki her küreden dışarı doğru akısı $4\pi$'dir.
- $\boldsymbol{\phi}$ parametre değişiminde normal vektör $\det D\boldsymbol{\phi}$ ile çarpılır (@lem:surf-normal-reparametrization). Bu yüzden alan ve yüzey integralleri yamaya bağlı değildir, akı ise yalnızca yönlendirmeye bağlıdır (@thm:surface-area-reparametrization, @thm:flux-reparametrization).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $dS$ | bir yüzeyin alan elemanı, $\mathbf{r}_u \times \mathbf{r}_v$ uzunluğu çarpı $du \, dv$ | @sec:surf-area |
| $d\mathbf{S}$ | yönlendirilmiş bir yüzeyin vektörel alan elemanı, $(\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$, $\mathbf{n} \, dS$'ye eşit | @sec:surf-flux |
