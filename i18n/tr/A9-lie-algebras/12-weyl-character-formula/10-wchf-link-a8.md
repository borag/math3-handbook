---
title: "Bağlantı: grupların karakterleri"
source: content/A9-lie-algebras/12-weyl-character-formula/10-wchf-link-a8.md
source_hash: "0c614f5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grup için bir temsilin karakteri, grup üzerinde bir fonksiyondur: her elemanın izi. Bu bölümün formal karakterleri de, sonlu bir grubun yerine kompakt bir grup için, böyle fonksiyonlardır.

## Köşegen matrislerin izleri {#sec:wchf-link-a8-torus link=A8}

A8'de, sonlu bir $G$ grubunun bir $V$ temsilinin karakteri $\chi_V(g) = \operatorname{tr}(g_V)$ fonksiyonudur. Bu bir [[class-function|sınıf fonksiyonudur]]: eşlenik elemanlarda değeri aynıdır. İndirgenemez temsillerin karakterleri, sınıf fonksiyonlarının uzayının bir ortonormal tabanını oluşturur.

$G$'nin yerine, determinantı $1$ olan üniter $3 \times 3$ matrislerin $SU(3)$ grubunu koyun. Bir $x \in \mathfrak{sl}_3$ matrisi $L(\lambda)$ üzerinde bir $x_{L(\lambda)}$ operatörü olarak etki eder. Önce $SU(3)$'ün de bu uzay üzerinde etki ettiğini görelim. $L(a, b)$ modülü, $\mathbb{C}^3$'ün $a$ kopyası ile $(\mathbb{C}^3)^*$'ın $b$ kopyasının tensör çarpımının bir alt modülüdür. Çünkü bu çarpım, ağırlığı $(a, b)$ olan $e_1 \otimes \dots \otimes e_1 \otimes e_3^* \otimes \dots \otimes e_3^*$ en yüksek ağırlık vektörünü içerir. Grup bu tensör çarpımı üzerinde etki eder. Her $g \in SU(3)$, çarpık Hermitsel bir $x \in \mathfrak{sl}_3$ için $\exp(x)$'tir, çünkü $g$'nin özvektörlerden oluşan bir ortonormal tabanı vardır. Özdeğerleri, $\theta_1 + \theta_2 + \theta_3 \in 2\pi\mathbb{Z}$ olan $e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}$'tür ve $\theta_3$'ü $2\pi$'nin bir katı kadar değiştirerek toplamı $0$ yapabiliriz. O zaman $g$, $x$'in etkisinin üsteli olarak etki eder, dolayısıyla $L(a, b)$'yi kendisine götürür.

