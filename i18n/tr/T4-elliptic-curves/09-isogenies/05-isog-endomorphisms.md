---
title: Endomorfizma halkası
source: content/T4-elliptic-curves/09-isogenies/05-isog-endomorphisms.md
source_hash: "7c75674d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Endomorfizmaların toplamları ve bileşkeleri yine endomorfizmadır ya da sıfırdır, bu yüzden bir halka oluştururlar.

::: definition def:isog-endomorphism-ring (Eliptik eğrinin endomorfizma halkası)
$E$, $K$ üzerinde bir eliptik eğri olsun. $(\alpha + \beta)(P) = \alpha(P) + \beta(P)$ toplamı ve $\alpha\beta = \alpha \circ \beta$ çarpımıyla birlikte $\operatorname{End}(E) = \operatorname{Hom}(E, E)$ halkasına $E$ için **eliptik eğrinin endomorfizma halkası** (endomorphism ring of an elliptic curve) denir. Bu halkanın tersinir elemanları, $E$'nin otomorfizmalarından oluşan $\operatorname{Aut}(E)$ grubunu oluşturur.
:::

Halka aksiyomları sağlanır, çünkü her $\alpha$ bir homomorfizmadır. $n \mapsto [n]$ dönüşümü, $\mathbb{Z} \to \operatorname{End}(E)$ biçiminde birebir bir halka homomorfizmasıdır. Derece çarpımsal olduğundan $\operatorname{End}(E)$ halkasında sıfır bölen yoktur ve $\operatorname{Hom}(E, E')$ içinde sonlu mertebeli eleman yoktur (@exr:isog-no-zero-divisors). Buradaki bütün endomorfizmalar $\overline{K}$ üzerindedir.

## Olası halkalar

::: theorem thm:isog-endomorphism-classification (Endomorfizma halkası)
$E$, $K$ üzerinde bir eliptik eğri ve $\alpha \in \operatorname{End}(E)$ olsun.

1. $t = \alpha + \hat{\alpha}$ bir tam sayıdır ve $\alpha^2 - t\alpha + \deg \alpha = 0$ olur. $\alpha \notin \mathbb{Z}$ ise $t^2 < 4\deg \alpha$ olur ve $\mathbb{Z}[\alpha]$ halkası, sanal kuadratik bir cismin alt halkası olan $\mathbb{Z}[T]/(T^2 - tT + \deg \alpha)$ halkasına izomorftur.
2. $\operatorname{End}(E)$ halkası $\mathbb{Z}$'dir, ya da sanal kuadratik bir cisimde bir düzendir, ya da $\mathbb{Q}$ üzerinde definit bir kuaterniyon cebirinde bir düzendir.
3. $p = 0$ ise $\operatorname{End}(E)$ değişmelidir. $\mathbb{F}_q$ üzerindeki $E$ için, $\operatorname{End}(E)$ ancak ve ancak $E$ süpertekil ise bir kuaterniyon cebirinde bir düzendir.
:::

Burada *düzen*, rankı cebirin boyutuna eşit olan serbest bir $\mathbb{Z}$-modül olan alt halkadır. $\mathbb{Q}$ üzerinde definit bir kuaterniyon cebirinin, negatif $a$ ve $b$ rasyonel sayıları için $\beta^2 = a$, $\gamma^2 = b$ ve $\gamma\beta = -\beta\gamma$ koşullarını sağlayan bir $1, \beta, \gamma, \beta\gamma$ tabanı vardır. 1. maddeyi ve 3. maddenin $K \subseteq \mathbb{C}$ durumunu ispatlıyoruz, geri kalanı kaynaktan alıyoruz.

::: proof
*Madde 1.* $d = \deg \alpha$ olsun. @thm:isog-dual gereğince $\widehat{1 - \alpha}(1 - \alpha) = (1 - \hat{\alpha})(1 - \alpha) = 1 - (\alpha + \hat{\alpha}) + d$ olur. Dolayısıyla $\alpha + \hat{\alpha} = 1 + d - \deg(1 - \alpha)$ bir $t$ tam sayısıdır ve $\alpha^2 - t\alpha + d = \alpha^2 - (\alpha + \hat{\alpha})\alpha + \hat{\alpha}\alpha = 0$ olur. @prop:isog-deg-quadratic içindeki $B$ tanımına göre $B(1, -\alpha) = \deg(1 - \alpha) - 1 - d = -t$ olur, yani çift doğrusallıktan $B(1, \alpha) = t$ bulunur. Böylece her $m, n$ tam sayısı için şu eşitsizlik geçerlidir:
$$ \deg(m - n\alpha) = m^2 - tmn + dn^2 \geq 0 $$
Aynı önermeden $t^2 \leq 4d$ çıkar. $t^2 = 4d$ ise $\deg(t - 2\alpha) = t^2 - 2t^2 + 4d = 0$ olur, yani $2\alpha = [t]$ bulunur. $t$ tek sayı olsaydı $[t]$, $E[2]$ üzerinde birebir örten olurdu, oysa $2\alpha$, $E[2]$'yi sıfırlar. Demek ki $t$ çift sayıdır ve $2(\alpha - t/2) = 0$ eşitliğinden $\alpha = t/2 \in \mathbb{Z}$ elde edilir. Böylece $\alpha \notin \mathbb{Z}$ için $t^2 < 4d$ olur. O zaman form pozitif tanımlıdır ve $m = n = 0$ olmadıkça $m - n\alpha \neq 0$ olur. $\mathbb{Z}[T]/(T^2 - tT + d)$ halkasının her elemanı bir $m - nT$ biçimindedir, bu yüzden $\mathbb{Z}[\alpha]$ bu halkaya izomorftur ve bu halka $\mathbb{Q}(\sqrt{t^2 - 4d})$ cismine gömülür.

*Madde 3.* $K \subseteq \mathbb{C}$ için, $\mathbb{C}$ üzerindeki eğrilerin her izojenisi, simitlerinin holomorf bir dönüşümünden gelir [@silverman2009, Teorem VI.4.1]. @thm:ctor-maps gereğince $\operatorname{End}(E)$, $c\Lambda \subseteq \Lambda$ olan $c \in \mathbb{C}$ sayılarının halkasıdır ve bu halka değişmelidir.

Geri kalan iddialar [@silverman2009, Kısım III.9] içindedir. Bunlar, rankın en çok 4 olması, üç türün listesi ve karakteristiği 0 olan genel cisim durumudur. Süpertekil eğrilerle bağlantı [@silverman2009, Teorem V.3.1] içindedir ve bunu Deuring bulmuştur [@deuring1941].
:::

$\mathbb{F}_q$ üzerindeki $\varphi$ için 1. madde @lem:ecff-char-poly ile aynıdır. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için $\varphi^2 + 3\varphi + 5 = 0$ olur, yani $\varphi$ tıpkı $(-3 \pm \sqrt{-11})/2$ gibi davranır.

## Ek endomorfizmalar

$E$, $y^2 = x^3 - x$ olsun ve $i \in \overline{K}$, $-1$'in bir karekökü olsun. $[i](x, y) = (-x, iy)$ endomorfizmasının derecesi 1'dir ve $[i]^2 = [-1]$ olur (@exr:isog-i-squared). Dolayısıyla $a + bi \mapsto a + b[i]$ bir $\mathbb{Z}[i] \to \operatorname{End}(E)$ halka homomorfizmasıdır. Burada $t = 0$ olduğundan $\deg(a + b[i]) = a^2 + b^2$ olur, homomorfizma birebirdir ve $1 + [i]$ dönüşümünün derecesi 2'dir. Çekirdeği, $(-x, iy) = (x, -y)$ olan noktaların kümesidir, yani $\{O, (0, 0)\}$.

Bu, @prop:isog-two-isogeny içindeki ve $y^2 = x^3 + 4x$ üzerine giden 2-izojeni $\phi$'nin çekirdeğidir. Böylece @lem:isog-factor, derecesi 1 olan bir $\lambda$ için $1 + [i] = \lambda\phi$ verir. $u = 1 + i$ olsun, yani $u^4 = -4$ olur. $\lambda(x, y) = (x/u^2, \ y/u^3)$ dönüşümü $y^2 = x^3 + 4x$ eğrisini $y^2 = x^3 - x$ eğrisine götürür. Bölüm 8'deki simit üzerinde $[i]$, çeyrek dönüş olan $z \mapsto iz$ dönüşümüdür (@fig:isog-i-action).

::: figure fig:isog-i-action {fig=t4-isog-i-action width=0.7}
$y^2 = x^3 - x$ eğrisinin $[i]$ endomorfizması, ölçeklemeden sonra $\mathbb{C}/(\mathbb{Z} + \mathbb{Z}i)$ simidi üzerinde. $i$ ile çarpma, düz çizgili kareyi 0 etrafında çeyrek dönüşle kesikli çizgili kareye götürür. Mertebesi 2'yi bölen dört noktadan, çember içine alınmış iki noktayı, yani eğri üzerinde $O$ ve $(0, 0)$ olan $0$ ve $(1 + i)/2$ noktalarını sabit tutar. Eğri üzerinde $(1, 0)$ ve $(-1, 0)$ olan $1/2$ ile $i/2$ noktalarının yerlerini değiştirir. $1 + [i]$ dönüşümünün çekirdeği $\{0, (1 + i)/2\}$ kümesidir.
:::

$\mathbb{F}_5$ üzerinde, Kısım 9.3'teki derecesi 3 olan iki izojeni $\mathbb{Z}[\varphi]$ içinde yer alır. @lem:ecff-char-poly gereğince $\deg(r + s\varphi) = r^2 - 3rs + 5s^2$ olur. Böylece $2 + \varphi$ ile $1 + \varphi$ dönüşümlerinin derecesi 3'tür ve ikisi de ayrılabilirdir.

1. $E(\mathbb{F}_5)$ üzerinde $\varphi$ birim dönüşümdür, bu yüzden $(2 + \varphi)P = 3P$ olur ve çekirdek $\{O, (2, \pm1)\}$ kümesidir. @lem:isog-factor gereğince $2 + \varphi$, $y^2 = x^3 + x + 4$ üzerine giden Vélu izojenisi ile ardından $E$'ye dönen bir izomorfizmanın bileşkesidir.
2. $y^2 = 3$ ise $\mathbb{F}_5$ içinde $y^4 = 9 = -1$ olur, yani $y^5 = -y$ ve $\varphi(1, y) = (1, -y)$ bulunur. Böylece $\{O, (1, \pm\sqrt3)\}$ kümesi $1 + \varphi$ dönüşümünün çekirdeğidir. Bu çekirdeğe sahip Vélu endomorfizması, $(1 + \varphi)$ ile bir otomorfizmanın çarpımıdır ve $j = 2$ olduğundan bu otomorfizma $\pm1$'dir [@silverman2009, Teorem III.10.1]. Vélu dönüşümü $(0, 1)$ noktasını $(4, 2) = 2(0, 1) = (1 + \varphi)(0, 1)$ noktasına götürür, dolayısıyla bu dönüşüm $1 + \varphi$'dir.

## Değişmeli olmayan bir halka

@prop:ecff-x3-minus-x gereğince $p \equiv 3 \pmod 4$ için $y^2 = x^3 - x$ eğrisi $\mathbb{F}_p$ üzerinde süpertekildir. O zaman $i \notin \mathbb{F}_p$ olur, yani $i^p = -i$. $\varphi$, $\mathbb{F}_p$ üzerindeki Frobenius endomorfizması olsun. O zaman şunlar bulunur:
$$ \varphi[i](x, y) = (-x^p, \ i^py^p) = (-x^p, -iy^p) , \qquad [i]\varphi(x, y) = (-x^p, \ iy^p) . $$
Böylece $\varphi[i] = -[i]\varphi$ olur. $[i]\varphi \neq 0$ olduğundan ve $\operatorname{End}(E)$ içinde mertebesi 2 olan eleman bulunmadığından iki çarpım birbirinden farklıdır. İz $a_p = 0$ olduğundan $\varphi^2 = -p$ olur. $\beta = [i]$ ve $\gamma = \varphi$ için $\beta^2 = -1$, $\gamma^2 = -p$ ve $\gamma\beta = -\beta\gamma$ elde ederiz. Değişmeli olmayan bir halka ne $\mathbb{Z}$'dir ne de bir cisimde bir düzendir. Bu yüzden @thm:isog-endomorphism-classification teoreminin 2. maddesi gereğince $\operatorname{End}(E)$, 3. maddenin süpertekil bir eğri için öngördüğü gibi, bir kuaterniyon cebirinde bir düzendir. @exr:isog-deuring1941 alıştırması, $\mathbb{Z} + \mathbb{Z}\beta + \mathbb{Z}\gamma + \mathbb{Z}\beta\gamma$ üzerinde dereceyi hesaplar.

::: check chk:isog-endomorphisms
1. $y^2 = x^3 - x$ üzerinde $\alpha = 1 + [i]$ için $t$ değerini ve @thm:isog-endomorphism-classification teoreminin 1. maddesindeki ikinci dereceden denklemi bulun.
2. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için $\deg(1 - \varphi)$ değerini bulun ve neyi saydığını söyleyin.
3. $p \equiv 1 \pmod 4$ iken $\mathbb{F}_p$ üzerinde $y^2 = x^3 - x$ için $[i]$ ve $\varphi$ neden değişmeli olabilir?
:::
