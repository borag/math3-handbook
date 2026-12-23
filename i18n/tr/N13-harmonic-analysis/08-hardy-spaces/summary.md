---
title: "Özet"
source: content/N13-harmonic-analysis/08-hardy-spaces/summary.md
source_hash: "89f7d614"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $H^1$ atomu bir $Q$ küpü üzerinde yaşar, integrali $0$'dır ve $|a| \le \frac{1}{|Q|}$'yu sağlar (@def:hhs-atom). $H^1$ uzayı, $\sum_j |c_j| < \infty$ olan $\sum_j c_j a_j$ toplamlarından oluşur. Normu böyle bütün toplamlar üzerinden infimumdur (@def:hhs-hardy-space) ve bu uzay bir Banach uzayıdır (@prop:hhs-complete).
- $1 < q \le \infty$ için $L^q$ atomları aynı uzayı verir (@prop:hhs-l2-atoms).
- $T$, $L^2$ üzerinde sınırlı olsun ve çekirdeği Hörmander koşulunu sağlasın. O zaman $T$, $H^1$'i $L^1$'e götürür (@thm:hhs-singular).
- $f \in L^1$ için şu koşulların her biri $f \in H^1$'e denktir: $M_\Phi f \in L^1$, $\mathcal{G} f \in L^1$ (@thm:hhs-maximal) ve bütün $j$'ler için $R_j f \in L^1$ (@thm:hhs-riesz). Doğru üzerinde sonuncusu $Hf \in L^1$'dir.
- $H^1$'in dual uzayı BMO'dur. Fonksiyonel, $fb \in L^1$ ise $\int fb$, genel olarak $\sum_j c_j \int a_j b$'dir (@thm:hhs-duality).
- $n \ge 2$, $1 < p < \infty$, $E \in L^p$, $B \in L^{p'}$, $\operatorname{div} E = 0$ ve $\operatorname{curl} B = 0$ olsun. O zaman $E \cdot B \in H^1$'dir (@thm:hhs-div-curl). Demek ki gerçek $u_i \in W^{1,n}$ için $\det Du \in H^1$'dir (@cor:hhs-jacobian).
- $L^2$ üzerinde ve $H^1$'den $L^1$'e sınırlı olan bir doğrusal operatör, $1 < p < 2$ için $L^p$ üzerinde sınırlıdır (@thm:hhs-interpolation).
- @alg:hhs-hilbert-l1 bir basamak fonksiyonu için $\lVert Hf \rVert_1$'i, @alg:hhs-atoms bir tablonun dyadik atomlarını hesaplar.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $H^1(\mathbb{R}^n)$ | gerçek Hardy uzayı | @sec:hhs-atoms |
| $\lVert f \rVert_{H^1}$ | $f$'nin bütün atomik ayrışımları üzerinden $\sum_j \lvert c_j \rvert$'nin infimumu | @sec:hhs-atoms |
| $\mathcal{G} f$ | grand maksimal fonksiyon | @sec:hhs-maximal |
| $M_\Phi f$ | tek bir $\Phi$ çekirdeğinin maksimal fonksiyonu | @sec:hhs-maximal |
| $\ell_b$ | bir $b \in \mathrm{BMO}$ fonksiyonunun $H^1$ üzerindeki fonksiyoneli | @sec:hhs-duality |
