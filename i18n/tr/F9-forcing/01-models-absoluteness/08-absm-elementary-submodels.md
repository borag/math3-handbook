---
title: Sayılabilir elemanter alt modeller
source: content/F9-forcing/01-models-absoluteness/08-absm-elementary-submodels.md
source_hash: "209134a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılabilir bir alt model, kardinalitesi $\aleph_1$ olan kümeler hakkındaki önermeler için kendi başına da bir araçtır.

Düzenli ve sayılamaz bir $\theta$ için, bir $V_\beta$ aşaması yerine $H(\theta)$'yı alırız. @thm:absm-h-kappa gereğince bu, kuvvet kümesi aksiyomu olmadan ZFC'nin bir modelidir ve bu, bütün aksiyomlar için aynı anda geçerlidir.

$X \preccurlyeq H(\theta)$ olsun, yani $(X, \in)$, $(H(\theta), \in)$ yapısının bir elemanter alt yapısı olsun (@def:lsk-elementary-substructure). Bu özelliği çoğunlukla tek biçimde kullanırız. $b \in H(\theta)$, $H(\theta) \models \varphi[a_1, \dots, a_n, b]$ koşulunu sağlayan biricik eleman olsun; burada $a_1, \dots, a_n \in X$. O zaman $b \in X$ olur. Gerçekten de $H(\theta) \models \exists y\, \varphi[a_1, \dots, a_n]$ olduğundan, Tarski ve Vaught testi gereğince (@thm:lsk-tarski-vaught) bir $b' \in X$, $\varphi$'yi sağlar ve $b' = b$ olur. Sözle: *$H(\theta)$'da $X$'in elemanlarından tanımlanabilen her şey $X$'tedir*.

