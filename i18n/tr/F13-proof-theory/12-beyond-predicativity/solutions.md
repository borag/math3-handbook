---
title: "Çözümler"
source: content/F13-proof-theory/12-beyond-predicativity/solutions.md
source_hash: "f5105361"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:impd-opening

1. Evet. $85 = 3 \cdot 28 + 1$'dir ve 28'in aşaması 4'tür. 85 tek sayı olduğundan onu arayan başka kimse yoktur. Demek ki aşaması 5'tir.
2. 1'i içerir. $n$, 3'ün katı değilse $2n$ de değildir, $3n + 1$ ise hiçbir zaman değildir.
3. 5 konumunun aşaması 5, *başla*'nın aşaması $\omega + 1$'dir. Demek ki *yeni*'nin aşaması $\omega + 2$'dir.
:::

::: answer chk:impd-inductive

1. $I^{< 3} = I^2 = \{ 1, 2, 4, 7, 8, 13 \}$. $I^3$'ün yeni elemanları 14, 16, 22, 25, 26 ve 40'tır.
2. Bütün pozitif tam sayılar içindedir, çünkü bir öz bölenler dizisi biter. $x$'in aşaması, yinelenen bir çarpan her seferinde sayılmak üzere, asal çarpanlarının sayısıdır. Demek ki 12'nin aşaması 3'tür.
3. @eq:impd-id-least aksiyomu yanlış olur. $F(x)$ olarak $x \ne 3 \wedge x \ne 5 \wedge x \ne 10$ alın. Öncül doğrudur, ama 3 kümededir ve $F(3)$ yanlıştır. @eq:impd-id-closed aksiyomu doğru kalır.
:::

::: answer chk:impd-collapsing

1. $C(\Omega) = D_{\psi(\Omega)}$'da değildir, çünkü $\psi(\Omega) = \varphi_2(0)$'dır. $C(\Omega + 1)$'dedir, çünkü $\Omega < \Omega + 1$ kurulur, dolayısıyla $\psi(\Omega)$ da kurulur.
2. @lem:impd-closed içindeki madde 3 gereğince $\alpha = \Omega + 2$.
3. $\varphi_3(1)$'dir. $\sigma = \Omega^2$ ve $\gamma = 2$ alın.
:::

::: answer chk:impd-notation

1. Birincisi ve üçüncüsü. $\omega^{\psi(0)}$'ı kural 2 dışarıda bırakır. $\psi(\psi(\Omega) + 1)$'de içteki $\Omega$ argümanı $\psi(\Omega) + 1$'den küçük değildir.
2. Birincisi. $\psi(\omega^{\Omega + 1})$'i $\psi(\Omega \cdot 2) + 1$ üssüyle karşılaştırın. Birinci terimler $\psi$'nin iki değeridir, dolayısıyla $\omega^{\Omega + 1}$'i $\Omega \cdot 2$ ile karşılaştırın. Birincinin ilk terimi daha büyüktür, çünkü $\Omega + 1 > \Omega$'dır.
3. Adım 3'te. Her $\xi < \varepsilon_{\Omega + 1}$ için $C(\xi)$'nin en az $\xi$ olan bir elemanı olmalıdır. O olmadan $\xi'$ bulunmayabilir.
:::

::: answer chk:impd-upper

1. Kural 3'e yalnızca en az $\Omega$ olan yüksekliklerde izin vardır. Yeni $\vartheta(\eta)$ yüksekliği sayılabilirdir.
2. 28 sayısının aşaması 4'tür. Sol taraf $A(I^{< 4}, 28)$'e gerek duyar, dolayısıyla yeni kesme formülü $I^{< 5}(28)$'dir. Sağda beş öncül tutulur: $\gamma = 0, 1, 2, 3, 4$ öncülleri.
3. Böyle bir formül, her $\gamma < \Omega$ için bir öncülü olan kural 2'den gelir. Çökertmeden sonra $\gamma$ numaralı öncülün yüksekliği hâlâ $\gamma$'ya bağlı olabilir. Genel olarak bütün bu yüksekliklerin üstünde sayılabilir bir ordinal yoktur.
:::

