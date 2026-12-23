---
title: "Ağırlık kafesi"
source: content/A9-lie-algebras/11-highest-weight-modules/02-hwm-weights.md
source_hash: "07f2cb94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün sonlu boyutlu modüllerin ağırlıkları $H^*$ içindeki ortak bir kafeste bulunur.

## Tam sayı değerli ağırlıklar

$\lambda \in H^*$ ve $\alpha \in \Phi$ için $\langle\lambda, \alpha\rangle = \lambda(h_\alpha)$ yazarız. $\lambda$ bir kök olduğunda bu, @eq:rtsp-cartan-integer gereğince, Bölüm 7'nin $\langle\lambda, \alpha\rangle$ tam sayısıdır. Demek ki doğrusallıktan, köklerin gerdiği $E$ gerçek uzayı üzerinde Bölüm 7'deki eşlemedir. $s_\alpha(\lambda) = \lambda - \langle\lambda, \alpha\rangle\alpha$ yansıması $H^*$'a genişler; $W$'nin etkisi de genişler.

::: definition def:hwm-weight-lattice (Ağırlık kafesi)
$\Lambda = \{\lambda \in H^* : \langle\lambda, \alpha\rangle \in \mathbb{Z} \text{, şu köklerin her biri için: } \alpha \in \Phi\}$ kümesine $\Phi$'nin **ağırlık kafesi** (weight lattice) denir.
:::

::: lean def:hwm-weight-lattice
:::

$\Lambda$, $H^*$'ın bir alt grubudur. $Q$ [[root-lattice|kök kafesini]] içerir (@thm:rtsp-euclidean).

Basit köklerin $h_{\alpha_1}, \dots, h_{\alpha_\ell}$ eş kökleri $H$'nin bir tabanını oluşturur. Çünkü Killing formunun $H \cong H^*$ izomorfizması $h_{\alpha_i}$'yi $2\alpha_i/(\alpha_i, \alpha_i)$'ye götürür ve $\Delta$, $H^*$'ın bir tabanıdır. Demek ki dual taban vardır.

::: definition def:hwm-fundamental-weight (Temel ağırlıklar)
$1 \leq i, j \leq \ell$ için $\langle\omega_i, \alpha_j\rangle = \delta_{ij}$ olan $\omega_1, \dots, \omega_\ell \in H^*$ elemanlarına **temel ağırlıklar** (fundamental weights) denir.
:::

::: lean def:hwm-fundamental-weight
:::

::: proposition prop:hwm-lattice-basis (Ağırlık kafesinin bir tabanı) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
Bir $\lambda \in H^*$ elemanı, ancak ve ancak her $i$ için $\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$ ise $\Lambda$'dadır. Demek ki $\Lambda$, tabanı $\omega_1, \dots, \omega_\ell$ olan bir serbest değişmeli gruptur. $\Lambda$, $E$'nin içindedir ve $W$ onu kendisinin üzerine götürür.
:::

::: proof
$\Lambda'$, her $i$ için $\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$ olan $\lambda$'ların kümesi olsun. Her $\lambda \in H^*$ için $\lambda = \sum_i \langle\lambda, \alpha_i\rangle\omega_i$'dir, dolayısıyla $\omega_i$'ler $\Lambda'$ grubunun bir tabanıdır. Özel olarak $\alpha_i = \sum_j \langle\alpha_i, \alpha_j\rangle\omega_j$'dir. $\Delta$ da $H^*$'ın bir tabanı olduğundan bu tam sayıların matrisi tersinirdir. Demek ki her $\omega_i$, $\Delta$'nın rasyonel katsayılı bir bileşimidir ve $\Lambda' \subseteq E$'dir.

$\lambda \in \Lambda'$ ise, $\alpha_i \in \Lambda'$ olduğundan $s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$, $\Lambda'$'nün içindedir. Buradan her $w \in W$ için $w\Lambda' = \Lambda'$'dür (@thm:wgrp-generated). $\beta$ bir pozitif kök olsun. @prop:rsys-add-simple gereğince bir $w \in W$ ve bir $i$ için $\beta = w\alpha_i$'dir. @prop:wgrp-finite gereğince $\langle\lambda, \beta\rangle = \langle w^{-1}\lambda, \alpha_i\rangle \in \mathbb{Z}$'dir. $\langle\lambda, -\beta\rangle = -\langle\lambda, \beta\rangle$ olduğundan bu, $\Lambda' = \Lambda$ verir.
:::

Demek ki $\Lambda$'nın bir noktası, $\ell$ tane $p_i = \langle\lambda, \alpha_i\rangle$ tam sayısından oluşan bir listedir. $p_1\omega_1 + \dots + p_\ell\omega_\ell$ yerine sık sık $(p_1, \dots, p_\ell)$ yazarız. $\mathfrak{sl}_n$'de $\langle\varepsilon_k, \alpha_i\rangle = \delta_{ki} - \delta_{k,i+1}$'dir, dolayısıyla $1 \leq k \leq n - 1$ için $\omega_k = \varepsilon_1 + \dots + \varepsilon_k$'dir.

