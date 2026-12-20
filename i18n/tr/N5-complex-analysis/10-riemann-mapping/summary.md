---
title: Özet
source: content/N5-complex-analysis/10-riemann-mapping/summary.md
source_hash: "120f2732"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $U$ bölgesinin kompakt kümelerle bir tükenişi, $C(U)$ üzerinde yakınsaklığı yerel düzgün yakınsaklık olan bir metrik verir (@def:rmt-exhaustion, @prop:rmt-metric). Bu uzay tamdır ve $H(U)$ onda kapalıdır (@thm:rmt-complete).
- Her kompakt küme üzerinde sınırlı olan aileye yerel sınırlı denir. Her dizisinin yerel düzgün yakınsak bir alt dizisi olan aileye normal denir (@def:rmt-locally-bounded, @def:rmt-normal-family). Cauchy kestirimleri sayesinde yerel sınırlı bir aile, kompakt kümeler üzerinde eş süreklidir (@prop:rmt-equicontinuous).
- Montel teoremi: $H(U)$ içinde yerel sınırlı bir aile normaldir (@thm:rmt-montel). Tersi de geçerlidir.
- Basit bağlantılı bir bölgede, sıfırı olmayan bire bir bir fonksiyonun bire bir bir karekökü vardır ve bu karekökün görüntüsü, görüntünün negatifiyle kesişmez (@prop:rmt-square-root). Bire bir dönüşümlerin yerel düzgün limitleri ya bire birdir ya da sabittir (@thm:rmt-injective-limit).
- Riemann dönüşüm teoremi: $U \ne \mathbb{C}$ olan basit bağlantılı bir bölgeden $\mathbb{D}$ üzerine, $f(a) = 0$ ve $f'(a) > 0$ koşullarını sağlayan tek bir konform dönüşüm vardır (@thm:rmt-riemann-mapping, @thm:rmt-uniqueness). Dolayısıyla basit bağlantılı bölgelerin iki sınıfı vardır (@cor:rmt-two-classes).
- İspat, diske giden bire bir dönüşümler arasından $|f'(a)|$ değeri en büyük olanı alır. Bu dönüşüm Montel teoremi sayesinde vardır ve örtendir, çünkü bir karekök ile iki disk dönüşümü $|f'(a)|$ değerini daha da büyütürdü (@prop:rmt-extremal, @prop:rmt-onto, @eq:rmt-koebe-derivative).
- Bir bölge için şu koşullar denktir: bölge basit bağlantılıdır; her kapalı eğrinin dışarıdaki her noktaya göre indisi $0$'dır; her holomorf fonksiyonun bir ilkeli vardır; sıfırı olmayan her fonksiyonun bir logaritması ya da bir karekökü vardır (@thm:rmt-simply-connected).
- Bir Jordan bölgesinin dönüşümü, kapanışlar arasında bir homeomorfizmaya genişletilebilir (@thm:rmt-caratheodory). Koebe fonksiyonu $\mathbb{D}$ diskini $\mathbb{C} \setminus (-\infty, -\frac14]$ kümesi üzerine dönüştürür (@def:rmt-koebe-function). Normalleştirilmiş her yalınkat görüntü $D(0, \frac14)$ diskini içerir (@thm:rmt-koebe-quarter). Böylece konform yarıçap $d$ ile $4d$ arasında kalır (@cor:rmt-conformal-radius).
- Koebe yinelemesi, karekök adımını en yakın sınır noktasında tekrarlar. Riemann dönüşümüne yakınsar ve Schwarz lemması her adımda $f'(a)$ için iki yönlü sınırlar verir (@alg:rmt-koebe, @prop:rmt-koebe-bracket, @thm:rmt-koebe-converges).
