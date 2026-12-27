---
title: p^n elemanlı cisimler
source: content/A5-galois-theory/05-finite-fields/01-ffld-order.md
source_hash: "5345081a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$ cisimleri, A2 ve A4 içindeki sonlu cisimlerdir. Bu kısım, her sonlu cismin eleman sayısının bir asal kuvveti olduğunu gösterir ve büyüklüğü asal olmayan ilk cisimleri kurar.

## Sonlu bir cismin büyüklüğü

::: definition def:ffld-finite-field (Sonlu cisim)
Eleman sayısı sonlu olan cisme **sonlu cisim** (finite field) denir. Sonlu cisme **Galois cismi** (Galois field) de denir.
:::

::: lean def:ffld-finite-field
:::

Sonlu bir $F$ cismi $\mathbb{Q}$'yu içeremez, bu yüzden karakteristiği bir $p$ asalıdır ve asal cismi $\mathbb{F}_p$'dir. O zaman $F$, $\mathbb{F}_p$ üzerinde sonlu bir $n$ boyutlu vektör uzayıdır ve $p^n$ elemanı vardır. Bu, A2 içindeki @prop:fld-finite-field-size önermesidir. Bölüm 1'in diliyle $F/\mathbb{F}_p$, $n$ dereceli sonlu bir genişlemedir.

Demek ki 6, 10 ya da 12 elemanlı bir cisim yoktur. Soru bunun karşıtıdır: hangi $q = p^n$ asal kuvvetleri için $q$ elemanlı bir cisim vardır ve kaç tane vardır? @sec:ffld-exist şöyle cevap verir: her $q$ için izomorfizma farkıyla tek bir tane.

## İndirgenemez bir polinomdan cisim kurmak

$f \in \mathbb{F}_p[x]$, $n$ dereceli indirgenemez bir polinom olsun. Bölüm 1'e göre $\mathbb{F}_p[x]/(f)$ bölüm halkası bir cisimdir ve elemanları, derecesi $n$'den küçük polinomların sınıflarıdır. Bunlardan $p^n$ tane vardır, her biri $n$ katsayının bir seçimine karşılık gelir. A4, her derecede indirgenemez polinomların var olduğunu ispatladı (@cor:irrt-exists). Bu yüzden her $p$ ve $n$ için $p^n$ elemanlı bir cisim vardır. @sec:ffld-exist, sayma gerektirmeyen ikinci bir ispat verir.

::: example ex:ffld-f4 (Dört elemanlı cisim)
$\mathbb{F}_2$ üzerinde indirgenemez tek ikinci dereceden polinom $x^2 + x + 1$'dir, çünkü $x^2$, $x^2 + 1 = (x + 1)^2$ ve $x^2 + x$ polinomlarının kökleri vardır. $\alpha$, $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ içinde $x$'in sınıfı olsun. Elemanlar $0, 1, \alpha, \alpha + 1$'dir ve $\alpha^2 = \alpha + 1$. Böylece
$$ \alpha \cdot \alpha = \alpha + 1, \quad \alpha(\alpha + 1) = \alpha^2 + \alpha = 1, \quad (\alpha + 1)^2 = \alpha^2 + 1 = \alpha . $$
$\mathbb{F}_4^\times = \{1, \alpha, \alpha^2\}$ grubu 3. mertebeden devirlidir ve $\alpha^2 = \alpha + 1 = \alpha^{-1}$.
:::

::: pitfall pit:ffld-not-zmod (Dört elemanlı cisim 4 modülündeki tam sayılar değildir)
$\mathbb{Z}/4\mathbb{Z}$ halkasının da dört elemanı vardır ama bu halka bir cisim değildir: $2 \cdot 2 = 0$. $\mathbb{F}_4$ içinde $1 + 1 = 0$ olur, bu yüzden toplamsal grubu $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. $\mathbb{Z}/4\mathbb{Z}$ halkasında ise toplamsal mertebesi 4 olan bir eleman vardır. $n \geq 2$ için $\mathbb{F}_{p^n}$ hiçbir zaman $\mathbb{Z}/p^n\mathbb{Z}$ değildir.
:::

