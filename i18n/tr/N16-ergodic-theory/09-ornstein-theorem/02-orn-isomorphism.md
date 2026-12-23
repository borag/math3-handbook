---
title: "İki sistem ne zaman aynıdır"
source: content/N16-ergodic-theory/09-ornstein-theorem/02-orn-isomorphism.md
source_hash: "2d529ce9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki bölümlerde iki sistem, @eq:kpm-isomorphic içindeki gibi, aralarındaki bir dönüşüm sıfır ölçülü kümeler farkıyla birebir ise izomorftu. İşte @def:mps-factor üzerine kurulan tam tanım.

::: definition def:orn-isomorphism (İzomorfizma)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ birer sistem olsun. $X'$'nden $\nu(Y') = 1$ olan bir $Y' \in \mathcal{C}$ kümesine birebir örten olan ve $Y' \to X'$ tersi ölçülebilir olan bir $\varphi : X' \to Y$ çarpan dönüşümüne **sistemlerin izomorfizması** (isomorphism of systems) denir. Böyle bir dönüşüm varsa iki sistem izomorftur.
:::

$S\varphi(x) = \varphi(Tx)$ olduğundan $Y' = \varphi(X')$ kümesi $SY' \subseteq Y'$ koşulunu sağlar. Demek ki $\varphi^{-1}$, $Y$'den $X$'e bir izomorfizmadır. $\psi : Y'' \to Z$ başka bir izomorfizma ise $\psi \circ \varphi$, $T$'nin kendi içine götürdüğü $\varphi^{-1}(Y'')$ kümesi üzerinde bir izomorfizmadır. Dolayısıyla “izomorf olmak” bir denklik bağıntısıdır. Standart uzaylarda tersin kontrol edilmesi gerekmez. Bir $\varphi$ çarpan dönüşümü $X'$ üzerinde birebir olsun. O zaman @lem:mps-inverse, $\varphi(X_1)$ ölçülebilir ve $\varphi^{-1}$ onun üzerinde ölçülebilir olacak biçimde, ölçüsü $1$ olan bir $X_1 \subseteq X'$ kümesi verir. $X_2 = \bigcap_{n \ge 0} T^{-n}X_1$ kümesinin ölçüsü $1$'dir ve $\varphi$ onun üzerinde bir izomorfizmadır.

## Noktalar yerine kümeler

Çoğu zaman, noktaların bir dönüşümünü bilmeden önce kümelerin nasıl hareket ettiğini biliriz. $B \in \mathcal{B}$ için $[B]$, $\mathcal{B}$'nin $B$'den sıfır ölçülü bir küme kadar farklı olan kümelerinin sınıfı olsun. Sınıflar, kümelerin işlemleriyle ve $\mu$ sayısıyla birlikte, $\widehat{\mathcal{B}}$ *ölçü cebirini* oluşturur. İşlemler, bir seferde sayılabilir çoklukta küme için iyi tanımlıdır.

