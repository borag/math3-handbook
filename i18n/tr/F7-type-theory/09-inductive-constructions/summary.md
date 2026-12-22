---
title: Özet
source: content/F7-type-theory/09-inductive-constructions/summary.md
source_hash: "09a43da9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tümevarımsal yapılar hesabı, $\mathrm{Sort}\,u$ sıralarına, tanımlardan ve tümevarımsal bildirimlerden oluşan bir global ortama, ayrıca δ-adımlarına ve ι-adımlarına sahip yapılar hesabıdır (@fig:cic-opening, @fig:cic-family). Coq ve Lean bunun iki sürümüdür.
- $\mathcal{E}; \Gamma \vdash t : A$ yargısı bir ortam ve bir bağlam içerir (@def:cic-environment). Bir Π-tipinin düzeyi $\mathrm{imax}(u, v)$'dir, bu yüzden `Prop` impredikatiftir ve çevrim β, δ, ι ve η ile üretilir (@def:cic-judgement, @fig:cic-conversion).
- Bir bildirim, iyi tiplenmişse, parametrelerinde düzgünse, kesin pozitifse ve evrenine sığıyorsa kabul edilebilirdir (@def:cic-inductive). Karşılıklı tipler bir indis üzerinde tek bir ailedir (@prop:cic-mutual), iç içe tipler ise karşılıklı tiplerdir (@def:cic-nested, @thm:cic-nested-reduction, @fig:cic-nested).
- Coq sabit noktaları koruma koşuluyla denetler (@def:cic-guard, @fig:cic-guard), Lean ise yalnızca özyineleyicileri bilir. Her biri diğeriyle yazılabilir (@prop:cic-recursor-guard).
- İndirgeme konfluenttir (@thm:cic-confluence) ve tipi korur (@thm:cic-subject-reduction), tipler de çevrim farkıyla tektir (@prop:cic-unique-type). Werner'in normalleşme teoremi (@thm:cic-sn) tip denetimini karar verilebilir kılar (@thm:cic-decidable).
- Go çekirdeği tipleri çıkarır, zayıf baş normal biçime indirger ve çevrimi tembel δ-indirgeme ile test eder (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq, @fig:cic-kernel). $n + 0 = n$ eşitliğini çevrimle kabul eder, $0 + n = n$ eşitliğini reddeder (@prop:cic-nat-add, @fig:cic-trace) ve sağlamdır (@prop:cic-kernel-sound).
- Lean'de tanımsal eşitlik geçişken değildir (@prop:cic-transitivity, @fig:cic-transitivity) ve normal biçimi olmayan tipli bir terim vardır (@prop:cic-abel-coquand).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{E}$ | aksiyomlardan, tanımlardan ve tümevarımsal bildirimlerden oluşan bir global ortam | @sec:cic-rules |
| $\mathcal{E}; \Gamma \vdash t : A$ | $t$, $\mathcal{E}$ ortamında $\Gamma$ bağlamıyla $A$ tipindedir | @sec:cic-rules |
| $\mathrm{Sort}\,u$ | $u$ düzeyindeki sıra; $\mathrm{Prop} = \mathrm{Sort}\,0$ ve $\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$ | @sec:cic-rules |
| $\mathrm{imax}(u, v)$ | bir Π-tipinin düzeyi: $v = 0$ ise 0, aksi hâlde $\max(u, v)$ | @sec:cic-rules |
| $c \to_\delta t$ | $c := t$ tanımını açan δ-adımı | @sec:cic-rules |
