---
title: "Notlar"
source: content/G12-lie-groups/01-lie-groups-and-algebras/notes.md
source_hash: "342c99d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lie, dönüşüm gruplarını birim elemanın yakınında, onların sonsuz küçük dönüşümleri yoluyla inceledi [@lie1888]. Killing aynı yıl $\mathbb{C}$ üzerindeki basit Lie cebirlerinin sınıflandırılmasına başladı [@killing1888]. $GL(n)$, $SL(n)$, $O(n)$ ve $Sp(2n)$ gruplarına klasik gruplar denmesi Weyl'in kitabının adından gelir [@weyl1939]. Chevalley'nin kitabı [@chevalley1946] bir Lie grubunu bütünüyle bir manifold olarak ele alır; bu yüzden bileşenler ve merkezler hakkındaki sorular orada yerini bulur. Hawkins ilk yılları anlatır [@hawkins2000].

Schur, değişmeli matris cebirlerinin en büyüklerini 1905'te buldu [@schur1905b]. @exr:gliea-schur-commuting alıştırmasının kısa ispatı Mirzakhani'ye aittir [@mirzakhani1998]. Bianchi, bir hareketler grubu olan 3 boyutlu uzayları aradığı için, 3 boyutlu Lie cebirlerini dokuz tip hâlinde listeledi [@bianchi1898].

## Buradan nereye

Bölüm 2, $e$'nin yakınındaki çarpımı parantezden bulur. Bölüm 3 alt grupları ve alt cebirleri, Bölüm 4 ise Lie cebiri verilmiş olan grupları ele alır. $S^1$ çemberi ve $S^3$ küresi Lie grubudur; iki noktadan oluşan $S^0$ kümesi de öyledir. Bu özelliği olan küreler yalnızca bunlardır. Bölüm 5'in bir alıştırması bunu ispatlar. Bölüm 10 kompakt gerçek formları kullanır.

## Başka kitaplar

[@hall2015, Bölüm 1 ve 3], klasik grupları ve onların Lie cebirlerini matris grupları için içerir. [@lee2013, Bölüm 7 ve 8] genel Lie gruplarını ele alır. [@knapp2023, Bölüm I], yarı direkt çarpımları ve gerçek formları içerir. [@broeckertomdieck1985, Kısım I.1-I.3], kompakt grupları hedefleyen kısa bir başlangıçtır.

Mathlib'de sol değişmez alanların parantezi `GroupLieAlgebra.bracket_def`'tir [@mathlib2026]. Topolojik gruplar için `Subgroup.isOpen_of_mem_nhds` vardır: noktalarından birinin komşuluğu olan bir alt grup açıktır. Lie cebirlerinin yarı direkt toplamları `Algebra/Lie/SemiDirect.lean` dosyasındadır.