::: example ex:absm-submodel-elements ($X$'te neler olmak zorundadır)
$X \preccurlyeq H(\theta)$ olsun. Boş küme tanımlanabilir, bu yüzden $0 \in X$. $n$'nin ardılı $n$'den tanımlanabilir, bu yüzden tümevarımla $1, 2, 3, \dots \in X$. $\omega$ kümesi en küçük limit ordinaldir, bu yüzden $\omega \in X$. $X$ kümesi $\omega + \omega$'yı ve $n \mapsto n^2$ fonksiyonunu da içerir. $\theta > \omega_1$ ise $\omega_1 \in X$ olur: $\omega_1$, $\omega$'dan kendisine örten bir fonksiyon bulunmayan en küçük $\alpha > 0$ ordinalidir. $H(\theta)$ bu konuda haklıdır, çünkü $\omega$'dan sayılabilir ordinallere giden bütün örten fonksiyonları içerir.

Ama $X$ sayılabilir ise $\omega_1$'in elemanlarının çoğu $X$'te değildir. Bu yüzden $X$ geçişken değildir: $\omega_1 \in X$ ve $\omega_1 \not\subseteq X$.
:::

::: proposition prop:absm-submodels (Sayılabilir elemanter alt modeller)
$\theta$ düzenli ve sayılamaz bir kardinal, $X \preccurlyeq H(\theta)$ de sayılabilir olsun.

1. $\omega \subseteq X$. $a \in X$ sayılabilir ise $a \subseteq X$.
2. $X \cap \omega_1$ sayılabilir bir limit ordinaldir. Onu $\delta_X$ ile gösteririz.
3. Her $p \in H(\theta)$ için
$$ \{X \cap \omega_1 : X \preccurlyeq H(\theta), \ X \text{ sayılabilir}, \ p \in X\} $$
kümesi $\omega_1$'de bir club içerir.
4. $X$'in çöküşü $M$, kuvvet kümesi aksiyomu olmadan ZFC'nin sayılabilir geçişken bir modelidir. $\theta > \omega_1$ ise ve $\pi : X \to M$ izomorfizma ise, $\alpha < \delta_X$ için $\pi(\alpha) = \alpha$ ve ayrıca $\pi(\omega_1) = \delta_X = \omega_1^M$ olur.
:::

::: proof
*Madde 1.* Örnek $\omega \subseteq X$ olduğunu verir. $a \in X$ sayılabilir ve boştan farklı olsun. $\omega$'dan $a$'ya örten bir fonksiyon vardır. Bu fonksiyon $H(\theta)$'nın sayılabilir bir alt kümesidir, bu yüzden @lem:absm-h-kappa içindeki madde 3 gereğince $H(\theta)$'nın bir elemanıdır. Demek ki $H(\theta)$, “$\omega$'dan $a$'ya örten bir fonksiyon vardır” cümlesini sağlar. Tarski ve Vaught testi gereğince bir $f \in X$ böyle bir fonksiyondur. Her $n \in \omega$ için $f(n)$, $f$ ve $n$'den tanımlanabilir, bu yüzden $f(n) \in X$. Buna göre $a = \{f(n) : n \in \omega\} \subseteq X$.

*Madde 2.* $\alpha \in X \cap \omega_1$ olsun. O zaman $\alpha$ sayılabilirdir, bu yüzden madde 1 gereğince $\alpha \subseteq X$. Demek ki $X \cap \omega_1$ ordinallerden oluşan geçişken bir kümedir ve bir ordinaldir. $X$ sayılabilir olduğundan o da sayılabilirdir. $\alpha \in X$ ise $\alpha + 1 \in X$ olur, bu yüzden $X \cap \omega_1$ bir limit ordinaldir.

*Madde 3.* $\alpha < \omega_1$ için sayılabilir $X_\alpha \preccurlyeq H(\theta)$ kümelerini özyinelemeyle seçeriz. $X_0$, $p \in X_0$ olan herhangi bir sayılabilir elemanter alt modeldir (@thm:lsk-downward). $X_{\alpha + 1}$, $X_\alpha \cup \{\delta_{X_\alpha}\}$ kümesini alt küme olarak içeren sayılabilir bir elemanter alt model olsun. Bu mümkündür, çünkü $\delta_{X_\alpha} < \omega_1 \le \theta$ ordinali $H(\theta)$'dadır. Bir $\lambda$ limiti için $X_\lambda = \bigcup_{\alpha < \lambda} X_\alpha$ olsun. Bu sayılabilir bir kümedir. Tarski ve Vaught testi gereğince bir elemanter alt modeldir. Gerçekten de $a_1, \dots, a_n \in X_\lambda$ parametrelerinin hepsi aynı $X_\alpha$'dadır. $H(\theta) \models \exists y\, \varphi[a_1, \dots, a_n]$ ise zaten $X_\alpha$'da bir tanık vardır.

$\delta_\alpha = X_\alpha \cap \omega_1$ olsun. O zaman $\delta_\alpha \in X_{\alpha + 1}$, bu yüzden $\delta_\alpha < \delta_{\alpha + 1}$. Bir $\lambda$ limiti için $\delta_\lambda = \bigcup_{\alpha < \lambda} \delta_\alpha$ olur. Demek ki $\alpha \mapsto \delta_\alpha$, $\omega_1$'den $\omega_1$'e kesin artan ve sürekli bir fonksiyondur. Görüntü kümesi $C$ sınırsızdır, çünkü $\delta_\alpha \ge \alpha$. $C$ kapalıdır: $\gamma < \omega_1$, $C$'nin $\delta_\alpha$ elemanlarının bir limiti ise, $\lambda$ bu $\alpha$'ların supremumu olsun. $\lambda$, $\omega_1$'in altında bir limit ordinaldir ve $\gamma = \delta_\lambda \in C$. Demek ki $C$ bir clubdır ve verilen kümenin bir alt kümesidir.

*Madde 4.* ZFC'nin kuvvet kümesi dışındaki bütün aksiyomları $H(\theta)$'da doğrudur, bu yüzden $X$'te ve $M$'de de doğrudur. $\alpha < \delta_X$ ise $\alpha \in X$ olur ve $\delta_X \subseteq X$ geçişkendir. Bu yüzden @lem:absm-collapse gereğince $\pi(\alpha) = \alpha$. O lemmanın birinci maddesi gereğince $\pi(\omega_1) = \{\pi(\alpha) : \alpha \in X \cap \omega_1\} = \delta_X$. $H(\theta)$, “$\omega_1$ ilk sayılamaz ordinaldir” cümlesini sağlar, bu yüzden $M$ de bunu $\pi(\omega_1)$ hakkında sağlar.
:::

Madde 3'ün ispatı, $\omega_1$ tane alt model seçimi için seçim aksiyomunu kullanır. $\theta = \omega_1$ durumuna izin verilir. Bu durumda $H(\theta)$'nın bütün elemanları sayılabilirdir, bu yüzden madde 1 gereğince her sayılabilir $X \preccurlyeq H(\omega_1)$ geçişkendir.

@fig:absm-collapse, $\theta = \omega_3$ durumunu gösterir.

::: figure fig:absm-collapse {fig=f9-absm-collapse width=0.95}
Sayılabilir bir $X \preccurlyeq H(\omega_3)$ ve çöküşü $M$. Üst çizgi: $H(\omega_3)$'ün ordinalleri; $X$'in ordinalleri kalın parçalar ve noktalarla gösterilmiştir. $X$, $\delta_X$'in altındaki bütün ordinalleri içerir ve $\delta_X$'ten $\omega_1$'e kadar hiçbir ordinal içermez. Alt çizgi: $M$'nin ordinalleri. Boşluklar kapanmıştır, $\omega_1$, $\delta_X$'e gider ve $\omega_2$, $X \cap \omega_2$'nin sıra tipine gider.
:::

Şekilde $\beta < \delta_X$ olmak üzere $\omega_1 + \beta$ ordinali $\delta_X + \beta$'ya gider. $H(\omega_3)$'ün $\omega_1$ ve $\omega_2$ hakkında söylediği her şeyi $M$, iki sayılabilir ordinal hakkında söyler.

## Alt modeller nasıl kullanılır

::: example ex:absm-submodel-club (Bir club $\delta_X$'i içerir)
$C$, $\omega_1$'de bir club olsun ve $X \preccurlyeq H(\omega_2)$, $C \in X$ olan sayılabilir bir alt model olsun. $\delta_X \in C$ olduğunu gösterelim. Her $\beta < \delta_X$ için $\beta \in X$ olur ve $H(\omega_2)$, “$\gamma \in C$ olan ve $\gamma \ge \beta$ koşulunu sağlayan bir ordinal vardır” cümlesini sağlar. Bu yüzden $X$'te böyle bir $\gamma$ vardır ve $\beta \le \gamma < \delta_X$. Demek ki $C$, $\delta_X$'te sınırsızdır. $C$ kapalı olduğundan $\delta_X \in C$.

$X$ sayılabilir sayıda club içeriyorsa $\delta_X$ bunların hepsindedir, bu yüzden kesişimleri boş değildir.
:::

Metinlerde sık sık “$\theta$ yeterince büyük olsun” denir. Bu, ispattaki bütün kümelerin ve ispatın kullandığı ölçüde bunların kuvvet kümelerinin $H(\theta)$'da olduğu anlamına gelir.

::: check chk:absm-elementary-submodels
1. $X \preccurlyeq H(\omega_2)$ sayılabilir olsun. $\delta_X \in X$ midir? $\mathcal{P}(\omega) \in X$ midir?
2. $X \preccurlyeq H(\omega_2)$ sayılabilir olsun ve $f \in X$, $\omega_1$'den $\omega_1$'e bir fonksiyon olsun. $f(\alpha) < \delta_X$ eşitsizliğinin her $\alpha < \delta_X$ için sağlandığını gösterin.
3. Sayılabilir bir $X \preccurlyeq H(\omega_1)$ alt modelinin çöküşü nedir?
:::
