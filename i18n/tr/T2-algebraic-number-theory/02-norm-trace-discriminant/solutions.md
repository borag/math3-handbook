---
title: "Çözümler"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/solutions.md
source_hash: "612048c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nrmd-opening
1. $z = r + s\sqrt5$ için izler $\operatorname{Tr}(z) = 2r$ ve $\operatorname{Tr}(z\sqrt5) = 10s$'dir. Demek ki $r$, $\tfrac12$'nin, $s$ ise $\tfrac1{10}$'un bir katıdır; geriye $2 \cdot 10 = 20$ sayı kalır. Bunların arasındaki tam sayılar $0$ ve $\frac{1 + \sqrt5}{2}$'dir, çünkü $\mathcal{O}_K = \mathbb{Z}\bigl[\frac{1 + \sqrt5}{2}\bigr]$'dir (A7, @prop:intx-quadratic).
2. Tanım gereğince $3b = 1 + \theta + \theta^2$'dir. $b$'yi çıkarın.
3. $283$ sayısı bir asaldır, dolayısıyla $1$'den büyük kare çarpanı yoktur. Liste bir tam sayıyı eksik bıraksaydı $m > 1$ olan bir $m^2$ karesi $283$'ü bölerdi. Demek ki paragraf, listenin $\mathcal{O}_K$'nin bir tabanı olduğunu düşündürür. İspat @cor:nrmd-squarefree sonucudur.
:::

::: answer chk:nrmd-norm
1. $\mathbb{Q}(\sqrt7)$ içinde norm $4 - 7 = -3$ ve iz $4$'tür. $\mathbb{Q}(\sqrt7, i)$ cisminin $\mathbb{Q}(\sqrt7)$ üzerindeki derecesi 2'dir, dolayısıyla norm $(-3)^2 = 9$ ve iz $2 \cdot 4 = 8$'dir.
2. Evet. Norm $25 - 24 = 1$, ters ise $5 - 2\sqrt6$'dır.
3. Norm çarpımsaldır ve $\operatorname{N}(6) = 6^3$'tür. Demek ki $\operatorname{N}(6/\alpha) = 216/6 = 36$'dır. @prop:nrmd-units gereğince $6/\alpha$ sayısı $K$'nin bir tam sayısıdır.
4. @eq:nrmd-cubic-form gereğince $\operatorname{N}(1 + \theta) = 1 + 2 = 3$'tür, dolayısıyla $1 + \theta$ bir birim değildir. $\operatorname{N}(1 + \theta + \theta^2) = 1 + 2 + 4 - 6 = 1$'dir, dolayısıyla bu bir birimdir. $\operatorname{N}(1 - \theta^2) = 1 - 4 = -3$'tür, dolayısıyla $1 - \theta^2$ bir birim değildir.
:::

::: answer chk:nrmd-basis
1. İzler $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\sqrt{-5}) = 0$ ve $\operatorname{Tr}(-5) = -10$'dur, determinant ise $2 \cdot (-10) - 0 = -20$'dir. Gömmelerin matrisinin satırları $(1, \sqrt{-5})$ ve $(1, -\sqrt{-5})$'tir. Determinantı $-2\sqrt{-5}$'tir ve bunun karesi $-20$'dir.
2. Taban değişikliğinin determinantı $1 \cdot 1 \cdot 2 = 2$'dir. Demek ki diskriminant $4 \cdot (-23) = -92$'dir.
3. Alan $\sqrt{\operatorname{disc}(1, \sqrt3)} = \sqrt{12} = 2\sqrt3$'tür.
4. Hayır. @eq:nrmd-change gereğince diskriminant, $m = \lvert\det P\rvert$ olmak üzere $5m^2$'dir; burada $P$, tabanı $1, \omega$ cinsinden ifade eden tam sayı elemanlı matristir. $15 = 5m^2$'nin ise $\mathbb{Z}$ içinde çözümü yoktur.
:::

::: answer chk:nrmd-polynomial
1. $n = 3$, $a = 0$ ve $b = -10$ ile formül $(-1)^3 \cdot 27 \cdot 100 = -2700$ verir.
2. @eq:nrmd-norm-linear gereğince $\operatorname{N}(2 - a) = f(2) = 5$, dolayısıyla $\operatorname{N}(a - 2) = (-1)^3 \cdot 5 = -5$ olur. Aynı biçimde $\operatorname{N}(-1 - a) = f(-1) = -1$ ve $\operatorname{N}(a + 1) = 1$ olur. Demek ki $a + 1$, @prop:nrmd-units gereğince bir birimdir.
3. $a$'nın kuvvetleri ile $a + 5$'in kuvvetleri aynı grubu gerer. Başka bir neden, köklerin farklarının değişmemesidir.
:::

::: answer chk:nrmd-index
1. $\mathbb{Z}[2\sqrt2] = \mathbb{Z} + \mathbb{Z} \cdot 2\sqrt2$'nin $\mathbb{Z}[\sqrt2]$ içindeki indeksi $2$'dir ve diskriminantı $4 \cdot 8 = 32$'dir.
2. $1125 = 3^2 \cdot 5^3$'ün kare bölenleri $1$, $9$, $25$ ve $225$'tir. Demek ki $d_K$; $1125$, $125$, $45$ ve $5$ sayılarından biridir.
3. $b$ çift sayı olduğunda bu, indeksi $2$ olan bir düzen olan $\mathbb{Z}[2i]$ halkasıdır. $a$'nın çift sayı olduğu küme birimli bir halka değildir, çünkü $1$ onun içinde değildir.
4. $1, 2a, 4a^2$ tabanı $1, a, a^2$'den, determinantı $8$ olan bir matrisle elde edilir. Demek ki diskriminant $64$ katına çıkar ve $2a$'nın indeksi $a$'nın indeksinin $8$ katıdır.
:::

