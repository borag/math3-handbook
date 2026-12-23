---
title: Rasyonel dönme sayıları
source: content/N10-dynamical-systems/06-circle-homeomorphisms/03-rotn-rational.md
source_hash: "94c28ddc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p/q$ kadar bir dönmenin yalnızca periyodik yörüngeleri vardır ve hepsinin asal periyodu $q$'dur. Dönme sayısı $p/q$ olan bir çember homeomorfizmasının en az bir periyodik yörüngesi vardır ve bütün periyodik yörüngelerinin asal periyodu $q$'dur. Bu yörüngeler çember üzerinde dönmenin bir yörüngesinin sırasıyla dizilir ve diğer her yörünge bunlardan birine yakınsar.

## Periyodik noktalar

Rasyonel sayıları en sade biçimde yazarız: $q \ge 1$ olmak üzere $p/q$. Sonraki lemmadaki iki eşitsizlik bu kısmın araçlarıdır.

::: lemma lem:rotn-compare (Bir rasyonel sayıyla karşılaştırma)
$F$, bir çember homeomorfizmasının yükseltmesi olsun ve $p$ ile $q \ge 1$ tam sayılar olsun.

1. Bir $x$ için $F^q(x) \ge x + p$ ise $\rho(F) \ge p/q$ olur. Her $x$ için $F^q(x) > x + p$ ise $\rho(F) > p/q$ olur.
2. Bir $x$ için $F^q(x) \le x + p$ ise $\rho(F) \le p/q$ olur. Her $x$ için $F^q(x) < x + p$ ise $\rho(F) < p/q$ olur.
:::

::: proof
$F^q(x) \ge x + p$ olsun. $F^q$ artan olduğu ve tam sayı ötelemeleriyle değişmeli olduğu için $F^{2q}(x) \ge F^q(x + p) = F^q(x) + p \ge x + 2p$ olur ve tümevarımla $F^{jq}(x) \ge x + jp$ bulunur. Buradan $\rho(F) = \lim_j (F^{jq}(x) - x)/(jq) \ge p/q$ çıkar. Her $x$ için $F^q(x) - x - p > 0$ ise, periyodu $1$ olan bu sürekli fonksiyonun pozitif bir minimumu vardır, ona $\delta$ diyelim. Aynı tümevarım $F^{jq}(x) \ge x + j(p + \delta)$ verir ve $\rho(F) \ge (p + \delta)/q$ olur. İkinci madde, eşitsizlikler ters çevrilerek aynı biçimde ispatlanır.
:::

::: theorem thm:rotn-rational (Rasyonel dönme sayıları)
$f$ bir çember homeomorfizması ve $p/q$ en sade biçimde bir kesir olsun.

1. $1$ modülünde $\rho(f) = p/q$ ise $f$'nin asal periyodu $q$ olan bir periyodik noktası vardır ve $\rho(F) = p/q$ olan $F$ yükseltmesi için $x$ noktası ancak ve ancak $F^q(x) = x + p$ ise periyodiktir. Tersine, $f$'nin asal periyodu $q$ olan bir periyodik noktası varsa, $q$ ile aralarında asal bir $k$ tam sayısı için $1$ modülünde $\rho(f) = k/q$ olur.
2. $\rho(f) = p/q$ ise $f$'nin her periyodik noktasının asal periyodu $q$'dur.
3. $\rho(f)$ irrasyonel ise $f$'nin periyodik noktası yoktur.
:::

::: proof
$F$, $\rho(F) = p/q$ olan bir yükseltme olsun ve $G = F^q - p$ alalım. Bu, @thm:rotn-rotation-number gereğince $\rho(G) = q\rho(F) - p = 0$ olan ve $f^q$'nun yükseltmesi olan bir dönüşümdür.

$G$'nin bir sabit noktası vardır. Aksi hâlde $G(x) - x$ işaretini değiştirmez ve $q = 1$, $p = 0$ ile @lem:rotn-compare gereğince ya $\rho(G) > 0$ ya da $\rho(G) < 0$ olur. $G$'nin bir sabit noktası, $F^q(x) = x + p$ olan bir noktadır ve çember üzerindeki görüntüsü için $f^q(\pi(x)) = \pi(x)$ olur. Demek ki $f$'nin bir periyodik noktası vardır.

