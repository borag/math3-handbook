---
title: "En yüksek ağırlık teoremi"
source: content/G12-lie-groups/09-weyl-formulas/05-wint-highest-weight.md
source_hash: "90d0c645"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi ağırlıklar en yüksek ağırlıktır ve en yüksek ağırlık temsili belirler mi?

## İndirgenemez temsillerin listesi

::: theorem thm:wint-highest-weight (En yüksek ağırlık teoremi) {lean="none: the proof needs the Weyl character formula and the Peter-Weyl theorem, which this library has not stated yet"}
$G$, $T$ maksimal simidi olan bir kompakt bağlantılı Lie grubu olsun ve pozitif kökleri sabit tutalım. $V$'yi en yüksek ağırlığına götüren dönüşüm, izomorfizma farkıyla indirgenemez temsillerin $\widehat G$ kümesinden $X^*(T)$'deki baskın ağırlıkların kümesine birebir örten bir dönüşümdür.
:::

En yüksek ağırlığı $\lambda$ olan temsil için $V(\lambda)$, karakteri için $\chi_\lambda$ yazarız.

::: proof
*Farklı temsillerin ağırlıkları farklıdır.* $\lambda$ en yüksek ağırlığı, $T$'nin düzenli elemanları üzerinde $\chi_V$'yi belirler (@thm:wint-character-formula). Bunlar $T$'de yoğundur, çünkü tümleyenleri kapalıdır ve ölçüsü $0$'dır; $\chi_V$ de süreklidir. Demek ki $\lambda$, $\chi_V$'yi $T$ üzerinde ve $G$ üzerinde, bu nedenle de $V$'yi belirler (@cor:pewe-characters).

*Her baskın ağırlık ortaya çıkar.* Baskın bir $\lambda \in X^*(T)$'nin hiçbir $V \in \widehat G$'nin en yüksek ağırlığı olmadığını varsayalım. @cor:pewe-class-functions ile çelişen bir sınıf fonksiyonu ararız.