::: answer chk:nrmd-finding
1. $1 + 3 + 9 + 27 = 40$.
2. $81 = 3^4$'tür, dolayısıyla indeksi yalnızca $3$ bölebilir. $a + 1$ sayısı, $3$'te bir Eisenstein polinomu olan $(x - 1)^3 - 3(x - 1) + 1 = x^3 - 3x^2 + 3$'ün bir köküdür. @lem:nrmd-eisenstein gereğince $3$, $\mathbb{Z}[a + 1] = \mathbb{Z}[a]$'nın indeksini bölmez.
3. $h = 17$ ve $k = 1$ olmak üzere $17 \equiv -1 \pmod 9$'dur. Taban $1, \theta, (1 - \theta + \theta^2)/3$'tür ve $d_K = -3 \cdot 17^2 = -867$'dir.
4. $m \not\equiv \pm1 \pmod 9$ olan karesiz $m$ için. 1. durumda $\theta$'nın indeksi $k$, 2. durumda ise $3k$'dir.
:::

::: answer chk:nrmd-stickelberger
1. $x^5 - 2$ polinomunun yalnız bir gerçek kökü vardır, dolayısıyla $r_1 = 1$ ve $r_2 = 2$'dir. İşaret pozitiftir.
2. $r_2$ tek sayıdır ve $2r_2 \le 4$'tür, dolayısıyla $r_2 = 1$ ve $r_1 = 2$'dir. İki gerçek gömme vardır.
3. $152 = 2^3 \cdot 19$'dur, dolayısıyla indeks $1$ ya da $2$'dir. $-38 \equiv 2 \pmod 4$ olduğundan indeks tek sayıdır. Demek ki $1$'dir.
4. $a_1, a_2, a_3$ kökleriyle $P + N$ toplamı $(a_1 + a_2 + a_3)(a_1a_2 + a_1a_3 + a_2a_3) - 3a_1a_2a_3$'tür. İlk çarpan $0$'dır ve köklerin çarpımı $-c$'dir. Demek ki $P + N = 3c$ olur.
:::

::: answer chk:nrmd-composite
1. $5$ ve $13$ diskriminantları aralarında asaldır ve $\sqrt{13} \notin \mathbb{Q}(\sqrt5)$ olduğundan derece $4$'tür. $\omega = \frac{1 + \sqrt5}{2}$ ve $\omega' = \frac{1 + \sqrt{13}}{2}$ olmak üzere $1, \omega, \omega', \omega\omega'$ bir tam tabandır. Diskriminant $5^2 \cdot 13^2 = 4225$'tir.
2. $3$ ve $2$ dereceleri aralarında asaldır, dolayısıyla derece $6$'dır (A5, @prop:fext-compositum-degree). $-108$ ve $5$ diskriminantları aralarında asaldır. Demek ki $d = (-108)^2 \cdot 5^3 = 1\,458\,000$'dir.
3. $-4$ ve $12$ diskriminantlarının ortak çarpanı $4$'tür. Cisim $\sqrt{-3}$'ü de içerir ve $\mathbb{Q}(\sqrt{-3})$'ün diskriminantı $-3$'tür. $\mathbb{Q}(i)$ ve $\mathbb{Q}(\sqrt{-3})$ alt cisimleri varsayımları sağlar ve diskriminant $(-4)^2 \cdot (-3)^2 = 144$'tür.
:::

## Alıştırmalar

::: solution exr:nrmd-one-plus
@eq:nrmd-cubic-form formülünde $a = b = 1$ ve $c = 0$ ile $\operatorname{N}(1 + \theta) = 1 + 2 = 3$ olur. İz $\operatorname{Tr}(1) + \operatorname{Tr}(\theta) = 3 + 0 = 3$'tür.

$y = 1 + \theta$ sayısı $(y - 1)^3 = 2$'yi, yani $y^3 - 3y^2 + 3y - 3 = 0$'ı sağlar. Bu, minimal polinomdur, çünkü $y$, $K$'yi üretir ve derecesi 3'tür. Köklerin toplamı $3$, çarpımı da $3$'tür.
:::

::: solution exr:nrmd-not-defined
1. Cismin derecesi 2'dir, dolayısıyla bir tabanın iki elemanı vardır ve tanım yalnızca bir taban içindir. Üç sayı doğrusal bağımlıdır: $5 = 5 \cdot 1$.
2. İzler matrisi köşegendir ve $\operatorname{Tr}(5\sqrt3) = 0$ olduğundan elemanları $\operatorname{Tr}(1) = 2$ ve $\operatorname{Tr}(75) = 150$'dir. Demek ki diskriminant $300$'dür. $3 \equiv 3 \pmod 4$ olduğundan burada $d_K = 12$'dir. Demek ki $300 = 5^2 \cdot 12$'dir ve indeks $5$'tir.
:::

::: solution exr:nrmd-cubic-formula
$n = 3$ için işaret $(-1)^3$'tür ve $\operatorname{disc}(x^3 + ax + b) = -(27b^2 + 4a^3) = -4a^3 - 27b^2$ olur. A5'in $x^3 + a'x^2 + b'x + c'$ için olan formülünde $a' = 0$, $b' = a$, $c' = b$ koyarız. $a'$ içeren terimler sıfır olur ve $-4a^3 - 27b^2$ kalır.

$x^3 - 3x + b$ için diskriminant $108 - 27b^2 = 27(4 - b^2)$'dir. $b = -1$, $0$ ve $1$ için pozitiftir. $b = \pm 2$ için $0$'dır.
:::

