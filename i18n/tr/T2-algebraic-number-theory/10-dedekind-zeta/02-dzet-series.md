---
title: "Dirichlet serileri"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/02-dzet-series.md
source_hash: "01718854"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N5'in $\zeta(s) = \sum m^{-s}$ zeta fonksiyonunun $s = 1$'de rezidüsü $1$ olan bir kutbu vardır. İlk $m$ katsayısının toplamı $m$'dir. Bunun bir rastlantı olmadığını gösteriyoruz: katsayıların toplamı yaklaşık $cm$ olduğunda serinin $1$'de rezidüsü $c$ olan bir kutbu vardır.

## Yarı düzlemler

::: definition def:dzet-dirichlet-series (Dirichlet serisi)
Karmaşık $a_m$ katsayıları ve karmaşık bir $s$ değişkeni ile
$$ f(s) = \sum_{m=1}^{\infty} \frac{a_m}{m^s}, \qquad m^s = e^{s\log m} , $$
biçimindeki bir seriye **Dirichlet serisi** (Dirichlet series) denir.
:::

::: lean def:dzet-dirichlet-series
:::

$s$'nin gerçek kısmı için $\operatorname{Re} s$ yazıyoruz. $m^{-s}$'nin mutlak değeri $m^{-\operatorname{Re} s}$'dir. Bir kuvvet serisi bir diskte yakınsar. Bir Dirichlet serisi için diskin yerini bir yarı düzlem alır ve tek bir noktadaki yakınsaklık, o noktanın sağındaki yarı düzlemin tamamında yakınsaklık verir.

::: proposition prop:dzet-half-plane (Bir yarı düzlemde yakınsaklık) {lean="none: convergence from bounds on the signed partial sums is not in Mathlib, whose test for L-series bounds the sums of the absolute values"}
$A(m) = a_1 + \dots + a_m$ olsun.

1. Her $m \geq 1$ için $\lvert A(m) \rvert \leq Cm^b$ olan $C$ ve $b \geq 0$ gerçek sayıları olduğunu varsayın. O zaman $\sum a_mm^{-s}$ serisi $\operatorname{Re} s > b$ olan her $s$ için yakınsar. Yakınsaklık bu yarı düzlemin kompakt alt kümeleri üzerinde düzgündür ve toplam orada holomorftur.
2. Serinin tek bir $s_0$ noktasında yakınsadığını varsayın. O zaman $\operatorname{Re} s > \operatorname{Re} s_0$ olan her $s$ için, bu yarı düzlemin kompakt alt kümeleri üzerinde düzgün olarak, yakınsar.
:::

@exr:dzet-half-plane ispatı ister. İspat, kısmi toplama yöntemini ve Weierstrass teoremini (N5, @thm:cif-weierstrass) kullanır.

Yarı düzlem, $\sum m!\,m^{-s}$ için olduğu gibi boş olabilir ve $\sum m^{-s}/m!$ için olduğu gibi bütün düzlem olabilir. Yakınsaklık mutlak olmayabilir. $a_m = (-1)^{m-1}$ için $A(m)$ toplamları $1$ ve $0$'dır, dolayısıyla $\sum (-1)^{m-1}m^{-s}$, $\operatorname{Re} s > 0$ için yakınsar. Yalnızca $\operatorname{Re} s > 1$ için mutlak yakınsar. Bütün $a_m$'ler gerçek ve $a_m \geq 0$ ise gerçek bir $s_0$ noktasındaki yakınsaklık, $\operatorname{Re} s \geq s_0$ için mutlak yakınsaklık verir.

