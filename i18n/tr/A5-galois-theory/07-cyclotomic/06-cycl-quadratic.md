---
title: Kuadratik cisimler ve Abel genişlemeleri
source: content/A5-galois-theory/07-cyclotomic/06-cycl-quadratic.md
source_hash: "a7cc34c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p = 5$, $7$, $13$ ve $17$ için uzunluğu $(p - 1)/2$ olan periyotlar, $5$, $-7$, $13$ ve $17$ sayılarının karekökünü verdi. Bu kısım örüntüyü tek sayı olan her asal için ispatlar, sonra her kuadratik cismi bir siklotomik cismin içine yerleştirir. Sonda ifade edilen Kronecker-Weber teoremi, $\mathbb{Q}$'nun her Abel genişlemesi için aynı şeyi söyler.

## Q(ζ_p) cisminin kuadratik alt cismi

$p$ tek sayı olan bir asal olsun. $(\mathbb{Z}/p\mathbb{Z})^\times$ grubu devirlidir ve mertebesi olan $p - 1$ çift bir sayıdır. Bu yüzden indeksi 2 olan tek bir alt grubu vardır: kareler kümesi $S$. Dolayısıyla $\mathbb{Q}(\zeta_p)$ cisminin tek bir kuadratik alt cismi vardır. $a \in S$ için $\chi(a) = 1$, diğer durumlarda $\chi(a) = -1$ tanımlayın. O zaman $\chi$, çekirdeği $S$ olan ve $\{\pm 1\}$ grubuna giden örten bir homomorfizmadır ve $\chi(-1) = (-1)^{(p-1)/2}$ olur. Son eşitlik şu nedenle doğrudur: bir üreteç $g$ için $-1 = g^{(p-1)/2}$ olur ve $g^k$ elemanı ancak ve ancak $k$ çift ise $S$ içinde bulunur.

::: proposition prop:cycl-quadratic-subfield (Kuadratik alt cisim) {lean="none: the statement needs the square of a Gauss sum and the quadratic subfield of Q(zeta_p), which is left to a later pass"}
$p$ tek sayı olan bir asal, $\zeta = \zeta_p$ ve $p^* = (-1)^{(p-1)/2}p$ olsun. $\eta_0$ ve $\eta_1$, sırasıyla kareler $a$ üzerinden ve kare olmayanlar üzerinden alınan $\zeta^a$ toplamları olsun ve $\tau = \eta_0 - \eta_1$ olsun. O zaman $\tau^2 = p^*$ olur. Dolayısıyla $\mathbb{Q}(\zeta_p)$ cisminin kuadratik alt cismi $\mathbb{Q}(\sqrt{p^*})$ cismidir.
:::

::: proof
$\tau = \sum_{a} \chi(a)\zeta^a$ yazın; toplam $a = 1, \dots, p - 1$ üzerindendir. O zaman
$$ \tau^2 = \sum_{a, b} \chi(a)\chi(b)\zeta^{a + b} = \sum_{a, t} \chi(a^2t)\zeta^{a(1 + t)} = \sum_{t} \chi(t) \sum_{a} \zeta^{a(1 + t)} , $$
olur; burada $b = at$ koyduk ve $\chi(a^2t) = \chi(t)$ eşitliğini kullandık. İçteki toplam $t = -1$ iken $p - 1$, diğer durumlarda $-1$'dir, çünkü o zaman $a(1 + t)$ sıfırdan farklı bütün sınıfları dolaşır. $\chi(t)$ değerlerinin tüm $t$ üzerindeki toplamı 0'dır, dolayısıyla $t \neq -1$ üzerindeki toplam $-\chi(-1)$ olur. Böylece
$$ \tau^2 = \chi(-1)(p - 1) + \chi(-1) = \chi(-1)p = p^* . $$
Şimdi $\eta_0 + \eta_1 = -1$ olduğundan $\tau = 2\eta_0 + 1$ olur. @prop:cycl-periods-fixed gereğince $\mathbb{Q}(\eta_0)$, $S$'nin sabit cismidir, yani kuadratik alt cisimdir. Bu cisim $\mathbb{Q}(\tau) = \mathbb{Q}(\sqrt{p^*})$ cismine eşittir.
:::

Böylece $\eta_0 = (-1 \pm \sqrt{p^*})/2$ olur ve bu, $x^2 + x + (1 - p^*)/4$ polinomunun bir köküdür. $p = 13$ için $p^* = 13$ ve $\eta_0$, $x^2 + x - 3$ polinomunun bir köküdür (@fig:cycl-quadratic-period). $p = 7$ için $p^* = -7$ ve @sec:cycl-galois kısmındaki gibi $\eta_0 = (-1 + \sqrt{-7})/2$ olur. $p^*$ sayısının işareti $\chi(-1)$ değerinin işaretidir: $p \equiv 1 \pmod 4$ iken $+$, $p \equiv 3 \pmod 4$ iken $-$ olur.

::: figure fig:cycl-quadratic-period {fig=a5-cycl-quadratic-period width=0.9}
$\zeta = e^{2\pi i/13}$ için on iki kök $\zeta^a$. $a = 1, 3, 4, 9, 10, 12$ kareleri koyu, diğerleri açık renklidir. $-1$ sayısı 13 modülünde bir kare olduğundan iki kümenin toplamları gerçektir ve gerçek eksen üzerindeki $(-1 \pm \sqrt{13})/2$ noktalarıdır.
:::

