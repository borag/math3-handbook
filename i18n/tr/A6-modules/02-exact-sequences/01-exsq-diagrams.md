---
title: Tam diziler ve diyagramlar
source: content/A6-modules/02-exact-sequences/01-exsq-diagrams.md
source_hash: "d4190ed3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Modüllerin tam dizileri

$R$ bir halka olsun, değişmeli olması gerekmez. Sol $R$-modüllerin homomorfizmalarından oluşan
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
dizisi, $\operatorname{im} f_{i-1} = \ker f_i$ olduğunda $M_i$ teriminde tamdır; her iç teriminde tam olduğunda da dizi [[exact-sequence|tamdır]]. Bu, A2'nin (@def:quo-exact-sequence) ve A4, Bölüm 8'in tanımıdır. Yalnızca çekirdekleri ve görüntüleri kullanır, bu yüzden her halka üzerinde kelimesi kelimesine geçerlidir. $M_i$ teriminde tamlığın iki yarısı vardır: $f_i f_{i-1} = 0$ görüntünün çekirdeğin içinde kaldığını söyler, öbür yarı ise $f_i$ ile sıfırlanan her elemanın $M_{i-1}$ teriminden geldiğini söyler.

::: example ex:exsq-two (İkiyle çarpma)
$0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0$ dizisi tamdır. Burada $\pi$, $2$ modülünde indirgemedir. İlk $\mathbb{Z}$ teriminde: $2$ ile çarpma birebirdir. İkinci $\mathbb{Z}$ teriminde: ilk dönüşümün görüntüsü çift sayılardan oluşan $2\mathbb{Z}$'dir ve $0$'a indirgenen sayılar bunlardır. $\mathbb{Z}/2$ teriminde: $\pi$ örtendir. @fig:exsq-sequence elemanları izliyor.
:::

::: figure fig:exsq-sequence {fig=a6-exsq-sequence width=0.85}
$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi, $-2$ ile $2$ arasındaki ve $-4$ ile $4$ arasındaki tam sayılar üzerinde. Her $n$, $2n$'ye iner ve her $m$, $2$ modülünde $m$'ye gider. Renkli çift sayılar ilk dönüşümün görüntüsü ve ikincinin çekirdeğidir.
:::

## Çekirdekler ve koçekirdekler

$f: M \to N$ dönüşümünün çekirdeği, $f$'nin birebirlikten ne kadar uzak olduğunu ölçer. Koçekirdek ise örtenlikten ne kadar uzak olduğunu ölçer: $\operatorname{coker} f = N / \operatorname{im} f$. İkisi de sol $R$-modüldür ve
$$ 0 \to \ker f \to M \xrightarrow{\ f\ } N \to \operatorname{coker} f \to 0 $$ {#eq:exsq-four-term}
dizisi tamdır. Solda içerme, sağda bölüm dönüşümü vardır. Böylece $f$, ancak ve ancak çekirdeği ve koçekirdeği sıfırsa bir izomorfizmadır.

Sonlu boyutlu bir vektör uzayının $A: V \to V$ doğrusal dönüşümü için @eq:exsq-four-term dizisi $0 \to \ker A \to V \to V \to \operatorname{coker} A \to 0$ biçimini alır. Diziyi görüntüden kesin: $0 \to \ker A \to V \to \operatorname{im} A \to 0$ ve $0 \to \operatorname{im} A \to V \to \operatorname{coker} A \to 0$ kısa tam dizilerdir. A2'deki @cor:quo-alternating-sum gereğince $\dim V = \dim \ker A + \dim \operatorname{im} A$ ve $\dim V = \dim \operatorname{im} A + \dim \operatorname{coker} A$ olur. Demek ki $\dim \ker A = \dim \operatorname{coker} A$. Aynı kesme, sonlu boyutlu uzayların her $0 \to V_1 \to \cdots \to V_n \to 0$ tam dizisi için işe yarar ve $\sum_i (-1)^i \dim V_i = 0$ sonucunu verir (@exr:exsq-alternating).

## Değişmeli diyagramlar

Bir modül diyagramının köşelerinde modüller, oklarında homomorfizmalar vardır. Okları birbiri ardına izlemek bir yol verir ve her yol bir bileşke dönüşüm verir.

::: definition def:exsq-commutative-diagram (Değişmeli diyagram)
Aynı başlangıcı ve aynı sonu olan herhangi iki yol aynı bileşkeyi veriyorsa, modüllerden ve homomorfizmalardan oluşan bir diyagrama *değişmeli diyagram* denir.
:::

::: lean def:exsq-commutative-diagram
:::

Üstte ve altta $f: A \to B$, $g: C \to D$, yanlarda $a: A \to C$, $b: B \to D$ olan bir kare için koşul $bf = ga$'dır. Kısa tam dizilerin bir dönüşümü, satırları tam olan
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & \to & 0 \end{array} $$ {#eq:exsq-ses-map}
değişmeli diyagramıdır. Bu diyagram $bf = f'a$ ve $cg = g'b$ demektir.

::: example ex:exsq-multiplication (Merkezin bir elemanıyla çarpma)
$z$, $R$'nin merkezinde bir eleman olsun (A4, @def:rng-center). Bir $M$ sol modülü için $z$ ile çarpma bir $\mu_z: M \to M$ homomorfizmasıdır, çünkü $z(rm) = r(zm)$. Her $f: M \to N$ homomorfizması için $f(zm) = zf(m)$ olduğundan $f\mu_z = \mu_z f$ olur. Böylece bir kısa tam dizinin her terimi üzerinde $z$ ile çarpma, kısa tam dizilerin bir dönüşümünü verir. $R = \mathbb{Z}$ ve $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ dizisi için $n$ ile çarpma, @sec:exsq-snake içindeki diyagramı verir. $M_2(k)$ üzerinde, skaler olmayan bir matrisle çarpma sütunların bir homomorfizması değildir, çünkü $M_2(k)$'nin tüm elemanlarıyla değişmeli değildir.
:::

## Bir kategoride diyagramlar {#sec:exsq-diagrams-link link=F6}

F6, herhangi bir kategoride köşelerinde nesneler, oklarında morfizmalar olan bir [[commutative-diagram|değişmeli diyagram]] tanımlar (@def:cat-commutative-diagram). Sol $R$-modüller ve homomorfizmaları bir kategori oluşturur ve @def:exsq-commutative-diagram bu kategorinin durumudur. Bölümün geri kalanı için yalnızca yukarıdaki tanım gerekir.

::: check chk:exsq-diagrams
1. $f(x) = 2x$ ve $g(x) = 2x$ olmak üzere $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/4 \xrightarrow{g} \mathbb{Z}/4$ dizisi tam mıdır?
2. $\mathbb{Z}/9$ üzerinde $6$ ile çarpmanın çekirdeğini ve koçekirdeğini bulun.
3. Bir karede $\mathbb{Z}$ üzerinde $f = g = 2$ ve $a = 3$ olsun. Hangi $b: \mathbb{Z} \to \mathbb{Z}$ dönüşümü kareyi değişmeli yapar?
:::
