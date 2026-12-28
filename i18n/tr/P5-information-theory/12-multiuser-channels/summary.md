---
title: Özet
source: content/P5-information-theory/12-multiuser-channels/summary.md
source_hash: "d22f0164"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- İki gönderici ya da iki alıcıyla cevap tek bir sayı değil, oran çiftlerinden oluşan bir bölgedir. Hata, bütün mesaj çiftleri üzerinden ortalamadır.
- *İki gönderici.* Bağımsız girdi dağılımlarının her çifti, sınırları $I(X_1; Y \mid X_2)$, $I(X_2; Y \mid X_1)$ ve $I(X_1, X_2; Y)$ olan bir beşgen verir. Kapasite bölgesi bütün beşgenlerin dışbükey örtüsüdür (@thm:mbch-mac-coding, @thm:mbch-mac-converse).
- Yanlış bir mesaj çiftinde $m_1$, $m_2$ ya da ikisi birden yanlıştır. Her tür bir beşgenin bir kenarını verir.
- *Normal gürültülü iki gönderici.* $C(\frac{P_1}N)$, $C(\frac{P_2}N)$ ve $C(\frac{P_1 + P_2}N)$ ile tek bir beşgen bütün bölgedir (@thm:mbch-gaussian-mac). Alıcı bir köşeye ardışık çözmeyle ulaşır.
- *İki alıcı.* Bölge yalnızca kanalın iki marjinaline bağlıdır (@prop:mbch-marginals).
- *Bozunmuş kanallar.* Bölge, $r_1 \le I(X; Y \mid U)$ ve $r_2 \le I(U; Z)$ olan çiftlerin kapanışıdır (@thm:mbch-degraded-coding, @thm:mbch-degraded-converse). Süperpozisyon kodları ona ulaşır: $m_2$ için bir bulut, $m_1$ için buluttaki bir kelime.
- *Bayan Gerber lemması.* Bir bitin gürültüden sonraki entropisi, önceki entropinin dışbükey bir fonksiyonudur (@lem:mbch-gerber). İki ikili simetrik kanal için kesin bölgeyi verir (@thm:mbch-bsc-broadcast).
- İki normal alıcı için gücün bölüştürülmesi @prop:mbch-gaussian-broadcast içindeki çiftleri verir. Karşıt yalnızca ifade edilmiştir.
- Geri besleme iki göndericinin bölgesini büyütebilir (@ex:mbch-feedback).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W(y \mid x_1, x_2)$ | iki göndericili bir kanal | @sec:mbch-mac |
| $R_1$, $R_2$ | iki mesajın oranları | @sec:mbch-mac |
| $\mathcal{P}(a, b, c)$ | $0 \le r_1 \le a$, $0 \le r_2 \le b$, $r_1 + r_2 \le c$ beşgeni | @sec:mbch-mac |
| $\mathcal{R}$ | bir kanalın bütün beşgenlerinin dışbükey örtüsü | @sec:mbch-mac |
| $C(t)$ | $\frac12 \log(1 + t)$ | @sec:mbch-gaussian-mac |
| $W(y, z \mid x)$ | bir yayın kanalı | @sec:mbch-broadcast |
| $V(z \mid y)$ | güçlü çıktıdan zayıf çıktıyı yapan kanal | @sec:mbch-broadcast |
| $\mathcal{D}$ | bozunmuş bir kanal için süperpozisyon kodlarının verdiği çiftler | @sec:mbch-superposition |
| $f_q(v)$ | entropisi $v$ olan bir bitin $q$ gürültüsünden sonraki entropisi | @sec:mbch-degraded-converse |
