---
title: "Örnekler ve dualler"
source: content/A9-lie-algebras/11-highest-weight-modules/07-hwm-examples.md
source_hash: "634bf068"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{g}$'nin rankı iki olduğunda $L(a\omega_1 + b\omega_2)$ için $L(a, b)$ yazarız.

## $\mathfrak{sl}_n$'nin modülleri

$\mathfrak{sl}_3$ için $\omega_1 = \varepsilon_1$ ve $\omega_2 = \varepsilon_1 + \varepsilon_2 = -\varepsilon_3$'tür. @sec:hwm-opening kısmındaki resimler $L(1, 0) \cong \mathbb{C}^3$ ve $L(0, 1) \cong (\mathbb{C}^3)^*$ verir. $\alpha_1 + \alpha_2 = \omega_1 + \omega_2$ olduğundan adjoint modül $L(1, 1)$'dir. @ex:hwm-sym2 örneğindeki simetrik kare $L(2, 0)$'dır.

Daha büyük $n$ için temel ağırlıklar dış kuvvetlere aittir (@def:wedge-exterior-power). $\mathfrak{sl}_n$ cebiri $\Lambda^k\mathbb{C}^n$ üzerinde $x(v_1 \wedge \dots \wedge v_k) = \sum_i v_1 \wedge \dots \wedge xv_i \wedge \dots \wedge v_k$ ile etki eder.

