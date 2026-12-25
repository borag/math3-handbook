---
title: Kapalı ve dağılmalı kısmi sıralı kümeler
source: content/F9-forcing/07-chain-conditions/04-pcar-closed.md
source_hash: "5e2a6e79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zincir koşulları kardinalleri bir noktadan sonra korur. Şimdi kardinalleri bir noktaya kadar koruyacağız.

::: definition def:pcar-closed (Kapalı kısmi sıralı küme)
$\kappa$ sonsuz bir kardinal olsun. $\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. Her $\beta < \kappa$ ordinali ve $\mathbb{P}$ içindeki her azalan $(p_\xi)_{\xi < \beta}$ dizisi için, bütün $\xi < \beta$ için $q \le p_\xi$ olacak şekilde bir $q \in \mathbb{P}$ varsa, $\mathbb{P}$'ye **κ-kapalı kısmi sıralı küme** (κ-closed) denir. (Azalan demek, $\xi < \eta$ için $p_\eta \le p_\xi$ olması demektir.) $\omega_1$-kapalı bir kısmi sıralı kümeye *$\sigma$-kapalı* da denir.
:::

Her kısmi sıralı küme $\omega$-kapalıdır. $\sigma$-kapalı bir kısmi sıralı kümede her azalan $p_0 \ge p_1 \ge \dots$ dizisinin bir alt sınırı vardır. @fig:pcar-closed daha uzun bir dizinin nasıl kurulduğunu gösterir: her limit adımında bir alt sınır alınır.

::: lemma lem:pcar-fn-closed (Kısmi fonksiyonlar)
$\kappa$ düzenli bir sonsuz kardinal ise $\operatorname{Fn}(I, J, \kappa)$ $\kappa$-kapalıdır.
:::

::: proof
$(p_\xi)_{\xi < \beta}$, $\beta < \kappa$ olmak üzere azalan olsun ve $q = \bigcup_{\xi < \beta} p_\xi$ olsun. Herhangi iki $p_\xi$ aynı fonksiyonun parçalarıdır, bu yüzden $q$ bir fonksiyondur. $q$, her birinin büyüklüğü $\kappa$'dan küçük olan, $\kappa$'dan az sayıda kümenin birleşimidir. $\kappa$ düzenli olduğundan $|q| < \kappa$ olur.
:::

::: figure fig:pcar-closed {fig=f9-pcar-closed width=0.92}
$\sigma$-kapalı bir kısmi sıralı kümede, soldan sağa çizilmiş azalan bir dizi. $p_{n + 1}$ koşulu $\dot{f}$ fonksiyonunun bir değerini daha belirler. $p_\omega$ alt sınırı bütün $\dot{f}(0), \dot{f}(1), \dots$ değerlerini aynı anda belirler ve dizi onun altında devam eder.
:::

## Yeni fonksiyonlar

Küçük bir ordinal üzerinde yeni bir fonksiyon ortaya çıkmaması için bir kısmi sıralı küme neyi sağlamalıdır? Bir $\dot{f}$ adı için, $\dot{f}(\xi)$ değerini belirleyen koşullar açık yoğun bir $D_\xi$ kümesi oluşturur. Bütün değerleri belirleyen bir koşul, her $D_\xi$ kümesinin elemanıdır. Demek ki birçok açık yoğun kümenin ortak elemanlarına ihtiyacımız var.

::: definition def:pcar-distributive (Dağılmalı kısmi sıralı küme)
$\kappa$ sonsuz bir kardinal olsun. $\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. Açık yoğun kümelerden oluşan ve $\beta < \kappa$ olan her $(D_\xi)_{\xi < \beta}$ ailesi için $\bigcap_{\xi < \beta} D_\xi$ kesişimi yoğunsa, $\mathbb{P}$'ye **κ-dağılmalı kısmi sıralı küme** (κ-distributive) denir.
:::

Kesişim aynı zamanda açıktır. Bütün kitaplar aynı biçimde saymaz: bazıları bu adı $\kappa$ tane küme için kullanır, biz ise $\kappa$'dan az sayıda küme için kullanıyoruz.

::: proposition prop:pcar-distributive (Kapalı, dağılmalı, yeni fonksiyon yok)
$\kappa$, $M$'nin sonsuz bir kardinali olsun ve $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi olsun.