::: answer chk:impd-lower

1. $n = 2$. $\varphi_3(0) = \psi(\Omega^2)$'dir ve $\Omega_1 = \Omega \cdot \omega < \Omega^2 < \Omega^{\omega} = \Omega_2$'dir. Üçü de kendi $C$'sindedir, dolayısıyla $\psi$ sıralarını korur.
2. $K(b)$'nin bir $\psi(d)$ elemanını aldığı yerde. O zaman $d < b$, $\psi(d) < \psi(b)$ verir ve boyut üzerindeki hipotez kullanılabilir.
3. $K(\Omega)$ boştur, dolayısıyla $\Omega \in M$'dir. $W$ kümesinde yalnızca $\Omega$'nın altındaki gösterimler vardır.
:::

::: answer chk:impd-pi11

1. $I \subseteq Z$ ve $A(I, x)$'ten $A(Z, x)$'e geçtik. Operatörün monoton olması gereken yer burasıdır.
2. İki durumda da evet. Birincisinde kökü köke gönderin. Tek bir 1 düğümü olan ağaç 1, 0, 1 yoluna, yine kök köke, girer. 0, 0, 1 yolu için önce $0 \le 0$ ile durum 2'yi kullanın. Sonra 0, 1 yolu kendisine girer.
3. Tek tek $N$'ler için ispatlar farklı ispatlardır ve uzarlar. Her $N$ için bir tane olduğunu dışarıdan görürüz. Teori ise bütün $N$'ler için sonlu tek bir ispat gerektirirdi. Aynısı $\mathsf{PA}$'da $\varepsilon_0$'ın altındaki ordinallere kadar $\mathrm{TI}$ için de olur.
:::

::: answer chk:impd-table

1. Ordinali $\psi(\varepsilon_{\Omega + 1})$, $\psi_0(\Omega_\omega)$ ve $\psi_0(\varepsilon_{\Omega_\omega + 1})$ olanlar.
2. Yalnızca $\varepsilon_0$ satırını.
3. Cümle doğrudur ve içinde $X$ yoktur. Demek ki sonlu yükseklikte, sonsuz dallı bir türetimi vardır (@thm:gent-omega-complete) ve onunla yapılan bir kesme daha, yükseklikler için $\varepsilon_0$ sınırını değiştirmez.
:::

::: answer chk:impd-computing

1. $1 = \omega^0$, $\psi(0)$ ve $\Omega$.
2. Terimlerden biri $\psi$'nin bir değeri, öbürü bir kuvvettir. Demek ki $\psi(\Omega)$'yı $\psi(1) + 1$ üssüyle karşılaştırın. Birinci terimler $\psi(\Omega)$ ve $\psi(1)$'dir ve $\Omega > 1$'dir. Demek ki $\psi(\Omega)$ üsten, dolayısıyla kuvvetten de büyüktür.
3. “Eşit” cevabı, aynı sayıda terim ve her terim çifti için “eşit” cevabı gerektirir. Aynı türden iki terim için eşit argümanlar gerekir. $\omega^a$ ve $e$ için $a = e$ gerekirdi ve o zaman $\omega^a$ bir terim değildir. Boyut üzerinde tümevarımla iki ifade aynıdır.
:::

## Alıştırmalar

::: solution exr:impd-three-five
$\Phi(X) = \{ 0 \} \cup \{ n + 3 : n \in X \} \cup \{ n + 5 : n \in X \}$. 8, 9 ve 10 sayıları $I$'dadır, dolayısıyla daha büyük bütün sayılar da öyledir. $I$'da olmayanlar 1, 2, 4 ve 7'dir. Bir sayının aşaması, onu 3'lerin ve 5'lerin toplamı olarak yazmak için gereken en az terim sayısıdır. $15 = 5 + 5 + 5$ için bu 3'tür.
:::

::: solution exr:impd-positive