Mutlak yakınsayan iki seri çarpılabilir. $m^{-s}m'^{-s} = (mm')^{-s}$ olduğundan şunu elde ederiz:
$$ \sum_{m=1}^{\infty}\frac{a_m}{m^s} \cdot \sum_{m=1}^{\infty}\frac{b_m}{m^s} = \sum_{m=1}^{\infty}\frac{c_m}{m^s}, \qquad c_m = \sum_{d \mid m} a_db_{m/d} . $$ {#eq:dzet-product}
Demek ki @eq:dzet-gauss-coefficients, $\operatorname{Re} s > 1$ için $\sum a_mm^{-s}$'nin, $\zeta(s)$ ile $\sum \chi_{-4}(m)m^{-s}$'nin çarpımı olduğunu söyler.

## Bir sayımdan bir kutba

::: theorem thm:dzet-tauberian-easy (Katsayıların ortalaması rezidüdür) {lean="none: Mathlib has the limit only along the real axis, but not the holomorphic continuation"}
$\sum a_mm^{-s}$ bir Dirichlet serisi ve $A(m) = a_1 + \dots + a_m$ olsun. Karmaşık bir $c$ sayısı ve $0 \leq b < 1$ olan $C$ ve $b$ gerçek sayıları olduğunu ve şunun geçerli olduğunu varsayın:
$$ \lvert A(m) - cm \rvert \leq Cm^b \qquad \text{şu sayıların her biri için: } m \geq 1 . $$
O zaman seri $\operatorname{Re} s > 1$ için holomorf bir $f$ fonksiyonuna yakınsar ve
$$ f(s) - \frac{c}{s - 1} $$
$\operatorname{Re} s > b$ yarı düzlemi üzerinde holomorf bir fonksiyona genişler. Demek ki $c \neq 0$ için $f$ fonksiyonunun $s = 1$'de rezidüsü $c$ olan bir basit kutbu vardır, $c = 0$ için ise $f$, $s = 1$'de holomorftur.
:::

::: proof
$m^b \leq m$ olduğundan $m \geq 1$ için $\lvert A(m) \rvert \leq (\lvert c \rvert + C)m$ olur. Demek ki @prop:dzet-half-plane önermesinin 1. maddesi gereğince seri $\operatorname{Re} s > 1$ için yakınsar. Bu yarı düzlemde $\zeta(s)$'nin serisi de yakınsar ve şu geçerlidir:
$$ f(s) = c\,\zeta(s) + \sum_{m=1}^{\infty}\frac{a_m - c}{m^s} . $$ {#eq:dzet-split}
Son serinin ilk $m$ katsayısının toplamı $A(m) - cm$'dir. @prop:dzet-half-plane önermesinin 1. maddesi gereğince bu seri $\operatorname{Re} s > b$ için yakınsar ve toplamı orada holomorftur. $\zeta(s) - \frac{1}{s-1}$ fonksiyonu $\operatorname{Re} s > 0$ üzerinde holomorf bir fonksiyona genişler (N5, @thm:gz-zeta-continuation). $b \geq 0$ olduğundan $\operatorname{Re} s > b$ üzerinde holomorftur. @eq:dzet-split gereğince $f(s) - \frac{c}{s-1}$ fonksiyonu, bu genişlemenin $c$ katı artı son seridir.
:::

Sınır, $1$'in altında bir $b$ üssüyle geçerli olmalıdır. $A(m)/m \to c$ olmasından, $\operatorname{Re} s > 1$'den daha büyük bir yarı düzlem elde etmeyiz. Geri dönüş yolu, bir kutuptan $A(m)$ toplamlarına, daha zordur. O türden teoremlere *Tauber türü* teoremler denir.

::: example ex:dzet-three-series (Üç rezidü)
1. $a_m = 1$ için $c = 1$ ve $b = 0$'dır. Bu, zeta fonksiyonudur.
2. $m$ bir kare olduğunda $a_m = 1$, aksi hâlde $0$ olsun. O zaman $A(m) = \lfloor\sqrt m\rfloor$ olur, dolayısıyla $c = 0$ ve $b = \frac12$'dir. Seri $\zeta(2s)$'dir ve $s = \frac12$'de bir kutbu vardır. Demek ki teoremin $\operatorname{Re} s > b$ yarı düzlemi olabileceklerin en iyisi olabilir.
3. $a_m$, $\mathbb{Z}[i]$'de normu $m$ olan ideallerin sayısı olsun. @sec:dzet-opening gereğince teorem $c = \pi/4$ ve $b = \frac12$ ile geçerlidir. $f(s) = \zeta(s)\sum\chi_{-4}(m)m^{-s}$ fonksiyonunun $s = 1$'deki rezidüsü $\pi/4$'tür. $\zeta(s)$'nin rezidüsü $1$'dir. Demek ki ikinci çarpanın $s = 1$'deki değeri $\pi/4$'tür ve bu, bir kez daha Leibniz serisidir.
:::

Üçüncü örnek bütün bölümün kalıbıdır. Geometri idealleri sayar ve bir rezidü verir. Asallar aynı fonksiyonu çarpanlarına ayırır ve aynı rezidü için başka bir ifade verir.

::: check chk:dzet-series
1. $\sum \chi_{-4}(m)m^{-s}$ hangi gerçek $s$ için yakınsar, hangileri için mutlak yakınsar?
2. Çift $m$ için $a_m = 2$, tek sayı olan $m$ için $a_m = 0$ olsun. @thm:dzet-tauberian-easy teoremindeki $c$ ve $b$'yi bulun ve $f(s)$'yi $\zeta(s)$ ile yazın.
3. Her $m$ için $b_m = 1$ olsun. $\sum b_mm^{-s}$'nin kendisiyle çarpımının katsayıları nelerdir?
:::
