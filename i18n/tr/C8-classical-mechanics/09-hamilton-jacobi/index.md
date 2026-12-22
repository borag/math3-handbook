---
title: "Hamilton-Jacobi teorisi"
source: content/C8-classical-mechanics/09-hamilton-jacobi/index.md
source_hash: "ada12618"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Osilatör için Bölüm 8, $H = I$ olan $(\varphi, I)$ kanonik koordinatlarını buldu (@ex:cano-polar). O zaman $I$ sabittir, $\varphi$ sabit bir hızla artar ve çözülecek bir şey kalmaz. $H$'nin yalnızca yeni momentumlara bağlı olduğu kanonik koordinatları nasıl bulabiliriz?

@fig:hjac-opening, düşünceyi düzgün bir alandaki bir nokta için gösteriyor. Noktanın, aynı enerjili ve aynı yatay momentumlu yükselen hareketleri, bir tek $S$ fonksiyonunun ışınlarıdır. $S$'nin düzey eğrilerini, ışık ışınlarının dalga cephelerini kestiği gibi, dik açıyla keserler.

::: figure fig:hjac-opening {fig=c8-hjac-opening width=0.8}
$U = y$ potansiyel enerjisinde, $E = 1$ ve $0.8$ yatay momentumuyla bir birim kütle. Yükselen hareketler (vurgulu), $S = 0.8x - \frac13(1.36 - 2y)^{3/2}$'nin ışınlarıdır. Siyah eğriler $S = -1.2, -0.8, \dots, 2.4$ düzeyleridir. Hareketler, bu $S$'nin sona erdiği kesikli $y = 0.68$ doğrusunda geri döner.
:::

$n$ değişkenli ve $n$ sabitli bir fonksiyon, bir noktanın yakınındaki bütün hareketleri içerir. Bu fonksiyon birinci mertebeden bir kısmi diferansiyel denklemi, Hamilton-Jacobi denklemini çözer. Birkaç ünlü problem için bu denklem, her biri bir değişkenli denklemlere ayrılır ve onları integraller çözer. Böylece Kepler problemini ikinci kez, sonra da iki sabit merkezin çektiği bir nokta problemini çözeriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyondan bir kanonik dönüşüm yapmak;
- bir sistemin Hamilton-Jacobi denklemini yazmak ve bir çözümün bir tam integral olup olmadığını kontrol etmek;
- Jacobi teoremiyle bir tam integralden hareketleri elde etmek;
- etkiyi uç noktanın bir fonksiyonu olarak hesaplamak;
- merkezî alanlar, Kepler problemi ve iki sabit merkez için değişkenleri ayırmak;
- bir yörüngenin Delaunay değişkenlerini hesaplamak;
- dalga cephelerini ve ışınları açıklamak.

## Ön koşullar

Bölüm 8'den kanonik dönüşümler (@def:cano-canonical-transformation, @prop:cano-fields), Bölüm 7'den [[hamiltonian-function|Hamilton fonksiyonu]] ve Hamilton denklemleri (@def:hmec-hamiltonian-function, @thm:hmec-hamilton-equations) gerekir. Bölüm 1'den Kepler problemi (@thm:nwtn-kepler-orbit, @prop:nwtn-kepler-equation) gerekir. Kısım 9.3 etkinin birinci varyasyonunu (@thm:varp-first-variation), Kısım 9.7 ise Jacobi metriğini (@def:varp-jacobi-metric) kullanır. G4'ten $\omega$ kanonik formunu (@thm:dfm-symplectic-canonical) ve Poincaré lemmasını (@thm:drc-poincare-lemma) kullanırız. N2'den ters fonksiyon teoremini (@thm:inverse-function) ve kapalı fonksiyon teoremini (@thm:implicit-function) kullanırız.
