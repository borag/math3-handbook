---
title: "Formüller"
source: content/T5-local-fields/11-hilbert-symbol/05-lqfm-formulas.md
source_hash: "b3aa1780"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$q$ tek sayı olsun. Bir $u \in U_K$ birimi için $\left(\frac u\pi\right)$, $u$'nun $k$'deki sınıfı bir kareyse $1$, değilse $-1$ olsun. $K = \mathbb{Q}_p$ ve bir $u$ tam sayısı için bu, $\left(\frac up\right)$ [[legendre-symbol|Legendre sembolüdür]]. $k^{\times 2}$'nin $k^\times$'teki indeksi $2$ olduğundan sembol $u$'ya göre çarpımsaldır. Ayrıca $\left(\frac{-1}\pi\right) = (-1)^{(q - 1)/2}$'dir, çünkü $k^\times$, mertebesi $q - 1$ olan devirli bir gruptur.

$\mathbb{Z}_2$'nin bir $u$ birimi için $e(u)$ ve $o(u)$, şu $2$-adik tam sayıların $2$ modülündeki sınıfları olsun:
$$ e(u) = \frac{u - 1}2 , \qquad o(u) = \frac{u^2 - 1}8 . $$ {#eq:lqfm-eo}
Bunlar yalnızca $u$'nun $8$ modülündeki sınıfına bağlıdır:

| $u$'nun $8$ modülündeki sınıfı | $1$ | $3$ | $5$ | $7$ |
| --- | --- | --- | --- | --- |
| $e(u)$'nun değeri | $0$ | $1$ | $0$ | $1$ |
| $o(u)$'nun değeri | $0$ | $1$ | $1$ | $0$ |

$e$'nin değeri $\{1, 5\}$ alt grubu üzerinde $0$, onun dışında $1$'dir. $o$'nun değeri $\{1, 7\}$ alt grubu üzerinde $0$, onun dışında $1$'dir. İki alt grubun da indeksi $2$'dir. Demek ki $2$ modülünde $e(uw) = e(u) + e(w)$ ve $o(uw) = o(u) + o(w)$'dir.

::: theorem thm:lqfm-formulas (Hilbert sembolü için formüller) {lean="none: the proof needs the square classes of a local field, which this library has not stated yet"}
1. $K$, kalan sınıfı cisminin eleman sayısı $q$ tek sayı olan bir yerel cisim olsun. $\alpha, \beta \in \mathbb{Z}$ ve $u, w$ birimleriyle $a = \pi^\alpha u$ ve $b = \pi^\beta w$ olsun. O zaman
$$ (a, b) = (-1)^{\alpha\beta\frac{q - 1}2} \left( \frac u\pi \right)^\beta \left( \frac w\pi \right)^\alpha . $$ {#eq:lqfm-odd}
2. $K = \mathbb{Q}_2$ olsun ve $u, w \in \mathbb{Z}_2^\times$ birimleriyle $a = 2^\alpha u$ ve $b = 2^\beta w$ olsun. O zaman
$$ (a, b) = (-1)^{e(u)e(w) + \alpha\,o(w) + \beta\,o(u)} . $$ {#eq:lqfm-two}
:::

::: proof
@thm:lqfm-symbol gereğince sembolü $K^\times/K^{\times 2}$'nin üreteçleri üzerinde bilmek yeterlidir.

*Tek sayı olan $q$.* Üç değer gerekir.

- $(u, w) = 1$'dir, çünkü $\langle u, w, -1 \rangle$, rankı $3$ olan bir birim formdur ve @prop:lqfm-unimodular gereğince izotroptur.
- $(\pi, w) = \left(\frac w\pi\right)$'dir. $w$ bir kareyse ikisi de $1$'dir. Değilse ilkel bir $(x, y, z)$ ile $\pi x^2 + wy^2 = z^2$ olsun. O zaman $z^2 \equiv wy^2 \pmod \pi$, $\pi \mid y$ ve $\pi \mid z$ olmasını zorunlu kılar. Demek ki $\pi^2 \mid \pi x^2$ ve $\pi \mid x$'tir, bu ise bir çelişkidir. Demek ki $(\pi, w) = -1$'dir.
- @eq:lqfm-rules gereğince $(\pi, \pi) = (\pi, -1) = \left(\frac{-1}\pi\right) = (-1)^{(q - 1)/2}$'dir.

Şimdi $(\pi^\alpha u, \pi^\beta w) = (\pi, \pi)^{\alpha\beta}(u, \pi)^\beta(\pi, w)^\alpha(u, w)$'dir. Bu, @eq:lqfm-odd formülüdür.

*$2$ asalı.* Birimleri kareler modülünde $-1$ ve $5$ üretir. $\mathbb{Q}_2(\sqrt5)$ cismi dallanmamıştır, dolayısıyla @prop:lunr-norm-units gereğince her $w$ birimi için $(5, w) = 1$ ve $(5, 2) = -1$'dir. Sonra $(-1, -1) = -1$'dir, çünkü $x^2 + y^2 + z^2$, $\mathbb{Q}_2$ üzerinde anizotroptur (@sec:lqfm-opening). Ayrıca $(2, -1) = 1$'dir, çünkü $2 \cdot 1^2 - 1 \cdot 1^2 = 1^2$'dir. Demek ki $(2, 2) = (2, -1) = 1$'dir.

Her $u$ birimi, bir $j$ için, $(-1)^{e(u)}5^j$ ile bir karenin çarpımıdır. Demek ki $(u, w) = (-1, -1)^{e(u)e(w)} = (-1)^{e(u)e(w)}$'dir. $w \mapsto (2, w)$ ve $w \mapsto (-1)^{o(w)}$ dönüşümleri homomorfizmadır. İkisinin de $-1$'deki değeri $1$, $5$'teki değeri $-1$'dir, dolayısıyla eşittirler. Şimdi $(2^\alpha u, 2^\beta w) = (2, 2)^{\alpha\beta}(2, w)^\alpha(u, 2)^\beta(u, w)$, @eq:lqfm-two formülüdür.
:::

::: example ex:lqfm-three-minus-one ($(3, -1)_v$ sembolleri)
Bunlar @sec:lqfm-opening kısmının işaretleridir.

- $v = 2$: iki sayı da $e(3) = e(-1) = 1$ olan birimlerdir. Demek ki $(3, -1)_2 = -1$'dir.
- $v = 3$: burada $3 = 3^1 \cdot 1$'dir ve $-1$ bir birimdir. Demek ki $(3, -1)_3 = \left(\frac{-1}3\right) = -1$'dir.
- $v = \infty$: $3$ sayısı pozitiftir. Demek ki $(3, -1)_\infty = 1$'dir.
- $v = p > 3$: iki sayı da birimdir. Demek ki $(3, -1)_p = 1$'dir.
:::

::: example ex:lqfm-ternary-signs (Daha büyük sayılarla bir konik)
$3x^2 + 5y^2 = 7z^2$'nin nerede bir sıfırı vardır? $c = -7$ ile @eq:lqfm-ternary gereğince $v$'deki işaret $(21, 35)_v$'dir. Yalnızca $2, 3, 5, 7$ ve $\infty$ kötü olabilir.

- $v = \infty$: iki sayı da pozitiftir, dolayısıyla işaret $1$'dir.
- $v = 2$: $e(21) = 0$'dır ve iki sayı da birimdir, dolayısıyla işaret $1$'dir.
- $v = 3$: $21 = 3 \cdot 7$'dir ve $35 \equiv 2$, $3$ modülünde bir kare değildir. İşaret $-1$'dir.
- $v = 5$: $35 = 5 \cdot 7$'dir ve $21 \equiv 1$, $5$ modülünde bir karedir. İşaret $1$'dir.
- $v = 7$: $21 = 7 \cdot 3$ ve $35 = 7 \cdot 5$'tir. Formül $(-1)^{3}\left(\frac37\right)\left(\frac57\right) = -(-1)(-1) = -1$ verir.

Demek ki kötü yerler $3$ ve $7$'dir. T2'de Legendre'ın algoritması aynı listeyi verdi (@alg:padl-legendre).
:::

## Tablolar

Her $p$ için sembol, kare sınıfları üzerinde sonlu bir tablodur. @fig:lqfm-table onu $p = 2$, $3$ ve $5$ için gösterir.

::: figure fig:lqfm-table {fig=t5-lqfm-table width=1.0}
$\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$'in kare sınıfları üzerinde Hilbert sembolü. Dolu bir kutu $-1$ değeri, boş bir kutu $1$ değeridir. Tablolar simetriktir. Birinci satır boştur ve öteki her satırda kutuların yarısı doludur.
:::

::: example ex:lqfm-table ($\mathbb{Q}_2$ için tablo nasıl okunur)
İlk dört satır ve sütun, birimlerin $1, 3, 5, 7$ sınıflarıdır. Bu blokta yalnızca $e$ önemlidir, dolayısıyla ancak ve ancak $u$ ve $w$'nin ikisi de $4$ modülünde $3$ ise $(u, w) = -1$'dir. $5$ sınıfında $-1$, tam olarak değerlemesi tek sayı olan sütunlardadır. $2$'nin satırında dolu kutular $3$, $5$, $6 = 2 \cdot 3$ ve $10 = 2 \cdot 5$'tedir.

Köşegen boş değildir. $(a, a) = (a, -1)$'dir ve bu, $a = 3, 7, 6, 14$ için $-1$'dir. $p = 3$ için sınıflar $1$, $-1$, $3$ ve $-3$'tür ve $(3, 3) = (3, -1) = -1$'dir. $p = 5$ için $-1$ sayısı bir karedir ve köşegen boştur.
:::

::: pitfall pit:lqfm-diagonal (Bir sayının kendisiyle sembolü)
$(a, a)$ sembolü $1$ olmak zorunda değildir. Doğru kurallar $(a, -a) = 1$ ve $(a, a) = (a, -1)$'dir. $z^2 = ax^2 + ay^2$ denkleminin ancak ve ancak $a$, $K(\sqrt{-1})$'den bir normsa, yani $a$, $K$'de iki karenin toplamıysa bir sıfırı vardır.
:::

## Yalnızca karelerden bir ispat

$\mathbb{Q}_p$ için Bölüm 7'nin teoremi gerekmez. Formüller karelerden bulunabilir ve sembolün çarpımsal olduğunu gösterirler.

::: proposition prop:lqfm-direct ($\mathbb{Q}_p$ için doğrudan bir ispat) {lean="none: the proof needs the unit forms and the squares of the p-adic numbers, which this library has not stated yet"}
$q$'su tek sayı olan bir yerel cisim için @eq:lqfm-odd formülü ve $\mathbb{Q}_2$ için @eq:lqfm-two formülü, @prop:lqfm-norm, @prop:lqfm-unimodular ve karelerin betimlemesinden çıkar. $\mathbb{Q}_p$ için bu betimleme @prop:padl-squares önermesidir. Formüller, bu cisimler için @thm:lqfm-symbol teoreminin iddiasını gerektirir.
:::

::: proof
*Plan.* Şimdi sembolün çarpımsal olduğunu kullanmıyoruz. Yalnızca her cisim üzerinde doğru olan, $N_a$'nın bir grup olması olgusunu ve bundan çıkan @eq:lqfm-rules kurallarını kullanıyoruz. Formüllerin iki tarafı da yalnızca $\alpha$ ve $\beta$'nın $2$ modülündeki sınıflarına bağlıdır, dolayısıyla $\alpha, \beta \in \{0, 1\}$ alıyoruz.

*Tek sayı olan $q$.* $\alpha = \beta = 0$ durumu $\langle u, w, -1 \rangle$ birim formudur. Son ispatta $(\pi, w)$ için yapılan akıl yürütme her yerel üreteç için, $\pi u$ için de, işler. Demek ki $(\pi u, w) = \left(\frac w\pi\right)$'dir ve bu, $\alpha = 1$, $\beta = 0$ durumudur. $\alpha = \beta = 1$ için $(a, b) = (a, -ab)$ kuralı $(\pi u, \pi w) = (\pi u, -\pi^2uw) = (\pi u, -uw) = \left( \frac{-uw}\pi \right)$ verir ve bu, @eq:lqfm-odd formülünün sağ tarafıdır.

*$2$ asalı, iki birim.* $u \equiv 1 \pmod 8$ ise $u$ bir karedir ve $(u, w) = 1$'dir. $u \equiv 5 \pmod 8$ ise $u + 4w \equiv 1 \pmod 8$ bir karedir. Demek ki $z^2 = ux^2 + wy^2$'nin $x = 1$, $y = 2$ olan bir sıfırı vardır ve $(u, w) = 1$'dir. Simetri gereğince birimlerden biri $4$ modülünde $1$ ise $(u, w) = 1$'dir. İkisi de $4$ modülünde $3$ ise bir ilkel sıfır için $x^2 + y^2 + z^2 \equiv 0 \pmod 4$ olur ve bu olanaksızdır. Demek ki $(u, w) = (-1)^{e(u)e(w)}$'dir.

*$2$ asalı, $(2, w)$ sembolü.* İlkel bir $(x, y, z)$ ile $z^2 = 2x^2 + wy^2$ olsun. $y$ ya da $z$ çift sayıysa öteki de çift sayıdır, $4$, $2x^2$'yi böler ve $x$ çift sayıdır. Demek ki $y$ ve $z$ tek sayıdır ve $1 \equiv 2x^2 + w \pmod 8$'dir. $2x^2$, $8$ modülünde $0$ ya da $2$ olduğundan $w \equiv \pm1 \pmod 8$ elde ederiz. Tersine, $w \equiv \pm1 \pmod 8$ olsun. O zaman $w$ ya da $2 + w$, $8$ modülünde $1$'dir, dolayısıyla bir karedir ve bir sıfır vardır. Demek ki $(2, w) = (-1)^{o(w)}$'dir.

*$2$ asalı, $(2u, w)$ sembolü.* $(u, w) = 1$ ya da $(2, w) = 1$ ise $u$ ve $2$ sayılarından biri $N_w$ grubundadır. Demek ki ancak ve ancak öteki $N_w$'de ise $2u \in N_w$'dir ve $(2u, w) = (2, w)(u, w)$ olur. Son durum $(u, w) = (2, w) = -1$'dir. O zaman $w \equiv 3 \pmod 4$ ve $w \not\equiv \pm1 \pmod 8$'dir, dolayısıyla $w \equiv 3 \pmod 8$'dir. Ayrıca $u$, $8$ modülünde $3$ ya da $7$'dir. $w = 3$ ile $u = 3$ ya da $u = -1$ alabiliriz. $6 + 3 = 3^2$ ve $-2 + 3 = 1^2$ eşitlikleri $(2u, w) = 1$ olduğunu gösterir. Demek ki her durumda $(2u, w) = (-1)^{e(u)e(w) + o(w)}$'dir.

*$2$ asalı, $(2u, 2w)$ sembolü.* Yukarıdaki gibi $(2u, 2w) = (2u, -4uw) = (2u, -uw)$'dir. Üs $e(u)e(-uw) + o(-uw)$'dir. Burada $e(-uw) = 1 + e(u) + e(w)$ ve $e(u)^2 = e(u)$'dur. Demek ki $2$ modülünde birinci terim $e(u)e(w)$'dir. $o(-1) = 0$ olduğundan ikinci terim $o(u) + o(w)$'dir. Bu, @eq:lqfm-two formülüdür.

*Teorem.* Legendre sembolü çarpımsaldır, $e$ ve $o$ ise toplamsaldır. Demek ki iki formül de $a$'ya ve $b$'ye göre çarpımsaldır. $a$ bir kare olmasın ve $\alpha \in \{0, 1\}$ olsun. $q$ tek sayıysa, $k$'deki sınıfı bir kare olmayan bir $\eta$ birimi alın. O zaman $(\pi u, \eta) = -1$'dir ve $u$ bir kare değilse $(u, \pi) = -1$'dir. $\mathbb{Q}_2$ için $(2u, 5) = -1$, $(5, 2) = -1$ ve $u \equiv 3 \pmod 4$ için $(u, -1) = -1$'dir.
:::

Demek ki $\mathbb{Q}_p$ için Kısım 6 ve 7'ye yalnızca Bölüm 3 ve kareler gerekir. $\mathbb{Q}_2$'nin sonlu bir genişlemesi için bu kısa biçimde bir formül yoktur. Orada sembol, $\mathbb{Q}_2(i)$ cismi için @exr:lqfm-gaussian alıştırmasında olduğu gibi, kurallarından hesaplanır.

::: check chk:lqfm-formulas
1. $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$ üzerinde $(2, 5)$, $(6, 10)$ ve $(-1, 15)$ sembollerini hesaplayın.
2. Tek sayı olan hangi $p$ asalları için $(p, p)_p = 1$'dir? Bu asallar için $(p, p)_2$ nedir?
3. $x^2 + 2y^2 = 5z^2$'nin bütün kötü yerlerini bulun.
:::
