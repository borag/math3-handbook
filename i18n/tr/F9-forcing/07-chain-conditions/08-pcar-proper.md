---
title: Has zorlama
source: content/F9-forcing/07-chain-conditions/08-pcar-proper.md
source_hash: "2a3d238b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

ccc'yi sağlayan kısmi sıralı kümeler $\omega_1$'i korur, $\sigma$-kapalı kısmi sıralı kümeler de korur. İki ispat farklı görünür: biri antizincirleri sayar, öbürü alt sınırlar alır. Shelah ikisini de içeren bir özellik buldu ve bu özellik $\omega_1$'in neden ayakta kaldığını açıklar. Bu özellik kısmi sıralı kümeye sayılabilir bir elemanter alt model üzerinden bakar.

Bu kısımda ZFC içinde çalışırız ve $M$ üzerinde jenerik bir filtre aldığımızda tanımları $M$ içinde okuruz. @sec:absm-axioms kısmından hatırlayın: $H(\theta)$, kalıtsal büyüklüğü $\theta$'dan küçük olan bütün kümelerin kümesidir. Sayılabilir bir $X \preccurlyeq H(\theta)$ için @prop:absm-submodels önermesini kullanırız: $\omega \subseteq X$ olur, $X$'in sayılabilir bir elemanı $X$'in bir alt kümesidir ve $\delta_X = X \cap \omega_1$ sayılabilir bir limit ordinaldir. $H(\theta)$ içinde $X$'in elemanlarından tanımlanabilen her küme $X$'tedir.

## Ana koşullar

$\mathbb{P} \in X$ olsun. $M$ üzerinde jenerik bir $G$ filtresi her yoğun $D \in X$ kümesiyle kesişir. Ama $D$ ile $X$'in *içinde* kesişir mi? Yanıt evet ise, $X$'teki soruların cevapları $X$'tedir.

::: definition def:pcar-proper (Has zorlama)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi, $\theta$ da $\mathcal{P}(\mathbb{P}) \in H(\theta)$ özelliğini sağlayan düzenli ve sayılamaz bir kardinal, $X \preccurlyeq H(\theta)$ de $\mathbb{P} \in X$ olan sayılabilir bir küme olsun.

1. Bir $q \in \mathbb{P}$ koşulu verilsin. $\mathbb{P}$'nin her yoğun $D \in X$ kümesi ve her $r \le q$ için $r$ ile bağdaşan bir $d \in D \cap X$ varsa, $q$'ya $X$ için bir *ana koşul* denir. Bu durumda $D \cap X$ kümesinin $q$'nun altında *önyoğun* olduğunu söyleriz.
2. Bu türden bütün $\theta$ ve $X$ için, her $p \in \mathbb{P} \cap X$ koşulunun $X$ için ana koşul olan bir $q \le p$ genişlemesi varsa, $\mathbb{P}$'ye *has* denir. Böyle bir kısmi sıralı kümeyle zorlamaya **has zorlama** (proper forcing) denir.
:::

$q$ koşulu $X$'te olmak zorunda değildir. $q$, $X$ için bir ana koşul, $D \in X$ yoğun, $G$ de $q \in G$ olan bir jenerik filtre olsun. $D \cap X$'in bir elemanının altında kalan koşulların kümesi $q$'nun altında yoğundur. Bu yüzden $G$ bu kümeyle kesişir ve $G$ yukarı doğru kapalı olduğundan $D \cap X$ ile de kesişir. @fig:pcar-master bunu gösterir.

::: figure fig:pcar-master {fig=f9-pcar-master width=0.9}
Sayılabilir bir $X$ alt modeli ve bir $\mathbb{P} \in X$ kısmi sıralı kümesi. Bantlar $D_0, D_1, D_2 \in X$ yoğun kümeleridir ve içlerindeki noktalar $D_n \cap X$'in elemanlarıdır. $q$ ana koşulu $p \in X$'in altında ve $X$'in dışındadır. $q$'nun her $r$ genişlemesi, bantların her birinde en az bir noktayla bağdaşır.
:::

