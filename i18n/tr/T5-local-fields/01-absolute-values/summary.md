---
title: "Özet"
source: content/T5-local-fields/01-absolute-values/summary.md
source_hash: "cb78b68a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $p > 0$ karakteristiğinde hiçbir mutlak değer Arşimetçi değildir ve sonlu bir cismin cebirsel bir genişlemesinin yalnızca aşikâr mutlak değeri vardır (@prop:labs-characteristic-p). Yer, aşikâr olmayan denk mutlak değerlerin bir sınıfıdır (@def:labs-place).
- Arşimetçi olmayan bir cisimde bir diskin her noktası bir merkezdir, iki disk iç içedir ya da ayrıktır ve bütün diskler açık ve kapalıdır (@prop:labs-discs). $\mathbb{Z}_p$'nin diskleri bir ağacın düğümleridir.
- $v(x) = -\log_c \lvert x \rvert$ ile büyüklükler mertebelere dönüşür. Birim disk bir değerleme halkasıdır ve yeri belirler (@prop:labs-same-ring). Değer grubu ayrıktır ya da yoğundur (@prop:labs-value-group).
- Sonlu sayıda farklı yer bağımsızdır: hepsinde verilen elemanlara yakın olan bir eleman vardır (@thm:labs-weak-approximation). $\mathbb{Q}$ için onu @alg:labs-approximate bulur.
- $k(t)$'nin $k$ üzerinde aşikâr olan yerleri, monik indirgenemez polinomlar ve $\infty$'dur (@thm:labs-rational-places). Dereceler ağırlık olarak alındığında mertebelerin toplamı $0$'dır (@prop:labs-product-formula) ve @alg:labs-orders onları hesaplar.
- En büyük terimin büyüklüğü, her $r > 0$ yarıçapı için $K[x]$ üzerinde çarpımsal bir normdur (@thm:labs-gauss-norm). Bu, Gauss lemmasını içerir.
- Arşimetçi bir mutlak değeri olan bir tam cisim $\mathbb{R}$ ya da $\mathbb{C}$'dir (@thm:labs-archimedean). Demek ki her Arşimetçi mutlak değer $\mathbb{C}$'nin içine bir gömmeden gelir (@cor:labs-archimedean-embedding).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $k((t))$ | $k$ üzerindeki Laurent serileri cismi | @sec:labs-definition |
| $D(a, r)$ | $\lvert x - a \rvert \leq r$ kapalı diski | @sec:labs-geometry |
| $D^{-}(a, r)$ | $\lvert x - a \rvert < r$ açık diski | @sec:labs-geometry |
| $v(x)$ | $-\log_c \lvert x \rvert$ değerlemesi | @sec:labs-valuation |
| $v_K$ | $K$'nin, değer grubu $\mathbb{Z}$ olan değerlemesi | @sec:labs-valuation |
| $\mathcal{O}_K$ | $\lvert x \rvert \leq 1$ değerleme halkası | @sec:labs-valuation |
| $\mathfrak{m}_K$ | $\lvert x \rvert < 1$ maksimal ideali | @sec:labs-valuation |
| $k$ | bir $K$ değerlemeli cisminin $\mathcal{O}_K/\mathfrak{m}_K$ kalan sınıfı cismi | @sec:labs-valuation |
| $\operatorname{ord}_P(f)$ | $f$'deki $P$'nin üssü | @sec:labs-rational-functions |
| $\operatorname{ord}_\infty(f)$ | paydanın derecesi eksi payın derecesi | @sec:labs-rational-functions |
| $\lVert g \rVert_r$ | $r$ yarıçapı için Gauss normu | @sec:labs-gauss-norm |
| $\lVert g \rVert$ | $r = 1$ için Gauss normu | @sec:labs-gauss-norm |
