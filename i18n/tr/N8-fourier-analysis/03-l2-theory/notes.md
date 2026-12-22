---
title: "Notlar"
source: content/N8-fourier-analysis/03-l2-theory/notes.md
source_hash: "bd13a4fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Parseval incelemesini Paris Akademisi'ne 5 Nisan 1799'da okudu ve inceleme 1806'da basıldı [@parseval1806]. İnceleme, iki serinin çarpımı için bir özdeşliği ispatsız olarak ifade eder; @eq:ltwo-polarized bunun Fourier serileri için biçimidir. Fischer ve F. Riesz, Kısım 3.3'teki teoremi Comptes rendus'deki 1907 tarihli notlarda yayımladı [@riesz1907a; @fischer1907]. Fischer ortalamada yakınsaklığı tanıttı ve $L^2$'nin tam olduğunu ispatladı. Riesz, herhangi bir ortonormal sistem için, her karesi toplanabilir dizinin bir fonksiyonun katsayı dizisi olduğunu ispatladı.

Bernstein, @thm:ltwo-bernstein teoremini 1914 tarihli bir notta ispatladı [@bernstein1914]. Herglotz'un 1911 tarihli makalesi, diskte gerçek kısmı pozitif olan kuvvet serilerini Stieltjes integralleriyle temsil eder; bu, @exr:ltwo-herglotz-harmonic alıştırmasındaki biçimdir [@herglotz1911]. Wiener lemmasını Tauber türü teoremler üzerine uzun makalesinde ispatladı [@wiener1932]. Gelfand, bir Banach cebirinin maksimal idealleri yoluyla olan ispatı 1941'de verdi [@gelfand1941].

## Buradan nereye

Bölüm 4, Parseval özdeşliğiyle Wirtinger eşitsizliğini ve izoperimetrik eşitsizliği ispatlar. Bölüm 6, Kısım 3.3'ün $\mathbb{R}^n$ üzerindeki benzerini, Plancherel teoremini ispatlar. Bölüm 8, $H^s(\mathbb{R}^n)$'yi aynı $(1 + |\xi|^2)^s$ ağırlıklarıyla tanımlar ve $s > \frac{n}{2}$ için gömülmesini ispatlar. Bölüm 10, @thm:ltwo-herglotz teoremini Bochner teoremi olarak yerel kompakt değişmeli gruplara genişletir; olasılık cildi P3 ise onu karakteristik fonksiyonlar için ifade eder.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 3], karesel ortalamada yakınsaklığı ve Parseval özdeşliğini Kısım 3.1-3.3 düzeyinde ispatlar. [@katznelson2004, Bölüm I], mutlak yakınsak serileri Bernstein teoremiyle, Fourier-Stieltjes katsayılarını Herglotz teoremiyle birlikte inceler. Kitapta Bölüm VIII, Wiener lemmasını Banach cebirleriyle ispatlar.

Mathlib'de `AddCircle T`'nin $L^2$'sindeki $(e_n)$ ortonormal sistemi `orthonormal_fourier`, yoğunluğu `span_fourierLp_closure_eq_top` ve Hilbert tabanı, `fourierBasis_repr` katsayılarıyla birlikte `fourierBasis` olarak bulunur [@mathlib2026]. Parseval özdeşliği `tsum_sq_fourierCoeff` ve `hasSum_sq_fourierCoeff`, $L^2$'deki yakınsaklık ise `hasSum_fourier_series_L2`'dir. Oradaki ölçü, toplam kütlesi $1$ olan `haarAddCircle`'dır. Mathlib'de @exr:ltwo-herglotz-harmonic alıştırmasındaki çekirdek `herglotzRieszKernel` olarak ve vektör uzayları üzerindeki Sobolev uzayları ılımlı distribüsyonlar yoluyla bulunur. Mathlib'de ne $H^s(\mathbb{T})$ ne de Bernstein ve Herglotz teoremleri vardır.
