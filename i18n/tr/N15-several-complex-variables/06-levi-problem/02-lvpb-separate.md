---
title: "Ayıran bir fonksiyon"
source: content/N15-several-complex-variables/06-levi-problem/02-lvpb-separate.md
source_hash: "998b3e1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sözde dışbükey bir bölgenin holomorf dışbükey olduğunu göstermek istiyoruz. Demek ki $K$'nin örtüsünün dışındaki bir $a$ noktası için, $\mathcal{O}(\Omega)$'da, $a$'da büyük, $K$ üzerinde küçük olan bir fonksiyona ihtiyacımız var. Elimizde olan gerçek bir fonksiyondur: @cor:plsh-hull gereğince $p(a) > 0$ ve $K$ üzerinde $p < 0$ olan pürüzsüz, çoklu alt harmonik bir $p$ vardır. $p$'yi ağırlığa koyuyoruz.

@fig:lvpb-separate fikri, $a$'dan geçen bir doğru üzerinde gösteriyor. $\chi$ fonksiyonu $a$ yakınında 1'dir ve hatası $p$'nin büyük olduğu yerdedir. Ağırlık $p$'nin büyük bir katıysa hata, ağırlıklı normda küçüktür. $u$ düzeltmesi de öyledir. $K$ üzerinde ağırlık büyük değildir ve orada $u$ alışılmış anlamda küçüktür. $a$'daki kutup $u(a) = 0$ olmasını zorunlu kılar.

::: figure fig:lvpb-separate {fig=n15-lvpb-separate width=0.95 panels=2}
$\Omega = \mathbb{C}$, $K = \overline\Delta$, $a = 2$ ve $p = \lvert z \rvert^2 - 1.2$ için gerçek eksen. Solda: $c = p(a)/2$ ve $c/2$ düzeyleriyle $p$ ve onun altında $\chi$ kesme fonksiyonu. Türevi yalnızca, $p > c$ olan boyalı parçalarda 0'dan farklıdır. Sağda: $t = 1$ ve $t = 3$ için $t \max(p - c/2, 0) + 2 \log \lvert z - a \rvert$ ağırlığı. $K$ üzerinde iki ağırlık aynıdır.
:::

