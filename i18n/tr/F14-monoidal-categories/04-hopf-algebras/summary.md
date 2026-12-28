---
title: Özet
source: content/F14-monoidal-categories/04-hopf-algebras/summary.md
source_hash: "0837960c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir monoid nesnesi modüller üzerinde etki eder (@def:hpfm-module) ve gevşek monoidal funktörler monoidleri ve modülleri korur (@prop:hpfm-lax-monoid).
- $\mathsf{Ord}$'daki her dönüşüm, yinelenen çarpımların bir toplamıdır. Dolayısıyla katı bir monoidal kategorideki bir monoid, $\mathsf{Ord}$'dan çıkan bir katı monoidal funktörle aynı şeydir (@thm:hpfm-universal-monoid).
- Bir komonoid, baş aşağı çevrilmiş bir monoiddir. Sonlu çarpımları olan bir kategoride her nesnenin tam olarak bir komonoid yapısı vardır (@prop:hpfm-set-comonoid). Vektör uzaylarında komonoid bir kocebirdir.
- Bir komonoidden bir monoide giden dönüşümler evrişim altında bir monoid oluşturur (@prop:hpfm-convolution). Farklı grup benzeri elemanlar doğrusal bağımsızdır (@prop:hpfm-grouplike).
- Bir bicebirde $\Delta$ ve $\varepsilon$ cebir homomorfizmalarıdır ya da, aynı şey olarak, $\mu$ ve $\eta$ kocebir morfizmalarıdır (@prop:hpfm-bialgebra).
- Antipot, birim dönüşümün evrişim altındaki tersidir. Tektir, çarpımları ve koçarpımları ters çevirir ve $H$ değişmeli ya da kodeğişmeli ise $S^2 = 1$'dir (@thm:hpfm-antipode).
- Kümelerdeki Hopf monoidleri gruplardır (@prop:hpfm-set-hopf). Bir bicebir, ancak ve ancak kayma dönüşümü birebir örten ise bir Hopf cebiridir (@thm:hpfm-shear).
- $H_{n, q}$ Taft cebirinin boyutu $n^2$, antipodunun mertebesi $2n$'dir (@thm:hpfm-taft).
- Sonlu boyutlu bir Hopf cebirinin duali bir Hopf cebiridir (@thm:hpfm-dual).
- Bir Frobenius cebiri, modül olarak dual uzayına izomorftur. Ayrıca $a \Delta(b) = \Delta(ab) = \Delta(a) b$ olan bir koçarpımı vardır (@thm:hpfm-frobenius).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{Mod}_M(\mathcal{C})$ | $M$ monoid nesnesi üzerindeki modüllerin kategorisi | @sec:hpfm-monoids |
| $\mathsf{Ord}$ | tensör çarpımı $m \oplus n$ toplamı olan, sonlu sıralı $n$ kümelerinin kategorisi | @sec:hpfm-monoids |
| $\mu_k$ | bir monoid nesnesinde $k$ çarpanın çarpımı | @sec:hpfm-monoids |
| $\Delta$, $\varepsilon$ | koçarpım ve kobirim | @sec:hpfm-coalgebras |
| $c_1 \otimes c_2$ | bir toplam işaretiyle, Sweedler gösteriminde $c$'nin koçarpımı | @sec:hpfm-coalgebras |
| $f * g$ | $f$ ve $g$'nin evrişimi | @sec:hpfm-coalgebras |
| $G(C)$, $P(C)$ | grup benzeri elemanlar ve ilkel elemanlar | @sec:hpfm-coalgebras, @sec:hpfm-bialgebras |
| $S$ | antipot | @sec:hpfm-antipode |
| $\beta$ | $x \otimes y \mapsto \sum x_1 \otimes x_2 y$ kayma dönüşümü | @sec:hpfm-hopf-monoids |
| $H_{n, q}$ | Taft cebiri | @sec:hpfm-taft |
| $\widehat{G}$ | $G$'nin karakterler grubu | @sec:hpfm-frobenius |
| $\tau$, $a \tau$ | bir Frobenius formu; $x \mapsto \tau(xa)$ formu | @sec:hpfm-frobenius |
