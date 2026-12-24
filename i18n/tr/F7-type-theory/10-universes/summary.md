---
title: Özet
source: content/F7-type-theory/10-universes/summary.md
source_hash: "8b66ecd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bütün tiplerin tek bir tipi, bir tip teorisini tutarsız yapar. Bu yüzden Lean bir evren kulesi kurar: `Prop : Type`, `Type : Type 1` ve böyle devam eder (@sec:univ-why, @fig:univ-opening).
- Kümülatif evrenler, bir evrenin her tipini bir sonrakine koyar (@def:univ-cumulative, @fig:univ-cumulative). Lean bu kural yerine tipleri `ULift` ve `PLift` ile yükseltir (@prop:univ-ulift).
- Bir Π-tipi, parçalarının düzeylerinin $\mathrm{imax}$ değerinde yaşar. Bu yüzden `Prop` içine giden bir Π-tipi bir önermedir (@def:univ-level, @def:univ-imax, @fig:univ-imax, @prop:univ-imax-prop).
- Düzeyler arasındaki $l \le m$ bağıntısına, $2^n$ duruma bölerek karar verilir (@alg:univ-levels, @thm:univ-level-decidable, @fig:univ-constraints). Düzey değişkenleri olan bir bildirimin her düzeyde bir örneği vardır (@prop:univ-polymorphism).
- `Prop` impredikatiftir (@prop:univ-prop-impredicative, @fig:univ-prop). Bu, F sisteminin kodlamalarını geri getirir. Bedeli şudur: `Or` ve diğer çoğu önermenin büyük elemesi yoktur (@thm:univ-no-large-or).
- `Type : Type` olduğunda Hurkens'in terimi $\bot$ önermesini ispatlar (@thm:univ-hurkens, @fig:univ-hurkens). $s : s$ aksiyomuna ve $(s, s)$ kuralına sahip her sistem tutarsızdır ve bu terimin normal biçimi yoktur (@thm:univ-girard, @alg:univ-hurkens, @fig:univ-loop).
- Lean'de bir önermenin herhangi iki ispatı tanımsal olarak eşittir (@prop:univ-irrelevance). Yalnızca kurucusu olmayan ya da argümanları ispat veya indis olan tek bir kurucusu bulunan bir önerme her sıraya elenir (@def:univ-subsingleton-elim, @thm:univ-subsingleton, @alg:univ-subsingleton, @fig:univ-elimination). Bu yüzden `∃` tanığını gizler (@prop:univ-exists-truncated).
- Küme modelinde `Prop`, iki doğruluk değerinden oluşan kümedir ve `Type u`, erişilemez bir kardinaldeki bir $V_\kappa$ aşamasıdır (@fig:univ-sizes).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $*$, $\square$, $\triangle$ | Hurkens'in $\lambda U^-$ sisteminin sıraları | @sec:univ-girard-paradox |
| $\mathrm{El}$ | à la Tarski bir evrenin kod çözümü | @sec:univ-hierarchy |
| $\mathrm{imax}\,l\,m$ | $m$ sıfırsa 0, değilse $l$ ile $m$'nin maksimumu olan düzey | @sec:univ-levels |
| $[\![l]\!]_\rho$ | bir düzey ifadesinin $\rho$ değerlemesindeki değeri | @sec:univ-levels |
| $l \le m$, $l \equiv m$ | düzeylerin her değerleme için eşitsizliği ve denkliği | @sec:univ-levels |
| $\bot$, $\neg A$ | $\Pi q{:}*.\,q$ ve $A \to \bot$ | @sec:univ-girard-paradox |
| $\mathcal{P}X$ | $X$ üzerindeki $X \to *$ yüklemleri | @sec:univ-girard-paradox |
