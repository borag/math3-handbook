---
title: "Özet"
source: content/G7-algebraic-varieties/10-grassmannians/summary.md
source_hash: "834fec38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $k^n$'nin $r$ boyutlu alt uzayları bir projektif varyetenin, Grassmann varyetesinin noktalarıdır. Bir alt uzay Plücker koordinatlarına, yani satırları bir taban olan bir matrisin $r \times r$ minörlerine gider (@thm:grsm-embedding).
- $p_I \ne 0$ haritaları $\mathbb{A}^{r(n - r)}$ afin uzaylarıdır. Demek ki $\mathrm{Gr}(r, n)$ pürüzsüz, indirgenemez ve rasyoneldir, boyutu $r(n - r)$'dir (@prop:grsm-charts).
- $\mathbb{P}^3$'ün doğruları, $\mathbb{P}^5$ içindeki $Q = 0$ Klein kuadriğini oluşturur. İki doğru ancak ve ancak $B(p, p') = 0$ ise kesişir ya da eşittir. Kuadrikteki düzlemler $\Pi_a$ ve $\Pi_h$ kümeleridir, doğruları ise doğru demetleridir (@prop:grsm-klein).
- Bir üzerinde bulunma varyetesi, verilen bir konumdaki ikililerden oluşur. Bir izdüşümün lifleri onun boyutunu verir ve indirgenemez olduğunu gösterir, öteki izdüşüm ise soruyu yanıtlar (@prop:grsm-incidence).
- $\mathbb{P}^3$ içindeki $3$ dereceli her yüzey bir doğru içerir, genel bir yüzey ise yalnızca sonlu sayıda doğru içerir. $d \ge 4$ dereceli genel bir yüzey hiç doğru içermez (@thm:grsm-lines-surfaces).
- İndirgenmiş basamak biçimi, alt uzayları $\binom{n}{r}$ Schubert hücresine ayırır ve her hücre bir afin uzaydır. $\mathbb{F}_q$ üzerinde bu, alt uzayların sayısını verir (@thm:grsm-cells).
- $\Delta \ne 0$ ise $\mathbb{P}^3$ içinde verilen dört doğruyu tam iki doğru keser. Uygun koordinatlarda transversaller $2 \times 2$ bir matrisin özdoğrularına aittir (@thm:grsm-four-lines).
- Schubert hesabı “ve”yi çarpım, “ya da”yı toplam olarak yazar. $\mathbb{P}^3$'ün doğruları için $\sigma_1^4 = 2\sigma_{22}$ verir (@prop:grsm-rules). Karakteristik $0$'da sayılar, her Grassmann varyetesinde genel bayraklar için doğrudur (@thm:grsm-schubert, ispatsız).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T_a$ | $[sa : ta]$ noktalarının doğrusu; $L_1$, $L_2$ ve $L_3$'ün bir ortak transversali | @sec:grsm-opening |
| $\mathrm{Gr}(r, n)$ | Grassmann varyetesi, $k^n$'nin $r$ boyutlu alt uzaylarının varyetesi | @sec:grsm-variety |
| $p_I$, $p_{ij}$ | bir alt uzayın, bir doğrunun Plücker koordinatları | @sec:grsm-variety |
| $G_I$ | $p_I \ne 0$ haritası | @sec:grsm-variety |
| $Q$ | Klein kuadriğinin kuadratik formu | @sec:grsm-klein |
| $B$ | $Q$'nun simetrik çift doğrusal formu | @sec:grsm-klein |
| $\Pi_a$, $\Pi_h$ | $a$ noktasından geçen doğrular, $h$ düzlemindeki doğrular | @sec:grsm-klein |
| $\mathrm{Fl}(r_1, \dots, r_m; n)$ | bu boyutlardaki alt uzay zincirlerinin varyetesi | @sec:grsm-incidence |
| $\mathcal{L}(X)$ | $X$ yüzeyi üzerindeki doğruların varyetesi | @sec:grsm-lines |
| $C_I$ | pivotları $I$ olan alt uzayların Schubert hücresi | @sec:grsm-schubert |
| $d(I)$ | $C_I$ hücresinin boyutu | @sec:grsm-schubert |
| $X_I$ | Schubert varyetesi, $C_I$'nın kapanışı | @sec:grsm-schubert |
| $\Delta$ | dört doğrunun tam iki transversali olup olmadığına karar veren determinant | @sec:grsm-four-lines |
| $\sigma_1$, $\sigma_2$, $\sigma_{11}$, $\sigma_{21}$, $\sigma_{22}$ | Schubert hesabında bir doğru üzerindeki koşullar | @sec:grsm-four-lines |
