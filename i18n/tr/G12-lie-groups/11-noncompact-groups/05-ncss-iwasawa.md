---
title: "Iwasawa ayrışımı"
source: content/G12-lie-groups/11-noncompact-groups/05-ncss-iwasawa.md
source_hash: "cd0ebdd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gram-Schmidt yöntemi, $SL(n, \mathbb{R})$'nin bir matrisini $k$ ortogonal, $a$ köşegen ve pozitif, $n$ de köşegeninde birler olan üst üçgen matris olmak üzere $kan$ olarak yazar (@lem:mahl-kan). Üç grubun her $G$'de bir anlamı vardır. $\theta$, $\mathfrak{a}$ ve $\mathfrak{a}^+$ için Kısım 11.4'teki seçimi koruyoruz ve $A = \exp\mathfrak{a}$ ve $N = \exp\mathfrak{n}$ olsun.

::: lemma lem:ncss-triangular (Uyarlanmış bir taban) {lean="none: the proof is long and is left to a later pass"}
$\mathfrak{g}$'nin, $\kappa_\theta$'ya göre ortonormal olan öyle bir tabanı vardır ki bu tabanda $\operatorname{ad} U$, $U \in \mathfrak{k}$ için çarpık simetrik, $\operatorname{ad} H$, $H \in \mathfrak{a}$ için köşegen ve $\operatorname{ad} X$, $X \in \mathfrak{n}$ için kesin üst üçgendir.
:::

::: proof
$H_0 \in \mathfrak{a}^+$'yı sabit tutun. $\beta \in \Phi \cup \{0\}$ olan $\mathfrak{g}_\beta$ uzaylarının ortonormal tabanlarını alın ve bütün vektörleri, $\beta(H_0)$ sayıları artmayacak biçimde sıralayın. $\alpha \in \Phi^+$ ile $X \in \mathfrak{g}_\alpha$ ise $\operatorname{ad} X$, $\mathfrak{g}_\beta$'yı $\mathfrak{g}_{\alpha + \beta}$'ya götürür ve $(\alpha + \beta)(H_0) > \beta(H_0)$'dır. Demek ki $\operatorname{ad} X$, tabanın her vektörünü daha önceki vektörlerin bir bileşimine götürür. Gerisi @lem:ncss-brackets lemmasıdır.
:::

::: theorem thm:ncss-iwasawa (Iwasawa ayrışımı) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$G$, yarı basit $\mathfrak{g} \ne 0$ Lie cebiri olan bağlantılı bir Lie grubu olsun.

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{a} \oplus \mathfrak{n}$'dir.
2. $A$, $N$ ve $AN$ kapalı ve basit bağlantılı alt gruplardır ve $a \in A$ için $aNa^{-1} = N$'dir. $\exp \colon \mathfrak{a} \to A$ ve $\exp \colon \mathfrak{n} \to N$ dönüşümleri difeomorfizmadır.
3. $K \times A \times N \to G$, $(k, a, n) \mapsto kan$ dönüşümü bir difeomorfizmadır.
:::

Madde 3'e $G$'nin **Iwasawa ayrışımı** (Iwasawa decomposition) denir. $g = kan$ için, $\exp H = a$ olan $H \in \mathfrak{a}$ yerine $\log a$ yazıyoruz.

::: proof
@lem:ncss-triangular lemmasındaki tabanı kullanıyoruz.

*Madde 1.* $\alpha \in \Phi^+$ ve $X \in \mathfrak{g}_{-\alpha}$ için $X = (X + \theta X) - \theta X \in \mathfrak{k} + \mathfrak{n}$'dir. $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$ olduğundan üç uzay $\mathfrak{g}$'yi gerer. $U \in \mathfrak{k}$, $H \in \mathfrak{a}$, $X \in \mathfrak{n}$ ile $U + H + X = 0$ olsun. O zaman $\operatorname{ad} U = -\operatorname{ad} H - \operatorname{ad} X$ çarpık simetrik ve üst üçgendir, dolayısıyla $0$'dır. Geri kalanın köşegeni $\operatorname{ad} H = 0$'dır. Demek ki $U = H = X = 0$'dır, çünkü $\operatorname{ad}$ birebirdir.

