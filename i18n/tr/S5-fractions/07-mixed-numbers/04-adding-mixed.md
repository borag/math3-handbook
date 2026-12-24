---
title: Tam sayılı kesirleri toplamak
source: content/S5-fractions/07-mixed-numbers/04-adding-mixed.md
source_hash: "83fb8158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan parka $1\frac{2}{5}$ km, sonra göle $2\frac{1}{5}$ km yürüyor. Toplam ne kadar yürür? Tam sayılı kesir, bir doğal sayı ile bir kesrin toplamıdır. O hâlde tam kısımları toplarız, kesirleri de toplarız. @fig:mixed-add içindeki resme bakın.

::: figure fig:mixed-add {fig=s5-mixed-add width=0.95}
Üstte: $1\frac{2}{5}$, bir bütün şerit ve 2 tane beşte bir. Ortada: $2\frac{1}{5}$, iki bütün şerit ve 1 tane beşte bir. Altta: toplam, 3 bütün şerit ve 3 tane beşte bir.
:::

Tam kısımlar: $1 + 2 = 3$. Kesirler: $\frac{2}{5} + \frac{1}{5} = \frac{3}{5}$. Buna göre

$$1\frac{2}{5} + 2\frac{1}{5} = 3\frac{3}{5}$$

Canan $3\frac{3}{5}$ km yürür.

## Kesirler yeni bir bütün oluşturduğunda

Eren bir kaseye $1\frac{3}{4}$ litre, sonra $1\frac{2}{4}$ litre daha meyve suyu döküyor. Tam kısımlar $1 + 1 = 2$ eder. Kesirler $\frac{3}{4} + \frac{2}{4} = \frac{5}{4}$ eder. Yani toplam 2 ve $\frac{5}{4}$ olur. Ama $\frac{5}{4}$, bir bütünden büyüktür. @fig:mixed-add-carry içinde görüldüğü gibi, 5 tane dörtte birin 4 tanesi yeni bir bütün oluşturur:

$$1\frac{3}{4} + 1\frac{2}{4} = 2 + \frac{5}{4} = 2 + 1 + \frac{1}{4} = 3\frac{1}{4}$$

::: figure fig:mixed-add-carry {fig=s5-mixed-add-carry width=0.95}
Üstte: $1\frac{3}{4}$. Ortada: $1\frac{2}{4}$, dörtte birler taralı. Altta: 2 bütün, sonra yeni bir bütün oluşturan 3 boyalı ve 1 taralı dörtte bir, sonra 1 taralı dörtte bir: $3\frac{1}{4}$.
:::

Bu, doğal sayıları toplarken 10 birliğin yeni bir onluk oluşturmasına benzer. Burada 4 tane dörtte bir yeni bir bütün oluşturur.

::: example ex:mixed-add-thirds (Bütün oluşturan üçte birler)
$2\frac{2}{3} + 1\frac{2}{3}$ toplamını bulun. Tam kısımlar: $2 + 1 = 3$. Kesirler: $\frac{2}{3} + \frac{2}{3} = \frac{4}{3} = 1\frac{1}{3}$. Buna göre toplam $3 + 1\frac{1}{3} = 4\frac{1}{3}$ olur.
:::

::: example ex:mixed-add-unlike (Farklı paydalar)
$1\frac{1}{2} + 2\frac{1}{3}$ toplamını bulun. Tam kısımlar: $1 + 2 = 3$. Kesirlerin paydaları farklıdır, bu yüzden Bölüm 6'daki gibi 6 ortak paydasını kullanırız: $\frac{1}{2} + \frac{1}{3} = \frac{3}{6} + \frac{2}{6} = \frac{5}{6}$. Buna göre toplam $3\frac{5}{6}$ olur.
:::

::: example ex:mixed-add-improper (Başka bir yol: bileşik kesirler)
$1\frac{3}{4} + 1\frac{2}{4}$ toplamını bileşik kesirlerle bulun. $1\frac{3}{4} = \frac{7}{4}$ ve $1\frac{2}{4} = \frac{6}{4}$ olur. Sonra $\frac{7}{4} + \frac{6}{4} = \frac{13}{4}$ bulunur. Bölün: $13 \div 4 = 3$ kalan 1, yani toplam öncekiyle aynı olan $3\frac{1}{4}$ olur. Bu yol güvenlidir ama tam kısımlar büyük olduğunda sayılar büyür.
:::

::: pitfall pit:mixed-leave-improper (Tam sayılı kesri tamamlayın)
$2\frac{5}{4}$ ifadesinde durmayın. Bu doğru bir miktardır ama tam sayılı kesir değildir, çünkü $\frac{5}{4}$ bir basit kesir değildir. Yeni bütünü kesirden çıkarın: $2\frac{5}{4} = 3\frac{1}{4}$.
:::

::: check chk:adding-mixed
1. $2\frac{1}{6} + 3\frac{4}{6}$ toplamını bulun.
2. $1\frac{4}{5} + 2\frac{3}{5}$ toplamını bulun.
3. $2\frac{1}{4} + 1\frac{1}{2}$ toplamını bulun.
:::
