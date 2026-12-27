---
title: "Düzenli asallar"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/05-cyfd-regular.md
source_hash: "ceabe2ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1847 ispatında, $p$-inci kuvveti esas olan bir $\mathfrak{a}$ idealimiz vardır ve $\mathfrak{a}$'nın kendisinin esas olmasını isteriz. Bu kısımda bunun her zaman doğru olduğu asallara bir ad veriyoruz. Sonra ilk örneklere ve ünlü $\mathbb{Q}(\zeta_{23})$ cismine bakıyoruz.

## Tanım

İki idealden biri, ötekinin cismin sıfırdan farklı bir elemanıyla çarpımı ise iki ideal aynı sınıftadır. $\mathfrak{a}$'nın sınıfı $[\mathfrak{a}]$'dır ve esas idealler ideal sınıf grubunun $1$ sınıfını oluşturur.

::: definition def:cyfd-regular (Düzenli asal)
Tek sayı olan bir $p$ asalı için, $\mathbb{Q}(\zeta_p)$'nin ideal sınıf grubunun mertebesi $p$ olan bir elemanı yoksa $p$'ye **düzenli asal** (regular prime) denir. Aksi hâlde düzensiz bir asaldır.
:::

::: lean def:cyfd-regular
:::

::: lemma lem:cyfd-regular
$p$ düzenli olsun ve $\mathfrak{a}$, $\mathbb{Z}[\zeta]$'nın, $\mathfrak{a}^p$ esas olacak biçimde sıfırdan farklı bir ideali olsun. O zaman $\mathfrak{a}$ esastır.
:::

::: proof
$[\mathfrak{a}]^p = 1$'dir, dolayısıyla $[\mathfrak{a}]$'nın mertebesi $p$ asalını böler. $p$ mertebesi ortaya çıkmaz, dolayısıyla $[\mathfrak{a}] = 1$ olur.
:::

::: lean lem:cyfd-regular
:::

