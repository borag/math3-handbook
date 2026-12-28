---
title: "Sonlu cisimler ve mertebeler"
source: content/A15-finite-group-theory/08-projective-special-linear/02-pslq-orders.md
source_hash: "a928a15e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu cisimler hakkında bize gerekenleri topluyor, grupları tanımlıyor ve elemanlarını sayıyoruz.

## Sonlu cisimler

$K$ bir sonlu cisim, yani eleman sayısı sonlu bir $q$ sayısı olan bir cisim olsun. Sıfırdan farklı elemanları, mertebesi $q - 1$ olan devirli bir $K^\times$ grubu oluşturur (@prop:fab-field-cyclic). Demek ki $a \ne 0$ için $a^{q-1} = 1$ ve bütün $a \in K$ için $a^q = a$'dır.

::: proposition prop:pslq-finite-field (Sonlu cisimler ve otomorfizmaları) {lean="none: Mathlib has FiniteField.algEquivOfCardEq and the Frobenius automorphism, and the tie is not made yet"}
1. Sonlu bir cismin, bir $p$ asalı ve bir $f \ge 1$ tam sayısı ile $q = p^f$ elemanı vardır. Böyle her $q$ için $q$ elemanlı bir cisim vardır ve bunların herhangi ikisi izomorftur.
2. $q = p^f$ elemanlı bir cismin otomorfizmaları, mertebesi $f$ olan devirli bir grup oluşturur. Bu grubu $\varphi \colon x \mapsto x^p$ Frobenius otomorfizması üretir.
:::

::: proof
1\. madde için: @thm:idom-characteristic gereğince sonlu bir $K$ cisminin karakteristiği bir $p$ asalıdır. Demek ki $K$, $\mathbb{F}_p$ üzerinde sonlu bir $f$ boyutlu bir vektör uzayıdır ve $p^f$ elemanı vardır. @cor:irrt-exists gereğince $\mathbb{F}_p$ üzerinde derecesi $f$ olan indirgenemez bir $m$ polinomu vardır ve $\mathbb{F}_p[x]/(m)$, $p^f$ elemanlı bir cisimdir.

$K$ ve $L$, $q$ elemanlı cisimler olsun. $\theta$, $K^\times$ grubunun bir üreteci ve $m$, $\mathbb{F}_p$ üzerinde başkatsayısı 1 olan ve $m(\theta) = 0$ eşitliğini sağlayan en küçük dereceli polinom olsun. $h \in \mathbb{F}_p[x]$ olmak üzere $h(\theta)$ elemanları 0'ı ve $\theta$'nın bütün kuvvetlerini içerir, dolayısıyla $K$'nin tamamıdır. Demek ki $K \cong \mathbb{F}_p[x]/(m)$ ve $\deg m = f$'dir. $\theta$, $x^q - x$'in bir kökü olduğundan $m$ polinomu $x^q - x$'i böler. $L$'de $q$ elemanın hepsi $x^q - x$'in köküdür, dolayısıyla bu polinom $L$ üzerinde $q$ farklı doğrusal çarpanın çarpımıdır. Bu yüzden $m$'nin $L$'de bir $\eta$ kökü vardır. $h(\theta) \mapsto h(\eta)$ dönüşümü iyi tanımlıdır, çünkü $h(\theta) = 0$, $m$'nin $h$'yi bölmesi demektir. Bu bir cisim homomorfizmasıdır, dolayısıyla birebirdir ve $|K| = |L|$ olduğundan bir izomorfizmadır.

2\. madde için: @prop:idom-frobenius-hom gereğince $\varphi$ bir homomorfizmadır. Birebirdir, dolayısıyla sonlu cismin bir otomorfizmasıdır. $j \ge 1$ için $\varphi^j = 1$ ise $p^f$ elemanın hepsi $x^{p^j} - x$'in köküdür. Demek ki $j \ge f$'dir ve $\varphi$'nin mertebesi $f$'dir. Şimdi $\alpha$ herhangi bir otomorfizma olsun. $\mathbb{F}_p$'nin her elemanını sabit bırakır, dolayısıyla onu $\alpha(\theta)$ belirler ve $\alpha(\theta)$, $m$'nin bir köküdür. $m$ polinomunun en çok $f$ kökü vardır. Demek ki en çok $f$ otomorfizma vardır ve bunlar $\varphi$'nin kuvvetleridir.
:::