1. $\forall y \, ( \neg \, y < x \vee P(y) )$ pozitiftir, dolayısıyla operatörü monotondur.
2. $\neg P(x) \vee x = 0$ pozitif değildir. Boş küme bütün sayıların kümesine, $\{ 1 \}$ ise 1'i içermeyen bir kümeye gider. Demek ki operatör monoton değildir.
3. Formül değilleme normal biçimindedir ve pozitif değildir. Parantez içindeki kısım her zaman yanlıştır, dolayısıyla her küme $\{ 1 \}$'e gider. Bu operatör monotondur.
:::

::: solution exr:impd-small-values
@thm:impd-psi-values içindeki birinci satır gereğince $\psi(\varepsilon_0) = \varepsilon_{\varepsilon_0}$'dır. @lem:impd-step içinde $\sigma = \Omega \cdot 2$ ve $\gamma = 1$ ile $\psi(\Omega \cdot 3) = \varphi_2(2)$'dir. $\psi(\Omega^2) = \varphi_3(0)$'dır ve bu, hem $\varepsilon_{\varphi_3(0)}$ hem $\varphi_2(\varphi_3(0))$'dır. Sıradaki epsilon sayısı $\psi(\Omega^2 + 1) = \varepsilon_{\varphi_3(0) + 1}$'dir. $\varphi_2$'nin sıradaki değeri $\psi(\Omega^2 + \Omega) = \varphi_2(\varphi_3(0) + 1)$'dir.
:::

::: solution exr:impd-first-theory
Sıralama $\omega^{\omega^2}$, $\varphi_2(0)$, $\psi(\Omega^{\omega}) = \varphi_{\omega}(0)$, $\psi(\Omega^{\Omega} \cdot 2) = \Gamma_1$, $\psi(\varepsilon_{\Omega + 1})$'dir. Satırlar sırasıyla şunlardır: $\varepsilon_0$ satırı, sonraki ikisi için $\Gamma_0$ satırı, $\Gamma_1$ için $\psi(\varepsilon_{\Omega + 1})$ satırı ve sonuncusu için $\psi_0(\Omega_{\omega})$ satırı.
:::

::: solution exr:impd-intersection
$S$ kapalıdır, dolayısıyla kapalı bir küme vardır. $X$ kapalı olsun. $I \subseteq X$'ten $\Phi(I) \subseteq \Phi(X) \subseteq X$ elde ederiz. Bu, her kapalı $X$ için geçerlidir, dolayısıyla $\Phi(I) \subseteq I$ olur. O zaman $\Phi(\Phi(I)) \subseteq \Phi(I)$'dır, dolayısıyla $\Phi(I)$ kapalıdır ve $I \subseteq \Phi(I)$ olur.
:::

::: solution exr:impd-no-fixed-point
$\Phi(X)$, $\neg P(x)$ formülüyle, $X$'te olmayan bütün sayıların kümesi olsun. Hiçbir küme tümleyenine eşit değildir. $I^{< 0}$ boştur, $I^0$ ise bütün sayıların kümesidir. Demek ki her $\alpha \ge 1$ için $I^{< \alpha}$ bütün sayıların kümesidir ve bu $\alpha$'lar için $I^{\alpha}$ boştur. Birleşim artık büyümez, ama yalnızca kapalıdır ve bir sabit nokta değildir.
:::

::: solution exr:impd-countable
$\alpha$, $I^{\alpha} = I^{< \alpha}$ olan en küçük ordinal olsun. Her $\beta < \alpha$ için $I^{\beta} \setminus I^{< \beta}$ kümesi boş değildir. $n_{\beta}$ onun en küçük sayısı olsun. $n_{\beta}$ sayısının aşaması $\beta$'dır, dolayısıyla farklı $\beta$'ların $n_{\beta}$'ları farklıdır. Demek ki $\alpha$'dan doğal sayılara birebir bir fonksiyon vardır.
:::

::: solution exr:impd-accessible
$I$ erişilebilir kısım olsun. $\Phi(I) = I$ olduğundan, ancak ve ancak bütün $y \sqsubset x$'ler $I$'daysa $x \in I$ geçerlidir.

