---
title: N5'ten aritmetiğe
source: content/T4-elliptic-curves/08-complex-tori/01-ctor-recall.md
source_hash: "022a49d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım N5'teki kafesleri ve $\wp$ fonksiyonunu hatırlatır ve Bölüm 2'deki kiriş kuralının neden simit üzerindeki toplama olduğunu gösterir.

## Kafes ve eğrisi

$\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ kafesi, $\mathbb{R}$ üzerinde doğrusal bağımsız iki karmaşık sayı tarafından gerilir (@def:ell-lattice). Weierstrass fonksiyonu $\wp(z) = \wp(z; \Lambda)$, @def:ell-wp içindeki toplamdır. Çift bir fonksiyondur, periyotları $\Lambda$'dır ve kutupları yalnızca $\Lambda$'nın noktalarındaki çift katlı kutuplardır.

Değişmezleri $g_2(\Lambda) = 60G_4$ ve $g_3(\Lambda) = 140G_6$'dır; burada $G_k$, @def:ell-eisenstein içindeki gibidir. @eq:ell-differential-equation gereğince,
$$ \wp'(z)^2 = 4\wp(z)^3 - g_2\wp(z) - g_3 . $$
Demek ki $(\wp(z), \wp'(z))$ noktası
$$ E_\Lambda : \ Y^2 = 4X^3 - g_2X - g_3 , $$ {#eq:ctor-lattice-curve}
eğrisi üzerindedir. Bu, sonsuzdaki $O$ noktasıyla birlikte @def:ell-elliptic-curve içindeki eliptik eğridir. Diskriminantı $g_2^3 - 27g_3^2$, @prop:ell-distinct-roots gereğince $0$ değildir.

$Y = 2y$ koymak $E_\Lambda$ eğrisini $a = -g_2/4$, $b = -g_3/4$ olmak üzere $y^2 = x^3 + ax + b$ eğrisine çevirir. Diskriminantı $-16(4a^3 + 27b^2)$ (@def:glaw-discriminant), $-16(-g_2^3/16 + 27g_3^2/16) = g_2^3 - 27g_3^2$ olur.

$z \notin \Lambda$ için $\Phi(z) = (\wp(z), \wp'(z))$ ve $\Phi(0) = O$ ile tanımlanan $\Phi$ dönüşümü, $\mathbb{C}/\Lambda$ kümesinden $E_\Lambda$ üzerine birebir örten bir fonksiyondur (@prop:ell-torus-curve). Simit, karşılıklı kenarları yapıştırılmış paralelkenardır (@def:ell-torus) ve @fig:ctor-torus onu uzayda yapıştırır.

::: figure fig:ctor-torus {fig=t4-ctor-torus width=0.95}
Solda: kenarları $\omega_1$ ve $\omega_2$ olan bir periyot paralelkenarı. Bir okla işaretli iki kenar yapıştırılır, iki okla işaretli iki kenar da yapıştırılır. Ortada: ilk çifti yapıştırmak bir silindir verir. Sağda: silindirin uçlarını yapıştırmak uzayda bir simit verir. İşaretli iki çember paralelkenarın kenarlarından gelir.
:::

## Toplama kiriş kuralıdır

@eq:ell-group-law gereğince, kiriş ve teğet işlemi için $\Phi(z + w) = \Phi(z) + \Phi(w)$ olur. N5 bunu toplama teoremiyle ispatladı (@thm:ell-addition). Nedeni burada Bölüm 2'nin diliyle verelim.

$Y = mX + c$ doğrusunu alın. $z \notin \Lambda$ olan bir $\Phi(z)$ noktası bu doğru üzerindedir ancak ve ancak $h(z) = \wp'(z) - m\wp(z) - c$ sıfır ise. $h$ fonksiyonu eliptiktir ve kutupları yalnızca $\Lambda$'nın noktalarındaki üç katlı kutuplardır. Dolayısıyla mertebesi 3'tür ve @thm:ell-zeros-poles gereğince bir periyot paralelkenarında katlılıkla sayılmış üç sıfırı $z_1, z_2, z_3$ vardır. İki katlı bir sıfır, doğrunun eğriye teğet olduğu bir noktadır. Abel bağıntısı (@thm:ell-abel) gereğince,
$$ z_1 + z_2 + z_3 \in \Lambda . $$ {#eq:ctor-collinear}
Düşey bir doğru $E_\Lambda$ eğrisini $\Phi(z)$, $\Phi(-z)$ ve $O = \Phi(0)$ noktalarında keser. Bu yüzden @eq:ctor-collinear her doğru için geçerlidir.

Şimdi @def:glaw-group ile karşılaştırın. $P = \Phi(z)$ ve $Q = \Phi(w)$ için, bunların doğrusu üzerindeki üçüncü nokta $P * Q$, $\Phi(-z - w)$ noktasıdır. $O$ ile $\Phi(u)$ noktasından geçen doğru üzerindeki üçüncü nokta $\Phi(-u)$'dur. Buna göre
$$ P + Q = O * (P * Q) = \Phi(z + w) . $$
Kısa biçim için $Y = 2y$ dönüşümü, genel durumda ise $Y = 2y + a_1x + a_3$ dönüşümü doğruları doğrulara götürür ve $O$'yu sabit tutar. Bu yüzden aynı sonuç her Weierstrass biçiminde geçerlidir (@fig:ctor-addition).

::: figure fig:ctor-addition {fig=t4-ctor-addition width=0.95}
İki resimde toplama, kafes biçimindeki $y^2 + y = x^3 - x$ eğrisi için. Solda: periyot paralelkenarında $z_P$, $z_Q$ ve $z_P + z_Q$ noktaları ve toplanan vektörler. Sağda: $P$ ve $Q$ gerçek noktaları, kirişleri üzerindeki üçüncü nokta $P * Q$ ve $P * Q$'nun yansıması olarak $P + Q$.
:::

$\wp$ çift fonksiyon ve $\wp'$ tek fonksiyon olduğundan, $\Phi(-z) = (\wp(z), -\wp'(z))$ noktası, $P = \Phi(z)$ noktasının yansıması $-P$'dir.

Bu bölümün eklediği şey, bir eğriden kafesine geri dönen yoldur (@sec:ctor-uniformization, @sec:ctor-periods) ve bu yolun burulma, gerçek noktalar ve dönüşümler için kullanımıdır.

::: check chk:ctor-recall
1. $\mathbb{C}/\Lambda$ kümesinin hangi $z$ noktalarında $\Phi(z)$ noktası $X$ ekseni üzerindedir?
2. $E_\Lambda$ üzerinde bir doğrudaki üç noktanın $z$ değerleri $z_1$, $z_2$ ve $z_3$'tür. $z_1 = z_2 = z$ ise $z_3$ nedir ve doğru $\Phi(z)$ noktasında ne yapar?
3. $y^2 = x^3 - x$ eğrisinin diskriminantının $64$ olduğunu ve kafes biçimi $Y^2 = 4X^3 - 4X$ için $g_2^3 - 27g_3^2 = 64$ olduğunu kontrol edin.
:::
