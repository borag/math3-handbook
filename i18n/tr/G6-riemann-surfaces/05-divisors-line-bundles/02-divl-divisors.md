---
title: "Bölenler ve sınıfları"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/02-divl-divisors.md
source_hash: "c023b26e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aksini söylemedikçe bu bölümde $X$ kompakt bir Riemann yüzeyidir ve tanım gereğince bağlantılıdır.

## Bölenler ve derece

::: definition def:divl-divisor (Bölen)
Kompakt olan $X$ için, sonlu bir kümenin dışında $0$ olan bir $D \colon X \to \mathbb{Z}$ fonksiyonuna $X$ **Riemann yüzeyi üzerinde bölen** (divisor on a Riemann surface) denir. Onu biçimsel bir toplam olarak yazarız:
$$ D = \sum_{p \in X} n_p \, p , \qquad n_p = D(p) . $$
Bölenler nokta nokta toplanır ve bir $\operatorname{Div}(X)$ değişmeli grubu oluşturur. Bütün $n_p \geq 0$ ise $D$ bölenine **efektif bölen** (effective divisor) denir ve $D \geq 0$ yazılır. $D - E \geq 0$ ise $D \geq E$ yazarız.
:::

::: lean def:divl-divisor
:::

Demek ki bir bölen, noktaların tam sayı katsayılı sonlu bir bileşimidir ve bir $p$ noktasının kendisi de $n_p = 1$ olan bir bölendir. $\operatorname{Div}(X)$ grubu, $X$ kümesi üzerindeki serbest değişmeli gruptur. @def:fab-free-abelian tanımındaki gruplardan farklı olarak tabanı sonsuzdur, ama her eleman sonlu sayıda taban elemanı kullanır.

::: definition def:divl-degree (Bir bölenin derecesi)
Bir $D = \sum_p n_p \, p$ böleni için $\deg D = \sum_p n_p$ sayısına **bölenin derecesi** (degree of a divisor) denir.
:::

::: lean def:divl-degree
:::

Derece, bir $\operatorname{Div}(X) \to \mathbb{Z}$ homomorfizmasıdır. Derecesi $d$ olan efektif bir bölen, yinelemelere izin verilen ve sırası olmayan $d$ noktanın bir listesidir.

