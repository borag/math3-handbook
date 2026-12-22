---
title: "Özet"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/summary.md
source_hash: "46aa359c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonsuzdaki noktaları eklersek çember kılık değiştirmiş bir doğrudur: $\operatorname{char} k \ne 2$ için projektif çember $\mathbb{P}^1$'e izomorftur (@ex:mrat-circle). $P$ noktası çıkarılmış afin çember, $t^2 = -1$ olan noktaları çıkarılmış doğrudur.
- Bir regüler fonksiyon, her noktanın yakınında, aynı dereceden formların bir oranıdır. Tek bir formül varyetenin tamamı için yetmeyebilir (@ex:mrat-two-formulas).
- Bir $X$ afin varyetesi üzerinde regüler fonksiyonlar $k[X]$ koordinat halkasıdır ve $D(f)$ üzerinde $k[X]_f$'dir (@thm:mrat-affine-regular).
- Bir $Y$ afin varyetesine giden morfizmalar, $k$-cebirlerinin $k[Y] \to \mathcal{O}_X(X)$ homomorfizmalarına karşılık gelir (@prop:mrat-to-affine). Orijini çıkarılmış düzlem afin değildir (@prop:mrat-punctured).
- Segre gömmesi $\mathbb{P}^n \times \mathbb{P}^m$'yi, kapalı kümelerinin bihomojen denklemleri olan bir projektif varyete yapar (@prop:mrat-segre). Köşegenler ve grafikler kapalıdır (@prop:mrat-graph).
- Her $Y$ varyetesi için $\mathbb{P}^n \times Y \to Y$ izdüşümü kapalı kümeleri kapalı kümelere gönderir (@thm:mrat-complete). Demek ki projektif varyetelerin görüntüleri kapalıdır ve indirgenemez bir projektif varyete üzerindeki regüler fonksiyonlar sabittir (@cor:mrat-constant).
- Veronese gömmesi derecesi $d$ olan hiperyüzeyleri hiperdüzlem kesitlerine dönüştürür (@prop:mrat-veronese).
- İndirgenemez bir varyetenin bir rasyonel dönüşümü, boş olmayan bir açık küme üzerinde verilir. Tanım bölgesi bütün temsilcilerle bulunur (@def:mrat-domain).
- $X \dashrightarrow Y$ baskın rasyonel dönüşümleri $k(Y) \to k(X)$ homomorfizmalarına karşılık gelir (@thm:mrat-function-fields). İndirgenemez iki varyete, ancak ve ancak izomorf olan, boş olmayan açık kümeleri varsa birasyoneldir (@cor:mrat-birational).
- $\operatorname{char} k \ne 2$ ise indirgenemez kuadrikler rasyoneldir (@prop:mrat-quadric), $y^2 = x^3 - x$ kübiği ise değildir (@prop:mrat-cubic-not-rational). $\mathbb{P}^1$'den baskın bir dönüşüm alan bir eğri rasyoneldir (@cor:mrat-luroth).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{O}_X(U)$ | $U \subseteq X$ açık kümesi üzerindeki regüler fonksiyonların halkası | @sec:mrat-regular |
| $\mathcal{O}_{X,p}$ | $X$'in $p$'deki, maksimal ideali $\mathfrak{m}_p$ olan yerel halkası | @sec:mrat-regular |
| $\sigma$, $\Sigma_{n,m}$ | $\mathbb{P}^n \times \mathbb{P}^m$'nin Segre gömmesi ve görüntüsü | @sec:mrat-products |
| $\Delta_Y$, $\Gamma_\varphi$ | $Y$'nin köşegeni ve $\varphi$'nin grafiği | @sec:mrat-products |
| $\nu_d$ | $d$ dereceli bütün tek terimlilerle verilen Veronese gömmesi | @sec:mrat-veronese |
| $X \dashrightarrow Y$ | bir rasyonel dönüşüm | @sec:mrat-rational |
| $\operatorname{dom} \varphi$ | $\varphi$'nin tanım bölgesi | @sec:mrat-rational |
| $k(X)$ | indirgenemez $X$ varyetesinin fonksiyon cismi | @sec:mrat-rational |
| $\kappa$ | $\mathbb{P}^2$'nin kuadratik Cremona dönüşümü | @sec:mrat-rational-varieties |
