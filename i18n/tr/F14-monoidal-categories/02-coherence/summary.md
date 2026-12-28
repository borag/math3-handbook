---
title: Özet
source: content/F14-monoidal-categories/02-coherence/summary.md
source_hash: "42dadbab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sözcük, harflerden ve $I$'dan oluşan parantezli bir ifadedir. Düz sözcüğü, harflerinin dizisidir (@def:mlch-word). Serbest monoidal kategori $\mathcal{F}(S)$'nin nesneleri sözcükler, morfizmaları ise $\alpha$, $\lambda$ ve $\rho$'nun formel bileşkeleridir (@def:mlch-free). Bir monoidal kategoride $X_s$ nesnelerinin bir seçimi, $\mathcal{F}(S)$'den çıkan tek bir katı monoidal funktör verir (@prop:mlch-free).
- Modül endofunktörü, $\gamma \colon F(X) \otimes Y \to F(X \otimes Y)$ izomorfizmaları ve iki kural ile birlikte bir $F$ funktörüdür (@def:mlch-module-endofunctor). Bunların ikisi arasındaki bir morfizma, $I$'daki değeriyle belirlenir (@lem:mlch-value). Bunlar bileşke altında bir katı monoidal kategori $\mathcal{E}(\mathcal{C})$ oluşturur (@prop:mlch-endofunctors-strict).
- Bir katı monoidal kategoride $\alpha$, $\lambda$ ve $\rho$ birim morfizmalardır (@def:mlch-strict). $A \mapsto A \otimes -$ funktörü $\mathcal{C}$'den $\mathcal{E}(\mathcal{C})$'ye bir monoidal denkliktir, bu yüzden her monoidal kategori katı bir monoidal kategoriye denktir (@thm:mlch-strictification).
- Düz sözcükleri aynı olan iki sözcük arasında tek bir formel morfizma vardır, yalın sözcükleri farklı olan sözcükler arasında ise hiç yoktur (@thm:mlch-coherence). Bu yüzden her formel diyagram her monoidal kategoride değişmelidir (@cor:mlch-diagrams).
- Teorem, iki sözcüğün rastlantıyla aynı değeri aldığı ya da başka dönüşümlerin geçtiği diyagramlar hakkında hiçbir şey söylemez (@ex:mlch-not-formal). Çarpımların hiçbir seçimi için sayılabilir kümelerin bir iskeleti katı değildir (@prop:mlch-isbell). Bazı monoidal kategoriler, hem katı hem iskeletsel olan bir monoidal kategoriye denk değildir (@prop:mlch-skeletal).
- Bir gevşek monoidal funktör için $F(X_1), \dots, F(X_n)$ çarpanlarından bunların çarpımının $F$ altındaki görüntüsüne gitmenin bütün yolları aynı sonucu verir (@thm:mlch-iterated). Her güçlü monoidal funktör, her iki kategorinin katılaştırılmasından sonra katı bir funktör olur (@prop:mlch-strict-functor).
- $n$ çarpan için, bütün parantezlerin solda olduğu durumdan bütün parantezlerin sağda olduğu duruma giden bir yolun adım sayısı $n - 2$ ile $(n - 1)(n - 2)/2$ arasındadır (@prop:mlch-routes). Parantezlemeler asosiyahedronun noktalarıdır.
- Tutarlılık teoreminin iki ispatı daha vardır. Biri, parantezlemeler çizgesinin yüzlerini beşgenle ve karelerle kapatır. Öbürü her sözcüğü normal biçimine getirir ve Mathlib bunu `monoidal` taktiği için kullanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\bar v$ | bir $v$ sözcüğünün yalın sözcüğü, yani harflerinin dizisi | @sec:mlch-formal |
| $r(p)$ | bir $p$ dizisinin, bütün parantezleri sağda olan normal biçimi | @sec:mlch-formal |
| $\mathcal{F}(S)$ | $S$ kümesi üzerindeki serbest monoidal kategori | @sec:mlch-formal |
| $\operatorname{ev}_X$ | $\mathcal{F}(S)$'den çıkan ve her $s$ harfini $X_s$'ye gönderen katı funktör | @sec:mlch-formal |
| $v(X)$ | $\operatorname{ev}_X(v)$ nesnesi, yani $X_s$ nesnelerinin bir çarpımı | @sec:mlch-formal |
| $(F, \gamma)$ | yapı dönüşümleriyle birlikte bir modül endofunktörü | @sec:mlch-cayley |
| $\mathcal{E}(\mathcal{C})$ | $\mathcal{C}$'nin modül endofunktörlerinin katı monoidal kategorisi | @sec:mlch-cayley |
| $\Lambda$ | $A \mapsto A \otimes -$ denkliği, $\mathcal{C}$'den $\mathcal{E}(\mathcal{C})$'ye | @sec:mlch-strictification |
| $\varphi_v$ | bir monoidal funktörün $v$ sözcüğü için standart dönüşümü | @sec:mlch-functors |
| $[\mathbf{X}]$ | nesnelerden oluşan bir $\mathbf{X}$ dizisinin, bütün parantezleri sağda olan çarpımı | @sec:mlch-functors |
| $m(w)$ | bir $w$ sözcüğünün, her adımın azalttığı ölçüsü | @sec:mlch-rewriting |
