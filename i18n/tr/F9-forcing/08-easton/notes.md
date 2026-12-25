---
title: Notlar
source: content/F9-forcing/08-easton/notes.md
source_hash: "232d3ab4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1905'te Julius König, her doğal sayı için bir tane olmak üzere, sıfırdan farklı kardinallerin artan bir $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ dizisinin toplamının, bu kardinallerin çarpımından küçük olduğunu ispatladı [@konig1905]. Genel eşitsizlik bugün onun adını taşır ve kofinalite yasası bu eşitsizlikten çıkar. Tabanı bir ardıl olan kuvvetler için özyineleme formülü, Felix Hausdorff'un 1904 tarihli bir makalesindedir [@hausdorff1904].

Cohen'in çalışmasından sonra Robert Solovay, $2^{\aleph_0}$'ın hangi kardinaller olabileceğini inceledi [@solovay1965]. Ayrıca $2^{\aleph_n}$ kuvvetlerinden sonlu tanesine aynı anda değer verdi [@kanamori2008]. Ardından William Easton bütün düzenli kardinalleri aynı anda ele aldı. Princeton'daki 1964 tarihli tezi 1970'te yayımlandı [@easton1970]. Özel destekleriyle birlikte çarpım ve Kısım 8.4'teki lemma bu çalışmadan gelir.

Easton teoremi tekil kardinalleri açık bıraktı. Jack Silver teoremini 1974 Vancouver kongresinin bildiriler kitabında yayımladı [@silver1975]. James Baumgartner ve Karel Prikry bizim kullandığımız elemanter ispatı buldu ve bu ispat 1976'da yayımlandı [@baumgartnerprikry1976]. Menachem Magidor büyük kardinallerden yola çıktı ve 1977 tarihli iki makalede SCH'nin $\aleph_\omega$'da bozulabileceğini ve $\aleph_\omega$'nın GCH'nin bozulduğu ilk kardinal olabileceğini gösterdi [@magidor1977; @magidor1977a]. Saharon Shelah olanaklı kofinaliteler teorisini geliştirdi ve 1994 tarihli kitabı $\aleph_{\omega_4}$ sınırını içerir [@shelah1994].

## Buradan nereye

Kısım 9.5 ve 9.6, her kısmi sıralı kümenin önceki filtrelere bağlı olabildiği bir kısmi sıralı kümeler dizisiyle zorlama yapar. Kısım 8.3'teki kötü sıra, bu türden iki adımlı bir dizidir. Kısım 10.8, SCH'nin bozulmasının ardındaki büyük kardinallerden söz eder. Durağan kümeler ve Fodor lemması, Bölüm 10'da ölçülebilir kardinaller için geri gelir.

## Başka kitaplar

[@kunen2011, Bölüm V], lemma ve çarpımla birlikte, bir kardinaller kümesi için Easton teoremini içerir. [@jech2003, Bölüm 15] teoremi bir sınıf için içerir. Aynı kitapta Bölüm 5 SCH altında kuvvetleri hesaplar, Bölüm 8 ise Silver teoremini içerir.

Mathlib'de König eşitsizliği `Cardinal.sum_lt_prod` olarak, kofinalite yasası da `Cardinal.lt_cof_ord_power` olarak vardır [@mathlib2026]. Mathlib'de zorlama yoktur, bu yüzden Easton teoremi orada bulunmaz.
