---
title: İzojeninin derecesi
source: content/T4-elliptic-curves/09-isogenies/02-isog-degree.md
source_hash: "1edc96b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'da bir endomorfizma, birinci koordinatının derecesiyle ölçüldü. Aynı ölçü her izojeni için işe yarar.

::: definition def:isog-degree (İzojeninin derecesi)
$\phi : E \to E'$, @eq:isog-form biçiminde yazılan bir izojeni olsun ve $u, v \in \overline{K}[x]$ aralarında asal olmak üzere $r = u/v$ yazalım. $\deg \phi = \max(\deg u, \deg v)$ sayısına $\phi$ için **izojeninin derecesi** (degree of an isogeny) denir. $r' \neq 0$ ise izojeni *ayrılabilir*, aksi hâlde *ayrılamaz* olarak adlandırılır. $\deg 0 = 0$ alırız.
:::

$\mathbb{F}_q$ üzerindeki endomorfizmalar için bu, @def:ecff-degree ile aynıdır. Üç örnek:

1. Frobenius endomorfizmasında $r = x^q$ olduğundan $\deg \varphi = q$ ve $r' = 0$ olur. Ayrılamazdır.
2. $y^2 = x^3 - x$ eğrisinin 2-izojenisinde $r = (x^2 - 1)/x$ olur. Derecesi 2'dir ve $r' = 1 + 1/x^2 \neq 0$ olduğundan ayrılabilirdir.
3. @eq:isog-curve üzerinde $[2]$ için $P$ noktasındaki teğetin eğimi $f'(x)/(2y)$ olur. Teğetin kestiği kübiğin üç kökünün toplamı $\lambda^2 - a_2$ olur. Buradan şu bulunur:
$$ x(2P) = \frac{f'(x)^2 - 4(2x + a_2)f(x)}{4f(x)} . $$ {#eq:isog-duplication}
Payın baş terimi $9x^4 - 8x^4 = x^4$ olur. $f$'nin bir $e$ kökünde pay $f'(e)^2 \neq 0$ olur. Bu yüzden pay ile payda aralarında asaldır. Dolayısıyla $\deg[2] = 4$ olur. Kısa biçimde pay, Bölüm 6'daki gibi $x^4 - 2ax^2 - 8bx + a^2$ olur.

## Cisim derecesi olarak derece

@eq:isog-form biçiminde yazılan bir $\phi$ izojenisi, $x$ yerine $r$, $y$ yerine $ys$ koyan bir $\phi^* : \overline{K}(E') \to \overline{K}(E)$ dönüşümü verir. $(ys)^2 = g(r)$ olduğundan bu dönüşüm $y^2 = g(x)$ bağıntısına uyar. Dolayısıyla görüntüsü $\overline{K}(r, ys)$ olan, birebir bir cisim homomorfizmasıdır.

::: lemma lem:isog-field-degree (Derece bir cisim derecesidir)
$\phi : E \to E'$ ve $\psi : E' \to E''$ izojeniler olsun. O zaman şu eşitlik geçerlidir:
$$ [\overline{K}(E) : \phi^*\overline{K}(E')] = \deg \phi . $$
$\psi\phi$ bileşkesi bir izojenidir ve $\deg(\psi\phi) = \deg \psi \cdot \deg \phi$ olur.
:::

::: proof
@lem:aclo-rational-degree gereğince $[\overline{K}(x) : \overline{K}(r)] = \deg \phi$ olur. Dolayısıyla $[\overline{K}(E) : \overline{K}(r)] = 2\deg \phi$ olur. Şimdi $s \neq 0$ olduğundan $ys$ elemanı $\overline{K}(x)$ içinde değildir. Bu yüzden $\overline{K}(r)$ içinde de değildir. Karesi $g(r)$ ise $\overline{K}(r)$ içindedir. Böylece $[\overline{K}(r, ys) : \overline{K}(r)] = 2$ olur ve kule yasası $[\overline{K}(E) : \overline{K}(r, ys)] = \deg \phi$ sonucunu verir.

Bileşke, $O$ noktasını $O''$ noktasına götüren bir rasyonel dönüşümdür ve birinci koordinatı $r_\psi(r_\phi)$ olur. Sabit olmayan bir $r_\phi$ rasyonel fonksiyonu $\overline{K}$ üzerinde aşkındır. Bu yüzden her $c \in \overline{K}$ için $u_\psi(r_\phi) - c\,v_\psi(r_\phi) \neq 0$ olur ve $r_\psi(r_\phi)$ sabit değildir. Dolayısıyla $\psi\phi$ bir izojenidir ve $(\psi\phi)^* = \phi^*\psi^*$ olur. $\overline{K}(E) \supseteq \phi^*\overline{K}(E') \supseteq \phi^*\psi^*\overline{K}(E'')$ kulesinde üst adımın derecesi $\deg \phi$'dir. Alt adım, $\overline{K}(E') \supseteq \psi^*\overline{K}(E'')$ kulesinin $\phi^*$ altındaki görüntüsüdür. Bu yüzden derecesi $\deg \psi$ olur.
:::

## Ayrılabilirlik

::: lemma lem:isog-inseparable (Ayrılamaz izojeniler)
$\phi$, @def:isog-degree içindeki gibi $r = u/v$ olan bir izojeni olsun. $r' = 0$ ise $p > 0$ ve $u' = v' = 0$ olur ve $p$, $\deg \phi$ sayısını böler.
:::

::: proof
$r' = (u'v - uv')/v^2 = 0$ ifadesinden $u'v = uv'$ bulunur. Dolayısıyla $u$, $u'v$ ifadesini böler. $\gcd(u, v) = 1$ olduğundan $u$, $u'$ ifadesini böler. $\deg u' < \deg u$ olduğundan bu, $u' = 0$ sonucunu zorunlu kılar. Aynı şekilde $v' = 0$ olur. $p = 0$ ise $u$ ve $v$ sabit olur ve $r$ sabit olur, bu da imkânsızdır. Demek ki $p > 0$ olur ve @prop:sepn-inseparable-form gereğince $u = u_1(x^p)$ ve $v = v_1(x^p)$ olur. Böylece $\deg \phi = p\max(\deg u_1, \deg v_1)$ olur.
:::

Karakteristik 0'da her izojeni ayrılabilirdir. Sıradaki teorem, $d$ dereceli ayrılabilir bir izojeninin $d$'ye 1 bir dönüşüm olduğunu söyler.

::: theorem thm:isog-kernel-degree (Çekirdek ve derece)
$\phi : E \to E'$ bir izojeni olsun.

1. $\phi$, $E(\overline{K})$ kümesini $E'(\overline{K})$ üzerine götürür ve her $\phi^{-1}(Q)$ lifi, $\ker \phi$'nin bir yan kümesidir.
2. $\#\ker \phi \leq \deg \phi$ olur. Eşitlik ancak ve ancak $\phi$ ayrılabilir ise sağlanır.
:::

::: proof
$P \neq O$ ve $v(x(P)) \neq 0$ iken $x(\phi(P)) = r(x(P))$ olduğunu, $v(x(P)) = 0$ iken de $\phi(P) = O'$ olduğunu ispatsız kabul ederiz [@silverman2009, Kısım II.2].

$d = \deg \phi$ olsun. $A$, $g(a) = 0$ ya da $\deg(u - av) < d$ koşulunu sağlayan $a \in \overline{K}$ elemanlarının kümesi olsun. $A$ kümesine, $x_0$ için $f$'nin bir kökü, $s$'nin bir kutbu ya da $u'v - uv' \neq 0$ ise $u'v - uv'$ ifadesinin bir kökü olmak üzere her $r(x_0)$ değerini ekleyin. Bu küme sonludur: $\deg(u - av)$ üzerindeki koşul en çok $u$ ve $v$'nin baş katsayılarının oranını dışarıda bırakır. $a \notin A$ olacak şekilde $Q = (a, b) \in E'(\overline{K})$ alın. Böylece $b \neq 0$ olur.

$x_1, \dots, x_k$, $u - av$ ifadesinin farklı kökleri olsun. $\deg(u - av) = d \geq 1$ olduğundan en az bir kök vardır ve $u$ ile $v$ aralarında asal olduğundan $v(x_i) \neq 0$ olur. $\phi(P) = Q$ olan bir $P$ noktası $O$ değildir ve $v(x(P)) \neq 0$ sağlar. Bu yüzden $r(x(P)) = a$ olur ve bir $i$ için $x(P) = x_i$ olur. Tersine, $y_i^2 = f(x_i)$ olsun. Böylece $y_i \neq 0$ olur. O zaman $\phi(x_i, \pm y_i) = (a, \pm y_is(x_i))$ olur ve @eq:isog-form gereğince $(y_is(x_i))^2 = g(a) = b^2 \neq 0$ olur. Dolayısıyla iki noktadan yalnızca biri $Q$'ya gider ve $\#\phi^{-1}(Q) = k$ olur.

$\phi$'nin görüntüsü, $a \notin A$ olan her noktayı içeren bir alt gruptur. Eksik bir $Q$ olsaydı, görüntünün dışında kalan sonsuz bir $Q + \phi(E(\overline{K}))$ yan kümesi ortaya çıkardı. Bu, $A$'nın sonlu olmasına aykırıdır. Demek ki $\phi$ örtendir. $\phi(P_0) = Q$ ise $\phi(P) = Q$ olması ancak ve ancak $P - P_0 \in \ker \phi$ ise mümkündür. Bu yüzden lif $P_0 + \ker \phi$ olur. Özellikle $\#\ker \phi = k$ olur.

$\phi$ ayrılabilir ise, $u - av$ ifadesinin tekrarlanan bir $x_0$ kökü $u(x_0) = av(x_0)$ ve $u'(x_0) = av'(x_0)$ eşitliklerini sağlardı. O zaman $(u'v - uv')(x_0) = 0$ olurdu. Dolayısıyla $a = r(x_0) \in A$ olurdu, ki bunu dışarıda bırakmıştık. Demek ki $k = d$ olur. $\phi$ ayrılamaz ise @lem:isog-inseparable gereğince $u' = v' = 0$ olur. Bu yüzden $(u - av)' = 0$ olur ve $u - av$ ifadesinin her kökü katlıdır. O zaman $k \leq d/2 < d$ olur.
:::

Demek ki bir izojeninin çekirdeği sonludur. Frobenius endomorfizmasının derecesi $q$'dur ve çekirdeği aşikârdır. Dolayısıyla $E(\overline{\mathbb{F}}_q)$ üzerinde birebir örtendir. $[2]$'nin çekirdeği $O$ ile üç $(e, 0)$ noktasından oluşur ve $\deg[2] = 4$ olduğundan $[2]$ ayrılabilirdir.

## Bir izojeninin sabiti

@eq:isog-form biçiminde yazılan bir izojeni için $c_\phi = r'/s \in \overline{K}(x)$ alalım. $y^2 = x^3 - x$ eğrisinin 2-izojenisi için $c_\phi = 1$, $[-1]$ için $-1$ ve $[i]$ için $-1/i = i$ buluruz.

::: lemma lem:isog-differential (Bir izojeninin sabiti)
$\phi, \psi : E \to E'$ ve $\chi : E' \to E''$ izojeniler olsun.

1. $c_\phi$, $\overline{K}$ içinde bir sabittir ve $\phi$ ancak ve ancak $c_\phi \neq 0$ ise ayrılabilirdir.
2. $c_{\chi\phi} = c_\chi c_\phi$.
3. $\phi + \psi \neq 0$ ise $c_{\phi + \psi} = c_\phi + c_\psi$.
:::

::: proof
1\. maddedeki ikinci iddia $s \neq 0$ olduğundan doğrudur. 2. madde için bileşkenin birinci koordinatı $r_\chi(r_\phi)$, ikinci koordinatı $ys_\phi\,s_\chi(r_\phi)$ olur. Bu yüzden zincir kuralı şunu verir:
$$ c_{\chi\phi} = \frac{r_\chi'(r_\phi)\,r_\phi'}{s_\phi\,s_\chi(r_\phi)} = c_\chi(r_\phi)\,c_\phi . $$
$c_\chi$'nin sabit olduğu bilindiğinde bu, $c_\chi c_\phi$ olur. 1. maddedeki sabitliği ve 3. maddedeki toplam kuralını ispatsız kabul ederiz. [@silverman2009, Kısım III.5] içinde $c_\phi$, $\phi$'nin $dx/(2y)$ değişmez diferansiyelini hangi çarpanla çarptığını gösterir. Holomorf diferansiyeller 1 boyutlu bir uzay oluşturduğu için sabittir. Bu, orada Önerme III.5.1'den önce belirtilmiştir. Toplam kuralını oradaki Teorem III.5.2 ispatlar.
:::

$c_{[1]} = 1$ olduğundan ve $n \neq 0$ için $[n] \neq 0$ olduğundan toplam kuralı tümevarımla $c_{[n]} = n$ verir ve $c_{[-n]} = c_{[-1]}c_{[n]} = -n$ olur. Dolayısıyla $[n]$ ancak ve ancak $p \nmid n$ ise ayrılabilirdir. $\mathbb{F}_q$ üzerinde Frobenius endomorfizması için $c_\varphi = 0$ olur. $r$ ve $s$, $p \nmid r$ olan tam sayılar olsun. $s = 0$ ise $r + s\varphi = [r]$ ayrılabilirdir. $s \neq 0$ ve $r + s\varphi = 0$ ise $s\varphi = [-r]$ olurdu. Oysa $c_{s\varphi} = c_{[s]}c_\varphi = 0$ ve $c_{[-r]} = -r \neq 0$ olur. Demek ki $r + s\varphi \neq 0$ olur ve toplam kuralı $c_{r + s\varphi} = r \neq 0$ verir. Dolayısıyla $r + s\varphi$ ayrılabilirdir. Bu ve @thm:isog-kernel-degree, @prop:ecff-degree önermesinin (b) maddesini ispatlar.

::: check chk:isog-degree
1. $[-1]$ ve $[i]$ izojenilerinin derecesini bulun ve her birinin ayrılabilir olup olmadığını söyleyin.
2. $\mathbb{F}_3$ üzerinde $[3]$ ayrılabilir mi? $\deg[3] = 9$ olduğuna göre @thm:isog-kernel-degree, $\#E[3]$ hakkında ne söyler?
3. $\phi$'nin derecesi 3, $\psi$'nin derecesi 5 olsun. İkisi de ayrılabilir ise $\#\ker(\psi\phi)$ kaçtır?
:::
