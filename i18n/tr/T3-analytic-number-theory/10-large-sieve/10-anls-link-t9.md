---
title: "Başka elekler"
source: content/T3-analytic-number-theory/10-large-sieve/10-anls-link-t9.md
source_hash: "7fcdb719"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, planlanan T9 cildine (Elek Yöntemleri) ileriye dönük bir bakıştır. Sonraki hiçbir bölüm buna gerek duymaz.

## Brun ve Selberg elekleri {#sec:anls-t9-link}

@thm:anls-sieve teoreminin eleği bir aralığa gerek duyar, çünkü $S(\alpha)$ bir tam sayı aralığı üzerinden bir toplamdır. T9'un elekleri bölenlerin içerilmesi ve dışlanmasından yola çıkar ve $d$ modülünde 0 sınıflarındaki terimlerinin sayısı bilinen her dizi için işler: örneğin $n^2 + 1$ ya da $p$ asalları için $p + 2$.

Brun eleği içerme ve dışlamayı sabit sayıda asal çarpandan sonra keser. Selberg eleği $\sum_{d \mid n} \mu(d)$'nin yerine, $\lambda_1 = 1$ ve $d > Q$ için $\lambda_d = 0$ olmak üzere, bir $\big(\sum_{d \mid n} \lambda_d\big)^2$ karesi koyar ve $\lambda_d$ gerçek sayılarını, $n$ üzerinden toplam en küçük olacak biçimde seçer. Minimumun ana terimi, @eq:anls-sieve içindekiyle aynı $L$ ile $\frac NL$'dir. İki yöntem, @lem:anls-duality lemmasındaki anlamda birbirinin dualidir.

Her iki elek de asallar için bir 2 çarpanı kaybeder. T9, parite problemi denen bu sınırlamayı açıklar.
