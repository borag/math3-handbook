---
title: "Bağlantı: Sobolev uzayları"
source: content/N9-partial-differential-equations/08-energy-methods/10-pne-link-n11.md
source_hash: "2f4d223c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım enerji uzayının nereye götürdüğünü gösterir.

## Enerjinin arkasındaki uzay {#sec:pne-n11-link}

N11, $L^2(U)$'da zayıf türevleri olan fonksiyonların uzaylarından oluşan bütün bir aileyi, Sobolev uzaylarını kurar. $V(U)$ enerji uzayı bunlardan biridir ve orada adı $H_0^1(U)$'dur. @thm:pne-weak o zaman üç yönde ilerler.

*Başka denklemler.* Isı iletkenliği yere ve yöne bağlı olsun; elemanları sınırlı ve ölçülebilir olan ve bir $a_0 > 0$ için $\xi \cdot A(x) \xi \ge a_0 |\xi|^2$ olan bir $A(x)$ matrisiyle verilsin. Denklem $-\operatorname{div}(A \nabla u) = f$'dir. Zayıf biçimi, $B(u, v) = \int_U A \nabla u \cdot \nabla v \, dx$ ile $B(u, v) = \int_U f v \, dx$'tir. $A$ simetrik değilse $B$ bir iç çarpım değildir. Ama Lax-Milgram teoremi (@thm:hilb-lax-milgram) tek bir $u \in V(U)$ çözümü verir.

*Sınır değerleri.* $H^1(U)$'daki bir fonksiyonun, pürüzsüz bir sınır üzerinde, kesin bir anlamda değerleri vardır. Hadamard'ın $g$ fonksiyonu bunların arasında değildir.

*Pürüzsüzlük.* $f$ ve $\partial U$ pürüzsüzse zayıf çözüm sınıra kadar pürüzsüzdür. Demek ki enerji uzayındaki varlık, bu teoremle birlikte, klasik çözümler verir.

::: check chk:pne-n11-link
1. $U = (0, 1)$ olsun ve $u \in C^1[0, 1]$, $u(0) = u(1) = 0$'ı sağlasın. $\max |u| \le D(u)^{1/2}$ midir?
2. $a_0 > 0$ koşulu ne verir ve $a_0 = 0$ için ne olabilir?
:::
