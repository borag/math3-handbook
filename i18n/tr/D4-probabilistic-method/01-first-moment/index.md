---
title: "Birinci moment yöntemi"
source: content/D4-probabilistic-method/01-first-moment/index.md
source_hash: "eaae9bcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yedi oyuncu lig usulü bir turnuvada karşılaşır ve her oyunun bir galibi vardır. Sonuçlar, herhangi iki oyuncu için ikisini de yenen üçüncü bir oyuncu bulunacak biçimde olabilir mi? O zaman hiçbir oyuncu ikilisi en iyi iki oyuncu olduğunu ileri süremez. @fig:fmm-opening böyle bir turnuvayı gösteriyor: $i$ oyuncusu 7 modülünde $i + 1$, $i + 2$ ve $i + 4$ oyuncularını yener. Üç oyuncu için yanıt daha zordur. Herhangi üç oyuncunun üçünün de başka bir oyuncuya yenildiği bir turnuva var mıdır? Schütte bu soruyu 1962'de sordu. 1963'te Erdős, böyle turnuvaların her $k$ için var olduğunu, tek birini bile kurmadan ispatladı [@erdos1963].

::: figure fig:fmm-opening {fig=d4-fmm-opening width=0.9}
7 modülündeki kalan sınıfları üzerinde, $j - i$ farkı $1$, $2$ ya da $4$ olduğunda $i$'nin $j$'yi yendiği turnuva. (a) 21 oyunun hepsi; her ok galipten yenilene gider. (b) 21 ikiliden üçü ve ortak galipleri: $6$, $0$ ile $1$'i yener; $0$, $2$ ile $4$'ü yener; $2$, $3$ ile $6$'yı yener. Her ikilinin tek bir ortak galibi vardır.
:::

Onun argümanı bütün oyunları hilesiz paralarla oynatır. Sabit bir $k$ oyunculu küme, öteki oyuncuların hiçbiri bu $k$ oyuncunun hepsini yenmediğinde başarısız olur. Başarısız kümelerin beklenen sayısı 1'den küçükse, paraların hiç başarısız küme vermeyen bir sonucu vardır. Birinci moment yöntemi budur: bir sayımın beklenen değerini hesaplayın ve sayımın, beklenen değerinden büyük olmayan bir değer aldığı sonucuna varın.

Bölüm bu tek fikri yedi probleme uygular: turnuvalar, Ramsey sayıları, hiperçizge boyamaları, küme ikilileri, liste boyamaları, toplamsız kümeler ve Hamilton yolları. Beklenen değerin göremediği şeylerle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kusurların sayısını göstergelerin toplamı olarak yazmak ve 1'den küçük bir beklenen değerden iyi bir nesnenin var olduğu sonucunu çıkarmak;
- $S_k$ özelliğine sahip turnuvaların var olduğunu ispatlamak;
- $m(k) \ge 2^{k-1}$ ve $m(k) < k^2 2^k$ eşitsizliklerini ispatlamak ve $m(3)$'ü bulmak;
- Bollobás'ın küme ikilileri teoremini rastgele bir sıralamayla ispatlamak;
- $\operatorname{ch}(K_{n,n}) = (1 + o(1)) \log_2 n$ olduğunu ispatlamak;
- en az $n!/2^{n-1}$ Hamilton yolu olan bir turnuvanın var olduğunu ispatlamak ve büyük bir beklenen değerin neden pozitif bir sayım vermediğini açıklamak.

## Ön koşullar

D1'den sonlu bir uzay üzerinde [[indicator-variable|gösterge değişkenleri]] ve [[linearity-of-expectation|beklenen değerin doğrusallığı]] (@thm:linearity-expectation-finite), [[probabilistic-method|olasılıksal yöntemin]] iki ilkesi (@prop:dp-first-moment) ve büyük kesim (@prop:large-cut) gerekir. Ayrıca Erdős'ün alt sınırıyla birlikte [[ramsey-number|Ramsey sayıları]] (@thm:erdos-lower-bound, @prop:dp-random-graph) ve [[sum-free-set|toplamsız kümeler]] (@def:sum-free) gerekir. P1'den birleşim sınırı (@thm:union-bound), genel durumda doğrusallık (@thm:linearity-expectation) ve Markov eşitsizliği (@thm:markov-inequality) gerekir. D3'ten [[tournament|turnuvalar]] (@def:dig-tournament), [[transitive-tournament|geçişli turnuvalar]] (@def:dig-transitive-tournament, @prop:dig-transitive), Rédei'nin [[hamiltonian-path|Hamilton yolları]] üzerine teoremi (@thm:dig-redei), [[list-coloring|liste boyamaları]] ve [[choice-number|seçim sayısı]] (@thm:lcol-bipartite-not-choosable), [[caro-wei-bound|Caro-Wei sınırı]] (@thm:tur-caro-wei) ve bir asal modülünde kareler (@prop:srg-squares-mod-p, @exr:srg-minus-one) gerekir. P3 burada gerekmez; Bölüm 7'de geri döner.
