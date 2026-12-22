---
title: "Sürekli zamanlı martingaller, güçlü Markov özelliği ve yansıma ilkesi"
source: content/P4-stochastic-processes/12-continuous-martingales/index.md
source_hash: "1194fbec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir yol iki düzey arasında ne kadar kalır ve önce hangi düzeye ulaşır? Bir saatte ne kadar yükseğe çıkar ve son kez ne zaman sıfırda olur? Her soru rastgele bir zamanla ilgilidir. Bu bölüm böyle zamanlar için gereken araçları kurar: sürekli zamanlı martingaller, isteğe bağlı durdurma ve güçlü Markov özelliği. @fig:ctm-map planı gösterir.

Teorinin büyük kısmı, P3'ten sürekli zamana dyadik ızgaralar üzerinden bir limitle geçer. Yeni olan iş koşullardadır. Yollar sağdan sürekli olmalıdır ve $t$'den hemen sonraki anın $t$ anındaki geçmişe ait olup olmadığına karar vermeliyiz.

::: figure fig:ctm-map {fig=p4-ctm-map width=1.0}
Bölümün planı. Üst satırda araçlar, alt satırda Brown hareketi üzerine sonuçlar vardır. Bir ok “şunun için kullanılır” demektir. Güçlü Markov özelliği öteki araçlardan yalnızca @sec:ctm-filtrations kısmındaki durma zamanlarına ihtiyaç duyar. @sec:ctm-dynkin kısmında Brown hareketinin $d \ge 3$ için sonsuza gittiğinin ispatı güçlü Markov özelliğini de kullanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- rastgele bir zamanın bir durma zamanı olup olmadığına ve hangi filtrasyon için olduğuna karar vermek;
- bir martingalin ne zaman càdlàg bir modifikasyonu olduğunu söylemek ve onun için Doob eşitsizliklerini ve isteğe bağlı durdurmayı kullanmak;
- sürüklenmeli bir Brown hareketinin çıkış olasılığını ve ortalama çıkış zamanını hesaplamak;
- bir Brown hareketini bir durma zamanında yeniden başlatmak ve onu orada yansıtmak;
- maksimumun, geçiş zamanlarının ve belirli bir andan önceki son sıfırın dağılımlarını bulmak;
- Brown hareketinin her bir boyutta geri dönüp dönmediğine karar vermek için Dynkin formülünü kullanmak.

## Ön koşullar

P3'ten, [[optional-stopping-theorem|isteğe bağlı durdurma]] ile birlikte ayrık zamanlı martingallere (Bölüm 10), düzgün integrallenebilirliğe ve yukarı geçişlere (Bölüm 11) ve [[brownian-motion|Brown hareketine]] (Bölüm 13) ihtiyacınız var. Bu kitaptan, bir karşılaştırma için Bölüm 6'daki Q-matrisine, çok boyutlu Brown hareketine (@def:bmc-brownian-rd) ve Bölüm 11'deki Blumenthal yasasına ihtiyacınız var. İspatlar ayrıca Vitali teoremini ve integral altında türevi (N6, Bölüm 6) ve Brown köprüsünü (Bölüm 9) kullanır. Açılış P1'deki kumarbazın iflasını, bir sonuç da N3'teki mükemmel kümeler üzerine bir sonucu kullanır. Bir alıştırma Lévy süreçlerini (Bölüm 5) kullanır. Yalnızca son kısım harmonik fonksiyonlara (N5, Bölüm 8) ihtiyaç duyar.