::: pitfall pit:cycl-sqrt-p (p'nin karekökü Q(ζ_p) içinde olmak zorunda değildir)
$\mathbb{Q}(\zeta_7)$ cismi $\sqrt{-7}$ sayısını içerir ama $\sqrt 7$ sayısını içermez. Tek kuadratik alt cismi $\mathbb{Q}(\sqrt{-7})$ cismidir ve $\sqrt 7 \notin \mathbb{Q}(\sqrt{-7})$ olur. $\mathbb{Q}(\sqrt 7)$ cismi $\mathbb{Q}(\zeta_{28})$ içinde bulunur, çünkü işaret farkıyla $\sqrt 7 = -i\sqrt{-7}$ ve $i = \zeta_{28}^7$ olur.
:::

::: corollary cor:cycl-quadratic-cyclotomic (Her kuadratik cisim siklotomiktir) {lean="none: the proof is long and is left to a later pass"}
$d \neq 0, 1$ karesiz bir tam sayı olsun. O zaman $\mathbb{Q}(\sqrt d) \subseteq \mathbb{Q}(\zeta_{4\lvert d\rvert})$ olur.
:::

::: proof
$\lvert d\rvert = 2^k p_1 \cdots p_r$ yazın; burada $k \in \{0, 1\}$ ve $p_j$ tek sayı olan, birbirinden farklı asallardır. O zaman $\sqrt d$, işaret farkıyla, $i$, $\sqrt 2$ ve $\sqrt{p_j^*}$ sayılarından bazılarının çarpımıdır. Burada $i = \zeta_4$ olur, $\sqrt 2 = \zeta_8 + \zeta_8^{-1}$ yalnızca $k = 1$ iken kullanılır ve $\sqrt{p_j^*} \in \mathbb{Q}(\zeta_{p_j})$ olur. Bunların hepsi $\mathbb{Q}(\zeta_{4\lvert d\rvert})$ içinde bulunur, çünkü $4$, $p_j$ ve $k = 1$ iken $8$ sayıları $4\lvert d\rvert$ sayısını böler.
:::

## Abel genişlemeleri

::: definition def:cycl-abelian-extension (Abel genişlemesi)
Galois grubu $\operatorname{Gal}(L/K)$ değişmeli olan sonlu bir Galois genişlemesi $L/K$ için, bu genişlemeye **Abel genişlemesi** (abelian extension) denir.
:::

::: lean def:cycl-abelian-extension
:::

$\mathbb{Q}(\zeta_n)$ cisminin her alt cismi $E$, $\mathbb{Q}$ üzerinde bir Abel genişlemesidir. Grubu, @thm:ftgt-fundamental teoreminin 3. maddesi gereğince, değişmeli $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunun bir bölüm grubudur. Kuadratik cisimler, $\mathbb{Q}(\cos(2\pi/7))$ ve $\mathbb{Q}(\zeta_{17})$ içindeki 4. dereceden $\mathbb{Q}(\xi_0)$ cismi örnektir. $x^3 - 2$ polinomunun parçalanma cismi bir Abel genişlemesi değildir: grubu $S_3$'tür (@prop:ftgt-s3). Bu yüzden hiçbir siklotomik cismin içinde bulunmaz.

Karşıtı çok daha zordur. Kronecker bunu 1853'te ifade etti, Weber 1886'da eksikleri olan bir ispat yayımladı ve Hilbert ilk tam ispatı 1896'da verdi. Bir ispat için sayı cisimlerinin aritmetiği gerekir ve bu, bu cildin kapsamı dışındadır.

::: theorem thm:cycl-kronecker-weber (Kronecker-Weber teoremi) {lean="none: the Kronecker-Weber theorem is not in Mathlib, and its proof is beyond this volume"}
$\mathbb{Q}$ üzerindeki her sonlu Abel genişlemesi, bir $n$ için $\mathbb{Q}(\zeta_n)$ siklotomik cisminin içinde bulunur.
:::

Burada ispatsız ifade edilen bu sonuca **Kronecker-Weber teoremi** (Kronecker-Weber theorem) denir. $\mathbb{Q}$ dışındaki bir cisim üzerinde teorem geçerli değildir. Bölüm 8'deki teoriye göre $\mathbb{Q}(i)(\sqrt[4]{2})$, $\mathbb{Q}(i)$ üzerinde 4. dereceden bir devirli genişlemedir. Bu cisim hiçbir $\mathbb{Q}(i, \zeta_n)$ cisminin içinde bulunmaz, çünkü $\mathbb{Q}(\sqrt[4]{2})$ cismi $\mathbb{Q}$ üzerinde Galois değildir. Diğer cisimlerin Abel genişlemelerini betimlemek, sınıf cismi teorisinin konusudur.

::: check chk:cycl-quadratic
1. $p = 3, 5, 11, 13$ için $p^*$ sayısını ve $\mathbb{Q}(\zeta_{11})$ cisminin kuadratik alt cismini bulun.
2. @cor:cycl-quadratic-cyclotomic ve @prop:cycl-compositum sonuçlarını kullanarak $\sqrt{-5} \in \mathbb{Q}(\zeta_n)$ olacak en küçük $n$ sayısını bulun.
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cismi $\mathbb{Q}$ üzerinde bir Abel genişlemesi midir? $\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\zeta_n)$ olacak bir $n$ bulun.
:::