::: lemma lem:pcar-theta (θ'nın seçimi)
$\theta_0$, $\mathcal{P}(\mathbb{P}) \in H(\theta_0)$ olan en küçük düzenli ve sayılamaz kardinal olsun. @def:pcar-proper tanımının 2. maddesindeki koşul $\theta_0$ ve bütün $X \preccurlyeq H(\theta_0)$ için doğruysa, $\mathbb{P}$ hastır.
:::

::: proof
$\theta > \theta_0$ olsun ve $X \preccurlyeq H(\theta)$, $\mathbb{P} \in X$ olan sayılabilir bir küme olsun. $\theta_0$ kardinali $H(\theta)$ içinde $\mathbb{P}$'den tanımlanabilir, çünkü $H(\theta)$, $\theta$'nın altındaki ordinaller arasındaki bütün fonksiyonları içerir. Bu yüzden $H(\theta_0)$, $H(\theta)$'nın orada $\mathbb{P}$ parametresiyle tanımlanan bir alt kümesidir. $X_0 = X \cap H(\theta_0)$ olsun. $X_0 \preccurlyeq H(\theta_0)$ olduğunu @thm:lsk-tarski-vaught ile gösteririz. $\bar{a}$, $X_0$'da olmak üzere $\exists x\, \varphi(x, \bar{a})$ önermesi $H(\theta_0)$'da doğruysa, $H(\theta)$ şu önermeyi sağlar: “öyle bir $x \in H(\theta_0)$ vardır ki $\varphi(x, \bar{a})$, $H(\theta_0)$'da doğrudur”. $X \preccurlyeq H(\theta)$ olduğundan böyle bir $x$, $X$'tedir ve dolayısıyla $X_0$'dadır.

$\mathbb{P}$'nin her alt kümesi $H(\theta_0)$'dadır. Bu yüzden $X$ ve $X_0$, $\mathbb{P}$'nin aynı yoğun kümelerini ve aynı koşullarını içerir. Dolayısıyla ana koşulları aynıdır.
:::

Tanım bütün $\theta$'lardan söz eder. Bu yüzden has bir kısmi sıralı küme kullanan bir ispat, $H(\theta)$ gereken bütün kümeleri içerecek şekilde bir $\theta$ alabilir. Lemma öbür yönde yardım eder: bir kısmi sıralı kümenin has olduğunu ispatlamak için $\theta_0$'a bakmak yeterlidir.

## Teorem

::: theorem thm:pcar-proper (Has kısmi sıralı kümeler)
1. ccc'yi sağlayan her kısmi sıralı küme hastır ve her $\sigma$-kapalı kısmi sıralı küme hastır.
2. $\mathbb{P} \in M$, $M$'de has olsun, $G$, $M$ üzerinde $\mathbb{P}$ üzerinde jenerik olsun, $A \in M$ olsun ve $f \in M[G]$, $\omega$'dan $A$'ya bir fonksiyon olsun. O zaman $f$'nin bütün değerlerini içeren, $M$'de sayılabilir bir $Y \in M$ kümesi vardır. Özel olarak $\omega_1^{M[G]} = \omega_1^M$ olur.
3. $\mathbb{P} \in M$, $M$'de has olsun, $G$, $M$ üzerinde $\mathbb{P}$ üzerinde jenerik olsun ve $S \in M$, $M$'de $\omega_1$'in durağan bir alt kümesi olsun. O zaman $S$, $M[G]$'de $\omega_1$'de durağandır.
:::

::: proof
Madde 2 ve 3'te, sayılabilir bir $X$ için bir ana koşul, $G$'nin gereken yoğun kümelerle $X$'in içinde kesişmesini zorlar.

*Madde 1, ccc.* $X \preccurlyeq H(\theta)$ tanımdaki gibi olsun ve $D \in X$ yoğun olsun. @lem:fpos-maximal-antichain gereğince $\mathbb{P}$'nin bir maksimal $A \subseteq D$ antizinciri vardır. $A$ kümesi $H(\theta)$'dadır ve “$A \subseteq D$, $\mathbb{P}$'nin bir maksimal antizinciridir” önermesi $H(\theta)$'da aynı anlama gelir. $X \preccurlyeq H(\theta)$ olduğundan $X$'te böyle bir $A$ vardır. Bu $A$ sayılabilirdir, dolayısıyla $A \subseteq X$ olur. Her koşul, $A \subseteq D \cap X$'in bir elemanıyla bağdaşır. Demek ki *her* koşul $X$ için bir ana koşuldur.

*Madde 1, kapalı kısmi sıralı kümeler.* $\mathbb{P}$, $\sigma$-kapalı olsun ve $p \in \mathbb{P} \cap X$ olsun. $X$ kümesi sayılabilirdir. $D_0, D_1, \dots$, $\mathbb{P}$'nin $X$'teki bütün yoğun kümelerinin bir listesi olsun. $p_0 = p$ olsun. $p_n \in X$ verilmişse, $d \le p_n$ olan bir $d \in D_n$ vardır. $X \preccurlyeq H(\theta)$ olduğundan $X$'te böyle bir eleman vardır ve ona $p_{n + 1}$ deriz. $q$, $(p_n)$ dizisinin bir alt sınırı olsun. O zaman $q \le p$ olur. $r \le q$ ise her $n$ için $r \le p_{n + 1} \in D_n \cap X$ olur. Demek ki $q$ bir ana koşuldur.

*Madde 2.* $\dot{f}$, $f$ için bir ad olsun ve $p_0 \in G$, $\dot{f}$'nin $\check{\omega}$'dan $\check{A}$'ya bir fonksiyon olmasını zorlasın. Şu özelliği taşıyan $q$ koşullarının kümesinin $p_0$'ın altında yoğun olduğunu gösteririz: $M$'de sayılabilir öyle bir $Y \in M$ kümesi vardır ki bütün $n$ için $q \Vdash \dot{f}(\check{n}) \in \check{Y}$ olur. O zaman $G$ böyle bir $q$ içerir ve ispat biter.

$p \le p_0$ olsun. $M$ içinde çalışırız. Şu kümeyi alalım:
$$ E = \{(r, n, a) : r \le p, \ n \in \omega, \ a \in A, \ r \Vdash \dot{f}(\check{n}) = \check{a}\} . $$
@thm:fnam-definability gereğince bu, $M$'de bir kümedir. $\theta$'yı, $\mathcal{P}(\mathbb{P})$ ve $E$, $H(\theta)$'da olacak kadar büyük alın ve $\mathbb{P}, p, E \in X$ olan sayılabilir bir $X \preccurlyeq H(\theta)$ alın (@thm:lsk-downward). $q \le p$, $X$ için bir ana koşul olsun ve $Y = X \cap A$ olsun.

$G'$, $M$ üzerinde $q \in G'$ olan bir jenerik filtre olsun ve $n \in \omega$ olsun. Şu küme
$$ D_n = \{r \in \mathbb{P} : r \perp p, \text{ veya } (r, n, a) \in E \text{, en az bir değer için: } a\} $$
@lem:fnam-decide gereğince yoğundur. Bu küme $\mathbb{P}$, $p$, $E$ ve $n$'den tanımlanır, dolayısıyla $X$'tedir. $q$ bir ana koşul olduğundan bir $r \in G' \cap D_n \cap X$ vardır. Ayrıca $p \in G'$ olduğundan $r$, $p$ ile bağdaşır ve en az bir $a$ için $(r, n, a) \in E$ olur. Bu $a$ biriciktir, dolayısıyla $H(\theta)$'da $E$, $r$ ve $n$'den tanımlanır ve $X$'tedir. Demek ki $\dot{f}_{G'}(n) = a \in Y$ olur. Bu, iddiayı ispatlar.

