---
title: Sürekli kesirler
source: content/T1-elementary-number-theory/07-continued-fractions/index.md
source_hash: "2e466b81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

67'ye 29'luk bir dikdörtgeni, her biri olabildiğince büyük olan karelere bölün. Önce kenarı 29 olan iki kare sığar, sonra kalan şeritte kenarı 9 olan üç kare, sonra kenarı 2 olan dört kare, sonra kenarı 1 olan iki kare sığar. @fig:cfr-opening bunu gösteriyor. 2, 3, 4, 2 sayıları, 67 ve 29 üzerinde Öklid algoritmasındaki bölümlerdir ve şu eşitliği verir:
$$
\frac{67}{29} = 2 + \cfrac{1}{3 + \cfrac{1}{4 + \cfrac{1}{2}}} .
$$

::: figure fig:cfr-opening {fig=t1-cfr-opening width=0.95}
67'ye 29'luk bir dikdörtgenin açgözlü yolla karelere bölünmesi: kenarı 29 olan 2 kare, 9 olan 3 kare, 2 olan 4 kare ve 1 olan 2 kare. Bu sayılar $67/29 = [2; 3, 4, 2]$ ifadesinin kısmi bölümleridir.
:::

Bu bölümde bu tür açılımları inceleyeceğiz. Rasyonel bir sayı için bunlar, Öklid algoritmasının yeni bir biçimidir. İrrasyonel bir $x$ sayısı için açılım hiç bitmez ve ondan elde edilen kesirler $x$'e en iyi yaklaşımlardır: $\pi$ için $22/7$ ve $355/113$ kesirlerini, ayrıca takvimdeki artık yılları verirler. Açılım ancak ve ancak sayı, $\sqrt 2 = [1; 2, 2, 2, \dots]$ gibi, ikinci dereceden bir denklemin kökü ise periyodiktir. Bölüm 8, $x^2 - d y^2 = 1$ Pell denklemini çözmek için $\sqrt d$ sayısının periyotlarını kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- rasyonel bir sayıyı ve bir karekökü yalnızca tam sayı aritmetiğiyle sürekli kesir olarak açmak;
- $p_n/q_n$ yakınsayanlarını özyineleme bağıntısıyla hesaplamak ve bunları $ax - by = 1$ denklemini çözmek için kullanmak;
- $|x - p_n/q_n|$ hatasını sınırlamak ve bir kesrin yakınsayan olup olmadığına Legendre ölçütüyle karar vermek;
- paydası sınırlı olan en iyi kesri bulmak, örneğin $\pi$ ve takvim için;
- bir gerçek sayının açılımının ancak ve ancak sayı karesel irrasyonel ise periyodik olduğunu ispatlamak.

## Ön koşullar

F1'den [[euclidean-algorithm|Öklid algoritmasını]] (@alg:euclid), [[bezout-identity|Bézout özdeşliğini]], [[irrational-number|irrasyonel sayıları]] (@def:pf-rational), [[fibonacci-number|Fibonacci sayılarını]] ve [[pigeonhole-principle|güvercin yuvası ilkesini]] (@cor:card-pigeonhole) bilmeniz gerekir. @sec:cfr-infinite, bir dizinin limitini okul analizindeki anlamıyla kullanır. @sec:cfr-periodic ise $a + b \sqrt d$ sayısının $a - b\sqrt d$ eşleniğini kullanır.
