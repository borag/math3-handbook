---
title: "Sonlu boyutlu modüller"
source: content/A9-lie-algebras/11-highest-weight-modules/06-hwm-finite.md
source_hash: "161295cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hwm-classification gereğince her $\lambda \in H^*$, en yüksek ağırlığı $\lambda$ olan yalnız bir indirgenemez $L(\lambda)$ modülü verir. Bunun boyutu ne zaman sonludur? $1 \leq i \leq \ell$ için $e_i, h_i, f_i$, $\alpha_i$ basit kökünün @eq:rtsp-triple ile verilen üçlüsü ve $S_i$ bunun germesi olsun.

::: lemma lem:hwm-generators (Basit köklerden gelen üreteçler) {lean="none: needs the triangular decomposition, which Mathlib does not have"}
$\mathfrak{n}^+$ Lie cebirini $e_1, \dots, e_\ell$, $\mathfrak{n}^-$'yi ise $f_1, \dots, f_\ell$ üretir.
:::

::: proof
$\beta$ bir pozitif kök olsun. @prop:rsys-add-simple gereğince $\beta$'yı, her kısmi toplam bir kök olacak biçimde $\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$ diye yazabiliriz. $\gamma$ ve $\gamma + \alpha_i$ kök ise $[L_{\alpha_i}, L_\gamma] = L_{\gamma + \alpha_i}$'dir (@prop:rtsp-string). Demek ki $L_\beta$'yı $[e_{i_k}, [\dots, [e_{i_2}, e_{i_1}] \dots]]$ gerer. $-\beta$ ile aynı ispat, $\mathfrak{n}^-$ için olan iddiayı verir.
:::

Demek ki bir $v \neq 0$ ağırlık vektörü, her $i$ için $e_iv = 0$ olur olmaz bir en yüksek ağırlık vektörüdür.

## En yüksek ağırlık baskındır

::: proposition prop:hwm-finite-dominant (Gerekli koşul) {lean="none: needs the modules of sl2 of finite dimension, which Mathlib does not classify"}
$V$ sonlu boyutlu bir indirgenemez $\mathfrak{g}$-modülü olsun. O zaman tam olarak bir $\lambda \in H^*$ için $V \cong L(\lambda)$'dır ve $\lambda$ bir baskın ağırlıktır.
:::

::: proof
@prop:rtsp-weight-decomposition gereğince $V$, ağırlık uzaylarının toplamıdır ve sonlu sayıda ağırlığı vardır. $\lambda$, bunların arasında @eq:hwm-order sıralamasına göre maksimal olan biri ve $0 \neq v \in V_\lambda$ olsun. $\beta \in \Phi^+$ için $L_\beta v$ uzayı $V_{\lambda + \beta} = 0$'ın içindedir. Demek ki $v$ bir en yüksek ağırlık vektörüdür ve $V$ indirgenemez olduğundan $V$'yi üretir. @thm:hwm-classification gereğince $V \cong L(\lambda)$'dır ve $\lambda$ biriciktir.

Her $i$ için $v$ vektörü, $S_i \cong \mathfrak{sl}_2$ için ağırlığı $\lambda(h_i)$ olan bir [[primitive-vector|ilkel vektördür]]. $\dim V$ sonlu olduğundan @thm:sltw-classification, $\lambda(h_i)$'nin $\geq 0$ olan bir tam sayı olduğunu söyler. Demek ki @prop:hwm-lattice-basis gereğince $\lambda \in \Lambda^+$'dır.
:::

## Her baskın ağırlık ortaya çıkar

::: theorem thm:hwm-dominant-finite (Sonlu boyut) {lean="none: needs Verma modules and the Weyl group action on weights, which Mathlib does not have"}
$\lambda \in H^*$ olsun. $L(\lambda)$ modülü ancak ve ancak $\lambda$ bir baskın ağırlık ise sonlu boyutludur. Bu durumda $W$, $L(\lambda)$'nın ağırlıklarını permüte eder ve katlılıklarını korur.
:::

::: proof
Bir yön @prop:hwm-finite-dominant önermesidir ve son cümle o zaman @prop:hwm-weights-integral önermesinin bir parçasıdır. Öteki yön için, $e_i$'nin ve $f_i$'nin kuvvetlerinin her vektörü sıfırladığını gösteririz. O zaman $W$ ağırlıkları permüte eder ve yalnızca sonlu sayıda ağırlık mümkündür.

$\lambda$ baskın, $m_i = \lambda(h_i)$ ve $V = L(\lambda)$ olsun; $v$ en yüksek ağırlık vektörü olsun.

*$f_i$'nin bir kuvveti $v$'yi sıfırlar.* $w = f_i^{m_i + 1}v$ olsun. @lem:hwm-simple-step gereğince $w$ ya $0$'dır ya da ağırlığı $\lambda - (m_i + 1)\alpha_i$ olan bir en yüksek ağırlık vektörüdür. İkinci durumda, @thm:hwm-structure gereğince, $U(\mathfrak{g})w$ alt modülünün bütün ağırlıkları $\leq \lambda - (m_i + 1)\alpha_i$'dir. O zaman $\lambda$ bunların arasında değildir ve alt modül ne $0$'dır ne de $V$'dir. Bu, $V$'nin indirgenemezliğiyle çelişir. Demek ki $w = 0$'dır.

