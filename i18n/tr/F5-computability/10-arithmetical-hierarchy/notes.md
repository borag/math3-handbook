---
title: Notlar
source: content/F5-computability/10-arithmetical-hierarchy/notes.md
source_hash: "126cd949"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kleene 1943'te yüklemleri, özyinelemeli bir yüklemin önündeki niceleyici önekine göre sınıflandırdı ve her düzeyin bir alttaki düzeyden daha büyük olduğunu ispatladı [@kleene1943]. Mostowski bunu bağımsız olarak buldu [@mostowski1947]. Turing kâhinli makineleri 1939'da tanıttı [@turing1939]. Post, dereceleri ve sıçramayı 1948'de tanımladı ve bunların Kleene'nin sınıflarıyla bağını ifade etti [@post1948]. Shoenfield, limit lemmasını bir kâhine göre 1959'da ispatladı [@shoenfield1959]. Putnam ve Gold, 1965'te fikrini sonlu sayıda kez değiştiren tahminleri deneme yanılma yüklemleri ve limitte özyineleme adlarıyla inceledi [@putnam1965; @gold1965]. Kleene'nin ordinal gösterimleri 1938 tarihlidir [@kleene1938]; 1955'te hiperaritmetik kümelerin $\Delta^1_1$ kümeleri olduğunu gösterdi [@kleene1955].

## Buradan nereye

Bölüm 11, $\Sigma_1$ içindeki Turing derecelerini ve Post problemini inceler. Bölüm 12'de sıkıştırılamaz dizgilerden oluşan bir $\Pi_1$ kümesiyle karşılaşılır. Bölüm 13, bir $\Sigma_1$ tanımını tek bir polinom denklemine dönüştürür. F13, teorilerin gücünü hesaplanabilir ordinallerle ölçer.

## Başka kitaplar

[@rogers1967] hiyerarşiyi ve hiperaritmetik kümeleri gayriresmî olarak ele alır. [@soare2016] $\mathrm{Cof}$ kümesinin tamlığını ispatlar ve Turing derecelerini geliştirir. [@mathlib2026] içinde kâhinli hesaplanabilirlik `TuringReducible` adıyla, `≤ᵀ` olarak yazılarak bulunur; `TuringReducible.refl` ve `TuringReducible.trans` ile birlikte gelir. Durma problemi ise `ComputablePred.halting_problem` adıyla yer alır.
