---
title: Özet
source: content/S20-sequences-and-series/08-proof-by-induction/summary.md
source_hash: "d3809106"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Birçok durumda geçerli olan bir örüntü sonradan bozulabilir. $n^2 + n + 41$ sayısı $n = 0$ ile $39$ arasında asaldır ama $p(40) = 41^2$'dir ve $2^{32} + 1$ sayısı 641'e bölünebilir. Denemeler bir önermeyi çürütebilir ama onu her $n$ için asla ispatlayamaz.
2. Tümevarım ilkesi: $P(1)$ doğruysa ve her $n \ge 1$ için $P(n)$, $P(n + 1)$'i gerektiriyorsa, her $n \ge 1$ için $P(n)$ doğrudur. Bu ilke, boş olmayan her doğal sayı kümesinin bir en küçük elemanı olduğu bilgisinden çıkar.
3. Tümevarımla ispatın bir başlangıç adımı vardır: $P(1)$'in ispatı. Bir de tümevarım adımı vardır: $P(n)$'nin $P(n + 1)$'i gerektirdiğinin ispatı. Adımda $P(n)$ varsayımına tümevarım hipotezi denir.
4. Adımı şu sırayla yazın: $P(n)$'yi varsayın, hedef $P(n + 1)$'i tam olarak yazın, hedefin bir tarafından başlayın, hipotezi kullanın ve öbür tarafa ulaşın. Hedefi hiçbir zaman varsaymayın.
5. Bir toplam için $n + 1$'e kadar olan toplam, $n$'ye kadar olan toplam ile $n$ yerine $n + 1$ yazılmış terimin toplamıdır. Tümevarım; Gauss toplamını, tek sayıların toplamını, geometrik serinin toplamını ve $\frac12 + \dots + \frac1{2^n} = 1 - \frac1{2^n}$ eşitliğini ispatlar.
6. Tümevarım bir formülü ispatlar ama onu bulmaz. İlk değerleri hesaplayın, tahmin edin, sonra ispatlayın. Kule bulmacasında $M_{n + 1} = 2M_n + 1$ vardır ve tümevarım $M_n = 2^n - 1$ olduğunu ispatlar.
7. Bölünebilirlik için $n + 1$ için yazılan ifadeyi, $n$ için yazılan ifade ile bölenin bir katının toplamı olarak yazın: $n^3 + 2n$ sayısı 3'e, $5^n - 1$ sayısı da 4'e bölünebilir.
8. Bir domino sırası herhangi bir $m$ doğal sayısından başlayabilir. Böylece $n \ge 5$ için $2^n > n^2$ ve $n \ge 4$ için $1 \cdot 2 \cdots n > 2^n$ olur.
9. İki parça da gereklidir. “$n^2 + n$ tek sayıdır” önermesinin bir adımı vardır ama başlangıç adımı yoktur. Euler'in asal sayılarının başlangıcı vardır ama adımı yoktur. Atlar örneğinde adım $n = 1$ için işlemediğinden ispat çöker.
10. Güçlü tümevarımda adım, $P(m), \dots, P(n)$ önermelerinin hepsini kullanabilir. Bu yöntem, her $n \ge 2$ sayısının asal çarpanların çarpımı olduğunu ispatlar ve iki başlangıç adımıyla Fibonacci sayıları hakkındaki özellikleri ispatlar. Bölüm 7'deki kule bulmacasının ve Binet formülünün ispatları tümevarımla ispattır. Tümevarım, $F_{n + 1}F_{n - 1} - F_n^2 = (-1)^n$ Cassini özdeşliğini de ispatlar.
