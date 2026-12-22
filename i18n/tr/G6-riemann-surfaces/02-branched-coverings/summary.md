---
title: "Özet"
source: content/G6-riemann-surfaces/02-branched-coverings/summary.md
source_hash: "1ca2673b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sabit olmayan bir holomorf dönüşüm her noktanın yakınında $z \mapsto z^{e_p}$'dir. Kompakt bir hedefin her noktasının üzerindeki katlılıkların toplamı derecedir ve derece bileşkede çarpılır. Sadeleştirilmiş biçimdeki rasyonel bir fonksiyonun derecesi $\max(\deg p, \deg q)$'dur ve yalnız bir basit kutbu olan bir fonksiyon, yüzeyi $\mathbb{P}^1$ yapar (@def:brc-multiplicity, @thm:brc-degree, @prop:brc-rational-degree, @cor:brc-simple-pole).
- Dallanmış bir örtü, sonlu dal noktaları kümesinin dışında bir örtü dönüşümüdür. Monodromisi bir lifi permüte eder ve bir dal noktasının çevresindeki devir tipi, onun üzerindeki katlılıkları listeler. $\mathbb{P}^1$'in bütün dal noktalarının çevresindeki yerel monodromilerin çarpımı $1$'dir ve geçişli bir grup üretirler (@prop:brc-covering-off-branch, @def:brc-monodromy, @prop:brc-monodromy-product, @alg:brc-monodromy).
- $2g - 2 = n (2h - 2) + \sum_p (e_p - 1)$ Riemann-Hurwitz formülü yükseltilmiş bir üçgenlemeden çıkar. $\deg h = N$ olan $y^2 = h(x)$'e $\lceil N/2 \rceil - 1$ cinsini verir (@thm:brc-riemann-hurwitz, @prop:brc-hyperelliptic-genus, @alg:brc-genus).
- İndirgenemez bir $F(x, y) = 0$, iyi noktaların üzerinde devamla ve deliklerde $t^k = x - s$ olan $t$ haritalarıyla, üzerinde $x$ ve $y$'nin meromorf olduğu kompakt bir Riemann yüzeyi tanımlar. Derecesi $d$ olan pürüzsüz bir düzlem eğrisi bağlantılıdır ve cinsi $(d - 1)(d - 2)/2$'dir (@thm:brc-algebraic-function, @eq:brc-puiseux, @prop:brc-plane-curve-genus).
- $\pi_1(\mathbb{P}^1 \setminus B)$'nin $n$ nokta üzerindeki her geçişli etkisi, derecesi $n$ olan biricik bir dallanmış örtünün monodromisidir (@thm:brc-existence).
- Otomorfizmaların sonlu bir $G$ grubunun sabitleyenleri devirlidir, $X / G$ bir Riemann yüzeyidir ve $2g - 2 = |G| (2h - 2 + \sum_i (1 - 1/m_i))$ olur. $g \ge 2$ için bu, $|G| \le 84 (g - 1)$ verir; $168$ otomorfizmasıyla Klein kuartiği bu sınıra ulaşır (@lem:brc-stabilizer-cyclic, @thm:brc-quotient, @thm:brc-hurwitz-bound, @prop:brc-klein-automorphisms).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e_p$ | holomorf bir dönüşümün $p$'deki katlılığı | @sec:brc-degree |
| $\deg(f)$ | kompakt yüzeylerin sabit olmayan bir holomorf dönüşümünün derecesi | @sec:brc-degree |
| $\rho$ | dallanmış bir örtünün monodromi temsili | @sec:brc-coverings |
| $\sigma_i$ | $b_i$ dal noktasının çevresindeki yerel monodromi | @sec:brc-coverings |
| $X/G$ | $X$ üzerinde etki eden bir $G$ grubunun yörünge uzayı | @sec:brc-quotients |
| $G_x$ | bir $x$ noktasının sabitleyeni, yani $g \cdot x = x$ olan $g$ elemanları | @sec:brc-quotients |
| $m_i$ | $X \to X / G$'nin $y_i$ dal noktasının üzerindeki sabitleyenlerin mertebesi | @sec:brc-quotients |