::: definition def:divl-principal (Esas bölen)
$X$ üzerinde sıfırdan farklı bir $f$ meromorf fonksiyonu için $f$'nin böleni şudur:
$$ \operatorname{div} f = \sum_{p \in X} (\operatorname{ord}_p f) \, p . $$ {#eq:divl-div}
Bu biçimdeki bir bölene **esas bölen** (principal divisor) denir.
:::

::: lean def:divl-principal
:::

Toplam sonludur, çünkü @prop:rsurf-identity gereğince $f$'nin sıfırlarının ve kutuplarının yığılma noktası yoktur ve $X$ kompakttır. $\operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$'den şunu elde ederiz:
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = - \operatorname{div} f . $$ {#eq:divl-div-product}
Demek ki esas bölenler $\operatorname{Div}(X)$'in bir alt grubunu oluşturur.

::: theorem thm:divl-principal-degree (Esas bölenlerin derecesi 0'dır) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
$f$ ve $g$, kompakt $X$ Riemann yüzeyi üzerinde sıfırdan farklı meromorf fonksiyonlar olsun.

1. $\deg(\operatorname{div} f) = 0$'dır.
2. $\operatorname{div} f = 0$ ancak ve ancak $f$ sabit ise sağlanır.
3. $\operatorname{div} f = \operatorname{div} g$ ancak ve ancak bir $c \neq 0$ sabitiyle $f = c g$ ise sağlanır.
:::

::: proof
1. $f$ sabit ise $\operatorname{div} f = 0$'dır. Aksi hâlde $f$, $\mathbb{P}^1$'e giden sabit olmayan holomorf bir dönüşümdür. $f$'nin bir sıfırdaki katlılığı sıfırın mertebesi, bir kutuptaki katlılığı kutbun mertebesidir. Demek ki $\deg(\operatorname{div} f)$, ikisi de katlılıklarıyla sayıldığında, $0$'ın üzerindeki noktaların sayısı eksi $\infty$'un üzerindeki noktaların sayısıdır. @thm:brc-degree gereğince bu sayılar eşittir.
2. $\operatorname{div} f = 0$ ise $f$'nin kutbu yoktur, dolayısıyla $X$ üzerinde holomorftur ve @thm:rsurf-compact-constant gereğince sabittir.
3. @eq:divl-div-product gereğince $\operatorname{div} f = \operatorname{div} g$, $\operatorname{div}(f/g) = 0$ demektir. Şimdi madde 2'yi kullanın.
:::

## Doğrusal denklik

::: definition def:divl-linear-equivalence (Doğrusal denklik)
$X$ üzerindeki $D$ ve $E$ bölenlerine, $D - E$ esas ise, **doğrusal denk bölenler** (linearly equivalent divisors) denir ve $D \sim E$ yazılır. Sınıfların
$$ \operatorname{Cl}(X) = \operatorname{Div}(X) / \{ \operatorname{div} f \} $$ {#eq:divl-class-group}
bölüm grubuna $X$'in **bölen sınıfları grubu** (divisor class group) denir.
:::

::: lean def:divl-linear-equivalence
:::

@thm:divl-principal-degree gereğince denk bölenlerin derecesi aynıdır. Demek ki derece bir $\operatorname{Cl}(X) \to \mathbb{Z}$ homomorfizmasıdır; bir noktanın derecesi $1$ olduğundan örtendir. Çekirdeği, derecesi $0$ olan sınıfların $\operatorname{Cl}^0(X)$ grubudur. Hangi bölenlerin esas olduğunu bilmek, $\operatorname{Cl}^0(X)$'i bilmektir. $\operatorname{Cl}(X)$ grubuna, Kısım 5.4'ün verdiği bir nedenle, $X$'in Picard grubu da denir.

::: definition def:divl-canonical (Kanonik bölen)
$X$ üzerinde sıfırdan farklı bir $\omega$ meromorf diferansiyelinin böleni $\operatorname{div} \omega = \sum_p (\operatorname{ord}_p \omega) \, p$'dir. Bu biçimdeki bir bölene **kanonik bölen** (canonical divisor) denir. Bir kanonik bölen için $K$ yazarız.
:::

::: lean def:divl-canonical
:::

@thm:hodg-functions-exist gereğince $X$ üzerinde sabit olmayan bir $f$ meromorf fonksiyonu vardır ve o zaman $df$ sıfırdan farklı bir meromorf diferansiyeldir. Demek ki kanonik bölenler vardır. $\omega$ ve $\eta$ sıfırdan farklı meromorf diferansiyeller ise meromorf bir $\varphi$ fonksiyonuyla $\omega = \varphi \eta$ ve $\operatorname{div} \omega = \operatorname{div} \varphi + \operatorname{div} \eta$'dır (@prop:sdf-quotient). Tersine, $\operatorname{div} \varphi + \operatorname{div} \eta$, $\varphi \eta$'nın bölenidir. Demek ki kanonik bölenler $\operatorname{Cl}(X)$'te tam olarak bir sınıf oluşturur. @thm:sdf-degree gereğince bu sınıfın derecesi $2g - 2$'dir; burada $g$, $X$'in cinsidir. $\mathbb{P}^1$ üzerinde $dz$ diferansiyeli @eq:sdf-sphere-dz gereğince $K = - 2 \infty$ verir. $\mathbb{C}/\Lambda$ üzerinde $dz$, $K = 0$ verir. $y^2 = x^5 - 1$ üzerinde @eq:divl-dx gereğince $K = 2 \infty$ alabiliriz.

## Küre üzerindeki sınıflar

::: proposition prop:divl-sphere-classes (Küre üzerinde bölen sınıfları) {lean="none: divisors on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
$\mathbb{P}^1$ üzerindeki iki bölen ancak ve ancak dereceleri aynı ise doğrusal denktir. Demek ki derece bir $\operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$ izomorfizmasıdır.
:::

::: proof
Denk bölenlerin derecesi aynıdır. Tersine, $a$, $\mathbb{C}$'nin sonlu sayıda noktasını taramak üzere $D - E = \sum_a n_a \, [a] + n_\infty \, \infty$'un derecesi $0$ olsun. $f = \prod_a (z - a)^{n_a}$ fonksiyonunun bu $a$'ların her birindeki mertebesi $n_a$ ve $\infty$'daki mertebesi $- \sum_a n_a = n_\infty$'dur. Demek ki $D - E = \operatorname{div} f$'dir.
:::

Demek ki $\mathbb{P}^1$ üzerinde derecesi $d$ olan her bölen $d \, \infty$'a denktir. Bu, küreye özgüdür. Kompakt bir $X$ yüzeyinin farklı iki $p$ ve $q$ noktasının doğrusal denk olduğunu varsayalım. Böleni $q - p$ olan bir fonksiyonun tam olarak bir kutbu vardır ve bunun mertebesi $1$'dir, dolayısıyla @cor:brc-simple-pole gereğince $X$, $\mathbb{P}^1$'e biholomorftur. Başka her kompakt yüzey üzerinde farklı iki nokta hiçbir zaman denk değildir.

## Bir simit üzerindeki sınıflar

$X = \mathbb{C}/\Lambda$ üzerinde noktalar toplanabilir. Bir $D = \sum_a n_a \, [a]$ böleninin toplamı, $\mathbb{C}/\Lambda$'nın $S(D) = \sum_a n_a a$ noktasıdır.

::: proposition prop:divl-torus-classes (Bir simit üzerinde bölen sınıfları) {lean="none: the proof needs the sum of the zeros minus the poles of an elliptic function, which Mathlib does not have"}
$\mathbb{C}/\Lambda$ üzerindeki bir $D$ böleni ancak ve ancak $\deg D = 0$ ve $\mathbb{C}/\Lambda$ içinde $S(D) = 0$ ise esastır. Her $a$ noktasını $[a] - [0]$ böleninin sınıfına gönderen
$$ \mathbb{C}/\Lambda \to \operatorname{Cl}^0(\mathbb{C}/\Lambda) , \qquad a \mapsto \text{sınıf: } [a] - [0] , $$ {#eq:divl-torus-classes}
dönüşümü bir grup izomorfizmasıdır.
:::

::: proof
*Koşullar gereklidir.* $D = \operatorname{div} f$ olsun. $f$ sabit ise $D = 0$'dır. Aksi hâlde @thm:divl-principal-degree gereğince $\deg D = 0$'dır. $f$'yi eliptik bir fonksiyona yükseltin ve paralelkenarın köşesini, sınırında hiçbir sıfır ya da kutup bulunmayacak biçimde seçin. Bu mümkündür, çünkü sıfırlar ve kutuplar sınırlı bir kümeyle sonlu sayıda noktada kesişir. O zaman @thm:ell-abel, $S(D) = 0$ olduğunu söyler.

*Toplamı $0$ olan üç nokta.* $a + b + c = 0$ ise şu denkliğin sağlandığını gösteririz:
$$ [a] + [b] + [c] \sim 3 [0] \qquad \text{koşul: } a + b + c = 0 . $$ {#eq:divl-three-points}
Önce $a \neq 0$ ve $b \neq 0$ olsun. $\alpha, \beta, \gamma \in \mathbb{C}$ olmak üzere $f = \alpha + \beta \wp + \gamma \wp'$ fonksiyonları boyutu $3$ olan bir uzay oluşturur, çünkü $1$, $\wp$ ve $\wp'$'nün $[0]$'daki mertebeleri $0$, $-2$ ve $-3$'tür. $f(a) = 0$ ve $f(b) = 0$ koşulları ya da $a = b$ ise $f(a) = f'(a) = 0$ koşulları iki doğrusal denklemdir. Demek ki bir $f \neq 0$ çözümü vardır. Onun mümkün olan tek kutbu $[0]$'dır ve mertebesi en çok $3$'tür, dolayısıyla $\operatorname{div} f + 3 [0] \geq 0$'dır. Bu bölenin derecesi $3$'tür ve bölen en az $[a] + [b]$'dir, dolayısıyla tek bir $c'$ noktası için $[a] + [b] + [c']$'dür. Birinci adım gereğince $a + b + c' = 0$'dır, dolayısıyla $c' = c$'dir.

Üç noktadan biri $0$ ise noktaları $a = 0$ ve $c = - b$ olacak biçimde adlandırın. $b = 0$ için gösterilecek bir şey yoktur. $b \neq 0$ için @eq:divl-wp eşitliği $[b] + [- b] \sim 2 [0]$ verir ve iki tarafa $[0]$ ekleriz.

*Dönüşüm bir homomorfizmadır.* $a, b \in \mathbb{C}/\Lambda$ ve $c = - a - b$ olsun. O zaman $a, b, c$ için ve $c, -c, 0$ için @eq:divl-three-points şunu verir:
$$ [a] + [b] \sim 3 [0] - [c] \sim [a + b] + [0] . $$
Demek ki $([a] - [0]) + ([b] - [0]) \sim [a + b] - [0]$'dır.

*Koşullar yeterlidir.* $D = \sum_a n_a \, [a]$'nın derecesi $0$ olsun. O zaman $D = \sum_a n_a ([a] - [0])$'dır ve son adım gereğince $D \sim [S(D)] - [0]$'dır. $S(D) = 0$ ise $D \sim 0$'dır, dolayısıyla $D$ esastır. Aynı formül @eq:divl-torus-classes dönüşümünün örten olduğunu gösterir. Dönüşüm birebirdir, çünkü $[a] - [0]$ yalnızca $a = S([a] - [0]) = 0$ ise esastır.
:::

Demek ki bir simit üzerinde dereceden başka tek engel, simidin kendisinin bir noktasıdır. @fig:divl-lattice-sum toplamı $0$ olan üç noktayı, bir $\alpha + \beta \wp + \gamma \wp'$ fonksiyonunun sıfırlarını gösterir. $g \geq 2$ için $\operatorname{Cl}^0(X)$ grubu $X$'ten büyüktür. Bölüm 7, onun karmaşık boyutu $g$ olan bir tor olduğunu gösterir.

::: figure fig:divl-lattice-sum {fig=g6-divl-lattice-sum width=0.62}
$\Lambda$'nın, merkezinde $0$ bulunan bir paralelkenarı ve $a + b + c = 0$ olan üç $a$, $b$, $c$ noktası. Oklar $a$ ile $b$'yi toplar ve $c$, $a + b$'nin ters işaretlisi olan noktadır. $[a] + [b] + [c] - 3 [0]$ böleni esastır.
:::

::: check chk:divl-divisors
1. $\mathbb{P}^1$ üzerinde $D = 2 [1] - 3 [0] + \infty$ olsun. $\deg D$'yi ve $\operatorname{div} f = D$ olan bir $f$ fonksiyonu bulun.
2. $\mathbb{C}/\Lambda$ üzerinde $4 [a] - 4 [0]$ hangi $a$'lar için esastır? Böyle kaç $a$ noktası vardır?
3. $y^2 = x^5 - 1$ üzerinde $2 Q_0 \sim 2 \infty$ olduğunu, ama $Q_0 \not\sim \infty$ olduğunu gösterin.
:::