::: solution exr:nrmd-unit-test
$2 + \sqrt3$'ün normu $4 - 3 = 1$'dir. Demek ki tersi $2 - \sqrt3$ olan bir birimdir. $1 + \sqrt3$'ün normu $1 - 3 = -2$'dir, dolayısıyla bir birim değildir. $\frac{\sqrt3 - 1}{2}$ tersinin normu $-\tfrac12$'dir, dolayısıyla cismin bir tam sayısı değildir.
:::

::: solution exr:nrmd-units
1. $\sigma_1, \dots, \sigma_n$, $K$'nin gömmeleri olsun; burada $\sigma_1$, $K \subset \mathbb{C}$ kapsama dönüşümüdür. @eq:nrmd-absolute gereğince $\operatorname{N}(\alpha)/\alpha = \sigma_2(\alpha) \cdots \sigma_n(\alpha)$ olur. Her $\sigma_i(\alpha)$, $\alpha$'nın tam sayı katsayılı monik polinomunun bir köküdür, dolayısıyla çarpım bir cebirsel tam sayıdır. $n = 1$ için çarpım boştur ve $1$'e eşittir. Sol taraf $K$'nin içindedir, çünkü $\operatorname{N}(\alpha) \in \mathbb{Q}$'dur ve $\alpha \in K$, $0$ değildir. Demek ki $\operatorname{N}(\alpha)/\alpha \in \mathcal{O}_K$ olur.
2. $\alpha, \beta \in \mathcal{O}_K$ olmak üzere $\alpha\beta = 1$ olsun. O zaman $\operatorname{N}(\alpha)\operatorname{N}(\beta) = \operatorname{N}(1) = 1$ olur ve iki çarpan da $\mathbb{Z}$'nin içindedir. Demek ki $\operatorname{N}(\alpha)$, $1$ ya da $-1$'dir.
3. $e = 1$ ya da $e = -1$ olmak üzere $\operatorname{N}(\alpha) = e$ olsun. 1. madde gereğince $e/\alpha$, $\mathcal{O}_K$'nin içindedir; $1/\alpha = e \cdot (e/\alpha)$ da öyledir.
:::

::: solution exr:nrmd-biquadratic
1. $\sqrt2$'yi sabit bırakan ve $\sqrt3$'ün işaretini değiştiren otomorfizma $\sqrt6$'nın işaretini de değiştirir. Demek ki $\alpha$'nın $\mathbb{Q}(\sqrt2)$'ye izi $2a + 2b\sqrt2$'dir. Aynı biçimde $\mathbb{Q}(\sqrt3)$'e ve $\mathbb{Q}(\sqrt6)$'ya izler $2a + 2c\sqrt3$ ve $2a + 2d\sqrt6$'dır. Bunlar @prop:nrmd-embeddings gereğince bu cisimlerin tam sayılarıdır ve tam sayılar halkaları $\mathbb{Z}[\sqrt2]$, $\mathbb{Z}[\sqrt3]$ ve $\mathbb{Z}[\sqrt6]$'dır. Demek ki $2a, 2b, 2c, 2d \in \mathbb{Z}$ olur.
2. $A = 2a$, $B = 2b$, $C = 2c$, $D = 2d$ yazın. $\mathbb{Q}(\sqrt2)$'ye norm şudur:
$$ (a + b\sqrt2)^2 - 3(c + d\sqrt2)^2 = \tfrac14\bigl( A^2 + 2B^2 - 3C^2 - 6D^2 \bigr) + \tfrac12\bigl( AB - 3CD \bigr)\sqrt2 , $$
ve $\mathbb{Z}[\sqrt2]$'nin içindedir. Demek ki $A^2 + 2B^2 - 3C^2 - 6D^2 \equiv 0 \pmod 4$ ve $AB \equiv CD \pmod 2$ olur. $2$ modülünde birinci koşul $A \equiv C$ verir. İkisinin de tek sayı olduğunu varsayalım. O zaman ikinci koşul gereğince $B \equiv D \pmod 2$, dolayısıyla $2B^2 - 6D^2 \equiv 2(B^2 + D^2) \equiv 0 \pmod 4$ olur. Ama $A^2 - 3C^2 \equiv 1 - 3 \equiv 2 \pmod 4$'tür, çelişki. Demek ki $A$ ve $C$ çift sayıdır ve $a, c \in \mathbb{Z}$ olur. O zaman birinci koşul $2B^2 - 6D^2 \equiv 0 \pmod 4$, dolayısıyla $B \equiv D \pmod 2$ verir.
3. $\beta = \frac{\sqrt2 + \sqrt6}{2}$ olsun. 2. madde gereğince, tam sayı katsayılarla şunu yazabiliriz:
$$ \alpha = a + c\sqrt3 + \frac{B\sqrt2 + D\sqrt6}{2} = a + \frac{B - D}{2}\sqrt2 + c\sqrt3 + D\beta $$
$1, \sqrt2, \sqrt3, \beta$ sayılarının dördü de cismin tam sayısıdır, çünkü $\beta$, $x^4 - 4x^2 + 1$'in bir köküdür. $\mathbb{Q}$ üzerinde doğrusal bağımsızdırlar. Demek ki bir tam tabandırlar.
:::

::: solution exr:nrmd-minus-283
$2$ modülünde polinom $x^4 + x + 1$'dir. $\mathbb{F}_2$ içinde kökü yoktur. $\mathbb{F}_2$ üzerindeki biricik indirgenemez ikinci dereceden polinom $x^2 + x + 1$'dir ve karesi $x^4 + x^2 + 1$'dir. Demek ki $x^4 + x + 1$ indirgenemezdir ve $x^4 - x - 1$, $\mathbb{Q}$ üzerinde indirgenemezdir (A4, @thm:irrt-mod-p).