Son cümle için $A = \omega_1^M$ alın. $f$'nin değerleri $M$'de sayılabilir olan bir kümededir. Bu yüzden $f$, $\omega_1^M$ üzerine örten değildir ve $\omega_1^M$, $M[G]$'de sayılamazdır.

*Madde 3.* $\dot{C}$ bir ad olsun ve $p_0 \in G$, $\dot{C}$'nin $\check{\omega}_1$'de bir club olmasını zorlasın. $\dot{C} \cap \check{S} \ne \emptyset$ önermesini zorlayan koşulların kümesinin $p_0$'ın altında yoğun olduğunu gösteririz. $p \le p_0$ olsun. $M$'de şu kümeyi alalım:
$$ E = \{(r, \beta, \gamma) : r \le p, \ \beta < \gamma < \omega_1, \ r \Vdash \check{\gamma} \in \dot{C}\} . $$
$\theta$'yı büyük alın. @prop:absm-submodels önermesinin 3. maddesi gereğince, $\mathbb{P}, p, E \in X$ olan sayılabilir $X \preccurlyeq H(\theta)$ için $\delta_X$'lerin kümesi bir club içerir. $S$, $M$'de durağandır, dolayısıyla $\delta = \delta_X \in S$ olan böyle bir $X$ vardır. $q \le p$, $X$ için bir ana koşul olsun. $q \Vdash \check{\delta} \in \dot{C}$ olduğunu iddia ediyoruz.

