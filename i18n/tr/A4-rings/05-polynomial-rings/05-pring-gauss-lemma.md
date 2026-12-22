---
title: Gauss lemması
source: content/A4-rings/05-polynomial-rings/05-pring-gauss-lemma.md
source_hash: "0e18c8d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün girişinde iki ilkel polinomu çarptık ve ilkel bir çarpım elde ettik. Bu kısım bunun her zaman olduğunu ispatlar ve ana sonucunu çıkarır: $K$ üzerinde çarpanlarına ayrılan, $R$ üzerindeki bir polinom, zaten $R$ üzerinde çarpanlarına ayrılır. @sec:pring-content kısmındaki gibi, $R$ bir UFD'dir ve $K = \operatorname{Frac} R$ olur.

## Lemma

::: theorem thm:pring-gauss-lemma (Gauss lemması)
$R$ bir UFD olsun. $R[x]$ içindeki iki ilkel polinomun çarpımı ilkeldir.
:::

::: proof
$f$ ve $g$ ilkel olsun ve $fg$ ilkel olmasın. O zaman $R$'nin bir asal elemanı $p$, $fg$'nin her katsayısını böler. $(p)$ ideali asaldır (@prop:ufd-prime-ideal), bu yüzden $R/(p)$ bir tamlık bölgesidir (@thm:rquo-prime-maximal). $f \mapsto \bar f$, her katsayıyı $p$ modülünde indirgeyen $R[x] \to (R/(p))[x]$ homomorfizması olsun (@prop:pring-universal). O zaman
$$ \bar f \, \bar g = \overline{fg} = 0 . $$
$(R/(p))[x]$ halkası @prop:pring-degree gereğince bir tamlık bölgesidir, bu yüzden $\bar f = 0$ ya da $\bar g = 0$ olur. Yani $p$, $f$'nin bütün katsayılarını ya da $g$'nin bütün katsayılarını böler. Bu, $f$ ve $g$'nin ilkel olduğu varsayımıyla çelişir.
:::

::: lean thm:pring-gauss-lemma
:::