Şimdi $\pi(x)$, $f$'nin herhangi bir periyodik noktası olsun ve bir $n \ge 1$ için $f^n(\pi(x)) = \pi(x)$ olsun. O zaman bir $k$ tam sayısı için $F^n(x) = x + k$ olur, dolayısıyla $F^{jn}(x) = x + jk$ ve $\rho(F) = k/n$ bulunur. Yani $k/n = p/q$ ve bir $d \ge 1$ tam sayısı için $n = dq$ ve $k = dp$ olur. Buradan $G^d(x) = F^{dq}(x) - dp = x$ çıkar. $G(x) > x$ olsaydı, $G$ artan olduğu için $G^2(x) > G(x)$ olurdu ve sonunda $G^d(x) > x$ çıkardı. Bu yanlıştır, $G(x) < x$ de yanlıştır. Demek ki $G(x) = x$, yani $F^q(x) = x + p$ ve $\pi(x)$'in asal periyodu $r$, $q$'yu böler. Aynı biçimde $F^r(x) = x + s$ ise $\rho(F) = s/r$ olur ve $p/q$ en sade biçimde olduğu için $r = q$ bulunur. Bu, 2. maddeyi ve 1. maddenin geri kalanını ispatlar.

$f$'nin asal periyodu $q$ olan bir periyodik noktası varsa, yukarıdaki tartışma bir $k$ tam sayısı için $\rho(F) = k/q$ verir ve $\rho(f)$ rasyonel olur. Bu, 3. maddeyi ve 1. maddedeki karşıt yönü ispatlar; burada pay $q$ ile aralarında asaldır: $q' < q$ olmak üzere $k/q = p'/q'$ olsaydı, 2. madde gereğince periyodik noktaların asal periyodu $q'$ olurdu.
:::

İlk madde Mathlib'de `CircleDeg1Lift.translationNumber_eq_rat_iff` olarak bulunur: sürekli bir yükseltmenin öteleme sayısı ancak ve ancak bir $x$ için $F^n(x) = x + m$ ise $m/n$ olur. Özellikle ancak ve ancak $f$'nin bir sabit noktası varsa $\rho(f) = 0$ olur.

## Periyodik bir yörüngenin sırası

$p/q$ kadar dönme, bir yörüngenin noktalarını, yörüngenin $q$ noktası arasında dairesel sıraya göre $p$ yer ileri taşır. $f$'nin periyodik bir yörüngesi de aynı biçimde dizilir.