::: remark rem:cyfd-class-number
Kitapların çoğu düzenli asalı, $p$'nin $\mathbb{Q}(\zeta_p)$'nin sınıf sayısını, yani ideal sınıf grubunun mertebesini bölmemesi koşuluyla tanımlar. Bu aynı şeydir, çünkü grup sonludur ve sonlu bir grubun mertebesi $p$ olan bir elemanı ancak ve ancak $p$ grubun mertebesini bölüyorsa vardır (A3'teki Cauchy teoremi). Bölüm 6 grubun sonlu olduğunu ispatlar. Tanımımız buna gerek duymaz, bu bölümdeki hiçbir şey de duymaz.
:::

$p$'nin düzenli olduğunu ispatlamanın en kolay yolu, $\mathbb{Z}[\zeta]$'nın bütün ideallerinin esas olduğunu ispatlamaktır. Küçük $p$ için bu, bir bölmeyle olur.

::: proposition prop:cyfd-euclidean (İki Öklid halkası) {lean="none: this library has not stated the norm inequality and the Euclidean property yet"}
$p$, $3$ ya da $5$ olsun. $\beta \neq 0$ olan bütün $\alpha, \beta \in \mathbb{Z}[\zeta_p]$ için şu koşulu sağlayan bir $\kappa \in \mathbb{Z}[\zeta_p]$ vardır:
$$ \lvert \operatorname{N}(\alpha - \kappa\beta) \rvert < \lvert \operatorname{N}(\beta) \rvert . $$
Demek ki $\mathbb{Z}[\zeta_p]$ bir Öklid bölgesidir, her ideali esastır ve $3$ ile $5$ düzenli asallardır.
:::

::: proof
Norm çarpımsaldır. Demek ki her $x \in \mathbb{Q}(\zeta_p)$ için $\mathbb{Z}[\zeta_p]$'nin $\lvert\operatorname{N}(x - \kappa)\rvert < 1$ olan bir $\kappa$ elemanını bulmak ve bunu $x = \alpha/\beta$ için kullanmak yeter. $p = 3$ için $x$'in normu $\lvert x \rvert^2$'dir. $\mathbb{Z}[\zeta_3]$ sayıları, düzlemi örten, kenarı $1$ olan eşkenar üçgenlerin köşeleridir (@fig:cyfd-hexagonal). Bir üçgenin, köşelerden en uzak olan noktası $\frac{1}{\sqrt3}$ uzaklığındaki merkezdir. Demek ki $\operatorname{N}(x - \kappa) \leq \frac13$ olan bir $\kappa$ vardır. $p = 5$ için halka düzlemde bir kafes değildir ve $\lvert\sigma(x)\rvert^2$ karelerinin bütün eşlenikler üzerinden toplamıyla çalışılır. @exr:cyfd-euclidean-five bu ispatı ister. Bir Öklid bölgesi bir esas ideal bölgesidir (A4, @thm:ufd-euclidean-pid), dolayısıyla yalnızca tek bir ideal sınıfı vardır.
:::

::: figure fig:cyfd-hexagonal {fig=t2-cyfd-hexagonal width=0.8}
Düzlemde $\mathbb{Z}[\zeta_3]$ halkası, normu $3$, $4$, $7$, $13$, $19$ ve $25$ olan asal elemanlarıyla. Her asal eleman, bir altıgenin köşeleri olan altı ilişkili elemanıyla birlikte durur. Düzlemin bir noktası, halkanın bir noktasından en çok $\frac{1}{\sqrt3}$ uzaklıktadır.
:::

Demek ki Lamé'nin 2. adımı, birim çarpanı eklenince, $3$ ve $5$ üsleri için doğrudur. Bölme birkaç cisim daha için işler, ama her $p$ için işlemez, çünkü büyük $p$ için bazı idealler esas değildir.

## p = 23 için cisim

@ex:ramk-zeta23 gereğince $2$ sayısının $\mathbb{Z}[\zeta_{23}]$'te iki asal çarpanı vardır. Şimdi ikisinin de bir üretecinin olmadığını, dolayısıyla halkanın hiçbir sayısının normunun $2^{11}$ olmadığını gösteriyoruz.

::: proposition prop:cyfd-twenty-three (Tek türlü çarpanlama geçersizdir) {lean="none: the proof computes the ideals over 2 in the field of the 23rd roots of unity explicitly, which Mathlib does not do"}
$\mathbb{Z}[\zeta_{23}]$'te $2$'nin üstündeki iki asal esas değildir ve sınıflarının mertebesi $3$'tür. Demek ki $\mathbb{Z}[\zeta_{23}]$'te tek türlü çarpanlama geçerli değildir.
:::

::: proof
$L = \mathbb{Q}(\zeta_{23})$ ve $K = \mathbb{Q}(\sqrt{-23})$ olsun. $-23 \equiv 1 \pmod 4$ olduğundan $K$, $L$'nin kuadratik alt cismidir.

*$K$'de.* $-23 \equiv 1 \pmod 8$'dir, dolayısıyla normu $2$ olan iki asalla $(2) = \mathfrak{p}\mathfrak{p}'$ olur (@prop:ramk-quadratic). $K$'nin bir tam sayısı, $a \equiv b \pmod 2$ tam sayılarıyla $\frac{a + b\sqrt{-23}}{2}$'dir. $\mathfrak{p}$ onunla üretiliyorsa $a^2 + 23b^2 = 8$ olur. Bunun çözümü yoktur, çünkü $b = 0$, $a^2 = 8$ verir, $b \neq 0$ ise sol tarafı en az $23$ yapar. Demek ki $\mathfrak{p}$ esas değildir. Şimdi $\delta = \frac{3 + \sqrt{-23}}{2}$ olsun. Normu $\frac{9 + 23}{4} = 8$'dir ve $2 \nmid \delta$ olur, çünkü $\frac{\delta}{2} = \frac{3 + \sqrt{-23}}{4}$ bir tam sayı değildir. Demek ki $(\delta)$, normu $2$ olan üç asalın bir çarpımıdır ve $\mathfrak{p}$ ile $\mathfrak{p}'$ birlikte ortaya çıkmaz. Dolayısıyla $(\delta)$, $\mathfrak{p}^3$ ya da $\mathfrak{p}'^3$'tür. Öteki küp $\bar\delta$ ile üretilir. Demek ki $\mathfrak{p}$'nin sınıfının mertebesi $3$'tür.

*$L$'de.* $2$ asalı için $L$'de de $K$'de de $g = 2$'dir ve bu asal dallanmamıştır. Demek ki $\mathfrak{p}$'nin üstünde $L$'nin tek bir $\mathfrak{P}$ asalı vardır ve $\mathfrak{p}\mathcal{O}_L = \mathfrak{P}$ olur. Küpü $\delta$ ya da $\bar\delta$ ile üretilir. Demek ki $[\mathfrak{P}]$'nin mertebesi $1$ ya da $3$'tür.

$\mathfrak{P} = (\alpha)$ olduğunu varsayın. $H = \operatorname{Gal}(L/K)$, mertebesi $11$ olan bir grup, ve $\beta = \prod_{\sigma \in H}\sigma(\alpha)$ olsun. Bu, $K$'nin bir tam sayısıdır. Her $\sigma \in H$, $\mathfrak{p}$'yi sabit bırakır, dolayısıyla $\sigma(\mathfrak{P}) = \mathfrak{P}$ ve $\beta\mathcal{O}_L = \mathfrak{P}^{11} = \mathfrak{p}^{11}\mathcal{O}_L$ olur. $K$'nin farklı idealleri $L$'nin farklı ideallerine genişler (@lem:idfn-extension). Demek ki $K$'de $\mathfrak{p}^{11} = (\beta)$ olur ve $11$, $[\mathfrak{p}]$'nin mertebesi olan $3$'ün bir katıdır. Bu yanlıştır. Demek ki $\mathfrak{P}$ esas değildir ve sınıfının mertebesi $3$'tür. Aynısı, $\bar{\mathfrak{P}}$ olan öteki asal için de geçerlidir. Esas olmayan bir ideali olan bir Dedekind bölgesinde tek türlü çarpanlama geçerli değildir (A7, @prop:dede-class-trivial).
:::

İspat iki cismin bir karşılaştırmasıdır. Küçük $K$ cismindeki, mertebesi $3$ olan bir sınıf $L$'de yok olamaz, çünkü genişlemenin $11$ derecesi $3$ ile aralarında asaldır. $K$'ye norm onu geri getirir.

::: example ex:cyfd-twenty-three (İki çarpanlaması olan bir eleman)
$\eta$, @ex:cyfd-periods örneğinin $p = 23$ için periyodu olsun, dolayısıyla $\eta\bar\eta = 6$'dır. O zaman $\mathbb{Z}[\zeta_{23}]$'te $2 \cdot 3 = \eta\bar\eta$ olur. $2$ sayısı indirgenemezdir. Gerçekten $(2) = \mathfrak{P}\bar{\mathfrak{P}}$'dir ve bir öz çarpan $\mathfrak{P}$'yi ya da $\bar{\mathfrak{P}}$'yi üretirdi. Ama $2$, $\eta$'yı da $\bar\eta$'yı da bölmez, çünkü $2$'nin üstündeki iki asaldan yalnızca biri $\eta$'yı içerir. Demek ki $2$ indirgenemezdir ve asal değildir.
:::

$p < 23$ için $\mathbb{Z}[\zeta_p]$ halkasında tek türlü çarpanlama geçerlidir, bütün $p \geq 23$ asalları için ise geçerli değildir. İki parçayı da ispatsız ifade ediyoruz. Bunlar Masley ve Montgomery'nin bir teoremine aittir [@masleymontgomery1976] (@exr:cyfd-class-number-one). $p = 19$ için Bölüm 5'in sınırı yaklaşık $105\,900$'dür, dolayısıyla birinci parça da kısa bir hesap değildir. Demek ki sayılarla yapılan akıl yürütme, tek sayı olan yedi asalı kapsar. Sınıfımızın $3$ mertebesi $23$'ün bir katı değildir, dolayısıyla $23$ üssüne zarar vermez. $\mathbb{Q}(\zeta_{23})$'ün sınıf sayısı $3$'tür; bunu ispatsız ifade ediyoruz; dolayısıyla $23$ düzenlidir.

::: check chk:cyfd-regular
1. $\mathbb{Z}[\zeta_3]$'te $5 + \zeta_3$ ile $3$'ün bir en büyük ortak bölenini bölmeyi kullanarak bulun.
2. Bir cismin sınıf grubunun $\mathbb{Z}/3\mathbb{Z}$ olduğunu ve $\mathfrak{a}^{23}$'ün esas olduğunu varsayın. $\mathfrak{a}$'nın esas olduğunu gösterin.
3. $L$ için ispat, $11$'in $3$'ün bir katı olmadığını nerede kullanır?
:::
