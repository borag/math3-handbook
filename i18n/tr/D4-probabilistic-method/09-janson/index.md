---
title: "Janson eşitsizliği ve G(n, 1/2)'nin klik sayısı"
source: content/D4-probabilistic-method/09-janson/index.md
source_hash: "9ced0059"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G(100, 0.03)$ çizgesi ortalama olarak $\binom{100}{3} \cdot 0.03^3 \approx 4.37$ üçgen içerir. Hiç üçgen içermemesi ne kadar olasıdır? $161\,700$ üçlü bağımsız olsaydı yanıt $e^{-4.37} \approx 0.0127$ olurdu. Bir program yaklaşık $0.0190$ bulur. Üçlüler bağımsız değildir: ortak bir ayrıtı olan iki üçgenin birlikte bulunması daha olasıdır ve bu, “hiç üçgen yok” olayını da daha olası kılar.

::: figure fig:jsn-opening {fig=d4-jsn-opening width=1}
$p = 0.003, 0.006, \dots, 0.03$ için, $G(100, p)$'nin hiç üçgen içermemesi olasılığı, $pn$'ye göre. Her nokta, $20\,000$ örnekten hiç üçgen içermeyenlerin oranıdır (tohum 2026). Eğri, $\mu = \binom{100}{3} p^3$ ile $e^{-\mu}$'dür. $pn = 1.5$'te nokta $0.5894$'te, eğri $0.5794$'tedir; $pn = 3$'te ise $0.0190$ ve $0.0127$'dedirler.
:::

Bölüm 8 böyle bir olasılık için bir alt sınır verdi: “üçlü bir üçgen oluşturur” olayları artandır, dolayısıyla Harris eşitsizliği gereğince “hiç üçgen yok” olayı, en az bağımsız olaylar için olduğu kadar olasıdır. Bu bölüm aynı biçimde bir üst sınır ispatlar. Onu S. Janson 1990'da buldu [@janson1990]. Bağımlı ikililerin ağırlığı az olduğunda, olaylardan hiçbirinin gerçekleşmemesi olasılığı $e^{-\mu}$'ye yakındır; burada $\mu$, gerçekleşen olayların beklenen sayısıdır.

Bölüm, Janson eşitsizliğini ve onun genişletilmiş biçimini ispatlar ve sayımların Poisson limitlerini Brun kalburuyla bulur. Sonra $G(n, 1/2)$'ye döner. Klik sayısının $k_0 - 3$'ten küçük olması olasılığı en çok $e^{-n^{2 - o(1)}}$'dir. Bu sınır, $G(n, 1/2)$'nin kromatik sayısını, yani B. Bollobás'ın bir teoremini verir. Son kısımlar, uzunluğu $3$ olan dizi içermeyen rastgele tam sayı kümelerini ve üst kuyruğu ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $\{B_i \subseteq R\}$ olay ailesi için $\mu$ ve $\Delta$ toplamlarını hesaplamak ve hiçbir olayın gerçekleşmemesi olasılığını iki yandan sınırlamak;
- Janson eşitsizliğini Boppana ve Spencer'ın argümanıyla, genişletilmiş biçimini ise rastgele bir alt aileyle ispatlamak;
- kesin dengeli bir çizgenin eşiğindeki kopyaları için olduğu gibi, Brun kalburuyla bir Poisson limiti ispatlamak;
- $\omega(G(n, 1/2)) < k_0 - 3$ olması olasılığının en çok $e^{-n^{2 - o(1)}}$ olduğunu ispatlamak;
- yüksek olasılıkla $\chi(G(n, 1/2)) = (1 + o(1)) \, n / (2 \log_2 n)$ olduğunu ispatlamak;
- bu olasılıkları bir programla kestirmek ve sınırlarla karşılaştırmak.

## Ön koşullar

P1'den: [[poisson-distribution|Poisson dağılımı]] (@def:poisson), [[total-variation-distance|toplam varyasyon uzaklığı]] (@def:total-variation) ve birleşim sınırı (@thm:union-bound). D1'den: [[clique|klikler]] ve [[independent-set|bağımsız kümeler]] (@def:col-clique-independent), [[chromatic-number|kromatik sayı]] (@def:chromatic-number), [[inclusion-exclusion|içerme ve dışlama]] (@thm:inclusion-exclusion) ve Bonferroni eşitsizlikleri (@thm:bonferroni). Bölüm 3'ten: bağımlı ikililer üzerinden alınan $\Delta$ toplamı (@def:smm-delta, @prop:smm-variance-indicators) ve $G(n, 1/2)$'nin klik sayısı (@thm:smm-clique-two-point). Bölüm 4'ten: $G(n, p)$ [[binomial-random-graph|rastgele çizgesi]] (@def:gnp-model), [[strictly-balanced-graph|kesin dengeli çizgeler]] (@def:gnp-balanced) ve faktöriyel momentler (@prop:gnp-factorial-moments). Bölüm 8'den: [[up-set|yukarı kümeler]] (@def:corr-up-set) ve [[harris-inequality|Harris eşitsizliği]] (@thm:corr-harris, @cor:corr-harris-product).