1\. madde nedeniyle $q$ elemanlı cisim için $\mathbb{F}_q$ yazıyoruz.

::: example ex:pslq-nine (Dokuz elemanlı cisim)
$\mathbb{F}_3$'te $-1 = 2$ sayısı bir kare değildir. Demek ki $x^2 + 1$ indirgenemezdir ve $i^2 = -1$ olmak üzere $\mathbb{F}_9 = \{r + si : r, s \in \mathbb{F}_3\}$'tür. $1 + i$'nin kuvvetleri $1 + i,\ 2i,\ 1 + 2i,\ 2,\ 2 + 2i,\ i,\ 2 + i,\ 1$'dir. Demek ki $1 + i$, $\mathbb{F}_9^\times$ grubunu üretir. Sıfırdan farklı dört kare $1, 2, i, 2i$'dir. Birim dönüşümden farklı tek otomorfizma $\varphi(r + si) = (r + si)^3 = r - si$'dir, çünkü $i^3 = -i$'dir.
:::

## Gruplar

$n \ge 2$'yi ve $e_1, \dots, e_n$ standart tabanıyla $V = \mathbb{F}_q^n$'yi sabitleyin. $\mathrm{GL}_n(\mathbb{F}_q)$ [[general-linear-group|genel doğrusal grubu]] için $\mathrm{GL}_n(q)$ yazıyoruz. *Nokta*, $V$'nin 1 boyutlu bir alt uzayıdır ve $X$, bütün noktaların kümesidir. Bu kümeye $V$'nin projektif uzayı denir. Noktaların sayısı $(q^n - 1)/(q - 1)$'dir. $\mathrm{GL}_n(q)$ grubu $X$ üzerinde etki eder.

::: definition def:pslq-groups (Özel doğrusal grup ve projektif özel doğrusal grup) {lean="none: Mathlib has both groups, and the tie is not made yet"}
$\mathbb{F}_q$ üzerinde determinantı 1 olan $n \times n$ matrislerin $\mathrm{SL}_n(q)$ grubuna **özel doğrusal grup** (special linear group) denir. $Z$, $\lambda \in \mathbb{F}_q^\times$ olmak üzere $\lambda 1$ skaler matrislerinin grubu olsun. O zaman $\mathrm{PGL}_n(q) = \mathrm{GL}_n(q)/Z$ grubuna projektif doğrusal grup, $\mathrm{PSL}_n(q) = \mathrm{SL}_n(q)/(\mathrm{SL}_n(q) \cap Z)$ grubuna **projektif özel doğrusal grup** (projective special linear group) denir.
:::

$\mathrm{SL}_n(q)$ grubunun $\mathrm{GL}_n(q)$ içinde olması, $\mathrm{PSL}_n(q)$ grubunu $\mathrm{PGL}_n(q)$ grubunun bir normal alt grubu yapar. Onu her zaman orada görüyoruz.

::: lemma lem:pslq-points (Skalerler ve noktalar) {lean="none: not in Mathlib in this form"}
1. Bir $g \in \mathrm{GL}_n(q)$ matrisi, ancak ve ancak $g \in Z$ ise $X$'in her noktasını sabit bırakır.
2. $\mathrm{SL}_n(q)$ grubunun her elemanıyla değişmeli olan bir matris bir skaler matristir. Demek ki $\mathrm{SL}_n(q)$ grubunun merkezi $\mathrm{SL}_n(q) \cap Z$, $\mathrm{GL}_n(q)$ grubunun merkezi $Z$'dir.
3. $\mathrm{SL}_n(q)$, $X$ üzerinde 2 kat geçişlidir.
:::

