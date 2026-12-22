---
title: "Siklotomik cisimler"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/08-bpq-link-a5.md
source_hash: "e0522586"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Siklotomik cisimler {#sec:bpq-a5-link link=A5}

Bu kısım bölümü A5'e bağlar; kitabın geri kalanı buna dayanmaz.

Kısım 7.4 Galois teorisinden bilerek kaçındı. Onunla birlikte yoldaşlar daha açık hâle gelir. $\zeta = e^{2\pi i/n}$ olsun. A5, @thm:cycl-galois-group gereğince $\mathbb{Q}(\zeta)$'nın $\mathbb{Q}$ üzerindeki Galois grubu, $n$ ile aralarında asal olan $j$'ler için, $\sigma_j(\zeta) = \zeta^j$ olan $\sigma_j$ otomorfizmalarından oluşur. İspat A5, @thm:cycl-irreducible teoremine dayanır: $\Phi_n$ siklotomik polinomu $\mathbb{Q}$ üzerinde indirgenemezdir.

$c \in \mathbb{Q}[x]$ olmak üzere $\alpha = c(\zeta)$ için $c(\zeta^j)$ yoldaşı $\sigma_j(\alpha)$'dır. Demek ki yalnızca $\alpha$'ya bağlıdır, $c$'nin seçimine bağlı değildir. O zaman @lem:bpq-galois-average, her $\sigma_j$'nin sabit bıraktığı bir sayının $\mathbb{Q}$'da olduğunu söyler. Bu, Galois teorisinin temel teoreminin bütün grup için söylediğidir. @prop:bpq-primitive-sums önermesinin toplamları, $\Phi_n$'nin köklerinin kuvvet toplamlarıdır. Bunlar tam sayıdır, çünkü A5, @thm:cycl-integer-coeffs gereğince $\Phi_n$'nin katsayıları tam sayıdır.

Galois teorisi @lem:bpq-average lemmasını da kısaltır. $\alpha$, monik bir $f \in \mathbb{Z}[x]$'in kökü ise her $\sigma_j(\alpha)$ da öyledir, çünkü $\sigma_j$, $f$'nin katsayılarını sabit bırakır. Demek ki cebirsel tam sayı olan bir yoldaş, hepsini cebirsel tam sayı yapar. O zaman @thm:bpq-class-lemma teoreminin ispatı yalnızca $\alpha = \chi(g)/\chi(1)$'i gerektirir, $g^j$'nin sınıfını gerektirmez. $P(x) = \prod_j(x - \sigma_j(\alpha))$ polinomu, $\mathbb{Q}(\zeta)$ üzerinde $\alpha$ ile çarpmanın karakteristik polinomudur. Sabit terimi $\pm N(\alpha)$'dır; $N(\alpha)$, $\alpha$'nın normudur. İspat, normunun mutlak değeri en çok $1$ olan, sıfırdan farklı bir cebirsel tam sayının normunun $\pm 1$ olduğunu söyler.

$P(x)$ polinomu, $\alpha$'nın minimal polinomunun bir kuvvetidir de. $\alpha$ bir cebirsel tam sayı ise @prop:bpq-rational gereğince minimal polinomunun katsayıları tam sayıdır, dolayısıyla $P(x)$'inkiler de öyledir. Demek ki @alg:bpq-central-character testi ancak ve ancak değer bir cebirsel tam sayı değilse başarısız olur. Galois teorisi olmadan yalnızca, geçilen bir testin değerin cebirsel tam sayı olduğunu ispatladığını biliriz.

$A_5$'in tablosu bu olguları iş başında gösterir. Burada $n = 5$'tir ve $\sigma_2$, $\sqrt{5} = 2\zeta + 2\zeta^4 + 1$'i $2\zeta^2 + 2\zeta^3 + 1 = -\sqrt{5}$'e gönderir. Demek ki $\sigma_2$, $\varphi$ ile $1 - \varphi$'nin yerlerini değiştirir, $\chi_3$ ile $\chi_3'$ satırlarının da yerlerini değiştirir. $\omega_{\chi_3}$ merkezî karakteri, $5$-devirlerin iki sınıfında $4\varphi = 2 + 2\sqrt{5}$ ve $4(1 - \varphi) = 2 - 2\sqrt{5}$ değerlerini alır. Bunlar $x^2 - 4x - 16$'nın iki köküdür ve $P(x) = (x^2 - 4x - 16)^2$'nin derecesi $4 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$'dur. $\varphi(1 - \varphi) = -1$ olduğundan $\chi_3(g)/3 = \varphi/3$ ortalamasının minimal polinomu $x^2 - \frac{1}{3}x - \frac{1}{9}$'dur. Demek ki $\varphi/3$ bir cebirsel tam sayı değildir. Bu, @thm:bpq-class-lemma ile çelişmez: sınıfta $12$ eleman vardır ve $\gcd(12, 3) = 3$'tür.
