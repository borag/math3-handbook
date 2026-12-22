---
title: Hasse sınırı
source: content/T4-elliptic-curves/06-curves-finite-fields/03-ecff-hasse.md
source_hash: "1f17349c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İspatın planı kısadır. $\#E(\mathbb{F}_q)$ sayısı, $\varphi - 1$ dönüşümünün çekirdeğinin büyüklüğüdür. Bu büyüklük, her endomorfizmaya bağlı bir sayı olan $\varphi - 1$'in derecesine eşittir. Derece, bir uzunluğun karesi gibi davranır. Bu yüzden bir Cauchy-Schwarz eşitsizliği, $\deg(\varphi - 1)$ değerini $\deg \varphi = q$ ve $\deg 1 = 1$ cinsinden sınırlar.

## Bir endomorfizmanın derecesi

$\psi \neq 0$, $E$'nin bir endomorfizması olsun. $\psi(-P) = -\psi(P)$ olduğundan ve birinci koordinatı $x(P)$ olan tek noktalar $P$ ile $-P$ olduğundan, $x(\psi(P))$ değeri yalnızca $x(P)$'ye bağlıdır. Bölüm 9, bunun $x(P)$'nin bir rasyonel fonksiyonu olduğunu gösterir.

::: definition def:ecff-degree (Derece ve ayrılabilirlik)
$\psi \neq 0$, $E$'nin bir endomorfizması olsun. $P$ ve $\psi(P)$ noktaları $O$'dan farklı olduğunda $x(\psi(P)) = r(x(P))$ olacak şekilde, $u, v \in \overline{\mathbb{F}}_q[x]$ aralarında asal olmak üzere, $r = u/v$ rasyonel fonksiyonu verilsin. $\psi$'nin *derecesi* $\deg \psi = \max(\deg u, \deg v)$ sayısıdır. $r'$ türevi sıfır değilse $\psi$ endomorfizmasına *ayrılabilir* denir. $\deg 0 = 0$ alırız. Bunlar, [@silverman2009, Kısım III.4] içinde kullanılan $[\overline{\mathbb{F}}_q(E) : \psi^*\overline{\mathbb{F}}_q(E)]$ derecesi ve bu genişlemenin ayrılabilirliği ile uyumludur.
:::

$\varphi$ için fonksiyon $r = x^q$ olur. Yani $\deg \varphi = q$ ve $r' = qx^{q-1} = 0$ olur: Frobenius ayrılabilir değildir. $y^2 = x^3 + ax + b$ için @prop:glaw-formulas içindeki ikiye katlama formülü şunu verir:
$$ x(2P) = \frac{x^4 - 2ax^2 - 8bx + a^2}{4(x^3 + ax + b)} , $$
dolayısıyla $p \ge 5$ iken $\deg 2 = 4$ olur. Aşağıdaki olguları kabul ederek kullanırız.

::: proposition prop:ecff-degree (Derece olguları)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri, $\psi$ ve $\chi$ de $E$'nin endomorfizmaları olsun.

(a) $\deg(\psi\chi) = \deg \psi \cdot \deg \chi$, $m \in \mathbb{Z}$ için $\deg m = m^2$, $\deg \varphi = q$ ve $\psi \neq 0$ iken $\deg \psi \ge 1$.

(b) $\psi \neq 0$ ise çekirdeğinin en çok $\deg \psi$ noktası vardır. $\psi$ ayrılabilir ise eşitlik olur. $p \nmid r$ olan $r$ ve $s$ tam sayıları için $r + s\varphi$ endomorfizması ayrılabilirdir.

(c) $\hat{\psi}\psi = \psi\hat{\psi} = \deg \psi$ olacak şekilde bir $\hat{\psi}$ endomorfizması vardır; buna $\psi$'nin duali denir. Ayrıca $\widehat{\psi + \chi} = \hat{\psi} + \hat{\chi}$, $\widehat{\psi\chi} = \hat{\chi}\hat{\psi}$ ve $m \in \mathbb{Z}$ için $\hat{m} = m$ olur.

(d) $p \nmid n$ ise $E[n] \cong \mathbb{Z}/n \times \mathbb{Z}/n$ olur. $E[p]$ grubu ya aşikârdır ya da mertebesi $p$ olan devirli bir gruptur.
:::

::: proof
Bölüm 9 bu olguları kaynaktan alınan üç sonuçtan ispatlar: ayrılamaz bir izojeninin duali, $\widehat{\psi + \chi} = \hat{\psi} + \hat{\chi}$ toplam kuralı ve bir toplamın değişmez diferansiyel üzerindeki etkisi. (a), (c) ve (d) için [@silverman2009, Kısım III.4-III.6], (b) içindeki $r + s\varphi$ ayrılabilirliği için [@silverman2009, Kısım III.5] kaynaklarına bakın.
:::

