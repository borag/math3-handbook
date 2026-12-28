---
title: Fazla şey ispatlayan bir ispat
source: content/D14-computational-complexity/09-barriers/01-barr-opening.md
source_hash: "b863f1cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zaman hiyerarşisinin ispatındaki (@thm:tihi-time-hierarchy) $D$ makinesini alın. Bir $w$ kelimesi alır, kodu $w$ olan makineyi $w$ üzerinde sınırlı bir süre çalıştırır ve ters cevabı verir. Böylece $D$, her hızlı makineden farklıdır.

Şimdi bütün makineler, $D$ de dahil, bir $A$ kâhini alsın. Simüle edilen makine bir soru sorduğunda $D$ aynı soruyu sorar. Başka hiçbir şey değişmez ve $D$ yine $A$ kâhinli her hızlı makineden farklıdır. $\mathrm{EXP}$ üzerine bir teorem ispatladık ve başka bir iş yapmadan her $A$ kümesi için bir teorem elde ettik.

Bu bir armağan gibi görünür, ama aynı zamanda bir sınırdır. Daha akıllıca bir köşegenin $\mathrm{P} \neq \mathrm{NP}$ olduğunu gösterdiğini ve onun da yalnızca makineleri çalıştırıp cevapları değiştirdiğini varsayalım. O zaman bu köşegen her $A$ için $\mathrm{P}^A \neq \mathrm{NP}^A$ olduğunu gösterirdi. $A = \mathrm{TQBF}$ için bu yanlıştır (@thm:phie-baker-gill-solovay). Demek ki böyle bir köşegen yoktur. Bunu, ispatın neye benzediği hakkında hiçbir fikrimiz olmadan öğrendik.

Aynı test, yaygın bir argümandaki hatayı bulur. “$\mathrm{SAT}$ için bir makine $2^n$ atamanın hepsini denemek zorundadır, çünkü hangisinin doğru olduğunu bilemez. Demek ki $\mathrm{SAT} \notin \mathrm{P}$.” Birinci cümle formülü kapalı bir kutu olarak ele alır: içine bir atama koyabilir ve bir bit görebiliriz. Gerçek bir kapalı kutu için bu doğrudur ve @sec:phie-two-oracles kısmındaki $B$ kümesi kelimesini böyle gizler. Ama bir formül kapalı bir kutu değildir, çünkü bir makine onu okuyabilir.

Test öbür yönde de işler. Birinin, tahmin eden makinelerin akıllıca bir simülasyonuyla $\mathrm{P} = \mathrm{NP}$ olduğunu gösterdiğini varsayalım. Simülasyon $B$ kümesiyle de çalışıyorsa $\mathrm{P}^B \neq \mathrm{NP}^B$ ile çelişir. $\mathrm{P} = \mathrm{NP}$ için doğru bir ispat, makinelerin içine ya da formüllerin içine bakmak zorundadır.

::: check chk:barr-opening
1. Bir ispat $\mathrm{P} \neq \mathrm{PSPACE}$ olduğunu gösteriyor ve her satırı her kâhinle doğru kalıyor. Çelişkiyi bulun.
2. “$2^n$ atamanın hepsini denemek zorundayız” argümanı $2$-CNF biçimindeki formüller için nerede geçersiz kalır?
3. Her $A$ için $\mathrm{P}^A \neq \mathrm{EXP}^A$ olması bir çelişki midir?
:::
