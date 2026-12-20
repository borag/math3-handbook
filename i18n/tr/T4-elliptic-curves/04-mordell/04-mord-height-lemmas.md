---
title: Üç yükseklik lemması
source: content/T4-elliptic-curves/04-mordell/04-mord-height-lemmas.md
source_hash: "4c0c9031"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, naif yükseklik için iniş teoreminin (b) ve (c) özelliklerini ve @sec:mord-canonical için gereken $h(2P)$'nin bir üst sınırını ispatlar. İspatlar, toplama ve ikiye katlama formüllerini kesirler arasındaki dönüşümler olarak okur ve basamakları sayar.

## Tam sayı katsayılı bir model

$\mathbb{Q}$ üzerindeki her eliptik eğrinin elverişli biçimde bir modeli vardır. Önce uygun bir $N$ tam sayısıyla $[1/N, 0, 0, 0]$ ile ölçekleyin. Bu, her $a_i$'yi $N^i$ ile çarpar ve bütün $a_i$'leri tam sayı yapar. Sonra şunları tanımlayın:
$$ X = 4x , \qquad Y = 4(2y + a_1x + a_3) . $$
@eq:glaw-square denklemini 16 ile çarpmak şunu verir:
$$ Y^2 = X^3 + b_2X^2 + 8b_4X + 16b_6 . $$
Bu, $[\tfrac12, 0, -\tfrac{a_1}{2}, -\tfrac{a_3}{2}]$ izin verilebilir dönüşümüdür, dolayısıyla bir grup izomorfizması verir (@def:glaw-change). $y^2 + y = x^3 - x$ eğrisinde bu dönüşüm $Y^2 = X^3 - 16X + 16$ denklemini verir, bu da @sec:mord-statement kısmındaki modeldir.