*Madde 2, $N$ grubu.* $\mathfrak{n}$ Lie cebiri nilpotenttir, çünkü çok sayıda kesin üçgen matrisin çarpımı $0$'dır. @prop:gexp-nilpotent gereğince $\exp\mathfrak{n}$, Lie cebiri $\mathfrak{n}$ olan bağlantılı Lie alt grubudur ve $\exp \colon \mathfrak{n} \to N$ bir yerel difeomorfizmadır. $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ matrisi, logaritmanın sonlu serisiyle $\operatorname{ad} X$'i, dolayısıyla $X$'i belirler. Demek ki $\exp$, $\mathfrak{n}$ üzerinde birebirdir. $G$'de $\exp X_i \to g$ olsun. O zaman $\operatorname{ad} X_i = \log\operatorname{Ad}(\exp X_i)$ matrisleri yakınsar, dolayısıyla $X_i \to X \in \mathfrak{n}$ ve $g = \exp X$'tir. Demek ki $N$ kapalıdır ve $\exp \colon \mathfrak{n} \to N$ bir difeomorfizmadır.

*$A$ ve $AN$ grupları.* Aynı argüman, pozitif köşegen matrislerin logaritmasıyla, $A$ için de işler. Böyle matrislerin tersinir olan bir limiti yine pozitiftir. $\operatorname{Ad}(a)\mathfrak{n} = \mathfrak{n}$'den $aNa^{-1} = N$ elde ederiz, dolayısıyla $AN$ bir gruptur. $a_in_i \to g$ olsun. $\operatorname{Ad}(a_in_i)$'nin köşegen kısmı $\operatorname{Ad}(a_i)$'dir. Üst üçgen ve tersinir olan $\operatorname{Ad}(g)$'nin köşegenine yakınsar. Demek ki $\log a_i$ yakınsar, $a_i \to a \in A$ ve $n_i \to a^{-1}g \in N$'dir. Dolayısıyla $AN$ kapalıdır ve $A \times N \to AN$ bir homeomorfizmadır. Demek ki üç grubun üçü de vektör uzaylarına homeomorftur.

*Madde 3, birebirlik.* $g \in K \cap AN$ olsun. O zaman $\operatorname{Ad}(g)$ ortogonaldir ve köşegeni pozitif olan üst üçgen bir matristir, dolayısıyla $1$'dir. $g = an$ için bu, $\operatorname{Ad}(a) = 1$'i, $a = e$'yi ve sonra $n = e$'yi verir. Demek ki $K \cap AN = \{e\}$'dir. $kan = k'a'n'$ ise $k = k'$ ve $an = a'n'$, ayrıca $a = a'$ ve $n = n'$'dür.

