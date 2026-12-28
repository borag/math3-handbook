---
title: Özet
source: content/D14-computational-complexity/12-hardness-of-approximation/summary.md
source_hash: "baf81cef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sırt çantası probleminin, süresi girdinin uzunluğunun ve $1/\varepsilon$'un bir polinomu olan bir şeması vardır (@prop:inap-knapsack). Keyfî uzaklıklı gezgin satıcı probleminin, $\mathrm{P} \neq \mathrm{NP}$ ise, $n$'ye göre polinom zamanda hesaplanan hiçbir $\rho(n)$ oranı yoktur (@prop:inap-tsp).
- $\mathrm{Gap}_{c, s}(P)$ $\mathrm{NP}$-zorsa ve $\mathrm{P} \neq \mathrm{NP}$ ise $P$ için hiçbir yaklaşım algoritmasının $s \leq \rho c$ (en büyükleme) ya da $s \geq \rho c$ (en küçükleme) olan bir $\rho$ oranı yoktur (@lem:inap-gap).
- Her değişkenin az geçtiği MAX-3SAT, sınırlı dereceli bağımsız küme ve köşe örtüsü ile MAX-CUT APX-zordur. Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise şemaları yoktur (@thm:inap-apx-hard, @lem:inap-l-reduction).
- $\lambda(G) \leq \lambda \leq d$ olan $d$-düzenli bir çizgenin düzgün dağılımlı rastgele bir köşesinde $t$ adımlı bir rastgele yürüyüşe başlayın. Yürüyüş, köşelerin $\mu$ oranını içeren bir kümede en çok $\mu(\mu + \frac{\lambda}{d}(1 - \mu))^t$ olasılıkla kalır (@lem:inap-expander-walk).
- $\mathrm{P} \neq \mathrm{NP}$ ise, bir $\delta > 0$ için hiçbir yaklaşım algoritması $N$ köşeli çizgelerde $N^{-\delta}$ oranıyla klik bulmaz (@thm:inap-clique).
- Raz teoremi gereğince, $0 < \eta < 1$ olan her $\eta$ için öyle sabit alfabeler vardır ki bunlar için, değeri $1$ olan etiket örtüsü örneklerini değeri en çok $\eta$ olanlardan ayırt etmek $\mathrm{NP}$-zordur (@cor:inap-label-cover). Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise küme örtüsünün sabit oranı yoktur (@cor:inap-set-cover).
- Håstad teoremi gereğince, $\mathrm{P} \neq \mathrm{NP}$ ise şu oranlar her $\varepsilon > 0$ için olanaksızdır: MAX-3SAT için $\frac78 + \varepsilon$, köşe örtüsü için $\frac76 - \varepsilon$ ve paralel ayrıtlı MAX-CUT için $\frac{16}{17} + \varepsilon$ (@cor:inap-hastad).
- $w_{ij} \geq 0$ ağırlıkları ve $\varepsilon \in (0, \frac12)$ rasyonel olsun. Yarı tanımlı programlar hakkındaki @eq:inap-accuracy olgusu gereğince, rastgele bitli ve polinom zamanlı bir algoritma, ortalama ağırlığı en az $(\alpha - \varepsilon)\, \mathrm{maxcut}(G)$ olan bir kesim bulur. Burada $\alpha = 0.878567\dots$'dir (@thm:inap-goemans-williamson).
- Tek çözümlü oyunlar sanısı doğruysa, her $\varepsilon > 0$ için $\alpha + \varepsilon$ oranı MAX-CUT için $\mathrm{NP}$-zordur (@thm:inap-kkmo).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{opt}(x)$ | $x$'in uygun bir çözümünün en iyi değeri | @sec:inap-ratios |
| $\rho$ | yaklaşım oranı | @sec:inap-ratios |
| $\varepsilon_0$ | MAX-3SAT'ın hayır örneklerinde ihlal edilen tümcelerin oranı | @sec:inap-gaps |
| $\mathrm{Gap}_{c, s}(P)$ | sınırları $c$ ve $s$ olan aralık problemi | @sec:inap-gaps |
| $\Gamma$, $\mathrm{val}(\Gamma)$ | bir etiket örtüsü örneği ve değeri | @sec:inap-label-cover |
| $\Gamma^k$ | aynı anda $k$ soru sorulan oyun | @sec:inap-label-cover |
| $\mathrm{sdp}(G)$ | vektör programının en büyük değeri | @sec:inap-goemans-williamson |
| $\alpha$ | rastgele düzlemin $0.878567\dots$ oranı | @sec:inap-goemans-williamson |
