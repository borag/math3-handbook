---
title: Tamlık bölgeleri
source: content/A4-rings/03-domains-fractions/01-idom-domains.md
source_hash: "4a2ab58c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ içinde $3a = 3b$ ise $a = b$ olur: $3$ çarpanını sadeleştirebiliriz. $\mathbb{Z}/6$ içinde sadeleştiremeyiz, çünkü $3 \cdot 1 = 3 \cdot 3 = 3 \cdot 5 = 3$. Bunun nedeni sıfır bölendir: $\mathbb{Z}/6$ içinde $3 \cdot 2 = 0$. Bu kısım, sadeleştirmenin geçerli olduğu halkaları adlandırır.

## Tamlık bölgeleri

::: definition def:idom-domain (Tamlık bölgesi)
$1 \neq 0$ olan ve sıfır böleni olmayan bir $R$ değişmeli halkasına **tamlık bölgesi** (integral domain) denir. Yani $R$ içindeki her $a$ ve $b$ için $ab = 0$ ise $a = 0$ ya da $b = 0$ olur.
:::

::: lean def:idom-domain
:::

Bölüm 2'deki gibi, kısaca yalnızca bölge de denir. $1 \neq 0$ koşulu sıfır halkasını dışarıda bırakır, tıpkı $1$ sayısının asal olmaması gibi. @thm:rquo-prime-maximal gereğince bir değişmeli halka $R$ ancak ve ancak $(0)$ ideali bir [[prime-ideal|asal ideal]] ise tamlık bölgesidir.

::: example ex:idom-domains (Tamlık bölgeleri ve tamlık bölgesi olmayan halkalar)
1. $\mathbb{Z}$ halkası bir tamlık bölgesidir: sıfırdan farklı iki tam sayının çarpımı sıfırdan farklıdır.
2. Her $F$ cismi bir tamlık bölgesidir. $ab = 0$ ve $a \neq 0$ ise $b = a^{-1}ab = a^{-1}0 = 0$ olur.
3. Bir tamlık bölgesinin her alt halkası bir tamlık bölgesidir. Alt halkanın bir sıfır böleni, daha büyük halkanın da bir sıfır böleni olurdu. Dolayısıyla bir cismin her alt halkası bir tamlık bölgesidir. Örneğin $\mathbb{C}$ içindeki $\mathbb{Z}[i]$ ve $\mathbb{R}$ içindeki $\mathbb{Z}[\sqrt 2]$ böyledir.
4. $\mathbb{Z}/6$ halkası bir tamlık bölgesi değildir, çünkü $2 \cdot 3 = 0$. $\mathbb{Z} \times \mathbb{Z}$ halkası bir tamlık bölgesi değildir, çünkü $(1, 0)(0, 1) = (0, 0)$.
5. Sürekli fonksiyonların $C[0, 1]$ halkası bir tamlık bölgesi değildir. $f$, $[0, \tfrac12]$ üzerinde $0$ olsun, $g$ de $[\tfrac12, 1]$ üzerinde $0$ olsun ve $f(1) = g(0) = 1$ olsun. İkisi de parçalı doğrusaldır. O zaman $fg = 0$ olur.
6. $M_2(\mathbb{R})$ matris halkası bir tamlık bölgesi değildir. Değişmeli değildir ve $E_{12}E_{12} = 0$ gibi sıfır bölenleri vardır.
:::

Polinom halkaları geniş bir tamlık bölgeleri ailesi verir. $R$ bir tamlık bölgesi olsun ve $R[x]$ içinde $f = a_m x^m + \dots + a_0$ ile $g = b_n x^n + \dots + b_0$ sıfırdan farklı polinomlar olsun, $a_m \neq 0$ ve $b_n \neq 0$ olsun. $fg$ çarpımının en yüksek dereceli terimi $a_m b_n x^{m + n}$'dir ve $a_m b_n \neq 0$'dır. Böylece $fg \neq 0$ olur ve
$$ \deg(fg) = \deg f + \deg g . $$
Yani $R$ bir tamlık bölgesi ise $R[x]$ de bir tamlık bölgesidir. Özellikle $\mathbb{Z}[x]$ ve bir $F$ cismi için $F[x]$ tamlık bölgesidir. Sıfır bölenleri olan bir halka üzerinde derece kuralı bozulur: $(\mathbb{Z}/4)[x]$ içinde $(2x + 1)^2 = 4x^2 + 4x + 1 = 1$.

