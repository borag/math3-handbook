---
title: Filtreler, ultrafiltreler, club'lar ve Fodor lemması
source: content/F3-set-theory/09-filters-clubs/index.md
source_hash: "da05dc90"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$, sıfırdan farklı her sayılabilir limit ordinal $\alpha$ için bir $f(\alpha) < \alpha$ ordinalini veren bir fonksiyon olsun. Her değer kendi argümanından küçüktür, bu yüzden $f$ limit ordinalleri aşağı doğru bastırır. Fodor lemması, $f$'nin bunları dağıtamayacağını söyler: bir $\gamma$ değeri, kesin bir anlamda büyük olan bir kümede alınır. @fig:club-opening resmi gösteriyor. Bu bölüm “büyük küme” sözlerini kesinleştirir ve Fodor lemmasını ispatlar.

::: figure fig:club-opening {fig=f3-club-opening width=0.9}
Limit ordinaller üzerinde regresif bir fonksiyon. Her $\alpha$ limit ordinalinin üstünde, köşegenden $f(\alpha) < \alpha$ yüksekliğine inen bir ok vardır. Fodor lemması, renkli gösterilen bir $\gamma$ değerinin argümanlarından oluşan kümenin durağan olduğunu söyler.
:::

Büyük kümelerden oluşan bir aileye filtre denir. İlk üç kısım keyfî bir küme üzerindeki filtreleri inceler: esas filtreleri, sonlu tümleyenli kümeleri ve her küme için büyük olup olmadığına karar veren ultrafiltreleri. Ultrafiltreler Zorn lemması ile vardır. Sınırlı dizilerin limitlerini ve ikililer için Ramsey teoreminin kısa bir ispatını verirler. Son kısımlar, $\omega_1$ gibi düzenli ve sayılamaz bir $\kappa$ kardinali üzerinde çalışır. Orada kapalı ve sınırsız kümeler, yani club'lar, bir filtre üretir. Her club ile kesişen kümeler durağan kümelerdir ve Fodor lemması onlar hakkında bir teoremdir. Bölümü Ulam teoremi kapatır: $\omega_1$ üzerinde hem esas olmayan hem de sayılabilir kesişimler altında kapalı bir ultrafiltre yoktur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir küme ailesinin filtre, ideal ya da ultrafiltre olup olmadığına karar vermek ve sonlu bir küme üzerindeki filtreleri @alg:club-filters ve @alg:club-ultrafilters ile listelemek;
- sonlu bir küme üzerindeki her ultrafiltrenin esas olduğunu ve her filtrenin bir ultrafiltreye genişletilebileceğini ispatlamak;
- sınırlı bir dizinin limitini bir ultrafiltre boyunca almak ve esas olmayan bir ultrafiltreyle ikililer için Ramsey teoremini ispatlamak;
- düzenli ve sayılamaz bir $\kappa$ içinde $\kappa$'dan az sayıdaki club'ın kesişiminin bir club olduğunu ve $\kappa$ tane club'ın köşegen kesişiminin bir club olduğunu ispatlamak;
- durağan kümeleri club'lardan ayırt etmek ve Fodor lemmasını ispatlamak;
- Ulam teoremini Ulam matrisiyle ispatlamak;
- `Filter`, `Ultrafilter`, `IsClub`, `IsStationary` ve `exists_isStationary_preimage_singleton` Mathlib adlarını okumak.

## Ön koşullar

F1, Bölüm 10'daki sonlu ve sayılabilir kümeleri bilmeniz gerekir (@def:finite-set, @def:countable). Bölüm 3'ten ordinalleri, limit ordinalleri ve supremumları (@def:wo-ordinal, @def:wo-limit, @prop:wo-sup), Bölüm 4'ten normal fonksiyonları (@def:tfr-normal, @thm:tfr-fixed-point) ve Bölüm 6'dan alefleri (@def:crd-aleph) bilmeniz gerekir. Bölüm 7'den Zorn lemmasını ve sayılabilir birleşimleri (@thm:cho-zorn, @prop:cho-countable-union), Bölüm 8'den kofinaliteyi ve düzenli kardinalleri (@def:cof-cofinality, @def:cof-regular, @thm:cof-successor-regular) bilmeniz gerekir.
