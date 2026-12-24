---
title: "Küp kompleksleri ve dik açılı Artin grupları"
source: content/G17-geometric-group-theory/11-cube-complexes/index.md
source_hash: "1c9c4ebd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her köşesinde bir harf olan bir çizge çizin ve iki harf, ancak ve ancak bir ayrıt onları birleştiriyorsa değişmeli olsun. Bu bir grup verir. Bir uzay da verir: her harf için bir çember ve her ayrıt için bir simit (@fig:spcc-opening).

::: figure fig:spcc-opening {fig=g17-spcc-opening width=1.0}
(a) Dört köşesi bir doğru boyunca dizilmiş bir çizge. (b) Kompleksinin üç karesi. Aynı harfi taşıyan kenarlar oklar boyunca yapıştırılır, böylece her kare bir simit olur. Renkli çizgiler karşılıklı kenarların orta noktalarını birleştirir. (c) Sonucun bir şeması: komşu simitler bir çemberi paylaşır.
:::

Uzay küplerden yapılmıştır ve pozitif olmayan eğriliklidir. Geometrisi grubun kelime problemini çözer ve sonlu bölümlerin grubun elemanlarını ayırdığını gösterir. Şaşırtıcı olan, başka ne kadar çok grubun böyle bir grubun alt grubu olduğudur. Birçok küp kompleksinin temel grubu böyledir. Agol'un bir teoremine göre her kapalı hiperbolik $3$-manifoldun grubunun, yine böyle olan sonlu indeksli bir alt grubu vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir küp kompleksinin pozitif olmayan eğrilikli olup olmadığını kombinatoryal bir koşulla test etmek;
- bir küp kompleksinin hiperdüzlemlerini bulmak ve onları ayrıt yollarını test etmek için kullanmak;
- dik açılı bir Artin grubunda iki kelimenin eşit olup olmadığına karar vermek;
- karelerden oluşan bir kompleksin özel olup olmadığına karar vermek ve grubunu dik açılı bir Artin grubunun içine göndermek;
- sonlu bir kompleksi sonlu bir örtüye tamamlamak ve bunu bir elemanı bir alt gruptan ayırmak için kullanmak;
- küp komplekslerinden $3$-manifoldlara giden teoremler zincirini izlemek.

## Ön koşullar

Bölüm 9'dan çokgen komplekslerine ve linklerine (@def:catz-link), pozitif olmayan eğriliğe (@def:catz-nonpositive), Cartan ve Hadamard'ın teoremine (@thm:catz-cartan-hadamard) ve düz simit teoremine (@thm:catz-flat-torus) ihtiyacınız var. Bölüm 1'den Cayley kompleksine (@thm:wmet-cayley-complex) ve rezidüel sonlu gruplara (@def:wmet-residually-finite) ihtiyacınız var. Sunumları (@thm:pres-dyck), örtü uzaylarını (@thm:covr-classification) ve bir hücre kompleksinin temel grubunu (@prop:cw-presentation) kullanırız.

Aksini söylemedikçe gruplar soldan etki eder ve $[x, y] = xyx^{-1}y^{-1}$ olur. Bir ayrıt yolu, her biri kendinden öncekinin bittiği yerde başlayan yönlü ayrıtların bir dizisidir. Uzunluğu, ayrıtlarının sayısıdır. Yönlü bir $e$ ayrıtının tersi $\bar e$ ile gösterilir. Cayley çizgesinde $g$'den başlayan ve kelimesi $w$ olan yol $gw$'de biter.
