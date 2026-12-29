---
title: "Ağırlıklara yaklaşım ve Siu teoremi"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/07-otex-siu.md
source_hash: "8083bad8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çoklu alt harmonik bir fonksiyon, değerinin $-\infty$ olduğu noktaların yakınında karmaşık olabilir. Genişletme teoremi onu, holomorf fonksiyonlardan gelen bir Bergman çekirdeğinin logaritmasıyla karşılaştırır.

## Çekirdeklerle yaklaşım

Bir $\varphi$ ağırlığı ve $m \ge 1$ için $K_{m \varphi}$, @prop:berg-weight içindeki $A^2(\Omega, m \varphi)$ uzayının yeniden üreten çekirdeği olsun.

::: theorem thm:otex-demailly (Demailly yaklaşım teoremi) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$, bütün $z, w \in \Omega$ için $\lvert z - w \rvert \le R$ olan, sınırlı ve sözde dışbükey bir küme olsun. $\varphi \in \operatorname{PSH}(\Omega)$ olsun ve her bileşen üzerinde $\varphi \not\equiv -\infty$ olsun. $m = 1, 2, \ldots$ için şunu alalım:
$$ \varphi_m(z) = \frac1m \log K_{m \varphi}(z, z) . $$ {#eq:otex-phi-m}
O zaman $\varphi_m \in \operatorname{PSH}(\Omega)$'dır ve $B(z, r) \subseteq \Omega$ olan bütün $z \in \Omega$ ve $r > 0$ için şu geçerlidir:
$$ \varphi(z) - \frac{n}{m} \log(\pi R^2) \le \varphi_m(z) \le \sup_{B(z, r)} \varphi + \frac1m \log \frac{n!}{\pi^n r^{2n}} . $$ {#eq:otex-demailly}
Demek ki her noktada $\varphi_m \to \varphi$'dir.
:::

::: proof
*Alt sınır.* $\varphi(z) = -\infty$ ise ispatlanacak bir şey yoktur. Değilse, $m \varphi$ ağırlığı için @cor:otex-point, $F(z) = 1$ ve $\lVert F \rVert_{m\varphi}^2 \le (\pi R^2)^n e^{-m \varphi(z)}$ olan bir $F$ verir. Demek ki $K_{m\varphi}(z, z) \ge (\pi R^2)^{-n} e^{m \varphi(z)}$'dir. Özel olarak her bileşen üzerinde $\varphi_m \not\equiv -\infty$'dur. O hâlde @prop:berg-weight önermesinin 4. maddesi gereğince $\varphi_m$ çoklu alt harmoniktir.

*Üst sınır.* $f \in A^2(\Omega, m \varphi)$'nin normu en çok 1 olsun ve $M = \sup_{B(z, r)} \varphi$ olsun. $B(z, r)$ yuvarının ölçüsü $\pi^n r^{2n} / n!$'dir. @prop:hsev-mean ve Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lvert f(z) \rvert^2 \le \frac{n!}{\pi^n r^{2n}} \int_{B(z, r)} \lvert f \rvert^2 \, d\lambda \le \frac{n!}{\pi^n r^{2n}} \, e^{m M} \int_\Omega \lvert f \rvert^2 e^{-m \varphi} \, d\lambda . $$
$f$ üzerinden supremum $K_{m\varphi}(z, z)$'dir.

*Limit.* @eq:otex-demailly gereğince $m \to \infty$ için $\varphi_m(z)$'nin limit değerleri $\varphi(z)$ ile $\sup_{B(z, r)} \varphi$ arasındadır. $\varphi$ üstten yarı sürekli olduğundan bu supremum $r \to 0$ için $\varphi(z)$'ye yaklaşır.
:::

Bu, **Demailly yaklaşım teoremi**dir (Demailly's approximation). @thm:berg-kernel teoreminin 3. maddesi gereğince, holomorf $e_j$ fonksiyonlarıyla, $\varphi_m = \frac1m \log \sum_j \lvert e_j \rvert^2$'dir. @fig:otex-approximation bir örnek gösteriyor.

::: figure fig:otex-approximation {fig=n15-otex-approximation width=0.8}
$\Delta$ üzerinde $\varphi(z) = \log \lvert z \rvert$ fonksiyonu ve $m = 1$ ile $m = 4$ için $\varphi_m$ fonksiyonları, $\lvert z \rvert$'ye karşı.
:::

::: example ex:otex-phi-m (Bir logaritma)
$c > 0$ ile $\Delta$ üzerinde $\varphi = c \log \lvert z \rvert$ olsun. $z^k$ kuvvetleri $A^2(\Delta, m \varphi)$'de ortogonaldir ve şu geçerlidir:
$$ \lVert z^k \rVert^2 = 2 \pi \int_0^1 \varrho^{2k - mc + 1} \, d\varrho = \frac{\pi}{k + 1 - mc/2} \qquad \text{eğer } k > \frac{mc}{2} - 1 . $$
Aksi hâlde integral sonsuzdur. Böyle en küçük $k \ge 0$, $\lfloor mc/2 \rfloor$'dir. Demek ki şu geçerlidir:
$$ K_{m\varphi}(z, z) = \frac1\pi \sum_{k \ge \lfloor mc/2 \rfloor} \Bigl( k + 1 - \frac{mc}{2} \Bigr) \lvert z \rvert^{2k} . $$ {#eq:otex-log-kernel}
0 yakınında $\varphi_m$ fonksiyonu, sınırlı bir terim farkıyla, $\frac2m \lfloor mc/2 \rfloor \log \lvert z \rvert$'dir. Çarpanın $c$'den farkı $2/m$'den küçüktür.
:::

## Lelong sayıları

$\varphi$, $\overline{B}(x, r_0) \subset \mathbb{C}^n$ yakınında çoklu alt harmonik olsun ve $x$ yakınında özdeş olarak $-\infty$ olmasın. $0 < r \le r_0$ için $S(r) = \max_{\lvert z - x \rvert \le r} \varphi(z)$ alalım.

::: lemma lem:otex-lelong (Bir noktada büyüme) {lean="none: not in Mathlib"}
1. $S$, $\log r$'nin azalmayan ve dışbükey bir fonksiyonudur. $\nu = \lim_{r \to 0} S(r) / \log r$ limiti vardır ve $0 \le \nu < \infty$'dur.
2. $0 < \lvert z - x \rvert \le r_0$ için $\varphi(z) \le S(r_0) + \nu \log \frac{\lvert z - x \rvert}{r_0}$'dır.
:::

::: proof
*Madde 1.* $0 < r_1 < r_2 \le r_0$ olsun ve $A + B \log r$, $r_j$'de $S(r_j)$ değerlerini alan fonksiyon olsun. Burada $B \ge 0$'dır. $\lvert w \rvert = 1$ olsun. $\varphi(x + \tau w) - A - B \log \lvert \tau \rvert$ fonksiyonu $r_1 < \lvert \tau \rvert < r_2$ için alt harmoniktir ya da sabit $-\infty$'dur ve iki çember üzerindeki üst limitleri en çok 0'dır. Maksimum ilkesi gereğince en çok 0'dır. Demek ki $r_1 \le r \le r_2$ için $S(r) \le A + B \log r$'dir ve bu, dışbükeyliktir. Şu oran
$$ \frac{S(r_0) - S(r)}{\log r_0 - \log r} $$
$\ge 0$'dır ve $r$ azalırken artmaz. Demek ki $r \to 0$ için bir $\nu$ limiti vardır ve $S(r) / \log r$'nin limiti de aynıdır.

*Madde 2.* Oran her $r$ için en az $\nu$'dür. $r = \lvert z - x \rvert$ alın ve $\varphi(z) \le S(r)$'yi kullanın.
:::

::: definition def:otex-lelong (Lelong sayısı) {lean="none: not in Mathlib"}
$\varphi$'nin $x$'teki **Lelong sayısı** (Lelong number) şudur:
$$ \nu(\varphi, x) = \lim_{r \to 0} \frac{1}{\log r} \max_{\lvert z - x \rvert \le r} \varphi(z) . $$ {#eq:otex-lelong}
:::

Bu, $x$ yakınında bir $C$ ile $\varphi(z) \le \nu \log \lvert z - x \rvert + C$'nin geçerli olduğu en büyük $\nu$ sayısıdır. $\varphi(x) > -\infty$ ise 0'dır. 0'da $- \sqrt{- \log \lvert z \rvert}$ için de, oradaki değer $-\infty$ olduğu hâlde, 0'dır.

::: example ex:otex-lelong (Holomorf fonksiyonlar)
$f \not\equiv 0$, $x$ yakınında holomorf olsun ve $k = \operatorname{ord}_x f$, $x$'teki Taylor serisinde görülen en küçük derece olsun. O zaman $\max_{\lvert z - x \rvert \le r} \lvert f \rvert$, küçük $r$ ve bir $c > 0$ için $c r^k$ ile $C r^k$ arasındadır. Demek ki $\nu(\log \lvert f \rvert, x) = k$'dir. $f = z^2 - w^3$ için 0'da bu 2'dir. @fig:otex-lelong içinde $S$'nin $r \to 0$ için eğimi Lelong sayısıdır.
:::

::: figure fig:otex-lelong {fig=n15-otex-lelong width=0.8}
$\mathbb{C}^2$ üzerindeki üç fonksiyon için 0 noktasında $\log r$'ye karşı $S(r)$ maksimumu: $\log(\lvert z \rvert^2 + \lvert w \rvert^4)$, $\log \lvert z^2 - w^3 \rvert$ ve $\log \lvert z + 0.1 \rvert$. İlk ikisi $r \le 1$ için aynıdır. Sol uçtaki eğimler 2, 2 ve 0'dır.
:::

::: proposition prop:otex-lelong (Yaklaşımların Lelong sayıları) {lean="none: not in Mathlib"}
@thm:otex-demailly içindeki durumda, bütün $x \in \Omega$ ve $m \ge 1$ için şunlar geçerlidir:
$$ \nu(\varphi, x) - \frac{2n}{m} \le \nu(\varphi_m, x) \le \nu(\varphi, x) , \qquad \nu(\varphi_m, x) = \frac2m \, \min \{ \operatorname{ord}_x f : f \in A^2(\Omega, m \varphi) \} . $$ {#eq:otex-lelong-m}
Burada $x$ yakınında $f = 0$ ise $\operatorname{ord}_x f = \infty$'dur.
:::

::: proof
*İki eşitsizlik.* $C$, $\frac{n}{m} \log(\pi R^2)$ sabiti olsun. $\varphi_m \ge \varphi - C$'den $S_{\varphi_m}(r) \ge S_\varphi(r) - C$ elde ederiz. $\log r < 0$'a bölüyoruz ve $r \to 0$ için bu, $\nu(\varphi_m, x) \le \nu(\varphi, x)$ verir. $\lvert z - x \rvert \le r$ için $B(z, r) \subseteq B(x, 2r)$'dir. Demek ki küçük $r$ için @eq:otex-demailly eşitsizliğinin sağ tarafı şunu verir:
$$ S_{\varphi_m}(r) \le S_\varphi(2r) + \frac1m \log \frac{n!}{\pi^n} - \frac{2n}{m} \log r . $$
Yine $\log r < 0$'a bölüyor ve $r \to 0$ alıyoruz.

*Formül.* $k$, sağdaki minimum olsun. $x$'in bileşeni üzerinde $\varphi_m \not\equiv -\infty$ olduğundan sonludur. $\overline{B}(x, s) \subset \Omega$ olsun. @prop:berg-weight önermesinin 1. maddesi gereğince $A^2(\Omega, m\varphi)$'nin birim yuvarındaki bütün $f$'ler, ortak bir $C'$ ile, $\overline{B}(x, s)$ üzerinde $\lvert f \rvert \le C'$'yü sağlar. $\lvert w \rvert = 1$ için $\tau^{-k} f(x + \tau w)$ fonksiyonu $\lvert \tau \rvert < s$ için holomorftur, dolayısıyla maksimum ilkesi gereğince şu geçerlidir:
$$ \lvert f(z) \rvert \le C' \Bigl( \frac{\lvert z - x \rvert}{s} \Bigr)^k \qquad \text{şu küme üzerinde: } B(x, s) . $$
O hâlde $\varphi_m(z) \le \frac{2k}{m} \log \lvert z - x \rvert + C''$ ve $\nu(\varphi_m, x) \ge 2k/m$'dir. $f$'nin mertebesi $k$ ve normu 1 ise $\varphi_m \ge \frac1m \log \lvert f \rvert^2$'dir. Demek ki @ex:otex-lelong gereğince $\nu(\varphi_m, x) \le 2k/m$'dir.
:::

## Siu teoremi

::: theorem thm:otex-siu (Siu yarı süreklilik teoremi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve $\varphi \in \operatorname{PSH}(\Omega)$ için her bileşen üzerinde $\varphi \not\equiv -\infty$ olsun. Her $c > 0$ için şu küme
$$ E_c(\varphi) = \{ x \in \Omega : \nu(\varphi, x) \ge c \} $$
$\Omega$'da analitik bir kümedir.
:::

::: proof
@def:aset-analytic gereğince $\overline{B} \subset \Omega$ olan bir $B$ yuvarına bakmak yeterlidir. $x$'teki Lelong sayısı yalnızca $\varphi$'nin $x$ yakınındaki değerlerine bağlıdır. Demek ki @prop:otex-lelong önermesini $B$ üzerinde uygulayabiliriz. Önerme şunu verir:
$$ E_c(\varphi) \cap B = \bigcap_{m = 1}^\infty \Bigl\{ x \in B : \nu(\varphi_m, x) \ge c - \frac{2n}{m} \Bigr\} . $$ {#eq:otex-siu-sets}
Gerçekten, “$\subseteq$”, @eq:otex-lelong-m içindeki sol eşitsizliktir. $x$ sağdaki bütün kümelerdeyse bütün $m$'ler için $\nu(\varphi, x) \ge \nu(\varphi_m, x) \ge c - \frac{2n}{m}$'dir, dolayısıyla $\nu(\varphi, x) \ge c$'dir.

@eq:otex-lelong-m içindeki formül gereğince $m$ için olan koşul, bütün $f \in A^2(B, m\varphi)$ için $\operatorname{ord}_x f \ge \frac{mc}{2} - n$ olduğunu söyler. Demek ki $x$, $\lvert \alpha \rvert < \frac{mc}{2} - n$ ve $f \in A^2(B, m \varphi)$ olan bütün $\partial^\alpha f$ türevlerinin ortak bir sıfırıdır. O hâlde $E_c(\varphi) \cap B$, $B$ üzerindeki bir holomorf fonksiyonlar ailesinin ortak sıfırlarının kümesidir. @cor:wprp-families gereğince her noktanın yakınında, ailenin sonlu sayıda elemanının ortak sıfırları bütün aileninkilerle aynıdır.
:::

Bu, **Siu yarı süreklilik teoremi**dir (Siu's semicontinuity theorem). Siu onu 1974'te başka yöntemlerle ispatladı [@siu1974]. $\{ \varphi = -\infty \}$ kümesinin kendisi, şimdi göreceğimiz gibi, analitik olmayabilir.

::: example ex:otex-dense (Yoğun bir kutup kümesi)
$(a_j)$, $\Delta$'da farklı noktalardan oluşan yoğun bir dizi ve $\varphi(z) = \sum_{j=1}^\infty 2^{-j} \log \frac{\lvert z - a_j \rvert}{2}$ olsun. Bütün terimler negatiftir ve toplamın $\Delta$ üzerindeki integrali sonludur. Demek ki $\varphi$ alt harmoniktir ve her $a_j$'de $-\infty$'dur, ama özdeş olarak $-\infty$ değildir. $\Delta$'da bütün $a_j$'leri içeren analitik bir küme $\Delta$'nın kendisidir. @thm:otex-siu gereğince $E_c(\varphi)$ kümesinin, her $c > 0$ için, $\Delta$'da hiçbir yığılma noktası yoktur.
:::

::: check chk:otex-siu
1. $\Delta$ üzerinde $\varphi = \log \lvert z \rvert$ ve $m = 1, 2, 3, 4$ için $\nu(\varphi_m, 0)$'ı hesaplayın.
2. $E_0(\varphi)$ nedir? $\nu(\varphi, x) > 0$ olan bütün $x$'lerin kümesi her zaman analitik midir?
3. @thm:otex-siu teoreminin ispatı, @eq:otex-demailly içindeki sabitlerin $m$'ye bölünmüş olduğunu nerede kullanır?
:::
