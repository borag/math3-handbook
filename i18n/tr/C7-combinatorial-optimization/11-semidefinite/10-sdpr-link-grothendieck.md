---
title: "Bağlantı: Grothendieck eşitsizliği ve daha geniş programlar"
source: content/C7-combinatorial-optimization/11-semidefinite/10-sdpr-link-grothendieck.md
source_hash: "25b2aaed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç cilt daha işaretlerin yerine vektörler kullanır. Sonraki bölümler bu kısma dayanmaz.

## P8, D14 ve C32'de vektörler ve işaretler {#sec:sdpr-link-signs link=P8,D14}

Kısım 11.6'da matrisin pozitif yarı tanımlı olması gerekiyordu. Şimdi $m$ satırı ve $n$ sütunu olan herhangi bir gerçek matris alın ve satırlar için $x_i$, sütunlar için $y_j$ işaretlerini seçin. Grothendieck eşitsizliği, bütün büyüklükler ve bütün matrisler için aynı olan bir $K$ sabiti bulunduğunu söyler; bu sabitle şu geçerlidir:
$$ \max_{\lVert u_i \rVert = \lVert v_j \rVert = 1} \sum_{i,j} a_{ij} \, u_i \cdot v_j \le K \max_{x_i, y_j = \pm 1} \sum_{i,j} a_{ij} \, x_i y_j . $$
Bir ispatta vektörler rastgele düzlemden önce değiştirilir; öyle ki @eq:sdpr-arcsine içindeki arksinüs doğrusal olur. Bu, bir matrisin kesim normu için bir algoritma verir [@alonnaor2006]. Eşitsizlik, yüksek boyutlu olasılık cildine (P8) aittir.

Hesaplama karmaşıklığı cildi (D14) öbür yanı açıklar: bir problemi belli bir çarpan içinde çözmenin neden zor olabildiğini ve tek çözümlü oyunlar sanısının tam olarak ne dediğini.

Dört ya da altı işaretin çarpımlarının da gerektiği gibi davranması istenebilir ve her adım, sınırı daha iyi olan daha büyük bir yarı tanımlı program verir. Bunlar kareler toplamlarıdır. Vektörlü başka bir program teta sayısını verir; bu, bağımsız kümeler ve boyamalar için, mükemmel çizgelerde kesin olan bir sınırdır. Yarı tanımlı programlar cildi (C32) buradan devam eder.
