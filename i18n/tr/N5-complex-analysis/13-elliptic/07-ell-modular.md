---
title: Ölçekleme farkıyla kafesler ve modüler grup
source: content/N5-complex-analysis/13-elliptic/07-ell-modular.md
source_hash: "9d89f391"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$c \ne 0$ olmak üzere $\Lambda$ ve $c\Lambda$ iki kafesi aynı teoriyi verir: $z \mapsto cz$ bir toru ötekinin üzerine dönüştürür ve eliptik fonksiyonları eliptik fonksiyonlara taşır. Bu kısım kafesleri, böyle bir ölçekleme farkıyla betimler. Cevap, üst yarı düzlemin Möbius dönüşümlerinden oluşan bir gruba göre bölüm uzayı ve bu uzay üzerindeki $j$ fonksiyonudur.

## Ölçekleme

@eq:ell-wp ve @eq:ell-eisenstein içindeki her terim basit bir biçimde ölçeklenir. $c \ne 0$ için şu eşitlikler geçerlidir:
$$ \begin{gathered} \wp(cz; c\Lambda) = c^{-2} \wp(z; \Lambda) , \qquad G_k(c\Lambda) = c^{-k} G_k(\Lambda) , \\ g_2(c\Lambda) = c^{-4} g_2(\Lambda) , \qquad g_3(c\Lambda) = c^{-6} g_3(\Lambda) . \end{gathered} $$ {#eq:ell-scaling}
$\Lambda$ ve $c\Lambda$ kafeslerine *benzer* diyoruz. Her $\mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ kafesi, $\tau = \omega_2/\omega_1$ olmak üzere $\omega_1^{-1} \Lambda = \mathbb{Z} + \mathbb{Z} \tau$ kafesine benzerdir. $\operatorname{Im} \tau < 0$ ise $\omega_1$ ile $\omega_2$'nin yerini değiştiririz. Böylece $\tau$'yu $\mathbb{H} = \{ \tau : \operatorname{Im} \tau > 0 \}$ üst yarı düzleminde alabiliriz ve $\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$ yazarız.

Farklı $\tau$ değerleri benzer kafesler verebilir, çünkü bir kafesin birçok tabanı vardır. Örneğin $\Lambda_{\tau + 1} = \Lambda_\tau$ ve $\Lambda_{-1/\tau} = \tau^{-1} \Lambda_\tau$.

::: definition def:ell-modular-group (Modüler grup)
**Modüler grup** (modular group) $\mathrm{SL}_2(\mathbb{Z})$, girdileri tam sayı olan ve $ad - bc = 1$ koşulunu sağlayan $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ biçimindeki $2 \times 2$ matrislerin grubudur. Bu grup, $\mathbb{H}$ üzerinde şu Möbius dönüşümleriyle etki eder (@def:conf-mobius):
$$ g \tau = \frac{a \tau + b}{c \tau + d} , \qquad \operatorname{Im} (g\tau) = \frac{\operatorname{Im} \tau}{|c\tau + d|^2} . $$ {#eq:ell-modular-action}
:::

::: lean def:ell-modular-group
:::

Sanal kısım formülü, $\operatorname{Im} \frac{a\tau + b}{c\tau + d} = \frac{\operatorname{Im}((a\tau + b)(c\bar\tau + d))}{|c\tau + d|^2}$ eşitliğinden ve $ad - bc = 1$ koşulundan çıkar. Böylece $g$, $\mathbb{H}$'yi kendi içine dönüştürür ve @thm:conf-mobius-group gereğince etki çarpımlara uyar. $\pm I$ matrisleri birim dönüşüm olarak etki eder. İki eleman özel bir rol oynar:
$$ T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \quad T\tau = \tau + 1 , \qquad S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \quad S\tau = -\frac{1}{\tau} . $$

::: proposition prop:ell-similar-lattices (Benzer kafesler) {lean="none: needs a change between the bases of two lattices with the sign of the determinant; the proof is long"}
$\tau, \tau' \in \mathbb{H}$ için $\Lambda_\tau$ ve $\Lambda_{\tau'}$ kafesleri, ancak ve ancak bir $g \in \mathrm{SL}_2(\mathbb{Z})$ için $\tau' = g\tau$ ise benzerdir.
:::

::: proof
$\tau' = g\tau$ olsun. O zaman $(c\tau + d) \Lambda_{\tau'} = \mathbb{Z}(a\tau + b) + \mathbb{Z}(c\tau + d)$ olur. $g$ matrisi $\mathbb{Z}$ üzerinde tersinirdir, bu yüzden bu kafes $\Lambda_\tau$'dur.