1. $x \notin I$ ise $I$'da olmayan bir $x_1 \sqsubset x$, $I$'da olmayan bir $x_2 \sqsubset x_1$ vardır ve bu böyle sürer. Dizi, seçim aksiyomunu diziler için olan zayıf biçimiyle kullanır. Öbür yön için $X$, böyle bir dizisi olmayan bütün $x$'lerin kümesi olsun. Bütün $y \sqsubset x$'ler $X$'teyse $x$ de $X$'tedir, çünkü $x$'ten başlayan bir dizi $x_1$'den başlayan bir dizi verir. Demek ki $X$ kapalıdır ve $I \subseteq X$ olur.
2. $x \in I$ ve $y \sqsubset x$ ise $y \in I$ olur. $I$'nın, en küçük elemanı olmayan boş olmayan bir alt kümesi, madde 1'e aykırı olarak, sonsuz azalan bir dizi verirdi. Demek ki $I$ iyi sıralıdır. $x$'in aşaması, bütün $y \sqsubset x$'lerin aşamalarının üstündeki en küçük ordinaldir. Tümevarımla bu, bütün $y \sqsubset x$'lerin kümesinin sıra tipidir.
:::

::: solution exr:impd-epsilon-values
$\beta$, $\psi(\beta) \ge \eta$ olan en küçük ordinal olsun. O zaman $\beta \le \alpha$'dır. $\beta = 0$ ise $\psi(\beta) = \varepsilon_0 \le \eta$'dır. $\beta$ bir limitse $\psi(\beta)$, $\eta$'nın altındaki değerlerin supremumudur. $\beta = \beta_0 + 1$ ise $\psi(\beta_0) < \eta$'dır ve $\psi(\beta)$, $\psi(\beta_0)$'dan sonraki epsilon sayısıdır. Bütün durumlarda $\psi(\beta) \le \eta$ olur. Demek ki $\psi$'nin değerleri, en büyük değer olan Bachmann-Howard ordinaline kadar, epsilon sayılarıdır.
:::

::: solution exr:impd-psi-omega-plus
@lem:impd-closed içindeki madde 1 gereğince $\Omega + \alpha$, ancak ve ancak $\alpha < \psi(\Omega + \alpha)$ ise $C(\Omega + \alpha)$'dadır. $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ için iki taraf da $\kappa$'dır. Limitlerde iki taraf da süreklidir.

İddia $\alpha < \varphi_2(1)$ için geçerli olsun. Lemmanın 3. maddesi gereğince $\alpha < \varepsilon_{\kappa + \alpha}$ olduğunu göstermeliyiz. Değilse $\alpha \le \kappa + \alpha \le \varepsilon_{\kappa + \alpha} \le \alpha$ olur. Demek ki $\alpha = \kappa + \alpha = \varepsilon_{\alpha}$'dır ve $\alpha$, $\varphi_2$'nin bir değeridir. $\kappa$ değildir, çünkü $\kappa + \kappa > \kappa$'dır. Demek ki $\alpha \ge \varphi_2(1)$ olur, çelişki.
:::

::: solution exr:impd-without-condition
$\xi < \alpha$ ise $C'(\xi) \subseteq C'(\alpha)$ ve $\psi'(\xi) \in C'(\alpha)$ olur. Demek ki $\psi'(\xi) \le \psi'(\alpha)$'dır ve ikisi eşit değildir. Dolayısıyla $\psi'$ kesin artandır ve @ex:tfr-increasing içindeki gibi bütün $\alpha$ için $\alpha \le \psi'(\alpha)$'dır. Demek ki $\psi'(\Omega) \ge \Omega$'dır. $\Omega \in C'(\Omega)$ olduğundan $\Omega$'dan büyüktür.

Geçersiz olan argüman “$C(\alpha)$ sayılabilirdir” argümanıdır. Bir tarif artık, $\xi$'nin tarifi olmasa bile, her $\xi < \Omega$ için $\psi'(\xi)$'yi kullanabilir. Demek ki sayılamaz çoklukta tarif vardır.
:::