@eq:nrmd-trinomial gereğince, $n = 4$ ve $a = b = -1$ ile, diskriminant $(-1)^6(256 \cdot (-1) - 27) = -283$'tür. $283$ sayısı asaldır, çünkü $2, 3, 5, 7, 11, 13$ onu bölmez ve $17^2 = 289$'dur. Demek ki diskriminant karesizdir ve @cor:nrmd-squarefree gereğince $\mathcal{O}_K = \mathbb{Z}[a]$ ve $d_K = -283$ olur.

İşaret negatiftir, dolayısıyla @prop:nrmd-sign gereğince $r_2$ tek sayıdır. $r_1 + 2r_2 = 4$ olduğundan $r_2 = 1$ ve $r_1 = 2$ olur. Polinomun iki gerçek kökü vardır.
:::

::: solution exr:nrmd-sign
Gömmeleri, $\sigma_1, \dots, \sigma_{r_1}$ gerçek olacak ve ötekiler $r_2$ tane karmaşık eşlenik gömme çifti oluşturacak biçimde sıralayın. $\overline{S}$'nin elemanları $\overline{\sigma_i(w_j)}$'lerdir. Demek ki $\overline{S}$, her çiftin iki satırının yerini değiştirdiğimizde $S$'den elde edilir. Her yer değiştirme determinantın işaretini değiştirir ve $\overline{\det S} = \det\overline{S} = (-1)^{r_2}\det S$ olur.

$\det S$ sayısı $0$ değildir, çünkü karesi bir tabanın diskriminantıdır. $r_2$ çift sayı ise $\det S$ gerçektir ve karesi pozitiftir. $r_2$ tek sayı ise $\overline{\det S} = -\det S$'dir, dolayısıyla gerçek bir $y \neq 0$ ile $\det S = iy$ olur ve $-y^2$ karesi negatiftir. @prop:nrmd-square gereğince bu kare $\operatorname{disc}(w_1, \dots, w_n)$'dir. Bir tam taban, $d_K$ hakkındaki ifadeyi verir.
:::

::: solution exr:nrmd-one-minus-zeta
1. $\zeta$'nın minimal polinomu $\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$'dir. @eq:nrmd-norm-linear gereğince $\operatorname{N}(1 - \zeta) = \Phi_5(1) = 5$ olur.
2. Oran $1 + \zeta$'dır, yani $K$'nin bir tam sayısıdır. @eq:nrmd-norm-linear gereğince $\operatorname{N}(-1 - \zeta) = \Phi_5(-1) = 1$'dir ve derece çift sayıdır, dolayısıyla $\operatorname{N}(1 + \zeta) = 1$ olur. @prop:nrmd-units gereğince bir birimdir. $\Phi_5(\zeta) = 0$'dan şunu elde ederiz:
$$ (1 + \zeta)(\zeta + \zeta^3) = \zeta + \zeta^2 + \zeta^3 + \zeta^4 = -1 , $$
dolayısıyla ters $-\zeta - \zeta^3$'tür.
3. Birinci madde gereğince $5 = (1 - \zeta)(1 - \zeta^2)(1 - \zeta^3)(1 - \zeta^4)$ olur. $1 \le j \le 4$ olmak üzere her $(1 - \zeta^j)/(1 - \zeta) = 1 + \zeta + \dots + \zeta^{j-1}$ oranı $K$'nin bir tam sayısıdır. Normu $5/5 = 1$'dir, çünkü $1 - \zeta^j$, $1 - \zeta$'nın bir eşleniğidir. Demek ki bir birimdir ve bir $u$ birimiyle $5 = (1 - \zeta)^4u$ olur.
:::

::: solution exr:nrmd-cube-root-12
$\theta' = \theta^2/2$ sayısı $\theta'^3 = 144/8 = 18$'i sağlar, dolayısıyla $K$'nin bir tam sayısıdır. $\Lambda = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}\theta'$ olsun. $1, \theta, \theta^2$'nin diskriminantı @eq:nrmd-trinomial gereğince $-27 \cdot 144$'tür, dolayısıyla $1, \theta, \theta'$'nünki $-27 \cdot 144/4 = -972 = -2^2 \cdot 3^5$'tir. $\Lambda$'nın indeksini yalnızca $2$ ve $3$ bölebilir.

$x^3 - 12$ polinomu $3$'te bir Eisenstein polinomudur, dolayısıyla $3$, $\mathbb{Z}[\theta]$'nın indeksini bölmez. $\theta^2 = 2\theta'$ olduğundan $\mathbb{Z}[\theta]$ halkası $\Lambda$'nın içindedir ve $3$, $\Lambda$'nın indeksini bölmez. $x^3 - 18$ polinomu $2$'de bir Eisenstein polinomudur, dolayısıyla $2$, $\mathbb{Z}[\theta']$'nün indeksini bölmez. $\theta'^2 = \theta^4/4 = 3\theta$ olduğundan $\mathbb{Z}[\theta']$ halkası da $\Lambda$'nın içindedir ve $2$, $\Lambda$'nın indeksini bölmez. Demek ki indeks $1$'dir. $1, \sqrt[3]{12}, \sqrt[3]{18}$ bir tam tabandır ve $d_K = -972$'dir.
:::

::: solution exr:nrmd-trinomial
@prop:nrmd-power-basis önermesinin ispatı gereğince $\operatorname{disc} f = (-1)^{n(n-1)/2}\prod_i f'(a_i)$ olur. Bu adım yalnızca $f(x)$'in $\mathbb{C}$ üzerindeki çarpanlara ayrılışını kullanır, dolayısıyla $f(x)$'in indirgenemez olması gerekmez. Şunu göstermeliyiz:
$$ \prod_{i=1}^n f'(a_i) = n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n . $$

