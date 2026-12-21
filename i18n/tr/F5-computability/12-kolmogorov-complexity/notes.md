---
title: Notlar
source: content/F5-computability/12-kolmogorov-complexity/notes.md
source_hash: "e53a1a04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Solomonoff, 1964'te bir dizginin karmaşıklığını onu üreten en kısa programlarla tanımladı ve bunu tümevarımsal çıkarımın temeli olarak kullandı [@solomonoff1964]. Kolmogorov bunu 1965'te bir bilgi ölçüsü olarak önerdi [@kolmogorov1965], Chaitin ise onu bağımsız olarak buldu [@chaitin1966]. Martin-Löf, rastgele dizileri etkin testlerle tanımladı [@martinlof1966]. Chaitin kendi eksiklik teoremini 1974'te ispatladı [@chaitin1974]. Levin ve Chaitin önek içermeyen karmaşıklığı, Chaitin ayrıca $\Omega$ sayısını ortaya koydu [@levin1974; @chaitin1975]. Hennie, tek şeritli makineleri geçiş dizileriyle sınırladı [@hennie1965].

## Buradan nereye

Bölüm 13, h.s. kümeleri Diofant denklemlerine dönüştürür, Bölüm 14 ise hesaplamaları zamanla ölçer. F21, rastgele dizilerin teorisini $K$ ve $\Omega$ üzerine kurar.

## Başka kitaplar

[@li2019] standart başvuru kaynağıdır; sıkıştırılamazlık yöntemini ve birçok uygulamayı içerir. [@mathlib2026] içinde Kolmogorov karmaşıklığı yoktur. Orada `Nat.geomSum_eq` ve `Nat.geomSum_lt` vardır. Bunlar @thm:kolm-incompressible teoreminin arkasındaki sayımlardır.
