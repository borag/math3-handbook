---
title: En sade ad
source: content/S5-fractions/03-equivalent/03-simplest-fraction.md
source_hash: "87812553"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her parçayı eşit küçük parçalara bölmek, daha büyük sayılı bir kesir verir. Ters yönde de gidebiliriz: küçük parçaları bir araya getirip daha büyük parçalar yapabiliriz. @fig:equiv-group-parts içindeki resme bakın. Üstteki şerit $\frac{6}{8}$ kesrini gösteriyor. Küme ayraçları sekizde birleri ikişerli gruplar hâlinde bir araya getiriyor. Her çift dörtte bir eder. Boyalı 6 tane sekizde bir 3 çift yapar, şeridin 8 tane sekizde biri de 4 çift yapar. Böylece alttaki şerit $\frac{3}{4}$ kesrini gösterir.

::: figure fig:equiv-group-parts {fig=s5-equiv-group-parts width=0.95}
Üstteki şerit $\frac{6}{8}$ kesrini gösteriyor. Küme ayraçları sekizde birleri ikişerli gruplar hâlinde bir araya getiriyor. Alttaki şeridin parçaları bu çiftlerdir: 4 parçanın 3'ü boyalıdır, $\frac{3}{4}$.
:::

Parçaları ikişerli bir araya getirmek, payı ve paydayı 2'ye bölmekle aynıdır:

$$\frac{6}{8} = \frac{6 \div 2}{8 \div 2} = \frac{3}{4}.$$

Bu, @prop:equiv-multiply kuralının tersten okunuşudur: $\frac{3}{4} = \frac{3 \times 2}{4 \times 2} = \frac{6}{8}$. Demek ki payı ve paydayı aynı sayıya bölmek de bir denk kesir verir. Buna kesri “sadeleştirmek” denir. Bu sayı ikisini de tam bölmelidir, çünkü parçaları yalnızca aynı büyüklükte gruplar hâlinde bir araya getirebiliriz. Hem payı hem paydayı bölen bir sayı, bu ikisinin ortak bölenidir.

## Ne zaman durmalı

$\frac{3}{4}$ kesrini daha sade yapabilir miyiz? 3 ve 4 sayılarının 1'den büyük bir ortak böleni yoktur. Dörtte birleri, hem boyalı 3 tane dörtte bire hem de 4 tane dörtte bire uyan eşit gruplar hâlinde bir araya getiremeyiz. Yani $\frac{3}{4}$ olabildiğince sadedir.

Payı ile paydasının 1'den büyük ortak böleni yoksa kesir **en sade biçim**dedir. Her kesrin en sade biçimde tek bir denk kesri vardır. Bu, en küçük sayılı addır.

::: example ex:equiv-twelve-eighteen (On sekizde on iki)
$\frac{12}{18}$ kesrini en sade biçimde yazın. 12 ve 18 çifttir, ikisini de 2'ye bölün: $\frac{12}{18} = \frac{6}{9}$. Şimdi 6 ve 9 ikisi de 3'ün çarpım tablosundadır, ikisini de 3'e bölün: $\frac{6}{9} = \frac{2}{3}$. 2 ve 3 sayılarının 1'den büyük ortak böleni yoktur. Demek ki en sade biçim $\frac{2}{3}$'dir.
:::

::: example ex:equiv-one-step (Tek adımda)
Ortak bölenlerin en büyüğüne tek adımda da bölebilirsiniz. $\frac{12}{18}$ için hem 12'yi hem 18'i bölen en büyük sayı 6'dır. Yani $\frac{12}{18} = \frac{12 \div 6}{18 \div 6} = \frac{2}{3}$. İki yol da aynı cevabı verir. Küçük adımlar zihinden yapmak için kolaydır. Tek büyük adım ise, onu görebildiğinizde daha hızlıdır.
:::

::: example ex:equiv-tenths (Bir santimetrenin onda birleri)
Bölüm 2'de 5 mm, bir santimetrenin $\frac{5}{10}$'idir. 5'e bölün: $\frac{5}{10} = \frac{1}{2}$. Yani 5 mm yarım santimetredir. 8 mm ise $\frac{8}{10}$ cm'dir ve en sade biçimde $\frac{4}{5}$ cm'dir.
:::

::: pitfall pit:equiv-divide-one (İki sayıyı da bölün)
Kim, $\frac{4}{8}$ kesrinin yalnızca paydasını 4'e böler ve $\frac{4}{2}$ yazar. Bu 2 bütündür, yarım değil. Payı ve paydayı aynı sayıya bölün: $\frac{4 \div 4}{8 \div 4} = \frac{1}{2}$.
:::

::: pitfall pit:equiv-not-a-factor (Sayı ikisini de bölmeli)
Eren, $\frac{9}{12}$ kesrini 2'ye bölmeye çalışır. Ama 9 tek sayıdır ve 2'ye tam bölünmez. İkisini de bölen bir sayı seçin: burada 3. Yani $\frac{9}{12} = \frac{3}{4}$.
:::

::: check chk:equiv-simplest
1. $\frac{4}{10}$ kesrini en sade biçimde yazın.
2. $\frac{15}{20}$ kesrini en sade biçimde yazın.
3. $\frac{5}{7}$ en sade biçimde midir? Neden?
:::
