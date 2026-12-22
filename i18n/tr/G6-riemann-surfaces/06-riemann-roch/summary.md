---
title: "Özet"
source: content/G6-riemann-surfaces/06-riemann-roch/summary.md
source_hash: "e3247176"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Efektif bir $D$ böleni için, rezidüleri sıfır olan ve kutuplarının mertebesi en çok $D(p) + 1$ olan diferansiyeller, boyutu $\deg D + g$ olan bir uzay oluşturur. $2g$ periyot koşulu $l(D) \geq \deg D + 1 - g$ Riemann eşitsizliğini verir (@lem:rroc-second-kind, @thm:rroc-riemann-inequality).
- $H^1(D)$, Laurent kuyruğu ailelerinin uzayının, meromorf fonksiyonların kuyruklarına göre bölüm uzayıdır. $D$'ye bir nokta eklendiğinde ya $l$ sayısı $1$ artar ya da $h^1$ sayısı $1$ azalır (@def:rroc-laurent-tail, @def:rroc-h1, @lem:rroc-add-point).
- $h^1(0) = g$. Esas kısımları verilen bir fonksiyon, ancak ve ancak her $\omega$ holomorf diferansiyeli için $r_p \, \omega$'nın rezidülerinin toplamı $0$ ise vardır (@prop:rroc-h1-zero, @cor:rroc-mittag-leffler).
- Riemann-Roch, birinci biçim: $h^1(D)$ sonludur ve $l(D) - h^1(D) = \deg D + 1 - g$'dir (@thm:rroc-first-form).
- Serre dualitesi: $\operatorname{div} \omega \geq D$ olan diferansiyellerin $\Omega(D)$ uzayı, rezidüler aracılığıyla, $H^1(D)$'nin dualidir. Demek ki $h^1(D) = l(K - D)$'dir (@def:rroc-residue-pairing, @thm:rroc-serre-duality).
- Riemann-Roch teoremi: her $D$ böleni için $l(D) - l(K - D) = \deg D + 1 - g$'dir (@thm:rroc-riemann-roch).
- $l(K) = g$. $\deg D > 2g - 2$ ise $l(D) = \deg D + 1 - g$'dir (@prop:rroc-canonical, @prop:rroc-large-degree).
- Cinsi $0$ olan her kompakt yüzey $\mathbb{P}^1$'e biholomorftur. Cinsi $1$ olan her kompakt yüzey, pürüzsüz bir $y^2 = x^3 + Ax + B$ düzlem kübiğine biholomorftur (@thm:rroc-genus-zero, @prop:rroc-genus-one-cubic).
- Derecesi $d \geq 3$ olan pürüzsüz bir düzlem eğrisi üzerinde bütün holomorf diferansiyeller, $\deg P \leq d - 3$ olan $P \, dx/f_y$'lerdir. Böyle hiçbir eğri $\mathbb{P}^1$ değildir (@prop:rroc-plane-differentials, @prop:rroc-cubic-genus).
- Clifford teoremi: $l(D) > 0$ ve $l(K - D) > 0$ ise $2(l(D) - 1) \leq \deg D$'dir (@prop:rroc-clifford).
- Her noktada $g$ boşluk vardır ve $n$, ancak ve ancak bir holomorf diferansiyelin oradaki mertebesi $n - 1$ ise bir boşluktur. Weierstrass noktalarının ağırlıklarının toplamı $g^3 - g$'dir (@def:rroc-gap, @prop:rroc-gaps, @def:rroc-weierstrass-point, @thm:rroc-weierstrass-weight, @alg:rroc-semigroup).
- Hipereliptik bir yüzey üzerinde Weierstrass noktaları, $\mathbb{P}^1$'e giden dönüşümün, her birinin ağırlığı $g(g - 1)/2$ olan $2g + 2$ dallanma noktasıdır. Fermat kuartiğinin ağırlığı $2$ olan $12$ Weierstrass noktası, Klein kuartiğinin ise ağırlığı $1$ olan $24$ Weierstrass noktası vardır (@prop:rroc-hyperelliptic-weierstrass, @ex:rroc-fermat, @ex:rroc-klein).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W(D)$ | $D \geq 0$ için, rezidüleri sıfır olan ve $D$'nin noktalarındaki kutuplarının mertebesi en çok $D(p) + 1$ olan diferansiyeller | @sec:rroc-inequality |
| $r(D)$ | $W(D)$'deki diferansiyellerin periyotlarının rankı | @sec:rroc-inequality |
| $\mathcal{M}(X)$ | $X$ üzerindeki meromorf fonksiyonlar cismi | @sec:rroc-laurent-tails |
| $\mathcal{R}$, $\mathcal{R}(D)$ | meromorf fonksiyon filizlerinin aileleri ve bunlardan $\operatorname{ord}_p r_p \geq -D(p)$ olanlar | @sec:rroc-laurent-tails |
| $\mathcal{T}(D)$ | $D$ için Laurent kuyruk bölenlerinin uzayı | @sec:rroc-laurent-tails |
| $H^1(D)$, $h^1(D)$ | $D$'nin birinci kohomolojisi ve boyutu | @sec:rroc-laurent-tails |
| $\Omega(D)$ | $\operatorname{div} \omega \geq D$ olan diferansiyeller ve $0$ | @sec:rroc-serre-duality |
| $\langle r, \omega \rangle$ | $r_p \, \omega$'nın rezidülerinin toplamı | @sec:rroc-serre-duality |
| $w(p)$ | $p$ noktasının ağırlığı | @sec:rroc-weierstrass |
| $W_z$ | $\Omega(X)$'in bir tabanının $z$ haritasındaki Wronskiyeni | @sec:rroc-weierstrass |