*Diferansiyel.* $U \in \mathfrak{k}$, $H \in \mathfrak{a}$, $X \in \mathfrak{n}$ alın ve üç çarpanı $k\exp(sU)$, $a\exp(sH)$ ve $\exp(sX)n$ boyunca hareket ettirin. Çarpım şudur:
$$ k \cdot \exp(sU)\exp(sH)\exp(s\operatorname{Ad}(a)X) \cdot an . $$ {#eq:ncss-moved}
$s = 0$'daki türevi, $U + H + \operatorname{Ad}(a)X$'in bir sol ve bir sağ öteleme altındaki görüntüsüdür. Madde 1 gereğince bu vektör yalnızca $U = H = X = 0$ için $0$'dır. Demek ki dönüşüm bir yerel difeomorfizmadır ve görüntüsü açıktır.

*Örtenlik.* $k_ia_in_i \to g$ olsun. $\operatorname{Ad}(K)$ grubu kompakttır, dolayısıyla bir alt dizi seçildikten sonra $k \in K$ ile $\operatorname{Ad}(k_i) \to \operatorname{Ad}(k)$'dir. O zaman $\operatorname{Ad}(a_in_i)$ yakınsar. Yukarıdaki gibi $a_i \to a \in A$ ve $n_i \to n \in N$'dir. Demek ki $g_i = k_ia_in_i$ için $k_i = g_i(a_in_i)^{-1}$ de yakınsar ve limiti kapalı $K$ grubundadır. Dolayısıyla $g \in KAN$'dir. Görüntü hem açık hem kapalıdır ve $G$ bağlantılıdır.
:::

Demek ki $AN$, $G/K$ üzerinde basit geçişli olarak etki eder: her nokta için, $eK$'yi ona götüren tek bir eleman vardır. $SL(2, \mathbb{R})$ için $G/K$ uzayı yarı düzlemdir ve
$$ \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \operatorname{diag}(\sqrt y, 1/\sqrt y) \cdot i = x + iy . $$ {#eq:ncss-half-plane}
Üç grubun yörüngeleri @fig:ncss-iwasawa içindedir.

::: figure fig:ncss-iwasawa {fig=g12-ncss-iwasawa width=1.0}
$K$, $A$ ve $N$'nin üst yarı düzlemdeki yörüngeleri. $K$, $i$ çevresinde döndürür. $A$, $0$'dan çıkan ışınlar boyunca, $N$ ise yatay doğrular boyunca hareket ettirir.
:::

::: pitfall pit:ncss-orders (Çarpanların sırası)
$kan$'nin tersi $n^{-1}a^{-1}k^{-1}$'dir, dolayısıyla başka çarpanlarla $G = NAK$ de geçerlidir. $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ için köşegen çarpan, $kan$ için $\operatorname{diag}(2.2361, 0.4472)$ ve $nak$ için $\operatorname{diag}(0.7071, 1.4142)$'dir. İkincisi $g(i) = \frac{3 + i}{2}$ ve @eq:ncss-half-plane eşitliğinden çıkar. Bu bölüm $kan$'yi kullanır. Kitaplar burada birbirinden ayrılır.
:::

::: corollary cor:ncss-kak ($K\overline{A^+}K$ ayrışımı) {lean="none: the proof needs the Cartan decomposition of a group, which this library has not stated yet"}
Her $g \in G$, $k_1, k_2 \in K$ ve $H \in \overline{\mathfrak{a}^+}$ ile $k_1\exp(H)k_2$'dir. $H$ elemanı biriciktir.
:::

$\overline{A^+} = \exp\overline{\mathfrak{a}^+}$ yazıyoruz. $SL(n, \mathbb{R})$ için $\exp H$'nin elemanları, $g$'nin azalan sıradaki tekil değerleridir (@cor:spec-svd).

::: proof
$X \in \mathfrak{p}$ ile $g = k\exp X$ olsun. @thm:ncss-a-conjugate gereğince $H \in \mathfrak{a}$ ile $X = \operatorname{Ad}(k')H$'dir. $WH$ yörüngesi $\overline{\mathfrak{a}^+}$ ile kesişir (@prop:wgrp-fundamental-domain). $W$, $N_K(\mathfrak{a})$'nın görüntüsü olduğundan $k'$'nü $H \in \overline{\mathfrak{a}^+}$ olacak biçimde değiştirebiliriz. O zaman $g = kk'\exp(H)k'^{-1}$'dir.

$g = k_1\exp(H)k_2$ olsun. @thm:ncss-cartan içindeki $\Theta$ ile $\Theta(g)^{-1}g = k_2^{-1}\exp(2H)k_2 = \exp(2\operatorname{Ad}(k_2^{-1})H)$ elde ederiz. Demek ki $g$, $\operatorname{Ad}(k_2^{-1})H \in \mathfrak{p}$'yi belirler. $H'$ başka bir seçimse $H$ ve $H'$, $\operatorname{Ad}(K)$ altında eşleniktir, dolayısıyla $W$'nin aynı yörüngesindedirler (@cor:ncss-orbits). Bu yörüngenin $\overline{\mathfrak{a}^+}$'da yalnızca bir noktası vardır.
:::

Dış çarpanlar biricik değildir. $m \in K$, $\exp H$ ile değişmeliyse $k_1m$ ve $m^{-1}k_2$ de iş görür. Hiperbolik diskte bunlar kutupsal koordinatlardır: $k_1$ yön, $H$ ise merkeze uzaklıktır (@fig:ncss-kak). Merkezde yön yoktur.

::: figure fig:ncss-kak {fig=g12-ncss-kak width=0.6}
Hiperbolik diskte kutupsal koordinatlar. $H = \operatorname{diag}(t, -t)$ için $k\exp(H) \cdot 0$ noktasının merkeze uzaklığı $2t$'dir. Çemberler $t = 0.25, 0.5, 0.75, \dots$ değerlerine aittir.
:::

::: check chk:ncss-iwasawa
1. Teorem $SL(n, \mathbb{C})$ için hangi üç grubu, kompakt bir grup için hangi üç grubu verir?
2. $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ matrisini $kan$ olarak yazın.
:::
