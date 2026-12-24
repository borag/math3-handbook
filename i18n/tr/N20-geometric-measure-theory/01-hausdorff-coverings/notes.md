---
title: Notlar
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/notes.md
source_hash: "b10efb9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Carathéodory, uzaydaki bir kümenin doğrusal ölçüsünü 1914'te küçük örtüler yardımıyla tanımladı [@caratheodory1914]. 1918'de Hausdorff bu inşayı doğal sayı olmayan üslere genişletti [@hausdorff1918].

Simetrizasyon adını Steiner'den alır. Onun 1838 tarihli makalesi izoperimetrik problem için, yani verilen bir uzunluk için en büyük alan sorusu için ispatlar verir [@steiner1838]. Bieberbach uzunluğun yerine çapı kullandı: 1915'te, verilen bir çapa sahip düzlemsel kümeler arasında en büyük alana diskin sahip olduğunu ispatladı [@bieberbach1915].

Vitali'nin 1908 tarihli örtü lemması Lebesgue ölçüsü içindir [@vitali1908]. Besicovitch örtü ilkesini 1945 ve 1946 tarihli iki makalede yayımladı ve makalelerin başlığı ilkenin amacını adlandırır: toplamsal fonksiyonların göreli türevlenmesi [@besicovitch1945; @besicovitch1946]. Füredi ve Loeb onun teoremindeki en iyi sabiti inceledi [@furediloeb1994].

## Buradan nereye

Bölüm 3, eğri yüzeylerin $\mathcal{H}^m$ ölçüsünü bir integralle hesaplar ve Bölüm 4, yüzeylere benzeyen kümeleri tanımak için yoğunlukları kullanır. Bölüm 5, yoğunluk hemen her yerde varsa bundan ne çıktığını sorar. Bölüm 6'daki sonlu çevreli bir kümenin türevi bir vektör Radon ölçüsüdür ve bunun kutupsal biçimi kümenin normalidir. Bölüm 6, 9 ve 10'daki kompaktlık teoremlerinin hepsi @thm:hcov-weak-compactness ile başlar. Bölüm 11, @prop:hcov-content-density sonucunu kullanır.

N13 örtü teoremini başka bir yöne, genel ölçüler için maksimal fonksiyonlara götürür.

## Başka kitaplar

[@evansgariepy2015, Bölüm 1] örtü teoremlerini, Radon ölçülerinin türevlerini ve zayıf yakınsamayı, [@evansgariepy2015, Bölüm 2] ise Hausdorff ölçüsünü ve izodiyametrik eşitsizliği içerir. [@mattila1995, Bölüm 2] örtmeyi ve türevlenmeyi, [@mattila1995, Bölüm 6] ise Hausdorff ölçüleri için yoğunluk teoremlerini ele alır. Standart kaynak Federer'in kitabıdır; genel ölçü teorisi [@federer1969, Bölüm 2] içindedir. [@simon1983a] dersleri akımlara, varifoldlara ve bunların düzenliliğine kadar ilerler.

Mathlib, Hausdorff ölçüsünü, Besicovitch örtü teoremini ve ölçülerin bu teoremden çıkan türevini içerir [@mathlib2026]. @exr:hcov-lean onun Hausdorff ölçüsünü bizimkiyle karşılaştırır.
