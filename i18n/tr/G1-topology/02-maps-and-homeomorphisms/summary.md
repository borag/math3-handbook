---
title: Özet
source: content/G1-topology/02-maps-and-homeomorphisms/summary.md
source_hash: "e2dc1a20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her açık kümenin ters görüntüsü açık olduğunda bir $f \colon X \to Y$ dönüşümüne sürekli denir (@def:tmap-continuous). Bu koşul şunların her birine denktir: her kapalı kümenin ters görüntüsü kapalıdır; $f$ her noktada süreklidir; bir tabanın her üyesinin ters görüntüsü açıktır (@thm:tmap-equivalent-forms). Metrik uzaylar için bu, N3'teki sürekliliktir.
- Sabit dönüşümler, birim dönüşüm ve sürekli dönüşümlerin bileşkeleri süreklidir (@prop:tmap-composition), kısıtlamalar da öyledir. Sonlu bir kapalı örtünün ya da bir açık örtünün kümeleri üzerinde sürekli olan ve kümelerin buluştuğu yerde uyuşan dönüşümler, yapıştırılınca sürekli bir dönüşüm verir (@thm:tmap-pasting). Bir alt tabanı test etmek yeterlidir (@prop:tmap-subbasis-test).
- Homeomorfizma, sürekli bir tersi olan sürekli bir birebir örten dönüşümdür. $X \cong Y$ yazımı, böyle bir dönüşümün var olduğunu belirtir (@def:tmap-homeomorphism). $(0, 1)$ aralığı $\mathbb{R}$'ye homeomorftur; bir noktası çıkarılmış çember de stereografik izdüşümle $\mathbb{R}$'ye homeomorftur (@prop:tmap-stereographic). $[0, 1)$ aralığını çembere saran dönüşüm sürekli bir birebir örten dönüşümdür ama homeomorfizma değildir (@ex:tmap-wrap). Gömme, kendi görüntüsü üzerine bir homeomorfizmadır (@def:tmap-embedding).
- Açık dönüşümler açık kümeleri açık kümelere, kapalı dönüşümler kapalı kümeleri kapalı kümelere gönderir (@def:tmap-open-map, @def:tmap-closed-map). Sürekli bir birebir örten dönüşüm, ancak ve ancak açık olduğunda homeomorfizmadır; aynı şekilde ancak ve ancak kapalı olduğunda da homeomorfizmadır (@prop:tmap-open-bijection). Düzlemin bir doğru üzerine izdüşümü açıktır ama kapalı değildir (@ex:tmap-projection).
- $f_i \colon X \to Y_i$ dönüşümlerinin başlangıç topolojisi, bunları sürekli yapan en kaba topolojidir. Bu topolojiye giden bir dönüşüm, $f_i$ ile bileşkeleri sürekli olduğunda süreklidir (@thm:tmap-initial-universal). $g_i \colon X_i \to Y$ dönüşümlerinin varış topolojisi en ince topolojidir. Bu topolojiden çıkan bir dönüşüm, $g_i$ ile bileşkeleri sürekli olduğunda süreklidir (@thm:tmap-final-universal).
- Sürekli dönüşümler dizilerin limitlerini korur (@prop:tmap-sequential). Sayılabilir tümleyenler topolojisindeki doğrudan ayrık topolojideki doğruya giden birim dönüşüm bunları korur ama sürekli değildir (@ex:tmap-cocountable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X \cong Y$ | $X$ ve $Y$ uzayları homeomorftur | @sec:tmap-homeomorphisms |
| $f^{-1}(V)$ | $V$'nin $f$ altındaki ters görüntüsü, $f$'nin $V$'ye gönderdiği noktalar | @sec:tmap-continuity |
