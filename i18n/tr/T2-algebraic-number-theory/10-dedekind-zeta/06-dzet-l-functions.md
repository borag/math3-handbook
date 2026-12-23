---
title: "Siklotomik cisimler ve L-fonksiyonları"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/06-dzet-l-functions.md
source_hash: "1fac9773"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$7$ ile biten sonsuz sayıda asal var mıdır? T1 genel cevabı ispatsız ifade eder (@thm:cheb-dirichlet). Bir siklotomik cismin sınıf sayısı formülü onu ispatlar. Bunun için $\mathbb{Q}(\zeta_m)$'nin zeta fonksiyonunu, $m$ modülündeki her karakter için bir seri olacak biçimde çarpanlarına ayırıyoruz.

## m modülündeki karakterler

A5, [[character-of-group|bir grubun karakterlerini]] inceler. Sonlu bir $G$ değişmeli grubu için $\hat G$, bütün $\chi \colon G \to \mathbb{C}^{\times}$ homomorfizmalarının grubu olsun. Sabit $1$ değerini alan karakter için $1$ yazıyoruz.

::: lemma lem:dzet-characters (Sonlu bir değişmeli grubun karakterleri)
$G$, mertebesi $N$ olan sonlu bir değişmeli grup olsun.

1. $\hat G$ grubunun mertebesi $N$'dir.
2. $G$'deki her $g \neq 1$ için $\chi(g) \neq 1$ olan bir $\chi \in \hat G$ vardır.
3. $\chi \in \hat G$ için $\sum_{g \in G}\chi(g)$ toplamı, $\chi = 1$ ise $N$, aksi hâlde $0$'dır. $g \in G$ için $\sum_{\chi \in \hat G}\chi(g)$ toplamı, $g = 1$ ise $N$, aksi hâlde $0$'dır.
4. $g \in G$ elemanının mertebesi $f$ ise $\displaystyle\prod_{\chi \in \hat G}(1 - \chi(g)T) = (1 - T^f)^{N/f}$ olur.
:::

::: proof
*Madde 1 ve 2.* @thm:fab-structure gereğince $G = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ alabiliriz. Bir karakteri $t$ standart üreteçteki değerleri belirler ve $i$-inci üreteçteki değer herhangi bir $d_i$-inci birim kök olabilir. Bu, $d_1 \cdots d_t = N$ karakter verir. $g = (g_1, \dots, g_t)$ için $g_i \not\equiv 0 \pmod{d_i}$ ise $\chi(x) = e^{2\pi ix_i/d_i}$ karakteri için $\chi(g) \neq 1$'dir.

*Madde 3.* Bir $h$ için $\chi(h) \neq 1$ ise $\chi(h)\sum_g\chi(g) = \sum_g\chi(hg) = \sum_g\chi(g)$ olur, dolayısıyla toplam $0$'dır. $g \neq 1$ ise 2. madde gereğince $\psi(g) \neq 1$ olan bir $\psi$ alın. O zaman $\psi(g)\sum_\chi\chi(g) = \sum_\chi(\psi\chi)(g) = \sum_\chi\chi(g)$ olur, dolayısıyla bu toplam da $0$'dır.

