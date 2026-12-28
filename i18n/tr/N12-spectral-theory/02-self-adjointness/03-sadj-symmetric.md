---
title: "Simetrik ve öz-eşlenik operatörler"
source: content/N12-spectral-theory/02-self-adjointness/03-sadj-symmetric.md
source_hash: "09013629"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı bir operatör için, bütün $x, y$'ler için $\langle y, A x \rangle = \langle A y, x \rangle$ olması $A = A^*$ olmasıyla aynı şeydir. Tanım kümeleri olduğunda iki koşul farklıdır ve bu bölümün konusu bu farktır.

::: definition def:sadj-symmetric (Simetrik operatörler)
Bütün $x, y \in D(A)$ için $\langle y, A x \rangle = \langle A y, x \rangle$ ise, yani $A \subset A^*$ ise yoğun tanımlı bir $A$ operatörüne **simetrik operatör** (symmetric operator) denir.
:::

::: definition def:sadj-self-adjoint (Öz-eşlenik operatörler)
$A = A^*$ ise, yani $A$ simetrikse ve $D(A^*) = D(A)$ ise yoğun tanımlı bir $A$ operatörüne [[self-adjoint-operator|öz-eşlenik]] denir.
:::

Öz-eşlenik bir operatör kapalıdır, çünkü $A^*$ kapalıdır (@prop:sadj-adjoint-graph). Simetrik bir $A$ operatörü için $D(A^*) \supset D(A)$ yoğundur, dolayısıyla @thm:sadj-closable gereğince $A$ kapatılabilirdir ve $A \subset A^*$, $A^{**} \subset A^*$ verdiğinden $\bar A = A^{**} \subset A^*$'dır. $(\bar A)^* = A^*$ ile bu şöyle yazılır:
$$ A \subset \bar A \subset A^* = (\bar A)^* , $$ {#eq:sadj-symmetric-chain}
dolayısıyla $\bar A$ da simetriktir. İlginç operatörler $\bar A$ ile $A^*$ arasındadır.

::: definition def:sadj-essentially-self-adjoint (Esasen öz-eşleniklik)
$\bar A$ kapanışı öz-eşlenikse simetrik bir $A$ operatörüne **esasen öz-eşlenik operatör** (essentially self-adjoint) denir.
:::

Hellinger ve Toeplitz teoremi (@thm:omap-hellinger-toeplitz) gereğince $D(A) = \mathcal{H}$ olan simetrik bir operatör sınırlıdır. Demek ki sınırsız bir öz-eşlenik operatörün tanım kümesi her zaman daha küçüktür ve tanım kümesini seçmek problemin bir parçasıdır. Simetrik bir operatör serbestçe büyütülemez, öz-eşlenik bir operatör ise hiç büyütülemez.

::: proposition prop:sadj-maximal (Öz-eşlenik operatörler maksimaldir)
$A$ öz-eşlenik ve $B$ simetrik olsun ve $A \subset B$ olsun. O zaman $A = B$'dir.
:::

İspat @exr:sadj-maximal alıştırmasıdır: @sec:sadj-adjoint kısmının birinci kuralı $B$'yi $A$ ile $A^*$ arasına sıkıştırır.

::: example ex:sadj-momentum-theta (Faz koşullu momentum)
$A_\theta$, @eq:sadj-momentum-theta kümesi üzerindeki $-i \frac{d}{dx}$ olsun. O zaman $A_\theta$ öz-eşleniktir. $A_c \subset A_\theta \subset A_{\max}$ ve @ex:sadj-momentum-adjoint, $A_\theta^* \subset A_c^* = A_{\max}$ verir. Demek ki her $v \in D(A_\theta^*)$, $H^1(0, 1)$'dedir ve $A_\theta^* v = -i v'$'dür; $u \in D(A_\theta)$ için bir kısmi integrasyon şunu verir:
$$ 0 = \langle v, A_\theta u \rangle - \langle -i v', u \rangle = -i \big( \overline{v(1)} u(1) - \overline{v(0)} u(0) \big) = -i \, u(0) \big( \overline{v(1)} e^{i\theta} - \overline{v(0)} \big) . $$
$u(x) = 1 + (e^{i\theta} - 1) x$ fonksiyonu $D(A_\theta)$'dadır ve $u(0) = 1$'dir. Buradan $\overline{v(1)} e^{i\theta} = \overline{v(0)}$, yani $v(1) = e^{i\theta} v(0)$ ve $v \in D(A_\theta)$ çıkar. Minimal $A_c$ operatörü simetriktir ve esasen öz-eşlenik değildir. $A_\theta$ kapalı olduğundan $A_c$'nin kapanışı her $A_\theta$'nın içindedir. $\bar A_c$ öz-eşlenik olsaydı @prop:sadj-maximal her $\theta$ için $\bar A_c = A_\theta$ verirdi, ama $A_\theta$ operatörlerinin özdeğerleri farklıdır.
:::

## Temel ölçüt

Öz-eşleniklik testi $A$'yı $\pm i$ sayılarıyla karşılaştırır. Bir özdeşliğe dayanır. $A$ simetrik, $x \in D(A)$ ve, $a, b$ gerçek olmak üzere, $z = a + i b$ olsun. $t = \langle x, (A - a) x \rangle$ sayısı gerçektir, dolayısıyla $\lVert (A - a) x - i b x \rVert^2$'deki çapraz terimler $-i b \, \bar t + i b \, t = 0$'dır ve şu geçerlidir:
$$ \lVert (A - z) x \rVert^2 = \lVert (A - a) x \rVert^2 + b^2 \lVert x \rVert^2 \ge b^2 \lVert x \rVert^2 . $$ {#eq:sadj-norm-identity}
$z = \pm i$ için bu $\lVert (A \pm i) x \rVert^2 = \lVert A x \rVert^2 + \lVert x \rVert^2$'dir. İki sonuç: $b \ne 0$ için $A - z$ operatörü birebirdir ve $A$ kapalıysa $\operatorname{ran}(A - z)$ kapalıdır. Gerçekten de $(A - z) x_n \to y$ ise @eq:sadj-norm-identity gereğince $(x_n)$ bir Cauchy dizisidir, $(A x_n)$ de öyledir ve $A$ kapalı olduğundan $x$ limiti $D(A)$'dadır ve $(A - z) x = y$'dir.

::: theorem thm:sadj-basic-criterion (Temel ölçüt)
$A$ simetrik olsun. Şunlar denktir.

1. $A$ öz-eşleniktir.
2. $A$ kapalıdır ve $\ker(A^* - i) = \ker(A^* + i) = 0$'dır.
3. $\operatorname{ran}(A + i) = \operatorname{ran}(A - i) = \mathcal{H}$.
:::

::: proof
Madde 1'den 2'ye. $A = A^*$ kapalıdır. $A^* y = i y$ ise $y \in D(A)$ ve $i \lVert y \rVert^2 = \langle y, A y \rangle$ olur; bu sayı, $A$ simetrik olduğundan gerçektir. Demek ki $y = 0$'dır ve aynı biçimde $\ker(A^* + i) = 0$'dır.

Madde 2'den 3'e. @prop:sadj-sum-product gereğince $(A - i)^* = A^* + i$ ve @prop:sadj-kernel-range gereğince $\operatorname{ran}(A - i)^\perp = \ker(A^* + i) = 0$'dır. Demek ki $\operatorname{ran}(A - i)$ yoğundur ve $A$ kapalı olduğundan @eq:sadj-norm-identity gereğince kapalıdır. Buradan $\operatorname{ran}(A - i) = \mathcal{H}$ ve aynı biçimde $\operatorname{ran}(A + i) = \mathcal{H}$ çıkar.

Madde 3'ten 1'e. $A \subset A^*$ olduğundan $D(A^*) \subset D(A)$ olduğunu göstermeliyiz. $y \in D(A^*)$ olsun. $\operatorname{ran}(A - i) = \mathcal{H}$ olduğundan $(A - i) x = (A^* - i) y$ olan bir $x \in D(A)$ vardır. $A^* x = A x$ olduğundan bu $(A^* - i)(y - x) = 0$ verir. Ama $\ker(A^* - i) = \operatorname{ran}(A + i)^\perp = 0$'dır, dolayısıyla $y = x \in D(A)$ olur.
:::

Madde 3'ten 1'e geçiş yalnızca $A$'nın simetrik olduğunu kullandı. @fig:sadj-criterion neyin ters gidebileceğini gösteriyor: kapalı simetrik bir $A$ için $A \pm i$'nin görüntüleri kapalı alt uzaylardır ve ortogonal tümleyenleri $A^* \mp i$'nin çekirdekleridir.

::: figure fig:sadj-criterion {fig=n12-sadj-criterion width=0.85}
Kapalı simetrik bir $A$ için $A + i$'nin ve $A - i$'nin görüntüleri $\mathcal{H}$'nin kapalı alt uzaylarıdır. Ortogonal tümleyenleri $\ker(A^* - i)$ ve $\ker(A^* + i)$'dir. Operatör, ancak ve ancak iki tümleyen de $0$ ise öz-eşleniktir.
:::

::: corollary cor:sadj-essential-criterion (Esasen öz-eşleniklik ölçütü)
$A$ simetrik olsun. O zaman $A$, ancak ve ancak $\ker(A^* - i) = \ker(A^* + i) = 0$ ise esasen öz-eşleniktir; bu da ancak ve ancak $\operatorname{ran}(A + i)$ ve $\operatorname{ran}(A - i)$ yoğunsa geçerlidir. Esasen öz-eşlenik bir operatörün yalnız bir öz-eşlenik genişlemesi vardır; bu, kapanışıdır.
:::

::: proof
@thm:sadj-basic-criterion teoremini, eşleniği @thm:sadj-closable gereğince $A^*$ olan kapalı simetrik $\bar A$ operatörüne uygulayın. $x \in D(\bar A)$ için $x_n \to x$ ve $A x_n \to \bar A x$ olan $x_n \in D(A)$ seçin. O zaman $(A \pm i) x_n \to (\bar A \pm i) x$ olur. Demek ki $\operatorname{ran}(\bar A \pm i)$, $\operatorname{ran}(A \pm i)$'nin kapanışının içindedir, kapalıdır ve $\operatorname{ran}(A \pm i)$'yi içerir. Buradan $\operatorname{ran}(\bar A \pm i)$, $\operatorname{ran}(A \pm i)$'nin kapanışıdır ve @prop:sadj-kernel-range çekirdekleri verir.

$B$, $A$'nın öz-eşlenik bir genişlemesiyse $B$ kapalıdır, dolayısıyla $\bar A \subset B$ olur ve @prop:sadj-maximal gereğince $B = \bar A$'dır.
:::

Demek ki bir operatörün esasen öz-eşlenik olduğunu ispatlamak için $A^* u = \pm i u$ denklemlerinin $u \ne 0$ çözümü olmadığını göstermek yeter. $(0, 1)$ üzerindeki $A_c$ için iki denklemin de $L^2(0, 1)$'de çözümleri vardır (@ex:sadj-momentum-indices) ve $A_c$'nin birçok genişlemesinin olmasının nedeni budur.

## Öz-eşlenik bir operatörün spektrumu

::: proposition prop:sadj-resolvent-bound (Spektrum gerçektir)
$A$ öz-eşlenik olsun. O zaman $\sigma(A) \subset \mathbb{R}$'dir ve $b \ne 0$ olan $z = a + i b$ için $\lVert R(z) \rVert \le \frac{1}{|b|} = \frac{1}{|\operatorname{Im} z|}$ olur.
:::

::: proof
$A' = b^{-1}(A - a)$ operatörü @prop:sadj-sum-product gereğince öz-eşleniktir. @thm:sadj-basic-criterion gereğince $\operatorname{ran}(A' \mp i) = \mathcal{H}$'dir, dolayısıyla $A - z = b (A' - i)$, $D(A)$'yı $\mathcal{H}$ üzerine götürür. @eq:sadj-norm-identity gereğince birebirdir ve aynı özdeşlik gereğince tersinin normu en çok $\frac{1}{|b|}$'dir. Demek ki $z \in \rho(A)$'dır (@def:ubd-spectrum) ve $R(z) = -(A - z)^{-1}$ belirtilen sınırı sağlar.
:::

Sınır keskindir: $L^2(\mathbb{R})$ üzerindeki $M_x$ için $R(z)$, $\frac{1}{z - x}$ ile çarpmadır; bunun mutlak değerinin supremumu $\frac{1}{|b|}$'dir ve $x = a$'da alınır.

::: check chk:sadj-symmetric
1. Simetrik bir $A$ ve $x \in D(A)$ için $\lVert (A + i) x \rVert = \lVert (A - i) x \rVert$ olduğunu gösterin.
2. $\theta = 0$ olan $A_\theta$ ve $z = \pi + i$ için $\lVert R(z) \rVert$'yi, @sec:sadj-opening kısmındaki özvektör tabanını kullanarak bulun. @prop:sadj-resolvent-bound önermesindeki sınırla karşılaştırın.
:::
