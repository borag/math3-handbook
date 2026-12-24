---
title: P4'te Gauss süreçleri
source: content/P8-high-dimensional-probability/08-gaussian-comparison/10-gcp-link.md
source_hash: "6e0d34c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kesirli Brown hareketinin supremumları {#sec:gcp-p4-link link=P4}

P4, her kovaryans fonksiyonunun bir Gauss sürecine ait olduğunu gösterir (@thm:gpr-existence) ve bu tür süreçlerin yollarını inceler. Bu bölümün karşılaştırma teoremleri yalnızca kanonik metriğe ihtiyaç duyar.

Hurst indeksi $H$ olan bir kesirli Brown hareketi için $d(s, t) = \lvert s - t \rvert^H$ olur (@prop:gpr-fbm). $s, t \in [0, 1]$ için bu sayı, $H$ büyüdükçe azalır. Dolayısıyla @thm:gcp-sudakov-fernique gereğince $[0, 1]$ üzerindeki supremumun beklenen değeri, $H$ büyüdükçe azalır. $H = \frac12$ için süreç Brown hareketidir. Yansıma ilkesi gereğince bu sürecin supremumu $\lvert g_1 \rvert$ ile aynı dağılıma sahiptir (@cor:ctm-maximum) ve beklenen değer $\sqrt{2/\pi} = 0.798$ olur. $t \mapsto t g_1$ süreci için $d(s, t) = \lvert s - t \rvert$ olur ve supremumun beklenen değeri $1/\sqrt{2\pi} = 0.399$ olur. Bu, her $H < 1$ için bir alt sınırdır.
