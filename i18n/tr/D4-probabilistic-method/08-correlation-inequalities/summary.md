---
title: "Özet"
source: content/D4-probabilistic-method/08-correlation-inequalities/summary.md
source_hash: "27353cbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $[n]$'nin alt kümelerinden oluşan bir yukarı küme, kümelerinin her birini kapsayan her kümeyi, bir aşağı küme ise kümelerinin her birinin her alt kümesini içerir.
- Harris eşitsizliği: bir $\mu_p$ çarpım ölçüsü altında, ikisi de artan ya da ikisi de azalan iki fonksiyon için $\mathbb{E}[fg] \ge \mathbb{E}[f] \, \mathbb{E}[g]$'dir. Artan bir fonksiyon ile azalan bir fonksiyon için ters yöndeki eşitsizlik geçerlidir.
- $[n]$'nin alt kümelerinden oluşan iki yukarı küme ya da iki aşağı küme için $2^n \, |\mathcal{A} \cap \mathcal{B}| \ge |\mathcal{A}| \, |\mathcal{B}|$'dir ve $k$ kesişen ailenin birleşiminde en çok $2^n - 2^{n-k}$ küme vardır.
- Dört fonksiyon teoremi: bütün $S, T$ için $\alpha(S) \, \beta(T) \le \gamma(S \cup T) \, \delta(S \cap T)$ ise $\alpha(\mathcal{A}) \, \beta(\mathcal{B}) \le \gamma(\mathcal{A} \vee \mathcal{B}) \, \delta(\mathcal{A} \wedge \mathcal{B})$ olur. Dört fonksiyonun hepsi $1$'e eşit olduğunda $|\mathcal{A}| \, |\mathcal{B}| \le |\mathcal{A} \vee \mathcal{B}| \, |\mathcal{A} \wedge \mathcal{B}|$ verir.
- FKG eşitsizliği, Harris eşitsizliğini, etkileşimleri pozitif olan Ising modeli gibi log-süpermodüler ölçülere genişletir; bu koşul olmadan, $G(3, 2)$'deki gibi, bozulabilir. Holley eşitsizliği iki ölçüyü karşılaştırır.
- Van den Berg ve Kesten eşitsizliği gereğince, iki artan olay ayrık nokta kümeleri üzerinde en çok olasılıklarının çarpımı kadar olasılıkla gerçekleşir.
- Düzgün dağılımlı bir kapsayan ağacın ayrıtları negatif korelasyonludur; rastgele bir mükemmel eşlemenin ayrıtlarında ise korelasyonun sabit bir işareti yoktur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_p$ | $[n]$'nin alt kümeleri üzerinde, olasılıkları $p_i$ olan çarpım ölçüsü | @sec:corr-opening |
| $\mathcal{A} \vee \mathcal{B}$ | $S \in \mathcal{A}$, $T \in \mathcal{B}$ olan $S \cup T$ birleşimlerinin ailesi | @sec:corr-four-functions |
| $\mathcal{A} \wedge \mathcal{B}$ | $S \in \mathcal{A}$, $T \in \mathcal{B}$ olan $S \cap T$ kesişimlerinin ailesi | @sec:corr-four-functions |
| $\square$ | iki küme ailesinin ayrık gerçekleşmesi | @sec:corr-bk |
