---
title: Özet
source: content/N2-multivariable-calculus/09-lagrange/summary.md
source_hash: "0e87691d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kısıtlı ekstremum, $f$ fonksiyonunun bir $S$ kümesinin noktaları arasındaki en büyük ya da en küçük değeridir. $S$ çoğu zaman bir $\{g = c\}$ düzey kümesidir (@def:constrained-extremum). Böyle bir noktada $f$'nin gradyanı sıfır olmak zorunda değildir ama gradyan, $S$ içinde o noktadan geçen her eğrinin hız vektörüne ortogonaldir (@prop:lag-curve-velocity).
- $f$ fonksiyonunun $\{g = c\}$ üzerinde $\mathbf{a}$ noktasında yerel bir ekstremumu varsa ve $\nabla g(\mathbf{a}) \ne \mathbf{0}$ ise, bir $\lambda$ sayısı için $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ olur. Bu $\lambda$ sayısına Lagrange çarpanı denir (@thm:lagrange-one-constraint, @def:lagrange-multiplier). İspat, düzey kümesini kapalı fonksiyon teoremiyle bir grafik olarak yazar.
- Adaylar, $L = f - \lambda (g - c)$ Lagrange fonksiyonunun kritik noktaları ile $\nabla g = \mathbf{0}$ olan noktalardır. Kural ikinci tür noktaları aday olarak vermez, oysa bu noktalar uç nokta olabilir (@pit:lag-degenerate).
- Gradyanları $\mathbf{a}$ noktasında doğrusal bağımsız olan $m$ kısıt varsa, $\nabla f(\mathbf{a})$ bu $m$ gradyanın bir bileşimidir (@thm:lagrange-several-constraints). İspat, $\nabla f(\mathbf{a})$ vektörünün $D\mathbf{g}(\mathbf{a})$ matrisinin sıfır uzayına ortogonal olduğunu, dolayısıyla satır uzayında yer aldığını gösterir.
- Çarpan, uç değerin $c$ düzeyiyle değişme hızıdır (@prop:lag-multiplier-rate).
- Çarpanlar, bir elipsoidin içindeki en büyük kutuyu ve bir eğrinin en yakın noktasını bulur ve ortalamalar eşitsizliğini ispatlar (@prop:lag-am-gm). Birim küre üzerinde $\mathbf{x} \cdot A\mathbf{x}$ ifadesinin uç değerleri, $A$ simetrik matrisinin en büyük ve en küçük özdeğerleridir ve özvektörlerde alınır (@prop:rayleigh-quotient-extremum).
- $g \le c$ biçimindeki bir bölgede bir uç nokta, ya içteki bir kritik nokta ya da kenardaki bir noktadır. Kenardaki bir maksimumda $\lambda \ge 0$, bir minimumda $\lambda \le 0$ olur (@prop:lag-boundary-sign). Karush, Kuhn ve Tucker koşulları bunu birkaç eşitsizliğe genişletir (@rem:lag-kkt).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | $f$ ve bir $g = c$ kısıtı için Lagrange fonksiyonu | @sec:lag-theorem |
