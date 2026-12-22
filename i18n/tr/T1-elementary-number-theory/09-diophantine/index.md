---
title: Diofant denklemleri
source: content/T1-elementary-number-theory/09-diophantine/index.md
source_hash: "e9f8e991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3, 4, 5$ üçlüsü $3^2 + 4^2 = 5^2$ eşitliğini sağlar. $5, 12, 13$ ve $20, 21, 29$ üçlüleri de sağlar. Böyle sonsuz sayıda üçlü var mı ve hepsini listeleyebilir miyiz? @fig:dio-opening içindeki resim, ortak çarpanı olmayan ve $c \leq 300$ koşulunu sağlayan bütün üçlüleri gösteriyor. Bunlardan 47 tane vardır ve çeyrek disk üzerine belirgin bir düzen olmadan dağılırlar. @sec:dio-pythagoras kısmı her birini bir kez veren bir formül bulur.

::: figure fig:dio-opening {fig=t1-dio-opening width=0.7}
$c \leq 300$ olmak üzere $a^2 + b^2 = c^2$ denkleminin ilkel çözümleri; her biri $(a, b)$ ve $(b, a)$ noktaları olarak çizilmiştir. Hipotenüsü $c$ olan bir çözüm, $c$ sayısı 100, 200 ya da 300 ise yarıçapı $c$ olan kesikli çember üzerinde, aksi hâlde bu çemberlerin arasında yer alır.
:::

Tam sayılarda ya da rasyonel sayılarda çözülecek bir denkleme, İskenderiyeli Diofantos'un anısına, Diofant denklemi denir. Gerçek sayılar üzerindeki bir denklemin aksine, bu denklemlerin genel bir çözüm yöntemi yoktur. Her denklem kendi fikrini ister: bir çarpanlara ayırma, bir denklik, bir sınır ya da bir çözümün daha küçük bir çözüm vereceğini gösteren bir argüman. Bu bölüm bu fikirleri bir araya getirir. $x^4 + y^4 = z^2$ denkleminin pozitif tam sayılarda çözümü olmadığını ispatlar, bir çember üzerindeki bütün rasyonel noktaları bulur ve Fermat'nın son teoreminin uzun hikâyesiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir denklemi çarpanlara ayırarak çözmek, bir denklikle çözümsüz olduğunu göstermek ya da bir sınırla sonlu sayıda duruma indirmek;
- bütün ilkel Pisagor üçlülerini, hem çarpanlara ayırarak hem de birim çemberin bir noktasından geçen doğrularla yazmak;
- sonsuz iniş yöntemiyle bir ispat yürütmek ve bunu $x^4 + y^4 = z^2$ denkleminin pozitif çözümü olmadığını ispatlamak için kullanmak;
- bir koniğin bütün rasyonel noktalarını, bunlardan biri verildiğinde bulmak ve $ax^2 + by^2 + cz^2 = 0$ denklemini Legendre koşullarıyla test etmek;
- $\mathbb{Z}[\sqrt{-2}]$ içinde $y^2 = x^3 - 2$ denklemini çözmek, $y^2 = x^3 + 7$ denkleminin çözümü olmadığını göstermek, Catalan sanısını ve Fermat'nın son teoremini ifade etmek.

## Ön koşullar

F1'den [[greatest-common-divisor|en büyük ortak bölen]], $ax + by = c$ denkleminin çözümü (@prop:div-linear-solvable), [[congruence|denklikler]] ve [[well-ordering-principle|iyi sıralama ilkesi]] gerekir. Bu ciltten Bölüm 3'teki karesel kalanlar, $-1$ için tamamlayıcı yasa (@thm:qres-supplements) ve @sec:sqs-gaussian kısmındaki Gauss tam sayıları gerekir. Bölüm 8, bazı alıştırmalar için Pell denklemini sağlar.