::: example ex:ffld-f8 (Sekiz elemanlı cisim)
$x^3 + x + 1$ kübik polinomunun $\mathbb{F}_2$ içinde kökü yoktur, bu yüzden indirgenemezdir. $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ içinde $x$'in sınıfı $\alpha$, $\alpha^3 = \alpha + 1$ eşitliğini sağlar. Kuvvetleri şunlardır:
$$ \begin{array}{c|ccccccc} k & 0 & 1 & 2 & 3 & 4 & 5 & 6 \\ \hline \alpha^k & 1 & \alpha & \alpha^2 & \alpha + 1 & \alpha^2 + \alpha & \alpha^2 + \alpha + 1 & \alpha^2 + 1 \end{array} $$
ve $\alpha^7 = \alpha^3 + \alpha = 1$. Yedi kuvvet, sıfırdan farklı yedi elemandır. Çarpımlar artık üslerin toplamıdır: $(\alpha + 1)(\alpha^2 + 1) = \alpha^3\alpha^6 = \alpha^9 = \alpha^2$. Tersler üslerin farkıdır: $(\alpha + 1)^{-1} = \alpha^{-3} = \alpha^4 = \alpha^2 + \alpha$. Tam çarpım tablosu @fig:ffld-opening içindeki resimdedir.
:::

## Dokuz elemanlı bir cisim

$\mathbb{F}_3$ üzerinde kareler $0$ ve $1$'dir, bu yüzden $-1 = 2$ bir kare değildir ve $x^2 + 1$ indirgenemezdir. $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ cismi, $i^2 = -1$ olan $\mathbb{F}_3[i]$'dir ve karmaşık sayıların bir benzeridir. Elemanları, $a, b \in \mathbb{F}_3$ olmak üzere $a + bi$ biçimindedir.

::: example ex:ffld-f9 (Dokuz elemanlı cisimde 1 + i'nin kuvvetleri)
$\mathbb{F}_9 = \mathbb{F}_3[i]$ içinde $g = 1 + i$ olsun. O zaman $g^2 = 1 + 2i + i^2 = 2i$ ve $g^4 = (2i)^2 = 4i^2 = -4 = 2$. Böylece $g^8 = 4 = 1$ ve $g$'nin mertebesi 8'dir. Kuvvetleri
$$ 1,\ 1 + i,\ 2i,\ 1 + 2i,\ 2,\ 2 + 2i,\ i,\ 2 + i , $$
sıfırdan farklı sekiz elemanın hepsidir (@fig:ffld-f9). $i$ elemanının mertebesi 4'tür, bu yüzden sıfırdan farklı elemanların hepsini vermez. $g$ üreteci, $x^2 + x + 2$ polinomunun bir köküdür, çünkü $g^2 + g + 2 = 2i + 1 + i + 2 = 0$. Demek ki $\mathbb{F}_3[x]/(x^2 + x + 2)$ aynı cisimdir, yalnızca koordinatlar farklıdır.
:::

::: figure fig:ffld-f9 {fig=a5-ffld-f9 width=0.6}
$\mathbb{F}_9 = \mathbb{F}_3[i]$ cisminin dokuz elemanı $a + bi$; $a$ sütunlar boyunca, $b$ satırlar boyunca alınmıştır. Oklar $k = 0, \dots, 7$ için $(1 + i)^k$ kuvvetlerini izler; sıfırdan farklı her elemandan geçer ve 1'e döner.
:::

Üç örneğin hepsinde tek bir eleman, çarpma altında sıfırdan farklı elemanları üretir. @sec:ffld-cyclic bunun her zaman olduğunu ispatlar.

::: check chk:ffld-order
1. 15 elemanlı bir cisim var mı? 25 elemanlı? 27 elemanlı?
2. @ex:ffld-f8 örneğindeki $\mathbb{F}_8$ cisminde $(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1)$ ve $(\alpha^2 + 1)^{-1}$ değerlerini hesaplayın.
3. $x^2 + 1$ polinomunun $\mathbb{F}_5$ üzerinde indirgenebilir olduğunu gösterin. Böylece $\mathbb{F}_5[x]/(x^2 + 1)$ bir cisim değildir.
:::