::: proof
1\. madde için, $g$ bütün noktaları sabit bıraksın. O zaman her $i$ için $ge_i = \lambda_ie_i$ ve $g(e_1 + \cdots + e_n) = \lambda(e_1 + \cdots + e_n)$ olur. Demek ki bütün $i$'ler için $\lambda_i = \lambda$'dır. Karşıtı açıktır.

2\. madde için, $E_{ij}$, $(i, j)$ yerindeki elemanı 1, öteki elemanları 0 olan matris olsun. $i \ne j$ ise $1 + E_{ij}$'nin determinantı 1'dir. Demek ki $g$, $E_{ij}$ ile değişmelidir. $gE_{ij}$'nin $j$ numaralı sütunu $g$'nin $i$ numaralı sütunudur ve $E_{ij}g$'nin $j$ numaralı sütunu $g_{jj}e_i$'dir. Demek ki $g_{ii} = g_{jj}$'dir ve $k \ne i$ için $g_{ki} = 0$'dır.

3\. madde için, $\langle a \rangle \ne \langle b \rangle$ iki nokta olsun ve $a, b$'yi $V$'nin bir tabanına genişletin. Sütunları bunlar olan matrisin bir $c \ne 0$ determinantı vardır. $b$'nin yerine $c^{-1}b$ koyun. Yeni matrisin determinantı 1'dir ve bu matris $\langle e_1 \rangle$'i $\langle a \rangle$'ya, $\langle e_2 \rangle$'yi $\langle b \rangle$'ye gönderir.
:::

1\. madde gereğince $\mathrm{PGL}_n(q)$ ve $\mathrm{PSL}_n(q)$ grupları $X$ üzerinde sadık olarak etki eder. Demek ki elemanlarını $X$'in permütasyonları olarak ele alabiliriz.

