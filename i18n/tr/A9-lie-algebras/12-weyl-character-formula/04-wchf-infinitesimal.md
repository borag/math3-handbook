---
title: "Sonsuz küçük karakterler"
source: content/A9-lie-algebras/12-weyl-character-formula/04-wchf-infinitesimal.md
source_hash: "e7ec6003"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Casimir elemanı $\mathfrak{g}$ ile değişmelidir ve $V(m)$ üzerinde bir sayı olarak etki eder. Şimdi $U(\mathfrak{g})$'nin, $\mathfrak{g}$ ile değişmeli olan bütün elemanlarına bakıyoruz.

## Merkez skalerlerle etki eder

$Z(\mathfrak{g})$, $U(\mathfrak{g})$ halkasının merkezi, yani her $u \in U(\mathfrak{g})$ için $zu = uz$ olan $z$'lerin kümesi olsun. Bölüm 1'de aynı harf bir Lie cebirinin merkezini gösterir. Burada $\mathfrak{g}$ Lie cebirinin merkezi $0$'dır, dolayısıyla ona ihtiyacımız yoktur.

$\mathfrak{g}$, $U(\mathfrak{g})$'yi ürettiğinden, her $x \in \mathfrak{g}$ ile değişmeli olan bir eleman $Z(\mathfrak{g})$'dedir. @prop:ssla-casimir-commutes önermesinin ispatı, $U(\mathfrak{g})$'nin $x_iy_i$ çarpımlarıyla $U(\mathfrak{g})$'de geçerlidir. Demek ki dejenere olmayan simetrik bir değişmez formun Casimir elemanı, $Z(\mathfrak{g})$'nin bir elemanıdır.

::: proposition prop:wchf-center-scalar (Bir en yüksek ağırlık modülü üzerinde merkez) {lean="none: needs the center of the enveloping algebra acting on highest weight modules; Mathlib does not have it"}
$\lambda \in H^*$ olsun. Her $z \in Z(\mathfrak{g})$'nin, en yüksek ağırlığı $\lambda$ olan her en yüksek ağırlık modülü üzerinde $\chi_\lambda(z)$ sayısı olarak etki etmesini sağlayan tam olarak bir $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$ cebir homomorfizması vardır.
:::

::: proof
$z \in Z(\mathfrak{g})$ ve $v_\lambda$, $M(\lambda)$'nın üreteci olsun. $h \in H$ için $hzv_\lambda = zhv_\lambda = \lambda(h)zv_\lambda$'dır. Demek ki $zv_\lambda \in M(\lambda)_\lambda = \mathbb{C}v_\lambda$'dır (@thm:hwm-structure) ve bir $\chi_\lambda(z)$ sayısı için $zv_\lambda = \chi_\lambda(z)v_\lambda$'dır. $u \in U(\mathfrak{g})$ için $zuv_\lambda = uzv_\lambda = \chi_\lambda(z)uv_\lambda$'dır. Demek ki $z$, $M(\lambda)$ üzerinde $\chi_\lambda(z)$ olarak etki eder. En yüksek ağırlığı $\lambda$ olan bir en yüksek ağırlık modülü, $M(\lambda)$'nın bir bölüm modülüne izomorftur (@prop:hwm-verma-universal), dolayısıyla $z$ onun üzerinde aynı sayı olarak etki eder. $zz'$ çarpımı $\chi_\lambda(z)\chi_\lambda(z')$ olarak etki eder; toplamlar ve katlar da aynı biçimde davranır. Demek ki $\chi_\lambda$ bir homomorfizmadır. $M(\lambda) \neq 0$ olduğundan biriciktir.
:::

::: definition def:wchf-infinitesimal (Sonsuz küçük karakter) {lean="none: needs highest weight modules and the center of the enveloping algebra, which Mathlib does not have"}
@prop:wchf-center-scalar önermesindeki $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$ homomorfizmasına $M(\lambda)$'nın, $L(\lambda)$'nın ve en yüksek ağırlığı $\lambda$ olan öteki her en yüksek ağırlık modülünün **sonsuz küçük karakter**i (infinitesimal character) denir.
:::

Bu nesne formel karakterden farklıdır. Merkez üzerinde bir fonksiyondur ve katlılıkları söylemez.

Sonsuz küçük karakterler, modüller arasındaki dönüşümleri kısıtlar. Sıfırdan farklı bir $M(\mu) \to M(\lambda)$ homomorfizması varsa $\chi_\mu = \chi_\lambda$'dır. Çünkü $z$, görüntü üzerinde iki sayıyla da etki eder.

## $\mathfrak{sl}_2$ durumu

