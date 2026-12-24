---
title: "Özet"
source: content/G7-algebraic-varieties/01-affine-varieties/summary.md
source_hash: "a475d33a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{A}^n$ üzerindeki Zariski topolojisinin kapalı kümeleri afin varyetelerdir (@def:avar-topology). Bir $E$ kümesinin kapanışı $V(I(E))$'dir.
- Düzlemin kapalı kümeleri şunlardır: düzlemin kendisi ve sonlu bir küme ile bir $V(d)$ kümesinin birleşimleri (@prop:avar-plane-closed).
- İndirgenemez bir varyetenin boş olmayan bir açık alt kümesi yoğundur. Demek ki onun üzerinde geçerli olan bir polinom özdeşliği her yerde geçerlidir (@prop:avar-dense).
- $X$'in kapalı alt varyeteleri $k[X]$'in radikal ideallerine, indirgenemez olanlar asal ideallere, noktalar ise maksimal ideallere karşılık gelir (@thm:avar-dictionary). Topolojisiyle birlikte $X$, $\operatorname{Spec} k[X]$'in kapalı noktalarının uzayıdır (@prop:avar-closed-points).
- Bir varyete, sonlu sayıda indirgenemez bileşenin birleşimidir. Bir hiperyüzey için bunlar, denklemin indirgenemez çarpanlarından gelir (@prop:avar-hypersurface).
- $X \to Y$ polinom dönüşümleri, $k$-cebirlerinin $k[Y] \to k[X]$ homomorfizmalarıyla aynı şeydir (@thm:avar-pullback). Birebir ve örten bir polinom dönüşümü bir izomorfizma olmak zorunda değildir (@ex:avar-cusp).
- İndirgenemez varyetelerin çarpımı indirgenemezdir (@thm:avar-product) ve halkası tensör çarpımıdır (@prop:avar-product-ring). Topolojisi çarpım topolojisinden daha incedir.
- $D(f)$, halkası $k[X]_f$ olan bir afin varyetedir (@prop:avar-principal). $\mathrm{GL}_n(k)$ ve $\mathrm{SL}_n(k)$ grupları afin varyetelerdir.
- $\mathbb{R}$ ve $\mathbb{F}_q$ üzerinde sözlük geçerli değildir. $\mathbb{F}_p$ üzerinde noktalar sayılabilir (@alg:avar-points). Bir resültant, bir $t \mapsto (u(t), v(t))$ eğrisinin denklemini verir (@prop:avar-implicit).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{A}^n$ | $k$ üzerinde $n$ boyutlu afin uzay | @sec:avar-topology |
| $V(J)$ | bir $J$ idealinin ortak sıfırları | @sec:avar-topology |
| $I(X)$, $I_X(Y)$ | bir kümenin, polinomlar arasındaki ve $k[X]$ içindeki ideali | @sec:avar-dictionary |
| $k[X]$ | $X$'in koordinat halkası | @sec:avar-dictionary |
| $\mathfrak{m}_p$ | $p$ noktasının maksimal ideali | @sec:avar-dictionary |
| $\varphi^*$ | bir polinom dönüşümü boyunca geri çekme | @sec:avar-maps |
| $X \times Y$ | iki varyetenin çarpımı | @sec:avar-products |
| $D(f)$ | $f$'nin 0 olmadığı noktalar | @sec:avar-principal |
| $X_f$ | $D(f)$'nin yerini tutan, bir değişken fazlasıyla yazılan kapalı küme | @sec:avar-principal |
| $X(\mathbb{F}_q)$ | $X$'in, koordinatları sonlu bir cisimde olan noktaları | @sec:avar-computing |
