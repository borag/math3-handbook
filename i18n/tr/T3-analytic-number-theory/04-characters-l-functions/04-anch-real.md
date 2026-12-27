---
title: "Gerçek karakterler"
source: content/T3-analytic-number-theory/04-characters-l-functions/04-anch-real.md
source_hash: "bebf9813"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değerlerinin hepsi $0$, $1$ ve $-1$ arasından olan bir karaktere **gerçek karakter** (real character) denir. $2$'den farklı her $p$ asalı için $\big( \frac np \big)$ Legendre sembolü bunlardan biridir. Gerçek karakterler Bölüm 5 ve 8'de zor durumdur. Bu yüzden hepsini listeliyoruz.

## Yapı taşları

$2$ asalında üç karaktere ihtiyacımız var. Tek sayı olan $n$ için
$$ \chi_{-4}(n) = (-1)^{\frac{n - 1}{2}} , \qquad \chi_8(n) = (-1)^{\frac{n^2 - 1}{8}} , \qquad \chi_{-8}(n) = \chi_{-4}(n) \, \chi_8(n) , $$
olsun ve çift sayı olan $n$'lerdeki değerler $0$ olsun. $n = 1, 3, 5, 7$'de $\chi_8$'in değerleri $1, -1, -1, 1$'dir. $2$'den farklı bir $p$ asalı için $p^* = (-1)^{\frac{p - 1}{2}} p$ ve $\chi_{p^*}(n) = \big( \frac np \big)$ alın. Demek ki $p^* \equiv 1 \pmod 4$'tür. Örneğin $3^* = -3$ ve $5^* = 5$'tir.

::: definition def:anch-fundamental (Temel diskriminantlar)
$-4$, $8$, $-8$ sayıları ve $2$'den farklı $p$ asalları için $p^*$ sayıları asal diskriminantlardır. Bir temel diskriminant, $r \ge 1$ olmak üzere, ikişer ikişer aralarında asal olan asal diskriminantların bir $D = P_1 \cdots P_r$ çarpımıdır. Böyle bir $D$ için $\chi_D = \chi_{P_1} \cdots \chi_{P_r}$ olsun; bu, $|D|$ modülünde bir karakterdir.
:::

Çarpanları $D$ belirler: $2$'den farklı her $p \mid D$ asalı için bunlardan biri $p^*$'dır ve $D$'nin bunların hepsine bölünmesinden çıkan sayı $1$, $-4$, $8$ ya da $-8$'dir. Demek ki temel diskriminantlar, $D \neq 1$ olan karesiz $D \equiv 1 \pmod 4$ sayıları ile, $m$ karesiz ve $m \equiv 2$ ya da $3 \pmod 4$ olmak üzere $D = 4m$ sayılarıdır. İlkleri $-3$, $-4$, $5$, $-7$, $8$, $-8$, $-11$, $12$, $13$ ve $-15$'tir. Örneğin $12 = (-3)(-4)$'tür.

## Liste

::: theorem thm:anch-real-characters (Gerçek ilkel karakterler)
1. Modülü $1$'den büyük olan gerçek ilkel karakterler, $D$ temel diskriminantlarının $\chi_D$ karakterleridir. $\chi_D$'nin modülü $|D|$'dir ve farklı $D$'ler farklı karakterler verir.
2. $\chi_D(-1)$, $D$'nin işaretidir.
3. $n > 0$ tek sayısı için $\chi_D(n)$ değeri $\big( \frac Dn \big)$ Jacobi sembolüdür. $2$ asalında
$$ \chi_D(2) = \begin{cases} 1 & \text{eğer } D \equiv 1 \pmod 8 , \\ -1 & \text{eğer } D \equiv 5 \pmod 8 , \\ 0 & \text{eğer } D \text{ çift ise.} \end{cases} $$
:::

::: proof

*Adım 1: 2'den farklı asalların kuvvetleri.* $g$, $p^k$ modülünde bir ilkel kök olsun. Gerçek bir karakterde $\chi(g) = \pm 1$'dir, dolayısıyla bunlardan iki tane vardır. Biri $\chi_0$'dır. $\big( \frac gp \big) = -1$ olduğundan ötekini Legendre sembolü indükler. O, yalnızca $k = 1$ için ilkeldir.

*Adım 2: 2'nin kuvvetleri.* $2$ modülünde yalnızca, kondüktörü $1$ olan $\chi_0$ vardır. $4$ modülünde $\chi_{-4}$ karakteri ilkeldir. $k \ge 3$ olsun. $2^k$ modülündeki gerçek bir karakterde $\chi(5) = \pm 1$'dir, dolayısıyla çift sayı olan $j$ için $\chi(5^j) = 1$'dir. $n \equiv 1 \pmod 8$ olanlar, $j$'nin çift sayı olduğu $5^j$'lerdir, çünkü tek sayı olan $j$ için $5^j \equiv 5$, ayrıca $-5^j \equiv 7$ ya da $3$'tür. Demek ki $\chi$, $8$ modülünden indüklenmiştir ve yalnızca $k = 3$ için ilkel olabilir. $8$ modülünde, $d = 4$ için @eq:anch-induced-test testi $\chi(5) = 1$ olup olmadığını sorar. Demek ki tam olarak $\chi(5) = -1$ olan iki karakter ilkeldir. Bunlar $\chi_8$ ve $\chi_{-8}$'dir.

