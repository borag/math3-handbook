---
title: Abel-Ruffini teoremi
source: content/A5-galois-theory/09-quintic/02-quin-abel-ruffini.md
source_hash: "8a47256b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Genel polinomun grubu $S_n$'dir ve A3, $S_n$'nin ancak ve ancak $n \leq 4$ olduğunda çözülebilir olduğunu ispatladı. Galois ölçütü bu iki olguyu birleştirir.

::: theorem thm:quin-abel-ruffini (Abel-Ruffini teoremi) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
$K$, karakteristiği 0 olan bir cisim olsun ve $n \geq 5$ olsun. O hâlde $n$. dereceden genel polinom, $K(s_1, \dots, s_n)$ üzerinde köklerle çözülebilir değildir.
:::

::: proof
$K(s_1, \dots, s_n)$ cismi $K$'yi içerdiği için karakteristiği 0'dır. @thm:quin-general-group ve @def:quin-general-polynomial sonrasındaki tartışmaya göre, genel polinomun bu cisim üzerindeki Galois grubu $S_n$'dir. $n \geq 5$ için $S_n$ grubu çözülebilir değildir (@thm:solv-sn). Galois ölçütüne (@thm:kumm-criterion) göre polinom köklerle çözülebilir değildir.
:::

Bu ifadeye **Abel-Ruffini teoremi** (Abel-Ruffini theorem) denir. $n \leq 4$ için aynı akıl yürütme ters yönde işler: $S_n$ çözülebilirdir, dolayısıyla genel polinom köklerle çözülebilirdir ve formülleri Bölüm 8 buldu.

@fig:quin-tower-fails bir kök kulesinin nerede tıkandığını gösteriyor. Bir kule, her adımındaki bölüm grubu değişmeli olan bir alt grup zinciri verir. İlk adımı, $\sqrt{\Delta}$'nın sabit grubu olan $A_n$'ye ulaşabilir. Burada $\Delta = \delta^2$ ve $\delta = \prod_{i<j} (t_i - t_j)$'dir (@exr:quin-general-discriminant). $A_n$'nin altında hiçbir adım mümkün değildir. $n \geq 5$ için $A_n$ grubu basittir, yani normal alt grupları yalnızca $1$ ve $A_n$'dir ve $A_n$ değişmeli değildir.

::: figure fig:quin-tower-fails {fig=a5-quin-tower-fails width=0.9}
Genel beşinci dereceden polinom. Solda: $S_5$'in türetilmiş serisi $A_5$'te durur, çünkü $A_5' = A_5$'tir; kenarların üzerinde indeksler yazılıdır. Sağda: karşılık gelen cisimler. $E \subset E(\sqrt\Delta)$ adımı bir karekök adımıdır. $E(\sqrt\Delta)$'dan $F$'ye giden adımın grubu, mertebesi 60 olan basit grup $A_5$'tir ve hiçbir kök adımı bu adımın içine götürmez.
:::

## Teorem ne söyler

Beşinci dereceden polinom için köklerle bir formül, $s_1, \dots, s_5$ katsayılarının cisim işlemleri ve köklerle kurulmuş bir ifadesi olurdu. Bu ifade, genel beşinci dereceden polinomun bir kökünü $K(s_1, \dots, s_5)$'in bir kök genişlemesinde verirdi. Abel-Ruffini teoremi böyle bir ifadenin var olmadığını söyler.

Teorem, rasyonel katsayılı tek bir beşinci dereceden polinom hakkında doğrudan bir şey söylemez. $x^5 - 2$ polinomu köklerle çözülebilirdir, grubu @sec:quin-solvable kısmında ele alınan $x^5 - 5x + 12$ de öyledir. Genel polinomun mümkün olan en büyük grubu vardır ve harflerin yerine sayılar koymak onu ancak küçültebilir (@pit:quin-specialize). Tek bir beşinci dereceden polinomun çözülebilir olmadığını göstermek için, @sec:quin-example kısmında yapıldığı gibi grubunu hesaplamamız gerekir.

Teorem başka yöntemlere karşı da bir şey söylemez. Rasyonel katsayılı her polinomun kökleri, örneğin ikiye bölme yöntemiyle ya da Newton yöntemiyle istenen hassasiyette hesaplanabilir. @sec:quin-beyond kısmının açıkladığı gibi, kök almaktan başka fonksiyonlarla kapalı biçimde bile yazılabilirler. Teorem yalnızca bir tür formül hakkındadır.

::: pitfall pit:quin-one-polynomial (Genel, her biri demek değildir)
“Beşinci dereceden polinom için formül yoktur” sözü, her beşinci dereceden polinomun çözülemez olduğu anlamına gelmez. Katsayıların köklerle yazılmış ve bütün beşinci dereceden polinomlar için birden işleyen hiçbir ifadesinin bulunmadığı anlamına gelir. $x^5 - 2$ gibi birçok beşinci dereceden polinom köklerle çözülebilirdir.
:::

## Ruffini ve Abel

İlk ispatı 1799'da Ruffini, 500 sayfadan uzun bir kitapta verdi [@ruffini1799]. Beş harfli fonksiyonların permütasyonlar altında az sayıda değer aldığını gösterdi; bu, Lagrange'ın ruhuna uygun bir sayma argümanıdır. İspatında bir boşluk vardı: bir formüldeki her kök ifadesinin, denklemin köklerinin rasyonel bir fonksiyonu olduğunu varsaydı (@exr:quin-ruffini1799). Abel 1824'te bir broşürde bir ispat verdi ve boşluğu 1826'daki tam ispatta kapattı [@abel1826b]. Galois ölçütü her iki ispatı da açıklar ve onların ulaşamadığı tek tek denklemlere de ulaşır.

::: check chk:quin-abel-ruffini
1. $\mathbb{Q}$ üzerinde 4. dereceden genel polinom köklerle çözülebilir mi? Bölüm 8'in hangi sonucu bunu söylüyor?
2. $\mathbb{Q}$ üzerinde köklerle çözülebilen bir beşinci dereceden polinom ve grubunu söyleyin.
3. @fig:quin-tower-fails içindeki resimde $A_5$'e hangi sabit cisim karşılık gelir ve bu cisim neden $E$'nin bir kök genişlemesidir?
:::