::: proposition prop:hwm-index (Kök kafesinin indeksi) {lean="none: the index of the root lattice in the weight lattice is a determinant; Mathlib does not state it"}
$A = (\langle\alpha_i, \alpha_j\rangle)$ olsun. O zaman $\Lambda/Q$, mertebesi $\det A$ olan sonlu bir gruptur.
:::

::: proof
$A$'nın satırları, $\alpha_i$'lerin $(\omega_j)$ tabanındaki koordinatlarıdır. @thm:fab-smith gereğince $\Lambda$'nın ve $Q$'nun, matrisin $d_i \geq 0$ tam sayılarıyla $\operatorname{diag}(d_1, \dots, d_\ell)$ olduğu tabanları vardır ve $\det A = \pm d_1 \cdots d_\ell$'dir. $\det A \neq 0$ olduğundan $\Lambda/Q$ bölüm grubu, $\mathbb{Z}/d_i$ gruplarının direkt toplamıdır ve mertebesi $\lvert\det A\rvert$'dır. $A$ matrisi, $((\alpha_i, \alpha_j))$ Gram matrisi ile, elemanları $2/(\alpha_j, \alpha_j) > 0$ olan köşegen matrisin çarpımıdır. Bir tabanın Gram matrisinin determinantı pozitiftir, dolayısıyla $\det A > 0$'dır.
:::

::: example ex:hwm-lattice-rank-two (Rank iki)
$A_2$ için $A$'nın satırları $(2, -1)$ ve $(-1, 2)$'dir, dolayısıyla indeks $3$'tür. Burada $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$ ve $\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$'dir. @fig:hwm-lattice-a2 iki kafesi de gösterir.

$B_2$ için $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2$ alırız (@ex:rsys-b2-base). Satırlar $(2, -2)$ ve $(-1, 2)$'dir, indeks $2$'dir. Burada $\omega_1 = \varepsilon_1$ ve $\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$'dir (@fig:hwm-fundamental-b2).

$\alpha_1$ kökü kısa olmak üzere $G_2$ için satırlar $(2, -1)$ ve $(-3, 2)$'dir. İndeks $1$'dir, dolayısıyla $\Lambda = Q$'dur; $\omega_1 = 2\alpha_1 + \alpha_2$ ve $\omega_2 = 3\alpha_1 + 2\alpha_2$'dir.
:::

::: figure fig:hwm-lattice-a2 {fig=a9-hwm-lattice-a2 width=0.72}
$A_2$'nin ağırlık kafesi. Büyük noktalar $Q$ kök kafesidir. Küçük noktalar ve küçük çemberler, onun $\Lambda$ içindeki öteki iki yan kümesi, yani $\omega_1$'in ve $\omega_2$'nin yan kümeleridir. Oklar basit kökler ve temel ağırlıklardır.
:::

::: figure fig:hwm-fundamental-b2 {fig=a9-hwm-fundamental-b2 width=0.62}
$B_2$'nin kökleri ve temel ağırlıkları. Gölgeli bölge temel odadır. Noktalar $\Lambda$'nın noktalarıdır, büyük olanlar $Q$'dadır.
:::

## Sonlu boyutlu modüllerin ağırlıkları

::: proposition prop:hwm-weights-integral (Sonlu boyutlu modüllerin ağırlıkları) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
$V$ sonlu boyutlu bir $\mathfrak{g}$-modülü, $\mu$, $V$'nin bir ağırlığı ve $\alpha \in \Phi$ olsun.

1. $\mu \in \Lambda$.
2. Her $w \in W$ için $\dim V_{w\mu} = \dim V_\mu$'dür. Demek ki $W$, $V$'nin ağırlıklarını permüte eder ve katlılıkları korur.
3. $m = \langle\mu, \alpha\rangle \geq 0$ ise $0 \leq k \leq m$ için $\dim V_{\mu - k\alpha} \geq \dim V_\mu$'dür. Demek ki $\mu, \mu - \alpha, \dots, \mu - m\alpha$ ağırlıktır.
:::

::: proof
$S_\alpha$, @eq:rtsp-triple ile verilen $e_\alpha, h_\alpha, f_\alpha$ üçlüsünün germesi, yani $\mathfrak{sl}_2$'nin bir kopyası olsun. $e_\alpha$ ve $f_\alpha$ ağırlığı $\pm\alpha$ kadar değiştirdiğinden $U = \sum_{k \in \mathbb{Z}} V_{\mu + k\alpha}$ uzayı sonlu boyutlu bir $S_\alpha$-modülüdür. $m = \langle\mu, \alpha\rangle$ olmak üzere $h_\alpha$ elemanı $V_{\mu + k\alpha}$ üzerinde $m + 2k$ sayısı olarak etki eder. Bu sayılar farklı $k$'ler için farklıdır, dolayısıyla $V_{\mu + k\alpha}$, $U$'nun, $\mathfrak{sl}_2$'nin $m + 2k$ ağırlığına ait ağırlık uzayıdır.

