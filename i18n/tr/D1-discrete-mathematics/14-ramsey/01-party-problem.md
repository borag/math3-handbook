---
title: Parti problemi
source: content/D1-discrete-mathematics/14-ramsey/01-party-problem.md
source_hash: "f8371e88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Partideki altı kişiyi $K_6$ tam çizgesinin köşelerine yerleştirin. İki kişi daha önce tanışmışsa aralarındaki ayrıtı kırmızıya, birbirlerine yabancıysa maviye boyayın. Birbirini tanıyan üç kişi kırmızı bir üçgen, birbirine yabancı üç kişi ise mavi bir üçgendir. Yani parti problemi, $K_6$'nın ayrıtlarının boyamaları hakkında bir sorudur.

## Ayrıtların boyamaları

::: definition def:monochromatic (Ayrıtların boyaması, tek renkli)
$n \ge 1$ ve $r \ge 1$ olsun. $K_n$'nin ayrıtlarının $r$ renkle boyaması, $K_n$'nin ayrıtları kümesinden $\{1, \dots, r\}$ kümesine giden bir $c$ fonksiyonudur. Bir $S$ köşe kümesinin iki ucu da $S$'de olan her ayrıtı $i$ rengindeyse, $S$ kümesi $i$ renginde **tek renkli** (monochromatic) bir kümedir. $|S| = s$ ise $S$'ye $i$ renginde bir $K_s$ deriz. Tek renkli bir üçgen, 3 köşeli tek renkli bir kümedir.
:::

::: lean def:monochromatic
:::

İki renk olduğunda bunlara kırmızı ve mavi deriz. Tek köşeli bir kümenin ayrıtı yoktur, bu yüzden her renkte tek renklidir.

::: pitfall pit:ram-not-proper (Uygun bir ayrıt boyaması değil)
Bu bölümdeki boyamaların hiçbir koşulu yoktur. Ortak bir ucu olan iki ayrıt aynı renkte olabilir ve çoğunlukla da öyledir. Bölüm 13'teki @def:edge-coloring içindeki ayrıt boyamaları farklıdır: orada ortak bir ucu olan ayrıtlar farklı renklerde olmak zorundadır.
:::

$K_n$'nin ayrıtlarının kırmızı ve mavi boyanması, $n$ köşeli bir $G$ çizgesiyle aynı şeydir. Kırmızı ayrıtlar $G$'nin ayrıtlarıdır, mavi ayrıtlar ise onun $\overline{G}$ tümleyeninin ayrıtlarıdır (@def:complement-graph). Kırmızı bir $K_s$, $G$'de büyüklüğü $s$ olan bir kliktir. Mavi bir $K_t$ ise $G$'de büyüklüğü $t$ olan bir bağımsız kümedir (@def:col-clique-independent). İki dili de kullanırız. Renkler iki durum arasındaki simetriyi görünür kılar, çizgeler ise sonuçları Bölüm 13'e bağlar.

## Altı kişi yeter

::: theorem thm:r33 (Parti problemi)
$K_6$'nın ayrıtlarının kırmızı ve mavi her boyamasında tek renkli bir üçgen vardır.
:::

::: proof
Bir $v$ köşesi seçin. Bu köşenin 5 ayrıtı vardır ve her biri kırmızı ya da mavidir. Genelleştirilmiş güvercin yuvası ilkesine göre (@thm:pigeonhole-general), bunların en az $\lceil 5/2 \rceil = 3$ tanesi aynı renktedir. $v$ köşesinden $a$, $b$ ve $c$ köşelerine giden ayrıtlar kırmızı olsun; öbür durum, renkler yer değiştirince aynıdır. $ab$, $bc$ ve $ac$ ayrıtlarına bakın. Bunlardan biri, örneğin $ab$, kırmızıysa $v$, $a$ ve $b$ kırmızı bir üçgen oluşturur. Hiçbiri kırmızı değilse $a$, $b$ ve $c$ mavi bir üçgen oluşturur.
:::

::: lean thm:r33
:::

@fig:k6-coloring ispatı bir boyama üzerinde gösteriyor. Akıl yürütme üçgeni bir aramayla bulmaz. Tek bir köşeye bakar ve güvercin yuvası ilkesi onun üç komşusunu gösterir.

