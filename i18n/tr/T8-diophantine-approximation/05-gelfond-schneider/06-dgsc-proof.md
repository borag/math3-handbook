---
title: Gelfond'un ispatının sonu
source: content/T8-diophantine-approximation/05-gelfond-schneider/06-dgsc-proof.md
source_hash: "a214f2ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dgsc-gelfond kısmının verileriyle devam ediyoruz. Her $k$ için bir $R$ fonksiyonumuz, bir $r \geq n$ mertebemiz ve bir $l_0$ noktamız var. $R$'nin $r$'den küçük mertebeli bütün türevleri bütün $1, \dots, m$ noktalarında sıfırdır ve $\rho = \lambda^{-r}R^{(r)}(l_0)$, $K$'nin sıfırdan farklı bir elemanıdır. $\lvert\rho\rvert$ için iki kez kestirim yaparız.

Bütün $C_3, C_4, \dots$ sabitleri en az $1$'dir. Bunlar $\alpha$, $\beta$, $\lambda$, $\gamma$ ve $K$'ye, dolayısıyla $m$, $c$ ve $H$'ye bağlı olabilir. $k$'ye bağlı değildirler, dolayısıyla $n$, $q$ ya da $r$'ye de bağlı değildirler. Sık sık şunu kullanırız:
$$ n \leq r, \qquad q \leq n \leq r, \qquad q^2 = 2mn \leq 2mr . $$ {#eq:dgsc-sizes-of-q}

## Alt sınır

::: lemma lem:dgsc-lower (Türev çok küçük değildir) {lean="none: a step of the proof on paper"}
$\lvert\rho\rvert \geq C_4^{-r}r^{-(d-1)r}$ olacak şekilde bir $C_4$ sabiti vardır.
:::

::: proof
$c^{r + 2mq}\rho$ sayısı bir cebirsel tam sayıdır ve $r + 2mq \leq (1 + 2m)r$ olur. Dolayısıyla $\operatorname{den}(\rho) \leq c^{(1+2m)r}$. @eq:dgsc-derivatives ile verilen toplamın $q^2$ terimi vardır. @prop:dgsc-auxiliary gereğince
$$ \operatorname{house}(\rho) \leq q^2 \cdot C_2^nn^{n/2} \cdot (qH)^r \cdot H^{2mq} \leq 2mr \cdot C_2^rr^{r/2} \cdot (2mr)^{r/2}H^r \cdot H^{2mr} \leq C_3^rr^r . $$
Bir $r^{r/2}$ çarpanı $\eta_{ab}$ katsayılarından, öbürü ise $(a + b\beta)^r$ kuvvetlerinden gelir. Liouville eşitsizliği (@lem:dgsc-liouville) şunu verir:
$$ \lvert\rho\rvert \geq \operatorname{den}(\rho)^{-d}\operatorname{house}(\rho)^{-(d-1)} \geq c^{-(1+2m)dr}C_3^{-(d-1)r}r^{-(d-1)r} . $$
:::

## Üst sınır

::: lemma lem:dgsc-upper (Türev küçüktür) {lean="none: a step of the proof on paper"}
$\lvert\rho\rvert \leq C_6^rr^{(3-m)r/2}$ olacak şekilde bir $C_6$ sabiti vardır.
:::

::: proof
$R$ fonksiyonunun $1, \dots, m$ noktalarının her birinde mertebesi en az $r$ olan bir sıfırı vardır. Dolayısıyla @prop:cif-factor gereğince $R(z) = G(z)\prod_{l=1}^m(z - l)^r$ olacak şekilde bir $G$ tam fonksiyonu vardır. Şu fonksiyon
$$ T(z) = \frac{R(z)}{(z - l_0)^r}\prod_{l \neq l_0}\Bigl(\frac{l_0 - l}{z - l}\Bigr)^r $$
da tamdır, çünkü $G$ ile bir sabitin çarpımıdır. Çarpım $z = l_0$ noktasında $1$'dir. $R$'nin $l_0$ noktasındaki Taylor serisi $r$ mertebeli terimle başlar, dolayısıyla $T(l_0) = R^{(r)}(l_0)/r!$ olur.

$t = m(1 + r/q)$ olsun. $\lvert z\rvert = t$ çemberi $1, \dots, m$ noktalarını içine alır (@fig:dgsc-circles). Cauchy integral formülü (@thm:cif-integral-formula) gereğince
$$ \frac{R^{(r)}(l_0)}{r!} = \frac{1}{2\pi i}\oint_{\lvert z\rvert = t}\frac{R(z)}{(z - l_0)^{r+1}}\prod_{l \neq l_0}\Bigl(\frac{l_0 - l}{z - l}\Bigr)^r\,dz . $$ {#eq:dgsc-cauchy}

*Paydalar.* Çember üzerinde her $l$ için $\lvert z - l\rvert \geq t - m = mr/q$ ve $\lvert l_0 - l\rvert \leq m$ olur. Dolayısıyla $m - 1$ bölümün her biri mutlak değerce en çok $q/r$'dir.

*Fonksiyon.* Çember üzerinde $\lvert(a + b\beta)\lambda z\rvert \leq q(1 + \lvert\beta\rvert)\lvert\lambda\rvert t$ ve $qt = m(q + r) \leq 2mr$ olur. Dolayısıyla
$$ \lvert R(z)\rvert \leq q^2 \cdot C_2^nn^{n/2} \cdot e^{2m(1 + \lvert\beta\rvert)\lvert\lambda\rvert r} \leq C_5^rr^{r/2} . $$

*Birlikte.* Çemberin uzunluğu $2\pi t$'dir. Buradan
$$ \frac{\lvert R^{(r)}(l_0)\rvert}{r!} \leq t \cdot C_5^rr^{r/2} \cdot \Bigl(\frac{q}{mr}\Bigr)^{r+1}\Bigl(\frac qr\Bigr)^{(m-1)r} \leq 2C_5^rr^{r/2}\Bigl(\frac qr\Bigr)^{mr} , $$
elde edilir, çünkü $t \cdot \frac{q}{mr} = \frac{q + r}{r} \leq 2$ ve $m \geq 1$ olur. @eq:dgsc-sizes-of-q gereğince $q/r \leq (2m)^{1/2}r^{-1/2}$. $r! \leq r^r$ ve $\rho = \lambda^{-r}R^{(r)}(l_0)$ ile şunu elde ederiz:
$$ \lvert\rho\rvert \leq \lvert\lambda\rvert^{-r} \cdot r^r \cdot 2C_5^rr^{r/2} \cdot (2m)^{mr/2}r^{-mr/2} \leq C_6^rr^{r + r/2 - mr/2} . $$
:::

::: figure fig:dgsc-circles {fig=t8-dgsc-circles width=0.75}
$m = 4$, $q = 8$, $r = 8$ durumu. Fonksiyonun $1, 2, 3, 4$ noktalarında mertebesi en az $r$ olan sıfırları vardır. İntegral çemberinin yarıçapı $m(1 + r/q) = 8$'dir. Sıfırlara uzaklığı en az $mr/q = 4$'tür.
:::

## Çelişki

::: proof (@thm:dgsc-main için ispat)
@prop:dgsc-logarithms gereğince, bu kısımdaki $\alpha$, $\beta$, $\gamma$ sayılarının var olmadığını göstermek yeter. $m = 2d + 2$ ile üst sınırın üssü $(3 - m)/2 = \frac12 - d$ olur. İki lemma tek satırda şunu verir:
$$ C_4^{-r}r^{-(d-1)r} \leq \lvert\rho\rvert \leq C_6^rr^{-(d-\frac12)r}, \qquad\text{dolayısıyla}\qquad r^{r/2} \leq (C_4C_6)^r . $$ {#eq:dgsc-balance}
Buradan $r \leq (C_4C_6)^2$ çıkar. Ama $r \geq n = 2mk^2$ olur ve $k$ keyfîydi, $C_4$ ve $C_6$ ise $k$'ye bağlı değildir. Büyük $k$ için bu bir çelişkidir.
:::

Sonucu $r$'nin kuvvetleri belirler ve sabitlerin önemi yoktur (@fig:dgsc-sizes). Aşağıdaki dökümde her satır $r^{er}$ biçiminde bir çarpanı ve onun $e$ üssünü gösterir.

| Kaynak | Üs $e$ | Sınır |
| --- | --- | --- |
| $\eta_{ab}$ katsayıları | $\frac12$ | her ikisi |
| evdeki $(a + b\beta)^r$ kuvvetleri | $\frac12$ | alt |
| $r!$ faktöriyeli | $1$ | üst |
| $r$ mertebeli $m$ sıfır | $-\frac m2$ | üst |

Evin üssü $\frac12 + \frac12 = 1$'dir ve Liouville eşitsizliği onu $-(d-1)$ ile çarpar. Üst sınırın üssü $\frac12 + 1 - \frac m2$'dir. Bir çelişki için $\frac32 - \frac m2 < -(d-1)$, yani $m > 2d + 1$ gerekir. Dolayısıyla $m = 2d + 2$, bu akıl yürütmenin işlediği en küçük nokta sayısıdır. $m = 2d + 1$ için $r$'nin kuvvetleri eşittir ve sonucu sabitler belirlerdi.

::: figure fig:dgsc-sizes {fig=t8-dgsc-sizes width=0.8}
@eq:dgsc-balance içindeki iki sınır, $\frac1r\log_{10}\lvert\rho\rvert$ için, $d = 2$ durumunda ve örnek olarak alınan $C_4 = C_6 = 10$ değerleriyle. Eğimler $-(d-1)$ ve $-(d - \frac12)$'dir. $r = 10^4$'ün sağında hiçbir $\rho$ sayısı her iki sınırı birden sağlamaz.
:::

Her varsayımın ispatta bir yeri vardır. $\beta$ sayısı cebirsel olmalıdır ki $(a + b\beta)^r$ bir sayı cisminde olsun. İrrasyonel olmalıdır ki üsler birbirinden farklı olsun (@lem:dgsc-first-order). $\lambda \neq 0$ ise $\lambda^r$ ile bölmemizi sağlar.

::: check chk:dgsc-proof
1. $r$'nin, sıfırdan farklı bir değer veren *en küçük* mertebe olması ispatın hangi adımında önemlidir?
2. Neden sabit bir çember değil de yarıçapı $r/q$ gibi büyüyen bir çember alırız?
3. @eq:dgsc-balance içindeki iki üs $d = 1$ için, yani rasyonel $\alpha$, $\beta$, $\gamma$ için nedir? Bu durum neden baştan boştur?
:::
