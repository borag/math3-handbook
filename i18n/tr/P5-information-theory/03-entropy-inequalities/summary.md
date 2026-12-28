---
title: Özet
source: content/P5-information-theory/03-entropy-inequalities/summary.md
source_hash: "ff5035a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $S \mapsto H(X_S)$ fonksiyonu boş kümede 0'dır, azalmaz ve altmodülerdir (@thm:shea-submodular).
- Han eşitsizliği: $(n - 1) H(X_1, \ldots, X_n) \le \sum_i H(X_{\setminus i})$ (@thm:shea-han). $k$ değişkenin değişken başına ortalama entropisi $k$ arttıkça artmaz; öteki bütün değişkenler biliniyorken ise azalmaz (@thm:shea-han-averages).
- Shearer eşitsizliği: her indis $S_j$ kümelerinin en az $t$ tanesinde bulunuyorsa $t H(X) \le \sum_j H(X_{S_j})$ olur (@thm:shea-shearer). Ağırlıklı bir biçimi vardır (@cor:shea-weighted).
- Düzgün dağılımlı rastgele bir eleman bunu bir sayıma dönüştürür: $|A|^t \le \prod_j |A_{S_j}|$ (@cor:shea-projections).
- $m$ ayrıtlı bir çizgenin en çok $\frac{\sqrt2}3 m^{3/2}$ üçgeni vardır (@prop:shea-triangles) ve $F$'den ona en çok $(2m)^{\rho(F)}$ homomorfizma vardır (@thm:shea-friedgut-kahn).
- Derecesi $d$ olan $N$ köşeli iki parçalı bir çizgenin en çok $(2^{d+1} - 1)^{N/(2d)}$ bağımsız kümesi vardır (@thm:shea-kahn).
- Satır dereceleri $r_i$ olan iki parçalı bir çizgenin en çok $\prod_i (r_i!)^{1/r_i}$ mükemmel eşlemesi vardır (@thm:shea-bregman). İspat satırları rastgele bir sırayla açığa çıkarır.
- Değişmeli bir gruptaki bağımsız $X, Y, Z$ için $H(X - Z) + H(Y) \le H(X - Y) + H(Y - Z)$ olur (@thm:shea-ruzsa). Bu, entropik Ruzsa uzaklığının üçgen eşitsizliğidir (@prop:shea-ruzsa-distance).
- Dört değişken için altmodülerlikten çıkmayan eşitsizlikler vardır (@thm:shea-zhang-yeung, @prop:shea-not-entropic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X_S$ | $i \in S$ olan $X_i$ değişkenlerinin listesi | @sec:shea-submodular |
| $X_{\setminus i}$ | $X_i$ dışındaki bütün değişkenlerin listesi | @sec:shea-han |
| $h_k$, $g_k$ | $k$ değişkenin değişken başına ortalama entropisi, ötekiler koşul olmadan ve koşul olarak | @sec:shea-han |
| $A_S$ | bir $A$ vektörler kümesinin $S$'deki koordinatlar üzerine izdüşümü | @sec:shea-shearer |
| $\hom(F, G)$ | $F$'nin köşelerinden $G$'nin köşelerine giden ve ayrıtları ayrıtlara gönderen dönüşümlerin sayısı | @sec:shea-triangles |
| $\rho(F)$ | $F$'nin bir kesirli ayrıt örtüsünün en küçük toplam ağırlığı | @sec:shea-triangles |
| $i(G)$ | $G$'nin bağımsız kümelerinin sayısı | @sec:shea-kahn |
| $N(v)$ | $v$'nin komşularının kümesi | @sec:shea-kahn |
| $q_v$ | $v$'nin hiçbir komşusunun rastgele kümede olmaması olasılığı | @sec:shea-kahn |
| $N_i(\sigma, \tau)$ | $i$ satırının sırası geldiğindeki serbest sütunlarının sayısı | @sec:shea-bregman |
| $d(X, Y)$ | entropik Ruzsa uzaklığı | @sec:shea-sums |
