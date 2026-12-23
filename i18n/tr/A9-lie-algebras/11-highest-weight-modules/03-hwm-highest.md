---
title: "En yüksek ağırlık vektörleri"
source: content/A9-lie-algebras/11-highest-weight-modules/03-hwm-highest.md
source_hash: "e991fcc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_2$'de $e$ elemanı ağırlıkları yükseltir, $f$ ise alçaltır. $\Delta$ tabanı her yarı basit cebiri aynı biçimde parçalarına ayırır.

## Cebirin üç parçası

Pozitif kökler hakkında iki olgu yeter. @def:rsys-base gereğince her kök, basit köklerin, tam sayı olan katsayılarının hepsi $\geq 0$ ya da hepsi $\leq 0$ olan bir bileşimidir. Demek ki her pozitif kök, tekrarlara izin vererek, basit köklerin bir toplamıdır. $\alpha, \beta \in \Phi^+$ ve $\alpha + \beta$ bir kök ise katsayıları $\geq 0$'dır ve bu kök pozitiftir.

::: definition def:hwm-borel (Borel alt cebiri)
$\Phi^+$, $\Delta$ için pozitif köklerin kümesi olsun. Şunu koyalım:
$$ \mathfrak{n}^+ = \bigoplus_{\alpha \in \Phi^+} L_\alpha, \qquad \mathfrak{n}^- = \bigoplus_{\alpha \in \Phi^+} L_{-\alpha}, \qquad \mathfrak{b} = H \oplus \mathfrak{n}^+ . $$
$\mathfrak{b}$ uzayı, $\mathfrak{g}$'nin $H$ ve $\Delta$ için Borel alt cebiridir.
:::

::: lean def:hwm-borel
:::