$G'$, $q \in G'$ olan bir jenerik filtre olsun ve $\beta < \delta$ olsun, yani $\beta \in X$. $r \perp p$ olan veya en az bir $\gamma$ için $(r, \beta, \gamma) \in E$ olan $r$'lerin kümesi yoğundur, çünkü $p$, $\dot{C}$'nin sınırsız olmasını zorlar. Bu küme $X$'tedir. Bu yüzden önceki gibi, $(r, \beta, \gamma) \in E$ olan bir $r \in G' \cap X$ ve bir $\gamma$ vardır. $X \preccurlyeq H(\theta)$ ve $r, \beta, E \in X$ olduğundan $\gamma \in X$ alabiliriz. O zaman $\beta < \gamma < \delta$ ve $\gamma \in \dot{C}_{G'}$ olur. Demek ki $\dot{C}_{G'} \cap \delta$, $\delta$ limit ordinalinde sınırsızdır. $\dot{C}_{G'}$ kapalı olduğundan $\delta \in \dot{C}_{G'}$ olur.
:::

Madde 3'ün ispatı $X$'in nasıl kullanıldığını iyi gösterir. $X$'in Mostowski çöküşünün $\omega_1$'i $\delta$'dır. Ana koşul, $X$'in $\dot{C}$'yi yeterince görmesini sağlar, öyle ki $\delta$ onun bir limiti olur.