::: solution exr:impd-psi-multiples
$\delta = 1$ ile @eq:impd-base-omega gereğince $\sigma = \Omega \cdot (1 + \alpha)$, ancak ve ancak $1 + \alpha < \psi(\sigma)$ ise $C(\sigma)$'dadır. $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ için iddia $\psi(\Omega) = \varphi_2(0)$'dır ve limitlerde iki taraf da süreklidir. $\alpha < \varphi_3(0)$ için geçerli olsun. $\varphi_2(\alpha) = \alpha$ olan ordinaller $\varphi_3$'ün değerleridir, dolayısıyla $\alpha < \varphi_2(\alpha)$ ve ayrıca $1 + \alpha < \varphi_2(\alpha) = \psi(\sigma)$ olur. $\gamma = 1$ ile @lem:impd-step gereğince $\psi(\sigma + \Omega)$, $\varphi_2$'nin sıradaki değeridir ve bu, $\varphi_2(\alpha + 1)$'dir.

$\alpha = \varphi_3(0)$'da değer $\varphi_3(0)$'dır ve bu, aynı zamanda $\psi(\Omega^2)$'dir. Demek ki daha büyük bütün $\alpha < \Omega$ için $\psi(\Omega \cdot (1 + \alpha)) = \varphi_3(0)$'dır.
:::

::: solution exr:impd-sums-alone
$c \ge 1$ ve $\zeta \le \Omega$ olmak üzere $\zeta = \omega^c$ olsun. $\Omega$'yı ve $\zeta$'nın altındaki bütün ordinalleri içeren ve toplamlar altında kapalı olan en küçük küme şimdi şudur:
$$ D_{\zeta} = \{ \Omega \cdot n + x : n < \omega, \; x < \zeta \} . $$
@lem:impd-closed içindeki gibi, $\chi(\alpha)$'nın, $D_{\zeta}$'daki bütün $\nu < \alpha$ için $\chi(\nu) < \zeta$ olan böyle en küçük $\zeta$ olduğunu görürüz. İspat, “epsilon sayısı” yerine “$\omega$'nın kuvveti” ile, aynıdır. $\alpha < \chi(\alpha)$ ya da $\alpha = \Omega$ ise $\chi(\alpha + 1)$, $\omega$'nın sıradaki kuvvetidir. Limitlerde $\chi$ süreklidir.

Demek ki $\chi(0) = \omega$'dır. $\alpha < \varepsilon_0$ için $\alpha < \omega^{1 + \alpha}$'dır ve tümevarım $\chi(\alpha) = \omega^{1 + \alpha}$ ve $\chi(\varepsilon_0) = \varepsilon_0$ verir. $\varepsilon_0 \le \alpha \le \Omega$ için $D_{\varepsilon_0}$'daki bütün $\nu < \alpha$'lar $\varepsilon_0$'ın altındadır, dolayısıyla $\chi(\alpha) = \varepsilon_0$'dır. $\omega$'nın sıradaki kuvveti $\chi(\Omega + 1) = \omega^{\varepsilon_0 + 1} = \varepsilon_0 \cdot \omega$'dır.
:::

::: solution exr:impd-open-game
Bir konum, hamle sırasının kimde olduğunu da söyler. $\Phi(X)$'te $G$'nin konumları, Ayşe'nin $X$'in içine bir hamlesinin olduğu konumlar ve hamle sırası Eren'de olup onun bütün hamlelerinin $X$'in içine götürdüğü konumlar olsun. Bu operatör monotondur. $I$, tanımladığı küme olsun.

*$p \in I$'dan Ayşe kazanır.* $p \notin G$'nin aşaması $\alpha$ ise Ayşe aşaması daha küçük olan bir konuma hamle yapabilir ya da Eren'in bütün hamleleri böyle bir konuma götürür. Ayşe her zaman böyle hamle yapar. Aşamalar azalır, dolayısıyla oyun $G$'ye ulaşır.

*$p \notin I$'dan Eren kazanır.* $p \notin \Phi(I)$ olduğundan konum $G$'de değildir, Ayşe'nin hiçbir hamlesi $I$'nın içine götürmez ve Eren'in $I$'nın içine götürmeyen bir hamlesi vardır. Eren onu yapar. Demek ki oyun $I$'nın dışında kalır ve $G$'ye hiç ulaşmaz.
:::