Böylece $E$'nin şu olduğunu varsayabiliriz:
$$ y^2 = f(x) = x^3 + ax^2 + bx + c , \qquad a, b, c \in \mathbb{Z} , $$ {#eq:mord-integral}
burada $f$ katlı kök içermez. İniş teoremi grupla ilgilidir, bu yüzden kendi naif yüksekliği olan bir model Mordell teoremi için yeterlidir.

Naif yükseklik modelle birlikte değişir, ama yalnızca sınırlı bir miktar kadar. İzin verilebilir bir dönüşümde $x = u^2x' + r$ olur; burada $u \neq 0$ ve $r$ rasyoneldir. $u^2 = s/t$ ve $r = s'/t$ yazın; $s, s', t$ tam sayılardır. En sade biçimde $x' = p/q$ için $x = (sp + s'q)/(tq)$ olur, dolayısıyla $H(x) \leq (|s| + |s'| + |t|)H(x')$'tür. Ters dönüşüm de aynı biçimdedir. Bu yüzden $|h(x) - h(x')|$, yalnızca $u$ ve $r$'ye bağlı bir sabitle sınırlıdır. Yukarıdaki dönüşüm için $H(x)/4 \leq H(4x) \leq 4H(x)$'tir.

## Bir rasyonel noktanın biçimi

::: lemma lem:mord-shape (Bir rasyonel noktanın paydaları)
$P = (x, y)$, @eq:mord-integral eğrisinin rasyonel koordinatlı bir noktası olsun. O zaman $e > 0$ ve $\gcd(m, e) = 1$ olan ve şunu sağlayan $m$, $n$, $e$ tam sayıları vardır:
$$ x = \frac{m}{e^2} , \qquad y = \frac{n}{e^3} . $$
Ayrıca $H(x) = \max(|m|, e^2)$ ve $|n| \leq K H(x)^{3/2}$ olur; burada $K = \sqrt{1 + |a| + |b| + |c|}$.
:::

::: proof
@lem:tors-denominators lemmasının ispatı, $v$ ile $p$'nin üssü gösterilerek, her $p$ asalında geçerlidir: $v(x) < 0$ ise $v(ax^2 + bx + c) \geq 2v(x) > 3v(x)$ olur, yani $x^3$ yine baskındır. Böylece $v(x) = -2\nu_p$ ve $v(y) = -3\nu_p$ olur ve $e = \prod_p p^{\nu_p}$ bu biçimi verir.

$m/e^2$ kesri en sade biçimdedir, bu yüzden $H(x) = \max(|m|, e^2)$'dir. Denklemi $e^6$ ile çarpmak şunu verir:
$$ n^2 = m^3 + am^2e^2 + bme^4 + ce^6 , $$
ve her terimin mutlak değeri en çok, bir katsayının mutlak değeri çarpı $H(x)^3$'tür. Dolayısıyla $n^2 \leq K^2H(x)^3$'tür.
:::

Demek ki $x$ bütün noktayı denetler. Naif yüksekliğin yalnızca $x$'e bakmasının nedeni budur.

## Lemmalar

::: theorem thm:mord-height-lemmas (Yükseklik lemmaları)
$E$, @eq:mord-integral eğrisi ve $h$ de naif yükseklik olsun.

(a) Her $Q \in E(\mathbb{Q})$ için, her $P \in E(\mathbb{Q})$ için $h(P + Q) \leq 2h(P) + \kappa_Q$ olacak biçimde bir $\kappa_Q$ sabiti vardır.

(b) Her $P \in E(\mathbb{Q})$ için $h(2P) \geq 4h(P) - \kappa$ olacak biçimde bir $\kappa$ sabiti vardır.

(c) Her $P \in E(\mathbb{Q})$ için $h(2P) \leq 4h(P) + \kappa''$ olacak biçimde bir $\kappa''$ sabiti vardır.

Sabitler $a$, $b$, $c$'ye bağlıdır; $\kappa_Q$ ayrıca $Q$'ya da bağlıdır. İspat açık değerler verir.
:::

@prop:mord-finite-height ile birlikte (a) ve (b) maddeleri, iniş teoreminin (a)'dan (c)'ye kadarki özelliklerini verir.

::: proof
*(a) maddesi.* $Q = O$ için $\kappa_O = 0$ alın. $Q = (x_0, y_0)$ olsun; @lem:mord-shape gereğince $x_0 = m_0/e_0^2$ ve $y_0 = n_0/e_0^3$ yazılır. $P = (x, y) = (m/e^2, n/e^3)$ ve $P \neq \pm Q$ olsun. $P$ ile $Q$'dan geçen kirişin eğimi $\lambda = (y - y_0)/(x - x_0)$'dır ve @prop:glaw-formulas gereğince $x(P + Q) = \lambda^2 - a - x - x_0$ olur. Paydayı temizleyin ve $y^2 = f(x)$ ile $y_0^2 = f(x_0)$ eşitliklerini kullanın. Bu şunu verir:
$$ x(P + Q) = \frac{-2y_0y + x_0x^2 + (b + 2ax_0 + x_0^2)x + bx_0 + 2c}{(x - x_0)^2} . $$ {#eq:mord-add-x}
Payı ve paydayı $e^4e_0^4$ ile çarpın. Payda $(e_0^2m - m_0e^2)^2$ olur, pay ise şu olur:
$$ -2n_0e_0\,ne + m_0e_0^2\,m^2 + (be_0^4 + 2am_0e_0^2 + m_0^2)\,me^2 + (bm_0e_0^2 + 2ce_0^4)\,e^4 . $$
İkisi de tam sayıdır. $H = H(P)$ yazın; yani $|m| \leq H$, $e^2 \leq H$ ve $|n| \leq KH^{3/2}$. O zaman $m$, $e^2$ ve $ne$ cinsinden her tek terimlinin mutlak değeri en çok, katsayısının mutlak değeri çarpı $H^2$'dir. Bir kesrin yüksekliği, onu gösteren herhangi bir pay ile paydanın büyüğünden fazla değildir, dolayısıyla $H(P + Q) \leq C_QH^2$ olur; burada
$$ C_Q = \max\bigl(2|n_0|e_0K + |m_0|e_0^2 + |be_0^4 + 2am_0e_0^2 + m_0^2| + |bm_0e_0^2 + 2ce_0^4| ,\ (e_0^2 + |m_0|)^2\bigr) . $$
Üç nokta kalır: $P = O$, $P = Q$ ve $P = -Q$. Bunlarda $h(P + Q)$ sırasıyla $h(Q)$, $h(2Q)$ ve 0'dır. Böylece
$$ \kappa_Q = \max\bigl(\log C_Q,\ h(Q),\ h(2Q) - 2h(Q)\bigr) $$
her $P$ için işe yarar.

*(b) maddesi.* $P = (x, y)$ ve $y \neq 0$ olsun; böylece $2P \neq O$ olur. Teğetin eğimi $\lambda = f'(x)/(2y)$'dir ve $x(2P) = \lambda^2 - a - 2x$'tir. Paydada $4y^2 = 4f(x)$ ile bu şu olur:
$$ x(2P) = \frac{f'(x)^2 - (8x + 4a)f(x)}{4f(x)} = \frac{\Phi(x, 1)}{\Psi(x, 1)} , $$
burada $\Phi$ ve $\Psi$ şu dördüncü dereceden ikili formlardır:
$$ \Phi(X, Z) = X^4 - 2bX^2Z^2 - 8cXZ^3 + (b^2 - 4ac)Z^4 , \qquad \Psi(X, Z) = 4Z(X^3 + aX^2Z + bXZ^2 + cZ^3) . $$ {#eq:mord-phi-psi}
$x = m/e^2$ için, formlar dördüncü dereceden homojen olduğundan $x(2P) = \Phi(m, e^2)/\Psi(m, e^2)$ olur; bu, tam sayıların bir kesridir.

İlk olarak, $\Phi$ ile $\Psi$'nin ortak çarpanı yoktur. $f$'nin $e_1, e_2, e_3$ köklerinin ürettiği cisim üzerinde $\Psi$'nin çarpanları $Z$ ve $X - e_iZ$'dir. Ama $\Phi(1, 0) = 1$ ve $f$'nin katlı kökü olmadığından $\Phi(e_i, 1) = f'(e_i)^2 \neq 0$.

Sonra, kübik ikili form çiftlerinden yedinci dereceden ikili formlara giden $L(u, v) = u\Phi + v\Psi$ doğrusal dönüşümünü ele alın. İki uzayın da $\mathbb{Q}$ üzerinde boyutu 8'dir. $u\Phi = -v\Psi$ ise $\Phi$, $v\Psi$'yi böler, dolayısıyla $\Phi$, $v$'yi böler ve derece nedeniyle $v = 0$ olur. Yani $L$ birebirdir ve tam sayı elemanlı $8 \times 8$ matrisi $S$'nin determinantı $R \neq 0$'dır. Devrik alma farkıyla bu, A5'in Sylvester matrisidir (@exr:splf-sylvester) ve $R$, $\Phi$ ile $\Psi$'nin form olarak resültantıdır. $S$'nin ek matrisi tam sayı elemanlıdır ve $\operatorname{adj}(S)S = R \cdot I$ sağlar. Dolayısıyla tam sayı katsayılı ve şunu sağlayan $f_1, g_1, f_2, g_2$ kübik ikili formları vardır:
$$ f_1\Phi + g_1\Psi = R\,Z^7 , \qquad f_2\Phi + g_2\Psi = R\,X^7 . $$ {#eq:mord-sylvester}
$X = m$ ve $Z = e^2$ koyun. $\Phi(m, e^2)$ ile $\Psi(m, e^2)$'nin bir ortak böleni $g$, $Re^{14}$ ve $Rm^7$'yi böler; $\gcd(m, e) = 1$ olduğundan $R$'yi de böler. Öte yandan, bir $F$ formunun katsayılarının mutlak değerlerinin toplamına $s(F)$ deyin. O zaman @eq:mord-sylvester şunu verir:
$$ |R|\,H^7 = |R|\max(|m|^7, e^{14}) \leq C\,H^3\max\bigl(|\Phi(m, e^2)|, |\Psi(m, e^2)|\bigr) , $$
burada $C = \max(s(f_1) + s(g_1), s(f_2) + s(g_2))$. $g \leq |R|$ ile bölmek $H(2P) \geq H^4/C$ eşitsizliğini verir, yani $h(2P) \geq 4h(P) - \log C$.

$y = 0$ olan noktalar $O$ ve mertebesi 2 olan $T$ noktalarıdır; bunlarda $h(2T) = 0$'dır. Böylece
$$ \kappa = \max\bigl(\log C,\ 4h(T) \text{ şu rasyonel noktalar için: } T \text{, mertebesi } 2\bigr) $$
her $P$ için işe yarar.

*(c) maddesi.* $y \neq 0$ için aynı kesir $H(2P)$'yi yukarıdan sınırlar: $|\Phi(m, e^2)| \leq (1 + 2|b| + 8|c| + |b^2 - 4ac|)H^4$ ve $|\Psi(m, e^2)| \leq 4(1 + |a| + |b| + |c|)H^4$. Dolayısıyla $\kappa''$, büyük olan katsayının logaritması olabilir. $y = 0$ için $h(2P) = 0$'dır.
:::

Demek ki ikiye katlama fazla sadeleşme yapamaz: $x(2P)$'nin payı ile paydasının ortak çarpanı, sabit $R$ tam sayısını böler.

::: example ex:mord-double-three-five (y^2 = x^3 - 2 eğrisinde ikiye katlama)
Burada $a = b = 0$ ve $c = -2$; dolayısıyla $\Phi = X^4 + 16XZ^3$ ve $\Psi = 4X^3Z - 8Z^4$. $P = (3, 5)$ için $\Phi(3, 1) = 129$ ve $\Psi(3, 1) = 100$, yani $2P$'nin $x$ değeri $\tfrac{129}{100}$'dür; bu, @prop:cubc-fermat-tangent ile uyumludur. Determinant $R = 2\,985\,984 = 1728^2$ ve bu eğri için $\Delta = -1728$. (c) maddesindeki sınır $\kappa'' = \log 17$'dir.
:::

Genel olarak @eq:mord-integral modeli için $R = \Delta^2$ olur; burada $\Delta = 16\operatorname{disc}(f)$'dir; ama ispat yalnızca $R \neq 0$ olmasını kullanır. $y^2 = x^3 - x$ için $R = 4096 = 64^2$ bulunur.

::: check chk:mord-height-lemmas
1. $Q = (3, 5)$ için $y^2 = x^3 - 2$ eğrisinde @eq:mord-add-x eşitliğini kullanarak $x(P + Q)$'yu $x$ ve $y$'nin fonksiyonu olarak bulun.
2. $\Phi$ ve $\Psi$'nin ortak çarpanı olmadığının ispatında $\Phi(1, 0) = 1$ eşitliğine neden ihtiyaç vardır?
3. $\kappa$ neden mertebesi 2 olan $T$ noktaları için $4h(T)$ değerlerini içerir?
:::