Tersine, $\Lambda_{\tau'} = \lambda \Lambda_\tau$ olsun. O zaman $\lambda \tau$ ve $\lambda$, $\tau'$ ile $1$'in tam sayı bileşimleridir ve karşıt olarak $\tau'$ ile $1$ de $\lambda \tau$ ile $\lambda$'nın tam sayı bileşimleridir. Yani $\lambda\tau = a \tau' + b$ ve $\lambda = c\tau' + d$ olur. Buradaki tam sayı matrisi $\mathbb{Z}$ üzerinde tersinirdir ve determinantı $\pm 1$'dir. O zaman $h = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ için $\tau = h\tau'$ olur ve @eq:ell-modular-action hesabı $\operatorname{Im} \tau = (ad - bc) \operatorname{Im} \tau' / |c\tau' + d|^2$ verir. İki sanal kısım da pozitiftir, bu yüzden $ad - bc = 1$ ve $\tau' = h^{-1} \tau$ olur.
:::

## Temel bölge

Bir sonraki sonuç, sınır noktaları dışında, benzerlik farkıyla her kafesten bir temsilci seçer.

::: proposition prop:ell-fundamental-domain (Temel bölge)
$F = \{ \tau \in \mathbb{H} : |\operatorname{Re} \tau| \le \frac12, \ |\tau| \ge 1 \}$ olsun. Her $\tau \in \mathbb{H}$, $\mathrm{SL}_2(\mathbb{Z})$ altında $F$'nin bir noktasına denktir. $F$'nin iki farklı noktası yalnızca $F$'nin sınırında iseler denk olabilir ve bu durumda $T^{\pm 1}$ ya da $S$ ile birbirlerine bağlıdırlar.
:::

::: proof
İlk iddiayı, $g$ elemanı $S$ ve $T$'nin ürettiği $G$ alt grubunda olacak biçimde ispatlarız. $\tau$'yu sabitleyin. Her $y > 0$ için $|c\tau + d| \le y$ koşulunu yalnızca sonlu sayıda $(c, d)$ tam sayı ikilisi sağlar, çünkü $\Lambda_\tau$'nun her diskte sonlu sayıda noktası vardır. @eq:ell-modular-action gereğince, $g \in G$ için $\operatorname{Im}(g\tau) \ge \operatorname{Im}\tau$ değerleri sonlu sayıda $(c, d)$ ikilisinden gelir, yani sonlu bir küme oluştururlar. Böylece $\operatorname{Im}(g\tau)$ değerinin en büyük olduğu bir $g \in G$ vardır. $T$'nin bir kuvveti sanal kısmı değiştirmez, bu yüzden $|\operatorname{Re}\tau'| \le \frac12$ olacak biçimde $\tau' = g\tau$ alabiliriz. $|\tau'| < 1$ ise $\operatorname{Im}(S\tau') = \operatorname{Im}\tau' / |\tau'|^2 > \operatorname{Im}\tau'$ olur ve bu, $g$ seçimiyle çelişir. Demek ki $\tau' \in F$.

İkinci iddianın ispatı, $F$ içindeki $\tau$ ve $g\tau$ için $\operatorname{Im}(g\tau)$ ile $\operatorname{Im}\tau$'yu karşılaştırır ve $c$'nin olası birkaç değerini tek tek inceler [@serre1973, Bölüm VII].
:::

::: lean prop:ell-fundamental-domain
:::

@fig:ell-fundamental-domain içindeki resim, $F$'yi ve üç görüntüsünü gösteriyor. $F$'nin bütün grup altındaki görüntüleri, sınırlar dışında, $\mathbb{H}$'yi örtüşmeden kaplar. İkinci iddianın ispatının bir sonucu, $S$ ve $T$'nin $\mathrm{SL}_2(\mathbb{Z})$'yi $\pm I$ işareti farkıyla üretmesidir.

::: figure fig:ell-fundamental-domain {fig=n5-ell-fundamental-domain width=0.75}
Modüler grubun $F$ temel bölgesi; $T(F) = F + 1$ ve $T^{-1}(F) = F - 1$ görüntüleri ve birim çemberin içindeki $S(F)$ görüntüsü. İşaretli noktalar, $S$'nin sabit tuttuğu $i$ ve $ST$'nin sabit tuttuğu $\rho = e^{2\pi i/3}$'tür.
:::

## j-değişmezi

Ölçeklemeyle değişmeyen bir kafes fonksiyonu, $\mathbb{H}$ üzerinde modüler grup altında değişmez olan bir fonksiyondur. @eq:ell-scaling gereğince $g_2^3 / (g_2^3 - 27 g_3^2)$ oranı böyle bir fonksiyondur, çünkü iki terim de $c^{-12}$ ile ölçeklenir.

