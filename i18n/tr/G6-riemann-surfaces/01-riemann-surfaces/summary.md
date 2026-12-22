---
title: "Özet"
source: content/G6-riemann-surfaces/01-riemann-surfaces/summary.md
source_hash: "a7123196"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Riemann yüzeyi, sayılabilir bir tabanı ve maksimal bir holomorf atlası olan bağlantılı bir Hausdorff uzayıdır. Yönlendirilebilir pürüzsüz bir yüzeydir, çünkü holomorf bir geçiş dönüşümünün Jacobi determinantı $|f'|^2 > 0$'dır (@def:rsurf-complex-chart, @def:rsurf-holomorphic-atlas, @def:rsurf-riemann-surface, @prop:rsurf-orientable).
- İlk örnekler $\mathbb{C}$'nin açık kümeleri, haritaları $z$ ve $1/z$ olan $\mathbb{P}^1$ küresi ve bölüm dönüşümü bir örtü olan $\mathbb{C}/\Lambda$ simitleridir (@ex:rsurf-sphere, @ex:rsurf-torus).
- Meromorf bir fonksiyonun bir noktadaki mertebesi haritaya bağlı değildir. Kompakt bir yüzey üzerindeki holomorf bir fonksiyon sabittir. $\mathbb{P}^1$ üzerindeki meromorf fonksiyonlar rasyonel fonksiyonlardır ve mertebelerinin toplamı $0$'dır (@def:rsurf-meromorphic, @thm:rsurf-compact-constant, @prop:rsurf-sphere-functions).
- Holomorf bir dönüşüm uygun haritalarda $z \mapsto z^k$ olarak okunur. Demek ki açıktır ve kompakt bir yüzeyden giden bir dönüşüm örtendir ya da sabittir. Meromorf fonksiyonlar, $\mathbb{P}^1$'e giden, $\infty$ sabiti dışındaki holomorf dönüşümlerdir (@thm:rsurf-local-normal-form, @thm:rsurf-open-mapping, @prop:rsurf-onto, @prop:rsurf-meromorphic-maps).
- $\mathbb{P}^1$'in otomorfizmaları Möbius dönüşümleri, $\mathbb{C}$'ninkiler ise $az + b$ dönüşümleridir (@thm:rsurf-automorphisms).
- $F(x, y) = 0$; $F$, $F_x$ ve $F_y$'nin ortak sıfırı olmayan bir düzlem eğrisi olsun. Her bağlantılı bileşen, her noktada $x$ ya da $y$ bir harita olmak üzere, bir Riemann yüzeyidir. Pürüzsüz bir projektif eğri kompakttır, bu yüzden bileşenleri kompakt Riemann yüzeyleridir; Fermat eğrileri ve Klein kuartiği pürüzsüzdür. İkinci bir harita $y^2 = x^5 - 1$'i sonsuzda tek bir noktayla kapatır (@thm:rsurf-affine-curve, @thm:rsurf-projective-curve, @prop:rsurf-fermat-klein-smooth, @eq:rsurf-second-chart).
- Kompakt bir Riemann yüzeyi $S^2$'ye ya da $M_g$'ye homeomorftur ve $g$ cinsi $\chi = 2 - 2g$ eşitliğini sağlar. Kürenin cinsi $0$, her simidin cinsi $1$'dir (@def:rsurf-genus, @eq:rsurf-euler-genus).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{P}^1$ | Riemann küresi: $\infty$ noktasıyla birlikte $\mathbb{C}$; haritaları $z$ ve $1/z$ | @sec:rsurf-first-examples |
| $H$ | $\operatorname{Im} z > 0$ üst yarı düzlemi | @sec:rsurf-first-examples |
| $\mathbb{D}$ | $\lvert z \rvert < 1$ birim diski | @sec:rsurf-first-examples |
| $\operatorname{ord}_p f$ | bir $f$ meromorf fonksiyonunun bir $p$ noktasındaki mertebesi | @sec:rsurf-functions |
| $\operatorname{Aut}(X)$ | bir $X$ Riemann yüzeyinin otomorfizmalarının grubu | @sec:rsurf-maps |
| $\mathbb{P}^2$ | karmaşık projektif düzlem, yani $\mathbb{C}^3$ içinde $0$'dan geçen doğrular; homojen koordinatları $(x : y : z)$ | @sec:rsurf-projective-curves |
| $g(X)$ | kompakt bir $X$ Riemann yüzeyinin cinsi | @sec:rsurf-genus |
| $\chi(X)$ | kompakt bir $X$ Riemann yüzeyinin Euler karakteristiği | @sec:rsurf-genus |
