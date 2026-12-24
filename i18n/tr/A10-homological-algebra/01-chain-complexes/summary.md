---
title: "Özet"
source: content/A10-homological-algebra/01-chain-complexes/summary.md
source_hash: "131ffeef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir komplekste $d^2 = 0$'dır ve diferansiyeli dereceyi artırır. Bir zincir kompleksi $C^i = C_{-i}$ ile okunur. Kohomoloji $H^i = Z^i/B^i$'dir (@def:chcx-cohomology) ve komplekslerin çekirdekleri ve tamlığı her derecede ayrı ayrı alınır (@prop:chcx-abelian).
- Herhangi bir Abel kategorisinde bir morfizma, ancak ve ancak hedefine giden her morfizma bir örtüden sonra kaldırılıyorsa epidir (@prop:chcx-covers). Bu kuralla, elemanlarla yapılan bir takip beş lemmasını, yılan lemmasını ve üçe üç lemmasını ispatlar (@thm:chcx-five, @thm:chcx-snake, @lem:chcx-three-by-three).
- Bir homotopi, $f - g = ds + sd$ olan bir $s$ ailesidir (@def:chcx-homotopy). Homotop morfizmalar kohomolojide aynıdır ve her toplamsal funktör homotopileri korur (@prop:chcx-additive-homotopy).
- Bir kuazi izomorfizma, kohomoloji üzerinde bir izomorfizmadır. İki yandan tam funktörler onu korur. Bütün dönüşümleri $2$ olan $\mathbb{Z}/4$ kompleksi asikliktir ve büzülebilir değildir (@prop:chcx-not-contractible).
- Kaydırmada $C[1]^i = C^{i+1}$ ve $d_{C[1]} = -d_C$'dir. $\tau^{\le n}$ ve $\tau^{\ge n}$ kesmeleri kohomolojiyi $n$'nin bir tarafında korur (@prop:chcx-truncation).
- Hom kompleksinin kohomolojisi, $A \to B[n]$ homotopi sınıflarının grubudur (@thm:chcx-hom-cohomology). Tensör çarpımı ile Hom kompleksi eşleniktir ve A6'daki biçimde bir işaret vardır (@thm:chcx-adjunction).
- Bir sütunun solunda ve bir satırın altında $0$ olan, satırları tam bir çift kompleksin toplam kompleksi asikliktir (@thm:chcx-acyclic-rows). Demek ki satırlarda kuazi izomorfizma olan bir morfizma, toplam komplekslerde de bir kuazi izomorfizmadır (@cor:chcx-rows-qis).
- @sec:chcx-signs kısmındaki tablo kitabın işaretlerini içerir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{Ch}(\mathcal{A})$ | bir Abel kategorisindeki komplekslerin kategorisi | @sec:chcx-complexes |
| $\mathsf{K}(\mathcal{A})$ | bir Abel kategorisindeki komplekslerin homotopi kategorisi | @sec:chcx-homotopy |
| $Z^i(C)$, $B^i(C)$, $H^i(C)$ | koçevrimler, kosınırlar, kohomoloji | @sec:chcx-complexes |
| $C[n]$ | $n$ kadar kaydırma | @sec:chcx-shift |
| $\tau^{\le n}C$, $\tau^{\ge n}C$ | $n$'deki kesmeler | @sec:chcx-shift |
| $\sigma^{\le n}C$, $\sigma^{\ge n}C$ | kaba kesmeler | @sec:chcx-shift |
| $\operatorname{Hom}^\bullet(A, B)$ | Hom kompleksi | @sec:chcx-hom-tensor |
| $\operatorname{Tot}(C)$, $\operatorname{Tot}^{\oplus}(C)$, $\operatorname{Tot}^{\Pi}(C)$ | toplamlarla ve çarpımlarla toplam kompleks | @sec:chcx-double |
