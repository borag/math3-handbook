---
title: "Özet"
source: content/G6-riemann-surfaces/04-hodge-decomposition/summary.md
source_hash: "da73f24f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Harmonik bir diferansiyel, $\star \omega$'sı da kapalı olan kapalı bir $\omega$ $1$-formudur. Yerel olarak, $u$ harmonik olmak üzere $du$'dur; $\alpha$ ve $\beta$ holomorf olmak üzere $\alpha + \bar\beta$'dır. Bir simit üzerinde harmonik diferansiyeller $a \, dx + b \, dy$'lerdir (@def:hodg-harmonic-differential, @prop:hodg-harmonic-local, @prop:hodg-harmonic-split, @prop:hodg-torus).
- $L^2(X)$, kompakt destekli pürüzsüz $1$-formların tamlamasıdır. Bir tam iç çarpım uzayında her kapalı alt uzayın bir ortogonal tümleyeni vardır (@def:hodg-square-integrable, @lem:hodg-embed, @thm:hodg-projection).
- Weyl lemması: $L^2(X)$'in bütün $df$ ve $\star df$'lere ortogonal olan bir elemanı pürüzsüz bir harmonik diferansiyeldir. İspat küçük diskler üzerinde ortalama alır (@thm:hodg-weyl, @prop:hodg-smooth-parts).
- Herhangi bir Riemann yüzeyi üzerinde normu sonlu olan pürüzsüz bir form, parçaları ortogonal olmak üzere $h + df + \star dg$'dir. Kompakt bir yüzey üzerinde her kapalı form, biricik bir harmonik diferansiyel artı bir tam formdur ve bu diferansiyel, sınıfında normu en küçük olandır (@thm:hodg-decomposition, @prop:hodg-closed-split).
- Cinsi $g$ olan kompakt bir yüzey üzerinde $\dim \mathcal{H}(X) = 2g$ ve $\dim \Omega(X) = g$'dir. $(0, 1)$ tipinde bir $\eta$ formu ancak ve ancak bütün $\omega \in \Omega(X)$ için $\int_X \eta \wedge \omega = 0$ ise $\bar\partial f$'dir (@thm:hodg-dimension, @cor:hodg-dbar, @alg:hodg-discrete-hodge).
- Her $p$ noktası ve $n \ge 1$ için, $p$'deki esas kısmı $dz/z^{n+1}$ olan ve başka kutbu olmayan ikinci tür bir diferansiyel vardır. $p \ne q$ için, yalnızca $p$ ve $q$'da, rezidüleri $1$ ve $-1$ olan basit kutupları bulunan üçüncü tür bir diferansiyel vardır (@thm:hodg-singularities, @def:hodg-second-kind, @def:hodg-third-kind).
- Cinsi $g$ olan kompakt bir yüzey üzerinde $p_i$'deki kutuplarının mertebesi en çok $n_i$ olan fonksiyonların boyutu en az $\sum n_i + 1 - g$'dir. Demek ki biricik kutbu $p$ olan ve bu kutbun mertebesi en çok $g + 1$ olan bir fonksiyon vardır. Meromorf fonksiyonlar noktaları ayırır ve haritalar verir (@thm:hodg-functions-exist, @prop:hodg-separate).
- Dirichlet ilkesi: disk üzerinde, sınıra kadar pürüzsüz olan harmonik bir fonksiyonun enerjisi, sınır değerleri onunkiler olan pürüzsüz fonksiyonlar arasında en küçüktür (@prop:hodg-dirichlet-principle, @alg:hodg-relax).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H^1(X; \mathbb{C})$ | tam formlar modülünde kapalı karmaşık $1$-formlar | @sec:hodg-harmonic |
| $A^1_c(X)$ | kompakt destekli pürüzsüz karmaşık $1$-formlar | @sec:hodg-l2 |
| $L^2(X)$ | $A^1_c(X)$'in tamlaması, kare integrallenebilir $1$-formlar | @sec:hodg-l2 |
| $C^\infty_c(X)$ | kompakt destekli pürüzsüz karmaşık fonksiyonlar | @sec:hodg-l2 |
| $E$ | $f \in C^\infty_c(X)$ olmak üzere $df$ formlarının kapanışı | @sec:hodg-l2 |
| $E^\star$ | $f \in C^\infty_c(X)$ olmak üzere $\star df$ formlarının kapanışı | @sec:hodg-l2 |
| $\mathcal{H}(X)$ | normu sonlu olan harmonik diferansiyellerin uzayı | @sec:hodg-l2 |
| $\rho_\varepsilon$ | yarıçapı $\varepsilon$ olan disk üzerinde integrali $1$ olan radyal bir ağırlık | @sec:hodg-weyl |
| $E(u)$ | $u$'nun Dirichlet enerjisi | @sec:hodg-functions |
