---
title: Karbon-14 ile yaş tayini
source: content/S18-exponentials-and-logarithms/10-half-lives/04-hlf-dating.md
source_hash: "a3c64003"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski bir ocaktan bir parça kömür, bir kemik ya da ahşap bir alet: ne kadar eski? Canlı bir varlıktan geliyorsa, karbon-14'ün yarı ömrü bunu bize söyleyebilir.

## Canlılardaki saat

Karbon atomlarının çoğu kararlı olan karbon-12'dir. Havanın yüksek katmanlarında uzaydan gelen ışınlar az sayıda karbon-14 atomu üretir ve bu atomlar radyoaktiftir. Bitkiler havadan karbon alır, hayvanlar bitkileri yer. Bu yüzden her canlıda karbon-14 oranı havadakine yakındır: bir trilyon atomda yaklaşık bir. Bitki ya da hayvan ölünce yeni karbon almaz. O andan sonra karbon-14'ü yaklaşık 5730 yıllık yarı ömürle bozunur [@godwin1962], karbon-12 ise kalır (@fig:hlf-carbon-cycle).

::: figure fig:hlf-carbon-cycle {fig=s18-hlf-carbon-cycle width=0.85}
Uzaydan gelen ışınlar havada karbon-14 üretir. Bitkiler onu alır, hayvanlar bitkileri yer. Bu yüzden canlılardaki karbon-14 oranı havadakine çok yakındır. Ölümden sonra alım durur ve karbon-14, 5730 yıllık yarı ömürle bozunur.
:::

Bir laboratuvar, örnekte hâlâ bulunan karbon-14'ün $f$ oranını canlı maddeyle karşılaştırarak ölçer. $H = 5730$ yıl için $t$ yıl sonraki oran, @thm:hlf-half-life gereğince $f = \left(\frac12\right)^{t/5730}$ olur. Bu denklemi $t$ için çözeriz.

::: proposition prop:hlf-age (Orandan yaş)
$0 < f \le 1$ olmak üzere bir örnek, karbon-14'ünün $f$ oranını korusun. O zaman örneğin yıl cinsinden yaşı şudur:
$$ t = 5730 \cdot \log_2 \frac1f = 5730 \cdot \frac{\log \frac1f}{\log 2}. $$
:::

::: proof
$f = \left(\frac12\right)^{t/5730}$ eşitliğinde iki tarafın çarpmaya göre tersini alalım: $\frac1f = 2^{t/5730}$. Logaritmanın tanımına (@def:logd-log) göre $\frac{t}{5730} = \log_2 \frac1f$ olur. 5730 ile çarpalım ve @thm:logl-change ile tabanı değiştirelim.
:::

::: example ex:hlf-charcoal (Bir ocaktan kömür)
Bir mağaradaki ocaktan alınan kömürde, canlı odundaki karbon-14'ün $\%30$'u var. Kömür kaç yaşındadır?

Burada $\frac1f = \frac{1}{0.3}$ ve $t = 5730 \cdot \frac{\log 3.333}{\log 2} \approx 5730 \cdot 1.737 \approx 9950$ yıl bulunur. Kontrol edin: $9950$ yıl, $1.737$ yarı ömürdür ve $\left(\frac12\right)^{1.737} \approx 0.30$ olur. Ateş yaklaşık 10 000 yıl önce yanmıştır.
:::

@fig:hlf-carbon-curve, $f$'nin yaşa göre grafiğini gösteriyor.

::: figure fig:hlf-carbon-curve {fig=s18-hlf-carbon-curve width=0.7}
$t$ yıl sonra kalan karbon-14 oranı. Yarıya inme adımları 5730, 11 460, 17 190 ve 22 920 yıldadır. Kesikli çizgiler, @ex:hlf-charcoal örneğindeki kömürün yaşını gösterir: 0.30 değeri 9950 yıllık yaşa karşılık gelir.
:::

## Yaş ne kadar kesindir?

Hiçbir ölçüm kesin değildir. Laboratuvarın $f$ oranını $\%1$ hatayla bulduğunu düşünelim. Yaştaki hata ne kadar büyüktür? Cevap yaşa bağlı değildir.

::: proposition prop:hlf-error (Yüzde olarak sabit bir hata)
Ölçülen oran $f$ yerine $f(1 + e)$ ise ve $e > -1$ ise, @prop:hlf-age ile bulunan yaş $5730 \log_2(1 + e)$ yıl kadar küçük çıkar.
:::

::: proof
Logaritmanın bölüm kuralına göre $\log_2 \frac{1}{f(1 + e)} = \log_2 \frac1f - \log_2(1 + e)$ olur. 5730 ile çarpalım.
:::

$e = 0.01$ için hata $5730 \cdot \frac{\log 1.01}{\log 2} \approx 82$ yıldır. 2000 yıllık bir örnekte de 20 000 yıllık bir örnekte de hata aynıdır, yaklaşık 82 yıl.

::: pitfall pit:hlf-dinosaurs (Karbon-14 ile yaş tayininin bir sınırı vardır)
“Karbon-14 ile yaş tayini, bir dinozor kemiğinin 66 milyon yıllık olduğunu gösteriyor.” Bu yanlıştır. 50 000 yıl sonra oran $\left(\frac12\right)^{50\,000/5730} \approx 0.0024$ olur, yani $\%0.25$'ten azdır. 66 milyon yıl sonra $\left(\frac12\right)^{11\,500}$ o kadar küçüktür ki tek bir karbon-14 atomu bile kalmaz. Karbon-14 ile yaş tayini yaklaşık 50 000 yıla kadar işe yarar.
:::

Daha eski şeyler için bilim insanları yarı ömrü daha uzun atomlar kullanır. Uranyum-238'in yarı ömrü 4.47 milyar yıl, potasyum-40'ın yarı ömrü 1.25 milyar yıldır. Jeologlar bunlarla kayaların yaşını bulur. Dünya yaklaşık 4.5 milyar yıl yaşındadır. @fig:hlf-isotopes, yarı ömürleri 10'un kuvvetleriyle kurulmuş bir ölçekte gösteriyor.

::: figure fig:hlf-isotopes {fig=s18-hlf-isotopes width=1}
Bazı radyoaktif atomların yarı ömürleri; ölçekte her adımda, saniye cinsinden zaman 10 katına çıkar. Yarı ömürler polonyum-214'ten (saniyenin milyonda 164'ü, yani 0.000164 saniye) uranyum-238'e (4.47 milyar yıl) uzanır.
:::

::: remark rem:hlf-calibration (Hava her zaman aynı değildi)
Yöntem, havadaki karbon-14 oranının hiç değişmediğini varsayar. Bu tam olarak doğru değildir. Bu yüzden laboratuvarlar yaşları, eski ağaçların halkalarından çıkarılan ve kalibrasyon eğrileri denen tablolarla düzeltir.
:::

::: check chk:hlf-dating
1. Bir kemikte, canlı kemikteki karbon-14'ün $\%25$'i var. Kemik kaç yaşındadır? Hesap makinesi kullanmadan bulun.
2. Ahşap bir alette, canlı odundaki karbon-14'ün $\%80$'i var. Alet kaç yaşındadır?
3. 1000 yıl sonra karbon-14'ün kaçta kaçı kalır?
4. İki laboratuvar aynı örnek için oranı ölçüyor: 0.60 ve 0.62. İki yaş arasındaki fark kaçtır?
:::