Çizgeler diliyle @thm:r33 şunu söyler: 6 köşeli her çizgede bir üçgen vardır ya da tümleyeninde bir üçgen vardır. Örneğin $C_6$ döngü çizgesinde üçgen yoktur ve tümleyeni $\{1, 3, 5\}$ ve $\{2, 4, 6\}$ üçgenlerini içerir.

## Beş kişi yetmez

Teorem $K_5$ için geçersizdir. @fig:k5-no-triangle, $K_5$'in ayrıtlarının tek renkli üçgen içermeyen bir boyamasını gösteriyor.

::: figure fig:k5-no-triangle {fig=d1-k5-no-triangle width=0.85}
$K_5$'in ayrıtlarının tek renkli üçgen içermeyen bir boyaması. (a) Kırmızı ayrıtlar beşgeni, yani bir $C_5$ döngüsünü oluşturur. (b) Mavi ayrıtlar beş köşeli yıldızı, yani başka bir $C_5$ döngüsünü oluşturur. (c) İkisi birlikte. Uzunluğu 5 olan bir döngüde üçgen yoktur, bu yüzden hiçbir renkte üçgen yoktur.
:::

::: example ex:ram-k5 (Beşgen ve beş köşeli yıldız)
$0, 1, 2, 3, 4$ köşelerini bir çember üzerine yerleştirin. $\{i, j\}$ ayrıtını $j - i \equiv \pm 1 \pmod 5$ ise kırmızıya, $j - i \equiv \pm 2 \pmod 5$ ise maviye boyayın. Kırmızı ayrıtlar $0, 1, 2, 3, 4$ döngüsünü, mavi ayrıtlar $0, 2, 4, 1, 3$ döngüsünü oluşturur. Uzunluğu 5 olan bir döngüde $\{i, j, k\}$ üçgeni olması için döngüde ikişer ikişer komşu üç köşe gerekir ve uzunluğu 5 olan bir döngüde böyle üç köşe yoktur. Bu yüzden hiçbir renkte üçgen yoktur.
:::

Demek ki 6, parti probleminin önermesinin geçerli olduğu en küçük kişi sayısıdır. Kısım 2'nin diliyle bu, $R(3, 3) = 6$ demektir.

@ex:ram-k5 içindeki boyama, köşelerin adları farkıyla, türünün tek örneğidir. Tek renkli üçgen içermeyen herhangi bir $K_5$ boyaması alın. Bir köşenin üç kırmızı ayrıtı olsaydı, @thm:r33 ispatı onun komşuları ve kendisi arasında tek renkli bir üçgen bulurdu. Bu yüzden her köşenin en çok iki kırmızı ve en çok iki mavi ayrıtı vardır. Köşenin dört ayrıtı olduğundan her renkten tam iki ayrıt vardır. O zaman kırmızı çizge 5 köşe üzerinde 2-düzenlidir, yani ayrık döngülerin birleşimidir. Her döngünün en az 3 köşesi vardır ve 5, her biri en az 3 olan iki ya da daha fazla sayının toplamı değildir. Bu yüzden kırmızı çizge uzunluğu 5 olan tek bir döngüdür, mavi çizge de öyledir.

## Daha fazla üçgen

@thm:r33 tek renkli bir üçgen verir. $K_6$'nın bir boyamasında aslında en az iki tane vardır (@exr:ram-goodman). Daha büyük tam çizgelerde sayı artar. $K_n$'nin ayrıtlarının her boyamasında, tüm üçgenlerin yaklaşık dörtte biri ya da daha fazlası tek renklidir. A. W. Goodman kesin en küçük değeri 1959'da buldu [@goodman1959].

::: check chk:ram-party
1. $1, \dots, 6$ köşeli $K_6$'nın ayrıtlarını boyayın: $i + j$ çiftse $\{i, j\}$ ayrıtı kırmızıdır. Tek renkli bir üçgen bulun.
2. Yedi kişi buluşuyor. @thm:r33 ile birbirini tanıyan üç kişi ya da birbirine yabancı üç kişi olduğunu gösterin.
3. @ex:ram-k5 içindeki boyamada her köşede kaç kırmızı ve kaç mavi ayrıt buluşur?
:::
