---
title: "Tek bir cevaba iki adım"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/01-grss-opening.md
source_hash: "3ff974c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N$, $G$'nin bir normal alt grubu ve $Q = G/N$ olsun. $n \in N$, $a$'yı sabit bırakıyorsa $n(ga) = g(g^{-1}ng)a = ga$'dır. Demek ki $G$, $A^N$ üzerinde etki eder ve $N$ orada birim dönüşüm olarak etki eder. Demek ki $A^N$ bir $Q$-modülüdür ve
$$ A^G = (A^N)^Q . $$ {#eq:grss-opening}
Bu, bir sorunun $n = 0$ durumudur. $H^n(G, A)$'yı daha küçük $N$ ve $Q$ gruplarının kohomolojisinden bulabilir miyiz?

İlk tahmin $H^n(G, A) \cong H^n(Q, A^N)$'dir. Bu, $N = G$ için yanlıştır. Daha iyi bir tahmin bütün $H^q(N, A)$ gruplarının işe katılmasına izin verir. Göreceğimiz gibi $Q$ grubu bunların her biri üzerinde etki eder, dolayısıyla $H^p(Q, H^q(N, A))$ grupları anlamlıdır. $p = q = 0$ için bu, @eq:grss-opening eşitliğinin sağ tarafıdır.

::: example ex:grss-opening (Mertebesi altı olan simetrik grup)
$A = \mathbb{Z}$ ile $G = S_3$, $N = C_3$ ve $Q = C_2$ olsun. @thm:grco-cyclic gereğince $H^q(N, \mathbb{Z})$ grupları $q = 0, 1, 2, \dots$ için $\mathbb{Z}, 0, \mathbb{Z}/3, 0, \mathbb{Z}/3, \dots$'tür. Bir transpozisyon $C_3$ üzerinde $s \mapsto s^{-1}$ ile etki eder. $H^2(C_3, \mathbb{Z}) \cong \operatorname{Hom}(C_3, \mathbb{Q}/\mathbb{Z})$ üzerinde $-1$ olarak etki eder. @prop:grco-cyclic-ring gereğince $H^{2k}(C_3, \mathbb{Z})$ grubunu, $H^2$'nin bir üretecinin $k$. kuvveti üretir. Etki çarpımları korur, dolayısıyla orada $(-1)^k$'dir.

$q > 0$ için $H^q(N, \mathbb{Z})$'nin mertebesi tek sayıdır. Demek ki $p > 0$ için $H^p(C_2, H^q(N, \mathbb{Z})) = 0$'dır (@cor:grco-annihilate). $p = 0$ için değişmezleri elde ederiz; bunlar $4$, $q$'yu bölüyorsa $\mathbb{Z}/3$, aksi hâlde $0$'dır. $q = 0$ için $H^p(C_2, \mathbb{Z}) = \mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, \dots$ elde ederiz. Şimdi $p + q = n$ olan bütün grupları bir araya koyuyoruz:

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $p = n$, $q = 0$ | $\mathbb{Z}$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/2$ |
| $p = 0$, $q = n$ | | $0$ | $0$ | $0$ | $\mathbb{Z}/3$ | $0$ | $0$ | $0$ | $\mathbb{Z}/3$ |
| Birlikte | $\mathbb{Z}$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/6$ | $0$ | $\mathbb{Z}/2$ | $0$ | $\mathbb{Z}/6$ |
:::

Son satır $n = 1$'den itibaren $4$ periyotludur. Bu, $H^n(S_3, \mathbb{Z})$ midir? $n = 1$ ve $n = 2$ için bunu kontrol edebiliriz: $S_3$'ün komütatör alt grubu $C_3$ olduğundan $\operatorname{Hom}(S_3, \mathbb{Z}) = 0$ ve $H^2(S_3, \mathbb{Z}) \cong \operatorname{Hom}(S_3, \mathbb{Q}/\mathbb{Z}) = \mathbb{Z}/2$'dir. Bütün satırın doğru olduğunu göreceğiz (@sec:grss-tables).

Ama her zaman bu kadar kolay değildir. $C_2 \subseteq C_4$ ve $A = \mathbb{F}_2$ için bütün $H^q(N, A)$ ve $H^p(Q, H^q(N, A))$ grupları $\mathbb{F}_2$'dir. Demek ki $p + q = n$ olan $n + 1$ tane $\mathbb{F}_2$ grubu vardır. Ama $H^n(C_4, \mathbb{F}_2)$'nin mertebesi $2$'dir. Küçük gruplar bir üst sınır verir ve diferansiyeller onların bir parçasını kaldırır. $H^p(Q, H^q(N, A))$ grupları bir spektral dizinin ikinci sayfasıdır.

::: check chk:grss-opening
1. $G = C_2 \times C_2$, $N = C_2 \times 1$ ve $A = \mathbb{Q}$ alın. $H^p(Q, H^q(N, A))$ gruplarından hangileri sıfırdan farklıdır? $H^n(G, \mathbb{Q})$ için ne beklersiniz?
2. $N = G$ alın. Hangi $H^p(Q, H^q(N, A))$ grupları sıfırdan farklıdır ve $p + q = n$ üzerinden toplam nedir?
3. $N$, $a \in A$'yı sabit bıraksın ve $x \in Q$ olsun. $ga$ elemanının $x$ yan kümesindeki her $g$ için aynı olduğunu gösterin.
:::
