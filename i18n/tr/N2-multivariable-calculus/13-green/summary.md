---
title: Özet
source: content/N2-multivariable-calculus/13-green/summary.md
source_hash: "3aed3009"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir bölgenin pozitif yönlendirilmiş sınırı $\partial D$, $D$ bölgesi solunda kalacak biçimde dolaşılır: dış eğri saat yönünün tersine, deliklerin çevresindeki eğriler saat yönünde (@def:positively-oriented-boundary). $\mathbf{F} = (P, Q)$ alanının skaler rotasyoneli $\operatorname{curl} \mathbf{F} = Q_x - P_y$ ifadesidir (@def:scalar-curl).
- Green teoremi, $D$'yi içeren bir açık kümede $C^1$ sınıfından olan bir vektör alanı için $\int_{\partial D} P \, dx + Q \, dy = \iint_D (Q_x - P_y) \, dA$ eşitliğini verir. Bir dikdörtgen için bu eşitlik, her doğru üzerinde analizin temel teoreminden ve Fubini teoreminden çıkar (@thm:green-rectangle).
- Aynı ispat, $x$ ekseni üzerindeki iki grafik arasında ve $y$ ekseni üzerindeki iki grafik arasında kalan bir temel bölge için de işler (@def:elementary-region, @thm:green-elementary).
- Temel parçalara kesilen bir bölgede iç kenarlar üzerindeki eğrisel integraller birbirini götürür, çünkü iki parça her kenar boyunca zıt yönlerde ilerler (@prop:green-pieces). Dairesel halka için bu, $\int_{C_2} - \int_{C_1} = \iint_A \operatorname{curl} \mathbf{F} \, dA$ eşitliğini verir.
- Basit kapalı bir eğri düzlemi bir içe ve bir dışa ayırır (@thm:jordan-curve) ve Green teoremi, delikler olsa bile, parçalı $C^1$ basit kapalı bir eğrinin içi için geçerlidir (@thm:green-general).
- Açı alanının skaler rotasyoneli 0'dır, ama orijini çevreleyen her basit kapalı eğri boyunca integrali $2\pi$'dir. Bu alan orijinde tanımlı olmadığı için Green teoremi orada uygulanamaz (@prop:green-angle-field).
- Bir bölgenin alanı $\int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \tfrac{1}{2} \int_{\partial D} x \, dy - y \, dx$ ifadesidir (@prop:area-line-integral). Bir çokgen için bu, $\tfrac{1}{2} \sum (x_i y_{i+1} - x_{i+1} y_i)$ ayakkabı bağı formülünü verir (@prop:shoelace, @alg:shoelace). Planimetre de aynı türden bir eğrisel integrali mekanik olarak hesaplar.
- $\int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds$ dolaşımı skaler rotasyonelin integralidir. $\int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds$ akısı ise $\operatorname{div} \mathbf{F} = P_x + Q_y$ diverjansının integralidir (@def:flux-plane, @def:divergence-plane, @prop:green-flux-form). Skaler rotasyonel birim alan başına dolaşımdır, diverjans ise birim alan başına akıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | $\mathbf{F}$ vektör alanının rotasyoneli; düzlemde $\mathbf{F} = (P, Q)$ için $Q_x - P_y$ fonksiyonu | @sec:green-rectangle |
| $\operatorname{div} \mathbf{F}$ | $\mathbf{F}$ vektör alanının diverjansı, koordinatlarının kısmi türevlerinin toplamı | @sec:green-flux |