::: remark rem:pcar-beyond-omega-one (ω₁'in ötesi)
Has bir kısmi sıralı küme $\omega_2$'yi çökertebilir; @ex:pcar-lost bunu $\sigma$-kapalı bir kısmi sıralı küme için gösterir. Demek ki has olmak yalnızca $\omega_1$ ile ilgilidir. Asıl kullanımı, art arda birçok kez zorlama yapılan uzun inşalardadır. Shelah, sayılabilir destekli böyle yinelemelerin has olma özelliğini koruduğunu ispatladı [@shelah1998]. Bölüm 9, has zorlama aksiyomuyla bu konuya geri döner.
:::

## Durağan bir kümenin içinde bir club

Durağan kümelerle ilgili maddenin bir bedeli vardır: has bir kısmi sıralı küme, $M$'nin durağan bir kümesini durağan olmayan bir küme yapamaz. Bazı yararlı kısmi sıralı kümeler bunu yapar. Bunlar has değildir ama yine de $\omega_1$'i koruyabilirler.

$S \subseteq \omega_1$ durağan olsun. Bir $C \subseteq S$ club'ı ekleyebilir miyiz? $S$, $M$'de bir club içeriyorsa yapacak bir şey yoktur. @thm:club-ulam teoreminden sonraki metne göre $\omega_1$'in ikişer ikişer ayrık $\aleph_1$ tane durağan alt kümesi vardır. Her birinin tümleyeni bir başkasını içerir, dolayısıyla o da durağandır. Demek ki hiçbir club içermeyen durağan $S$ kümeleri vardır. $C$'nin küçük parçalarıyla zorlarız. $\mathbb{C}_S$, en büyük elemanı olan bütün sayılabilir kapalı $c \subseteq S$ kümelerinin, $\emptyset$ ile birlikte, kümesi olsun. Burada kapalı, $c$'nin her yığılma noktasının $c$'de olması demektir. Sıralama *uç genişleme*dir: $c$, $d$'nin bir başlangıç parçasıysa, yani $c \subseteq d$ ise ve $d \setminus c$'nin bütün elemanları $c$'nin bütün elemanlarından büyükse, $d \le c$ olur.

::: theorem thm:pcar-club-shooting (Baumgartner, Harrington ve Kleinberg)
$S \in M$, $M$'de $\omega_1$'in durağan bir alt kümesi olsun ve $G$, $M$ üzerinde $\mathbb{C}_S^M$ üzerinde jenerik olsun. $C = \bigcup G$ olsun.

1. $M[G]$'de bulunan, $\omega$'dan $M$'nin bir kümesine giden her fonksiyon $M$'dedir. Dolayısıyla $\omega_1^{M[G]} = \omega_1^M$ olur ve yeni gerçek sayı yoktur.
2. $C$, $\omega_1$'de bir club'dır ve $C \subseteq S$ olur.
3. $\omega_1 \setminus S$, $M$'de durağansa, $M[G]$'de durağan değildir ve $\mathbb{C}_S$, $M$'de has değildir.
:::

::: proof
Madde 1 için, $\delta_X$'i $S$'de olan sayılabilir bir $X$'in içinde bir dizi kurar ve diziyi $\delta_X$ ile kapatırız.

$\beta < \omega_1$ için $E_\beta = \{c \in \mathbb{C}_S : \max c > \beta\}$ olsun. Bu küme açıktır. $\emptyset$ koşulunun maksimumu yoktur ve bu koşul $E_\beta$'da değildir. $E_\beta$ yoğundur, çünkü $S$ sınırsızdır: verilen $c$ için $s > \beta$ ve $s > \max c$ olan bir $s \in S$ alın. O zaman $c \cup \{s\}$, $E_\beta$'da bir koşuldur ve $c$'nin bir uç genişlemesidir.

*Madde 1.* $M$'de $\mathbb{C}_S$'nin $\omega_1$-dağılmalı olduğunu gösterir ve @prop:pcar-distributive önermesini kullanırız. $D_0, D_1, \dots$ açık yoğun kümeler, $p$ de bir koşul olsun. @prop:absm-submodels gereğince ve $S$ durağan olduğundan, büyük bir $\theta$ için, $S, \mathbb{C}_S, p, (D_n)_{n \in \omega} \in X$ ve $\delta = \delta_X \in S$ olan sayılabilir bir $X \preccurlyeq H(\theta)$ vardır. En küçük üst sınırı $\delta$ olan $\beta_0 < \beta_1 < \dots$ ordinallerini seçin. Bunlar $X$'tedir.

$p_0 = p$ olsun. $p_n \in X$ verildiğinde, $D_n \cap E_{\beta_n}$'de bir $p_{n + 1} \le p_n$ vardır, çünkü her iki küme de açık ve yoğundur. $X \preccurlyeq H(\theta)$ gereğince onu $X$'te alabiliriz. O zaman $\max p_{n + 1} \in X \cap \omega_1 = \delta$ olur, dolayısıyla $\beta_n < \max p_{n + 1} < \delta$ olur. Şu kümeyi alalım:
$$ q = \bigcup_{n \in \omega} p_n \cup \{\delta\} . $$
Bu, $S$'nin sayılabilir bir alt kümesidir, çünkü $\delta \in S$. En büyük elemanı $\delta$'dır. Kapalıdır: $\gamma < \delta$, $q$'nun bir yığılma noktası olsun. $\max p_n > \gamma$ olan bir $n$ vardır. $q$'nun $\gamma$'nın altındaki bütün elemanları $p_n$'dedir, çünkü sonraki kümeler $p_n$'nin uç genişlemeleridir. Dolayısıyla $\gamma \in p_n$ olur. Böylece $q$ bir koşuldur ve her $n$ için $q \le p_n$ olur. Demek ki her $n$ için $q \in D_n$ ve $q \le p$ olur.

*Madde 2.* Her $c \in G$, $S$'nin bir alt kümesidir, dolayısıyla $C \subseteq S$ olur. $E_\beta$'ların yoğunluğu gereğince $C$ kümesi $\omega_1$'de sınırsızdır. $G$'nin herhangi iki elemanının ortak bir uç genişlemesi vardır, dolayısıyla biri öbürünün bir başlangıç parçasıdır. Demek ki boş olmayan her $c \in G$ için $C \cap (\max c + 1) = c$ olur. $\gamma < \omega_1$, $C$'nin bir yığılma noktası olsun. $\max c > \gamma$ olan bir $c \in G$ alın. O zaman $\gamma$, $c$'nin bir yığılma noktasıdır, dolayısıyla $\gamma \in c \subseteq C$ olur.

*Madde 3.* $M[G]$'de $\omega_1 \setminus S$ kümesi $C$ club'ıyla kesişmez. Bu yüzden durağan değildir. $\mathbb{C}_S$, $M$'de has olsaydı, bu @thm:pcar-proper teoreminin 3. maddesiyle çelişirdi.
:::

@fig:pcar-club, madde 1'deki diziyi gösterir.

::: figure fig:pcar-club {fig=f9-pcar-club width=0.92}
$\omega_1$ doğrusu üzerinde $\mathbb{C}_S$'nin koşulları. Üst doğrudaki işaretler $S$'yi gösterir. Her koşul, $S$'nin noktalarından oluşan kapalı ve sayılabilir bir kümedir ve bir sonraki koşul yalnızca bunun ucuna noktalar ekler. Dizinin birleşiminin en küçük üst sınırı $\delta$'dır. Birleşim $\delta$ eklenerek kapatılabilir, çünkü $\delta$, $S$'dedir.
:::

$\omega_1 \setminus S$ durağansa $\mathbb{C}_S$ kısmi sıralı kümesi $\sigma$-kapalı değildir. Maksimumları bir $\delta \notin S$ noktasına yakınsayan bir dizinin alt sınırı yoktur. İspat, diziyi bu olmayacak şekilde özenle seçer. Demek ki $\mathbb{C}_S$, dağılmalı olan ve kapalı olmayan bir kısmi sıralı küme örneğidir.

::: check chk:pcar-proper
1. $\mathbb{P}$ sayılabilir olsun ve $X$, @def:pcar-proper tanımındaki gibi olsun. Neden $\mathbb{P} \subseteq X$ olur? Hangi koşullar ana koşuldur?
2. $p$, $X$'in bir elemanı olsun, $\mathbb{P}$ atomsuz ve $\sigma$-kapalı olsun. $p$, $X$ için bir ana koşul mudur?
3. @thm:pcar-club-shooting teoreminin ispatı, $S$'nin yalnızca sınırsız değil, durağan olduğunu nerede kullanır?
4. $S$, $\omega_1$'in altındaki limit ordinallerin kümesi olsun. $\mathbb{C}_S$ has mıdır?
:::
