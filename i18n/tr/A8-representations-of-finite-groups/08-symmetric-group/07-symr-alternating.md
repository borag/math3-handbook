---
title: "Alterne gruplar"
source: content/A8-representations-of-finite-groups/08-symmetric-group/07-symr-alternating.md
source_hash: "ba308faa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A_n$ grubunun $S_n$'deki indeksi $2$'dir ve $\varepsilon$ işareti, çekirdeği $A_n$ olan doğrusal karakterdir. Demek ki @cor:mck-index-two her $\chi^\lambda$'nın $A_n$'ye kısıtlamasını betimler. @prop:symr-conjugate gereğince oradaki $\chi^\lambda\varepsilon = \chi^\lambda$ koşulu $\chi^{\lambda'} = \chi^\lambda$, yani $\lambda' = \lambda$ demektir. $\lambda' = \lambda$ olan bir bölüntüye kendine eşlenik denir.

::: proposition prop:symr-alternating-split ($A_n$'nin karakterleri) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
$n \ge 2$ olsun ve $\lambda$, $n$'nin bir bölüntüsü olsun.

1. $\lambda' \ne \lambda$ ise $\operatorname{Res}_{A_n}\chi^\lambda = \operatorname{Res}_{A_n}\chi^{\lambda'}$ indirgenemezdir.
2. $\lambda' = \lambda$ ise $\operatorname{Res}_{A_n}\chi^\lambda$, derecesi $\chi^\lambda(1)/2$ olan ve $S_n$ altında eşlenik olan iki farklı indirgenemez karakterin toplamıdır.
3. 1\. ve 2. maddelerdeki karakterler $A_n$'nin bütün indirgenemez karakterleridir ve birbirinden farklıdır: $\lambda \ne \lambda'$ olan her $\{\lambda, \lambda'\}$ çifti için bir, $\lambda = \lambda'$ olan her $\lambda$ için iki tane.
:::

::: proof
1\. ve 2. maddeler, yukarıdaki koşulla @cor:mck-index-two sonucudur. 1\. maddede, $A_n$ üzerinde $\varepsilon = 1$ olduğundan $\operatorname{Res}\chi^{\lambda'} = \operatorname{Res}(\varepsilon\chi^\lambda) = \operatorname{Res}\chi^\lambda$ olur. 3\. madde için $\chi$ ve $\psi$, $S_n$'nin indirgenemez karakterleri olsun. @thm:indr-frobenius-reciprocity ve @prop:indr-push-pull gereğince
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\psi \rangle_{A_n} = \langle \chi, \psi \cdot \operatorname{Ind}_{A_n}^{S_n} 1 \rangle = \langle \chi, \psi + \varepsilon\psi \rangle . $$
Bu, $\chi = \psi$ ya da $\chi = \varepsilon\psi$ olmadıkça $0$'dır. Demek ki farklı $\{\lambda, \lambda'\}$ çiftlerinden gelen kısıtlamaların ortak bir bileşeni yoktur. $A_n$'nin her $\theta$ indirgenemez karakteri bir kısıtlamanın bileşenidir: $\operatorname{Ind}\theta$'nın bir $\chi$ bileşenini alın. O zaman $\langle \operatorname{Res}\chi, \theta \rangle = \langle \chi, \operatorname{Ind}\theta \rangle \ne 0$ olur.
:::

$A_n$'nin indirgenemez karakterlerinin sayısı $A_n$'nin sınıflarının sayısıdır. $S_n$'nin $A_n$'de bulunan bir sınıfı, ancak ve ancak devir uzunlukları birbirinden farklı tek sayılar ise $A_n$'nin iki sınıfına ayrılır (A3, @prop:alt-class-split). Ayrılan karakterler kendine eşlenik bölüntülerle, ayrılan sınıflar ise $n$'nin, parçaları birbirinden farklı tek sayılar olan bölüntüleriyle eşleşir; dolayısıyla iki sayı eşit olmalıdır. Birebir örten bir eşleme şöyledir. $\lambda = \lambda'$ olsun ve $d$, köşegen üzerindeki $(i, i)$ kutularının sayısı olsun. $(i, i)$'deki kanca, $(i, i)$ kutusu ile $i$ satırında onun sağındaki ve $i$ sütununda onun altındaki kutulardır. $i \le d$ için, $\lambda'_i = \lambda_i$ olduğundan, kancada $2(\lambda_i - i) + 1$ kutu vardır. Bu $d$ kanca diyagramı parçalara ayırır; uzunlukları tek sayılardır ve kesin olarak azalır. Tersine, $h_1 > \dots > h_d$ tek sayı uzunlukları, kendine eşlenik bir diyagramın iç içe kancalarını geri verir. @fig:symr-alternating $2 \le n \le 6$ için kendine eşlenik bölüntüleri gösterir.

::: figure fig:symr-alternating {fig=a8-symr-alternating width=0.95}
$2 \le n \le 6$ için kendine eşlenik bölüntüler: $(2, 1)$, $(2, 2)$, $(3, 1, 1)$ ve $(3, 2, 1)$; köşegen kancaları farklı tonlardadır. Her birinin altında, $A_n$'nin ayrılan, devir uzunlukları kanca uzunluklarına eşit olan sınıfı ve $A_n$'nin $\chi^\lambda$'dan gelen iki karakterinin dereceleri vardır.
:::

$A_4$ için $\{(4), (1^4)\}$ ve $\{(3, 1), (2, 1, 1)\}$ çiftleri, dereceleri $1$ ve $3$ olan karakterleri verir. Kendine eşlenik $(2, 2)$, derecesi $1$ olan iki karakter, yani $A_4$'ün @sec:mck-clifford kısmındaki mertebesi $3$ olan iki doğrusal karakterini verir ve $(1\ 2\ 3)$'ün sınıfı ayrılır. $A_5$ için üç çift $1, 4, 5$ derecelerini, $(3, 1, 1)$ ise @thm:ctab-a5 teoremindeki gibi derecesi $3$ olan iki karakteri verir. $5$-devirlerin sınıfı ayrılır; kanca uzunluğu $5$'tir. $A_6$ için çiftler $1, 5, 9, 10, 5$ derecelerini verir ve kendine eşlenik tek bölüntü olan $(3, 2, 1)$, derecesi $8$ olan iki karakter verir. Devir uzunlukları $5, 1$ olan sınıf ayrılır. Karelerin toplamı $1 + 25 + 81 + 100 + 25 + 64 + 64 = 360$'tır.

::: check chk:symr-alternating
1. $8$'in kendine eşlenik bölüntülerini ve onlarla eşleşen, parçaları birbirinden farklı tek sayılar olan bölüntüleri bulun.
2. $A_7$'nin kaç indirgenemez karakteri vardır?
3. $\chi^{(3, 2, 1)}$ neden $(1\ 2)$'de sıfırdır?
:::
