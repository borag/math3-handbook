---
title: Kummer genişlemeleri ve köklerle çözülebilirlik
source: content/A5-galois-theory/08-radicals/index.md
source_hash: "3af9f820"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci dereceden formül, $x^2 + bx + c$ polinomunun köklerini cisim işlemleri ve tek bir karekökle yazar. On altıncı yüzyılda üçüncü ve dördüncü dereceden denklemler de aynı türden formüllere kavuştu. Bu formüllerde küpkökler ve karekökler iç içe girer. Beşinci dereceden denklem üç yüz yıl direndi. Galois bunun nedenini açıkladı: bir denklem, ancak ve ancak Galois grubu çözülebilir ise köklerle çözülebilir. A3 bu teoremi ifade etti ve ispatını vaat etti. Bu bölüm bu sözü tutar.

İlk sürpriz $x^3 - 15x - 4$ üçüncü dereceden polinomundan gelir. Üç kökü $4$ ve $-2 \pm \sqrt 3$ gerçektir. Yine de Cardano formülü 4 kökünü şöyle verir:
$$ 4 = \sqrt[3]{2 + 11i} + \sqrt[3]{2 - 11i} , $$
Bu, sanal kısımları birbirini götüren iki karmaşık sayının, $2 + i$ ile $2 - i$'nin toplamıdır (@fig:kumm-opening). Bombelli bunu 1572'de buldu ve bu, matematikçileri karmaşık sayıları ciddiye almaya zorladı.

::: figure fig:kumm-opening {fig=a5-kumm-opening width=0.95}
$x^3 - 15x - 4$ için Cardano formülü. Solda: grafik eksenini $-2 - \sqrt 3$, $-2 + \sqrt 3$ ve $4$ noktalarında keser. Sağda: karmaşık düzlemde $2 + 11i$ sayısının üç küpkökü $u$, $\omega u$, $\omega^2 u$ ve $2 - 11i$ sayısının üç küpkökü, $u = 2 + i$ ile. Üçüncü dereceden polinomun her kökü, bir çift eşlenik küpkökün toplamıdır.
:::

Bölüm, formülleri cisim teorisine çevirir. Bir $n$. dereceden kök almak, $\alpha^n \in K$ olan bir $K(\alpha)/K$ cisim genişlemesidir. $K$, $n$. dereceden birim kökleri içeriyorsa böyle bir genişlemenin Galois grubu devirlidir ve tersine her devirli genişleme bu biçimde ortaya çıkar. Bunlara Kummer genişlemeleri denir. Köklerle bir formül, bir Kummer genişlemeleri kulesidir ve Galois eşlemesi bu kuleyi, bölümleri devirli olan bir alt gruplar zincirine çevirir. Bu bir çözülebilir gruptur.

Karşıtının işlemesini iki araç sağlar. Lagrange rezolventleri bir devirli genişlemeden bir $n$. dereceden kök üretir ve Hilbert 90 teoremi normu 1 olan elemanları tanımlar. Bölüm, Cardano ve Ferrari formüllerini $S_3 \supset A_3 \supset 1$ ve $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ zincirleri boyunca yapılan yürüyüşler olarak okuyarak sona erer. Burada $V_4$, Klein dörtlü grubudur (A3, @def:grp-klein-four).

Bölüm boyunca cisimlerin karakteristiği 0'dır, yalnızca @sec:kumm-hilbert90 bunun dışındadır. Orada norm formülü, Hilbert 90 teoremi ve Artin-Schreier genişlemeleri her karakteristikte geçerlidir ve @exr:kumm-norm-f9 ile @exr:kumm-artin-schreier-fp karakteristik $p$ kullanır. $\omega$ harfi her zaman ilkel bir üçüncü dereceden birim kök demektir; $\mathbb{C}$ içinde $\omega = (-1 + i\sqrt 3)/2$'dir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- üçüncü dereceden bir denklemi Cardano formülüyle, dördüncü dereceden bir denklemi Ferrari yöntemiyle, doğru kökleri seçerek çözmek;
- bir genişlemenin kök genişlemesi olup olmadığına ve bir polinomun köklerle çözülebilir olup olmadığına karar vermek;
- $x^n - a$ polinomunun Galois grubunu, $n$. dereceden birim kökleri içeren bir cisim üzerinde ve $\mathbb{Q}$ üzerinde hesaplamak;
- bir devirli genişlemeyi bir Lagrange rezolventiyle $K(\sqrt[n]{a})$ biçiminde yazmak;
- Hilbert 90 teoremini kullanarak normu 1 olan elemanları, örneğin birim çemberin rasyonel noktalarını bulmak;
- Galois ölçütünü iki yönde de ispatlamak;
- üçüncü ve dördüncü dereceden denklemlerin formüllerindeki her adımı bir alt gruplar zincirindeki bir adımla eşleştirmek.

## Ön koşullar

Bölüm 6'dan [[galois-group|Galois grubunu]], Galois genişlemelerini ve onların karakterizasyonlarını (@thm:ftgt-galois-equiv), Dedekind'in [[independence-of-characters|karakterlerin bağımsızlığı]] üzerine teoremini (@thm:ftgt-dedekind) ve temel teoremi (@thm:ftgt-fundamental) bilmeniz gerekir. Bölüm 1'den [[field-norm|cisim normunu]] ve [[field-trace|cisim izini]] (@def:fext-norm-trace) bilmeniz gerekir. Bölüm 2 ve 4'ten [[splitting-field|parçalanma cisimlerini]], [[normal-closure-field|genişlemenin normal kapanışını]] ve karakteristik 0'daki her genişlemenin ayrılabilir olduğunu (@thm:sepn-char-zero) bilmeniz gerekir. A3'ten [[solvable-group|çözülebilir grupları]] ve onların kapanış özelliklerini (@thm:solv-closure), [[derived-series|türetilmiş seriyi]] ve $S_n$ grubunun ancak ve ancak $n \leq 4$ ise çözülebilir olduğunu (@thm:solv-sn) bilmeniz gerekir.