Her kök pozitif ya da negatiftir, dolayısıyla @eq:rtsp-decomposition kök uzayı ayrışımı şu hâli alır:
$$ \mathfrak{g} = \mathfrak{n}^- \oplus H \oplus \mathfrak{n}^+ = \mathfrak{n}^- \oplus \mathfrak{b} . $$ {#eq:hwm-triangular}

::: lemma lem:hwm-triangular (Parçalar alt cebirlerdir) {lean="none: needs the triangular decomposition of a semisimple Lie algebra, which Mathlib does not have"}
$\mathfrak{n}^+$, $\mathfrak{n}^-$ ve $\mathfrak{b}$ uzayları $\mathfrak{g}$'nin alt cebirleridir ve $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$'dır.
:::

::: proof
$\alpha, \beta \in \Phi^+$ olsun. O zaman $\alpha + \beta \neq 0$'dır, çünkü katsayıları $\geq 0$'dır ve en az biri $0$'dan farklıdır. @prop:rtsp-decomposition gereğince $[L_\alpha, L_\beta]$ ya $0$'dır ya da, $\alpha + \beta$ bir kök olmak üzere, $L_{\alpha + \beta}$'nın içindedir. Bu kök pozitiftir, dolayısıyla $[\mathfrak{n}^+, \mathfrak{n}^+] \subseteq \mathfrak{n}^+$'dır. İşaretler değiştirildiğinde aynı akıl yürütme $\mathfrak{n}^-$ için geçerlidir. Ayrıca $[H, H] = 0$ ve $[H, L_\alpha] \subseteq L_\alpha$'dır. Demek ki $[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+ \subseteq \mathfrak{b}$'dir.
:::

$\mathfrak{sl}_n$'de $\mathfrak{n}^+$ cebiri kesin üst üçgen matrislerden, $\mathfrak{n}^-$ kesin alt üçgen matrislerden, $\mathfrak{b}$ ise izi $0$ olan üst üçgen matrislerden oluşur.

## Boyutu keyfî olan modüllerde ağırlıklar

Sonsuz boyutlu bir modülde $H$'nin bir özvektörü bulunmayabilir.

::: lemma lem:hwm-weights (Ağırlık uzayları ve alt modüller) {lean="none: needs weight spaces of modules of infinite dimension in the book form; Mathlib does not state it"}
$V$, boyutu keyfî olan bir $\mathfrak{g}$-modülü olsun.

1. $\alpha \in \Phi$ ve $\mu \in H^*$ için $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$'dır.
2. $V$'nin ağırlık uzaylarının toplamı direkttir.
3. $V$ kendi ağırlık uzaylarının toplamı ise her $W$ alt modülü, $W \cap V_\mu$ uzaylarının direkt toplamıdır.
:::

::: proof
1. $x \in L_\alpha$, $v \in V_\mu$ ve $h \in H$ için $hxv = [h, x]v + xhv = (\alpha(h) + \mu(h))xv$'dir.

2 ve 3. $W$ bir alt modül ve $w = v_1 + \dots + v_r \in W$ olsun; burada $v_i \in V_{\mu_i}$'dir ve $\mu_1, \dots, \mu_r$ birbirinden farklıdır. Her $v_i$'nin $W$'de olduğunu gösteriyoruz. Bu, 3. iddiayı verir. $W = 0$ için bu, $v_1 + \dots + v_r = 0$ eşitliğinden her $i$ için $v_i = 0$ çıktığını söyler; bu da 2. iddiadır.

$i \neq j$ olan her $\mu_i - \mu_j$ farkı, $H$'nin $H$'den küçük bir alt uzayı üzerinde $0$'dır. Karmaşık bir vektör uzayı, böyle alt uzayların sonlu bir birleşimi değildir. Demek ki $c_i = \mu_i(h)$ sayılarının birbirinden farklı olduğu bir $h \in H$ vardır. Şu polinomu alın:
$$ P_i(t) = \prod_{j \neq i} \frac{t - c_j}{c_i - c_j} . $$
Bu polinom $c_i$'de $1$, öteki $c_j$'lerde $0$'dır. $P_i(h)$ operatörü $v_j$'yi $P_i(c_j)$ ile çarpar. Demek ki $P_i(h)w = v_i$'dir. $W$ bir alt modül olduğundan bu vektör $W$'dedir.
:::

## Pozitif kök uzaylarının sıfırladığı vektörler

::: definition def:hwm-maximal-vector (En yüksek ağırlık vektörü)
$V$ bir $\mathfrak{g}$-modülü ve $\lambda \in H^*$ olsun. Her $x \in \mathfrak{n}^+$ için $xv = 0$ olan sıfırdan farklı bir $v \in V_\lambda$ vektörüne, $V$'de ağırlığı $\lambda$ olan bir **en yüksek ağırlık vektörü** (highest weight vector) denir. Ona maksimal vektör de denir.
:::

::: lean def:hwm-maximal-vector
:::

$\Delta = \{\alpha\}$ ve $\mathfrak{n}^+ = \mathbb{C}e$ olan $\mathfrak{sl}_2$ için bunlar, @def:sltw-primitive tanımındaki ilkel vektörlerdir.

::: definition def:hwm-highest-weight-module (En yüksek ağırlık modülü)
$\mathfrak{g}$'nin bir $V$ modülü, ağırlığı $\lambda$ olan ve $V = U(\mathfrak{g})v$'yi sağlayan bir $v$ en yüksek ağırlık vektörü içeriyorsa, $V$'ye en yüksek ağırlığı $\lambda$ olan bir **en yüksek ağırlık modülü** (highest weight module) denir.
:::

::: lean def:hwm-highest-weight-module
:::

@exr:pbw-modules gereğince $U(\mathfrak{g})v$, $v$'yi içeren en küçük alt modüldür. Demek ki $v$, $V$'yi üretir.

::: pitfall pit:hwm-generates (Böyle bir vektör modülü üretmeyebilir)
Bir en yüksek ağırlık vektörü bir alt modül üretir ve bu, modülden küçük olabilir. $\mathbb{C}^3 \otimes \mathbb{C}^3$'te $e_1 \otimes e_1$ ve $e_1 \otimes e_2 - e_2 \otimes e_1$ vektörlerinin ikisi de en yüksek ağırlık vektörüdür; ağırlıkları $2\varepsilon_1$ ve $\varepsilon_1 + \varepsilon_2$'dir. Birincisi simetrik tensörlerden oluşan bir alt modül, ikincisi çarpık simetrik tensörlerden oluşan bir alt modül üretir.
:::

## Bir en yüksek ağırlık modülünün yapısı

$Q^+$, $k_i \geq 0$ tam sayılarıyla $\gamma = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$ toplamlarının kümesi olsun. $\lambda, \mu \in H^*$ için şöyle yazarız:
$$ \mu \leq \lambda \quad \text{eğer} \quad \lambda - \mu \in Q^+ . $$ {#eq:hwm-order}
Basit kökler doğrusal bağımsızdır. Demek ki $\gamma$ ve $-\gamma$'nın ikisi de $Q^+$'daysa $\gamma = 0$'dır ve @eq:hwm-order, $H^*$ üzerinde bir kısmi sıralamadır. $\mathbb{C}$ üzerinde bağımsızlık, $\Delta$'nın $\ell = \dim H$ elemanı olduğu ve $\Delta$, $H^*$'ı gerdiği için geçerlidir (@thm:rtsp-euclidean, @thm:rsys-from-lie).

Pozitif kökleri $\beta_1, \dots, \beta_N$ diye numaralayın. Sıfırdan farklı $x_j \in L_{\beta_j}$ ve $y_j \in L_{-\beta_j}$ vektörleri seçin. Kök uzayları doğrulardır (@thm:rtsp-dim-one), dolayısıyla $y_j$'ler $\mathfrak{n}^-$'nin, $x_j$'ler $\mathfrak{n}^+$'nın bir tabanıdır.

::: theorem thm:hwm-structure (En yüksek ağırlık modülleri) {lean="none: needs the enveloping algebra and the PBW theorem, which Mathlib does not have"}
$V$, en yüksek ağırlığı $\lambda$ olan ve $v$ en yüksek ağırlık vektörünün ürettiği bir en yüksek ağırlık modülü olsun.

1. $a_j \geq 0$ tam sayılarıyla $y_1^{a_1} \cdots y_N^{a_N}v$ vektörleri $V$'yi gerer. Demek ki $V = U(\mathfrak{n}^-)v$'dir.
2. $V$, ağırlık uzaylarının direkt toplamıdır. Bu uzaylar sonlu boyutludur ve $V$'nin her $\mu$ ağırlığı $\mu \leq \lambda$'yı sağlar.
3. $V_\lambda = \mathbb{C}v$.
4. $V$'nin tam olarak bir $V'$ maksimal alt modülü vardır ve $V'$, $V$'nin $V$ dışındaki her alt modülünü içerir. Demek ki $V/V'$, $V$'nin biricik indirgenemez bölüm modülüdür.
:::

::: proof
Plan, PBW tabanını $\mathfrak{n}^-$ başta olacak biçimde sıralamak ve her ağırlığın tek terimlilerini saymaktır. Sonra alt modüller ağırlık uzaylarına ayrılır.

1. $h_1, \dots, h_\ell$, $H$'nin bir tabanı olsun. @eq:hwm-triangular ve @thm:pbw-theorem gereğince
$$ y_1^{a_1} \cdots y_N^{a_N}\, h_1^{b_1} \cdots h_\ell^{b_\ell}\, x_1^{c_1} \cdots x_N^{c_N} $$ {#eq:hwm-pbw-order}
çarpımları $U(\mathfrak{g})$'nin bir tabanıdır. Bunlardan birini $v$'ye uygulayın. Bir $c_j > 0$ ise sonuç $0$'dır. Bütün $c_j$'ler $0$ ise $h_i$ çarpanları $v$'yi sayılarla çarpar. Demek ki $U(\mathfrak{g})v$'yi $y_1^{a_1} \cdots y_N^{a_N}v$ vektörleri gerer.

2. @lem:hwm-weights gereğince $y_1^{a_1} \cdots y_N^{a_N}v$ vektörü $V_{\lambda - \gamma}$'nın içindedir; burada
$$ \gamma = a_1\beta_1 + \dots + a_N\beta_N \in Q^+ . $$ {#eq:hwm-gamma}
Demek ki $V$, $\gamma \in Q^+$ olan $V_{\lambda - \gamma}$ uzaylarının toplamıdır. Bütün ağırlık uzaylarının toplamı direkttir, dolayısıyla $V$'nin başka ağırlığı yoktur ve $V_{\lambda - \gamma}$'yı @eq:hwm-gamma eşitliğini sağlayan tek terimliler gerer. $\gamma$'nın katsayılarının toplamı en az $a_1 + \dots + a_N$'dir. Demek ki böyle sonlu sayıda tek terimli vardır ve $\dim V_{\lambda - \gamma}$ sonludur.

3. $\gamma = 0$ için bütün $a_j$'ler $0$'dır ve biricik tek terimli $v$'nin kendisidir.

4. $W \neq V$ bir alt modül olsun. @lem:hwm-weights gereğince $W$, $W \cap V_\mu$ uzaylarının direkt toplamıdır. $W \cap V_\lambda \neq 0$ ise 3. iddia gereğince $v \in W$ ve $W = V$ olur. Demek ki
$$ W \subseteq \bigoplus_{\mu \neq \lambda} V_\mu . $$
$V'$, bütün $W \neq V$ alt modüllerinin toplamı olsun. Aynı direkt toplamın içindedir, dolayısıyla $v \notin V'$ ve $V' \neq V$'dir. Demek ki $V'$ biricik maksimal alt modüldür ve $V/V'$ biricik indirgenemez bölüm modülüdür.
:::

2\. ve 3. iddialara göre $V$'nin en yüksek ağırlığı, @eq:hwm-order sıralamasına göre en büyük ağırlıktır. Demek ki $V$, $\lambda$'yı belirler; $v$'yi de bir çarpan farkıyla belirler.

Sonlu boyutta Weyl teoremi daha fazlasını verir.

::: corollary cor:hwm-irreducible (Sonlu boyut) {lean="none: needs the structure theorem for highest weight modules, which Mathlib does not have"}
Sonlu boyutlu bir en yüksek ağırlık modülü indirgenemezdir.
:::

::: proof
$V'$, $V$'nin maksimal alt modülü olsun. @thm:ssla-weyl gereğince $V = V' \oplus W$ olan bir $W$ alt modülü vardır. $V' \neq V$ olduğundan $W \neq 0$'dır, dolayısıyla $W$, $V'$'nün içinde değildir. @thm:hwm-structure gereğince $W = V$'dir. Demek ki $V' = 0$'dır.
:::

::: example ex:hwm-sym2 (Simetrik kare)
$S^2\mathbb{C}^3$'te $e_1^2$ vektörü, ağırlığı $2\varepsilon_1$ olan bir en yüksek ağırlık vektörüdür. Modülü üretir:
$$ E_{21}e_1^2 = 2e_1e_2, \quad E_{31}e_1^2 = 2e_1e_3, \quad E_{21}^2e_1^2 = 2e_2^2, \quad E_{21}E_{31}e_1^2 = 2e_2e_3, \quad E_{31}^2e_1^2 = 2e_3^2 . $$
@cor:hwm-irreducible gereğince $S^2\mathbb{C}^3$ indirgenemezdir. $\lambda = 2\varepsilon_1$ ile altı ağırlık, $(a, b) = (0, 0), (1, 0), (1, 1), (2, 0), (2, 1), (2, 2)$ için $\lambda - a\alpha_1 - b\alpha_2$'dir.
:::

::: check chk:hwm-highest
1. $V$, $n \geq 2$ için $\mathfrak{sl}_n$'nin adjoint modülü olsun. Bir en yüksek ağırlık vektörü bulun ve ağırlığını basit kökler cinsinden yazın.
2. $V$ ve $V'$, en yüksek ağırlıkları farklı olan en yüksek ağırlık modülleri olsun. $V \oplus V'$ bir en yüksek ağırlık modülü olabilir mi?
:::
