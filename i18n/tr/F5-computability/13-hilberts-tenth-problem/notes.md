---
title: Notlar
source: content/F5-computability/13-hilberts-tenth-problem/notes.md
source_hash: "76d504cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, problemi 1900 tarihli listesinde onuncu sıraya koydu [@hilbert1902b]. Davis, 1953'te normal biçimini verdi ve h.s. kümelerin Diofant kümesi olduğunu sanı olarak öne sürdü [@davis1953]. Robinson 1952'de üstel büyümeyi inceledi [@robinson1952] ve Putnam pozitif değerler için fikri buldu [@putnam1960]. Davis, Putnam ve Robinson 1961'de h.s. kümelerin üstel Diofant olduğunu ispatladı [@davisputnamrobinson1961] ve Matiyasevich ispatı 1970'te tamamladı [@matiyasevich1970]. Davis'in 1973 tarihli anlatımı, Fibonacci sayıları yerine Pell dizilerini kullanır ve bu bölümün ispatıdır [@davis1973]. Jones, Sato, Wada ve Wiens asal polinomu yazdı [@jones1976], Jones evrensel denklemleri yazdı [@jones1982], Jones ve Matiyasevich de yazmaç makineleriyle ispatı yazdı [@jonesmatiyasevich1984].

## Buradan nereye

Bölüm 14, bir hesaplamanın ne kadar sürdüğünü sorar. $\mathbb{Q}$ üzerinde, Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir yanıt bilinmemektedir (@sec:mrdp-link-t1), tam sayılar halkaları üzerindeki problem ise 2024'te çözüldü.

## Başka kitaplar

[@matiyasevich1993], Matiyasevich'in bu problem hakkındaki kendi kitabıdır ve pek çok iyileştirme içerir. [@mathlib2026] içinde `Dioph` ve `Dioph.ex_dioph`, `Pell.xn` ve `Pell.yn` Pell dizileri ile `Pell.pell_eq`, bunların Diofant tanımları `Dioph.xn_dioph` ve `Dioph.pell_dioph`, ayrıca Matiyasevich lemması `Pell.matiyasevic` vardır. Üs almanın Diofant olduğunu `Pell.eq_pow_of_pell` ve `Dioph.pow_dioph` olarak ispatlar. @thm:mrdp-mrdp teoremi orada yoktur.
