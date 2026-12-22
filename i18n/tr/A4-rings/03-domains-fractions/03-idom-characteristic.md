---
title: Karakteristik
source: content/A4-rings/03-domains-fractions/03-idom-characteristic.md
source_hash: "1a6e8ebe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, bir cismin [[characteristic|karakteristiğini]], $m \cdot 1 = 0$ olacak şekildeki en küçük pozitif $m$ olarak, böyle bir $m$ yoksa $0$ olarak tanımladı (@def:fld-characteristic). Bu sayının $0$ ya da bir asal sayı olduğunu ispatladı (@prop:fld-char-prime). Aynı tanım her halka için işe yarar. Bu kısım, karakteristiğe $\mathbb{Z}$'den gelen homomorfizma üzerinden bakar ve tamlık bölgelerinin burada cisimler gibi davrandığını gösterir.

## Z'den gelen homomorfizma

$R$ bir halka olsun. @prop:rng-from-z gereğince tek bir $\chi : \mathbb{Z} \to R$ halka homomorfizması vardır ve bu homomorfizma $m$'yi $m \cdot 1$'e gönderir. Çekirdeği $\mathbb{Z}$'nin bir idealidir, bu yüzden @thm:rng-ideals-of-z gereğince tek bir $n \geq 0$ tam sayısı için $n\mathbb{Z}$'dir. $n > 0$ için $n$, $n \cdot 1 = 0$ olan en küçük pozitif tam sayıdır. $n = 0$ için $1$'in hiçbir pozitif katı $0$ değildir. Demek ki $n$, $R$'nin karakteristiğidir ve $n = \operatorname{char} R$ yazarız:
$$ \ker(\chi : \mathbb{Z} \to R) = (\operatorname{char} R) . $$
Birinci izomorfizma teoremi (@thm:rquo-first-isomorphism) gereğince, $\chi$'nin görüntüsü $R$'nin $\mathbb{Z}/n$ ile izomorf bir alt halkasıdır. $n = 0$ için bu, $\mathbb{Z}$'nin bir kopyasıdır. $R$'nin her alt halkası $1$'i ve dolayısıyla $m \cdot 1$ katlarının hepsini içerir. Demek ki $\chi$'nin görüntüsü, $R$'nin en küçük alt halkasıdır.

$\operatorname{char} R = n$ ise $R$'nin her $a$ elemanı için $n \cdot a = 0$ olur, çünkü $n \cdot a = (n \cdot 1)a = 0 \cdot a = 0$.

::: example ex:idom-characteristics (Karakteristikler)
1. $n \geq 2$ için $\operatorname{char} \mathbb{Z}/n = n$ olur ve $\mathbb{Z}$'nin görüntüsü bütün halkadır.
2. $\operatorname{char} \mathbb{Z} = \operatorname{char} \mathbb{Q} = \operatorname{char} \mathbb{R} = \operatorname{char} \mathbb{C} = 0$ ve $\operatorname{char} \mathbb{Z}[\sqrt d] = 0$.
3. $\mathbb{F}_p[x]$ sonsuz olduğu hâlde $\operatorname{char} \mathbb{F}_p[x] = p$. $\mathbb{Z}$'nin görüntüsü sabit polinomların kümesidir.
4. $\mathbb{F}_3$ içinde $3 \cdot 1 = 0$ olduğundan ve $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$, $\mathbb{F}_3$'ü içerdiğinden $\operatorname{char} \mathbb{F}_9 = 3$.
5. Sıfır halkasının karakteristiği $1$'dir.
6. $\operatorname{char} M_n(\mathbb{Z}/6) = 6$ ve $\operatorname{char}(\mathbb{Z} \times \mathbb{Z}/2) = 0$.
:::

@fig:idom-characteristic içindeki resim üç halkada $1$'in katlarını gösterir. $\mathbb{Z}/6$ içinde altı adım sonra, $\mathbb{F}_7$ içinde yedi adım sonra $0$'a geri dönerler. $\mathbb{Q}$ içinde ise hiç geri dönmezler.

::: figure fig:idom-characteristic {fig=a4-idom-characteristic width=0.9}
$m = 0, 1, 2, \dots$ için $m \cdot 1$ katları, her ok bir $+1$ adımıdır. Solda: $\mathbb{Z}/6$ içinde altı adım sonra kapanırlar. İki boş nokta $2 \cdot 1$ ve $3 \cdot 1$'dir ve çarpımları $6 \cdot 1 = 0$'dır. Ortada: $\mathbb{F}_7$ içinde yedi adım sonra kapanırlar. Sağda: $\mathbb{Q}$ içinde hiç kapanmazlar.
:::

## Bir tamlık bölgesinin karakteristiği

@fig:idom-characteristic içindeki resmin sol paneli, $6$'nın neden bir tamlık bölgesinin karakteristiği olamayacağını gösterir. $2 \cdot 1$ ve $3 \cdot 1$ elemanları sıfırdan farklıdır ama çarpımları $6 \cdot 1 = 0$'dır.