::: solution exr:impd-consistency
@def:onot-code içindeki kodlar, $\Omega$ ve $\psi$ içermeyen gösterimlerdir ve sıralamaları aynıdır. Gösterimlerin sıralamasında bunlar $\psi(0)$'ın altındakilerdir. Demek ki $t = \psi(0)$ ile @thm:impd-lower, dilinin her $F$ formülü için $\mathsf{ID}_1$ içinde $\mathrm{TI}(\varepsilon_0, F)$'yi verir.

$\mathsf{ID}_1$, $\mathsf{PA}$'yı içerir, dolayısıyla $\mathsf{PRA}$'nın fonksiyon işaretlerini tanımlayabilir ve denklemlerini ispatlayabilir. @lem:onot-ti-descent gereğince @thm:gent-consistency içindeki $d$ fonksiyonu için iniş ilkesini, bu teorem gereğince de $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar.

Biçimselleştirilmesi gereken şey, $0 = 1$'in bir ispatı olduğu sürece $d$'nin azaldığının $\mathsf{PRA}$ içindeki ispatıdır. Bu, Bölüm 4'te, sonlu ifadeler olan, sonsuz dallı türetimlerin adlarıyla yapılmıştı. Kodların gösterimlere çevrilmesi de ilkel özyinelemelidir. Sonsuz dallı bir türetim ya da sayılamaz bir ordinal gerekmez.
:::

::: solution exr:impd-gammas

