---
title: "Kup çarpımları"
source: content/G5-algebraic-topology/10-cup-products/index.md
source_hash: "4280943f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kozincirler fonksiyonlardır ve bu bölüm onları çarpar. Bu çarpım bir uzayın kohomolojisini bir halka yapar ve bu halka, grupları aynı olan uzayları birbirinden ayırabilir. Simit üzerinde $1$ dereceli iki sınıfın çarpımı iki eğrinin kesiştiği noktaları sayar, $S^1 \vee S^1 \vee S^2$ kama toplamı üzerinde ise böyle çarpımların hepsi $0$'dır (@fig:cup-opening).

::: figure fig:cup-opening {fig=g5-cup-opening width=0.9}
(a) Tek bir noktada kesişen $a$ ve $b$ eğrileriyle $T^2$ simidi. (b) İki çember ile bir kürenin $W = S^1 \vee S^1 \vee S^2$ kama toplamı, $a$ ve $b$ çemberleriyle. İki uzayın da bir $0$-hücresi, iki $1$-hücresi ve bir $2$-hücresi vardır ve homoloji ve kohomoloji grupları aynıdır.
:::

Kısım 10.1 soruyu ortaya koyar. Kısım 10.2 kup çarpımını bir simpleksin ön yüzü ve arka yüzüyle tanımlar ve kurallarını ispatlar. Kısım 10.3 yüzeylerin, $\mathbb{R}P^2$'nin ve kama toplamlarının halkalarını hesaplar. Kısım 10.4 çarpımlar için Künneth formülünü ispatlar. Kısım 10.5 projektif uzayların halkalarını bulur. Kısım 10.6, $\mathbb{R}P^n$'nin halkasını kullanarak Borsuk-Ulam teoremini ispatlar ve Kısım 10.7 Hopf değişmezini tanımlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Delta kompleksi üzerindeki kozincirlerin kup çarpımlarını elle ve Go paketi `cup` ile hesaplamak;
- simidin, $M_g$ yüzeylerinin, $\mathbb{R}P^2$'nin, Klein şişesinin ve kama toplamlarının halkalarını bulmak;
- grupları aynı olan iki uzayın homotopi denk olmadığını göstermek için dereceli değişmeliliği ve doğallığı kullanmak;
- uzayların bir çarpımının halkasını, örneğin $T^n$'nin halkasını, Künneth formülüyle hesaplamak;
- $\mathbb{R}P^n$ ve $\mathbb{C}P^n$'nin halkalarının kesilmiş polinom halkaları olduğunu ispatlamak;
- Borsuk-Ulam teoremini ve jambonlu sandviç teoremini ispatlamak;
- Hopf'un $S^3 \to S^2$ dönüşümünün Hopf değişmezini hesaplamak.

## Ön koşullar

Bölüm 9'dan kozincirlere ve kohomolojiye (@def:coh-cohomology, @thm:coh-cohomology-axioms) ve serbest duruma (@prop:coh-free-case, @cor:coh-quasi-iso) ihtiyacınız var. Delta komplekslerinin ve CW komplekslerinin kohomolojisine (@prop:coh-cellular) ve $\mathbb{R}P^n$'nin gruplarına (@prop:coh-rpn) da ihtiyacınız var. Bölüm 8'den yüzeylerin ve $\mathbb{C}P^n$'nin hücresel homolojisine (@prop:cell-surfaces, @prop:cell-cpn) ihtiyacınız var. Bölüm 7'den küçük zincirlere (@prop:exc-small-chains), iyi çiftlere (@prop:exc-good-pair-quotient) ve bir kama toplamının homolojisine (@eq:exc-wedge) ihtiyacınız var. Bölüm 6'dan Delta komplekslerine (@def:shom-delta-complex) ve simidin Delta kompleksine (@prop:shom-torus) ihtiyacınız var. Bölüm 5'ten projektif uzayların hücrelerine (@prop:cw-projective), Bölüm 4'ten bir örtünün yapraklarına (@prop:covr-sheets) ihtiyacınız var. A2'den dış cebire (@def:wedge-exterior-algebra) ihtiyacınız var.
