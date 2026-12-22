---
title: Notlar
source: content/F5-computability/05-lambda-calculus/notes.md
source_hash: "f85fe6ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Church, λ-gösterimini 1932'de bir mantık sisteminde tanıttı [@church1932]. Kleene ve Rosser 1935'te bu sistemin tutarsız olduğunu ispatladı [@kleenerosser1935], ancak saf hesap ayakta kaldı. Church ve Rosser 1936'da konfluentliği ispatladı [@churchrosser1936]. Church, λ-tanımlanabilir fonksiyonları kullanarak ilk karar verilemez problemi verdi [@church1936a]. Kleene bunların genel özyinelemeli fonksiyonlarla aynı olduğunu [@kleene1936a], Turing ise kendi makinelerinin hesapladığı fonksiyonlarla aynı olduğunu ispatladı [@turing1937a]. Schönfinkel 1924'te bağlı değişkenleri ortadan kaldırdı [@schonfinkel1924] ve Curry 1930'dan itibaren kombinatör mantığını kurdu [@curry1930]. Paralel indirgemeyle ispat Tait ve Martin-Löf'e, üçgen ise Takahashi'ye aittir [@takahashi1995].

## Buradan nereye

Bölüm 6, durma probleminin karar verilemez olduğunu ve dolayısıyla bir terimin normal biçimi olup olmadığının da karar verilemez olduğunu ispatlar (@exr:lcalc-undecidable). Bölüm 8, Kleene'nin özyineleme teoremini ispatlar. Bu teorem, bu bölümdeki sabit nokta teoreminin programlar için olan biçimidir. F7, tipsiz hesabı yeniden geliştirir, terimlere tipler ekler, tipli terimlerin normalleştiğini ispatlar ve tipli terimleri ispat olarak okur.

## Başka kitaplar

[@barendregt1984], tipsiz hesap için başvuru kitabıdır. [@hindley2008], λ-terimlerini ve kombinatörleri yan yana ele alır. Mathlib'de tipsiz λ-hesabı yoktur. Mathlib'in `Nat.Partrec` yapısı @thm:lcalc-equivalence için hedeftir [@mathlib2026].