::: definition def:ell-j-invariant (j-değişmezi)
Bir $\Lambda$ kafesinin **j-değişmezi** (j-invariant) şöyle tanımlanır:
$$ j(\Lambda) = 1728 \, \frac{g_2^3}{g_2^3 - 27 g_3^2} , $$ {#eq:ell-j}
ve $\tau \in \mathbb{H}$ için $j(\tau) = j(\Lambda_\tau)$ yazarız.
:::

::: lean def:ell-j-invariant
:::

Payda, @prop:ell-distinct-roots gereğince $0$ değildir. Böylece $j(c\Lambda) = j(\Lambda)$ olur ve @prop:ell-similar-lattices gereğince $g \in \mathrm{SL}_2(\mathbb{Z})$ için $j(g\tau) = j(\tau)$ olur. $j$ fonksiyonu $\mathbb{H}$ üzerinde holomorftur. $G_k(\tau) = \sum (m + n\tau)^{-k}$ serileri $\mathbb{H}$ içindeki her kompakt kümede düzgün yakınsar, çünkü $\Lambda_\tau$ kafesinin @eq:ell-height yüksekliğinin orada pozitif bir alt sınırı vardır. @thm:cif-weierstrass gereğince toplamlar holomorftur.

İki değer simetriden çıkar. Kare kafes $i \Lambda_i = \Lambda_i$ eşitliğini sağlar, bu yüzden $G_6(i) = i^{-6} G_6(i) = -G_6(i)$ olur ve $g_3 = 0$ çıkar. Dolayısıyla $j(i) = 1728$. $\rho = e^{2\pi i/3}$ için $\rho \Lambda_\rho = \Lambda_\rho$ olur, yani $G_4(\rho) = \rho^{-4} G_4(\rho)$ ve $\rho^{-4} = \rho^2 \ne 1$ olduğundan $g_2 = 0$ çıkar. Dolayısıyla $j(\rho) = 0$.

::: theorem thm:ell-uniformization (Her eliptik eğri bir kafesten gelir) {lean="none: the surjectivity of the modular function j is not in Mathlib; the proof is long"}
$j$ fonksiyonu $\mathbb{H}$'yi $\mathbb{C}$'nin üzerine dönüştürür ve $j(\tau) = j(\tau')$ eşitliği ancak ve ancak bir $g \in \mathrm{SL}_2(\mathbb{Z})$ için $\tau' = g\tau$ ise sağlanır. $g_2^3 - 27 g_3^2 \ne 0$ olan her $g_2, g_3 \in \mathbb{C}$ için, değişmezleri $g_2$ ve $g_3$ olan bir kafes vardır.
:::

$j$'nin örten olduğunu ve belirtilen liflere sahip olduğunu ispatlamıyoruz. İspat, $j - w$ fonksiyonunun $F$ içindeki sıfırlarını argüman ilkesiyle sayar. Bunu, $F$'nin büyük bir yükseklikte kesilmiş sınırı boyunca yapar [@serre1973, Bölüm VII]. Son iddia ilkinden çıkar. $j(\tau) = 1728 g_2^3 / (g_2^3 - 27 g_3^2)$ olacak biçimde bir $\tau$ alın. $g_2 \ne 0$ ve $g_3 \ne 0$ ise @eq:ell-scaling gereğince $g_2(c\Lambda_\tau) = g_2$ olacak biçimde $c$ seçin. Eşit $j$ değerleri o zaman $g_3(c\Lambda_\tau)^2 = g_3^2$ verir ve $c$ yerine $ic$ almak $g_3$'ün işaretini değiştirir, $g_2$'yi değiştirmez. $g_2 = 0$ ya da $g_3 = 0$ durumları benzerdir.

Böylece @def:ell-elliptic-curve içindeki $\mathbb{C}$ üzerindeki eliptik eğriler $\mathbb{C}/\Lambda$ torlarından başkası değildir ve bunlardan ikisi ancak ve ancak $j$-değişmezleri eşitse izomorftur.

::: check chk:ell-modular
(a) $\tau = \frac{1 + i}{2}$ noktasına denk olan bir $F$ noktası bulun ve $j(\frac{1 + i}{2})$ değerini verin. (b) @prop:ell-similar-lattices kullanmadan $\Lambda_{\tau + 1} = \Lambda_\tau$ olduğunu gösterin. (c) $\tau = 5 + 3i$ noktasına $F$'nin hangi noktası denktir?
:::