1. $b \neq 0$ ise $0$ bir kök değildir. $a_i^n = -a\,a_i - b$'den şunu elde ederiz:
$$ a_if'(a_i) = na_i^n + a\,a_i = -na\,a_i - nb + a\,a_i = -(n - 1)a\,a_i - nb . $$
2. $a \neq 0$ ve $b \neq 0$ olsun ve $c = (n - 1)a$ koyun. O zaman şu geçerlidir:
$$ \prod_i a_if'(a_i) = \prod_i c\Bigl( -\frac{nb}{c} - a_i \Bigr) = c^n f\Bigl( -\frac{nb}{c} \Bigr) = (-1)^nn^nb^n - \frac{ac^n nb}{c} + c^nb . $$
$a/c = 1/(n - 1)$ olduğundan son iki terim $c^nb\bigl(1 - \frac{n}{n-1}\bigr) = -\frac{c^nb}{n-1} = -(n - 1)^{n-1}a^nb$'dir. Köklerin çarpımı $(-1)^nb$'dir. Ona böler ve istediğimiz gibi $n^nb^{n-1} - (-1)^n(n - 1)^{n-1}a^n$ elde ederiz. $a = 0$ için $-nb$ sayılarının çarpımı $(-1)^nn^nb^n$'dir ve bölme $n^nb^{n-1}$ verir.
3. $b = 0$ olsun, yani $f(x) = x(x^{n-1} + a)$ olsun. Bir kök $0$'dır ve $f'(0) = a$'dır. Bu, $n = 2$ için de geçerlidir. Öteki $n - 1$ kök $a_i^{n-1} = -a$'yı sağlar, dolayısıyla $f'(a_i) = na_i^{n-1} + a = -(n - 1)a$ olur. Çarpım $a \cdot (-1)^{n-1}(n - 1)^{n-1}a^{n-1}$'dir; bu, $b = 0$ için formüldür.
:::

::: solution exr:nrmd-pure-cubic
$\theta'^2 = \theta^4/k^2 = m\theta/k^2 = h\theta$, $\theta\theta' = m/k = hk$ ve $\theta^2 = k\theta'$ olur. $1, \theta, \theta'$ sayılarının üçü de $K$'nin tam sayısıdır, çünkü $\theta'^3 = h\theta\theta' = h^2k$'dir. Doğrusal bağımsızdırlar.

1. $\theta$ ve $\theta'$'nün izleri $0$'dır. Demek ki çarpımların izlerinin matrisi şudur:
$$ \begin{pmatrix} 3 & 0 & 0 \\ 0 & 0 & 3hk \\ 0 & 3hk & 0 \end{pmatrix} , \qquad \text{determinantı } -27h^2k^2 . $$
2. Yukarıdaki formüller $\Lambda$'nın bir halka olduğunu gösterir, dolayısıyla $\mathbb{Z}[\theta]$ ve $\mathbb{Z}[\theta']$'nü içerir. $p \mid h$ olsun. O zaman $p \nmid k$'dir ve $p$, $hk^2$'yi tam bir kez böler. Demek ki $x^3 - hk^2$, $p$'de bir Eisenstein polinomudur ve @lem:nrmd-eisenstein gereğince $p$, $[\mathcal{O}_K : \mathbb{Z}[\theta]]$'yı bölmez. $\Lambda$'nın indeksi bunun bir bölenidir. $p \mid k$ ise aynı argüman $\theta'$ ve $x^3 - h^2k$ için geçerlidir.
3. $(x + m)^3 - m = x^3 + 3mx^2 + 3m^2x + (m^3 - m)$ olur. $m^3 \equiv m \pmod 3$ olduğundan $3$ asalı daha düşük dereceli üç katsayıyı böler. $3 \nmid m$ ise, $m \equiv 1$ ya da $-1 \pmod 3$ olmasına göre, $m^3 \equiv 1$ ya da $-1 \pmod 9$ olur. Demek ki ancak ve ancak $m \equiv \pm1 \pmod 9$ ise $9 \mid m^3 - m$ olur. Öteki bütün durumlarda polinom $3$'te bir Eisenstein polinomudur.

   *1. durum.* $m \not\equiv \pm1 \pmod 9$ olsun. $\Lambda$'nın indeksini bölebilen asallar $3$ ve $hk$'nin asallarıdır. $3 \mid m$ ise 2. madde hepsini dışlar. $3 \nmid m$ ise $\theta - m$'nin polinomu $3$'te bir Eisenstein polinomudur, dolayısıyla $3$, $\mathbb{Z}[\theta - m] = \mathbb{Z}[\theta]$'nın indeksini bölmez. Demek ki indeks $1$'dir ve $d_K = -27h^2k^2$ olur.
