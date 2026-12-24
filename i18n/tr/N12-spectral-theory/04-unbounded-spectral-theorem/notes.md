---
title: "Notlar"
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/notes.md
source_hash: "38869ead"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Von Neumann, sınırsız öz-eşlenik operatörler için spektral teoremi, soyut Hilbert uzayını ve simetrik operatörlerle öz-eşlenik operatörler arasındaki ayrımı da ortaya koyan 1930 tarihli bir makalede ispatladı [@vonneumann1930]. İspatı, @thm:spub-spectral teoremindeki gibi, Cayley dönüşümünden geçiyordu. Teorem, onun kuantum mekaniği üzerine kitabının temeli oldu [@vonneumann1932]. Orada gözlenebilirler öz-eşlenik operatörlerdir ve bir birim vektörün $\mu_x$ spektral ölçüsü, $x$ durumunda bir ölçümün olasılık dağılımıdır. Stone'un 1932 tarihli kitabı teoriyi bağımsız olarak geliştirdi [@stone1932]. @exr:spub-stieltjes alıştırmasındaki, spektral izdüşümleri rezolventten geri elde eden formülü içerir.

1936'da F. Riesz ve Lorch, Cayley dönüşümünden kaçınan bir ispat verdi. Sınırlı spektral teoremi $(I + A^2)^{-1}$'e ve $A (I + A^2)^{-1}$'e uygularlar; bu, @thm:spub-multiplication-form teoreminin $h(A)$ ile izlediği yoldur. Sonraki kitaplar, normal operatörlere doğrudan genişlediği için, sık sık onu yeğler. Riesz ve Sz.-Nagy'nin kitabı spektral aileler teorisini klasik biçimiyle verir [@riesznagy1955].

Nelson'ın analitik vektörler üzerine makalesi, @exr:spub-nelson alıştırmasındaki örneği ve @sec:spub-commuting kısmında aktarılan olumlu sonucu verdi [@nelson1959]. Ayrıca, analitik vektörlerden oluşan yoğun bir kümesi olan simetrik bir operatörün esasen öz-eşlenik olduğunu ispatlar.

## Buradan nereye

Bölüm 5, her güçlü sürekli üniter grubun, öz-eşlenik bir $A$ için $e^{-itA}$ olduğunu söyleyen Stone teoremini ispatlar. Bölüm 6, kuadratik formlardan öz-eşlenik operatörler kurar; Bölüm 7, uygun potansiyeller için $-\Delta + V$'nin öz-eşlenik olduğunu gösterir, dolayısıyla teorem Schrödinger operatörlerine uygulanır. @thm:spub-compact-resolvent teoreminin ölçütü Bölüm 8'de esas spektrumla, Bölüm 9'da min-maks ilkesiyle ve sınırlı bir bölgede Dirichlet Laplasyeninin özdeğerlerini sayan Bölüm 11'de geri gelir. @sec:spub-examples kısmındaki örnekler N8'den gelir ve N4'ün Sturm-Liouville operatörlerinin, @ex:spub-dirichlet-interval örneğindeki gibi, kompakt rezolventi vardır.

## Başka kitaplar

[@reedsimon1972, Kısım VIII.3-VIII.5] teoremi önce çarpma biçimiyle, rezolventler için sınırlı teorem yoluyla ispatlar ve güçlü değişmeli operatörleri ve fonksiyonel hesabı ele alır. [@schmudgen2012, Bölüm 4 ve 5] onu, öz-eşlenik ve normal operatörler için, Cayley dönüşümüyle ve sınırlı dönüşümlerle ispatlar ve Nelson'ın örneğini tartışır. [@teschl2014, Bölüm 3], Schrödinger operatörlerini hedefleyerek, @exr:spub-stieltjes alıştırmasındaki gibi, spektral ölçünün Borel dönüşümü yoluyla kısa bir ispat verir. [@rudin1991, Bölüm 13], sınırsız normal operatörler için teoremi, $(I + T^* T)^{-1}$ operatörü yoluyla, sınırlı durumdan ispatlar.

Mathlib'de sınırsız operatörler `LinearPMap` olarak, `LinearPMap.adjoint` eşleniğiyle ve kısmi dönüşümler için `IsSelfAdjoint` öz-eşlenikliğiyle vardır. `cfc` sürekli fonksiyonel hesabı sınırlı operatörleri kapsar. Mathlib'de izdüşüm değerli ölçüler ve sınırsız operatörler için bir spektral teorem yoktur [@mathlib2026].