$G$ üzerindeki sürekli bir $F$ sınıf fonksiyonu için şöyle koyalım:
$$ \Lambda(F) = \frac{1}{|W|}\int_T F|_T\,A_\rho\,\overline{A_{\lambda + \rho}} \, dt . $$ {#eq:wint-functional}
@eq:wint-class ve @eq:wint-a-rho gereğince $|F|_T A_\rho|^2$'nin $T$ üzerindeki ortalaması $|W|\,\lVert F \rVert^2$'dir. Demek ki Cauchy-Schwarz eşitsizliği gereğince $|\Lambda(F)| \le \lVert F \rVert$'dir. $V \in \widehat G$'nin en yüksek ağırlığı $\mu$ olsun. O zaman $\chi_VA_\rho = A_{\mu + \rho}$ ve $\mu \ne \lambda$'dır, dolayısıyla @lem:wint-alternating gereğince $\Lambda(\chi_V) = 0$'dır. @cor:pewe-class-functions gereğince $\chi_V$'lerin, $\lVert F - s_n \rVert \to 0$ olan sonlu $s_n$ bileşimleri vardır. Bunlar süreklidir ve $\Lambda(s_n) = 0$'dır. Demek ki $|\Lambda(F)| = |\Lambda(F - s_n)| \le \lVert F - s_n \rVert \to 0$'dır ve her sürekli $F$ için $\Lambda(F) = 0$'dır.

Şimdi Weyl grubu üzerinden alınan şu toplamı düşünün:
$$ S_\lambda = \sum_{u \in W} e^{u\lambda} . $$ {#eq:wint-orbit-sum}
Bu, $T$ üzerinde, $W$'nin koruduğu sürekli bir fonksiyondur. @cor:mtor-classes gereğince eşlenik sınıflarının uzayı üzerinde sürekli bir fonksiyondur, dolayısıyla $G$ üzerinde sürekli bir $F$ sınıf fonksiyonuna genişler. $S_\lambda A_\rho$ fonksiyonu alternedir ve katsayıları tam sayıdır. $e^{\lambda + \rho}$'nun katsayısını buluruz. Bir $e^{u\lambda}e^{w\rho}$ çarpımı, $u\lambda = \lambda + (\rho - w\rho) \ge \lambda$ ise bu terimi verir. Ama $u\lambda \le \lambda$'dır. Demek ki $u\lambda = \lambda$ ve $w = e$'dir. Katsayı, $u\lambda = \lambda$ olan $u \in W$'lerin $k$ sayısıdır ve $k \ge 1$'dir. @lem:wint-alternating gereğince $\Lambda(F) = k \ne 0$'dır. Bu bir çelişkidir.
:::

İspat $V(\lambda)$'yı kurmaz. O olmasaydı karakterlerin tam bir sistem olmayacağını gösterir. Kısım 9.8, $V(\lambda)$'yı $G$ üzerindeki fonksiyonların bir uzayı olarak bulur.

::: example ex:wint-lists (Bazı gruplar için listeler)
- *$SU(2)$.* Baskın ağırlıklar $m \ge 0$ olan $m\frac\alpha2$'lerdir ve $V(m\frac\alpha2) = V_m$'dir. Bu, @thm:sutw-irreducible ve @thm:sutw-complete teoremlerinin listesidir.
- *$SO(3)$.* Baskın ağırlıklar $l \ge 0$ olan $l\alpha$'lardır. Bunlar, $m = 2l$ çift sayı olan $V_m$'lerdir.
- *$SU(3)$.* Her $a, b \ge 0$ tam sayı ikilisi için, en yüksek ağırlığı $a\omega_1 + b\omega_2$ olan tek bir $V(a, b)$ temsili vardır.
- *$U(n)$.* Tam sayıların her $\lambda_1 \ge \dots \ge \lambda_n$ dizisi için tek bir temsil vardır. $(1, \dots, 1)$ dizisi determinanta, $(-1, \dots, -1)$ dizisi onun tersine aittir.
:::

$G$ yarı basit olsun. $V(\lambda)$'nın türevi, $\mathfrak{g}_{\mathbb{C}}$ karmaşık Lie cebirinin aynı ağırlıkları olan indirgenemez bir modülüdür. Demek ki A9'un $L(\lambda)$ modülüdür. $\mathfrak{g}_{\mathbb{C}}$ cebirinin, $P$'nin her baskın ağırlığı için sonlu boyutlu tek bir indirgenemez modülü vardır. Grup yalnızca $X^*(T)$'dekileri tutar. @prop:wint-lattices gereğince $X^*(T)$ kafesinin $P$'deki indeksi sonludur. Bölüm 10, bu indeksin $G$'nin temel grubunun mertebesi olduğunu gösterir.

## $V(\lambda)$'nın ağırlıkları

$V(\lambda)$'nın bütün $\mu$ ağırlıkları $\mu \le \lambda$'yı sağlar. Ağırlıkların kümesi $W$ altında değişmezdir ve bu nedenle her $w$ için $w\mu \le \lambda$'dır. $SU(3)$ için bkz. @fig:wint-weights.

::: figure fig:wint-weights {fig=g12-wint-weights width=1.0}
$SU(3)$'ün, boyutları $8$, $10$ ve $27$ olan $V(1, 1)$, $V(3, 0)$ ve $V(2, 2)$ temsillerinin ağırlıkları. Sayılar katlılıklardır. Altıgenlerde bir katmandan sonrakine $1$ artarlar.
:::

$\mu$, indirgenemez olması gerekmeyen bir $U$ temsilinin maksimal bir ağırlığı ise $V(\mu)$, $U$'nun içinde bulunur: indirgenemez bir parçanın $\mu$ ağırlığı vardır ve onun en yüksek ağırlığı daha büyük olamaz. Örneğin $V(\lambda) \otimes V(\mu)$, $V(\lambda + \mu)$'yü içerir. $V(\lambda)$'nın dualinin ağırlıkları, $V(\lambda)$'nın $\mu$ ağırlıkları için $-\mu$'lerdir. En yüksek ağırlığı, $-\lambda$'nın yörüngesinin baskın elemanıdır. $U(n)$ için bu $(-\lambda_n, \dots, -\lambda_1)$'dir; $SU(3)$ için ise $V(a, b)^* \cong V(b, a)$'dır.

::: pitfall pit:wint-integral (Cebir için ya da grup için tam)
$P$'de baskın bir ağırlık olması yetmez. $G = SO(3)$ ve $\lambda = \frac\alpha2$ olsun. O zaman $A_{\lambda + \rho}/A_\rho = e^{i\theta/2} + e^{-i\theta/2}$, $\mathfrak{t}$ üzerinde iyi bir fonksiyondur, ama $T$ üzerinde bir fonksiyon değildir: $\theta$, $2\pi$ kadar arttığında işaret değiştirir. Bu nedenle $\lambda$'nın yalnızca eş kökler üzerindeki değerlerini değil, $X_*(T)$ üzerindeki değerlerini de kontrol edin.
:::

::: check chk:wint-highest-weight
1. $U(n)$'nin hangi $V(\lambda)$'larının boyutu $1$'dir?
2. $\Lambda^2\mathbb{C}^4$'ün, $SU(4)$'ün bir temsili olarak dualine izomorf olduğunu gösterin.
3. $SU(3)$'ün hangi indirgenemez temsilinin en yüksek ağırlığı $\rho$'dur? Bu temsilin sıfır ağırlık uzayı nedir?
:::
