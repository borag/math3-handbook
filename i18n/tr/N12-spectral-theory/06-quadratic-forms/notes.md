---
title: "Notlar"
source: content/N12-spectral-theory/06-quadratic-forms/notes.md
source_hash: "09fa2a4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Friedrichs 1934'te, yarı sınırlı simetrik bir operatörün, alt sınırı aynı olan öz-eşlenik bir genişlemesi olduğunu, @exr:qfrm-friedrichs1934 alıştırmasındaki kuruluşla ispatladı [@friedrichs1934]. Bu, Stone'un sınırsız öz-eşlenik operatörler teorisine dayanır [@stone1932]. Kato'nun 1966 tarihli kitabı kapalı formların dilini standart yaptı [@kato1966].

Krein 1947'de pozitif simetrik bir operatörün negatif olmayan bütün öz-eşlenik genişlemelerini, üst ucunda Friedrichs genişlemesi, alt ucunda kendi genişlemesi olan bir aralık olarak betimledi [@krein1947]. Beurling ve Deny, $u \mapsto |u|$ gibi büzülmelerin normu artırmadığı fonksiyon uzaylarını inceledi [@beurlingdeny1958]; ölçütleri bundan doğdu. Fox, Henrici ve Moler'in $9.6397238440$ değeri [@foxhenricimoler1967], sayısal yöntemler için standart bir test oldu.

## Buradan nereye

Bölüm 7, form toplamlarıyla $-\Delta$'ya potansiyeller ekler. Bölüm 9, @thm:qfrm-representation teoreminin 1. maddesini her özdeğer için min-maks ilkesine dönüştürür. Sonlu elemanlar yöntemi, @prop:hilb-galerkin önermesindeki Galerkin yönteminin forma uygulanmasıdır ve C10 onu hata sınırlarıyla geliştirir.

## Başka kitaplar

[@reedsimon1972, Kısım VIII.6] temsil teoremini ispatlar, [@reedsimon1975, Kısım X.3] ise Friedrichs genişlemesini kurar; form toplamları üzerine KLMN teoremi orada Teorem X.17'dir. [@kato1966, Bölüm VI] klasik anlatımdır. [@schmudgen2012, Bölüm 10 ve 14], bölgeler üzerindeki Dirichlet ve Neumann Laplasyenlerini ve Krein, Vishik ve Birman'ın teorisini işler. [@teschl2014, Kısım 2.3], Schrödinger operatörlerini hedefleyen kısa bir anlatım verir.

Mathlib'de sınırlı koersif formlar için Lax ve Milgram teoremi vardır (@exr:qfrm-lax-milgram), ama kapalı sınırsız formlar ve Friedrichs genişlemesi yoktur [@mathlib2026].
