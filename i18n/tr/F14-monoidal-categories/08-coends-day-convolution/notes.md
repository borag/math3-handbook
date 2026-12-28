---
title: Notlar
source: content/F14-monoidal-categories/08-coends-day-convolution/notes.md
source_hash: "582ad0f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yoneda uçları ve kouçları 1960'ta, $\operatorname{Ext}$ üzerine bir makalede kullandı [@loregian2021]. Day evrişimi 1970'te, simetrik monoidal kapalı bir kategori üzerinde zenginleştirilmiş kategoriler için kurdu [@day1970]. Im ve Kelly onun evrensel özelliğini 1986'da ispatladı [@imkelly1986]. Joyal türleri 1981'de, formal kuvvet serilerinin kombinatoryal bir teorisi için ortaya koydu [@joyal1981].

## Buradan nereye

Bölüm 11, vektör uzaylarına giden bir $\omega$ funktöründen, $\operatorname{Nat}(\omega, \omega \otimes V) \cong \operatorname{Hom}(B, V)$ olan bir $B$ kocebiri kurar ve $B$'nin çarpımı için Fubini teoremi kullanılır. Bölüm 12, $S_n$'nin temsillerine benzeyen, ama $n$'nin yerinde bir $t$ sayısı olan bir kategori kurmak için, @sec:cody-karoubi kısmındaki gibi, toplamları ve idempotentlerin görüntülerini ekler.

## Mathlib

Mathlib'de [@mathlib2026] uçlar ve kouçlar `end_` ve `coend`, zarf `Idempotents.Karoubi`, evrişim iç hom'uyla birlikte `MonoidalCategory.DayConvolution` adıyla vardır; `Profunctor` da vardır. Andığımız sürümde yapılan bir arama @prop:cody-trace ve @prop:cody-cauchy önermelerini bulmadı. `DayFunctor` üzerine dosya, @thm:cody-day-universal içindeki evrensel özelliği henüz yapılacaklar arasında sayar.

## Başka kitaplar

[@maclane1998, Bölüm IX ve X] uçları, Fubini teoremini ve Kan genişlemelerini içerir. [@loregian2021] bütünüyle bu hesap üzerine bir kitaptır; profunktörler Bölüm 5'tedir. [@riehl2016, Bölüm 6] Kan genişlemelerini limitlerden ve kolimitlerden kurar.
