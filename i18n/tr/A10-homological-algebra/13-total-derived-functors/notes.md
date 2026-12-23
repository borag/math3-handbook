---
title: "Notlar"
source: content/A10-homological-algebra/13-total-derived-functors/notes.md
source_hash: "e6c83ecb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Toplam türetilmiş funktörler ve evrensel özellik, türetilmiş kategorilerin Grothendieck ve Verdier tarafından yapılan ilk tanımına aittir [@verdier1996]. Brenner ve Butler, sonlu boyutlu cebirler için eğme funktörlerini 1980'de ortaya koydu [@brennerbutler1980]. Happel konuyu 1987'de türetilmiş kategoriye taşıdı [@happel1987]. Rickard'ın 1989 tarihli teoremi [@rickard1989], türetilmiş kategoriler için Morita teoremidir. Lunts ve Orlov zenginleştirmelerin biricikliğini 2010'da ispatladı [@luntsorlov2010].

## Buradan nereye

Bu bölüm cildi kapatır. Cebirsel geometride $\mathbf{R}f_\ast$ ve $\mathbf{L}f^\ast$ funktörleri, şemalar üzerinde Kısım 13.5'in izdüşüm formülünü ve taban değişimini sağlar. Oradaki dualite teoremleri, $\mathbf{R}f_\ast$'nin bir sağ eşleniği olduğunu söyler. Temsil teorisinde Broué'nin sanısı iki sonlu grubun bloklarını türetilmiş bir denklikle karşılaştırır (@exr:tdrf-broue).

Mathlib'de [@mathlib2026] evrensel özellik, bir funktör ve tersinir hâle gelen bir morfizmalar sınıfı için, `CategoryTheory.Functor.IsRightDerivedFunctor` olarak vardır. @exr:tdrf-lean alıştırmasının konusu budur.

## Başka kitaplar {#sec:tdrf-other-books}

Weibel [@weibel1994, Bölüm 10], $\mathbf{R}F$'yi aynı evrensel özellikle tanımlar ve bileşke teoremini ve $\mathbf{R}\operatorname{Hom}$'u içerir. Gelfand ve Manin [@gelfandmanin2003, Bölüm III], bizim gibi, uyarlanmış sınıflarla çalışır. Kashiwara ve Schapira [@kashiwaraschapira2006] sınırsız kompleksleri ve demetleri ayrıntılı olarak ele alır. Keller'in derlemesi [@keller2006], dg kategorileri üzerine okunacak iyi bir sonraki metindir.
