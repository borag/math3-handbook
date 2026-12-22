---
title: "Notlar"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/notes.md
source_hash: "14dc5852"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius ve Schur göstergeyi 1906'da tanıttı [@frobeniusschur1906]. Bir indirgenemez karakter için $\chi(g^2)$'nin grup üzerindeki toplamının $|G|$, $0$ ya da $-|G|$ olduğunu ve temsilin gerçek bir temsile denk olup olmadığını işaretin belirlediğini ispatladılar. Aynı makalede, @thm:fsi-square-roots teoremindeki gibi, bir elemanın kareköklerini karakterlerle saydılar. Schur, aynı cildin daha önceki sayfalarında, bir temsilin hangi cisimler üzerinde yazılabileceğini inceledi [@schur1906]. Orada $m_F(\chi)$ indeksini tanıttı ve bunun $\chi(1)$'i böldüğünü ispatladı.

## Buradan nereye

Bölüm 9, $S_n$'nin indirgenemez temsillerini $\mathbb{Q}$ üzerinde kurar (@cor:ytab-rational), @cor:fsi-symmetric-involutions da bunu kullanır. Bölüm 11 pozitif karakteristikli cisimler üzerinde çalışır.

Mathlib'de [@mathlib2026] `QuaternionGroup n`, mertebesi $4n$ olan genelleştirilmiş kuaterniyon grubudur; mertebesi $4$ olan elemanları için, @exr:fsi-lean-quaternion alıştırmasındaki gibi, `QuaternionGroup.orderOf_xa` ve `QuaternionGroup.xa_sq` vardır. `Representation.char_dual` teoremi, dual temsilin karakterinin $g \mapsto \chi(g^{-1})$ olduğunu söyler; bu, @prop:fsi-self-dual önermesinin ilk adımıdır. Frobenius-Schur göstergesi ve Schur indeksi henüz Mathlib'de yoktur.

## Başka kitaplar

[@isaacs1976, Bölüm 4] @thm:fsi-indicator ve @thm:fsi-square-roots teoremlerini ispatlar. [@isaacs1976, Bölüm 10] Schur indeksini karakteristiği $0$ olan herhangi bir cisim üzerinde geliştirir. [@serre1977, Kısım 13.2] $\mathbb{R}$ cismini ve üç tipi ele alır. [@fultonharris1991, Ders 3] gerçek ve kuaterniyonik temsilleri değişmez formlarla betimler.