::: theorem thm:pslq-orders (Mertebeler) {lean="none: Mathlib has Matrix.card_GL_field, and the tie is not made yet"}
$n \ge 2$ ve $d = \gcd(n, q - 1)$ olsun. O zaman
$$
|\mathrm{GL}_n(q)| = \prod_{i=0}^{n-1}(q^n - q^i), \qquad |\mathrm{SL}_n(q)| = |\mathrm{PGL}_n(q)| = q^{n(n-1)/2}\prod_{i=2}^{n}(q^i - 1), \qquad |\mathrm{PSL}_n(q)| = \frac{|\mathrm{SL}_n(q)|}{d} .
$$ {#eq:pslq-orders}
:::

::: proof
Tersinir bir matrisin sütunları $V$'nin bir tabanıdır. Birinci sütun sıfırdan farklı bir vektördür. $i$ sütun seçildiyse bunlar $q^i$ elemanlı bir alt uzay gerer ve sonraki sütun, bunun dışındaki herhangi bir vektördür. Bu, birinci formülü verir. (Asal bir $q$ için bu, @prop:syl-gl-order önermesidir.)

Determinant, $\mathrm{GL}_n(q)$ grubundan $\mathbb{F}_q^\times$ üzerine, çekirdeği $\mathrm{SL}_n(q)$ olan bir homomorfizmadır ve $|Z| = q - 1$'dir. Demek ki $\mathrm{SL}_n(q)$ ve $\mathrm{PGL}_n(q)$ gruplarının ikisinin de $|\mathrm{GL}_n(q)|/(q - 1)$ elemanı vardır. $\prod (q^n - q^i)$ çarpımında her çarpanı $q^i$ parantezine alırız ve $q - 1$ çarpanı sadeleşir.

Bir $\lambda 1$ skaler matrisinin determinantı $\lambda^n$'dir. Mertebesi $q - 1$ olan devirli $\mathbb{F}_q^\times$ grubunda $\lambda^n = 1$ denkleminin $d$ çözümü vardır. Demek ki $|\mathrm{SL}_n(q) \cap Z| = d$'dir.
:::

@fig:pslq-orders bu sayımı 168 elemanlı grup için gösterir.

::: figure fig:pslq-orders {fig=a15-pslq-orders width=0.95}
Bir küpün köşeleri olarak $\mathbb{F}_2^3$ uzayı ve $\mathrm{GL}_3(2)$'deki bir matrisin birbiri ardına seçilen sütunları. Dolu noktalar hâlâ seçilebilen vektörler, boş noktalar önceki sütunların gerdiği alt uzaydır. 7, 6 ve 4 seçenek vardır.
:::

$n = 2$ için formül, $q$ çift sayı ise $d = 1$ ve $q$ tek sayı ise $d = 2$ olmak üzere $|\mathrm{PSL}_2(q)| = q(q^2 - 1)/d$'dir.

::: example ex:pslq-small-orders (Küçük mertebeler)
| $q$ | 2 | 3 | 4 | 5 | 7 | 8 | 9 | 11 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathrm{PSL}_2(q)$ grubunun mertebesi | 6 | 12 | 60 | 60 | 168 | 504 | 360 | 660 | 1092 |

$n = 3$ için ilk mertebeler, $q = 2, 3, 4$ için $168$, $5616$ ve $20\,160$'tır. $q = 4$ için $d = 3$'tür ve $\mathrm{SL}_3(4)$ grubunun $60\,480$ elemanı vardır. $\mathrm{PSL}_4(2)$ ve $\mathrm{PSL}_3(4)$ gruplarının ikisinin de $20\,160$ elemanı vardır. Kısım 8.6 bu sayıya geri döner. Bu bölümün bir programı, $|\mathrm{PSL}_n(q)| \le 10^6$ olan 47 $(n, q)$ ikilisinin hepsi için $X$ üzerindeki permütasyon gruplarının mertebelerini hesaplar. Bunlar formülle uyuşur.
:::

## Projektif doğru üzerinde koordinatlar

$n = 2$ için Kısım 1.7'nin adlarını kullanıyoruz: $x \in \mathbb{F}_q$ noktası $(x, 1)$'in doğrusudur ve $\infty$, $(1, 0)$'ın doğrusudur. Bir matris $x \mapsto (ax + b)/(cx + d)$ ile etki eder. Matrisi $\lambda$ ile çarparsak determinant $\lambda^2$ ile çarpılır. Demek ki dönüşüm ancak ve ancak $ad - bc$ sıfırdan farklı bir kare ise $\mathrm{PSL}_2(q)$ grubundadır. $q$ çift sayı ise $\mathbb{F}_q$'nun her elemanı bir karedir ve $\mathrm{PSL}_2(q) = \mathrm{PGL}_2(q)$'dur. $q$ tek sayı ise indeks 2'dir.

$d$ şimdi matrisin bir elemanını değil, $\gcd(2, q - 1)$'i göstermek üzere, $G = \mathrm{PSL}_2(q)$'da iki sabitleyene gerek duyuyoruz:
$$
G_\infty = \{x \mapsto sx + b : s \in S,\ b \in \mathbb{F}_q\} , \qquad G_{0,\infty} = \{x \mapsto sx : s \in S\} ,
$$ {#eq:pslq-stabilizers}
burada $S$, sıfırdan farklı karelerin kümesidir. $G_\infty$ için, determinantı 1 olan ve $\infty$'u sabit bırakan bir matriste $c = 0$ olduğuna ve köşegenin $a, a^{-1}$ olduğuna dikkat edin. Bu matris $x \mapsto a^2x + ab$'yi verir. $S$ grubu, mertebesi $(q - 1)/d$ olan devirli bir gruptur, dolayısıyla $|G_\infty| = q(q - 1)/d$ ve $|G_{0,\infty}| = (q - 1)/d$'dir.

::: check chk:pslq-orders
1. Hangi $q \le 9$ için $\mathrm{SL}_3(q)$'daki tek skaler matris 1'dir?
2. $x \mapsto 3x$, $\mathrm{PSL}_2(7)$'de midir? $x \mapsto -1/x$ orada mıdır?
3. 64 elemanlı cismin kaç otomorfizması vardır? $\varphi^2$ kaç elemanı sabit bırakır?
:::
