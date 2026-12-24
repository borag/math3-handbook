---
title: "Eliptik operatörlerin özdeğerleri"
source: content/N12-spectral-theory/09-min-max/08-mmax-n11-link.md
source_hash: "5d854ca0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## N11'de min-maks ilkesi {#sec:mmax-link-n11 link=N11}

N11, Bölüm 8, sınırlı bir $U$ için $H_0^1(U)$ üzerinde @eq:eei-forms içindeki $a$ ve $\langle \cdot, \cdot \rangle_\rho$ formlarıyla çalışır. $L^2(U, \rho \, dx)$'te $a$ formu kapalı ve alttan sınırlıdır ve onun $\rho^{-1}(-\operatorname{div}(A \nabla \cdot) + c)$ operatörünün rezolventi kompakttır. Demek ki @eq:eei-minmax, $\Sigma = \infty$ ile @thm:mmax-min-max teoremidir ve minimuma ulaşılır. @cor:eei-monotone, @cor:mmax-monotone sonucudur: 1. maddede formlar aynı uzay üzerinde büyür, 2. maddede ise, $c \ge 0$ için, $\rho$ büyüdükçe her Rayleigh bölümü azalır. @prop:eei-neumann önermesinin Neumann özdeğerleri, $H^1(U)$ üzerinde aynı ilkeden gelir. Bunlar $U$'ya göre monoton değildir (@pit:eei-neumann-monotone), dolayısıyla @thm:mmax-bracketing Neumann koşulunu yalnızca $U$'yu örten parçalar üzerinde kullanır.

Courant'ın düğüm bölgesi sınırı @thm:eei-courant da bir min-maks akıl yürütmesidir. @lem:eei-piece gereğince, $\lambda_k$ için bir özfonksiyonun $m$ düğüm bölgesine kısıtlamaları $H_0^1(U)$'nun $m$ boyutlu bir alt uzayını gerer ve orada Rayleigh bölümü en çok $\lambda_k$'dir. Hadamard'ın @prop:eei-hadamard formülü basit bir özdeğeri bölgeyle birlikte hareket ettirir ve @eq:eei-faber-krahn, $\lambda_1$'i alanla alttan sınırlar. Hesaplama tarafında, @cor:eei-min-max, @thm:mmax-temple içindeki gibi bir $\nu$ aralığı olmadan, pozitif fonksiyonlardan $\lambda_1$ için alt sınırlar verir ve @eq:eei-weyl-two, @exr:mmax-weyl-box alıştırmasına sınır terimini ekler.

::: check chk:mmax-link-n11
1. $c \ge 0$ ve $\rho \le \tilde \rho$ olsun. @eq:eei-minmax eşitliğinden $\lambda_k \ge \tilde \lambda_k$ olduğunu gösterin.
2. @eq:mmax-mu bir infimum iken @eq:eei-minmax içindeki minimum neden vardır?
:::
