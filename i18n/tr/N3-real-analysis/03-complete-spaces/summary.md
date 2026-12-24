---
title: Özet
source: content/N3-real-analysis/03-complete-spaces/summary.md
source_hash: "91376b41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir metrik uzayın bir dizisinin terimleri birbirine yaklaşıyorsa, yani tüm $m, n \ge N$ için $d(x_m, x_n) < \varepsilon$ oluyorsa, bu dizi bir Cauchy dizisidir (@def:cmpl-cauchy). Her yakınsak dizi bir Cauchy dizisidir ve her Cauchy dizisi sınırlıdır (@prop:cmpl-cauchy-bounded). Geometrik bir dizi gibi küçülen adımlar bir Cauchy dizisi verir (@prop:cmpl-geometric-steps).
- Bir dizinin Cauchy dizisi olup olmaması yalnızca açık kümelere değil, metriğe de bağlıdır. $\mathbb{R}$ üzerindeki arctan metriği olağan metriğe denktir, ama bu metrik için $x_n = n$ dizisi limiti olmayan bir Cauchy dizisidir.
- Bir metrik uzayın her Cauchy dizisi yakınsıyorsa bu uzay tamdır (@def:cmpl-complete). $\mathbb{R}$ ve $\mathbb{R}^m$ uzayları tamdır, $\mathbb{Q}$ ve $(0, 1)$ tam değildir. Tam bir uzayın bir alt kümesi, ancak ve ancak kapalıysa tamdır (@thm:cmpl-closed-subspace).
- Sınırlı fonksiyonların düzgün uzaklıkla donatılmış $B(X)$ uzayı tamdır (@thm:cmpl-bounded-functions); $C[a, b]$, $\ell^\infty$ ve $\ell^2$ de öyledir. $L^1$ uzaklığıyla $C[0, 1]$ uzayı tam değildir (@prop:cmpl-l1-incomplete).
- Tam bir uzayda, çapları $0$'a yakınsayan, boş olmayan iç içe kapalı kümelerin tek bir ortak noktası vardır (@thm:cmpl-cantor-intersection). Koşulların her biri gereklidir.
- $X$'in bir tamlaması, $X$'i yoğun bir alt kümesi üzerine izometrik olarak gömen bir dönüşümle birlikte tam bir $\widehat{X}$ uzayıdır (@def:cmpl-completion). Her metrik uzayın bir tamlaması vardır ve bu, Cauchy dizilerinin sınıflarından kurulur (@thm:cmpl-completion-exists). Tamlama, $X$'i sabit bırakan bir izometri farkıyla tektir.
- Yoğun bir alt kümeden tam bir uzaya tanımlı düzgün sürekli bir dönüşüm, bütün uzayın sürekli bir dönüşümüne tek bir biçimde genişler (@thm:cmpl-extension). Bu, $2^q$ fonksiyonunu rasyonel sayılardan $\mathbb{R}$ üzerindeki $2^x$ fonksiyonuna genişletir.
- Olağan uzaklık için $\mathbb{Q}$'nun tamlaması $\mathbb{R}$'dir. $p$-adik uzaklık için ise tamlaması, $p$-adik sayıların $\mathbb{Q}_p$ cismidir (@def:cmpl-p-adic-numbers). $\mathbb{Q}_5$ içinde $-1$ sayısının bir karekökü vardır (@prop:cmpl-hensel-five). @alg:cmpl-hensel bu kökün basamaklarını tek tek hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\widehat{X}$ | $X$ metrik uzayının tamlaması, $X$'in yoğun olarak yer aldığı tam bir uzay | @sec:cmpl-completion |
| $[x_n]$ | $(x_n)$ Cauchy dizisinin sınıfı, ona uzaklığı 0'a yakınsayan diziler | @sec:cmpl-completion |
| $\mathbb{Q}_p$ | $p$-adik sayıların cismi, $\mathbb{Q}$'nun $p$-adik uzaklık için tamlaması | @sec:cmpl-reals-padics |
| $\mathbb{Z}_p$ | $p$-adik tam sayıların halkası, $\mathbb{Q}_p$'nin kapalı birim yuvarı | @sec:cmpl-reals-padics |