::: theorem thm:idom-characteristic (Bir tamlık bölgesinin karakteristiği)
Bir tamlık bölgesinin karakteristiği $0$ ya da bir asal sayıdır.
:::

::: proof
$R$, $n = \operatorname{char} R > 0$ olan bir tamlık bölgesi olsun. $R$ içinde $1 \neq 0$ olduğundan $n \neq 1$ olur. $1 \leq a, b \leq n$ olan $a$, $b$ tam sayıları için $n = ab$ olsun. O zaman $(a \cdot 1)(b \cdot 1) = (ab) \cdot 1 = 0$ olur, bu yüzden $a \cdot 1 = 0$ ya da $b \cdot 1 = 0$ olur. $n$'nin seçimi gereğince bu, $a = n$ ya da $b = n$ demektir. Yani $n$'nin $1$ ve $n$ dışında böleni yoktur ve $n$ asaldır.
:::

::: lean thm:idom-characteristic
:::

İkinci bir ispat $\chi$'nin görüntüsünü kullanır. Görüntü, $R$ tamlık bölgesinin bir alt halkasıdır, bu yüzden bir tamlık bölgesidir ve $\mathbb{Z}/n$ ile izomorftur. O zaman @thm:rquo-prime-maximal gereğince $(n)$, $\mathbb{Z}$'nin bir asal idealidir, bu yüzden $n = 0$ ya da $n$ asaldır. A2'nin cisimler için verdiği ispat, birinci ispattır. O ispat tersleri yalnızca bir cismin sıfır böleni olmadığını göstermek için kullanır.

Teorem, $\mathbb{Z}/6$'nın gösterdiği gibi, sıfır bölenleri olan halkalar için geçerli değildir. Karşıtı da geçerli değildir: $\mathbb{Z}/5 \times \mathbb{Z}/5$ halkasının karakteristiği $5$ asalıdır ama $(1, 0)(0, 1) = (0, 0)$.

::: pitfall pit:idom-char-not-size (Karakteristik elemanları saymaz)
Karakteristiği $p$ olan bir tamlık bölgesinin sonlu olması gerekmez, $\mathbb{F}_p[x]$ bunu gösterir. Sonlu bir halkanın karakteristiği ise pozitiftir: sonsuz $\mathbb{Z}$ halkasından sonlu bir halkaya giden $\chi$ dönüşümü birebir olamaz.
:::

## Asal cisim

$R$, karakteristiği $p > 0$ olan bir tamlık bölgesi olsun. $\chi$'nin görüntüsü, $R$'nin içinde $\mathbb{Z}/p = \mathbb{F}_p$'nin bir kopyasıdır ve bir cisimdir. Demek ki karakteristiği $p$ olan her tamlık bölgesi $\mathbb{F}_p$ cismini içerir. $R$'nin her $a$ elemanı $p \cdot a = 0$ koşulunu sağlar ve $R$, skaler çarpma olarak $(m \cdot 1)a$ çarpımıyla $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. A2, sonlu bir cismin elemanlarını bu yolla saymıştı (@prop:fld-finite-field-size).

::: corollary cor:idom-finite-domain-size (Sonlu bir tamlık bölgesinin büyüklüğü)
Sonlu bir $R$ tamlık bölgesi, bir $p$ asalı için karakteristiği $p$ olan bir cisimdir ve bir $k \geq 1$ için $\lvert R \rvert = p^k$ olur.
:::

::: proof
@thm:idom-finite-domain-field gereğince $R$ bir cisimdir. @pit:idom-char-not-size gereğince karakteristiği pozitiftir, bu yüzden @thm:idom-characteristic gereğince bir $p$ asalıdır. $\mathbb{F}_p$ üzerinde $k$ boyutlu bir vektör uzayı olarak $R$'nin $p^k$ elemanı vardır.
:::

::: lean cor:idom-finite-domain-size
:::

Yani $6$ ya da $10$ elemanlı bir tamlık bölgesi yoktur. A2, bir $F$ cisminin en küçük alt cismine [[prime-field|asal cisim]] der (@def:fld-prime-field). Karakteristik $p$ ise bu $\mathbb{F}_p$, karakteristik $0$ ise $\mathbb{Q}$'dur. Karakteristiği $0$ olan bir $R$ tamlık bölgesi $\mathbb{Z}$'nin bir kopyasını içerir ama $\mathbb{Q}$'yu içermesi gerekmez: $\mathbb{Z}$ bir örnektir. @sec:idom-universal, böyle bir $R$'nin kesirler cisminin $\mathbb{Q}$'yu içerdiğini gösterir.

::: check chk:idom-characteristic
1. $\mathbb{Z}/3 \times \mathbb{Z}/3$, $\mathbb{Z}/2 \times \mathbb{Z}/3$ ve $\mathbb{Z}[i]/(3)$ halkalarının karakteristiğini bulun.
2. $R$, karakteristiği $10$ olan bir halka olsun. $R$ bir tamlık bölgesi midir? $R$'nin $a$ elemanı için $25 \cdot a$ nedir?
3. $15$ elemanlı bir tamlık bölgesi var mıdır? Ya $49$ elemanlı bir tamlık bölgesi?
:::