*$e_i$'nin ve $f_i$'nin kuvvetleri her vektörü sıfırlar.* $V'$, bir $n$ için $f_i^nu = 0$ olan $u \in V$'lerin kümesi olsun. Bu, $v$'yi içeren bir alt uzaydır. $x \in \mathfrak{g}$ ve $u \in V$ için $n$ üzerinde tümevarım şunu verir:
$$ f_i^n x u = \sum_{j=0}^{n} \binom{n}{j} (\operatorname{ad} f_i)^j(x) \, f_i^{n-j} u . $$ {#eq:hwm-leibniz}
$\operatorname{ad} f_i$ dönüşümü ağırlıkları $\alpha_i$ kadar alçalttığından $\mathfrak{g}$ üzerinde nilpotenttir. Demek ki $u \in V'$ ise büyük $n$ için bütün terimler $0$'dır ve $xu \in V'$'dür. Buradan $V'$ bir alt modüldür ve $V' = V$'dir. $e_i$ için $u \in V_\mu$ olsun. $e_i^nu$ vektörünün ağırlığı $\mu + n\alpha_i$'dir ve bu, büyük $n$ için $\leq \lambda$ değildir. O zaman $e_i^nu = 0$'dır.

*$W$ ağırlıkları permüte eder.* $\mu$, $V$'nin bir ağırlığı ve $u \in V_\mu$ olsun. $\mu \in \lambda - Q^+ \subseteq \Lambda$ olduğundan $\mu(h_i)$ bir tam sayıdır. $S_i$ için PBW teoremi gereğince $U(S_i)u$ modülünü $f_i^ae_i^cu$ vektörleri gerer. Bunların yalnızca sonlu sayıda olanı $0$'dan farklıdır, dolayısıyla modülün boyutu sonludur. @thm:hwm-structure gereğince $V_\mu$ ve $V_{s_i\mu}$ uzayları sonlu boyutludur. $U$, $V_\mu$'nün bir tabanındaki ve $V_{s_i\mu}$'nün bir tabanındaki bütün $u$'lar için $U(S_i)u$ modüllerinin toplamı olsun. Bu $S_i$-modülü sonlu boyutludur ve bir $H$ modülü olarak ağırlıkları $\mu + \mathbb{Z}\alpha_i$'nin içindedir. @prop:hwm-weights-integral önermesinin ispatındaki gibi $V_\mu$ ve $V_{s_i\mu}$, bunun, $S_i$'nin $\mu(h_i)$ ve $-\mu(h_i)$ ağırlıklarına ait ağırlık uzaylarıdır. @prop:sltw-symmetric gereğince boyutları aynıdır. $s_i$'ler $W$'yi üretir, dolayısıyla her $w \in W$ için $\dim V_{w\mu} = \dim V_\mu$'dür.

*Sonlu sayıda ağırlık vardır.* $V$'nin bütün ağırlıkları $\lambda - Q^+ \subseteq \Lambda \subseteq E$'nin içindedir. Her biri, $W$ altında $V$'nin bir $\mu$ baskın ağırlığına eşleniktir. Şimdi $\lambda + \mu$, $\overline{C}$'dedir ve $\lambda - \mu$ basit köklerin bir toplamıdır, dolayısıyla
$$ (\lambda, \lambda) - (\mu, \mu) = (\lambda + \mu, \lambda - \mu) \geq 0 . $$ {#eq:hwm-norm}
Demek ki $\mu$, $E$'nin bir yuvarının içindedir. $\Lambda$'yı $E$'nin bir tabanı ürettiğinden, yuvar $\Lambda$'nın yalnızca sonlu sayıda noktasını içerir. $W$ grubu sonludur (@prop:wgrp-finite), dolayısıyla $V$'nin sonlu sayıda ağırlığı vardır. Her ağırlık uzayı sonlu boyutludur, dolayısıyla $V$ de sonlu boyutludur.
:::

::: corollary cor:hwm-finite-classification (En yüksek ağırlık teoremi) {lean="none: Mathlib has no theorem of the highest weight"}
$\lambda \mapsto L(\lambda)$ dönüşümü, baskın ağırlıkların $\Lambda^+$ kümesinden, sonlu boyutlu indirgenemez $\mathfrak{g}$-modüllerinin izomorfizma sınıflarının kümesine birebir örten bir dönüşümdür. Sonlu boyutlu her $\mathfrak{g}$-modülü, $\lambda \in \Lambda^+$ olan $L(\lambda)$ modüllerinin bir direkt toplamıdır.
:::

::: proof
@prop:hwm-finite-dominant ile @thm:hwm-dominant-finite sonuçlarını birleştirin. İkinci cümle Weyl teoreminden (@thm:ssla-weyl) çıkar.
:::

## Ağırlıkların kümesi

Hangi $\leq \lambda$ ağırlıkları $L(\lambda)$'ya aittir? Baskın olanları bulmak yeter.

::: proposition prop:hwm-weight-set (Sonlu boyutlu bir modülün ağırlıkları) {lean="none: needs the theorem of the highest weight, which Mathlib does not have"}
$\lambda \in \Lambda^+$ olsun. $L(\lambda)$'nın baskın ağırlıkları, $\mu \leq \lambda$ olan $\mu \in \Lambda^+$'lardır. Bütün ağırlıkların kümesi, bunların yörüngelerinin birleşimidir.
:::

::: proof
$L(\lambda)$'nın ağırlıkları $\leq \lambda$'dır ve $W$ onları permüte eder. Demek ki $\mu \leq \lambda$ olan her $\mu \in \Lambda^+$'nın bir ağırlık olduğunu göstermeliyiz. $L(\lambda)$'nın $\nu \geq \mu$ olan $\nu$ ağırlıkları arasından (örneğin $\nu = \lambda$ böyledir), $\nu - \mu = \sum k_i\alpha_i$'deki $\sum k_i$ toplamı en küçük olan birini seçin. $\gamma = \nu - \mu \neq 0$ olduğunu varsayalım. O zaman $(\gamma, \gamma) = \sum k_i(\gamma, \alpha_i) > 0$'dır, dolayısıyla $k_j > 0$ ve $(\gamma, \alpha_j) > 0$ olan bir $j$ vardır. $\mu$ baskın olduğundan $\langle\nu, \alpha_j\rangle = \langle\mu, \alpha_j\rangle + \langle\gamma, \alpha_j\rangle > 0$'dır. @prop:hwm-weights-integral gereğince $\nu - \alpha_j$, $L(\lambda)$'nın bir ağırlığıdır. Bu ağırlık $\geq \mu$'dür ve toplamı daha küçüktür; bu bir çelişkidir. Demek ki $\nu = \mu$'dür.
:::

İspat aynı zamanda bir algoritmadır.

::: algorithm alg:hwm-dominant (Bir baskın ağırlığın altındaki baskın ağırlıklar)
Girdi: $\langle\alpha_i, \alpha_j\rangle$ tam sayıları ve bir $\lambda$ baskın ağırlığı. Çıktı: bütün $\mu \leq \lambda$ baskın ağırlıkları.

1. $\lambda$ ile bir liste başlatın.
2. Listenin her $\nu$ elemanı için, sırayla, ve $\langle\nu, \alpha_j\rangle > 0$ olan her $j$ için, yeniyse $\nu - \alpha_j$'yi listenin sonuna ekleyin.
3. Listenin baskın olan elemanlarını döndürün.
:::

Listenin bütün elemanları $L(\lambda)$'nın ağırlıklarıdır, dolayısıyla liste sonludur. @prop:hwm-weight-set önermesinin, liste üzerindeki en küçük toplam için yapılan ispatı, her $\mu \leq \lambda$ baskın ağırlığının bulunduğunu gösterir. `examples/A9/weights` içindeki `Dominant` fonksiyonu bu algoritmadır.

::: example ex:hwm-dominant ($A_2$'nin baskın ağırlıkları)
$(a, b)$'den $\alpha_1$'i çıkarmak $(a - 2, b + 1)$, $\alpha_2$'yi çıkarmak $(a + 1, b - 2)$ verir. Algoritma $(2, 2)$'den başlayarak $(2, 2)$, $(0, 3)$, $(3, 0)$, $(1, 1)$ ve $(0, 0)$ baskın ağırlıklarını bulur. @fig:hwm-dominant-region bunları temel odada gösterir. Yörüngelerde $6$, $3$, $3$, $6$ ve $1$ nokta vardır, dolayısıyla $L(2\omega_1 + 2\omega_2)$'nin $19$ ağırlığı vardır.
:::

::: figure fig:hwm-dominant-region {fig=a9-hwm-dominant-region width=0.66}
$A_2$'nin baskın ağırlıkları, $\Lambda$'nın kapalı temel odadaki noktalarıdır. $(a, b)$ ikilisi $a\omega_1 + b\omega_2$'nin yerini tutar. İçi dolu noktalar $\leq 2\omega_1 + 2\omega_2$ olan baskın ağırlıklardır. Koyu bölgede bulunurlar; orada $\lambda - \mu$, $\alpha_1$ ve $\alpha_2$'nin katsayıları $\geq 0$ olan bir bileşimidir.
:::

::: check chk:hwm-finite
1. Hangi $\lambda$'lar için $L(\lambda)$'nın boyutu $1$'dir?
2. $\mathfrak{g} = \mathfrak{sl}_3$ ve $\lambda = \tfrac12\omega_1$ olsun. Hangi $f_i$'lerin, $L(\lambda)$'nın en yüksek ağırlık vektörünü sıfırlayan bir kuvveti vardır?
3. $\mathfrak{sl}_3$ için $L(2\omega_1)$'in ağırlıklarını @prop:hwm-weight-set ile listeleyin.
:::
