---
title: Düzenli ve tekil kardinaller
source: content/F3-set-theory/08-cofinality-konig/02-cof-regular.md
source_hash: "9ee94c22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:cof-cof-cof gereğince, sonsuz bir $\kappa$ kardinalinin kofinalitesi, en çok $\kappa$ olan sonsuz bir kardinaldir. Kofinalitesi kendisine eşit olan kardinaller, hiçbir daha kısa yolun ulaşamadığı kardinallerdir.

::: definition def:cof-regular (Düzenli kardinal)
$\operatorname{cf} \kappa = \kappa$ ise sonsuz bir $\kappa$ kardinaline **düzenli kardinal** (regular cardinal) denir.
:::

::: lean def:cof-regular
:::

::: definition def:cof-singular (Tekil kardinal)
$\operatorname{cf} \kappa < \kappa$ ise sonsuz bir $\kappa$ kardinaline **tekil kardinal** (singular cardinal) denir.
:::

::: lean def:cof-singular
:::

@ex:cof-small örneğinin madde 3'ü, $\aleph_0$'ın düzenli olduğunu söyler. @prop:cof-cof-cof gereğince, her limit $\alpha$ için $\operatorname{cf} \alpha$ düzenli bir kardinaldir. Düzenli bir kardinalde her küçük alt küme sınırlıdır.

::: lemma lem:cof-bounded (Küçük alt kümeler sınırlıdır)
$\kappa$ sonsuz bir kardinal olsun. $|X| < \operatorname{cf} \kappa$ olan her $X \subseteq \kappa$ alt kümesi $\kappa$ içinde sınırlıdır: bir $\beta < \kappa$, $X$'in her elemanının üstündedir.
:::

::: proof
$X$ kofinal olsaydı, sıra tipi en az $\operatorname{cf} \kappa$ olurdu. $\operatorname{cf} \kappa$ bir kardinal olduğu için (@prop:cof-cof-cof) bu durumda $|X| \ge \operatorname{cf} \kappa$ olurdu. Demek ki $X$ kofinal değildir ve öyle bir $\beta < \kappa$ vardır ki her $\gamma \in X$ için $\gamma < \beta$ olur.
:::

::: lean lem:cof-bounded
:::

Buradan sonra seçim aksiyomunu varsayıyoruz.

::: theorem thm:cof-successor-regular (Ardıl kardinaller düzenlidir)
Sonsuz her $\kappa$ kardinali için ardıl kardinal $\kappa^+$ düzenlidir.
:::

::: proof
$X \subseteq \kappa^+$ kofinal olsun ve $|X| \le \kappa$ olduğunu varsayalım. $\kappa^+$ ordinali bir limittir, bu yüzden her $\beta < \kappa^+$, $X$'in bir $\gamma$ elemanının altındadır ve $\kappa^+ = \bigcup_{\gamma \in X} \gamma$ olur. Her $\gamma \in X$, $\kappa^+$ altında bir ordinaldir, bu yüzden $|\gamma| \le \kappa$ olur. Birleşim sınırı (@thm:crd-union-bound) ve @thm:crd-hessenberg sonuçları $\kappa^+ \le |X| \cdot \kappa \le \kappa \cdot \kappa = \kappa$ verir. Bu yanlıştır. Demek ki $\kappa^+$ içindeki her kofinal alt kümenin büyüklüğü $\kappa^+$'dır ve $\operatorname{cf} \kappa^+ = \kappa^+$ olur.
:::

::: lean thm:cof-successor-regular
:::

İspat, birleşim sınırında seçimi kullanır: her $\gamma \in X$ için $\gamma$'dan $\kappa$'ya birebir bir fonksiyon seçer. Böylece her $\alpha$ ordinali için $\aleph_{\alpha + 1}$ düzenlidir. İndis bir limit olduğunda alefin kofinalitesi, indisin kofinalitesidir.

::: proposition prop:cof-aleph-omega (Limit alefin kofinalitesi)
Her limit $\alpha$ ordinali için $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$ olur. Özel olarak $\operatorname{cf} \aleph_\omega = \aleph_0$ ve $\aleph_\omega$ tekildir.
:::

::: proof
Bir limit $\alpha$ için başlangıç ordinali $\omega_\alpha$, $\xi < \alpha$ olan $\omega_\xi$ ordinallerinin supremumudur. $X$, $\alpha$ içinde tipi $\operatorname{cf} \alpha$ olan kofinal bir alt küme olsun. $\xi \mapsto \omega_\xi$ dönüşümü kesin artandır, bu yüzden $\{\omega_\xi : \xi \in X\}$ aynı tiptedir ve $\omega_\alpha$ içinde kofinaldir. Demek ki $\operatorname{cf} \omega_\alpha \le \operatorname{cf} \alpha$.

Öbür eşitsizlik için $Y$, $\omega_\alpha$ içinde tipi $\operatorname{cf} \omega_\alpha$ olan kofinal bir alt küme olsun. $y \in Y$ için $h(y)$, $y < \omega_\xi$ olan en küçük $\xi$ olsun; bu $\xi$, $\alpha$'nın altındadır. $\xi < \alpha$ alalım. Bir $y \in Y$ için $y \ge \omega_\xi$ olur ve bu durumda $h(y) > \xi$ olur. Demek ki $h$, $\alpha$ içinde kofinaldir ve @lem:cof-any-map sonucu $\operatorname{cf} \alpha \le \operatorname{cf} \omega_\alpha$ verir.
:::

::: lean prop:cof-aleph-omega
:::

Böylece $\aleph_\omega$, $\aleph_{\omega \cdot 2}$ ve $\aleph_{\omega^2}$ tekildir ve kofinaliteleri $\aleph_0$'dır. $\aleph_{\omega_1}$ kardinali de tekildir ve kofinalitesi $\aleph_1$'dir. @fig:cof-regular-singular, $\aleph_{\omega + 1}$'e kadar olan kardinalleri işaretler.

::: figure fig:cof-regular-singular {fig=f3-cof-regular-singular width=0.85}
$\aleph_0, \aleph_1, \aleph_2, \aleph_3, \dots, \aleph_\omega, \aleph_{\omega+1}$ kardinalleri ve kofinaliteleri. $\aleph_0$ kardinali ve ardıl kardinaller düzenlidir. İçi boş nokta olan $\aleph_\omega$ tekildir ve kofinalitesi $\aleph_0$'dır.
:::

::: remark rem:cof-weakly-inaccessible (Düzenli limit kardinaller)
$\alpha$ bir limit olsun ve $\aleph_\alpha > \aleph_0$ düzenli olsun. O zaman $\aleph_\alpha = \operatorname{cf} \alpha \le \alpha \le \aleph_\alpha$ olur, bu yüzden $\alpha = \aleph_\alpha$ olur. Böyle bir kardinale zayıf erişilemez denir. ZFC tutarlıysa, ZFC böyle bir kardinalin var olduğunu ispatlamaz. Bunu burada ispatlamıyoruz.
:::

::: check chk:cof-regular
1. $\aleph_{17}$ düzenli midir? $\aleph_{\omega + 5}$ düzenli midir? $\aleph_{\omega^2}$ düzenli midir?
2. $\operatorname{cf} \aleph_{\omega_1 + \omega}$ değerini bulun.
3. @thm:cof-successor-regular ispatı seçim aksiyomunu nerede kullanıyor?
:::
