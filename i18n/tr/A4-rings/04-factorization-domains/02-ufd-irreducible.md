---
title: İndirgenemez ve asal elemanlar
source: content/A4-rings/04-factorization-domains/02-ufd-irreducible.md
source_hash: "fe6bdbf3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, asal sayıyı birbirine denk çıkan iki biçimde tanımlar. Bir $p$ asalının $\pm 1$ ve $\pm p$ dışında böleni yoktur ve Öklid lemması, $p \mid ab$ olduğunda $p \mid a$ ya da $p \mid b$ olduğunu söyler. Genel bir tamlık bölgesinde bu iki özellik birbirinden farklıdır ve her birinin ayrı bir adı vardır.

## İki tanım

::: definition def:ufd-irreducible (İndirgenemez eleman)
Bir $R$ tamlık bölgesinin bir $p$ elemanı sıfır değilse, tersinir değilse ve her $p = ab$ eşitliğinde $a$ ya da $b$ tersinirse, $p$'ye **indirgenemez eleman** (irreducible element) denir.
:::

::: lean def:ufd-irreducible
:::

::: definition def:ufd-prime (Asal eleman)
Bir $R$ tamlık bölgesinin bir $p$ elemanı sıfır değilse, tersinir değilse ve $p \mid ab$ olduğunda $p \mid a$ ya da $p \mid b$ oluyorsa, $p$'ye **asal eleman** (prime element) denir.
:::

::: lean def:ufd-prime
:::

Demek ki indirgenemez bir elemanın yalnızca $p = u \cdot (u^{-1}p)$ biçimindeki aşikâr çarpanlara ayrılışları vardır. $\mathbb{Z}$ içinde indirgenemez elemanlar, $p$ asalları için $\pm p$ sayılarıdır ve @thm:euclid-lemma gereğince bunlar aynı zamanda asal elemanlardır. $F[x]$ içinde indirgenemez elemanlar, A2'deki [[irreducible-polynomial|indirgenemez polinomlar]]dır ve @lem:minp-euclid bunların da asal olduğunu gösterir. İki özellik de ilişkili elemanlara geçer (@exr:ufd-associate-of-prime).

Asal elemanlar, Bölüm 2'deki asal ideallere karşılık gelir.

::: proposition prop:ufd-prime-ideal (Asal elemanlar ve asal idealler)
Bir $R$ tamlık bölgesinin sıfırdan farklı bir $p$ elemanı, ancak ve ancak $(p)$ esas ideali bir asal ideal ise asaldır.
:::

::: proof
@def:rquo-prime-ideal gereğince, $(p) \neq R$ ise ve $ab \in (p)$ olduğunda $a \in (p)$ ya da $b \in (p)$ ise $(p)$ asaldır. Şimdi $(p) \neq R$, $p$'nin tersinir olmadığı anlamına gelir ve $x \in (p)$, $p \mid x$ demektir. Böylece iki koşul aynı şeyi söyler.
:::

::: lean prop:ufd-prime-ideal
:::

::: proposition prop:ufd-prime-irreducible (Asal eleman indirgenemezdir)
Bir tamlık bölgesinde her asal eleman indirgenemezdir.
:::

::: proof
$p$ asal olsun ve $p = ab$ olsun. O zaman $p \mid ab$, dolayısıyla $p \mid a$ ya da $p \mid b$. Diyelim ki $p \mid a$, yani $a = pc$. O zaman $p = pcb$ olur ve $p \neq 0$ elemanını sadeleştirmek $cb = 1$ verir. Böylece $b$ tersinirdir. $p \mid b$ durumu da aynıdır.
:::

::: lean prop:ufd-prime-irreducible
:::

Bunun karşıtı doğru değildir. Karşı örneği norm yardımıyla buluruz.

## a + b√−5 sayılarının halkası

$R = \mathbb{Z}[\sqrt{-5}]$ içinde norm, $N(a + b\sqrt{-5}) = a^2 + 5b^2$ ile verilir. Norm çarpımsaldır ve tersinir elemanlar, yani normu 1 olan elemanlar, $1$ ve $-1$'dir (@prop:idom-units-norm). $x = yz$ ise $N(x) = N(y) N(z)$ olur, yani norm, $R$ içindeki bir çarpanlara ayrılışı bir pozitif tam sayının çarpanlara ayrılışına çevirir.