::: proposition prop:hwm-sl-n-fundamental ($\mathfrak{sl}_n$'nin temel modülleri) {lean="none: needs exterior powers as modules of sl n and the theorem of the highest weight; Mathlib has neither"}
$n \geq 2$ ve $1 \leq k \leq n - 1$ olsun. O zaman $\mathfrak{sl}_n$-modülleri olarak $L(\omega_k) \cong \Lambda^k\mathbb{C}^n$'dir. Boyutu $\binom{n}{k}$'dir, bütün katlılıklar $1$'dir ve $W = S_n$ ağırlıkları geçişli biçimde permüte eder.
:::

::: proof
@thm:wedge-basis gereğince, $\{1, \dots, n\}$'nin $k$ elemanlı $S$ alt kümeleri için $e_S$ vektörleri bir taban oluşturur. $e_S$'nin ağırlığı $\varepsilon_S = \sum_{i \in S} \varepsilon_i$'dir. $\varepsilon_i$'ler arasında $H$ üzerindeki biricik bağıntı, toplamlarının $0$ olmasıdır. $H$ üzerinde $\varepsilon_S = \varepsilon_T$ ise $\varepsilon_S - \varepsilon_T$, $\varepsilon_1 + \dots + \varepsilon_n$'nin, katsayılarının toplamı $k - k = 0$ olan bir katıdır, dolayısıyla $S = T$'dir. Buradan her ağırlık uzayının boyutu $1$'dir.

$i \in S$ ve $j \notin S$ ise $E_{ji}e_S = \pm e_T$'dir; burada $T$, $S$'nin, $i$'nin yerine $j$ konmuş hâlidir. Böyle adımlar $S$'den $k$ elemanlı her alt kümeye götürür. $N \neq 0$ bir alt modül olsun. $N$ ağırlık uzaylarının bir toplamıdır, dolayısıyla bir $e_S$'yi, o zaman da hepsini içerir. Demek ki $\Lambda^k\mathbb{C}^n$ indirgenemezdir. $S = \{1, \dots, k\}$ ve $i < j$ için $E_{ij}e_S = 0$'dır. Demek ki $e_S$, ağırlığı $\varepsilon_1 + \dots + \varepsilon_k = \omega_k$ olan bir en yüksek ağırlık vektörüdür. $S_n$ grubu $\varepsilon_i$'leri permüte eder ve $k$ elemanlı alt kümeler üzerinde geçişlidir.
:::

## Katlılıklar

@prop:hwm-weight-set, $L(\lambda)$'nın ağırlıklarını verir, ama katlılıklarını vermez. Doğrudan bir yöntem şu olguyu kullanır: $L(\lambda)$'da, ağırlığı $\nu \neq \lambda$ olan ve bütün $e_j$'lerin sıfırladığı bir vektör $0$'dır. Çünkü değilse bir en yüksek ağırlık vektörüdür ve bir has alt modül üretir. Demek ki ağırlığı $\nu$ olan bir $w$ vektörü, $e_1w, \dots, e_\ell w$ vektörleri bilindiğinde bilinir. @lem:hwm-generators gereğince, $u$'nun ağırlığı $\nu + \alpha_i$ olmak üzere $f_iu$ vektörleri $L(\lambda)_\nu$'yü gerer. $e_jf_iu$ görüntüleri $[e_j, f_i] = \delta_{ij}h_i$'den çıkar. $i \neq j$ için bu, $\alpha_j - \alpha_i$ bir kök olmadığı için geçerlidir. Demek ki ağırlık uzaylarını $\lambda$'dan aşağıya doğru, düzey düzey, her ağırlık için bir rank hesabıyla hesaplayabiliriz. `examples/A9/weights` içindeki `Multiplicities` fonksiyonu bunu kesin kesirlerle yapar. Bölüm 12, katlılıklar için iki ve boyut için bir formül ispatlar.

::: example ex:hwm-27 ($\mathfrak{sl}_3$'ün boyutu $27$ olan bir modülü)
$\lambda = 2\omega_1 + 2\omega_2$ olsun. @ex:hwm-dominant gereğince $19$ ağırlık beş yörüngedir. Program $(2, 2)$, $(3, 0)$ ve $(0, 3)$ için $1$, sonra $(1, 1)$ için $2$ ve $(0, 0)$ için $3$ katlılığını verir. Demek ki $\dim L(2, 2) = 12 \cdot 1 + 6 \cdot 2 + 1 \cdot 3 = 27$'dir. $\omega_1 + \omega_2 = \lambda - \alpha_1 - \alpha_2$ olduğundan $2$ katlılığı @exr:hwm-structure alıştırmasından da çıkar. @fig:hwm-27 altıgenleri gösterir.
:::

::: figure fig:hwm-27 {fig=a9-hwm-27 width=0.72}
$\mathfrak{sl}_3$'ün $L(2, 2)$ modülünün ağırlıkları, katlılıklarıyla birlikte. Dış altıgende katlılığı $1$ olan $12$ ağırlık, iç altıgende katlılığı $2$ olan $6$ ağırlık vardır. $0$ ağırlığının katlılığı $3$'tür.
:::

::: example ex:hwm-g2-seven ($G_2$'nin boyutu $7$ olan modülü)
$\mathfrak{g}$, $\alpha_1$ basit kökü kısa olmak üzere, $G_2$ tipinde olsun. @ex:hwm-lattice-rank-two gereğince $\omega_1 = 2\alpha_1 + \alpha_2$'dir; bu, kısa köklerin en yükseğidir. Öteki temel ağırlık olan $\omega_2 = 3\alpha_1 + 2\alpha_2$ en yüksek köktür, dolayısıyla $L(0, 1)$, boyutu $14$ olan adjoint modüldür.

Baskın bir $\mu \leq \omega_1$, $Q$'dadır ve @eq:hwm-norm gereğince $(\mu, \mu) \leq (\omega_1, \omega_1)$'i sağlar. $a, b \geq 0$ tam sayılarıyla $\mu = a\omega_1 + b\omega_2$ için bu, geriye yalnızca $\omega_1$ ve $0$'ı bırakır, çünkü $\omega_2$ daha uzundur ve $(\omega_1, \omega_2) > 0$'dır. Demek ki $L(1, 0)$'ın ağırlıkları, katlılığı $1$ olan altı kısa kök ve $0$'dır (@fig:hwm-g2-seven). $\alpha_2$ uzun kökü bir ağırlık değildir, dolayısıyla $L(1, 0)_0 = f_1L(1, 0)_{\alpha_1}$'in boyutu $1$'dir. Buradan $\dim L(1, 0) = 7$'dir.
:::

::: figure fig:hwm-g2-seven {fig=a9-hwm-g2-seven width=0.6}
$G_2$'nin $L(1, 0)$ modülünün yedi ağırlığı: altı kısa kök ve $0$, her birinin katlılığı $1$. İnce oklar, ağırlık olmayan altı uzun köktür. Yol, $\omega_1$ en yüksek ağırlığından $-\omega_1$ en alçak ağırlığına götüren $f_1$ ve $f_2$ dönüşümlerini gösterir.
:::

::: example ex:hwm-b2 ($B_2$'nin modülleri)
$\omega_1 = \varepsilon_1$ ve $\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$ olmak üzere $\mathfrak{g} = \mathfrak{so}_5$ olsun. $\leq \omega_2$ olan biricik baskın ağırlık $\omega_2$'nin kendisidir, çünkü $\omega_2 + Q$'da daha kısa bir baskın ağırlık yoktur. Demek ki $L(0, 1)$'in, katlılığı $1$ olan dört $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2)$ ağırlığı vardır. Boyutu $4$ olan bu modül $\mathfrak{so}_5$'in spin modülüdür.

$\mathbb{C}^5$ doğal modülünün en yüksek ağırlığı $\varepsilon_1$'dir. $L(1, 0)$'ın ağırlıkları $\pm\varepsilon_1$, $\pm\varepsilon_2$ ve $0$'dır, dolayısıyla boyutu en az $5$'tir ve $L(1, 0) \cong \mathbb{C}^5$'tir. Tablodaki katlılıklar programdandır. Bir yörüngede $4$ nokta vardır; yalnızca $(0, 0)$ için $1$, $(1, 1)$ için $8$ nokta vardır.

| Modül | Baskın ağırlıklar | Katlılıklar | Boyut |
| --- | --- | --- | --- |
| $L(1, 0)$ | $(1, 0)$, $(0, 0)$ | $1$, $1$ | $5$ |
| $L(0, 1)$ | $(0, 1)$ | $1$ | $4$ |
| $L(0, 2)$, adjoint | $(0, 2)$, $(1, 0)$, $(0, 0)$ | $1$, $1$, $2$ | $10$ |
| $L(1, 1)$ | $(1, 1)$, $(0, 1)$ | $1$, $2$ | $16$ |
:::

## Bir indirgenemez modülün duali

$w_0$, $W$'nin [[longest-element|en uzun elemanı]] olsun; $w_0(\Phi^+) = \Phi^-$'dir.

::: proposition prop:hwm-dual (Dualler) {lean="none: needs the theorem of the highest weight and the longest element, which Mathlib does not have"}
$\lambda \in \Lambda^+$ olsun. O zaman $L(\lambda)^* \cong L(-w_0\lambda)$'dır. $\mathfrak{sl}_3$ için bu, $L(a, b)^* \cong L(b, a)$'dır.
:::

::: proof
$V = L(\lambda)$ olsun. $N \subseteq V^*$ bir alt modül ise $\{v \in V : \varphi(v) = 0 \text{, şu fonksiyonların her biri için: } \varphi \in N\}$, $V$'nin bir alt modülüdür, dolayısıyla $0$ ya da $V$'dir. Buradan $N$, $V^*$ ya da $0$'dır ve $V^*$ indirgenemezdir. @prop:hwm-finite-dominant gereğince bir $\lambda' \in \Lambda^+$ için $V^* \cong L(\lambda')$'dür.

@prop:lalg-new-modules gereğince bir $h \in H$ elemanı $V^*$ üzerinde $(h\varphi)(v) = -\varphi(hv)$ ile etki eder. Demek ki $V^*$'ın ağırlıkları, $V$'nin ağırlıklarının negatifleridir. $\mu$, $V$'nin bir ağırlığı olsun. O zaman $w_0^{-1}\mu$ bir ağırlıktır, dolayısıyla $\lambda - w_0^{-1}\mu \in Q^+$'dır. $w_0$, $Q^+$'yı $-Q^+$'nın üzerine götürdüğünden $w_0\lambda - \mu \in -Q^+$, yani $\mu \geq w_0\lambda$ elde ederiz. Demek ki $V^*$'ın her $-\mu$ ağırlığı $\leq -w_0\lambda$'dır ve $-w_0\lambda$, $V^*$'ın bir ağırlığıdır. Buradan $\lambda' = -w_0\lambda$'dır.

$A_2$'de $w_0(\alpha_1) = -\alpha_2$ ve $w_0(\alpha_2) = -\alpha_1$'dir (@ex:wgrp-longest-plane). Demek ki $-w_0$, $\omega_1$ ile $\omega_2$'nin yerlerini değiştirir.
:::

$\mathfrak{sl}_n$ için $w_0$ elemanı $\varepsilon_i$'yi $\varepsilon_{n+1-i}$'ye götürür, dolayısıyla $-w_0\omega_k = \omega_{n-k}$ ve $(\Lambda^k\mathbb{C}^n)^* \cong \Lambda^{n-k}\mathbb{C}^n$'dir. $B_2$ ve $G_2$'de $w_0 = -1$'dir (@ex:wgrp-longest-plane), dolayısıyla sonlu boyutlu her modül kendi dualine izomorftur.

::: check chk:hwm-examples
1. $\mathfrak{sl}_4$ için $\Lambda^2\mathbb{C}^4$ hangi $L(\lambda)$'dır? Dualine izomorf mudur?
2. $\mathfrak{sl}_3$'ün $L(2, 0)$ simetrik karesinin duali nedir? Ağırlıklarını bulun.
3. $\theta$, basit bir $\mathfrak{g}$'nin adjoint modülünün en yüksek ağırlığı olsun. $w_0\theta = -\theta$ olduğunu göstermek için @prop:hwm-dual sonucunu kullanın.
:::
