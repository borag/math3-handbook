---
title: "Notlar"
source: content/N12-spectral-theory/12-scattering/notes.md
source_hash: "96fc3d91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Møller dalga operatörlerini 1945'te tanıttı ve Heisenberg'in saçılma matrisini onlarla yazdı [@moller1945]. Jost, saçılma matrisinin bağlı durum olmayan sıfırlarını açıklamak için $f_\pm$ çözümlerini 1947'de tanıttı [@jost1947]. Levinson, radyal problemler için $k = 0$'daki faz ile bağlı durumların sayısı arasındaki bağıntıyı 1949'da buldu [@levinson1949b]. Cook'un 1957 tarihli kısa makalesi @sec:scat-cook kısmının yöntemini verdi [@cook1957]. Aynı yıl Kato ve Rosenblum iz sınıfı teoremini ispatladı [@kato1957; @rosenblum1957]. Agmon'un, rezolvent için gerçek eksenin yakınındaki kestirimleri, kısa menzilli potansiyellerin geniş bir sınıfı için tamlığı verdi [@agmon1975] ve Enss 1978'de paketleri zaman içinde izleyen bir ispat verdi [@enss1978].

## Buradan nereye

C14, tesir kesitlerini ve kısmi dalgaları dalga operatörleri ve saçılma matrisi üzerine kurar. @thm:scat-short-range teoreminin arkasındaki dağılma kestirimi N8 Bölüm 12'den gelir ve N13 ona Bölüm 10 ve 11'de, durağan faz ve paraboloide kısıtlama ile geri döner. Rezonanslar, rezolventin bir operatör olarak devam ettirildiği, Dyatlov ve Zworski'nin teorisine götürür [@dyatlovzworski2019].

## Başka kitaplar

Reed ve Simon [@reedsimon1979], Bölüm XI'de dalga operatörlerini, Cook yöntemini, Kato-Rosenblum teoremini ve Enss yöntemini işler. Yafaev [@yafaev1992] soyut teoriyi eksiksiz olarak verir. Teschl [@teschl2014], bir boyutu Bölüm 9'da, saçılmayı Bölüm 12'de işler. Dyatlov ve Zworski [@dyatlovzworski2019], Bölüm 2'de bir boyuttaki rezonansları, Hislop ve Sigal [@hislopsigal1996] ise Bölüm 16-23'te spektral deformasyonla kuantum rezonanslarını işler.

## Mathlib

Mathlib'de [@mathlib2026] yıldızlı bir monoidin üniter elemanları, `unitary`, ve @exr:scat-lean alıştırmasında kullanılan `field_simp` vardır. Dalga operatörleri, saçılma operatörü ve Jost çözümleri yoktur.
