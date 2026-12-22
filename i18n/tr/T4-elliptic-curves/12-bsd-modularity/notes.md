---
title: "Notlar"
source: content/T4-elliptic-curves/12-bsd-modularity/notes.md
source_hash: "45e12ac2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Birch ve Swinnerton-Dyer, Cambridge'deki EDSAC 2 bilgisayarında 2-iniş yaptı [@birch1963]. İkinci makalelerinde $y^2 = x^3 - Dx$ eğrilerinin ranklarını @eq:bsdm-partial-product çarpımlarıyla yan yana koydular ve sanıyı ifade ettiler [@birch1965]. Tate, onların düzeltme çarpanlarının yerine Ш grubunu koyarak sanıyı @eq:bsdm-strong biçiminde yeniden yazdı.

Taniyama modülerlik sorusunu 1955'te ortaya attı, Shimura onu kesinleştirdi. Weil onu $L(E, s)$'nin burgularının fonksiyonel denklemlerine bağladı [@weil1967]. Coates ve Wiles, sanının ilk durumunu, karmaşık çarpımlı ve $L(E, 1) \ne 0$ olan eğriler için ispatladı [@coates1977].

Frey eğrisini 1986'da önerdi [@frey1986]. Serre, $p$ modülündeki Galois temsilleri hakkındaki sanılarında, daha düşük düzeyli modüler formlarla bağlantıyı kesinleştirdi [@serre1987] ve Ribet, Fermat için gereken durumu ispatladı [@ribet1990]. Gross ve Zagier, Heegner noktalarının yükseklikleri için formüllerini ispatladı [@gross1986], Kolyvagin de bu noktalarla Selmer gruplarını sınırladı [@kolyvagin1988]. Wiles, bir adımını Taylor ile birlikte yaparak [@taylorwiles1995], yarı kararlı eğriler için modülerliği ve onunla birlikte Fermat'nın son teoremini ispatladı [@wiles1995]. Breuil, Conrad, Diamond ve Taylor 2001'de yarı kararlılık koşulunu kaldırdı [@breuil2001]. Bhargava ve Shankar 2015'te ortalama rankı sınırladı [@bhargava2015].

## Başka kitaplar

[@silverman2009, Ek C], sanıyı ve modülerlik teoremini kaynaklarıyla birlikte ifade eder; [@silverman2009, Bölüm VII] indirgeme türlerini ve Tamagawa sayılarını ele alır. [@diamond2005], $\Gamma_0(N)$ için modüler formları, Hecke operatörlerini ve Eichler-Shimura kuruluşunu kurar ve modülerlik teoreminin çeşitli biçimleriyle biter. [@cremona1997], küçük kondüktörlü eğrilerin tablolarıyla birlikte, kondüktörler, modüler semboller ve baş katsayılar için algoritmaları verir. [@washington2008] ve [@husemoller2004] kaynaklarının her biri Fermat'nın son teoreminin ispatını ana hatlarıyla verir.

## Bağlantılar

N5, Bölüm 12, $\zeta$'nın Euler çarpımını ve teta fonksiyonuyla devamını verdi; bu, Kısım 12.2'nin modelidir. N5, Bölüm 13, modüler grubu ve temel bölgesini verdi; bu, Kısım 12.4'ün başlangıcıdır. T1, Bölüm 9, Fermat'nın son teoremini ifade etti ve $n = 4$ durumunu ispatladı.

Mathlib'de [@mathlib2026] `WeierstrassCurve.LSeries` ve `WeierstrassCurve.LFunction`, @def:bsdm-l-function içindeki L-serisi ve L-fonksiyonudur. @prop:bsdm-local-factor içindeki yerel çarpanlar `WeierstrassCurve.localEulerFactor`'dür. İndirgeme türleri `WeierstrassCurve.HasGoodReduction`, `WeierstrassCurve.HasMultiplicativeReduction` ve `WeierstrassCurve.HasAdditiveReduction`'dır. Modüler formlar ve sivri formlar `ModularForm` ve `CuspForm`'dur. @thm:bsdm-flt teoreminin $n = 4$ durumu, `FermatLastTheoremFor` ifadesi için `fermatLastTheoremFour`'dur. Kondüktör, modülerlik teoremi ve sanı henüz Mathlib'de yoktur.

## Buradan nereye

T16, T7, T12 ve T10, Kısım 12.6'nın betimlediği gibi, konuyu sürdürür. T12 ayrıca modülerlik teoreminin ispatını izler.
