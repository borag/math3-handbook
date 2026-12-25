---
title: Bir listenin kuralını bulun
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/05-ltr-find-rule.md
source_hash: "2ba89ff6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen elinizde yalnızca bir örüntünün listesi vardır, resim yoktur. Genel kuralı bulabilir misiniz? 7, 10, 13, 16 listesine bakın. Liste üçer üçer artıyor, bu yüzden kuralın içinde $3n$ var: liste her adımda 3 artar, tıpkı 3'ün çarpım tablosu gibi.

Şimdi listeyi 3'ün çarpım tablosuyla karşılaştırın:

| adım $n$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $3n$ | 3 | 6 | 9 | 12 |
| liste | 7 | 10 | 13 | 16 |

Listedeki her sayı $3n$'den 4 fazladır. Demek ki genel kural $3n + 4$'tür.

@fig:ltr-back, 4'ü bulmanın başka bir yolunu gösteriyor. İlk sayıdan bir sıçrama geriye gidin: $7 - 3 = 4$. Bu, 0. adımdaki sayıdır, yani aynı kalan parçadır.

::: figure fig:ltr-back {fig=s8-ltr-back width=1}
Bir sayı doğrusu üzerinde 3'lük sıçramalarla 7, 10, 13, 16 listesi. 7'den bir sıçrama geriye gidince 4 bulunur: 0. adımdaki sayı.
:::

::: proposition prop:ltr-rule (Eşit sıçramalı bir listenin kuralı)
Bir liste $a$'dan başlıyor ve her adımda $d$ artıyor. O zaman $n$. adımdaki sayı $dn + (a - d)$'dir.
:::

::: proof (Neden işe yarar)
İlk sayıdan bir sıçrama geriye gidin: 0. adımda $a - d$ vardır. 0. adımdan $n$. adıma ulaşmak için $d$'lik $n$ sıçrama yaparsınız, bu da $dn$ eder. Demek ki $n$. adımda $dn + (a - d)$ vardır.
:::

::: example ex:ltr-crosses-list (Artıların listesinden)
Artılar 5, 9, 13, 17 listesini verir. Sıçrama 4'tür ve 5'ten bir sıçrama geriye gidince 1 bulunur. Kural $4n + 1$'dir. Bu, resmin @sec:ltr-words kısmında verdiği kuralın aynısıdır.
:::

::: example ex:ltr-jump-two (2'lik sıçrama)
11, 13, 15, 17 listesi ikişer ikişer artar. 11'den bir sıçrama geriye gidince 9 bulunur. Kural $2n + 9$'dur. $n = 3$ ile kontrol edin: $6 + 9 = 15$. Doğru.
:::

::: pitfall pit:ltr-start (İlk sayı aynı kalan parça değildir)
Eren, 5, 9, 13 listesi için $4n + 5$ yazıyor. $n = 1$ ile kontrol edin: $4 + 5 = 9$ ama 1. adım 5'tir. Aynı kalan parça, 0. adımdaki sayıdır, yani ilk sayıdan bir sıçrama gerideki sayı: $5 - 4 = 1$. Kural $4n + 1$'dir.
:::

Bir kuralı her zaman $n = 1$ ve $n = 2$ ile kontrol edin. Kural listenin ilk iki sayısını veriyorsa ve sıçramalar aynıysa bütün listeyi verir.

::: check chk:ltr-find-rule
1. 9, 14, 19, 24 listesinin genel kuralını bulun. Bu kuralla 100. adımı bulun.
2. 3, 5, 7, 9 listesinin genel kuralını bulun.
3. Bir listenin kuralı $6n + 2$. 50 listede var mı? 60 var mı?
:::