::: proposition prop:ufd-sqrt-minus-five (Z[√−5] içinde çarpanlara ayırma başarısız olur)
$\mathbb{Z}[\sqrt{-5}]$ içinde $2$, $3$, $1 + \sqrt{-5}$ ve $1 - \sqrt{-5}$ elemanları indirgenemezdir ve hiçbiri asal değildir. $6$ elemanının şu iki çarpanlara ayrılışı vardır:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) , $$
ve soldaki hiçbir çarpan, sağdaki bir çarpanın ilişkili elemanı değildir.
:::

::: proof
Dört elemanın normları 4, 9, 6 ve 6'dır. Hiçbir elemanın normu 2 ya da 3 değildir, çünkü $a^2 + 5b^2 \leq 3$ koşulu $b = 0$ olmasını gerektirir ve o zaman $a^2 \in \{2, 3\}$ denkleminin tam sayı çözümü yoktur (@fig:ufd-sqrt-minus-five).

Dört elemandan birinin, çarpanlarından hiçbiri tersinir olmayacak biçimde $yz$ olduğunu varsayalım. O zaman $N(y) > 1$ ve $N(z) > 1$ olur ve $N(y) N(z)$ sayısı 4, 9 ya da 6'dır. Dolayısıyla $N(y)$ ile $N(z)$'den biri 2 ya da 3'tür ve bu imkânsızdır. Böylece dördü de indirgenemezdir.

Şimdi $2$, $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ çarpımını böler. Ama $2$ çarpanların hiçbirini bölmez, çünkü $\tfrac12 (1 \pm \sqrt{-5})$, $R$ içinde değildir. Dolayısıyla $2$ asal değildir. Aynı biçimde $3$ çarpımı böler ama çarpanların hiçbirini bölmez. $1 \pm \sqrt{-5}$ de $2 \cdot 3$ çarpımını böler ama normlara göre ne $2$'yi ne $3$'ü böler: $6 \nmid 4$ ve $6 \nmid 9$. Son olarak, ilişkili elemanların normları aynıdır ve 4 ile 9 normları 6'dan farklıdır.
:::

::: lean prop:ufd-sqrt-minus-five
:::

::: figure fig:ufd-sqrt-minus-five {fig=a4-ufd-sqrt-minus-five width=0.85}
Düzlemde $\mathbb{Z}[\sqrt{-5}]$ kafesi; $a + b\sqrt{-5}$ noktası $(a, b\sqrt 5)$ konumundadır. Çemberlerin yarıçapı, $n = 1, \dots, 9$ normları için $\sqrt n$'dir. Düz çizgili çemberler kafesin noktalarını taşır, kesikli çemberler hiç nokta taşımaz. Norm 2 ve 3 çemberleri kesiklidir, bu yüzden normu 4, 6 ve 9 olan elemanlar ayrışamaz.
:::

Demek ki $\mathbb{Z}[\sqrt{-5}]$ içinde indirgenemez bir eleman asal olmak zorunda değildir ve indirgenemez elemanlara çarpanlara ayırma tek türlü değildir. Bölümün geri kalanı, bir tamlık bölgesinde bu iki sorunu da ortadan kaldıran koşulları bulur.

::: pitfall pit:ufd-norm-not-prime (Asal norm ve asal eleman)
$N(x)$ bir asal sayı ise $x$ indirgenemezdir, çünkü has bir çarpanın normu $N(x)$'in has bir çarpanı olurdu. Bunun karşıtı yanlıştır: $3$, $\mathbb{Z}[\sqrt{-5}]$ içinde normu 9 olan indirgenemez bir elemandır ve $\mathbb{Z}[i]$ içinde de asal eleman olan $3$'ün normu 9'dur.
:::

::: check chk:ufd-irreducible
1. $5$, $\mathbb{Z}[i]$ içinde indirgenemez mi? $1 + 2i$ indirgenemez mi?
2. $\sqrt{-5}$ elemanının $\mathbb{Z}[\sqrt{-5}]$ içinde hem indirgenemez hem asal olduğunu gösterin. İpucu: $\mathbb{Z}[\sqrt{-5}]/(\sqrt{-5})$ halkasını hesaplayın.
3. $x$, $\mathbb{Z}[x]$ içinde indirgenemez mi? $2x$ indirgenemez mi?
4. $\mathbb{Z}[\sqrt{-5}]$ içinde normu 9 olan bütün elemanları bulun. Bunlardan hangileri $3$'ün ilişkili elemanıdır? $9$ için $3 \cdot 3$ dışında bir çarpanlara ayrılış bulun.
:::
