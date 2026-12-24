---
title: Özet
source: content/A5-galois-theory/12-infinite-galois/summary.md
source_hash: "36b00af2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $p^{n!}$ elemanlı cisimlerden oluşan bir zincirin birleşimi, $\mathbb{F}_p$ cisminin bir cebirsel kapanışı $\overline{\mathbb{F}}_p$'dir. Bu cismin her $d$ için bir $\mathbb{F}_{p^d}$ alt cismi vardır ve $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$ bağıntısı ancak ve ancak $m \mid d$ ise sağlanır (@prop:igal-closure-fp).
- Profinit tam sayılar $\widehat{\mathbb{Z}}$, her $n$ için $a_n \in \mathbb{Z}/n$ olan uyumlu $(a_n)$ ailelerinden oluşur (@def:igal-zhat). $\overline{\mathbb{F}}_p$ cisminin otomorfizmaları, $\widehat{\mathbb{Z}}$'ye izomorf bir grup oluşturur. Frobenius bu grupta 1 tam sayısına karşılık gelir (@thm:igal-galois-fp).
- $n$'nin 2-kısmında $e_n \equiv 0$, tek sayı olan kısmında $e_n \equiv 1$ olan aile bir tam sayı değildir. Bu yüzden ona karşılık gelen otomorfizma Frobenius'un bir kuvveti değildir (@ex:igal-not-power). Ama düzeylerin her sonlu kümesi için, o düzeylerde bu otomorfizmayla örtüşen bir Frobenius kuvveti vardır.
- Grupların ters limiti, bir çarpımdaki uyumlu ailelerin grubudur (@def:igal-inverse-limit). Profinit grup, sonlu grupların ters limitidir (@def:igal-profinite-group). $p$-adik tam sayılar $\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$ ile verilir ve $\widehat{\mathbb{Z}} \cong \prod_\ell \mathbb{Z}_\ell$ olur (@prop:igal-zhat-product).
- Sonsuz bir Galois genişlemesinin Galois grubu, sonlu Galois alt genişlemelerinin gruplarının ters limitidir (@thm:igal-galois-limit). Cisim sayılabilir ise sonlu parçalardaki otomorfizmalar bütün cisme genişler (@prop:igal-extend).
- Krull topolojisinde açık alt gruplar, $E$ sonlu olmak üzere bir $\operatorname{Gal}(L/E)$ grubunu içerir (@def:igal-krull). Açık alt gruplar sonlu indeksli kapalı alt gruplardır ve sonlu indeksli kapalı alt gruplar açıktır (@prop:igal-closed-open).
- Temel teorem, ara cisimleri kapalı alt gruplarla eşleştirir. Herhangi bir $H$ alt grubunun sabit cisminin grubu $\overline{H}$'dir (@thm:igal-fundamental). $\langle\operatorname{Fr}\rangle$ alt grubu $\widehat{\mathbb{Z}}$ içinde yoğundur ve yalnızca $\mathbb{F}_p$ cismini sabit bırakır.
- $\mathbb{Q}(\zeta_{p^\infty})$ cisminin Galois grubu $\mathbb{Z}_p^\times$'dir. Maksimal Abel genişlemesi $\mathbb{Q}^{\mathrm{ab}}$'nin Galois grubu ise $\widehat{\mathbb{Z}}^\times$'dir (@thm:igal-cyclotomic).
- Bütün asalların karekökleri, işaret dizilerinin $(\mathbb{Z}/2)^{\mathbb{N}}$ grubunu verir ve bu durumda sayılabilir çoklukta ikinci dereceden alt cisim vardır (@prop:igal-square-roots). Bu grubun indeksi 2 olan sayılamaz çoklukta alt grubu vardır ve sayılabilir çokluktakiler dışında hepsi yoğundur, sabit cisimleri $\mathbb{Q}$'dur (@prop:igal-index-two).
- Mutlak Galois grubu $G_K$, ayrılabilir kapanışın grubudur (@sec:igal-absolute). Sonlu bir cisim için $\widehat{\mathbb{Z}}$, $\mathbb{R}$ için $\mathbb{Z}/2$ olur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\widehat{\mathbb{Z}}$ | profinit tam sayılar, $\mathbb{Z}/n$ gruplarının ters limiti | @sec:igal-closure-fp |
| $\varprojlim G_n$ | $G_n$ gruplarından oluşan bir ters sistemin ters limiti | @sec:igal-limits |
| $\mathbb{Z}_p$ | $p$-adik tam sayılar halkası, $\mathbb{Z}/p^k$ halkalarının ters limiti | @sec:igal-limits |
| $\mathbb{Q}^{\mathrm{ab}}$ | $\mathbb{Q}$'nun bütün birim kökleriyle üretilen maksimal Abel genişlemesi | @sec:igal-cyclotomic |
| $G_K$ | bir $K$ cisminin mutlak Galois grubu | @sec:igal-absolute |
