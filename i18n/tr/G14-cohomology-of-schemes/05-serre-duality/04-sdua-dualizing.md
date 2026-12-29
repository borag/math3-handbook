---
title: "Dualleyici demet"
source: content/G14-cohomology-of-schemes/05-serre-duality/04-sdua-dualizing.md
source_hash: "41818841"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ne istiyoruz?

Bu kısımda $X$, bir $k$ cismi üzerinde projektif bir şemadır, yani bir $\mathbb{P}^N_k$'nin kapalı bir alt şemasıdır. Yalnızca en üst derecede dualite istiyoruz.

::: definition def:sdua-dualizing (Dualleyici demet) {lean="none: not in Mathlib at the pinned version"}
$X$, bir $k$ cismi üzerinde, boyutu $n$ olan boş olmayan bir projektif şema olsun. $X$'in bir **dualleyici demet**i (dualizing sheaf), $X$ üzerindeki bir $\omega^\circ_X$ koherent demeti ile *iz* denen bir $\operatorname{tr} : H^n(X, \omega^\circ_X) \to k$ doğrusal dönüşümüdür; öyle ki $X$ üzerindeki her $\mathcal{F}$ koherent demeti için
$$ \operatorname{Hom}_X(\mathcal{F}, \omega^\circ_X) \times H^n(X, \mathcal{F}) \to k , \qquad (\varphi, \beta) \mapsto \operatorname{tr}(\varphi_\ast(\beta)) $$ {#eq:sdua-dualizing}
eşlemesi, sonlu boyutlu vektör uzaylarının mükemmel bir eşlemesidir.
:::

@thm:sdua-projective-space gereğince $\omega_P$ demeti, $t$ dönüşümüyle, $P = \mathbb{P}^n_k$'nin bir dualleyici demetidir.

Güçlü bir anlamda en çok bir dualleyici demet vardır. $(\omega, \operatorname{tr})$ ve $(\omega', \operatorname{tr}')$ iki dualleyici demet olsun. $H^n(X, \omega)$ üzerindeki $\operatorname{tr}$ doğrusal formu tam olarak bir $\varphi : \omega \to \omega'$ morfizmasına aittir; bu morfizma her $\beta$ için $\operatorname{tr}'(\varphi_\ast(\beta)) = \operatorname{tr}(\beta)$'yı sağlar. Aynı biçimde $\operatorname{tr} \circ \psi_\ast = \operatorname{tr}'$ olan tam olarak bir $\psi : \omega' \to \omega$ vardır. O zaman $\operatorname{tr} \circ (\psi\varphi)_\ast = \operatorname{tr}$'dir; özdeşliğin de bu özelliği vardır, dolayısıyla $\psi\varphi = \operatorname{id}$'dir. Aynı biçimde $\varphi\psi = \operatorname{id}$'dir. Demek ki izlere uyan tam olarak bir $\omega \to \omega'$ izomorfizması vardır. Özel olarak $\omega^\circ_X$, $X$'in bir gömmesine bağlı değildir.

## Varlık

@ex:sdua-quartic-again bize nereye bakacağımızı söyler: $r$ koboyut olmak üzere $\mathcal{E}xt^r(\mathcal{O}_X, \omega_P)$ demetine. Önce bunun, $0$'dan farklı olabilecek en düşük dereceli $\operatorname{Ext}$ demeti olduğunu gösteririz.

::: lemma lem:sdua-low-ext (Düşük dereceli Ext demetleri sıfırdır) {lean="none: not in Mathlib at the pinned version"}
$k$ bir cisim, $P = \mathbb{P}^N_k$ ve $\mathcal{F}$, $P$ üzerinde, desteğinin boyutu en çok $n$ olan bir koherent demet olsun. O zaman her $i < N - n$ için $\mathcal{E}xt^i(\mathcal{F}, \omega_P) = 0$'dır.
:::

::: proof
$i < N - n$ olsun. @thm:sdua-projective-space gereğince her $m$ için $\operatorname{Ext}^i_P(\mathcal{F}(-m), \omega_P)$ uzayı $H^{N-i}(P, \mathcal{F}(-m))$'nin dualidir. $\mathcal{F}(-m)$ demeti, desteği üzerindeki bir demetin direkt görüntüsüdür; bu destek, boyutu en çok $n < N - i$ olan bir Noether uzayıdır. Demek ki @prop:drvf-closed ve @thm:shfc-vanishing gereğince $N - i$ derecesindeki kohomolojisi $0$'dır. Büyük $m$ için @prop:sdua-ext-twist, $H^0(P, \mathcal{E}xt^i(\mathcal{F}, \omega_P)(m)) = 0$'ı verir. @thm:qcoh-serre gereğince, büyük $m$ için $\mathcal{E}xt^i(\mathcal{F}, \omega_P)(m)$ koherent demeti aynı zamanda global üreteçlidir. Demek ki $0$'dır.
:::

::: theorem thm:sdua-dualizing (Dualleyici demetin varlığı) {lean="none: not in Mathlib at the pinned version"}
$k$ bir cisim ve $X$, $P = \mathbb{P}^N_k$'nin, boyutu $n$ olan boş olmayan bir kapalı alt şeması olsun. $r = N - n$ olsun. O zaman
$$ \omega^\circ_X = \mathcal{E}xt^r_P(\mathcal{O}_X, \omega_P) $$ {#eq:sdua-omega}
$X$ üzerinde koherent bir demettir. Uygun bir iz dönüşümüyle $X$'in bir dualleyici demetidir.
:::

::: proof
Planın dört satırı vardır.

- $\omega_P$'nin bir injektif çözülümünü ve onun içinde, $X$'in idealinin sıfırladığı kesitleri alırız. Bu, injektif $\mathcal{O}_X$-modüllerinin bir $\mathcal{K}^\bullet$ kompleksini verir.
- Lemma gereğince bu kompleks $r$ derecesinin altında tamdır ve orada bir direkt toplanan olarak ayrılır.
- Demek ki $\operatorname{Hom}_X(\mathcal{F}, \omega^\circ_X)$, $\operatorname{Ext}^r_P(\mathcal{F}, \omega_P)$'dir ve bu $H^n(X, \mathcal{F})$'nin dualidir.
- İz, $\omega^\circ_X$'in özdeşliğine ait doğrusal formdur.

*Kompleks.* $\omega_P \to \mathcal{J}^\bullet$ bir injektif çözülüm ve $\mathcal{K}^j = \mathcal{H}om_P(\mathcal{O}_X, \mathcal{J}^j)$ olsun. Bu, $\mathcal{J}^j$'nin, $X$'in ideal demetinin sıfırladığı kesitlerinin demetidir, dolayısıyla bir $\mathcal{O}_X$-modülüdür. Her $\mathcal{F}$ $\mathcal{O}_X$-modülü için $\operatorname{Hom}_P(\mathcal{F}, \mathcal{J}^j) = \operatorname{Hom}_X(\mathcal{F}, \mathcal{K}^j)$'dir, çünkü ideal $\mathcal{F}$'nin görüntüsünü sıfırlar. Demek ki $\operatorname{Hom}_X(-, \mathcal{K}^j)$ tamdır ve $\mathcal{K}^j$ injektif bir $\mathcal{O}_X$-modülüdür. Üstelik şu geçerlidir:
$$ \operatorname{Ext}^i_P(\mathcal{F}, \omega_P) = H^i(\operatorname{Hom}_X(\mathcal{F}, \mathcal{K}^\bullet)) . $$ {#eq:sdua-change}
$\mathcal{K}^\bullet$'nin kohomoloji demetleri $\mathcal{E}xt^q(\mathcal{O}_X, \omega_P)$ demetleridir. @cor:sdua-ext-coherent gereğince $P$ üzerinde koherenttirler ve $X$'in ideali onları sıfırlar. Demek ki $X$ üzerinde koherent demetlerdir.

*Parçalanma.* $\mathcal{B}$, $\mathcal{K}^{r-1} \to \mathcal{K}^r$'nin görüntüsü, $\mathcal{Z}$ ise $\mathcal{K}^r \to \mathcal{K}^{r+1}$'in çekirdeği olsun. $r = 0$ için $\mathcal{B} = 0$ olsun. @lem:sdua-low-ext gereğince $0 \to \mathcal{K}^0 \to \cdots \to \mathcal{K}^{r-1} \to \mathcal{B} \to 0$ dizisi tamdır. İlk terimi injektiftir, dolayısıyla bir direkt toplanan olarak ayrılır ve $\mathcal{K}^1$'in ona göre bölüm demeti injektiftir. Böyle devam ederiz. Sonunda $\mathcal{B}$ injektiftir ve $\mathcal{K}^{r-1} \to \mathcal{B}$ parçalanır. Demek ki $\mathcal{B}$'nin $\mathcal{K}^r$'de, dolayısıyla $\mathcal{Z}$'de de bir tümleyeni vardır; $\mathcal{Z} = \mathcal{B} \oplus \mathcal{W}$ olsun. Burada $\mathcal{W} \cong \mathcal{Z}/\mathcal{B} = \omega^\circ_X$'tir.

*En üst derece.* $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun. $\operatorname{Hom}_X(\mathcal{F}, \mathcal{K}^\bullet)$'de $r$ dereceli koçevrimler $\operatorname{Hom}_X(\mathcal{F}, \mathcal{B}) \oplus \operatorname{Hom}_X(\mathcal{F}, \mathcal{W})$'dir. $\mathcal{K}^{r-1} \to \mathcal{B}$ parçalandığından kosınırlar birinci toplanandır. Demek ki @eq:sdua-change, @thm:sdua-projective-space ve $N - r = n$ şu izomorfizmaları verir:
$$ \eta_{\mathcal{F}} : \operatorname{Hom}_X(\mathcal{F}, \omega^\circ_X) \cong \operatorname{Ext}^r_P(\mathcal{F}, \omega_P) \cong H^n(X, \mathcal{F})^\vee , $$ {#eq:sdua-top}
Bunlar $\mathcal{F}$'ye göre doğaldır. Son adımda @eq:shfc-closed eşitliğini kullandık: $\mathcal{F}$'nin kohomolojisi $X$ üzerinde ve $P$ üzerinde aynıdır.

*İz.* $\operatorname{tr} = \eta_{\omega^\circ_X}(\operatorname{id})$ olsun; bu, $H^n(X, \omega^\circ_X)$ üzerinde bir doğrusal formdur. $\varphi : \mathcal{F} \to \omega^\circ_X$ olsun. $\eta$ doğal olduğundan $\eta_{\mathcal{F}}(\varphi) = \operatorname{tr} \circ \varphi_\ast$'dır. Demek ki @eq:sdua-dualizing eşlemesi, başka bir biçimde yazılmış birebir örten $\eta_{\mathcal{F}}$ dönüşümüdür. @thm:sfin-serre gereğince uzaylar sonlu boyutludur ve eşleme mükemmeldir.
:::

## İlk örnekler

::: example ex:sdua-hypersurface (Hiperyüzeyler)
$N \geq 1$ olmak üzere $X \subset P = \mathbb{P}^N_k$, derecesi $d \geq 1$ olan bir $f$ formunun sıfır şeması olsun. @ex:sdua-quartic-again örneğindeki gibi şunu elde ederiz:
$$ \omega^\circ_X = \mathcal{E}xt^1(\mathcal{O}_X, \omega_P) \cong \mathcal{O}_X(d - N - 1) . $$ {#eq:sdua-hypersurface}
Tekil noktalar üzerine hiçbir koşul gerekmez. Pürüzsüz $X$ ve $N \geq 2$ için bu, @cor:smo-hypersurface gereğince kanonik demettir.
:::

::: example ex:sdua-planes-omega (Bir ortak noktası olan iki düzlem)
$X = Y_1 \cup Y_2 \subset P = \mathbb{P}^4_k$, Kısım 5.1'deki şema olsun. Burada $r = 2$'dir. $\mathcal{E}xt^\bullet(-, \omega_P)$'yi @eq:sdua-planes dizisine uygularız. $P$'deki bir $Y$ düzleminin $0 \to \mathcal{O}(-2) \to \mathcal{O}(-1)^2 \to \mathcal{O} \to \mathcal{O}_Y \to 0$ Koszul çözülümü vardır. Demek ki $\mathcal{E}xt^2(\mathcal{O}_Y, \omega_P) = \mathcal{O}_Y(2 - 5) = \omega_Y$'dir ve $\mathcal{O}_Y$'nin öteki $\operatorname{Ext}$ demetleri $0$'dır. Nokta için yalnızca $\mathcal{E}xt^4(k(P), \omega_P) = k(P)$, $0$ değildir. @eq:sdua-ext-long uzun tam dizisi şunu verir:
$$ \omega^\circ_X = \mathcal{E}xt^2(\mathcal{O}_X, \omega_P) = \omega_{Y_1} \oplus \omega_{Y_2} , \qquad \mathcal{E}xt^3(\mathcal{O}_X, \omega_P) \cong k(P) . $$ {#eq:sdua-planes-omega}
Birinci eşitlik Kısım 5.1'deki tahmindir. İkincisi, bizi rahatsız eden sınıfı bulur: $H^1(X, \mathcal{O}_X(-q))$, $\operatorname{Ext}^3_P(\mathcal{O}_X(-q), \omega_P)$'nin dualidir ve büyük $q$ için bu $H^0(k(P)(q)) = k$'dir.
:::

Demek ki $X$'in düşük derecelerini, $q > r$ olan $\mathcal{E}xt^q(\mathcal{O}_X, \omega_P)$ demetleri denetler. @cor:sdua-ext-coherent gereğince bunların sapları $P$'nin düzenli yerel halkaları üzerinde $\operatorname{Ext}$ modülleridir. Bu modüllerin ne zaman $0$ olduğunu bilmeliyiz.

::: check chk:sdua-dualizing

1. $X \subset \mathbb{P}^3_k$, farklı iki $Y_1$, $Y_2$ düzleminin birleşimi olsun. $h^0(\omega^\circ_X(2))$ ve $h^0(\omega_{Y_i}(2))$ sayılarıyla $\omega^\circ_X$'i $\omega_{Y_1} \oplus \omega_{Y_2}$ ile karşılaştırın.
2. $X$'in boyutu $n$ ve $\mathcal{F}$, $X$ üzerinde, desteğinin boyutu $n$'den küçük olan bir koherent demet olsun. $\operatorname{Hom}(\mathcal{F}, \omega^\circ_X) = 0$ olduğunu gösterin.
3. $X = \{x_0^2 = 0\} \subset \mathbb{P}^1_k$ olsun. $\omega^\circ_X$'i ve $H^0(X, \omega^\circ_X)$'in boyutunu bulun.
:::
