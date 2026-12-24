---
title: "İlkenin geçersiz olduğu yer"
source: content/T5-local-fields/12-hasse-minkowski/07-lhmk-failure.md
source_hash: "88b331a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuadratik formlar için bütün yerlerdeki sıfırlar rasyonel bir sıfır verir. Bu, başka denklemler için doğru mudur? Daha yüksek bir derecede bu doğru olmayabilir. İlk örneği 1940'ta Lind ve 1942'de Reichardt buldu.

::: theorem thm:lhmk-lind-reichardt (Lind ve Reichardt) {lean="none: the proof is long and is left to a later pass"}
Şu denklemin
$$ 2y^2 = x^4 - 17z^4 $$ {#eq:lhmk-lind}
$\mathbb{R}$'de ve her $p$ asalı için $\mathbb{Q}_p$'de $(0, 0, 0)$'dan farklı bir çözümü vardır. $\mathbb{Q}$'da böyle hiçbir çözümü yoktur.
:::

@eq:lhmk-lind denklemine **Lind-Reichardt denklemi** (equation of Lind and Reichardt) diyoruz. $(x, y, z)$ bir çözümse $(\lambda x, \lambda^2y, \lambda z)$ de bir çözümdür.

::: proof
*Rasyonel çözüm yoktur.* Bir tane olduğunu varsayın. Onu, $x$ ve $z$ ortak çarpanı olmayan tam sayılar olacak biçimde ölçekliyoruz. Bu olanaklıdır, çünkü $x = z = 0$, $y = 0$ verirdi. O zaman $2y^2$ bir tam sayıdır, dolayısıyla $y$ bir tam sayıdır. $y = 0$ ise $17$, $\mathbb{Q}$'da bir dördüncü kuvvettir ve bu yanlıştır. Demek ki $y > 0$ alabiliriz.

Önce, $17$, $y$'yi bölmez. Gerçekten $17 \mid y$ ise $17 \mid x$'tir, dolayısıyla $17^2$, $17z^4$'ü böler ve $17 \mid z$'dir, bu ise bir çelişkidir. Şimdi $p$, tek sayı olan ve $y$'yi bölen bir asal olsun. O zaman $x^4 \equiv 17z^4 \pmod p$'dir. $p \mid z$ ise $p \mid x$'tir ve bu olanaksızdır. Demek ki $17$, $p$ modülünde bir karedir. $17 \equiv 1 \pmod 4$ olduğundan, karşılıklılık yasası gereğince $p$, $17$ modülünde bir karedir. $2 \equiv 6^2$ sayısı da $17$ modülünde bir karedir. Demek ki $y$, $17$ modülünde karelerin bir çarpımıdır ve $17 \nmid w$ ile $y \equiv w^2 \pmod{17}$'dir. O zaman @eq:lhmk-lind şunu verir:
$$ 2w^4 \equiv x^4 \pmod{17} . $$
Demek ki $2$, $17$ modülünde bir dördüncü kuvvettir. Ama $17$ modülünde sıfırdan farklı dördüncü kuvvetler $1$, $4$, $13$ ve $16$'dır. Bu bir çelişkidir.

*Bütün yerlerde çözümler.* Her yerde, bir koordinatı $0$ olan bir çözüm ya da $p$ modülünde, $(0, 0, 0)$'dan farklı bir pürüzsüz sıfır veriyoruz. İkinci tür, @prop:lhen-smooth gereğince $\mathbb{Z}_p$'ye yükseltilir.

- *$\mathbb{R}$, $p = 17$ ve $p \equiv \pm 1 \pmod 8$.* Burada $2$ bir karedir, $2 = c^2$, ve $(c, c, 0)$ bir çözümdür: $2c^2 = c^4$.
- *$p = 2$.* $17 \equiv 1 \pmod 8$ olduğundan $u^2 = 17$ olan bir $u \in \mathbb{Z}_2$ vardır. $3 + 8k$ ya da $5 + 8k$'nin karesi $16$ modülünde $9$'dur. Demek ki $u \equiv \pm 1 \pmod 8$'dir ve işareti $u \equiv 1$ olacak biçimde seçiyoruz. O zaman $c \in \mathbb{Z}_2$ ile $u = c^2$ ve $17 = c^4$'tür. Çözüm $(c, 0, 1)$'dir.
- *$p \equiv 5 \pmod 8$.* $\mathbb{F}_p^\times$ grubu devirlidir ve mertebesi $4$'e bölünür, $8$'e bölünmez. Demek ki $-1$ bir karedir ve bir dördüncü kuvvet değildir, $2$ ise bir kare değildir. $17$, $p$ modülünde bir kare değilse $-17 \cdot 2$ bir karedir ve $2y^2 = -17$'nin $\mathbb{Z}_p$'de bir çözümü vardır. Bu, $(0, y, 1)$'i verir. $17$ bir kareyse ya $17$ ya da $-17$, $p$ modülünde bir dördüncü kuvvettir, çünkü dördüncü kuvvetlerin karelerdeki indeksi $2$'dir. $17 \equiv c^4$ ise Hensel lemması gereğince $17$, $\mathbb{Z}_p$'de bir dördüncü kuvvettir ve $y = 0$ alıyoruz. $-17 \equiv c^4$ ise $c^4 - 17 \equiv 2c^4$'tür, dolayısıyla $(c, c^2, 1)$, $p$ modülünde bir sıfırdır. Pürüzsüzdür, çünkü $4y = 4c^2$ türevi $0$ değildir.
- *$p \equiv 3 \pmod 8$.* @prop:lqfm-finite gereğince $2Y^2 = X^2 - 17Z^2$ koniğinin $\mathbb{F}_p$ üzerinde bir $(X, Y, Z) \neq 0$ sıfırı vardır. $X$ ve $Z$'nin işaretlerini değiştirebiliriz. $-1$, $p$ modülünde bir kare olmadığından $X$ ve $-X$'ten biri bir $x^2$ karesidir, $Z$ ve $-Z$'den biri de bir $z^2$ karesidir. Demek ki $(x, Y, z)$, $p$ modülünde @eq:lhmk-lind denkleminin bir sıfırıdır. Türevler, işaret farkıyla, $4Y$, $4x^3$ ve $68z^3$'tür ve $p$, $68$'i bölmez. Demek ki sıfır pürüzsüzdür ve yükseltilir.
:::

@fig:lhmk-lind-reichardt eğriyi ve yerleri gösterir. Sonraki örnek, bazı küçük asallar için bir çözüm verir.

::: figure fig:lhmk-lind-reichardt {fig=t5-lhmk-lind-reichardt width=0.95}
$\mathbb{R}$ üzerinde $2y^2 = x^4 - 17$ eğrisi ve bazı asallar için $\mathbb{Q}_p$'de bir çözüm olmasının nedeni. Her yerel cismin bir çözümü vardır ve türler farklıdır. Eğrinin üzerinde hiçbir rasyonel nokta yoktur.
:::

::: example ex:lhmk-lind-local (Birkaç yer)
- $p = 3$: burada $17 \equiv 2$'dir ve $(1, 1, 1)$, $3$ modülünde bir sıfırdır, çünkü $1 - 17 = -16 \equiv 2$'dir.
- $p = 5$: $17 \equiv 2$ bir kare değildir ve $2y^2 = -17$'nin $y \equiv 2 \pmod 5$ çözümü vardır, çünkü $8 \equiv -17 \equiv 3$'tür.
- $p = 13$: $17 \equiv 4$ bir karedir ve $-17 \equiv 9 \equiv 4^4$'tür. Demek ki $(4, 16, 1)$, $13$ modülünde bir sıfırdır: $2 \cdot 256 = 512 \equiv 5$ ve $256 - 17 = 239 \equiv 5$.
- $p = 17$: $2 \equiv 6^2$'dir ve $2$'nin $\mathbb{Z}_{17}$'deki bir $c \equiv 6$ karekökü $(c, c, 0)$'ı verir.
:::

Yanlış giden nedir? $X = x^2$ ve $Z = z^2$ koyun. $2Y^2 = X^2 - 17Z^2$ koniğinin rasyonel noktaları vardır, örneğin $(X, Y, Z) = (5, 2, 1)$, çünkü $25 - 17 = 8$'dir. Demek ki sonsuz sayıda noktası vardır. @eq:lhmk-lind denkleminin bir çözümü, $XZ$'nin bir kare olduğu bir nokta ister. Her yerde bazı noktalar bu özelliği taşır. Ama her rasyonel nokta için karşılıklılık yasası bir yerde hayır der. Engel yine bir çarpım formülüdür, ama gizlidir ve hiçbir yer onu tek başına göstermez.

Kübik denklemler için de ilke geçersiz olabilir. Selmer 1951'de şu denklemin
$$ 3x^3 + 4y^3 + 5z^3 = 0 $$ {#eq:lhmk-selmer}
$\mathbb{R}$ üzerinde ve her $\mathbb{Q}_p$ üzerinde bir sıfırı olduğunu, $\mathbb{Q}$ üzerinde ise hiç olmadığını ispatladı [@selmer1951]. İspat, kübik cisimlerin aritmetiğini gerektirir. İki örnekte de denklem, cinsi $1$ olan bir eğriyi betimler ve T4, böyle eğriler için ilkenin geçersizliğini inceler.

::: pitfall pit:lhmk-one-prime (Birden çok asala bakın)
Bir denklemin hiçbir rasyonel çözümü yoksa bir denklikle yapılan bir ispat var olmayabilir. @eq:lhmk-lind için hiçbir $m$ modülü işe yaramaz. Yerel çözümler, $m$ modülünde öyle bir çözüm verir ki her $p \mid m$ asalı için $x$, $y$ ve $z$'nin en az biri $p$'ye bölünmez. Demek ki iyi bir modül için daha uzun bir arama yardımcı olmaz. Yukarıdaki ispat, bilinmeyen bir $y$ sayısının bilinmeyen bir asal bölenini, sonra da karşılıklılık yasasını kullanır.
:::

::: check chk:lhmk-failure
1. İspatın birinci kısmı $2$'nin $17$ modülünde bir kare olduğunu nerede, bir dördüncü kuvvet olmadığını nerede kullanır?
2. $7$ modülünde ve $11$ modülünde, @eq:lhmk-lind denkleminin $x$, $y$, $z$'nin en az biri $0$ olmayan bir çözümünü bulun.
3. $2y^2 = x^4 - 17$ denkleminin $x \in \mathbb{Z}_{17}$ ve $y \in \mathbb{Z}_{17}$ olan bir çözümü var mıdır?
:::