4. *2. durum.* $m \equiv \varepsilon \pmod 9$ olsun. O zaman $\eta^3 = \varepsilon m \equiv 1 \pmod 9$ olur ve $t$ bir tam sayıdır. $u = \eta - 1$ koyun; böylece $(1 + u)^3 = 1 + 9t$, yani $u^3 + 3u^2 + 3u = 9t$ olur. $u^2 = 3\nu$ ile bu, $3\nu u + 9\nu + 3u = 9t$, yani $u(\nu + 1) = 3(t - \nu)$ olur. Bu denklemin karesi $3\nu(\nu + 1)^2 = 9(t - \nu)^2$'dir. $3$'e böler ve terimleri toplarız:
$$ \nu^3 + 2\nu^2 + \nu = 3t^2 - 6t\nu + 3\nu^2 , \qquad \nu^3 - \nu^2 + (1 + 6t)\nu - 3t^2 = 0 . $$
Demek ki $\nu$, $K$'nin bir tam sayısıdır ve şu sayı da öyledir:
$$ k(\nu + \eta) = \frac{k(1 + \eta + \eta^2)}{3} = \frac{k + \varepsilon k\theta + k^2\theta'}{3} , $$
çünkü $\eta^2 = \theta^2 = k\theta'$'dür. Şimdi $3 \nmid k$'dir, dolayısıyla $k^2 - 1$, $3$ ile bölünebilir. $\frac{k^2 - 1}{3}\theta'$'nü çıkarır ve şu tam sayıyı buluruz:
$$ \beta = \frac{k + \varepsilon k\theta + \theta'}{3} . $$
Tabanı $1, \theta, \beta$ olan $\Lambda'$ kafesi $\theta' = 3\beta - k - \varepsilon k\theta$'yı içerir, dolayısıyla $\Lambda$'yı içerir. $1, \theta, \theta'$'nden $1, \theta, \beta$'ya geçişin determinantı $\tfrac13$'tür, dolayısıyla $\operatorname{disc}(1, \theta, \beta) = -27h^2k^2/9 = -3h^2k^2$ olur. $hk$'nin asalları $\Lambda'$'nün indeksini bölmez, çünkü bu indeks $\Lambda$'nın indeksini böler. $3$ asalı onu bölmez, çünkü $3 \nmid hk$'dir ve dolayısıyla $9 \nmid 3h^2k^2$ olur. Demek ki indeks $1$'dir. $\theta' = \theta^2/k$ olduğundan bu, önermenin 2. maddesidir.
:::

::: solution exr:nrmd-no-sum
1. Rasyonel $p, y, q, z$ ile $a = p + yi$ ve $b = q + z\omega$ yazın. O zaman $\alpha = (p + q) + yi + z\omega$ olur. $1, i, \omega, i\omega$ tam tabanındaki koordinatları $p + q$, $y$, $z$ ve $0$'dır. Demek ki bunlar tam sayılardır.
2. $\alpha$'nın eşlenikleri $i$ ve $\sqrt5$'in işaretlerinden gelir. Altı farkları, işaret farkıyla, ikişer kez $2yi$ ve $z\sqrt5$, birer kez de $z\sqrt5 + 2yi$ ve $z\sqrt5 - 2yi$'dir. Son ikisinin çarpımı $5z^2 + 4y^2$'dir. Demek ki diskriminant şudur:
$$ (2yi)^4 (z\sqrt5)^4 (4y^2 + 5z^2)^2 = 16y^4 \cdot 25z^4 \cdot (4y^2 + 5z^2)^2 = 400\,\bigl(y^2z^2(4y^2 + 5z^2)\bigr)^2 . $$
$y = 0$ ya da $z = 0$ ise $0$'dır ve $\alpha$, $M$'yi üretmez. Değilse $y^2 \ge 1$ ve $z^2 \ge 1$'dir ve @thm:nrmd-index gereğince $\alpha$'nın indeksi $y^2z^2(4y^2 + 5z^2) \ge 9$ olur. Her iki durumda $\mathcal{O}_M \neq \mathbb{Z}[\alpha]$ olur.
3. $\gamma = i\omega$ için $\gamma^2 = -\omega^2 = -\omega - 1$ olur. $\omega + 1$ sayısı $x^2 - 3x + 1$'in bir köküdür, dolayısıyla $\gamma$, $x^4 + 3x^2 + 1$'in bir köküdür. Kuvvetler $1$, $\gamma = i\omega$, $\gamma^2 = -1 - \omega$ ve $\gamma^3 = -i\omega^3 = -i(2\omega + 1) = -i - 2i\omega$'dır. Bunlar $\omega = -1 - \gamma^2$ ve $i = -\gamma^3 - 2\gamma$ verir. Demek ki $1, i, \omega, i\omega$ tam tabanı $\mathbb{Z}[\gamma]$'nın içindedir ve $\mathcal{O}_M = \mathbb{Z}[\gamma]$ olur.
:::

::: solution exr:nrmd-81
1. $1$ ve $-1$ sayıları kök değildir, dolayısıyla $f(x)$ indirgenemezdir. @eq:nrmd-trinomial gereğince diskriminantı $-(27 - 108) = 81 = 3^4$'tür. $a + 1$ sayısı, $3$'te bir Eisenstein polinomu olan $f(x - 1) = x^3 - 3x^2 + 3$'ün bir köküdür. @lem:nrmd-eisenstein gereğince $3$ asalı $\mathbb{Z}[a + 1] = \mathbb{Z}[a]$'nın indeksini bölmez ve başka hiçbir asal onu bölemez. Demek ki $\mathcal{O}_K = \mathbb{Z}[a]$ ve $d_K = 81$ olur.
2. $c = a^2 - 2$ olsun. $a^3 = 3a - 1$'den $a^4 = 3a^2 - a$ elde ederiz. Demek ki şunlar geçerlidir:
$$ c^2 = a^4 - 4a^2 + 4 = -a^2 - a + 4 , \qquad c^3 = c \cdot c^2 = -a^4 - a^3 + 6a^2 + 2a - 8 = 3a^2 - 7 . $$
Bu yüzden $c^3 - 3c + 1 = 3a^2 - 7 - 3a^2 + 6 + 1 = 0$ olur. $a$ ve $c$ sayıları farklıdır, çünkü $1, a, a^2$ doğrusal bağımsızdır. Köklerin toplamı $0$'dır, dolayısıyla üçüncü kök $-a - c = 2 - a - a^2$'dir. Üç kökün hepsi $K$'nin içindedir. Demek ki $K$, $f(x)$'in parçalanma cismidir ve $\mathbb{Q}$'nun bir Galois genişlemesidir (A5, @thm:ftgt-galois-equiv).
3. $K$, derecesi $3$ olan bir Galois genişlemesi ise grup, mertebesi $3$ olan bir devirli gruptur. $w_1, w_2, w_3$ bir tam taban ve $\sigma_i$'ler grubun elemanları olmak üzere $D = \det(\sigma_i(w_j))$ olsun. Gruptaki her $\tau$, $\sigma_i$'leri mertebesi $1$ ya da $3$ olan bir permütasyonla permüte eder ve bu, çift permütasyondur. Demek ki bütün $\tau$'lar için $\tau(D) = D$ ve $D \in \mathbb{Q}$ olur. $D$ aynı zamanda bir cebirsel tam sayıdır, dolayısıyla $D \in \mathbb{Z}$ ve $d_K = D^2$ olur.
:::

::: solution exr:nrmd-zeta-9
Derece $6$'dır; $(x^3 - 1)\Phi_9(x) = x^9 - 1$'in türevini alır ve $x = \zeta$ koyarız. Bu, $(\zeta^3 - 1)\Phi_9'(\zeta) = 9\zeta^8$ verir. Şimdi normları alırız. $\operatorname{N}(9) = 9^6 = 3^{12}$. Derece çift sayı olduğundan $\operatorname{N}(\zeta) = \Phi_9(0) = 1$. $\zeta^3$ sayısı bir ilkel üçüncü birim köktür. Onun $\mathbb{Q}(\zeta^3)$ cisminin derecesi $2$'dir ve orada $\zeta^3 - 1$'in normu $\Phi_3(1) = 3$'tür. Demek ki @prop:nrmd-embeddings önermesinin kule formülü gereğince $\mathbb{Q}(\zeta)$'dan normu $3^3$'tür. Bu yüzden şu geçerlidir:
$$ \operatorname{N}\bigl(\Phi_9'(\zeta)\bigr) = \frac{3^{12}}{3^3} = 3^9 = 19683 . $$
@eq:nrmd-power-basis eşitliğindeki işaret $(-1)^{6 \cdot 5/2} = -1$'dir. Demek ki diskriminant $-19\,683$'tür.

İndeksi yalnızca $3$ bölebilir. Şu polinom,
$$ \Phi_9(x + 1) = (x + 1)^6 + (x + 1)^3 + 1 = x^6 + 6x^5 + 15x^4 + 21x^3 + 18x^2 + 9x + 3 $$
$3$'te bir Eisenstein polinomudur ve $\zeta - 1$ onun bir köküdür. @lem:nrmd-eisenstein gereğince indeks $1$'dir.
:::

::: solution exr:nrmd-many-monogenic
1. $q_1, \dots, q_s$, $n$'yi bölen asallar ve $Q = q_1^2 \cdots q_s^2$ olsun. Çin kalan teoremi gereğince $m \equiv 1 + q_i \pmod{q_i^2}$ koşulları bir tek $m \equiv c \pmod Q$ koşuludur. $1 \le j \le T$ olmak üzere $c + jQ$ sayılarını alın. Bunlar hiçbir $q_i$ ile bölünemez. Bunlardan biri karesiz değilse, $p^2 \le c + TQ$ olan bir $p \nmid Q$ asalı için $p^2$ ile bölünebilir. Bir tek $p$ için böyle $j$'lerin sayısı en çok $T/p^2 + 1$'dir. Demek ki $c + jQ$'nun karesiz olmadığı $j$ değerlerinin sayısı en çok şudur:
$$ T\sum_p \frac{1}{p^2} + \sqrt{c + TQ} . $$
Tek sayı olan $p = 2i + 1$ için $\frac{1}{p^2} < \frac{1}{4i(i + 1)}$ ve $\sum_{i \ge 1}\frac{1}{i(i + 1)} = 1$ olur. Demek ki bütün asallar üzerinden toplam $\tfrac14 + \tfrac14 = \tfrac12$'den küçüktür. Sayıların en az $\tfrac12T - \sqrt{c + TQ}$ tanesi karesizdir ve bu, $T$ ile birlikte sınırsız büyür.
2. $\theta = \sqrt[n]{m}$ ve $L = \mathbb{Q}(\theta)$ olsun. Bir $p \mid m$ asalı için $x^n - m$ polinomu $p$'de bir Eisenstein polinomudur, çünkü $m$ karesizdir. Demek ki indirgenemezdir, $[L : \mathbb{Q}] = n$ olur ve $p$, $\theta$'nın indeksini bölmez. @eq:nrmd-trinomial gereğince, $a = 0$ ve $b = -m$ ile, $\mathbb{Z}[\theta]$'nın diskriminantı $\pm n^nm^{n-1}$'dir. Demek ki geriye yalnızca $q \mid n$ asalları kalır.
3. $e \ge 1$ ve $q \nmid l$ olmak üzere $n = q^el$ olsun. $y = \theta^l$ ve $E = \mathbb{Q}(y)$ koyun. O zaman $y$, $n$ yerine $q^e$ ile 2. madde gereğince indirgenemez olan $x^{q^e} - m$'nin bir köküdür. Demek ki $[E : \mathbb{Q}] = q^e$ ve $[L : E] = l$ olur.

   *$q$ asalı ve $\mathbb{Z}[y]$.* $y - m$ sayısı $(x + m)^{q^e} - m$'nin bir köküdür. $0 < j < q^e$ olan $x^j$'nin katsayıları $q$ ile bölünebilir. Son katsayı $m^{q^e} - m$'dir. $m \equiv 1 \pmod q$'dan $m^q \equiv 1 \pmod{q^2}$ elde ederiz, dolayısıyla $m^{q^e} \equiv 1$ ve $m^{q^e} - m \equiv -q \pmod{q^2}$ olur. Demek ki polinom $q$'da bir Eisenstein polinomudur ve $q$, $[\mathcal{O}_E : \mathbb{Z}[y]]$'yi bölmez.

   *$L$'ye geçiş.* $q$'nun $\theta$'nın indeksini böldüğünü varsayalım. @prop:nrmd-test gereğince $L$'nin, $0 \le c_i < q$ olan ve $c_i$'lerin en az biri $0$'dan farklı olan bir $z = \frac1q\sum_{i=0}^{n-1} c_i\theta^i$ tam sayısı vardır. $y = \theta^l$'nin kuvvetlerini toplar ve şunu yazarız:
$$ z = \sum_{j=0}^{l-1} e_j\theta^j , \qquad e_j \in E , \quad qe_j \in \mathbb{Z}[y] . $$
$\theta$'nın $E$ üzerindeki minimal polinomu $x^l - y$'dir. $L$'nin $E$'yi sabit bırakan gömmeleri $\theta$'yı $l$-inci birim köklerle çarpar. Demek ki $l \nmid i$ olduğunda $\operatorname{Tr}_{L/E}(\theta^i) = 0$ olur. Bu, $\operatorname{Tr}_{L/E}(z) = le_0$ ve $1 \le j < l$ için $\operatorname{Tr}_{L/E}(z\theta^{l-j}) = lye_j$ verir. Bu izler @prop:nrmd-embeddings gereğince $\mathcal{O}_E$'nin içindedir. Gerektiği gibi $y$ ile ya da $y^{q^e - 1}$ ile çarpar ve $y^{q^e} = m$'yi kullanırız. Demek ki bütün $j$'ler için $lme_j \in \mathcal{O}_E$ olur. $q \nmid lm$ olduğundan $ulm + vq = 1$ olan $u, v$ tam sayıları vardır ve $e_j = u(lme_j) + v(qe_j)$, $\mathcal{O}_E$'nin içindedir. Ama $e_j$, katsayıları $c_0, \dots, c_{n-1}$ listesinden olan, $y$'nin kuvvetlerinin bir toplamının $\frac1q$ katıdır. @prop:nrmd-test ve birinci adım gereğince bu katsayıların hepsi $0$'dır. Bu, bütün $j$'ler için geçerlidir, çelişki.

Demek ki $\mathcal{O}_L = \mathbb{Z}[\theta]$ ve $\lvert d_L\rvert = n^nm^{n-1}$ olur. $n \ge 2$ olduğundan $m$'nin farklı değerleri farklı diskriminantlar verir. Demek ki cisimler farklıdır ve sonsuz sayıdadırlar.
:::

::: solution exr:nrmd-all-cubics
$121$ polinom vardır ve bunların $33$'ünün $\mathbb{Z}$ içinde bir kökü vardır. Öteki $88$ polinom için program $74$ durumda $1$ indeksini, $12$ durumda $2$ indeksini ve $2$ durumda $3$ indeksini bulur. $x$'ten $-x$'e geçiş $b$'nin yerine $-b$ koyar ve cismi değiştirmez. $b > 0$ olan ve indeksi $1$'den büyük olan durumlar tablodadır. Her satırda, $a$ bir kök olmak üzere, $1, a, z$ bir tam tabandır.

| polinom | $\operatorname{disc}\mathbb{Z}[a]$ | indeks | $z$ | $d_K$ |
| --- | --- | --- | --- | --- |
| $x^3 - 4x + 4$ | $-176$ | $2$ | $a^2/2$ | $-44$ |
| $x^3 - x + 4$ | $-428$ | $2$ | $(a + a^2)/2$ | $-107$ |
| $x^3 + 4$ | $-432$ | $2$ | $a^2/2$ | $-108$ |
| $x^3 + 2x + 4$ | $-464$ | $2$ | $a^2/2$ | $-116$ |
| $x^3 + 3x + 5$ | $-783$ | $3$ | $(1 + a + a^2)/3$ | $-87$ |
| $x^3 + 4x + 4$ | $-688$ | $2$ | $a^2/2$ | $-172$ |
| $x^3 + 5x + 2$ | $-608$ | $2$ | $(a + a^2)/2$ | $-152$ |

$-1175$'ten $473$'e kadar $42$ farklı diskriminant vardır. Pozitif olanlar $81$, $148$, $229$, $257$ ve $473$'tür ve bu cisimlerin üç gerçek gömmesi vardır. $42$ sayının hepsi $4$ modülünde $0$ ya da $1$'dir. Bunlar @fig:nrmd-stickelberger içindeki noktalardır. Örnek programın `TestCubics` testi aynı sayımı yapar.
:::

::: solution exr:nrmd-lean
Matrisin elemanları, eşitlik için bir karar yordamı olan bir tiptedir ve ifadede değişken yoktur. Demek ki çekirdek iki tarafı da hesaplayabilir.

```lean
import Mathlib

example :
    (Matrix.of fun i j : Fin 3 =>
      Matrix.trace ((!![0, 0, 2; 1, 0, 0; 0, 1, 0] :
        Matrix (Fin 3) (Fin 3) ℤ) ^ (i.val + j.val))).det = -108 := by
  decide
```

$0$'dan $4$'e kadar olan üsler için izler $3$, $0$, $0$, $6$ ve $0$'dır. Demek ki matrisin ilk köşesinde $3$ elemanı, sayma $0$ ile başladığında $(1, 2)$ ve $(2, 1)$ yerlerinde ise $6$ elemanları vardır.
:::
