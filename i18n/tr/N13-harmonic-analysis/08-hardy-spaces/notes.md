---
title: "Notlar"
source: content/N13-harmonic-analysis/08-hardy-spaces/notes.md
source_hash: "3c6788ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Klasik Hardy uzayları diskteki analitik fonksiyonlardan oluşur. N29'un bir konusu olan bu teorinin başlangıcında Hardy ve F. Riesz vardır. Fefferman ve Stein 1972'de $H^1(\mathbb{R}^n)$'yi maksimal fonksiyonlarla ve Riesz dönüşümleriyle karakterize ettiler ve BMO ile dualiteyi ispatladılar [@feffermanstein1972]. Fefferman dualiteyi 1971'de duyurmuştu [@fefferman1971b]. Coifman doğru üzerinde atomik ayrışımı 1974'te buldu [@coifman1974] ve Latter onu 1978'de $\mathbb{R}^n$'ye genişletti [@latter1978]. Bownik 2005'te, atomlar üzerinde düzgün bir sınırın $H^1$ üzerinde bir sınır gerektirmediğini gösterdi [@bownik2005].

Murat ve Tartar'ın div-curl lemması, zayıf limitler için $E \cdot B$'deki birbirini götürmeyi kullanır [@murat1978]. $\operatorname{div} E^k = 0$ ve $\operatorname{curl} B^k = 0$ olmak üzere $L^2$'de zayıf olarak $E^k \to E$ ve $B^k \to B$ olsun. O zaman distribüsyonlar anlamında $E^k \cdot B^k \to E \cdot B$'dir. Coifman, Lions, Meyer ve Semmes 1993'te böyle çarpımların $H^1$'de olduğunu ispatladılar [@coifmanlions1993].

## Buradan nereye

Bölüm 9 Calderón-Zygmund operatörlerini ağırlıklı $L^p$ üzerinde sınırlar. N29 diskin Hardy uzaylarını ele alır ve N11 doğrusal olmayan denklemler için ikinci türevlerin determinantlarını kullanır.

## Başka kitaplar

[@stein1993, Bölüm III ve IV] bütün $p \le 1$ için $H^p$'yi ve BMO ile dualiteyi ele alır. [@grafakos2014b, Bölüm 2 ve 3] daha çok ayrıntı içerir.

Mathlib'de $L^p$ uzayları ve evrişimler vardır [@mathlib2026], ama atomlar ve $H^1(\mathbb{R}^n)$ uzayı yoktur.
