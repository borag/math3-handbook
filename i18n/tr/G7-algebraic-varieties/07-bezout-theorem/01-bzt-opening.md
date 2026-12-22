---
title: "İki konik"
source: content/G7-algebraic-varieties/07-bezout-theorem/01-bzt-opening.md
source_hash: "1bfc3341"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yerine koyma

Yerine koyma parabol için neden bu kadar iyi sayar? $yz = x^2$ projektif koniği, $[s : t] \in \mathbb{P}^1$ olan $[st : t^2 : s^2]$ noktalarının kümesidir. $G$, konik üzerinde özdeş olarak sıfır olmayan, derecesi $e$ olan bir form olsun. O zaman $G(st, t^2, s^2)$, $s$ ve $t$'nin derecesi $2e$ olan, sıfırdan farklı bir formudur. Her doğrusal çarpanı sayarsak tam $2e$ sıfırı vardır (@prop:pvar-line-hypersurface). Demek ki konik, derecesi $e$ olan bir eğriyle, bu yolla sayıldığında, $2e$ noktada kesişir.

Bir doğru da aynı biçimde çalışır ve sayım $1 \cdot e$'dir. Bu, dereceleri $d$ ve $e$ olan iki eğrinin $de$ noktada kesiştiğini düşündürür. Ama eğrilerin çoğunun parametrizasyonu yoktur. $\operatorname{char} k \ne 2$ ise $y^2 = x^3 - x$ kübiğinin de yoktur (@prop:mrat-cubic-not-rational). Bu yüzden her ortak nokta için, parametrizasyon kullanmayan bir sayı gerekir.

## Dört düzeltme

Safça sayarsak $de$ sayımı yanlıştır. Dört şey ters gider.

*Ortak bileşenler.* $xy = 0$ ve $xz = 0$ eğrileri bir doğruyu paylaşır. Böyle çiftleri dışlamalıyız.

*Gerçek düzlemin dışındaki noktalar.* $y = -1$ doğrusu ile $y = x^2$ parabolünün ortak noktaları $(\pm i, -1)$'dir. Demek ki cisim cebirsel kapalı olmalıdır.

*Sonsuzdaki noktalar.* İki $x^2 + y^2 + ax + by + c = 0$ çemberi, iki denklemin farkı doğrusal olduğundan, afin düzlemin en çok iki noktasında kesişir. Öteki iki nokta $[1 : i : 0]$ ve $[1 : -i : 0]$'dır ve bunlar bütün çemberlerin üzerindedir. Bu yüzden $\mathbb{P}^2$'de sayarız.

*Değme.* Bir teğete doğru hareket eden bir doğrunun, eğriyle birbirine yaklaşıp birleşen iki ortak noktası vardır (@fig:bzt-move). Teğet noktası iki kez sayılmalıdır.

::: figure fig:bzt-move {fig=g7-bzt-move width=0.62}
$y = x^2$ parabolü ve dört paralel $y = x + c$ doğrusu. $c$, doğrunun teğet olduğu $-\frac{1}{4}$'e inerken iki ortak nokta birleşir. Daha küçük $c$ için noktalar gerçek değildir.
:::

İlk üç düzeltme doğru ortamı seçer: $\mathbb{P}^2$'de, cebirsel kapalı bir cisim üzerinde ortak çarpanı olmayan formlar. Sonuncusu bir tanım gerektirir. Bir doğru ve bir eğri için Bölüm 6'da, doğru üzerindeki bir sıfırın mertebesi vardır (@prop:pcrv-lines). Ama iki eğri de, orijindeki $y^2 = x^3$ sivri noktası ve $y^2 = x^3 + x^2$ düğümü gibi, noktada tekil olabilir. Bütün durumlar için tek bir tanım istiyoruz ve cebir bunu verir.

::: check chk:bzt-opening
1. $x^2 + y^2 = 1$ ve $(x - 1)^2 + y^2 = 1$ çemberlerinin $\mathbb{C}$ üzerindeki dört ortak noktasını bulun.
2. $yz = x^2$ koniğinin parametrizasyonunu $y^2 = z^2$'de yerine koyun ve sıfırları sayın. Hangi ortak noktalar gerçek değildir?
3. $y = 0$ doğrusu $y = x^3 - x^2$ eğrisiyle orijinde kaç kez kesişir?
:::