1. $\mathbb{P}$, $M$'de $\kappa$-kapalı ise $M$'de $\kappa$-dağılmalıdır.
2. $\mathbb{P}$, $M$'de $\kappa$-dağılmalı olsun, $G$, $\mathbb{P}$'de $M$ üzerinde jenerik olsun, $\beta < \kappa$ ve $B \in M$ olsun. O zaman $M[G]$'deki her $f: \beta \to B$ fonksiyonu $M$'dedir.
3. $\mathbb{P}$ ayırıcı ise ve madde 2'nin sonucu bütün $G$, $\beta < \kappa$ ve $B$ için doğruysa, $\mathbb{P}$, $M$'de $\kappa$-dağılmalıdır.
:::

::: proof
*Madde 1.* $M$'de çalışıyoruz. $(D_\xi)_{\xi < \beta}$, $\beta < \kappa$ olmak üzere açık yoğun kümeler olsun ve $p \in \mathbb{P}$ olsun. Bir seçim fonksiyonu kullanarak, özyinelemeyle azalan bir $(p_\xi)_{\xi \le \beta}$ dizisi kurarız. $p_0 = p$ olsun ve $p_{\xi + 1} \le p_\xi$, $D_\xi$'nin bir elemanı olsun. $\xi \le \beta$ bir limit ordinal ise $(p_\eta)_{\eta < \xi}$ dizisinin uzunluğu $\xi < \kappa$'dır ve $p_\xi$'yi bu dizinin bir alt sınırı olarak alırız. O zaman her $\xi < \beta$ için $p_\beta \le p_{\xi + 1} \in D_\xi$ olur. $D_\xi$ açık olduğundan $p_\beta \in D_\xi$ olur. Demek ki $p_\beta \le p$ kesişimdedir.

*Madde 2.* $\dot{f}$, $f$ için bir ad olsun ve $p \in G$, $\dot{f}$'nin $\check{\beta}$'dan $\check{B}$'ye bir fonksiyon olduğunu zorlasın. $\xi < \beta$ için $D_\xi$, şu özellikteki $q \in \mathbb{P}$ koşullarının kümesi olsun: ya $q \perp p$, ya da $q \le p$ ve en az bir $b \in B$ için $q \Vdash \dot{f}(\check{\xi}) = \check{b}$. @thm:fnam-definability gereğince $(D_\xi)_{\xi < \beta}$ dizisi $M$'dedir. Her $D_\xi$ açıktır. Yoğundur da: $r \in \mathbb{P}$ olsun. $r \perp p$ ise $r \in D_\xi$ olur. Değilse $r$ ile $p$'nin ortak bir genişletmesini alın ve onu @lem:fnam-decide gereğince değeri belirleyen bir koşula genişletin.

Demek ki $D = \bigcap_{\xi < \beta} D_\xi$ yoğundur ve bir $q \in G \cap D$ vardır. $q$ ve $p$'nin her ikisi de $G$'de olduğundan bağdaşırlar. Demek ki $q$, $\dot{f}$'nin bütün değerlerini belirler. Her $\xi < \beta$ için $f(\xi)$ değeri, $q \Vdash \dot{f}(\check{\xi}) = \check{b}$ koşulunu sağlayan biricik $b \in B$ elemanıdır. Bu, $f$'yi $M$'de tanımlar.

*Madde 3.* $(D_\xi)_{\xi < \beta} \in M$, $\beta < \kappa$ olmak üzere açık yoğun kümeler olsun ve $p \in \mathbb{P}$ olsun. @lem:fpos-maximal-antichain gereğince, $M$'de her $\xi$ için bir maksimal $A_\xi \subseteq D_\xi$ antizinciri seçin. $G$, $p \in G$ olan bir jenerik filtre olsun. Her $\xi$ için $G \cap A_\xi$ kümesinin tek bir elemanı vardır: $f(\xi)$. $f: \beta \to \mathbb{P}$ fonksiyonu $M[G]$'dedir, bu yüzden $M$'dedir. $r \le p$ olan bir $r \in G$, bütün $\xi < \beta$ için $\check{f}(\check{\xi}) \in \dot{G}$ olduğunu zorlar. Demek ki $r$'nin her genişletmesi $f(\xi)$ ile bağdaşır. $\mathbb{P}$ ayırıcı olduğundan $r \le f(\xi) \in D_\xi$ olur. Dolayısıyla her $\xi < \beta$ için $r \in D_\xi$ olur ve $r \le p$'dir.
:::