Bu ifadeye, sayı teorisindeki karesel kalanlar üzerine Gauss lemmasından ayırt etmek için **polinomlar için Gauss lemması** (Gauss's lemma for polynomials) denir. İspat, $R$ içindeki bölünebilirlik sorusunu, bir tamlık bölgesi üzerindeki polinom halkasında sıfır bölen olmaması olgusuna çevirir. @fig:pring-mod-p içindeki resim, ilkel olmayan iki polinom için bu adımı gösteriyor.

::: figure fig:pring-mod-p {fig=a4-pring-mod-p width=0.9}
İçeriği $6$ olan $(4x + 6)(3x + 3) = 12x^2 + 30x + 18$ çarpımı, onu bölen iki asalın modülünde okunmuş. Solda: $2$ modülünde birinci çarpan $0$, ikinci çarpan $x + 1$ olur. Sağda: $3$ modülünde birinci çarpan $x$, ikinci çarpan $0$ olur. Çarpımın bütün katsayılarını bölen her asal, çarpanlardan birinin bütün katsayılarını böler.
:::

Lemma, bir çarpımın içeriğini verir.

::: proposition prop:pring-content-product (Bir çarpımın içeriği)
$R[x]$ içindeki sıfırdan farklı $f$ ve $g$ için $\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$ olur.
:::

::: proof
$f = c f_1$ ve $g = d g_1$ yazalım. Burada $c = \operatorname{cont}(f)$, $d = \operatorname{cont}(g)$ ve $f_1$, $g_1$ ilkeldir. O zaman $fg = cd \, (f_1 g_1)$ olur ve $f_1 g_1$, @thm:pring-gauss-lemma gereğince ilkeldir. @prop:pring-content-primitive içindeki teklik gereğince $cd$, $fg$'nin bir içeriğidir.
:::

::: lean prop:pring-content-product
:::

::: example ex:pring-content-product (Tam sayılar üzerinde bir çarpımın içeriği)
$f = 4x + 6$ ve $g = 3x + 3$ olsun. O zaman $\operatorname{cont}(f) = 2$ ve $\operatorname{cont}(g) = 3$ olur ve $12x^2 + 30x + 18$ çarpımının içeriği $6$'dır. $f = 6x^2 + 10x + 15$ ve $g = 10x + 3$ için iki içerik de $1$'dir. Girişte bulunan $60x^3 + 118x^2 + 180x + 45$ çarpımının içeriği $1$ idi.
:::

## R üzerinde ve K üzerinde indirgenemezlik

Tam sayı katsayılı bir polinom, $\mathbb{Q}$ üzerinde çarpanlarında kesirler bulunacak biçimde çarpanlarına ayrılabilir. Örneğin
$$ 6x^2 + 5x + 1 = (x + \tfrac12)(6x + 2) . $$
$2$ çarpanını ikinci çarpandan birinciye taşıyın: iki çarpanın da katsayıları tam sayı olur, $6x^2 + 5x + 1 = (2x + 1)(3x + 1)$. Gauss lemması bu onarımın her zaman işe yaradığını söyler.

::: lemma lem:pring-divides-primitive (İlkel bir polinoma bölme)
$f$, $R[x]$ içinde ilkel olsun ve $g \in R[x]$ olsun. $f$, $K[x]$ içinde $g$'yi bölüyorsa, $f$ aynı zamanda $R[x]$ içinde de $g$'yi böler.
:::

::: proof
$g = 0$ ise $g = f \cdot 0$ olur. $g \neq 0$ olsun ve $h \in K[x]$ için $g = fh$ olsun. $c \in K$ ve $R[x]$ içinde ilkel $h_1$ için $h = c h_1$ yazalım (@prop:pring-content-fraction). O zaman $g = c \, (f h_1)$ olur ve $f h_1$, @thm:pring-gauss-lemma gereğince ilkeldir. Ayrıca ilkel $g_1$ için $g = \operatorname{cont}(g) g_1$ yazılır. @prop:pring-content-fraction içindeki teklik, $R$'nin bir tersinir elemanı $u$ için $c = u \operatorname{cont}(g)$ verir, yani $c \in R$ olur. O zaman $h = c h_1$, $R[x]$ içindedir.
:::

::: lean lem:pring-divides-primitive
:::

::: proposition prop:pring-irreducible-over-fraction-field (R üzerinde ve K üzerinde indirgenemez)
$f$, $R[x]$ içinde derecesi en az $1$ olan ilkel bir polinom olsun.

1. $K[x]$ içinde $f = GH$ ise ve $\deg G = m$, $\deg H = n$ ise, $R[x]$ içinde $\deg g = m$, $\deg h = n$ olacak biçimde $f = gh$ olur. Hatta bir $a \in K$ için $g = aG$ ve $h = a^{-1}H$ olur.
2. $f$, ancak ve ancak $K[x]$ içinde indirgenemez ise $R[x]$ içinde indirgenemezdir.
:::

::: proof
1. $a \in K$ ve $R[x]$ içinde ilkel $g$ için $G = a^{-1} g$ yazalım (@prop:pring-content-fraction). O zaman $g$, $K[x]$ içinde $f$'yi böler, bu yüzden @lem:pring-divides-primitive gereğince $h \in R[x]$ için $f = gh$ olur. $gh = (aG)h = f = GH$ olduğundan $h = a^{-1}H$ bulunur ve dereceler doğrudur.

2. $K[x]$ halkasının tersinir elemanları sıfırdan farklı sabitlerdir ve $R[x]$ halkasının tersinir elemanları $R$'nin tersinir elemanlarıdır (@prop:pring-units). $f$, $K[x]$ içinde indirgenemez olsun ve $R[x]$ içinde $f = gh$ olsun. $K[x]$ içinde çarpanlardan biri tersinirdir, yani derecesi $0$'dır; bu çarpan $g = b \in R$ olsun. O zaman $b$, $f$'nin her katsayısını böler. $f$ ilkel olduğundan $b$, $R$'nin tersinir elemanıdır. Böylece $f$, $R[x]$ içinde indirgenemezdir. Tersine, $f$, $K[x]$ içinde indirgenebilir olsun. $f$, $K[x]$'in tersinir elemanı olmadığından $\deg G, \deg H \geq 1$ olacak biçimde $f = GH$ yazılır. 1. madde, $R[x]$ içinde $\deg g, \deg h \geq 1$ olacak biçimde $f = gh$ verir. Çarpanların hiçbiri tersinir değildir, bu yüzden $f$, $R[x]$ içinde indirgenebilirdir.
:::

::: lean prop:pring-irreducible-over-fraction-field
:::

2\. maddede “ilkel” varsayımı gereklidir. $2x + 2$ polinomu derecesi $1$ olduğundan $\mathbb{Q}[x]$ içinde indirgenemezdir. $\mathbb{Z}[x]$ içinde ise $2 \cdot (x + 1)$ olur ve çarpanların hiçbiri tersinir değildir.

::: example ex:pring-gauss-tests (Tam sayılar üzerinde testler)
1. $x^3 - 3x + 1$, $\mathbb{Q}[x]$ içinde indirgenemez midir? $\mathbb{Q}$ üzerinde bir çarpanlara ayırmanın derecesi $1$ olan bir çarpanı, yani bir rasyonel kökü olurdu. 1. madde gereğince $\mathbb{Z}[x]$ içinde bir $bx + a$ çarpanı olurdu ve baş terimle sabit terimi karşılaştırmak $b = \pm 1$ ve $a = \pm 1$ verir. $\pm 1$ noktalarındaki değerler $-1$ ve $3$'tür, bu yüzden kök yoktur. Polinom $\mathbb{Q}$ üzerinde indirgenemezdir.
2. $x^4 + 1$ polinomunun rasyonel kökü yoktur. $\mathbb{Q}$ üzerinde ikinci dereceden iki polinomun çarpımı olabilir. 1. madde gereğince bunları $\mathbb{Z}[x]$ içinde monik alabiliriz: $(x^2 + ax + b)(x^2 + cx + d)$. O zaman $bd = 1$, $a + c = 0$ ve $b + d + ac = 0$ olur. Dolayısıyla $b = d = \pm 1$ ve $a^2 = \pm 2$ çıkar, bunun tam sayı çözümü yoktur. Yani $x^4 + 1$, $\mathbb{Q}$ üzerinde indirgenemezdir. @exr:pring-x4-plus-1 ara adımları tamamlar.
:::

Örnekteki 2. maddede yapılan arama, çarpanların katsayıları tam sayı olduğu için sonludur. $\mathbb{Q}$ üzerinde sonsuz sayıda aday olurdu. Bölüm 6 aynı fikir üzerine daha hızlı testler kurar.

::: check chk:pring-gauss-lemma
1. $(6x + 4)(15x^2 + 10)$ çarpımının içeriğini çarpımı açmadan bulun.
2. $\tfrac14(8x^2 + 2x - 3)$ ifadesini $\mathbb{Q}[x]$ içinde derecesi $1$ olan iki çarpana ayırın, sonra bu çarpanları yeniden ölçekleyerek $8x^2 + 2x - 3$ polinomunun $\mathbb{Z}[x]$ içinde bir çarpanlara ayrılışını elde edin.
3. $3x + 6$, $\mathbb{Z}[x]$ içinde indirgenemez midir? $\mathbb{Q}[x]$ içinde?
:::
