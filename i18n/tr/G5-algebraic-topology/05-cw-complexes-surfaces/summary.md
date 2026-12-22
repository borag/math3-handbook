---
title: "Özet"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/summary.md
source_hash: "708ffb34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $n$-hücre yapıştırmak, bir $D^n$ diskini bir uzaya, sınır küresinin bir dönüşümü boyunca yapıştırmaktır. Bir küre, bir noktayla birlikte bir hücredir ya da her boyutta iki hücredir (@lem:cw-attach, @lem:cw-recognize, @ex:cw-sphere-one-cell).
- Bir CW kompleksi, zayıf topolojiyle, iskelet iskelet kurulur. Her hücrenin bir karakteristik dönüşümü ve bir yapıştırma dönüşümü vardır ve bir alt kompleks, hücrelerin kapalı bir birleşimidir (@def:cw-complex, @def:cw-characteristic-map, @def:cw-subcomplex, @lem:cw-topology).
- $\mathbb{R}P^n$'nin $n$'ye kadar her boyutta bir hücresi, $\mathbb{C}P^n$'nin $2n$'ye kadar her çift boyutta bir hücresi vardır. $2n - 1$ boyutlu bir mercek uzayının $2n - 1$'e kadar her boyutta bir hücresi vardır. Birleşimler $S^\infty$'u, $\mathbb{R}P^\infty$'u ve $\mathbb{C}P^\infty$'u verir (@prop:cw-projective, @prop:cw-lens).
- Bir CW kompleksinin kompakt bir alt kümesi sonlu sayıda hücreyle kesişir ve sonlu bir CW kompleksi kompakt ve Hausdorff'tur (@thm:cw-compact-finite, @prop:cw-finite-hausdorff).
- Bir CW çiftinin homotopi genişleme özelliği vardır. Demek ki büzülebilir bir alt kompleksi çökertmek bir homotopi denkliğidir ve $S^\infty$ büzülebilirdir (@thm:cw-hep, @prop:cw-quotient-contractible, @prop:cw-s-infinity).
- Bağlantılı bir CW kompleksinin temel grubu yalnızca $2$-iskeletine bağlıdır. Bir maksimal ağacın dışındaki her ayrıt için bir üreteci ve her $2$-hücre için bir bağıntısı vardır. Bağlantılı bir çizge, bir çember buketinin homotopi tipine sahiptir (@thm:cw-two-skeleton, @prop:cw-presentation, @prop:cw-graph-bouquet).
- Kapalı bir yüzey, kompakt ve bağlantılı bir $2$-manifolddur. Bir çokgen kelimesi, Euler karakteristiği $\chi(w) = V - E + 1$ olan kapalı bir $X_w$ yüzeyi verir (@def:cw-polygon-word, @prop:cw-word-surface).
- Kesme ve yapıştırma yüzeyi korur. Bükülmüş çift hamlesi $x A x B$'yi $y y A B^{-1}$'e dönüştürür ve bağlantılı bir toplamın kelimesi iki kelimeyi birleştirir (@lem:cw-cut-paste, @lem:cw-twisted, @prop:cw-sum-words).
- Klein şişesi $\mathbb{R}P^2 \# \mathbb{R}P^2$'dir ve $T^2 \# \mathbb{R}P^2$, $\mathbb{R}P^2 \# \mathbb{R}P^2 \# \mathbb{R}P^2$'dir (@prop:cw-klein-rp2, @prop:cw-three-crosscaps).
- Radó teoremi gereğince her kapalı yüzeyin bir üçgenlemesi vardır ve yapıştırma tek bir çokgen verir (@thm:cw-rado, @lem:cw-one-polygon).
- Sadeleştirme, kulp hamlesi, köşe hamlesi ve bükülmüş çift hamlesi her kelimeyi $S^2$, $M_g$ ya da $N_h$'ye indirger (@lem:cw-moves, @thm:cw-classification, @alg:cw-word, @alg:cw-normal-form).
- $\pi_1$'in değişmelileştirmesi türü ve $\chi$'yi gösterir. Demek ki iki kapalı yüzey, ancak ve ancak türleri ve Euler karakteristikleri aynı ise homeomorftur (@prop:cw-surface-groups, @cor:cw-distinct-surfaces).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X^n$ | bir $X$ CW kompleksinin $n$-iskeleti | @sec:cw-complexes |
| $e_\alpha$ | indisi $\alpha$ olan açık hücre | @sec:cw-complexes |
| $\Phi_\alpha$ | $e_\alpha$ hücresinin karakteristik dönüşümü | @sec:cw-complexes |
| $\varphi_\alpha$ | $e_\alpha$ hücresinin yapıştırma dönüşümü | @sec:cw-complexes |
| $\mathbb{C}P^n$ | $\mathbb{C}^{n+1}$'deki karmaşık doğruların karmaşık projektif uzayı | @sec:cw-complexes |
| $S^\infty$ | zayıf topolojiyle $S^n$ kürelerinin birleşimi | @sec:cw-complexes |
| $\mathbb{R}P^\infty$ | zayıf topolojiyle $\mathbb{R}P^n$ gerçek projektif uzaylarının birleşimi | @sec:cw-complexes |
| $\mathbb{C}P^\infty$ | zayıf topolojiyle $\mathbb{C}P^n$ karmaşık projektif uzaylarının birleşimi | @sec:cw-complexes |
| $X_w$ | bir $w$ çokgen kelimesinin yüzeyi | @sec:cw-surfaces |
| $X_W$ | bir $W$ kelime ailesinin yüzeyi | @sec:cw-surfaces |
| $\chi(w)$, $\chi(S)$ | bir kelimenin ve kapalı bir yüzeyin Euler karakteristiği | @sec:cw-surfaces |
| $S \# S'$ | iki kapalı yüzeyin bağlantılı toplamı | @sec:cw-surfaces |