::: example ex:wchf-sl2-infinitesimal (Sonsuz küçük karakteri aynı olan iki ağırlık)
$\mathfrak{g} = \mathfrak{sl}_2$ olsun ve $\lambda(h)$ sayısı için $\lambda$ yazın. @prop:pbw-center-sl2 gereğince $c = ef + fe + \tfrac12h^2$ olmak üzere $Z(\mathfrak{g}) = \mathbb{C}[c]$'dir. $v_\lambda$ vektörü üzerinde $fev_\lambda = 0$ ve $efv_\lambda = \lambda v_\lambda$ elde ederiz. Demek ki
$$ \chi_\lambda(c) = \lambda + \tfrac12\lambda^2 = \tfrac12\lambda(\lambda + 2) = \tfrac12\bigl((\lambda + 1)^2 - 1\bigr) . $$ {#eq:wchf-sl2-scalar}
$\mathbb{C}[c]$'yi $c$ ürettiğinden, ancak ve ancak $(\lambda + 1)^2 = (\mu + 1)^2$ ise $\chi_\lambda = \chi_\mu$'dür. Demek ki $\lambda$ ve $-\lambda - 2$ ağırlıklarının sonsuz küçük karakteri aynıdır ve başka hiçbir ağırlığınki bu değildir.

Burada $\rho = 1$'dir. $s$ yansıma olmak üzere, iki ağırlığın yerlerini $\lambda \mapsto s(\lambda + \rho) - \rho$ değiştirir. Bir $m \geq 0$ tam sayısı için $M(-m - 2)$ modülü, $M(m)$'nin, $V(m)$'yi elde etmek için kendisine göre bölüm modülünü aldığımız alt modülüdür.
:::

$c$ elemanı, $\mathbb{C}^2$'nin $\operatorname{tr}(xy)$ formunun Casimir elemanıdır. $\mathfrak{sl}_2$'nin Killing formu $4\operatorname{tr}(xy)$'dir, dolayısıyla onun Casimir elemanı, değeri $\tfrac18\lambda(\lambda + 2)$ olan $\tfrac14c$'dir (@ex:ssla-casimir-sl2). Sıradaki kısımda Killing formunu kullanırız.

## Harish-Chandra'nın teoremi

::: theorem thm:wchf-harish-chandra (Harish-Chandra teoremi, ispatsız) {lean="none: Mathlib has no theorem of Harish Chandra, and the book gives no proof"}
$\mathfrak{g}$, $\mathbb{C}$ üzerinde sonlu boyutlu yarı basit bir Lie cebiri ve $\lambda, \mu \in H^*$ olsun. O zaman $\chi_\lambda = \chi_\mu$ eşitliği, ancak ve ancak şu koşul sağlanıyorsa geçerlidir:
$$ \mu + \rho = w(\lambda + \rho) \quad \text{şu elemanlardan biri için: } w \in W . $$
:::

Buna **Harish-Chandra teoremi** (Harish-Chandra's theorem) denir [@harishchandra1951]. Bir ispatı [@etingof2024, Teorem 14.1] içindedir. O ispat daha fazlasını verir: her $z \in Z(\mathfrak{g})$ için, $H^*$ üzerinde $W$'nin sabit bıraktığı bir $f_z$ polinom fonksiyonu vardır ve her $\lambda$ için $\chi_\lambda(z) = f_z(\lambda + \rho)$'dur. $z \mapsto f_z$ dönüşümü, $Z(\mathfrak{g})$'den, $W$'nin sabit bıraktığı polinom fonksiyonlarının halkası üzerine bir izomorfizmadır. $\mathfrak{sl}_2$ için $\lambda \mapsto \chi_\lambda(z)$ fonksiyonları $(\lambda + 1)^2$'nin polinomlarıdır.

Bu teoremi hiçbir ispatta kullanmayız. Karakter formülü için $Z(\mathfrak{g})$'nin tek bir elemanı, yani Casimir elemanı yeter. Sıradaki örneğin gösterdiği gibi, bu eleman teoremdekinden daha zayıf bir koşul verir. @exr:wchf-linked teoremin bir yönünü ispatlar.

::: example ex:wchf-casimir-weaker (Casimir elemanı bazı ağırlıkları ayırmaz)
$\mathfrak{g} = \mathfrak{sl}_3$ olsun. $\mathbb{C}^3 = L(1, 0)$ ve $(\mathbb{C}^3)^* = L(0, 1)$ modülleri birbirinin dualidir ve Casimir elemanının ikisi üzerindeki değeri aynıdır. Çünkü $V^*$ üzerinde, $V$ üzerindeki etkisinin devriği olarak etki eder (ayrıca @eq:wchf-casimir-sl3 eşitliğine bakın). Ama $(1, 0) + \rho = (2, 1)$ ve $(0, 1) + \rho = (1, 2)$, temel odanın iki farklı noktasıdır. Demek ki aynı $W$-yörüngesinde değillerdir (@prop:wgrp-fundamental-domain). Harish-Chandra teoremine göre $Z(\mathfrak{sl}_3)$'ün bir elemanı iki modül üzerinde farklı sayılarla etki eder.
:::

::: check chk:wchf-infinitesimal
1. Hangi $\lambda \in \mathbb{C}$'ler, sonsuz küçük karakterini $\mathfrak{sl}_2$'nin başka hiçbir ağırlığıyla paylaşmaz?
2. $\mathfrak{g} = \mathfrak{sl}_3$ ve $\lambda = 0$ olsun. Kaç $\mu$ ağırlığı için $\chi_\mu = \chi_0$'dır? @ex:hwm-six ile karşılaştırın.
:::