@prop:sltw-symmetric gereğince $m$ bir tam sayıdır; bu, 1. maddeyi ispatlar. $U$'nun $m$ ve $-m$ ağırlıklarının katlılıkları eşittir ve $-m$, $\mu - m\alpha = s_\alpha(\mu)$'ye aittir. Yansımalar $W$'yi üretir, dolayısıyla 2. madde elde edilir. 3. madde için $0 \leq k \leq m$ olsun. $U$'nun katlılıkları $-m$ ağırlığından başlayarak $2$'lik adımlarla $0$'a ya da $1$'e kadar artar, sonra azalır. Demek ki $m - 2k$'nin katlılığı en az $m$'ninki kadardır.
:::

::: definition def:hwm-dominant (Baskın ağırlıklar)
$1 \leq i \leq \ell$ için $\langle\lambda, \alpha_i\rangle \geq 0$ olan bir $\lambda \in \Lambda$'ya **baskın ağırlık** (dominant weight) denir; baskın tam ağırlık da denir. Baskın ağırlıkların kümesi $\Lambda^+$'dır.
:::

::: lean def:hwm-dominant
:::

Demek ki baskın ağırlıklar, $\Lambda$'nın, @eq:wgrp-closed-chamber ile verilen $\overline{C}$ kapalı [[weyl-chamber|temel odasındaki]] noktalarıdır.

## Ağırlıkların yörüngeleri

@prop:wgrp-fundamental-domain gereğince $W$'nin $\Lambda$ içindeki her yörüngesi tam olarak bir baskın ağırlık içerir. Baskın bir $\lambda$'nın yörüngesinin eleman sayısı, $\lvert W\rvert$'nin sabitleyenin mertebesine bölünmesiyle bulunur. @prop:wgrp-stabilizer gereğince sabitleyeni, $\langle\lambda, \alpha_i\rangle = 0$ olan $s_i$'ler üretir. $\lvert W\rvert = 6$ olan $A_2$'de $(a, b)$'nin yörüngesinde $a, b > 0$ için $6$ nokta vardır. İki sayıdan biri $0$ olduğunda $3$ noktası vardır; $0$'ın yörüngesi ise tek bir noktadır.

Sıradaki algoritma önce baskın ağırlığı bulur, sonra @eq:hwm-order sıralamasında yalnızca aşağıya gider; burada $\mu \leq \lambda$, $\lambda - \mu$'nün basit köklerin bir toplamı olduğu anlamına gelir. Algoritma $s_i\mu$'yü @eq:wgrp-point ile hesaplar.

::: algorithm alg:hwm-orbit (Bir ağırlığın yörüngesi)
Girdi: $\langle\alpha_i, \alpha_j\rangle$ tam sayıları ve $p_j$ sayılarıyla verilen bir $\mu \in \Lambda$ ağırlığı. Çıktı: baskın ağırlık başta olmak üzere $W\mu$ yörüngesi.

1. Bir $p_i$ negatif olduğu sürece $\mu$'nün yerine $s_i\mu$'yü koyun.
2. Sonuçla bir liste başlatın. Listenin her $\nu$ elemanı için, sırayla, ve $\langle\nu, \alpha_i\rangle > 0$ olan her $i$ için, yeniyse $s_i\nu$'yü listenin sonuna ekleyin.
:::

$p_i < 0$ ise $s_i\mu = \mu - p_i\alpha_i > \mu$'dür. Yörünge sonludur, dolayısıyla 1. adım sona erer ve yörüngenin $\mu^+$ baskın ağırlığında biter. Özel olarak $\mu \leq \mu^+$'dır. Şimdi $\nu$ yörüngenin herhangi bir noktası olsun. 1. adım $\nu$'den yukarıya, $\mu^+$'ya götürür. Bu yolda $\kappa$'dan $s_i\kappa$'ya giden bir adımda $\langle\kappa, \alpha_i\rangle < 0$'dır, dolayısıyla $\langle s_i\kappa, \alpha_i\rangle > 0$'dır. Buna göre 2. adım yol boyunca geri gidebilir ve $\nu$'yü bulur. `examples/A9/weights` içindeki `Orbit` fonksiyonu bu algoritmadır.

::: check chk:hwm-weights
1. $\mathfrak{sl}_3$ için $\varepsilon_1$, $\varepsilon_2$ ve $\varepsilon_3$'ü $p_1\omega_1 + p_2\omega_2$ biçiminde yazın. Bunların hangileri baskındır?
2. $A_2$, $B_2$ ve $G_2$ için $-\omega_1$'in yörüngesindeki baskın ağırlığı bulun.
3. $\mu = \tfrac12\alpha_1$, $\mathfrak{sl}_2$'nin sonlu boyutlu bir modülünün ağırlığı olabilir mi? $\mathfrak{sl}_3$'ünkünün olabilir mi?
:::