## Sadeleştirme

::: proposition prop:idom-cancellation (Sadeleştirme)
$R$, $1 \neq 0$ olan bir değişmeli halka olsun. O zaman $R$ ancak ve ancak $R$ içinde sadeleştirme geçerliyse bir tamlık bölgesidir: $c \neq 0$ olan her $a$, $b$ ve $c$ için $ac = bc$ ise $a = b$.
:::

::: proof
$R$ bir tamlık bölgesi olsun ve $c \neq 0$ için $ac = bc$ olsun. O zaman $(a - b)c = 0$ olur, dolayısıyla $a - b = 0$ ve $a = b$. Tersine, sadeleştirme geçerli olsun ve $a \neq 0$ için $ab = 0$ olsun. O zaman $ba = 0 \cdot a$ olur ve $a$'nın sadeleştirilmesi $b = 0$ verir.
:::

::: lean prop:idom-cancellation
:::

Başka bir deyişle $R$, ancak ve ancak her $c \neq 0$ için $R$'den $R$'ye giden $x \mapsto cx$ dönüşümü birebir ise bir tamlık bölgesidir. @fig:idom-cancellation içindeki resim bu dönüşümü $c = 3$ için $\mathbb{Z}/6$ ve $\mathbb{Z}/7$ içinde gösterir.

::: figure fig:idom-cancellation {fig=a4-idom-cancellation width=0.85}
Üst satırdan alt satıra giden $x \mapsto 3x$ dönüşümü. Solda: $\mathbb{Z}/6$ içinde dönüşüm üçe birdir. $1$, $3$ ve $5$'ten çıkan oklar hep $3$'te biter, bu yüzden $3$ çarpanı sadeleştirilemez ve alttaki dört elemana ok gelmez. Sağda: $\mathbb{Z}/7$ içinde dönüşüm bir permütasyondur.
:::

::: proposition prop:idom-zn-domain (Z/n ne zaman tamlık bölgesidir)
$n \geq 2$ olsun. $\mathbb{Z}/n$ halkası ancak ve ancak $n$ asal ise bir tamlık bölgesidir.
:::

::: proof
$1 < a, b < n$ için $n = ab$ ise $\mathbb{Z}/n$ içinde $a \neq 0$ ve $b \neq 0$ olur ama $ab = 0$'dır. Dolayısıyla $\mathbb{Z}/n$ bir tamlık bölgesi değildir. $n = p$ asal olsun ve $\mathbb{Z}/p$ içinde $ab = 0$ olsun. O zaman $p$, $ab$ tam sayısını böler, dolayısıyla Öklid lemması (@thm:euclid-lemma) gereğince $p$, $a$'yı ya da $b$'yi böler. Yani $\mathbb{Z}/p$ içinde $a = 0$ ya da $b = 0$ olur.
:::

::: lean prop:idom-zn-domain
:::

Bölüm 2 daha fazlasını ispatladı: $\mathbb{Z}/p$ bir cisimdir (@cor:rquo-zn-field). Sıradaki teorem bunun neden böyle olması gerektiğini açıklar. Sonlu bir tamlık bölgesinde tersi olmayan elemanlara yer yoktur.

::: theorem thm:idom-finite-domain-field (Sonlu bir tamlık bölgesi bir cisimdir)
Her sonlu tamlık bölgesi bir cisimdir.
:::

::: proof
$R$ sonlu bir tamlık bölgesi olsun ve $R$ içinde $a \neq 0$ olsun. $R$'den $R$'ye giden $x \mapsto ax$ dönüşümü @prop:idom-cancellation gereğince birebirdir. Sonlu bir kümeden kendisine giden birebir bir dönüşüm örtendir. Dolayısıyla $ax = 1$ olan bir $x$ vardır ve $R$ değişmeli olduğu için $xa = 1$ de olur. Böylece sıfırdan farklı her eleman tersinirdir ve $R$ bir cisimdir.
:::

::: lean thm:idom-finite-domain-field
:::

