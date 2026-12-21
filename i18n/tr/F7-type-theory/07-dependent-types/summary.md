---
title: Özet
source: content/F7-type-theory/07-dependent-types/summary.md
source_hash: "df321d55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Π-tipi $\Pi x{:}A.B$, sonuç tipi argümanın adını taşıyan fonksiyonların tipidir (@def:dept-pi). Ok ve $\forall$ onun özel durumlarıdır (@prop:dept-arrow, @prop:dept-forall-rules).
- Bir Σ-tipi $\Sigma x{:}A.B$, ikinci tipi birinci parçaya bağlı olan ikilileri tutar (@def:dept-sigma). `Exists` yalnızca önermelere eleme yapar, bu yüzden birinci izdüşümü yoktur (@prop:dept-exists).
- Bir saf tip sisteminde (@def:dept-pts) özne indirgemesi geçerlidir (@thm:dept-subject-reduction). λ-küpünde bunlardan sekiz tane vardır (@thm:dept-cube) ve F sistemi $\lambda 2$'dir (@prop:dept-system-f).
- Yapılar hesabı $\lambda C$ dört kuralın hepsini içerir (@def:dept-coc), yüksek mertebeden mantığı kodlar ve güçlü normalleşendir (@thm:dept-coc-sn).
- Çevrim, normal biçimleri karşılaştırır (@thm:dept-decidable) ve normal biçimler değerlendirmeyle normalleştirme ile hesaplanır (@prop:dept-nbe). İki yönlü denetim çevrimi yalnızca kip değişiminde kullanır (@thm:dept-bidirectional).
- Lean'de ayrıntılandırıcı örtük argümanları doldurur ve çekirdek tam terimi denetler (@fig:dept-elaboration).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Pi x{:}A.B$ | her $a : A$ elemanını $B[x := a]$ içindeki bir terime gönderen fonksiyonların Π-tipi | @sec:dept-pi |
| $\Sigma x{:}A.B$ | $a : A$ ve $b : B[x := a]$ ikililerinin Σ-tipi | @sec:dept-sigma |
| $\mathrm{fst}$ | bir ikilinin birinci izdüşümü | @sec:dept-sigma |
| $\mathrm{snd}$ | bir ikilinin ikinci izdüşümü | @sec:dept-sigma |
| $*$ | bir saf tip sisteminde tiplerin sırası | @sec:dept-cube |
| $\square$ | bir saf tip sisteminde türlerin sırası | @sec:dept-cube |
| $(s_1, s_2, s_3)$ | bir saf tip sisteminin kuralı | @sec:dept-cube |
| $\lambda C$ | yapılar hesabı, λ-küpünün dört kuralın hepsini içeren köşesi | @sec:dept-coc |
| $A \equiv B$ | çevrim | @sec:dept-checking |
| $\Gamma \vdash t \Rightarrow A$ | $t$, $A$ tipini çıkarır | @sec:dept-checking |
| $\Gamma \vdash t \Leftarrow A$ | $t$, $A$ tipine karşı denetlenir | @sec:dept-checking |
| $(c : A)$ | bir tip notu | @sec:dept-checking |
