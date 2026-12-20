---
title: Notlar
source: content/C4-optimization/02-convex-functions/notes.md
source_hash: "bbf33334"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Jensen, 1906'da dışbükey fonksiyonları başlı başına bir konu hâline getirdi. Tanımın orta nokta biçimini ve adını taşıyan eşitsizliği verdi [@jensen1906]. W. Fenchel, dışbükey bir fonksiyonun eşleniğini afin fonksiyonların supremumu olarak tanımladı ve eşleniğin eşleniğinin fonksiyonu geri verdiğini ispatladı [@fenchel1949]. Mekaniğin Legendre dönüşümü, bunun pürüzsüz ve kesin dışbükey fonksiyonlar için özel durumudur. J. Moreau ve R. Rockafellar, 1960'larda alt diferansiyellerin hesabını kurdu. Moreau'nun derleme makalesi [@moreau1965] Bölüm 10'daki proksimal dönüşümü de verir. Rockafellar'ın kitabı [@rockafellar1970] bu bölüm için standart kaynaktır. J. Hiriart-Urruty ve C. Lemaréchal'in kitabı [@hiriarturruty1993] aynı teoriyi algoritmaları gözeterek işler. Y. Lucet, ayrık Legendre dönüşümünü doğrusal zamanda verdi [@lucet1997].

## Buradan nereye

@sec:cvxf-strong-smooth kısmındaki $\mu$ ve $L$ sabitleri, Bölüm 6'daki gradyan yönteminin hızlarını verir ve iniş lemması, bu yöntemin her ispatının ilk adımıdır. Bölüm 3, dışbükey bir $C$ kümesi üzerinde minimum koşulunu $-\nabla f(x) \in N_C(x)$ biçiminde yazar; türevlenebilir dışbükey bir $f$ için bu, $0 \in \partial f(x) + N_C(x)$ demektir. Bölüm 4, dual problemi eşleniklerden kurar ve eşlenik alınca $\mu$ ile $\frac1L$'nin yer değiştirmesi, kuvvetli dışbükey bir problemin dualini pürüzsüz yapar. Bölüm 10, alt gradyanları alt gradyan yönteminde ve proksimal yöntemlerde kullanır.

## Başka kitaplar

R. Rockafellar [@rockafellar1970, Kesim I, III ve V], dışbükey fonksiyonları, eşlenikleri ve alt diferansiyelleri eksiksiz işler. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 3], dışbükey, yarı dışbükey ve log-içbükey fonksiyonlara çok sayıda örnek ve bunları kurma kurallarını verir.