Bu, Bölüm 1'deki @exr:rng-finite-domain alıştırmasıdır. İspat tersi bulmaz: yalnızca tersin var olduğunu gösterir. @fig:idom-cancellation içindeki $x \mapsto 3x$ dönüşümü $\mathbb{Z}/7$ içinde $x = 5$ için $1$'e ulaşır, yani $3^{-1} = 5$. “Sonlu” sözcüğü gereklidir: $\mathbb{Z}$ ve $F[x]$ cisim olmayan sonsuz tamlık bölgeleridir.

::: example ex:idom-finite-domains (Sonlu tamlık bölgeleri)
1. Bir cismin her sonlu alt halkası bir cisimdir. Örneğin $1 + 1 = 0$ olan bir cisimde $\alpha^2 = \alpha + 1$ olmak üzere $\{0, 1, \alpha, 1 + \alpha\}$ kümesi toplama ve çarpma altında kapalıdır, dolayısıyla dört elemanlı bir cisimdir: @ex:rquo-f4 içindeki $\mathbb{F}_4$ cismi.
2. $P$, sonlu bir $R$ değişmeli halkasının bir asal ideali olsun. O zaman @thm:rquo-prime-maximal gereğince $R/P$ sonlu bir tamlık bölgesidir, dolayısıyla bir cisimdir ve $P$ maksimaldir. Yani sonlu bir değişmeli halkada asal idealler ile maksimal idealler aynıdır.
3. $\mathbb{Z}[i]/(3)$ halkasının $9$ elemanı vardır. Bölüm 2 onu $\mathbb{F}_9$ cismiyle özdeşleştirdi (@ex:rquo-f9). Sıfır böleni olmadığını bildiğimizde, @thm:idom-finite-domain-field bunun bir cisim olduğunun ikinci bir ispatını verir.
:::

## Polinomların kökleri

Bir tamlık bölgesinde bir polinomun, derecesinden fazla kökü olmaz. Başka halkalarda olabilir: $\mathbb{Z}/8$ içinde $x^2 - 1$ polinomunun $1, 3, 5, 7$ olmak üzere dört kökü vardır, çünkü $3^2 = 9$, $5^2 = 25$ ve $7^2 = 49$ sayılarının hepsi $8$ modülünde $1$'dir.

::: proposition prop:idom-roots (Bir tamlık bölgesindeki kökler)
$R$ bir tamlık bölgesi olsun ve $f \in R[x]$, derecesi $n$ olan sıfırdan farklı bir polinom olsun. O zaman $f$'nin $R$ içinde en çok $n$ kökü vardır.
:::

::: proof
Önce, $R$ içindeki her $r$ için $R[x]$ içinde $f(x) = (x - r)q(x) + f(r)$ olan bir $q$ vardır. Gerçekten de $f(x) - f(r)$, $a_k(x^k - r^k)$ terimlerinin toplamıdır ve $x^k - r^k = (x - r)(x^{k-1} + x^{k-2}r + \dots + r^{k-1})$. İddiayı $n$ üzerinden tümevarımla ispatlayalım. $n = 0$ için $f$ sıfırdan farklı bir sabittir ve kökü yoktur. $n \geq 1$ olsun ve $r$ bir kök olsun. O zaman $f = (x - r)q$ olur ve derece kuralı gereğince $\deg q = n - 1$'dir. $s \neq r$ başka bir kök ise $(s - r)q(s) = 0$ ve $s - r \neq 0$ olduğundan $q(s) = 0$ olur. Tümevarımla $q$'nun en çok $n - 1$ kökü vardır, dolayısıyla $f$'nin en çok $n$ kökü vardır.
:::

::: lean prop:idom-roots
:::

@sec:idom-frobenius bunu, Frobenius dönüşümünün sabit bıraktığı elemanları bulmak için kullanır.

::: check chk:idom-domains
1. Şu halkalardan hangileri tamlık bölgesidir: $\mathbb{Z}/9$, $\mathbb{Z}/11$, $\mathbb{Z}[x]/(x^2)$ ve $\mathbb{Q} \times \mathbb{Q}$?
2. $\mathbb{Z}/12$ içinde $ac = bc$ ve $a \neq b$ olan $a$, $b$ ve $c \neq 0$ bulun.
3. $x \mapsto 4x$ dönüşümünü kullanarak $\mathbb{Z}/11$ içinde $4$'ün tersini bulun.
4. $x^2 + x$ polinomunun $\mathbb{Z}/6$ içindeki köklerini bulun. Bu, @prop:idom-roots ile neden çelişmez?
:::
