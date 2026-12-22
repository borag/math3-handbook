---
title: "Değişmeli olmayan gruplar"
source: content/N8-fourier-analysis/09-finite-abelian-groups/08-fagr-link-a8.md
source_hash: "4a2a2527"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A8'in bir okuru, her sonlu grup için bir Fourier dönüşümü bilir.

## Boyutu bir olan matrisler {#sec:fagr-a8-link link=A8}

$G$, her zaman değişmeli olması gerekmeyen, çarpım olarak yazılan sonlu bir grup olsun. $G$'nin, değerlerinin modülü $1$ olan bir karakteri böyle bir grubun yalnızca bir parçasını görür: $\chi(xy) = \chi(yx)$'tir, dolayısıyla $\chi$, $xy$'yi $yx$'ten ayırt edemez. A8, $\chi(x)$ sayılarının yerine matrisler koyar. Onun Fourier dönüşümü (@def:msk-fourier), $G$'nin her $\rho$ indirgenemez temsili için şudur:
$$ \hat f(\rho) = \sum_{x \in G} f(x) \rho(x) $$
ve $f$, @thm:chor-fourier-inversion ile, matrislerin $d_\rho$ boyutu çarpan olmak üzere, izlerin bir toplamı olarak geri elde edilir. Oradaki ispat @thm:chor-orthogonality ortogonallik bağıntılarını kullanır. Boyutu bir olan karakterler için bunlar bizim @thm:fagr-orthogonality teoremimizdir.

$G$ değişmeli olsun. O zaman bütün indirgenemez temsiller için $d_\rho = 1$'dir ve bunlar $\rho \in \hat G$ karakterleridir. A8'in dönüşümünde ne eşlenik ne de $\frac{1}{|G|}$ çarpanı vardır, dolayısıyla şu geçerlidir:
$$ \hat f(\rho) \text{ (A8'de)} \; = \; |G| \, \hat f(\overline{\rho}) \text{ (Kısım 9.3'te).} $$ {#eq:fagr-a8}
A8'in ters çevirme formülü $f(x) = \frac{1}{|G|} \sum_\rho \rho(x^{-1}) \sum_y f(y) \rho(y)$ olur. $\chi = \overline{\rho}$ ile $\rho(x^{-1}) = \chi(x)$'tir ve @eq:fagr-a8 gereğince bu, @eq:fagr-inversion eşitliğidir. Onun ikinci formülü de aynı yolla Plancherel özdeşliğidir. $\sum_\rho d_\rho^2 = |G|$ ve her $d_\rho$ sayısı $1$ olduğundan burada karakterlerin sayısı $|G|$'dir.