Demek ki ayırıcı kısmi sıralı kümeler için “$\kappa$-dağılmalı” ile “$\kappa$'nın altındaki ordinaller üzerinde yeni fonksiyon yok” aynı şeydir. “Ayırıcı” olmadan bu doğru olmayabilir. $q_0 > q_1 > q_2 > \dots$ olmak üzere $\mathbb{P} = \{q_0, q_1, q_2, \dots\}$ olsun. Bu kısmi sıralı küme hiçbir şey eklemez, ama açık yoğun $D_n = \{q_m : m \ge n\}$ kümelerinin kesişimi boştur.

::: theorem thm:pcar-closed (Kapalı kısmi sıralı kümeler κ'ya kadar olan kardinalleri korur)
$\kappa$, $M$'nin sonsuz bir kardinali olsun, $\mathbb{P} \in M$, $M$'de $\kappa$-kapalı olsun ve $G$, $\mathbb{P}$'de $M$ üzerinde jenerik olsun.

1. $\beta < \kappa$ bir ordinal, $B \in M$ ve $f \in M[G]$, $\beta$'dan $B$'ye bir fonksiyon ise $f \in M$ olur.
2. $M$'nin her $\mu < \kappa$ kardinali için $M$ ve $M[G]$ modellerinde $\mu$'nün alt kümeleri aynıdır.
3. Bir $\mu \le \kappa$ ordinali ancak ve ancak $M$'nin bir kardinali ise $M[G]$'nin bir kardinalidir.
4. $\lambda \in M$, $\operatorname{cf}^M(\lambda) \le \kappa$ olan bir limit ordinal ise $\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$ olur.

Bunların hepsi, $M$'de $\kappa$-dağılmalı olan her kısmi sıralı küme için doğrudur.
:::

::: proof
*Madde 1*, @prop:pcar-distributive ile verilir. *Madde 2* bundan çıkar, çünkü $\mu$'nün bir alt kümesi $\mu$'den $2$'ye bir fonksiyonla verilir.

*Madde 3.* $\mu \le \kappa$, $M$'nin bir kardinali olsun ve $M[G]$'de bir $\beta < \mu$ ordinalinden $\mu$ üzerine örten bir $f$ fonksiyonu olduğunu varsayalım. O zaman madde 1 gereğince $f \in M$ olur ve $\mu$, $M$'nin bir kardinali değildir. Bu bir çelişkidir. Öbür yön Kısım 7.1'den açıktır.

*Madde 4.* $\beta = \operatorname{cf}^{M[G]}(\lambda)$ olsun. O zaman $\beta \le \operatorname{cf}^M(\lambda) \le \kappa$ olur. $\beta = \kappa$ ise her ikisi de $\kappa$'dır. $\beta < \kappa$ ise $M[G]$'de $\beta$'dan $\lambda$'ya kofinal bir fonksiyon, madde 1 gereğince $M$'dedir. Demek ki $\operatorname{cf}^M(\lambda) \le \beta$ olur.
:::

$\kappa = \omega_1$ durumu @thm:cnch-force-ch içindeki madde 1'i içerir.

## κ'nın yeni alt kümeleri

Şimdi iki yöntemi bir araya getiriyoruz. Düzenli bir $\kappa$ kardinalini sabit tutalım. $\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$ kısmi sıralı kümesi $\kappa$'nın $\lambda$ tane yeni alt kümesini ekler. Bu küme $\kappa$-kapalıdır, bu yüzden $\kappa$'ya kadar olan kardinaller güvendedir. $(2^{<\kappa})^+$-cc'yi sağlar. $2^{<\kappa} = \kappa$ ise bu, $\kappa^+$-cc'dir ve $\kappa^+$'dan başlayarak bütün kardinaller de güvendedir. @fig:pcar-spectrum içindeki ilk satırda olduğu gibi, iki parça birleşir.

::: figure fig:pcar-spectrum {fig=f9-pcar-spectrum width=0.95}
$M$'nin sonsuz kardinalleri bir sırada. Kapalılık $\kappa$'ya kadar olan kardinalleri korur, bir zincir koşulu ise $\theta$'dan başlayarak kardinalleri korur. Üstte: $\theta = \kappa^+$ ve bütün kardinaller kalır. Altta: $\theta = \kappa^{+3}$. Boşluktaki iki kardinal korunmaz ve onları ortadan kaldıran kısmi sıralı kümeler vardır.
:::

::: theorem thm:pcar-add-subsets (κ'nın λ tane alt kümesini eklemek)
$\kappa$, $M$'nin sonsuz düzenli bir kardinali olsun ve $M$'de $2^{<\kappa} = \kappa$ olsun; $\lambda \ge \kappa$ da $M$'nin bir kardinali olsun. $\mathbb{P} = \operatorname{Fn}(\lambda \times \kappa, 2, \kappa)^M$ olsun ve $G$, $\mathbb{P}$'de $M$ üzerinde jenerik olsun.

1. $M$ ve $M[G]$'nin kardinalleri aynıdır ve $M$'nin her limit ordinalinin kofinalitesi iki modelde aynıdır.
2. $\mu < \kappa$, $M$'nin bir kardinali ise $\mu$'nün $M$'deki ve $M[G]$'deki alt kümeleri aynıdır.
3. $2^\kappa \ge \lambda$, $M[G]$'de doğrudur.
4. $M$'de $\lambda^\kappa = \lambda$ ise $2^\kappa = \lambda$, $M[G]$'de doğrudur.
:::

::: proof
*Madde 1 ve 2.* @lem:pcar-fn-closed ve @cor:pcar-fn sonuçlarını $M$'de kullanırız. Kısmi sıralı küme $\kappa$-kapalıdır ve $(2^{<\kappa})^+ = \kappa^+$ olduğundan $\kappa^+$-cc'yi sağlar. @thm:pcar-closed gereğince $\kappa$'ya kadar olan kardinaller kardinal kalır, $\kappa$'ya kadar olan kofinaliteler de aynı kalır. $\theta = \kappa^+$ alınarak @thm:pcar-cc gereğince aynısı $\kappa^+$'dan başlayarak doğrudur. $M$'de $\kappa$ ile $\kappa^+$ arasında kardinal yoktur. Madde 2, @thm:pcar-closed içindeki madde 2'dir.

*Madde 3.* $g = \bigcup G$ fonksiyonu $\lambda \times \kappa$'dan $2$'ye gider. $\alpha < \lambda$ için $g_\alpha(\xi) = g(\alpha, \xi)$ olsun. $\alpha \ne \beta$ olsun ve $D_{\alpha \beta}$, her iki değer de tanımlı ve $p(\alpha, \xi) \ne p(\beta, \xi)$ olacak şekilde bir $\xi < \kappa$ bulunan $p$ koşullarının kümesi olsun. Bu küme $M$'dedir. Yoğundur: $|p| < \kappa$ olduğundan, en az bir $\xi < \kappa$ için ne $(\alpha, \xi)$ ne de $(\beta, \xi)$, $\operatorname{dom}(p)$ içindedir ve her ikisini de farklı değerlerle ekleyebiliriz. Demek ki $g_\alpha \ne g_\beta$ olur. $M[G]$'de $\kappa$'dan $2$'ye $\lambda$ tane farklı fonksiyon vardır.

*Madde 4.* $M$'de her koşul ya boştur ya da $\kappa$'dan $(\lambda \times \kappa) \times 2$'ye bir fonksiyonun görüntü kümesidir. Demek ki $|\mathbb{P}| \le \lambda^\kappa = \lambda$ olur. @prop:pcar-power-bound gereğince $M[G]$'de $2^\kappa \le |\lambda^\kappa| = \lambda$ olur; burada $\lambda^\kappa$, $M$'de hesaplanır.
:::

$\kappa = \omega$ için $2^{<\omega} = \omega$ koşulu her zaman doğrudur ve @thm:cnch-not-ch ile @thm:cnch-continuum sonuçlarını yeniden elde ederiz.

::: example ex:pcar-aleph-three (ℵ₁'in kuvveti için ℵ₃ değeri)
GCH, $M$'de doğru olsun ve $\mathbb{P} = \operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)^M$ olsun. Demek ki $\kappa = \omega_1$ ve $\lambda = \omega_3$'tür. Varsayımları $M$'de kontrol edelim. Birincisi, CH gereğince $2^{<\omega_1} = 2^{\aleph_0} = \aleph_1$ olur. İkincisi, $\aleph_3^{\aleph_1} = \aleph_3$ eşitliği @prop:cof-gch-powers gereğince doğrudur, çünkü $\aleph_1 < \operatorname{cf} \aleph_3$'tür. Demek ki:

- $\mathbb{P}$ sayılabilir diziler altında kapalıdır ve $\omega_2$-cc'yi sağlar;
- $M$ ve $M[G]$'nin kardinalleri aynıdır, gerçek sayıları da aynıdır, bu yüzden CH, $M[G]$'de doğrudur;
- $M[G]$'de $2^{\aleph_1} = \aleph_3$ olur.

Demek ki $2^{\aleph_0} = \aleph_1$, $2^{\aleph_1}$'i belirlemez. Bu, Bölüm 8'deki Easton teoreminin ilk durumudur.
:::

::: example ex:pcar-lost (Aynı kısmi sıralı küme, başka bir model üzerinde)
Şimdi $M$'de $2^{\aleph_0} = \aleph_2$ olsun ve aynı $\mathbb{P} = \operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)^M$ kısmi sıralı kümesini alın. Bu küme yine $\sigma$-kapalıdır. Demek ki $\omega_1$ korunur ve yeni gerçek sayı yoktur. Ama $2^{<\omega_1} = \aleph_2$'dir ve yalnızca $\omega_3$-cc'yi elde ederiz. $\aleph_2$ kardinali boşluktadır.

Bu kardinal kaybolur. $x \in 2^\omega \cap M$ olsun. Bir $p$ koşulu sayılabilirdir, bu yüzden öyle bir $\gamma < \omega_1$ limit ordinali vardır ki $p$ hiçbir $(0, \gamma + n)$ noktasında tanımlı değildir. $p$'yi, bütün $n$ için $p(0, \gamma + n) = x(n)$ olacak şekilde genişletebiliriz. Demek ki $M[G]$'de her $x$ gerçek sayısı $g_0$ satırında bir $\gamma$ limit ordinalinde ortaya çıkar ve $\gamma \mapsto (g_0(\gamma + n))_{n \in \omega}$, $\omega_1$'in bir alt kümesinden $2^\omega \cap M$ üzerine örten bir dönüşümdür. Bu kümenin $M$'de $\aleph_2$ elemanı vardır. Demek ki $M[G]$'de $|\omega_2^M| = \aleph_1$ olur.

$\omega_3$-cc gereğince başka hiçbir şey kaybolmaz. $M[G]$'nin ilk kardinalleri $\omega$, $\omega_1^M$, $\omega_3^M$, $\omega_4^M$'dir ve CH, $M[G]$'de doğrudur. Demek ki teoremin madde 1'i doğru değildir. Madde 3'ün ispatı yine $\omega_1$'in $\omega_3^M$ tane farklı alt kümesini verir. Ama $\omega_3^M$ artık yalnızca $\omega_2$'dir, bu yüzden $2^{\aleph_1} \ge \aleph_2$'den fazlasını öğrenmeyiz. Genel olarak, düzenli $\kappa$ için $\operatorname{Fn}(\kappa, 2, \kappa)$ kısmi sıralı kümesi $2^{<\kappa}$'yı büyüklüğü $\kappa$ olan bir ordinal yapar.
:::

::: check chk:pcar-closed
1. $I$ sonsuz ve $|I| \ge \aleph_\omega$ iken $\operatorname{Fn}(I, 2, \aleph_\omega)$ neden $\aleph_\omega$-kapalı değildir?
2. ccc'yi sağlayan $\sigma$-kapalı bir kısmi sıralı küme ilginç midir? @exr:pcar-closed-antichain sonucunu kullanın.
3. GCH, $M$'de doğru olsun. $\aleph_3$, $\aleph_\omega$, $\aleph_{\omega + 1}$, $\aleph_{\omega_1}$ ve $\aleph_{\omega_3}$ arasından hangi $\lambda$ kardinalleri, $\kappa = \omega_2$ için madde 4'ün varsayımını sağlar?
4. Yeni gerçek sayı yoksa, @ex:pcar-aleph-three içindeki kısmi sıralı küme hangi yeni kümeleri ekler?
:::
