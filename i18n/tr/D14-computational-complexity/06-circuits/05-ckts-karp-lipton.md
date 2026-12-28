---
title: Paralar ve çöküş
source: content/D14-computational-complexity/06-circuits/05-ckts-karp-lipton.md
source_hash: "24551e47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tavsiye yalnızca girdinin uzunluğuna bağlıdır. Bu kısım böyle kelimeleri iki biçimde kullanır: bir kez iyi rastgele seçimler olarak, bir kez de bir niceleyicinin cevabı olarak.

## Bütün girdiler için iyi rastgele seçimler

::: theorem thm:ckts-adleman (Adleman) {lean="none: Mathlib has neither circuits nor machines with coins"}
$\mathrm{BPP} \subseteq \mathrm{P/poly}$.
:::

Buna **Adleman teoremi** (Adleman's theorem) denir [@adleman1978]. Hata $2^{-n}$'den küçükse, tek bir rastgele seçim kelimesi uzunluğu $n$ olan $2^n$ girdinin hepsi için iyidir. Bu kelime tavsiyedir.

::: proof
$A \in \mathrm{BPP}$ olsun. Makinesinin hatası $n \geq 2$ için en çok $\frac13 \leq \frac12 - n^{-3}$'tür. $c = 3$ ve $d = 1$ ile @thm:bppr-amplification gereğince, polinom zamanda çalışan ve uzunluğu $n \geq 2$ olan her kelimede $2^{-n}$'den küçük olasılıkla yanılan bir $M$ makinesi vardır. Bu makine $p(n)$ para kullanır.

$n \geq 2$ sayısını sabitleyin ve $r \in \{0, 1\}^{p(n)}$ kelimesini rastgele seçin. Birleşim sınırı gereğince, uzunluğu $n$ olan en az bir $x$ için $M(x, r)$'nin yanlış olma olasılığı $2^n \cdot 2^{-n} = 1$'den küçüktür. Demek ki uzunluğu $n$ olan bütün $x$'ler için $M(x, r_n)$'nin doğru olduğu bir $r_n$ kelimesi vardır. Tavsiye olarak $r_n$'yi alın. $M(x, r)$'nin kabul ettiği bütün $\langle x, r \rangle$'lerin kümesi $\mathrm{P}$ içindedir. Uzunluğu $2$'den küçük üç kelime için makine bir tablo kullanır. Böylece @thm:ckts-advice gereğince $A \in \mathrm{P/poly}$ olur.
:::

İspat, iyi bir kelime bulmanın hızlı bir yolunu vermez. @prop:ckts-generator içindeki gibi bir üreteç daha fazlasını yapardı.

## SAT için küçük devreler

Tavsiye $\mathrm{SAT}$ için de yardımcı olabilir mi? R. M. Karp ve R. J. Lipton o zaman hiyerarşinin duracağını gösterdi [@karplipton1980]. Buna **Karp-Lipton teoremi** (Karp-Lipton theorem) denir.

::: theorem thm:ckts-karp-lipton (Karp ve Lipton) {lean="none: Mathlib has no Boolean circuits and no polynomial hierarchy"}
$\mathrm{NP} \subseteq \mathrm{P/poly}$ ise $\mathrm{PH} = \Sigma_2^p$ olur.
:::

$\Pi_2^p$ içindeki bir küme şunu söyler: her $y$ için bir $z$ vardır. Küçük bir devre $z$'yi $y$'den harf harf bulabilir. Bu yüzden önce devreyi tahmin ederiz ve sonra bütün $y$'ler için, bulduğu $z$'nin iyi olup olmadığını sorarız (@fig:ckts-karp-lipton). Yanlış bir devre zarar vermez, çünkü $z$'nin kendisini test ederiz.

::: figure fig:ckts-karp-lipton {fig=d14-ckts-karp-lipton width=0.85}
Üstte, $z$ kelimesi $y$'den sonra tahmin edilir. Altta, $C$ devresi $y$'den önce tahmin edilir ve $z$'yi $x$ ile $y$'den hesaplar.
:::

::: proof
$\mathrm{NP} \subseteq \mathrm{P/poly}$ ve $A \in \Pi_2^p$ olsun. Öyle bir $q$ polinomu ve öyle bir $D \in \mathrm{P}$ kümesi vardır ki, $q = q(|x|)$ ile,
$$ x \in A \iff \forall y \in \{0, 1\}^q \; \exists z \in \{0, 1\}^q \; \langle x, yz \rangle \in D . $$
*Tek uzunlukta sorular.* $|u| = i \leq q$ olan bir $u$ kelimesi için, $u$'nun iyi bir $z$ kelimesinin başlangıcı olup olmadığını sorarız. $B$, aşağıdaki bütün kelimelerin kümesi olsun:
$$ \langle x, \; y \, u \, 1 \, 0^{q - i} \rangle \qquad \text{öyle ki } \langle x, yz \rangle \in D \text{, en az bir } z \in \{0, 1\}^q \text{ için; bu kelimenin başlangıcı: } u . $$
O zaman $B \in \mathrm{NP}$ olur. Sabit $n = |x|$ için, $i$ ne olursa olsun, bütün bu kelimelerin uzunluğu $m = 2n + 2q + 3$'tür. Demek ki öyle bir $p$ polinomu vardır ki $m$ girdili ve en çok $p(n)$ kapılı bir devre, $m$ uzunluğu için $B$'ye karar verir.

*Arama.* $C$, $m$ girdili ve en çok $p(n)$ kapılı herhangi bir devre olsun. Boş $u$ kelimesiyle başlayın. $i = 1, \dots, q$ için $u$'ya bir harf ekleyin: $C(\langle x, y \, u 1 \, 1 \, 0^{q - i} \rangle) = 1$ ise $1$ harfini, aksi hâlde $0$ harfini. $z_C(x, y)$, sonda elde edilen $q$ uzunluğundaki kelime olsun. Bu kelime $C$, $x$ ve $y$'den polinom zamanda hesaplanır.

*İddia.* Şu geçerlidir:
$$ x \in A \iff \exists C \; \forall y \; \; \langle x, \, y \, z_C(x, y) \rangle \in D , $$ {#eq:ckts-karp-lipton}
burada $C$, $m$ girdili ve en çok $p(n)$ kapılı devreleri dolaşır. Sağ taraf doğruysa, her $y$ için $z_C(x, y)$ kelimesi iyi bir $z$'dir, dolayısıyla $x \in A$ olur. Tersine $x \in A$ olsun ve $C$, $m$ uzunluğu için $B$'ye karar versin. $y$'yi sabitleyin. İyi bir $z$ vardır ve boş kelime onun başlangıcıdır. $u$ iyi bir $z$'nin başlangıcıysa, bir harf fazlası olan kelime de öyledir. $C$ evet derse bu kelime $u1$'dir. $C$ hayır derse, $u$ ile başlayan bütün iyi kelimeler $u0$ ile başlar. Demek ki $z_C(x, y)$ iyidir.

*Düzey.* Devrelerin kodları tek bir uzunluktadır ve bu uzunluk $n$'den polinom zamanda hesaplanabilir. Böylece @prop:phie-rules içindeki Madde 1 gereğince @eq:ckts-karp-lipton, @def:phie-hierarchy tanımındaki $\exists \forall$ biçimindedir. Bu, $\Pi_2^p \subseteq \Sigma_2^p$ olduğunu gösterir ve @thm:phie-collapse, $\mathrm{PH} = \Sigma_2^p$ verir.
:::

Bunun yerine $\mathrm{SAT}$ için bir devreye soru sorulabilir ve değişkenler birbiri ardına sabitlenebilir. O zaman formüller kısalır ve her uzunluk için bir devre gerekir. $B$ kümesi bunu önler.

::: example ex:ckts-karp-lipton (Dört harf çifti olan bir girdi)
$x$ bir formülün kodu olsun ve $y_1 y_2 z_1 z_2$ formülü sağlıyorsa $\langle x, yz \rangle \in D$ olsun. Şu formül için
$$ (y_1 \vee z_1) \wedge (\neg y_1 \vee \neg z_1 \vee z_2) \wedge (y_2 \vee \neg z_2) $$
doğru bir $C$ devresi, $y = 00, 01, 10, 11$ için $z = 10, 11, 00, 11$ bulur. $y = 10$ için $u = 1$'e hayır der, çünkü $z_1 = 1$, $z_2 = 1$ olmasını zorunlu kılar ve son tümce bunu yasaklar. Demek ki bütün $y$'ler testi geçer ve $x \in A$ olur.

Her zaman evet diyen devre, bütün $y$'ler için $z = 11$ verir. $y = 00$ için son tümce yanlıştır. Demek ki bu devre $x \in A$ olduğunun bir ispatı değildir.
:::

Demek ki hiyerarşi $2$ düzeyinde durmuyorsa $\mathrm{SAT}$'ın polinom büyüklükte devreleri yoktur. @thm:ckts-adleman ile birlikte $\mathrm{NP} \subseteq \mathrm{BPP}$ de $\mathrm{PH} = \Sigma_2^p$ verir.

::: check chk:ckts-karp-lipton
1. @thm:ckts-adleman teoreminin ispatındaki birleşim sınırı için her $x$'te $\frac13$'lük bir hata neden yeterli değildir?
2. @ex:ckts-karp-lipton içinde arama, $y = 01$ için hangi soruları sorar ve doğru bir devrenin cevapları nedir?
3. @thm:ckts-karp-lipton teoreminin ispatında $C$'yi tahmin edip, $D$'deki test olmadan, “$z$ var mı” sorusuna verdiği cevaba güvenirsek ne ters gider?
:::