::: lemma lem:lvpb-separate (Ayırma) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey, $K \subset \Omega$ kompakt, $a \in \Omega \setminus \hat K_\Omega^{\mathrm{psh}}$ ve $\varepsilon > 0$ olsun. O zaman şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ vardır:
$$ F(a) = 1 \qquad \text{ve} \qquad \lvert F(z) \rvert \le \varepsilon \quad \text{şu noktalar için: } z \in K . $$ {#eq:lvpb-separate}
:::

::: proof
$K = \emptyset$ için $F = 1$ alın. Şimdi $K \ne \emptyset$ olsun. Önce $K$ ve $a$'dan $p$, $c$ ve $\chi$'yi, sonra $t$ parametreli bir ağırlığı seçiyor, sonunda da $t$'yi büyük alıyoruz.

**Adım 1: kesme fonksiyonu.** $p$, @cor:plsh-hull sonucundaki fonksiyon olsun: $\Omega$ üzerinde pürüzsüz ve çoklu alt harmoniktir, $K$ üzerinde $p < 0$ ve $p(a) > 0$'dır. $c = p(a)/2$ olsun. $\{ p > c \}$ kümesi açıktır ve $a$'yı içerir. Demek ki desteği $\{ p > c \}$'nin içinde olan ve $a$'nın bir komşuluğunda $\chi = 1$ olan bir $\chi \in C^\infty_c(\Omega)$ vardır. $f = \bar\partial \chi$ olsun. Bu form pürüzsüzdür ve $\bar\partial f = 0$'dır. $S$ desteği kompakttır, $\{ p > c \}$'nin içindedir ve $a$'yı içermez.

**Adım 2: ağırlık.** $t > 0$ için şu tanımı yapalım:
$$ \varphi_t(z) = t \max\bigl( p(z) - \tfrac c2, 0 \bigr) + 2n \log \lvert z - a \rvert . $$ {#eq:lvpb-weight}
$\log \lvert z - a \rvert$ fonksiyonu @ex:plsh-standard gereğince çoklu alt harmoniktir. İki çoklu alt harmonik fonksiyonun maksimumu ve pozitif çarpanlı toplamlar, @prop:plsh-calculus önermesinin 1. maddesi gereğince çoklu alt harmoniktir. Demek ki $\varphi_t \in \operatorname{PSH}(\Omega)$'dır. $S$ üzerinde $\varphi_t \ge tc/2 + 2n \log \lvert z - a \rvert$'dır ve buradan şu çıkar:
$$ \int_\Omega \lvert f \rvert^2 e^{-\varphi_t} \, d\lambda \le A \, e^{-tc/2} , \qquad A = \int_S \lvert \bar\partial\chi \rvert^2 \lvert z - a \rvert^{-2n} \, d\lambda < \infty . $$ {#eq:lvpb-right}
$A$ sayısı sonludur, çünkü $\lvert z - a \rvert$'nın $S$ üzerinde pozitif bir minimumu vardır. $t$'ye bağlı değildir.

**Adım 3: düzeltme.** @thm:dbar-smooth teoreminin 3. maddesi gereğince $\bar\partial u = \bar\partial \chi$ olan ve şunu sağlayan bir $u \in C^\infty(\Omega)$ vardır:
$$ \int_\Omega \frac{\lvert u \rvert^2 e^{-\varphi_t}}{(1 + \lvert z \rvert^2)^2} \, d\lambda \le \frac A2 \, e^{-tc/2} . $$ {#eq:lvpb-left}
$F = \chi - u$ olsun. O zaman $\bar\partial F = 0$'dır, dolayısıyla @prop:hsev-dbar önermesinin 4. maddesi gereğince $F$ holomorftur. $a$'nın sınırlı bir komşuluğunda $p$ ve $(1 + \lvert z \rvert^2)^2$ fonksiyonları üstten sınırlıdır. Demek ki @eq:lvpb-left gereğince $\lvert u \rvert^2 \lvert z - a \rvert^{-2n}$'nin bu komşuluk üzerindeki integrali sonludur. @lem:dbar-vanish gereğince $u(a) = 0$ ve $F(a) = \chi(a) = 1$'dir.

**Adım 4: $K$ üzerindeki sınır.** $V = \{ p < c/2 \}$ kümesi, $K$'nin açık bir komşuluğudur. $\delta > 0$ o kadar küçük olsun ki her $z \in K$ için merkezi $z$ ve yarıçapları $\delta$ olan kapalı polidisk $V$'nin içinde olsun. Bu polidisklerin $K'$ birleşimi kompakttır. $V$ üzerinde $\varphi_t$'nin birinci terimi 0'dır ve $\chi = 0$'dır. Demek ki orada $F = -u$'dur ve @eq:lvpb-left içinde $\lvert u \rvert^2$'nin çarpanı şudur:
$$ \lvert z - a \rvert^{-2n} (1 + \lvert z \rvert^2)^{-2} . $$
Bunun $K'$ üzerinde bir $m > 0$ minimumu vardır ve $m$, $t$'ye bağlı değildir. $z \in K$ çevresindeki polidisk üzerinde $F$ için @eq:hsev-l2-bound sınırı şunu verir:
$$ \lvert F(z) \rvert^2 \le \frac{1}{(\pi \delta^2)^n} \int_{K'} \lvert u \rvert^2 \, d\lambda \le \frac{A}{2 m (\pi \delta^2)^n} \, e^{-tc/2} . $$ {#eq:lvpb-small}
Yalnızca $t$ hâlâ serbesttir. Büyük $t$ için sağ taraf en çok $\varepsilon^2$'dir.
:::

Seçimlerin sırasına bakın. $A$, $m$ ve $\delta$ sayıları $K$, $a$, $p$ ve $\chi$'den gelir. $t$'yi ancak ondan sonra seçeriz. $u$ fonksiyonu her $t$ için farklıdır, ama sabitler aynıdır. $F$ fonksiyonu $-u$'ya bütün $\Omega$ üzerinde değil, $K$ üzerinde eşittir: $\chi$'nin desteği üzerinde $\chi - u$'dur.

::: corollary cor:lvpb-hulls (İki örtü eşittir) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun. O zaman her kompakt $K \subset \Omega$ için $\hat K_\Omega = \hat K_\Omega^{\mathrm{psh}}$'dir.
:::

::: proof
@eq:plsh-two-hulls gereğince çoklu alt harmonik fonksiyonlarla olan örtü, ikisinin küçüğüdür. $a \in \Omega$ onun dışında olsun. $\varepsilon = \frac12$ için lemmanın verdiği $F$ fonksiyonu, $K$ üzerinde $\lvert F(a) \rvert = 1 > \frac12 \ge \lvert F \rvert$'yi sağlar. Demek ki $a \notin \hat K_\Omega$'dır.
:::

Çoklu alt harmonik fonksiyonlar, $\log \lvert f \rvert$ fonksiyonlarından çok daha fazladır. Sonuç, sözde dışbükey bir bölge üzerinde bu ek fonksiyonların örtüyü küçültmediğini söyler.

## Lemma elle

::: example ex:lvpb-plane (Düzlem, birim disk ve 2 noktası)
$\Omega = \mathbb{C}$, $K = \overline\Delta$ ve $a = 2$ olsun. $m \in \mathbb{N}$ ile $F_m(z) = (z/2)^m$ fonksiyonları $F_m(2) = 1$'i ve $K$ üzerinde $\lvert F_m \rvert \le 2^{-m}$'yi sağlar. $\varepsilon = 0.01$ için $m = 7$ gerekir, çünkü $2^{-7} \approx 0.0078$ ve $2^{-6} \approx 0.0156$'dır.

Bu fonksiyonları ispatın içinde bulalım. $p$ yerine $\log \lvert z \rvert$ kullanabiliriz, çünkü onun 0 ile maksimumu çoklu alt harmoniktir. Demek ki ağırlık şu olsun:
$$ \varphi_s(z) = 2s \max(\log \lvert z \rvert, 0) + 2 \log \lvert z - 2 \rvert , \qquad s > 0 . $$
$\chi$, $\lvert z - 2 \rvert \le \frac14$ için 1, $\lvert z - 2 \rvert \ge \frac12$ için 0 olsun. $\bar\partial\chi$'nin desteği üzerinde $\lvert z \rvert \ge \frac32$'dir, dolayısıyla kestirimin sağ tarafı en çok $A \, (\frac23)^{2s}$'dir. $\lvert z \rvert \le 1 + \delta$ diski üzerinde ağırlığın birinci terimi en çok $2s \log(1 + \delta)$'dır. Demek ki 4. adım, küçük her $\delta > 0$ için $K$ üzerinde $\lvert F \rvert \le C_\delta \bigl( \frac23 (1 + \delta) \bigr)^s$ verir; $C_\delta$, denetlemediğimiz bir sabittir.

$F_m$'ye ait düzeltme $u = \chi - (z/2)^m$'dir ve $u(2) = 0$'dır. Büyük $\lvert z \rvert$ için @eq:lvpb-left eşitsizliğinin sol tarafında integralin altındaki fonksiyon yaklaşık $4^{-m} \lvert z \rvert^{2m - 2s - 6}$'dır. Bunun $\{ \lvert z \rvert > 3 \}$ üzerindeki integrali ancak ve ancak $2m - 2s - 6 < -2$, yani $m < s + 2$ ise sonludur. Ağırlık, bu dereceye kadar olan polinomlara izin verir, başka hiçbir tam fonksiyona izin vermez. $s$ doğal sayı ise $m = s + 1$ alabiliriz ve o zaman $K$ üzerinde $\lvert F \rvert \le 2^{-s-1}$'dir. Bu, $(\frac23)^s$'den iyidir, çünkü elle bulunan çözüm yalnızca desteğin yerini değil, $a$'nın yerini de kullanır.
:::

Demek ki büyük bir ağırlık, büyüme iznidir. $t$ ile birlikte $F$ fonksiyonu $p$'nin büyük olduğu yerde daha hızlı büyüyebilir ve bu özgürlük onu $K$ üzerinde küçük yapar.

::: check chk:lvpb-separate
1. Ağırlığın $a$'daki kutbu olmasaydı ispatın neresinde takılırdık? $F$ hakkında hangi ifade kaybolurdu?
2. 2\. adımda kutup, kestirimin sağ tarafına neden zarar vermez?
3. $K = \{ z \in \mathbb{C} : \lvert z \rvert = 1 \}$, $\Omega = \mathbb{C}$ ve $a = 0$ olsun. Lemma neden uygulanamaz? $K$'yi ve 0 yakınında, lemmanın uygulanabildiği bir noktayı içeren sözde dışbükey bir $\Omega' \subset \mathbb{C}$ bulun.
:::
