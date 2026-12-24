---
title: Özet
source: content/G17-geometric-group-theory/10-mapping-class-groups/summary.md
source_hash: "0072816f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İki eğrinin kesişme sayısı ancak ve ancak eğrilerin ikigeni yoksa en küçüktür (@thm:mcgs-bigon). Simit üzerinde bu sayı $|ps - qr|$ olur (@prop:mcgs-torus-curves).
- Grup disk için aşikâr, dairesel halka için $\mathbb{Z}$, simit için $\mathrm{SL}(2, \mathbb{Z})$ grubudur (@lem:mcgs-alexander, @prop:mcgs-annulus, @thm:mcgs-torus). Bir sınıf, yüzeyi disklere kesen yayların o sınıf altındaki görüntüleriyle belirlenir (@lem:mcgs-arcs).
- Dehn burguları $i(T_a^k(b), b) = |k|\,i(a, b)^2$ eşitliğini sağlar (@prop:mcgs-twist-formula). Ancak ve ancak $i(a, b) = 0$ ise değişmelidirler (@cor:mcgs-twist-facts); $i(a, b) = 1$ ise örgü bağıntısını sağlarlar (@prop:mcgs-braid-relation).
- Sonlu sayıda burgu $\operatorname{Mod}(S_g)$ grubunu üretir (@thm:mcgs-dehn-lickorish). $g \geq 3$ için fener bağıntısı, her değişmeli bölümün aşikâr olduğunu gösterir (@prop:mcgs-lantern, @thm:mcgs-perfect).
- Homoloji üzerindeki etki, grubu $\mathrm{Sp}(2g, \mathbb{Z})$ üzerine örten olarak gönderir ve çekirdek Torelli grubudur (@thm:mcgs-symplectic, @def:mcgs-torelli).
- Yay çizgesi, bütün yüzeyler için aynı olan bir sabitle hiperboliktir (@thm:mcgs-arc-graph), ama $\operatorname{Mod}(S_g)$ grubu $g \geq 2$ için hiperbolik değildir (@prop:mcgs-not-hyperbolic).
- Bir sınıf periyodik, indirgenebilir ya da sözde Anosov'dur (@thm:mcgs-nielsen-thurston). Simit üzerinde buna iz karar verir (@prop:mcgs-torus-classes).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_g$, $S_{g,n}$ | cinsi $g$ olan kapalı yönlendirilmiş yüzey, işaretli nokta olmadan ve $n$ işaretli noktayla | @sec:mcgs-curves |
| $i(a, b)$ | geometrik kesişim sayısı | @sec:mcgs-curves |
| $x \cdot y$ | cebirsel kesişim sayısı, simit üzerinde $b \cdot a = 1$ olacak şekilde | @sec:mcgs-curves |
| $\operatorname{Mod}(S)$, $\operatorname{PMod}(S)$ | dönüşüm sınıfları grubu ve bu grubun her işaretli noktayı sabit bırakan alt grubu | @sec:mcgs-definition |
| $T_a$ | $a$ etrafındaki sol Dehn burgusu | @sec:mcgs-twists |
| $\mathcal{I}(S_g)$ | Torelli grubu | @sec:mcgs-homology |
| $\mathcal{A}(S)$, $\mathcal{C}(S_g)$ | yay çizgesi ve eğri çizgesi | @sec:mcgs-graphs |
| $\mathcal{P}(a, b)$ | $a$'dan $b$'ye tek boynuzlu at yolu | @sec:mcgs-graphs |
