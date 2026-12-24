---
title: Özet
source: content/G17-geometric-group-theory/07-amenability/summary.md
source_hash: "3c616743"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $h(G, S)$, boştan farklı sonlu kümeler üzerinde $|\partial F| / |F|$ oranının en büyük alt sınırıdır (@def:amen-constant). Sonlu üreteçli bir grup, $h(G, S) = 0$ ise amenabldır (@def:amen-group). Bu, $S$'ye bağlı değildir ve bir kuazi izometri bunu korur (@thm:amen-invariant).
- $F_2$ için, $c$ parçalı bir kümede $|\partial F| = 2|F| + 2c$ olur (@prop:amen-tree-boundary), dolayısıyla $h = 2$'dir. Üstelden yavaş büyüyen gruplar amenabldır (@prop:amen-growth).
- $G$ ancak ve ancak değişmez sonlu toplamsal bir ölçüsü varsa amenabldır (@thm:amen-measure). Sonlu üreteçli olmayan gruplar için tanım budur.
- $G$ ancak ve ancak her değeri iki kez alan sınırlı uzaklıklı bir $G \to G$ dönüşümü varsa amenabl değildir (@thm:amen-two-to-one); yine ancak ve ancak $G$ paradoksal ise amenabl değildir (@thm:amen-tarski).
- Amenabl grupların alt grupları, bölümleri, genişlemeleri ve yönlendirilmiş birleşimleri amenabldır (@thm:amen-closure). Çözülebilir gruplar amenabldır, rankı $2$ olan serbest bir alt grubu bulunan gruplar ise amenabl değildir.
- $\kappa = h/|S|$ olmak üzere $\frac12\kappa^2 \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa$ olur (@thm:amen-cheeger). Dolayısıyla $G$ ancak ve ancak $\|A\| = 1$ ise amenabldır (@thm:amen-kesten). $F_2$ için norm $\frac{\sqrt3}{2}$'dir (@prop:amen-free-norm).
- Geri dönüş olasılıklarının $p_{2n}(1)^{1/2n}$ kökleri artarak $\|A\|$ değerine yakınsar (@thm:amen-return).
- Karakteristik $0$'da bir doğrusal grup ancak ve ancak çözülebilir bir alt grubunun indeksi sonlu ise amenabldır (@thm:amen-tits, ispatsız verildi). Genel olarak serbest bir alt grup gerekli değildir (@thm:amen-monod, ispatsız verildi), ama $F_2$'nin sınırlı hareketlerle serbest bir etkisi gereklidir (@thm:amen-whyte, ispatsız verildi).
- Sonlu parçalar $\|A\|$ için alt sınırlar verir (@prop:amen-finite-bounds).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\partial F$ | bir ucu $F$'nin içinde, bir ucu dışında olan ayrıtlar | @sec:amen-opening |
| $h(G, S)$ | izoperimetrik sabit | @sec:amen-isoperimetric |
| $N_m(F)$ | $F$'ye uzaklığı en çok $m$ olan noktalar | @sec:amen-isoperimetric |
| $b(m)$ | $B(m)$ yuvarının eleman sayısı | @sec:amen-isoperimetric |
| $\mu(A)$ | $A$'nın değişmez sonlu toplamsal bir ölçüsü | @sec:amen-measures |
| $\int f \, d\mu$ | sınırlı bir $f$ fonksiyonunun integrali | @sec:amen-measures |
| $A f$ | $f$'nin komşular üzerindeki ortalaması | @sec:amen-kesten |
| $\kappa$ | $h(G, S)/\lvert S \rvert$ oranı | @sec:amen-kesten |
| $p_n(x)$ | rastgele yürüyüşün $n$ adımdan sonra $x$'te olma olasılığı | @sec:amen-walks |
| $\delta_x$ | $x$'te $1$, başka her yerde $0$ olan fonksiyon | @sec:amen-walks |
| $\lambda_R$ | $\lVert A \rVert$ için $B(R)$ yuvarından elde edilen alt sınır | @sec:amen-computing |
