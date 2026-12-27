---
title: Thue denklemleri ve S-birim denklemleri
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/index.md
source_hash: "d3ed62bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 - 2y^2 = 1$ gibi bir hiperbol sonsuz sayıda kafes noktası içerebilir. $x^3 + x^2y - 2xy^2 - y^3 = 1$ gibi bir kübik eğri ise yalnızca dokuz tane içerir (@fig:dsun-pell).

::: figure fig:dsun-pell {fig=t8-dsun-pell width=0.9}
Solda: $x^2 - 2y^2 = 1$ hiperbolü ve $\lvert x\rvert \leq 17$ için kafes noktaları. Sağda: aynı ölçekte kübik eğri ve dokuz kafes noktası.
:::

Yaklaşım üzerine Thue teoremi sonluluğu verir. Logaritmalarda doğrusal formlar çözümler için bir sınır verir ve bir indirgeme çözümlerin hepsini bulur. Bu tür birçok sonucun arkasında $S$-birimlerde $x + y = 1$ denklemi durur ve alt uzay teoremi bu denklemi genişletir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Thue denkleminin sonlu sayıda çözümü olduğunu ispatlamak ve bir formun bir değeri ne zaman sonsuz kez aldığını söylemek;
- büyük bir çözümü logaritmalarda küçük bir doğrusal forma dönüştürmek ve bir kübik denklemi tümüyle çözmek;
- $\lvert\sqrt[3]2 - p/q\rvert$ için açık bir sınır elde etmek üzere Padé yaklaşımlarını kullanmak;
- $x + y = 1$ denkleminin $S$-birimlerdeki çözümlerinin sonluluğunu ispatlamak;
- bunu indirgeme bağıntılarına ve tam noktalara uygulamak ve abc sanısının ne vereceğini söylemek.

## Ön koşullar

T2'deki birim teoremine (@thm:unth-dirichlet, @thm:unth-s-units) ve Bölüm 6'daki doğrusal form sınırlarına ve indirgemeye (@thm:dbak-matveev, @lem:dbak-reduction) ihtiyacınız var. Bölüm 7'deki Thue teoremine (@thm:dsie-thue) ve Bölüm 9'daki birden çok yer içeren alt uzay teoremine (@thm:dsub-p-adic) ihtiyacınız var.