1. @exr:pdic-gamma-normal gereğince $\eta \mapsto \varphi_{\eta}(0)$ normaldir. Sabit noktalarının bir sınırı yoktur ve sabit noktaların bir limiti de bir sabit noktadır. Demek ki bunların listesi de normal bir fonksiyondur. Dolayısıyla bütün $\alpha$ için $\alpha \le \Gamma_{\alpha}$'dır ve $\alpha < \kappa$ için ikisi farklıdır.
2. Normal biçimde $\beta = \omega^{b_1} + \dots + \omega^{b_k}$ olsun. $\Omega^{\Omega} = \omega^{\Omega^2}$ ve $\Omega^2 = \omega^{\Omega \cdot 2}$'dir. Demek ki $\Omega^{\Omega} \cdot \beta$, $\omega^{\Omega^2 + b_i}$ kuvvetlerinin toplamıdır. $D_{\zeta}$ kümesi $\Omega^2$'yi içerir. @lem:impd-closed içindeki madde 1 gereğince toplam, ancak ve ancak bütün $b_i$'ler $\zeta$'nın altındaysa, yani $\beta < \zeta$ ise $D_{\zeta}$'dadır.
3. $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ için bu, @thm:impd-psi-values teoremidir ve limitlerde iki taraf da süreklidir. İddia $\alpha < \kappa$ için geçerli olsun ve $\sigma = \Omega^{\Omega} \cdot (1 + \alpha)$ olsun. Madde 1 gereğince $1 + \alpha < \Gamma_{\alpha} = \psi(\sigma)$'dır, dolayısıyla madde 2 gereğince $\sigma \in C(\sigma)$ olur. Lemma, $\psi(\sigma + \Omega^{\Omega})$'nın $E_{\Omega}$'nın $\Gamma_{\alpha}$'dan sonraki elemanı olduğunu söyler. Bu, $\Gamma_{\alpha + 1}$'dir. $\alpha = \kappa$ için $\psi(\Omega^{\Omega} \cdot \kappa) = \kappa$ elde ederiz.
4. $\beta < \Omega$ ve $\rho < \Omega^{\Omega}$ olmak üzere $\nu = \Omega^{\Omega} \cdot \beta + \rho$ yazın. $\beta = 0$ ise $\psi(\nu) \le \Gamma_0 < \kappa$ olur. Değilse toplamın birinci parçası $D_{\kappa}$'dadır, dolayısıyla $\beta < \kappa$'dır. Demek ki $\psi(\nu) \le \psi(\Omega^{\Omega} \cdot (1 + \beta + 1)) = \Gamma_{\beta + 1} < \kappa$ olur. Dolayısıyla $\kappa$, $\Omega^{\Omega + 1}$ için @eq:impd-psi-least koşulunu sağlar ve $\psi(\Omega^{\Omega + 1}) \le \kappa$'dır. Madde 3 gereğince en az $\kappa$'dır.
5. $\alpha \mapsto \Gamma_{\alpha}$'nın sıradaki $\kappa'$ sabit noktasıdır. $\sigma = \Omega^{\Omega + 1}$ olsun. Madde 3'teki gibi, bütün $\alpha \le \kappa'$ için $\psi(\sigma + \Omega^{\Omega} \cdot \alpha) = \Gamma_{\kappa + \alpha}$'dır. Adımda, $\alpha < \kappa'$ için $\alpha < \Gamma_{\kappa + \alpha}$ gerekir. Bu geçerli değilse $\alpha = \kappa + \alpha = \Gamma_{\alpha}$ olur. Demek ki $\alpha$ bir sabit noktadır ve $\kappa$ değildir, çünkü $\kappa + \kappa > \kappa$'dır. $\alpha = \kappa'$ için değer $\Gamma_{\kappa'} = \kappa'$'dür. Üst sınır, $\nu = \sigma + \Omega^{\Omega} \cdot \beta + \rho$ ile, madde 4'teki gibidir.
:::

::: solution exr:impd-list
Bunlar 13 tanedir:
$$ \begin{gathered} \Omega + 2, \; \Omega + \omega, \; \Omega + \psi(0) + 1, \; \Omega + \psi(0) \cdot 2, \; \Omega + \psi(1), \; \Omega + \psi(\psi(0)), \; \Omega + \psi(\Omega), \\ \Omega \cdot 2 + 1, \; \Omega \cdot 2 + \psi(0), \; \Omega \cdot 3, \; \omega^{\Omega + 1}, \; \omega^{\Omega + \psi(0)}, \; \omega^{\Omega \cdot 2} . \end{gathered} $$
$M_n$, boyutu $n$ olan en büyük gösterim olsun. Program $M_1 = \Omega$, $M_2 = \Omega \cdot 2$ ve sonra $M_{n + 1} = \omega^{M_n}$ bulur. $\Omega$'nın altındaki en büyüğü, 1 boyutu için $\psi(0)$, $n + 1$ boyutu için $\psi(M_n)$'dir.

Nedeni şudur. $n \ge 2$ olsun. Boyutu $n + 1$ olan bir terimin argümanının boyutu $n$'dir, dolayısıyla terim en çok $\omega^{M_n}$'dir. Birden çok terimli bir toplamın terimlerinin hepsi daha küçük boyutludur. En çok $M_n < \omega^{M_n}$'dirler, dolayısıyla toplam $\omega$'nın bu kuvvetinin altındadır. $\Omega$'nın altında argüman aynıdır: $\psi(M_n)$ bir epsilon sayısıdır ve $\psi(M_{n - 1})$'den büyüktür. $K(M_n) = \emptyset$ olduğundan bir gösterimdir.

$\Gamma_0 = \psi(\Omega^{\Omega})$'dır ve $\Omega^{\Omega} = \omega^{\Omega^2} = \omega^{\omega^{\Omega \cdot 2}} = M_4$'tür. Demek ki $\Gamma_0$'ın boyutu 5'tir ve bu boyuttaki en büyük sayılabilir gösterimdir.
:::

::: solution exr:impd-lean-least
$I$ kümesi her kapalı kümenin içindedir. Gerisi @exr:impd-intersection alıştırmasıdır.

```lean
import Mathlib

example (Φ : Set ℕ → Set ℕ) (hΦ : Monotone Φ) :
    let I : Set ℕ := {n | ∀ X, Φ X ⊆ X → n ∈ X}
    Φ I = I ∧ ∀ F : Set ℕ, Φ F ⊆ F → I ⊆ F := by
  intro I
  have least : ∀ F : Set ℕ, Φ F ⊆ F → I ⊆ F :=
    fun F hF n hn => hn F hF
  have closed : Φ I ⊆ I :=
    fun n hn X hX => hX (hΦ (least X hX) hn)
  exact ⟨closed.antisymm (least _ (hΦ closed)), least⟩
```
:::