::: proposition prop:orn-measure-algebra (Kümelerden noktalara)
$(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$, ergodik olsun ya da olmasın, standart uzaylar üzerinde birer sistem olsun. $\Phi : \widehat{\mathcal{C}} \to \widehat{\mathcal{B}}$; tümleyenleri, sayılabilir birleşimleri ve ölçüyü koruyan ve $\Phi \circ S^{-1} = T^{-1} \circ \Phi$ olan bir dönüşüm olsun.

1. $X$'ten $Y$'ye öyle bir $\varphi$ çarpan dönüşümü vardır ki her $C \in \mathcal{C}$ için $\Phi[C] = [\varphi^{-1}C]$ olur. Böyle iki dönüşüm hemen her yerde aynıdır.
2. $\Phi$ örten ise $\varphi$, ölçüsü $1$ olan bir küme üzerinde bir izomorfizmadır. Tersine, her $\varphi$ izomorfizması örten bir $\Phi$ dönüşümü verir.
:::

Burada 1. maddeyi ispatlıyoruz. 2. madde @exr:orn-algebra alıştırmasıdır. $Y$'nin her noktası sıfırlardan ve birlerden oluşan bir adres alır ve $\varphi(x)$'in adresini $x$'i içeren kümelerden okuruz.

::: proof
@def:mps-standard gereğince $\mathcal{C}$ içinde, $\mathcal{C}$'yi üreten ve $Y$'nin noktalarını ayıran $C_1, C_2, \dots$ kümeleri vardır. $\kappa : Y \to \{0, 1\}^{\mathbb{N}}$ dönüşümünün koordinatları $1_{C_1}(y), 1_{C_2}(y), \dots$ olsun. Bu dönüşüm birebir ve ölçülebilirdir. @lem:mps-inverse gereğince $\nu(Y_1) = 1$ olan öyle bir $Y_1$ kümesi vardır ki $\kappa(Y_1)$ bir Borel kümesidir ve $\kappa^{-1}$ onun üzerinde ölçülebilirdir.

$\Phi[C_i]$ sınıflarında $B_i$ kümeleri seçin ve $\psi(x)$'in koordinatları $1_{B_i}(x)$ olsun. Sonlu sayıda $i$ indisi ve her biri için $C_i$'den ya da tümleyeninden birini seçip sabit tutun. $\Phi$ işlemleri ve ölçüyü koruduğundan, bu kümelerin kesişimi ile $B_i$'lerin buna karşılık gelen kesişiminin ölçüsü aynıdır. Demek ki $\kappa_*\nu$ ve $\psi_*\mu$, $\{0, 1\}^{\mathbb{N}}$'nin silindirleri üzerinde aynıdır ve @thm:salg-uniqueness gereğince eşittirler. Dolayısıyla hemen hemen her $x$ için $\psi(x) \in \kappa(Y_1)$'dir. Bu küme üzerinde $\varphi = \kappa^{-1} \circ \psi$ olsun, başka yerde ise $\varphi$ sabit olsun.

*Kümeler.* Hemen hemen her $x$ için, ancak ve ancak $x \in B_i$ ise $\varphi(x) \in C_i$ olur. Demek ki $[\varphi^{-1}C_i] = \Phi[C_i]$'dir. $[\varphi^{-1}C] = \Phi[C]$ olan $C$ kümeleri, $C_i$'leri içeren bir σ-cebir oluşturur, dolayısıyla bu σ-cebir $\mathcal{C}$'dir. Özellikle $\varphi_*\mu = \nu$'dür.

*Dönüşümler.* Her $i$ için $(\varphi \circ T)^{-1}C_i$'nin sınıfı $T^{-1}\Phi[C_i]$, $(S \circ \varphi)^{-1}C_i$'ninki ise $\Phi[S^{-1}C_i]$'dir. Bunlar varsayım gereği eşittir. Demek ki sıfır ölçülü tek bir kümenin dışında $\varphi(Tx)$ ve $S\varphi(x)$ noktaları, bütün $i$ için, aynı $C_i$ kümelerindedir. Bu kümeler noktaları ayırdığından hemen her yerde $\varphi(Tx) = S\varphi(x)$'tir. @def:mps-factor tanımından sonraki metne göre $\varphi$, ölçüsü $1$ olan bir $X'$ kümesi üzerinde bir çarpan dönüşümüdür. $\varphi'$, $\Phi$ için başka bir dönüşüm ise, $\varphi^{-1}C_i$ ve $\varphi'^{-1}C_i$ kümeleriyle aynı akıl yürütme hemen her yerde $\varphi = \varphi'$ verir.
:::

## Şimdiye kadarki değişmezler

Değişmez, izomorf sistemlerin paylaştığı bir özellik ya da sayıdır. Yalnızca kümeleri, ölçüleri ve $T^{-1}$'i kullanan her kavram bir değişmezdir. İşte şimdiye kadarki liste.

- Ergodik olmak, her türden karıştırıcı olmak (@thm:wmx-forms) ve üniter dönüşümler farkıyla $U_T$ operatörü (@thm:kpm-lebesgue). Bunlar dönmeleri Bernoulli kaydırmalarından ayırır, ama iki Bernoulli kaydırmasını ayırmaz.
- Özdeğerler. Bunlar @thm:kpm-halmos-von-neumann gereğince ayrık spektrumlu ergodik sistemler için her şeye karar verir, Bernoulli kaydırmaları hakkında ise hiçbir şey söylemez.
- Entropi (@prop:kse-invariant). Her dönme için $0$'dır. Bu bölüm, sonlu sayıda sembolü olan iki yönlü Bernoulli kaydırmaları için entropinin her şeye karar verdiğini, ifade edilen tek bir lemmadan yola çıkarak gösterir.

## Fırıncı dönüşümü bir paradır

Fırıncı dönüşümü, $[0, 1)^2$ karesi üzerinde $d = \lfloor 2x \rfloor$ ile $B(x, y) = (2x - d, \frac{y + d}{2})$ dönüşümüdür. @prop:mps-baker gereğince ikiye katlama dönüşümünün doğal genişlemesidir.

::: proposition prop:orn-baker (Kaydırma olarak fırıncı dönüşümü)
$m$ alan ölçüsüyle fırıncı dönüşümü, $(\frac12, \frac12)$'nin kaydırmasına izomorftur.
:::

::: proof
$z \in \{0, 1\}^{\mathbb{Z}}$ için $\varphi(z)$, koordinatları $\sum_{i \ge 0} z_i 2^{-i-1}$ ve $\sum_{i \ge 1} z_{-i} 2^{-i}$ olan nokta olsun. $Z'$, bir yerden sonra hep $1$ olan $z$'ler ile bir yere kadar hep $1$ olan $z$'ler dışındaki bütün $z$'lerin kümesi olsun. Tümleyeni sıfır ölçülü kümelerin sayılabilir bir birleşimidir ve $\sigma Z' = Z'$'dir. $[0, 1)$ içindeki her sayının, birlerle bitmeyen tam olarak bir tane ikili açılımı vardır. Demek ki $\varphi$, $Z'$'nden $[0, 1)^2$'ye birebir örtendir ve tersi basamakları verir; bunlar ölçülebilir fonksiyonlardır. $\varphi$'nin iki koordinatı farklı semboller kullandığından bağımsızdır. @thm:fub-binary-digits gereğince her birinin dağılımı düzgündür. Dolayısıyla $\varphi$, kaydırmanın ölçüsünü $m$'ye çevirir.

$(x, y) = \varphi(z)$ olsun. O zaman $\lfloor 2x \rfloor = z_0$'dır. $2x - z_0$'ın basamakları $z_1, z_2, \dots$, $\frac{y + z_0}{2}$'nin basamakları ise $z_0, z_{-1}, z_{-2}, \dots$'dir. $(\sigma z)_i = z_{i+1}$ olduğundan bunlar $\varphi(\sigma z)$'nin basamaklarıdır. Demek ki $B\varphi(z) = \varphi(\sigma z)$'dir.
:::

@fig:orn-baker içinde noktanın koordinatları $x = 0.1011_2 = \frac{11}{16}$ ve $y = 0.011_2 = \frac38$'dir. Görüntüsü $(\frac38, \frac{11}{16})$'dır.

::: figure fig:orn-baker {fig=n16-orn-baker width=0.95}
Karenin bir noktası, dizi olarak. $x$'in basamakları $0$ yerinden başlayan sembollerdir, $y$'ninkiler ise geriye doğru okunan önceki sembollerdir. Fırıncı dönüşümü yalnızca aralarındaki işareti taşır.
:::

Zamanın iki yönü de önemlidir. @sec:orn-opening kısmındaki dağılımların tek yönlü kaydırmalarının entropileri de aynıdır, ama bu kaydırmalar izomorf değildir: her noktanın birincisi altında $4$, ikincisi altında $5$ ters görüntüsü vardır (@exr:orn-one-sided). Demek ki bu bölümün teoremleri tersinir sistemler hakkındadır.

::: check chk:orn-isomorphism
1. Fırıncı dönüşümü kendi tersine izomorf mudur?
2. @prop:orn-measure-algebra ispatı neden $\mathcal{C}$'nin bütün kümelerini değil de sayılabilir çoklukta $C_i$ kümesini kullanır?
3. $\varphi$, $(\frac12, \frac12)$'nin kaydırmasından kendisine bir çarpan dönüşümü olsun. $\varphi$ bir izomorfizma olmak zorunda mıdır? $\varphi(z)_i = z_i + z_{i+1} \bmod 2$ dönüşümünü düşünün.
:::
