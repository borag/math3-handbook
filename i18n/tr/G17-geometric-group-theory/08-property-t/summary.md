---
title: Özet
source: content/G17-geometric-group-theory/08-property-t/summary.md
source_hash: "7778add4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $(S, \varepsilon)$-değişmez vektörü olan her üniter temsilin $\neq 0$ olan bir sabit vektörü varsa, $(S, \varepsilon)$ ikilisi $G$'nin bir Kazhdan çiftidir (@def:kazh-pair). $G$'nin böyle bir çifti varsa $G$, (T) özelliğine sahiptir (@def:kazh-property-t). Bu durumda sabit vektör, hemen hemen değişmez olan vektöre yakındır (@lem:kazh-near).
- (T) özelliğine sahip bir grup sonlu üreteçlidir (@thm:kazh-generated) ve değişmelileştirmesi sonludur (@cor:kazh-abelian). Grup amenabl ise sonludur (@thm:kazh-amenable).
- Sonlu üreteçli bir grup için (T) özelliği, bir Hilbert uzayı üzerindeki her afin izometrik etkinin bir sabit noktasının olmasıyla aynı şeydir (@thm:kazh-delorme-guichardet). Bu yüzden grup, üzerinde ters çevirme olmadan etki ettiği her ağaçta bir köşeyi sabit bırakır (@cor:kazh-fa).
- Link çizgesi bağlantılı ve $\lambda_1 > \frac12$ ise $G$, (T) özelliğine sahiptir (@thm:kazh-zuk, @cor:kazh-triangular). Yedi üreteçli sonsuz bir grup buna örnektir (@ex:kazh-seven).
- $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ ile $\mathbb{Z}^2$ çifti göreli (T) özelliğine sahiptir (@thm:kazh-relative). Sınırlı üretilme ile birlikte bundan $SL(3, \mathbb{Z})$ grubunun (T) özelliğine sahip olduğu çıkar (@thm:kazh-sl3).
- (T) özelliğine sahip bir grubun sonlu bölümleri, mertebeleri sonsuza gidiyorsa bir genişletici ailesi oluşturur (@thm:kazh-margulis).
- $\Delta^2 - \varepsilon\Delta$, $\mathbb{R}[G]$ içinde bir kareler toplamı ise $G$, (T) özelliğine sahiptir (@prop:kazh-ozawa). Sayısal bir çözümün küçük bir hatası, $\varepsilon$ sayısının yalnızca küçük bir kısmına mal olur (@prop:kazh-rounding).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{H}^G$ | $\mathcal{H}$ uzayının $G$ tarafından sabit bırakılan vektörleri | @sec:kazh-pairs |
| $\alpha(g)$ | bir afin izometri, $x \mapsto \pi(g)x + b(g)$ | @sec:kazh-affine |
| $b(g)$ | koçevrim, $0$'ın $\alpha(g)$ altındaki görüntüsü | @sec:kazh-affine |
| $L(S)$ | $S$ kümesinin link çizgesi | @sec:kazh-zuk |
| $\lambda_1$ | $1 - A$ operatörünün en küçük pozitif özdeğeri | @sec:kazh-zuk |
| $\mu_v$ | $v$ vektörünün $\mathbb{T}^2$ simidi üzerindeki ölçüsü | @sec:kazh-sl3 |
| $e(x)$ | $e^{2\pi ix}$ sayısı | @sec:kazh-sl3 |
| $\Gamma(G/N)$ | $G/N$ bölümünün Cayley çizgesi | @sec:kazh-expanders |
| $\mathbb{R}[G]$ | $G$'nin grup halkası | @sec:kazh-computer |
| $\Delta$ | grup halkasının $\lvert S \rvert - \sum_{s \in S} s$ elemanı | @sec:kazh-computer |
