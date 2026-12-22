---
title: Karesel kalanlar ve Legendre sembolü
source: content/T1-elementary-number-theory/03-quadratic-residues/index.md
source_hash: "b33b7cdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1, 2, \dots, 12$ sayılarının 13 modülünde karelerini alın. Sonuçlar $1, 4, 9, 3, 12, 10, 10, 12, 3, 9, 4, 1$ olur. Yalnızca altı sınıf ortaya çıkar: 1, 3, 4, 9, 10 ve 12; her biri iki kez görünür, çünkü $x$ ile $13 - x$ aynı kareye sahiptir. @fig:qres-opening kare alma dönüşümünü oklarla çizer. Ulaşılan altı sınıf 13 modülünde karesel kalanlardır, ulaşılmayan altı sınıf ise kalan olmayanlardır.

::: figure fig:qres-opening {fig=t1-qres-opening width=0.5}
13 modülünde kareler. Dış çemberdeki her $x$'ten iç çemberdeki $x^2 \bmod 13$'e bir ok gider. Altı kalan 1, 3, 4, 9, 10 ve 12 (turuncu) ikişer ok alır, diğer altı sınıf hiç ok almaz.
:::

Bir $p$ asalı modülünde hangi sınıflar karedir? Bir kareler tablosu bu soruyu her seferinde tek bir $p$ için, $p$ çarpmayla yanıtlar. Bu bölüm daha iyi yanıtlar verir. Euler ölçütü, $a$'nın kare olup olmadığına tek bir kuvvetle, $a^{(p-1)/2}$ ile karar verir; Legendre sembolü ise yanıtı $\pm 1$ olarak yazar. Sonra Gauss lemması ile $-1$'in ve $2$'nin hangi asallar için kare olduğunu buluruz. Bu bilgilerle bazı aritmetik dizilerde sonsuz sayıda asal olduğunu ispatlarız.

Bir karekökün var olduğunu bilmek, onu bulmakla aynı şey değildir. $p \equiv 3 \pmod 4$ için karekökü tek bir kuvvet verir, diğer asallar için ise Tonelli-Shanks algoritması verir. Sonra karesel denklikleri herhangi bir $n$ modülünde çözeriz ve Legendre sembollerinin toplamlarıyla bitiririz. Bu toplamlar $p$ modülünde bir çember üzerindeki noktaları sayar ve en küçük kalan olmayanı sınırlar. Bölüm 4, “$p$, $q$ modülünde kare midir?” ve “$q$, $p$ modülünde kare midir?” sorularını birbirine bağlayan karesel karşılıklılık yasası ile devam eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir asal modülünde karesel kalanları listelemek ve çarpımlarına ilişkin kuralları kullanmak;
- bir Legendre sembolünü Euler ölçütüyle ve Gauss lemmasıyla hesaplamak;
- $-1$, $2$ ve $-2$'nin hangi asallar için kare olduğuna karar vermek ve bunu bir aritmetik dizide sonsuz sayıda asal bulmak için kullanmak;
- bir asal modülünde karekökü Tonelli-Shanks algoritmasıyla hesaplamak;
- karesel bir denkliğin herhangi bir $n$ modülündeki çözümlerini saymak;
- Legendre sembollerinin basit toplamlarını hesaplamak ve en küçük kalan olmayanı sınırlamak.

## Ön koşullar

Bölüm 1'den [[unit-mod-n|$n$ modülünde tersinir elemanlar]], bir polinom denkliğinin köklerine ilişkin [[lagrange-root-bound|Lagrange sınırı]], [[wilson-theorem|Wilson teoremi]], [[hensel-lifting|Hensel yükseltmesi]], @prop:zn-root-count içindeki kök sayısı ve [[modular-exponentiation|ardışık kare alma]] gerekir. Bölüm 2'den [[multiplicative-order|mertebeler]], [[primitive-root|ilkel kökler]] ve $2^k$ modülünde tersinir elemanlar (@prop:ord-two-power) gerekir. F1, Bölüm 9'dan [[fermat-little-theorem|Fermat'nın küçük teoremi]] ve [[chinese-remainder-theorem|Çin kalan teoremi]] gerekir.
