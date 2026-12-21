---
title: Ek endomorfizmaları olan eğriler
source: content/T4-elliptic-curves/10-complex-multiplication/01-cmul-examples.md
source_hash: "6b95c3d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her eliptik eğrinin, $n \in \mathbb{Z}$ için $[n]$ endomorfizmaları vardır. Bölüm 9'da daha fazlası olan bir eğri gördük. $y^2 = x^3 - x$ eğrisinde $[i](x, y) = (-x, iy)$ dönüşümü $[i]^2 = [-1]$ eşitliğini sağlar (@exr:isog-i-squared). Böylece $a + bi \mapsto a + b[i]$ dönüşümü, [[gaussian-integer|Gauss tam sayılarını]], yani $\mathbb{Z}[i]$ halkasını $\operatorname{End}(E)$ içine gönderir ve $\deg(a + b[i]) = a^2 + b^2$ olur (@sec:isog-endomorphisms).

## y^2 = x^3 + 1 eğrisi

$\omega = (-1 + \sqrt{-3})/2$ olsun. O zaman $\omega^2 + \omega + 1 = 0$ ve $\omega^3 = 1$ olur ve $\omega$, N5, Bölüm 13'teki $\rho = e^{2\pi i/3}$ noktasıdır. $\mathbb{C}$ üzerinde $E : y^2 = x^3 + 1$ eğrisinde şunu tanımlayın:
$$ [\omega](x, y) = (\omega x, \ y) , \qquad [\omega](O) = O . $$ {#eq:cmul-omega}
$(\omega x)^3 + 1 = x^3 + 1$ olduğundan dönüşüm $E$'yi kendisine gönderir. Bu, $O \mapsto O$ olan rasyonel bir dönüşümdür ve birinci koordinatı $r = \omega x$ birinci derecedendir. Dolayısıyla $[\omega]$, derecesi 1 olan bir endomorfizma, yani bir otomorfizmadır ve küpü birim dönüşümdür.

$P$, $[\omega]P$ ve $[\omega]^2P$ noktalarının toplamı $O$'dur. $x \neq 0$ olan $P = (x, y)$ alın. $Y = y$ doğrusu $E$ ile $X^3 = y^2 - 1 = x^3$ olan yerlerde, yani $X = x$, $\omega x$ ve $\omega^2 x$ noktalarında kesişir. Bunlar söz konusu üç noktadır ve bir doğru üzerindeki üç $P$, $Q$, $R$ noktası için $R = P * Q$ olduğundan @def:glaw-group gereğince $P + Q + R = O$ olur. $x = 0$ ise $P = (0, \pm1)$ noktası $[\omega]$ ile sabit kalır. $Y = \pm1$ doğrusu $E$ ile yalnızca $P$ noktasında, üç kez kesişir, yani yine $3P = O$ olur. Dolayısıyla
$$ [\omega]^2 + [\omega] + 1 = 0 \quad \text{şu halkada: } \operatorname{End}(E) . $$ {#eq:cmul-omega-relation}

Böylece $a + b\omega \mapsto a + b[\omega]$ dönüşümü, $\mathbb{Z}[\omega] \to \operatorname{End}(E)$ bir halka homomorfizmasıdır. @thm:isog-endomorphism-classification teoreminin 1. maddesi, $\alpha = [\omega]$ için $\alpha^2 - t\alpha + 1 = 0$ verir. @eq:cmul-omega-relation eşitliğini çıkarırsak $(1 + t)\alpha = 0$ elde ederiz ve $\alpha$ örten olduğundan $t = -1$ olur. Dolayısıyla
$$ \deg(a + b[\omega]) = a^2 - ab + b^2 , $$ {#eq:cmul-omega-degree}
bulunur; bu, $a + b\omega$ sayısının normudur. Norm yalnızca $a = b = 0$ için sıfır olur, yani homomorfizma birebirdir.

$1 - [\omega]$ endomorfizmasının derecesi $1 + 1 + 1 = 3$'tür. Karakteristik 0'da ayrılabilirdir, bu yüzden @thm:isog-kernel-degree gereğince çekirdeğinde 3 nokta vardır. Bunlar $O$ ve sabit noktalar $(0, \pm1)$'dir.

## Çarpan olarak endomorfizmalar

$\mathbb{C}$ üzerinde her iki dönüşüm de simidin dönmeleridir. @thm:ctor-j-agree gereğince $\mathbb{C}$ üzerinde bir $y^2 = x^3 + ax + b$ eğrisi $\mathbb{C}/\Lambda$ biçimindedir; burada $x = \wp(z)$, $y = \wp'(z)/2$, $g_2(\Lambda) = -4a$ ve $g_3(\Lambda) = -4b$ olur. $y^2 = x^3 + 1$ için @exr:cmul-lattice-x3-plus-1 alıştırması, $\omega\Lambda = \Lambda$ olduğunu ve bir $c \in \mathbb{C}^\times$ için $\Lambda = c(\mathbb{Z} + \mathbb{Z}\omega)$ olduğunu gösterir.

$\omega\Lambda = \Lambda$ olduğunda $\lambda = \omega\mu$ değişken değiştirmesi, $\wp$ serisinin terimlerinin yerini değiştirir. Böylece $\wp(\omega z) = \omega^{-2}\wp(z) = \omega\wp(z)$ ve sonra $\wp'(\omega z) = \omega^{-3}\wp'(z) = \wp'(z)$ olur. Koordinatlarda $z \mapsto \omega z$ dönüşümü $(x, y) \mapsto (\omega x, y)$ dönüşümüdür, yani $[\omega]$'dır. Aynı biçimde $y^2 = x^3 - x$ eğrisinin (Bölüm 8) $\varpi(\mathbb{Z} + \mathbb{Z}i)$ kafesi için $\wp(iz) = -\wp(z)$ ve $\wp'(iz) = i\wp'(z)$ olur. Yani $z \mapsto iz$ dönüşümü $[i]$'dir.

Aynısı $\mathbb{C}$ üzerindeki her eğri için geçerlidir. @thm:ctor-maps gereğince, 0'ı sabit bırakan $\mathbb{C}/\Lambda \to \mathbb{C}/\Lambda$ holomorf dönüşümleri, $\alpha\Lambda \subseteq \Lambda$ olan $z \mapsto \alpha z$ dönüşümleridir. Bunların her biri rasyonel fonksiyonlarla verilir ve her endomorfizma bunlardan birinden gelir [@silverman2009, Theorem VI.4.1]. Dolayısıyla @thm:isog-endomorphism-classification teoreminin 3. maddesinin ispatındaki gibi
$$ \operatorname{End}(E) \cong R(\Lambda) = \{ \alpha \in \mathbb{C} : \alpha\Lambda \subseteq \Lambda \} , $$ {#eq:cmul-end-lattice}
olur ve $\alpha$ endomorfizmasının derecesi, @thm:ctor-maps sonrasındaki açıklamadan ve @thm:isog-kernel-degree teoreminden $[\Lambda : \alpha\Lambda] = |\alpha|^2$ bulunur; çünkü karakteristik 0'da her izojeni ayrılabilirdir. $R(c\Lambda) = R(\Lambda)$ olduğundan, $\tau$ üst yarı düzlem $\mathbb{H}$ içinde olmak üzere $\Lambda = \Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$ alabiliriz.

::: lemma lem:cmul-quadratic-tau (Ek çarpanlar)
$\tau \in \mathbb{H}$ olsun. O zaman $R(\Lambda_\tau) \neq \mathbb{Z}$ olur ancak ve ancak $a \neq 0$ olan bazı $a, b, c$ tam sayıları için $a\tau^2 + b\tau + c = 0$ ise. Bu durumda $a\tau \in R(\Lambda_\tau)$ olur.
:::

::: proof
$\alpha \in R(\Lambda_\tau)$ ve $\alpha \notin \mathbb{Z}$ olsun. O zaman bazı $k, l, m, n$ tam sayıları için $\alpha = m + n\tau$ ve $\alpha\tau = k + l\tau$ olur. $n = 0$ ise $\alpha = m \in \mathbb{Z}$ olur, yani $n \neq 0$. Birinci eşitliği ikinciye yazınca $n\tau^2 + (m - l)\tau - k = 0$ bulunur. Tersine, $a \neq 0$ için $a\tau^2 + b\tau + c = 0$ olsun. O zaman $a\tau \cdot 1 = a\tau$ ve $a\tau \cdot \tau = -b\tau - c$ sayıları $\Lambda_\tau$ içindedir. Yani $a\tau \in R(\Lambda_\tau)$ olur ve $\operatorname{Im}(a\tau) \neq 0$ olduğundan $a\tau \notin \mathbb{Z}$ olur.
:::

Böyle bir denklemi sağlayan $\tau \in \mathbb{H}$ sayısına *sanal kuadratik* sayı denir. $i$, $\omega$, $\sqrt{-2}$ ve $\tau^2 - \tau + 2 = 0$ denkleminin bir kökü olan $(1 + \sqrt{-7})/2$ örneklerdir.

::: definition def:cmul-cm (Karmaşık çarpım)
$E$, $\mathbb{C}$'nin bir alt cismi $K$ üzerinde bir eliptik eğri olsun. $E$'nin $\mathbb{C}$ üzerindeki endomorfizma halkası $\mathbb{Z}$'den büyükse $E$'nin **karmaşık çarpım** (complex multiplication) özelliği vardır denir. $E$'ye CM eğrisi de deriz.
:::

@eq:cmul-end-lattice ve @lem:cmul-quadratic-tau gereğince, $E$ eğrisinin ancak ve ancak kafesinin $\tau$ sayısı sanal kuadratik ise karmaşık çarpımı vardır. O zaman $\operatorname{End}(E)$ değişmelidir ve $\mathbb{Z}$'den büyüktür. Dolayısıyla @thm:isog-endomorphism-classification teoreminin 2. maddesi gereğince bu halka, sanal kuadratik bir cisimde bir düzendir; düzeni Kısım 10.2 tanımlar.

$\mathbb{F}_p$ üzerinde bu tanım hiçbir şey söylemezdi; çünkü Frobenius endomorfizmasının derecesi kare olmayan $p$ sayısıdır, bu yüzden Frobenius $\mathbb{Z}$'nin dışında kalır.

## Açılış sorusu

$y^2 = x^3 - x$ ve $y^2 = x^3 + 1$ eğrileri için $j = 1728 = j(i)$ ve $j = 0 = j(\omega)$ olur. Kısım 10.4, $j(\sqrt{-2}) = 8000$ ve $j((1 + \sqrt{-7})/2) = -3375$ değerlerini bulur; bunlar da rasyoneldir. Bölüm, CM eğrilerinin hangi j-değişmezlerinin rasyonel sayı olduğunu sorar. @thm:glaw-j-classifies gereğince bunlar, $\mathbb{Q}$ üzerinde denklemi olan, $\mathbb{C}$ üzerindeki CM eğrileridir.

Cevapta 13 değer vardır; sınıf sayısı bir olan her düzen için bir tane (@thm:cmul-class-one). Kısım 10.5 bunu verir.

::: check chk:cmul-examples
1. $(x, y) \mapsto (-x, -iy)$ dönüşümünün $y^2 = x^3 - x$ eğrisinin bir endomorfizması olduğunu gösterin ve onu $[i]$ cinsinden yazın.
2. $\alpha\Lambda_{2i} \subseteq \Lambda_{2i}$ olan, $\alpha \notin \mathbb{Z}$ bir sayı bulun.
3. $\mathbb{Q}$ üzerindeki $y^2 = x^3 + 1$ eğrisinin karmaşık çarpımı var mı? Kafesini homoteti farkıyla hangi $\tau \in \mathbb{H}$ verir?
:::
