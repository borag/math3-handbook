---
title: "Notlar"
source: content/A10-homological-algebra/03-resolutions/notes.md
source_hash: "40d928db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert 1890'da polinom halkaları üzerindeki dereceli modüllerin serbest modüllerle çözülümlerini kurdu ve sürecin bittiğini ispatladı [@hilbert1890]. Hopf herhangi bir halka üzerindeki bir modül aldı, onun serbest modüllerle çözülümünü kurdu ve çözülümden tanımladığı homolojinin seçime bağlı olmadığını gösterdi [@hopf1945]. Bunu bir grubun homolojisi için kullandı. Baer 1940'ta injektif modülleri inceledi. Her modülü böyle bir modülün içine gömdü ve adını taşıyan ölçütü ispatladı [@baer1940]. Projektif modüller daha sonra, Cartan ile Eilenberg'in kitabında geldi [@cartaneilenberg1956]. Kitap iki boyutu da tanıttı.

Buchsbaum, bir kategori için aksiyomlar olarak yeterince projektif ve yeterince injektif nesne bulunmasını ekledi [@buchsbaum1955]. Grothendieck, bir uzay üzerindeki değişmeli grupların demetlerinde yeterince injektif nesne olduğunu ispatladı [@grothendieck1957]. Eckmann ve Schopf injektif zarfı buldu [@eckmannschopf1953]. @prop:resl-schanuel lemması Stephen Schanuel'in adını taşır. Weibel konunun bir tarihini yazmıştır [@weibel1999].

## Buradan nereye

Bölüm 4 çözülümlere funktörler uygular ve @thm:resl-comparison ile @thm:resl-horseshoe teoremlerine dayanır. Bölüm 5 genişlemeleri at nalının $\theta_1$ okundan okur. Bölüm 12, @thm:resl-injective-qis teoremine dayanır.

Mathlib'de [@mathlib2026] `EnoughProjectives` ve `EnoughInjectives` sınıfları, `ProjectiveResolution` ve `InjectiveResolution` yapıları ve @cor:resl-unique için `InjectiveResolution.homotopyEquiv` vardır. Onun `projectiveDimension`'ı sıfır nesnesine $-\infty$ değerini verir, biz ise $0$ veririz. `IsGrothendieckAbelian` sınıfı @def:resl-grothendieck-category tanımıdır.

## Başka kitaplar

[@weibel1994] kitabında Bölüm 2, çözülümleri türetilmiş funktörlerle birlikte kapsar. [@gelfandmanin2003, Bölüm III] türetilmiş kategoriye giden yolda komplekslerin çözülümlerini kurar. [@kashiwaraschapira2006], @thm:resl-grothendieck teoremini ispatlar.
