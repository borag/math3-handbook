---
title: "Teorem"
source: content/G7-algebraic-varieties/11-cubic-surfaces/04-cubs-theorem.md
source_hash: "79774697"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç ve üç kere sekiz

Artık $27$ sayısı kısa bir sayımdır. Tek bir düzleme bakmak yeter (@fig:cubs-count).

::: theorem thm:cubs-27 (27 doğru) {lean="none: Mathlib has no lines on smooth cubic surfaces with their count; the Lean files only check the configuration of the 27 lines"}
Cebirsel kapalı bir cisim üzerinde $\mathbb{P}^3$ içindeki her pürüzsüz kübik yüzey tam $27$ doğru içerir. Bu her karakteristikte geçerlidir.
:::

::: proof
$S$ pürüzsüz bir kübik yüzey olsun. @thm:grsm-lines-surfaces gereğince bir doğru içerir. @thm:cubs-five-planes gereğince bu doğru bir $H$ üç teğetli düzlemindedir. $l_1, l_2, l_3$, $S \cap H$ içindeki üç doğru olsun.

$m$, $S$'nin başka bir doğrusu olsun. @prop:cubs-plane-sections önermesinin 2. maddesi gereğince $m \not\subset H$'dir. Demek ki $m$, $H$'yi tek bir $p$ noktasında keser. Bu nokta $S \cap H$ içindedir, dolayısıyla $l_1, l_2, l_3$ doğrularından birinin üzerindedir. Bunların ikisinin üzerinde değildir. Aksi hâlde bu ikisi ve $m$, $S$'nin $p$'den geçen üç doğrusudur. @prop:cubs-three-lines gereğince bir düzlemde bulunurlar ve bu düzlem $H$'dir. Ama $m \not\subset H$'dir.

Demek ki $S$'nin $H$ dışındaki her doğrusu $l_1$, $l_2$, $l_3$'ten tam olarak birini keser. @thm:cubs-five-planes gereğince $l_i$ doğrusu tam on başka doğruyla kesişir. Bunların ikisi $H$ içindedir, öteki $8$'i değildir. Bu nedenle bütün doğruların sayısı şudur:
$$ 3 + 8 + 8 + 8 = 27 . $$ {#eq:cubs-count}
:::

::: figure fig:cubs-count {fig=g7-cubs-count width=0.72}
@thm:cubs-27 teoremindeki sayım. Üçgen, üç doğrusuyla birlikte üç teğetli bir düzlemdir. Yüzeyin öteki her doğrusu tam olarak bir kenarı keser ve her kenar bunların sekiziyle kesişir.
:::

İspat doğruların denklemlerini bulmadı, ama onları hesaplamanın bir yolunu verir. Tek bir doğrudan başlayarak $5$ dereceli bir formun sıfırları on başka doğru verir ve böyle üç adım hepsini verir. Bu doğrulara **kübik yüzey üzerindeki yirmi yedi doğru** (twenty-seven lines on a cubic surface) denir.

Yüzey pürüzsüz olmalıdır. $xyz = w^3$ yüzeyinin üç doğrusu (@ex:grsm-three-lines), @sec:cubs-real kısmındaki Cayley yüzeyinin ise dokuz doğrusu vardır. Bir kübik eğri üzerindeki bir koni sonsuz çoklukta doğru içerir. Cisim cebirsel kapalı olmalıdır: $\mathbb{R}$ üzerinde Fermat yüzeyinin üç doğrusu vardır.

::: corollary cor:cubs-skew (Aykırı doğrular) {lean="none: the Lean files state the configuration of the 27 lines, but its identification with the lines of a smooth cubic surface needs the 27 lines theorem, which is not there"}
$l$, pürüzsüz bir $S$ kübik yüzeyi üzerinde bir doğru olsun. $S$'nin tam $16$ doğrusu $l$ ile kesişmez. Özel olarak $S$ iki aykırı doğru içerir.
:::

::: proof
$27$ doğru vardır. Biri $l$'dir, on başka doğru ise $l$'yi keser. Demek ki $27 - 1 - 10 = 16$ doğru kesmez.
:::

::: example ex:cubs-fermat-ten (Fermat yüzeyi üzerinde sayım)
$x + y = z + w = 0$ doğrusu $x + \omega y = z + \omega'w = 0$ doğrusunu ancak ve ancak $\omega = 1$ ya da $\omega' = 1$ ise keser. Bu, aynı eşlemenin $4$ doğrusunu verir. Şimdi $x + \omega z = y + \omega'w = 0$ doğrusunu ele alın. Bir $[s : -s : t : -t]$ ortak noktası $s = -\omega t$ ve $s = -\omega't$ eşitliklerini sağlar. Demek ki doğrular ancak ve ancak $\omega = \omega'$ ise kesişir ve bu $3$ doğru verir. Üçüncü eşleme aynı biçimde $3$ doğru verir. Toplam, teoremin söylediği gibi, $4 + 3 + 3 = 10$'dur.
:::

::: check chk:cubs-theorem
1. İspat, $S$'nin pürüzsüz olduğunu nerede kullanır?
2. $k = \mathbb{C}$ olsun ve $F$'nin katsayıları gerçek olsun. $S$'nin gerçek doğrularının sayısının tek sayı olduğunu gösterin.
3. $27$ doğrudan kaçı, birbiriyle kesişen, verilen iki $l_1$ ve $l_2$ doğrusunun hiçbirini kesmez?
:::