::: proposition prop:rotn-order (Yörüngeler dönmedeki gibi sıralanır)
$F$, $\rho(F) = \rho$ olan bir çember homeomorfizmasının yükseltmesi olsun ve $x \in \mathbb{R}$ olsun. $\rho$ irrasyonel ise bütün $n_1, m_1, n_2, m_2$ tam sayıları için
$$ F^{n_1}(x) + m_1 < F^{n_2}(x) + m_2 \iff n_1 \rho + m_1 < n_2 \rho + m_2 . $$ {#eq:rotn-order}
$\rho = p/q$ ve $F^q(x) = x + p$ ise, iki kesin eşitsizlik de $\le$ ile değiştirilerek aynısı geçerlidir.
:::

::: proof
$\rho$ irrasyonel olsun ve $F^{n_1}(x) + m_1 < F^{n_2}(x) + m_2$ olduğunu varsayalım. $y = F^{n_2}(x)$, $k = n_1 - n_2$ ve $m = m_2 - m_1$ alalım. O zaman $F^k(y) < y + m$ olur. $k = 0$ ise $m > 0$ olur ve iddia doğrudur. $k > 0$ ise $F^k(z) - z - m$ sürekli fonksiyonunun sıfırı yoktur, çünkü bir sıfır periyodik bir nokta olurdu ve @thm:rotn-rational gereğince $\rho$ rasyonel olurdu. Fonksiyon $y$'de negatiftir, bu yüzden her yerde negatiftir. @lem:rotn-compare gereğince $\rho < m/k$ olur, yani $n_1 \rho + m_1 < n_2 \rho + m_2$. $k < 0$ ise $z = F^k(y)$ alalım. O zaman $-k > 0$ olmak üzere $F^{-k}(z) > z - m$ olur ve aynı biçimde $-k\rho > -m$ çıkar, sonuç aynıdır. Karşıt yön, indislerin yerleri değiştirilerek elde edilir, çünkü iki yanda da eşitlik olamaz: $n_1 \ne n_2$ iken $F^{n_1}(x) + m_1 = F^{n_2}(x) + m_2$ olsaydı $\pi(x)$ periyodik olurdu. Rasyonel durum @exr:rotn-order alıştırmasının konusudur.
:::

Demek ki $n\rho + m \mapsto F^n(x) + m$ dönüşümü sırayı korur. Çember üzerinde bu, $x_j = f^j(x)$ noktalarının, $0$'ın dönme altındaki yörüngesinin $j\rho$ noktalarıyla aynı dairesel sırada birbirini izlemesi anlamına gelir. $\rho = p/q$ olan periyodik bir yörünge için, çemberde pozitif yönde dönerken yörüngenin $x_0$'dan sonraki noktası, $jp \equiv 1 \pmod q$ olan $x_j$'dir.

## Öbür yörüngeler nereye gider

::: proposition prop:rotn-rational-limit (Her yörünge periyodik bir yörüngeye yakınsar)
$f$, $\rho(f) = p/q$ olan bir çember homeomorfizması olsun. Her $x$ noktası için $\omega$-limit kümesi $\omega(x)$ periyodik bir yörüngedir.
:::

::: proof
$F$, $\rho(F) = p/q$ olan bir yükseltme olsun ve @thm:rotn-rational ispatındaki gibi $G = F^q - p$ alalım. Sabit noktalarının $\Phi$ kümesi kapalıdır, boş değildir ve $1$ kadar ötelemeye göre değişmezdir. $x \notin \Phi$ olsun, diyelim $G(x) > x$, ve $z$, $x$'in üstündeki en küçük $\Phi$ noktası olsun. $G$ artan olduğu için $x < G(x) < G(z) = z$ olur ve tümevarımla $G^n(x)$ artar ve $z$'nin altında kalır. Limiti $w$, süreklilik gereğince $G(w) = w$ sağlar, yani $w \in \Phi$ ve $w = z$ olur. $G(x) < x$ durumu aynıdır. Demek ki $f^{qn}(\pi(x))$, periyodik $\pi(z)$ noktasına yakınsar ve her $j$ için $f^{qn + j}(\pi(x))$, $f^j(\pi(z))$'ye yakınsar. Dolayısıyla $\omega(x)$, $\pi(z)$'nin yörüngesidir.
:::

@fig:rotn-periodic içindeki resim bunu, dönme sayısı $\frac25$ olan bir Arnold ailesi üyesi için gösteriyor. Biri çeken, biri iten iki periyodik yörüngesi vardır. Diğer her yörünge iten yörüngeden uzaklaşır ve çeken yörüngeye yaklaşır. Periyodik olsun olmasın her yörünge, çeken yörüngenin noktaları arasındaki beş yayı $\frac25$ kadar dönmenin sırasıyla ziyaret eder.

::: figure fig:rotn-periodic {fig=n10-rotn-periodic panels=2 width=1.0}
$\omega = 0.405$ ve $K = 0.9$ için @eq:rotn-arnold içindeki $f_{\omega, K}$ dönüşümü, $\rho = \frac25$ değerine sahiptir. (a) $[0, 1]$ üzerinde $F^5(x) - x - 2$ fonksiyonunun grafiği. Eğimi negatif olan beş sıfırı, $0.0322$ noktasından geçen çeken $5$-çevrimi oluşturur. Eğimi pozitif olan beş sıfırı ise iten bir $5$-çevrimi oluşturur. (b) Çember üzerinde çeken çevrim, noktalar yörünge sırasıyla numaralanmış olarak: her adım, $\frac25$ kadar dönmenin yaptığı gibi, beş nokta arasında iki yer ilerler.
:::

@thm:rotn-rational, dönme sayısının birçok durumda kesin olarak hesaplanabilmesinin nedenidir: bir periyodik yörünge bulunduğunda dönme sayısı bilinir. Bir dönüşüm ailesinde dönme sayısının bu kadar sık rasyonel çıkmasının da nedenidir; @sec:rotn-staircase kısmında bu kesinleştirilir.

::: check chk:rotn-rational
1. Bir çember homeomorfizmasının asal periyodu $6$ olan bir noktası var. Dönme sayısı ne olabilir?
2. Bir çember homeomorfizmasının hem bir sabit noktası hem de asal periyodu $2$ olan bir noktası olabilir mi?
3. $\rho = \frac37$ olan periyodik bir yörünge $x_0, \ldots, x_6$ olsun. Çemberde pozitif yönde $x_0$'ı hangi nokta izler?
:::