*Madde 4.* $\chi \mapsto \chi(g)$ dönüşümü $\hat G$'den $f$-inci birim köklerin grubuna bir homomorfizmadır. Görüntüsü, bir $f' \mid f$ için, $f'$-inci birim köklerin grubudur. O zaman bütün $\chi$'ler için $\chi(g^{f'}) = 1$'dir, dolayısıyla 2. madde gereğince $g^{f'} = 1$ ve $f' = f$ olur. Her değeri $N/f$ karakter alır. Bütün $f$-inci $\eta$ birim kökleri üzerinden $1 - \eta T$'nin çarpımı $1 - T^f$'dir.
:::

::: lean lem:dzet-characters
:::

$(\mathbb{Z}/m\mathbb{Z})^{\times}$ grubunun bir $\chi$ karakterine *$m$ modülünde bir karakter* denir. Onu bütün tam sayılara genişletiyoruz: $\gcd(a, m) = 1$ ise $\chi(a)$, $a$'nın sınıfındaki değerdir, aksi hâlde $\chi(a) = 0$'dır. 1. madde gereğince bunlardan $\varphi(m)$ tane vardır. Örneğin @thm:qfld-character gereğince $\chi_d$, $\lvert d\rvert$ modülünde bir karakterdir.

$m' \mid m$ ve $\psi$, $m'$ modülünde bir karakter olsun. O zaman $\gcd(a, m) = 1$ için $\chi(a) = \psi(a)$, $m$ modülünde bir karakter tanımlar. $\chi$'nin $\psi$'den ve $m'$ modülünden *geldiğini* söyleriz. $(\mathbb{Z}/m\mathbb{Z})^{\times}$, $(\mathbb{Z}/m'\mathbb{Z})^{\times}$ üzerine gittiğinden farklı $\psi$'ler farklı $\chi$'ler verir. Bir $\chi$ karakteri ancak ve ancak $m$ ile aralarında asal olan bütün $a \equiv 1 \pmod{m'}$ sayıları için $\chi(a) = 1$ ise $m'$'den gelir.

$\chi$'nin $m_1$'den ve $m_2$'den geldiğini varsayın. O zaman $m_0 = \gcd(m_1, m_2)$'den gelir. Bunu görmek için $a \equiv 1 \pmod{m_0}$, $m$ ile aralarında asal olsun. $b \equiv 1 \pmod{m_1}$ ve $b \equiv a \pmod{m_2}$ olan bir $b$ tam sayısı vardır ve bu sayı $m_1$ ve $m_2$ ile aralarında asaldır. $m' = \operatorname{lcm}(m_1, m_2)$ ile aralarında asal olan bir sınıf, $m$ ile aralarında asal sayılar içerir, dolayısıyla $b$'yi $m$ ile aralarında asal seçebiliriz. O zaman $\chi(b) = 1$'dir ve $a/b \equiv 1 \pmod{m_2}$ olduğundan $\chi(a) = \chi(b)$ olur. Demek ki $\chi$'nin geldiği en küçük bir $m_\chi$ modülü vardır ve bu, ötekilerin hepsini böler. Bu sayı $\chi$'nin *kondüktörüdür*. $\chi$'nin ardındaki, $m_\chi$ modülündeki karakter $\chi^*$ ile yazılır ve $\chi = \chi^*$ olan bir karaktere *ilkel* denir. $\gcd(a, m) = 1$ için $\chi^*(a) = \chi(a)$'dır. Öteki $a$'lar için $\chi(a)$ değeri $0$'dır, ama $\chi^*(a)$, $0$'dan farklı olabilir. $\chi = 1$ için kondüktör $1$'dir ve bütün $a$'lar için $\chi^*(a) = 1$'dir.

## L-fonksiyonları

::: definition def:dzet-l-function (Dirichlet L-fonksiyonu)
$m$ modülündeki bir $\chi$ karakterinin **Dirichlet L-fonksiyonu** (Dirichlet L-function) şudur:
$$ L(s, \chi) = \sum_{a=1}^{\infty} \frac{\chi(a)}{a^s} . $$
:::

::: lean def:dzet-l-function
:::

Seri $\operatorname{Re} s > 1$ için mutlak yakınsar. Bütün $a, b$ için $\chi(ab) = \chi(a)\chi(b)$ olduğundan, $\zeta(s)$'nin Euler çarpımının ispatı orada şunu verir:
$$ L(s, \chi) = \prod_p \frac{1}{1 - \chi(p)p^{-s}} . $$ {#eq:dzet-l-euler}
$1$ modülündeki karakter için bu, $\zeta(s)$'dir. $\chi \neq 1$ olsun. @lem:dzet-characters lemmasının 3. maddesi gereğince $\chi(a)$'nın ardışık $m$ tam sayı üzerinden toplamı $0$'dır. Demek ki $\chi(1) + \dots + \chi(N)$ toplamlarının mutlak değeri en çok $m$'dir. $b = 0$ ile @prop:dzet-half-plane gereğince seri $\operatorname{Re} s > 0$ için yakınsar ve $L(s, \chi)$ orada holomorftur. Özel olarak $L(1, \chi)$ bir sayıdır.

::: theorem thm:dzet-factorization (Bir siklotomik cismin zeta fonksiyonu) {lean="none: the zeta function of a cyclotomic field as a product of L-functions needs the Euler product over the prime ideals and the splitting law, which Mathlib does not have"}
$m \geq 1$ ve $K = \mathbb{Q}(\zeta_m)$ olsun. O zaman $\operatorname{Re} s > 1$ için
$$ \zeta_K(s) = \prod_{\chi} L(s, \chi^*) , $$
olur; burada $\chi$, $m$ modülündeki $\varphi(m)$ karakteri dolaşır.
:::

::: proof
Bütün Euler çarpımları mutlak yakınsar. Demek ki her $p$ asalındaki çarpanları karşılaştırmak yeterlidir. $p \nmid m'$ ile $m = p^km'$ ve $f$, $p$'nin $m'$ modülündeki mertebesi olsun.

@prop:cyfd-splitting gereğince $K$'de $p$'nin üstünde $\varphi(m')/f$ asal vardır ve her birinin kalan sınıfı derecesi $f$'dir. Demek ki $\zeta_K(s)$'nin $p$'deki çarpanı $(1 - p^{-fs})^{-\varphi(m')/f}$'dir.

Sağ tarafta $\chi^*(p) \neq 0$ olması, $p$'nin $\chi$'nin kondüktörünü bölmediği anlamına gelir. Kondüktör $m$'yi böler, dolayısıyla bu, onun $m'$'yi böldüğü, yani $\chi$'nin $m'$ modülündeki bir $\psi$ karakterinden geldiği anlamına gelir. O zaman $\chi^*(p) = \psi(p)$ olur. Demek ki sağdaki çarpan, $m'$ modülündeki $\varphi(m')$ tane $\psi$ karakteri üzerinden $(1 - \psi(p)p^{-s})^{-1}$'in çarpımıdır. $G = (\mathbb{Z}/m'\mathbb{Z})^{\times}$, $g$, $p$'nin sınıfı ve $T = p^{-s}$ olmak üzere @lem:dzet-characters lemmasının 4. maddesi gereğince bu, $(1 - p^{-fs})^{-\varphi(m')/f}$'dir.
:::

$\chi^*$ yerine $\chi$ ile formül, $m$'yi bölen asallarda yanlış olurdu. Teoremin iki tarafı $\operatorname{Re} s > 1 - 1/\varphi(m)$ için meromorftur, dolayısıyla özdeşlik teoremi gereğince orada çakışırlar.

::: example ex:dzet-zeta-12 ($\mathbb{Q}(\zeta_{12})$ için dört karakter)
$(\mathbb{Z}/12\mathbb{Z})^{\times} = \{1, 5, 7, 11\}$ grubunun dört karakteri vardır. Bunların ardındaki ilkel karakterler $1$, $\chi_{-4}$, $\chi_{-3}$ ve $\chi_{12}$'dir: biri $\mathbb{Q}$ için ve $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt{-3})$, $\mathbb{Q}(\sqrt3)$ kuadratik alt cisimlerinin her biri için birer tane. Demek ki $\zeta_K(s) = \zeta(s)L(s, \chi_{-4})L(s, \chi_{-3})L(s, \chi_{12})$ olur. $p = 2$'de $\chi_{-4}$ ve $\chi_{12}$ karakterleri $0$'dır ve $\chi_{-3}(2) = -1$'dir. Öteki iki çarpanın çarpımı $(1 - 2^{-s})^{-1}(1 + 2^{-s})^{-1} = (1 - 4^{-s})^{-1}$'dir. Bu, normu $4$ olan tek bir asala aittir ve gerçekten $m' = 3$ ve $f = 2$'dir.
:::

## Hiçbir L-fonksiyonu 1'de sıfır değildir

::: corollary cor:dzet-nonvanishing (L-fonksiyonları 1'de sıfır olmaz)
$\chi \neq 1$, $m$ modülünde bir karakter olsun. O zaman $L(1, \chi) \neq 0$'dır.
:::

::: proof
@thm:dzet-factorization içinde $1$ karakteri, $s = 1$'de basit kutbu olan $\zeta(s)$ çarpanını verir. Öteki bütün çarpanlar $s = 1$'de holomorftur. Bunlardan biri $s = 1$'de $0$ olsaydı bu sıfır kutbu götürür ve çarpım $s = 1$'de holomorf olurdu. Ama @thm:dzet-class-number-formula gereğince $\zeta_K$'nin orada bir kutbu vardır. Demek ki $L(1, \chi^*) \neq 0$'dır. @eq:dzet-l-euler gereğince
$$ L(s, \chi) = L(s, \chi^*)\prod_{p \mid m}(1 - \chi^*(p)p^{-s}) $$
eşitliği $\operatorname{Re} s > 1$ için ve özdeşlik teoremi gereğince $\operatorname{Re} s > 0$ için geçerlidir. $s = 1$'de sonlu çarpımın hiçbir çarpanı $0$ değildir, çünkü $\lvert\chi^*(p)p^{-1}\rvert < 1$'dir.
:::

::: lean cor:dzet-nonvanishing
:::

::: theorem thm:dzet-dirichlet (Aritmetik dizilerdeki asallar üzerine Dirichlet teoremi)
$m \geq 1$ ve $\gcd(a, m) = 1$ olsun. O zaman şu koşulu sağlayan bir $C$ sabiti vardır:
$$ \left\lvert \sum_{p \equiv a \, (m)} \frac{1}{p^s} - \frac{1}{\varphi(m)}\log\frac{1}{s - 1} \right\rvert \leq C \qquad \text{şunun için: } 1 < s < 2 . $$
Demek ki sonsuz sayıda $p \equiv a \pmod m$ asalı vardır.
:::

::: proof
$1 < s < 2$ olsun. Bu ispatta $O(1)$, $s$'nin, $s$'ye bağlı olmayan bir sınırı olan bir fonksiyonudur. $m$ modülündeki bir $\chi$ karakteri için şu olsun:
$$ \ell_\chi(s) = \sum_p\sum_{k=1}^{\infty}\frac{\chi(p)^k}{k\,p^{ks}} . $$
Çift katlı seri mutlak yakınsar ve @eq:dzet-l-euler ile logaritmanın serisi gereğince $e^{\ell_\chi(s)} = L(s, \chi)$ olur. $k \geq 2$ olan terimlerin birlikte mutlak değeri en çok $\sum_p\sum_{k \geq 2}p^{-k} = \sum_p\frac{1}{p(p-1)} \leq 1$'dir. Demek ki şu geçerlidir:
$$ \sum_p\frac{\chi(p)}{p^s} = \ell_\chi(s) + O(1) . $$ {#eq:dzet-log-l}

*$1$ karakteri.* Burada $L(s, 1) = \zeta(s)\prod_{p \mid m}(1 - p^{-s})$'dir. $(s-1)\zeta(s)$ fonksiyonu $[1, 2]$ üzerinde sürekli ve pozitiftir ve $s = 1$'deki değeri $1$'dir. Demek ki $\ell_1(s) = \log L(s, 1)$ gerçek sayısı $\log\frac{1}{s-1} + O(1)$'dir.

*Bir $\chi \neq 1$ karakteri.* @cor:dzet-nonvanishing gereğince $L(1, \chi) \neq 0$'dır. Demek ki bir $(1, 1 + \delta)$ aralığındaki $s$ için $L(s, \chi)$ sayısı, merkezi $L(1, \chi)$ ve yarıçapı $\frac12\lvert L(1, \chi)\rvert$ olan disktedir. Bu disk üzerinde sürekli ve sınırlı bir $\lambda$ logaritması vardır. $\ell_\chi$ serisi $s \geq s_0 > 1$ için düzgün yakınsar. Demek ki $\ell_\chi(s) - \lambda(L(s, \chi))$ süreklidir ve değerleri $2\pi i$'nin tam katlarıdır. Dolayısıyla sabittir ve $\ell_\chi$, $(1, 1 + \delta)$ üzerinde sınırlıdır. $1 + \delta \leq s < 2$ için $\lvert\ell_\chi(s)\rvert \leq \sum_p\sum_k p^{-k(1+\delta)}$ olur. Demek ki $\ell_\chi(s) = O(1)$'dir.

*$a$'nın sınıfı.* $pa^{-1}$ elemanı için @lem:dzet-characters lemmasının 3. maddesi gereğince $\sum_\chi\chi(a)^{-1}\chi(p)$ toplamı $p \equiv a \pmod m$ için $\varphi(m)$'dir ve öteki bütün asallar için $0$'dır. Demek ki şu geçerlidir:
$$ \sum_{p \equiv a \, (m)}\frac{1}{p^s} = \frac{1}{\varphi(m)}\sum_\chi\chi(a)^{-1}\sum_p\frac{\chi(p)}{p^s} = \frac{1}{\varphi(m)}\log\frac{1}{s-1} + O(1) . $$
Sağ taraf $s \to 1$ için sınırlı değildir. Sonlu bir toplam sınırlı olurdu.
:::

::: lean thm:dzet-dirichlet
:::

Ana terim her $a$ sınıfı için aynıdır. Demek ki hiçbir sınıf kayırılmaz ve @fig:dzet-progressions bunu $m = 20$ için gösterir. İki sınıftaki $x$'e kadar olan asalların sayılarının oranlarının $1$'e yakınsaması daha derin bir teoremdir; onu de la Vallée Poussin ispatlamıştır [@vallee1896].

::: figure fig:dzet-progressions {fig=t2-dzet-progressions width=0.85}
$20$ modülünde $20$ ile aralarında asal olan sekiz sınıfta, $10\,000$'in altındaki, $2$ ve $5$ dışındaki $1227$ asal. Kesikli çizgi $1227/8$ ortalamasıdır. $7$ ile biten asallar, $7$ ve $17$ sınıflarının asallarıdır.
:::

::: check chk:dzet-l-functions
1. $5$ modülündeki karakterleri $2$'deki değerleriyle listeleyin. Kondüktörleri nelerdir?
2. $15$ modülündeki hangi karakterler $3$ modülünden, hangileri $5$ modülünden gelir?
3. $K = \mathbb{Q}(\zeta_8)$ için $\zeta_K(s)$'yi dört serinin çarpımı olarak yazın ve $p = 3$'teki ve $p = 17$'deki çarpanını bulun.
:::
