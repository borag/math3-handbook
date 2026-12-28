---
title: Notlar
source: content/P7-mathematical-statistics/11-bernstein-von-mises/notes.md
source_hash: "a50c3052"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Pierre-Simon Laplace, 1774'te, binom verileri ve düzgün önsel için sonsal dağılımın normal biçimini buldu [@laplace1774]. Sergei Bernstein, 1917 tarihli ders notlarında binom verileri için tam bir ispat verdi; Richard von Mises böyle teoremleri 1919'da ve 1931 tarihli kitabında ispatladı. Lucien Le Cam'ın 1953 tarihli tezinde, dağılımları aynı olan bağımsız veriler için, toplam varyasyonda genel bir teorem vardır. Bu tarihi Hans Fischer anlatır [@fischer2025].

Lorraine Schwartz, Bayes yöntemleri üzerine çalışmasını 1965'te yayımladı [@schwartz1965]. Gideon Schwarz başka bir kişidir.

## Buradan nereye

Bölüm 12, hiçbir kestiricinin limit dağılımının hangi anlamda daha iyi olmadığını gösterir. P17'de fonksiyonlar üzerinde önseller vardır; orada inanılır kümelerin kapsaması başlı başına bir konudur.

## Başka kitaplar

Van der Vaart'ın kitabında Bayes yöntemleri üzerine bir bölüm vardır [@vandervaart1998]. Robert Kass ve Adrian Raftery, Bayes faktörlerini ve kullanımlarını gözden geçirir [@kassraftery1995].

## Lean

Mathlib'de çekirdekler olarak sonsal dağılımlar, `ProbabilityTheory.posterior`, ve Öklid uzayları üzerinde normal dağılımlar, `ProbabilityTheory.multivariateGaussian`, vardır [@mathlib2026]. Sonsal dağılımların tutarlılığı ve Bernstein ile von Mises'in bir teoremi orada yoktur.