*Adım 3: bütün modüller.* $\chi$, $q > 1$ modülünde bir karakter olsun ve onu $q$'daki her asal kuvveti için bir çarpanı olan bir çarpım olarak yazın (@thm:anch-count). @lem:anch-conductor-product gereğince $\chi$ ancak ve ancak bütün çarpanlar ilkelse ilkeldir. @thm:anch-count ispatı gereğince her çarpanın değerleri $\chi$'nin de değerleridir, dolayısıyla $\chi$ ancak ve ancak bütün çarpanlar gerçekse gerçektir. O zaman Adım 1 ve 2 gereğince çarpanlar, aralarında asal olan asal diskriminantlarla $\chi_{P_1}, \dots, \chi_{P_r}$'dir ve $q = |D|$ ile $\chi = \chi_D$'dir. Farklı $D$'lerin bir asaldaki çarpanı farklıdır ve çarpanlar biriciktir.

*Adım 4: işaret.* Formüllerden $\chi_{-4}(-1) = -1$, $\chi_8(-1) = 1$ ve $\chi_{-8}(-1) = -1$'dir. @prop:rcp-jacobi-rules gereğince $\chi_{p^*}(-1) = \big( \frac{-1}{p} \big) = (-1)^{\frac{p - 1}{2}}$'dir ve bu, $p^*$'ın işaretidir. Demek ki 2. madde asal diskriminantlar için geçerlidir ve maddenin iki tarafı da çarpımsaldır.

*Adım 5: sembol.* $n > 0$ tek sayı olsun. $\chi_D(n) = \big( \frac Dn \big)$'nin iki tarafı da $D$'ye göre çarpımsaldır, bu yüzden $D$ bir asal diskriminant olsun. $\big( \frac{-4}{n} \big) = \big( \frac{-1}{n} \big) = \chi_{-4}(n)$ ve $\big( \frac 8n \big) = \big( \frac 2n \big) = \chi_8(n)$'dir, bunların çarpımı da $-8$ durumudur. $D = p^*$ olsun. $p \mid n$ için iki taraf da $0$'dır, $p \nmid n$ için ise @thm:rcp-jacobi-reciprocity teoremini kullanın:
$$ \Big( \frac{p^*}{n} \Big) = \Big( \frac{-1}{n} \Big)^{\frac{p - 1}{2}} \Big( \frac pn \Big) = (-1)^{\frac{p - 1}{2} \cdot \frac{n - 1}{2}} \Big( \frac pn \Big) = \Big( \frac np \Big) . $$
$2$ asalı ve tek sayı olan $D$ için, $p \equiv \pm 1 \pmod 8$, yani $p^* \equiv 1 \pmod 8$ ise $\big( \frac 2p \big) = 1$, $p^* \equiv 5 \pmod 8$ ise $\big( \frac 2p \big) = -1$ olduğuna dikkat edin. $8$ modülünde $5 \cdot 5 \equiv 1$ olduğundan, $p \mid D$'ler üzerinden çarpım $D \equiv 1$ için $1$, $D \equiv 5$ için $-1$'dir.
:::

Demek ki $n > 0$ tek sayısı için $\big( \frac Dn \big)$ sembolü yalnızca $n$'nin $|D|$ modülündeki sınıfına bağlıdır.

::: example ex:anch-minus-163 (Birçok eşit değeri olan bir karakter)
$D = -163$ olsun; bu bir asal diskriminanttır. Burada $p \le 37$ olan on iki asalın hepsi için $\chi_D(p) = -1$'dir ve $\chi_D(41) = \chi_D(43) = 1$'dir. Demek ki $n \le 40$ için $\chi_D(n)$, $n$'nin katlılığıyla sayılan asal çarpanlarının sayısı çift ise $1$, tek ise $-1$'dir.
:::

T2'de $\chi_D$, diskriminantı $D$ olan kuadratik cismin karakteridir ve $\chi_D(p)$, $p$ asalının orada nasıl ayrıştığını söyler.

::: check chk:anch-real
1. $-20$ bir temel diskriminant mıdır? $20$ öyle midir? $-12$ öyle midir?
2. $\chi_{21}(2)$, $\chi_{21}(5)$ ve $\chi_{21}(-1)$'i bulun.
3. $24$ modülünde kaç gerçek karakter vardır ve bunlara hangi $D$'ler aittir?
:::