$T \subseteq SU(3)$, $\lvert t_i\rvert = 1$ ve $t_1t_2t_3 = 1$ olan $t = \operatorname{diag}(t_1, t_2, t_3)$ köşegen matrislerinin grubu olsun. $h \in H$ olmak üzere $t = \exp(h)$ ise $t$, ağırlığı $\mu$ olan bir vektör üzerinde $e^{\mu(h)}$ olarak etki eder. $c_i$ tam sayılarıyla $\mu = \sum c_i\varepsilon_i$ için bu $t_1^{c_1}t_2^{c_2}t_3^{c_3}$'tür. Demek ki
$$ \chi_{L(\lambda)}(t) = \sum_{\mu} m_\lambda(\mu)\, t_1^{c_1}t_2^{c_2}t_3^{c_3} , $$ {#eq:wchf-torus}
ve bu, $e^{\varepsilon_i}$'nin yerine $t_i$ konmuş formal karakterdir. $SU(3)$'ün her elemanı $T$'nin bir elemanına eşleniktir. Demek ki formal karakter, $\chi_{L(\lambda)}$ fonksiyonunu bütün grup üzerinde belirler.

::: example ex:wchf-torus-values ($L(1, 1)$'in karakterinin değerleri)
@prop:wchf-tensor-sl3 gereğince $\chi_{L(1, 1)}(t) = \lvert t_1 + t_2 + t_3\rvert^2 - 1$'dir. Birim matrisin katı olan üç noktada bu $8$'dir. $\operatorname{diag}(1, -1, -1)$'de $0$'dır. $\zeta = e^{2\pi i/3}$ olmak üzere $\operatorname{diag}(1, \zeta, \zeta^2)$'de, en küçük değer olan $-1$'dir. Üç elemanın sırası önemli değildir. @fig:wchf-torus fonksiyonu $T$ üzerinde gösterir.
:::

::: figure fig:wchf-torus {fig=a9-wchf-torus width=0.8}
$L(1, 1)$'in karakteri, $SU(3)$'ün $\operatorname{diag}(e^{iu}, e^{iv}, e^{-i(u + v)})$ köşegen matrisleri üzerinde, $-\pi$ ile $\pi$ arasındaki $u$ ve $v$ için. Büyük noktalar büyük değerler demektir. Değeri $8$ olan üç işaretli nokta birim matrisin katlarıdır. Değeri $-1$ olan altı noktada özdeğerler $1$'in üç küpköküdür. $0$ değeri $\operatorname{diag}(1, -1, -1)$'de işaretlenmiştir.
:::

## Ortogonallik {#sec:wchf-link-a8-orthogonality link=A8}

Sonlu gruplar için bütün grup elemanları üzerinden ortalama alınır. Kompakt bir grup üzerinde de bir ortalama değer vardır: ötelemeler altında değişmez olan biricik olasılık ölçüsüne göre integral. Weyl integral formülü onu köşegen matrislere indirger. Formülü ispatsız veriyoruz.

$K$ kompakt bağlantılı bir Lie grubu, $T$ onun bir maksimal simidi, yani maksimal bir bağlantılı değişmeli kapalı alt grubu olsun. $W$, $(K, T)$'nin Weyl grubu ve $f$, $K$ üzerinde sürekli bir sınıf fonksiyonu olsun. O zaman, iki tarafta da değişmez olasılık ölçüleriyle [@etingof2022, Önerme 44.21],
$$ \int_K f(k)\,dk = \frac1{\lvert W\rvert}\int_T f(t)\prod_{\alpha \in \Phi} (1 - e^\alpha(t))\,dt . $$ {#eq:wchf-integration}
Burada $\Phi$, köklerin, yani $T$'nin $K$'nin karmaşık Lie cebiri üzerindeki sıfırdan farklı ağırlıklarının kümesidir. $e^\alpha(t)$ sayısı, $\alpha$ ağırlığı için $t$'nin etki ettiği sayıdır.

$K = SU(3)$ için $T$ grubu yukarıdakidir ve $\lvert W\rvert = 6$'dır. $\Phi$ üzerinden çarpım $\lvert D(t)\rvert^2$'dir, çünkü $\alpha$ ve $-\alpha$ için çarpanlar birbirinin karmaşık eşleniğidir. $\lambda, \mu \in \Lambda^+$ olsun. Karakter formülü gereğince $\chi_{L(\lambda)}(t)D(t) = A_{\lambda + \rho}(t)$'dir. Demek ki
$$ \int_K \chi_{L(\lambda)}\overline{\chi_{L(\mu)}}\,dk = \frac16\int_T A_{\lambda + \rho}(t)\,\overline{A_{\mu + \rho}(t)}\,dt . $$
$\nu \in \Lambda$ için $e^\nu(t)$ fonksiyonları $T$ üzerinde ortonormaldir. $\lambda \neq \mu$ ise iki alterne toplamın ortak ağırlığı yoktur ve integral $0$'dır. $\lambda = \mu$ ise $\tfrac16 \cdot 6 = 1$'dir. Demek ki indirgenemez karakterler, sonlu gruplardaki gibi, ortonormaldir.

Weyl ters yönde gitti. Karakterleri bulmak için integral formülünü ve ortogonalliği kullandı [@weyl1925]. Lie grupları üzerine olan G12 cildi kompakt grupları ele alır.

::: check chk:wchf-link-a8
1. $\operatorname{diag}(1, -1, -1)$'de $\chi_{L(2, 0)}$'ı bulun.
2. $SU(2)$ için $\operatorname{diag}(e^{iu}, e^{-iu})$'da $\chi_{V(m)}$'yi iki sinüsün oranı olarak yazın.
:::