## Kuadratik form olarak derece

::: lemma lem:ecff-quadratic (Derece pozitif tanımlı bir kuadratik formdur)
$\psi$ ve $\chi$ endomorfizmaları için $B(\psi, \chi) = \deg(\psi + \chi) - \deg \psi - \deg \chi$ olsun. O zaman tam sayı olarak $B(\psi, \chi) = \hat{\psi}\chi + \hat{\chi}\psi$ olur, $B$ simetrik ve çift doğrusaldır ve
$$ B(\psi, \chi)^2 \le 4 \deg \psi \deg \chi . $$ {#eq:ecff-cauchy-schwarz}
:::

::: proof
@prop:ecff-degree (c) gereğince
$$ \deg(\psi + \chi) = (\hat{\psi} + \hat{\chi})(\psi + \chi) = \hat{\psi}\psi + \hat{\psi}\chi + \hat{\chi}\psi + \hat{\chi}\chi = \deg \psi + \hat{\psi}\chi + \hat{\chi}\psi + \deg \chi . $$
Ortadaki adımda bileşkenin toplam üzerine dağıldığı kullanılır: $\alpha$ bir homomorfizma olduğundan $\alpha(\beta + \gamma) = \alpha\beta + \alpha\gamma$ olur ve toplamın tanımı gereği $(\beta + \gamma)\alpha = \beta\alpha + \gamma\alpha$ olur. Böylece $B(\psi, \chi) = \hat{\psi}\chi + \hat{\chi}\psi$ bulunur. Diğer üç terim tam sayıdır, dolayısıyla bu endomorfizma da bir tam sayıdır. Formül $\psi$ ve $\chi$ bakımından simetriktir. $\widehat{\chi_1 + \chi_2} = \hat{\chi}_1 + \hat{\chi}_2$ olduğundan $\chi$ bakımından doğrusaldır. Demek ki $B$ çift doğrusaldır.

$r$ ve $s$ tam sayıları için çift doğrusallık ve $B(\psi, \psi) = \deg(2\psi) - 2\deg \psi = 2\deg \psi$ eşitliği şunu verir:
$$ 0 \le \deg(r\psi - s\chi) = r^2 \deg \psi - rs\,B(\psi, \chi) + s^2 \deg \chi . $$
Sağdaki $g(r, s)$ kuadratik formu $\mathbb{Z}^2$ üzerinde negatif değildir. $g(r/t, s/t) = g(r, s)/t^2$ olduğundan $\mathbb{Q}^2$ üzerinde, süreklilikle de $\mathbb{R}^2$ üzerinde negatif değildir. $\deg \psi = 0$ ise $\psi = 0$ olur ve @eq:ecff-cauchy-schwarz eşitsizliğinin iki tarafı da sıfırdır. Değilse $s = 1$ alın: $r$ cinsinden $g(r, 1)$ polinomunun birbirinden farklı iki gerçek kökü yoktur. Bu yüzden diskriminantı $B(\psi, \chi)^2 - 4\deg \psi \deg \chi$ en çok 0'dır.
:::

## Sınır

::: theorem thm:ecff-hasse (Hasse sınırı)
$E$, $\mathbb{F}_q$ üzerinde bir eliptik eğri olsun. O zaman
$$ |q + 1 - \#E(\mathbb{F}_q)| \le 2\sqrt{q} . $$
:::

::: proof
@prop:ecff-frobenius-hom (c) gereğince $E(\mathbb{F}_q)$, $\varphi - 1$'in çekirdeğidir. $\varphi \neq 1$ olduğundan ($E(\mathbb{F}_q)$ dışındaki noktaları yerinden oynatır), @prop:ecff-degree (b) ile $r = -1$ ve $s = 1$ alınca $\varphi - 1$ endomorfizmasının ayrılabilir olduğu görülür. Dolayısıyla $\#E(\mathbb{F}_q) = \deg(\varphi - 1)$ olur. $B$'nin tanımı, çift doğrusallık ve @prop:ecff-degree (a) gereğince
$$ \deg(\varphi - 1) = \deg \varphi + \deg(-1) + B(\varphi, -1) = q + 1 - B(\varphi, 1) . $$
Bu nedenle $a = q + 1 - \#E(\mathbb{F}_q) = B(\varphi, 1)$ olur. Şimdi $\psi = \varphi$ ve $\chi = 1$ için @eq:ecff-cauchy-schwarz eşitsizliği $a^2 \le 4q \cdot 1$ verir.
:::

Bu, **Hasse sınırı** (Hasse's bound) olarak bilinir. $q = p$ asal ise kesin eşitsizlik geçerlidir, çünkü $a^2 = 4p$ olsaydı $4p$ bir tam kare olurdu. $q = p^2$ için eşitlik olabilir. $y^2 = x^3 - x$ eğrisinin $\mathbb{F}_9$ üzerinde 16 noktası vardır, dolayısıyla $a = 10 - 16 = -6 = -2\sqrt{9}$ olur.

İspat ayrıca $a$'nın ne olduğunu da gösterir. $a = B(\varphi, 1)$ olduğundan @lem:ecff-quadratic içindeki formül bir sonraki lemmayı verir.

::: lemma lem:ecff-char-poly (Frobenius'un polinomu)
$E$, $\mathbb{F}_q$ üzerinde izi $a$ olan bir eliptik eğri olsun. O zaman $\varphi + \hat{\varphi} = a$ ve
$$ \varphi^2 - a\varphi + q = 0 $$ {#eq:ecff-char-poly}
eşitlikleri endomorfizmalar olarak geçerlidir. $r$ ve $s$ tam sayıları için $\deg(r + s\varphi) = r^2 + ars + qs^2$ olur.
:::

::: proof
@lem:ecff-quadratic gereğince $a = B(\varphi, 1) = \hat{\varphi} \cdot 1 + \hat{1} \cdot \varphi = \hat{\varphi} + \varphi$ olur. $\hat{\varphi} = a - \varphi$ eşitliğini sağdan $\varphi$ ile çarpın. $\hat{\varphi}\varphi = \deg \varphi = q$ olduğundan bu, $q = a\varphi - \varphi^2$ verir. Son iddia için çift doğrusallık $\deg(r + s\varphi) = r^2 \deg 1 + rs\,B(1, \varphi) + s^2 \deg \varphi = r^2 + ars + qs^2$ verir.
:::

$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için bu, $\varphi^2 + 3\varphi + 5 = 0$ olur. $(0, 1)$ noktasında: $\varphi(0, 1) = (0, 1)$ olduğundan sol taraf $(1 + 3 + 5)(0, 1) = 9(0, 1) = O$ olur, çünkü grubun mertebesi 9'dur.

## Hataların dağılımı

Hasse sınırı $a_p/(2\sqrt{p})$ değerini $[-1, 1]$ aralığına koyar. Dolayısıyla bir $\theta_p \in [0, \pi]$ açısı için $a_p = 2\sqrt{p}\cos\theta_p$ olur. Mikio Sato ve John Tate, 1963 civarında bu açıların nasıl dağıldığına dair bir sanı ortaya attılar. Karmaşık çarpımı olmayan ve $\mathbb{Q}$ üzerinde tanımlı bir eğri için $\cos\theta_p$ değerlerinin $[-1, 1]$ üzerinde $\tfrac{2}{\pi}\sqrt{1 - t^2}$ yoğunluğuna sahip olması beklenir. Bu, Sato-Tate teoremidir. İspatı, Clozel, Harris, Shepherd-Barron ve Taylor'ın çalışmalarından sonra 2011'de Barnet-Lamb, Geraghty, Harris ve Taylor tarafından tamamlandı. $y^2 + y = x^3 - x$ eğrisinin karmaşık çarpımı yoktur ve @fig:ecff-sato-tate onun değerlerini yarım daireyle karşılaştırır.

::: figure fig:ecff-sato-tate {fig=t4-ecff-sato-tate width=0.85}
@fig:ecff-counts içindeki 1228 adet $a_p/(2\sqrt{p})$ değerinin, genişliği $0.2$ olan on sınıfta ve alanı 1 olacak şekilde ölçeklenmiş histogramı; yanında $\tfrac{2}{\pi}\sqrt{1 - t^2}$ yarım daire yoğunluğu.
:::

::: check chk:ecff-hasse
1. Hasse sınırına göre $\#E(\mathbb{F}_7)$ hangi tam sayılar olabilir?
2. İzi $a$ olan, $\mathbb{F}_q$ üzerindeki bir eğri için $\deg(1 + \varphi)$ değerini hesaplayın ve $\#E(\mathbb{F}_q)$ ile karşılaştırın.
3. $\mathbb{F}_7$ üzerinde $y^2 = x^3 - x$ için @eq:ecff-char-poly bağıntısını yazın.
:::
