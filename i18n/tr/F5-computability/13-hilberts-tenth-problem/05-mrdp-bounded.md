---
title: Sınırlı evrensel niceleyiciler
source: content/F5-computability/13-hilberts-tenth-problem/05-mrdp-bounded.md
source_hash: "19127c5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tümel evetleme, tikel evetleme ve $\exists$ bir bağıntının Diofant olmasını korur (@prop:mrdp-closure). Sınırlı bir evrensel niceleyici olan $\forall k \le y$, $y + 1$ koşulun tümel evetlemesidir. Ama $y$ bir değişkendir, bu yüzden tümel evetlemenin sabit bir uzunluğu yoktur. Sınırlı niceleyici teoremi, bütün tanıkları Çin kalan teoremi ile tek bir sayıya sığdırır. Davis, Putnam ve Robinson teoremi üstel Diofant bağıntıları için ispatladı [@davisputnamrobinson1961]. Aşağıdaki saf Diofant biçimini ise Davis verdi [@davis1973].

::: theorem thm:mrdp-bounded (Sınırlı niceleyici teoremi) {lean="none: the proof is long and is left to a later pass"}
$P(y, u, k, x_1, \dots, x_m, a_1, \dots, a_n)$ tam sayı katsayılı bir polinom olsun. O zaman $\mathbb{N}^{2 + n}$ üzerindeki
$$ R(y, u, a) \iff \forall k \, (1 \le k \le y \to \exists x_1 \le u \cdots \exists x_m \le u \; P(y, u, k, x, a) = 0) $$
bağıntısı Diofant bağıntısıdır.
:::

::: proof
$C$, $P$'nin katsayılarının mutlak değerlerinin toplamı, $D$ onun derecesi olsun ve $Q = C (y + u + a_1 + \cdots + a_n + 1)^D + y + u$ alalım. $k \le y$ ve $x_i \le u$ için her tek terimlinin mutlak değeri en çok $(y + u + \sum a_i + 1)^D$'dir. Bu yüzden $|P(y, u, k, x, a)| < Q$ olur. $R(y, u, a)$'nın ancak ve ancak şu koşulları sağlayan $c, t, e_1, \dots, e_m$ varsa doğru olduğunu gösteririz:

1. $t = Q!$,
2. $1 + c t = \prod_{k = 1}^{y} (1 + k t)$,
3. $i = 1, \dots, m$ için $1 + c t$, $\prod_{j = 0}^{u} (e_i - j)$ çarpımını böler,
4. $1 + c t$, $P(y, u, c, e_1, \dots, e_m, a)$ değerini $\mathbb{Z}$ içinde böler.

(1)'den (4)'e kadar olan koşulların sağlandığını varsayalım ve $1 \le k \le y$ olan bir $k$ seçelim. $p$, $1 + kt$ sayısının bir asal çarpanı olsun. O zaman $p \nmid t$ olur. $t = Q!$ olduğundan $p > Q$ çıkar. (2) gereğince $p \mid 1 + ct$ olur. Bu durumda $ct \equiv -1 \equiv kt \pmod p$ ve $c \equiv k \pmod p$ elde edilir. $e_i$'nin $p$ modülündeki kalanı $x_i$ olsun. (3) gereğince bir $j \le u < p$ için $p \mid e_i - j$ olur, yani $x_i = j \le u$ çıkar. (4) gereğince $P(y, u, k, x, a) \equiv P(y, u, c, e, a) \equiv 0 \pmod p$ olur. $|P(y, u, k, x, a)| < Q < p$ olduğundan $P(y, u, k, x, a) = 0$ elde edilir.

Tersine, $R(y, u, a)$ doğru olsun ve her $k$ için $x_{k, i} \le u$ tanıkları verilsin. $t = Q!$ alalım. $\prod_k (1 + kt) \equiv 1 \pmod t$ olduğundan (2), $c$'yi tanımlar. $1 + kt$ modülleri ikişer ikişer aralarında asaldır: $k < l$ için $1 + kt$ ve $1 + lt$ sayılarını bölen bir asal, $l(1 + kt) - k(1 + lt) = l - k < Q$ sayısını da böler. Bu durumda $t$'yi böler ki bu imkânsızdır. Ayrıca $ct \equiv kt \pmod{1 + kt}$ ve $\gcd(t, 1 + kt) = 1$ olduğundan $c \equiv k \pmod{1 + kt}$ olur. Çin kalan teoremi ile her $k$ için $e_i \equiv x_{k, i} \pmod{1 + kt}$ olacak biçimde $e_i$ seçelim. O zaman $1 + kt$, (3)'teki çarpımın $e_i - x_{k, i}$ çarpanını böler. Ayrıca $P(y, u, c, e, a) \equiv P(y, u, k, x_k, a) = 0 \pmod{1 + kt}$ olur. Modüller ikişer ikişer aralarında asal olduğundan, çarpımları olan $1 + ct$ ikisini de böler. Bu da (3) ve (4)'ü verir.

Her koşul Diofant'tır. (1)'de $Q$, $y, u, a$ cinsinden bir polinomdur ve @prop:mrdp-binomial gereğince $t = Q!$ Diofant'tır. (2)'deki çarpım $\prod_{k = 1}^{y} (a + bk)$ biçimindedir; burada $a = 1$ ve $b = t \ge 1$'dir. (3)'teki çarpım, $e_i \le u$ ise $0$, $e_i > u$ ise $(u + 1)! \binom{e_i}{u + 1}$ değerindedir. Bölünebilirlik Diofant'tır (@sec:mrdp-problem). $\mathbb{Z}$ içinde bu, bir $f, g \in \mathbb{N}$ için $P = (1 + ct)(f - g)$ demektir. Negatif terimler karşı tarafa geçince bu bir denklem olur ve @prop:mrdp-closure parçaları birleştirir.
:::

@fig:mrdp-bounded içindeki resim, $\forall k \, (1 \le k \le 3 \to \exists x \; x = k^2)$ oyuncak bağıntısı için paketlemeyi gösteriyor. Çizmek için çok büyük olan $Q!$ yerine $t = 6$ alınmıştır.

::: figure fig:mrdp-bounded {fig=f5-mrdp-bounded width=1.0}
$k = 1, 2, 3$ için $x = k^2$ bağıntısının $1, 4, 9$ tanıklarının $t = 6$ ile paketlenmesi. Modüller $7, 13, 19$'dur ve $1 + 6c = 1729$ denkleminden $c = 288$ bulunur; bu sayının bu modüllerdeki kalanları $1, 2, 3$'tür. $e = 1681$ tanığının bu modüllerdeki kalanları $1, 4, 9$'dur, bu yüzden $1729 \mid e - c^2$ olur: üç koşul yerine tek bir koşul.
:::

Go paketindeki `Pack` fonksiyonu $c$ ve $e$'yi hesaplar.

Tanıklar üzerindeki $u$ sınırı kaldırılabilir ve $k$, $0$'dan başlayabilir.

::: corollary cor:mrdp-bounded (Sınırlı evrensel niceleyiciler) {lean="none: the proof needs the bounded quantifier theorem, which this library has not stated yet"}
$R(k, y, a) \subseteq \mathbb{N}^{2 + n}$ bir Diofant bağıntısı ise $\{ (y, a) : \forall k \le y \; R(k, y, a) \}$ de bir Diofant bağıntısıdır.
:::

::: proof
$R(k, y, a) \iff \exists x \, P(k, y, a, x) = 0$ olsun. $\forall k \le y \, R(k, y, a)$ doğruysa, $k = 0, \dots, y$ için seçilen tanıkların bileşenlerinin en büyüğüne $u$ diyelim. Böylece $\forall k \le y \, R$ ifadesi ancak ve ancak $\exists u \, \forall k \le y \, \exists x \le u \, P = 0$ ise doğrudur. $y' = y + 1$ ve $k' = k + 1$ koyalım. O zaman $k'$, $1, \dots, y'$ değerlerini alır ve $P(k' - 1, y' - 1, a, x)$, $y', k', x, a$ cinsinden bir polinomdur. @thm:mrdp-bounded teoremini uygulayın, sonra $u$ ile $y'$ değişkenlerini izdüşümle atın.
:::

Davis 1953'te, her h.s. kümenin $\{ a : \exists y \, \forall k \le y \, \exists x \, P(a, k, y, x) = 0 \}$ biçiminde olduğunu ispatladı. Bu onun normal biçimidir [@davis1953]. Sonuç gereğince, üs alma Diofant olunca buradaki sınırlı $\forall$ zarar vermez. Davis, Putnam ve Robinson 1961'de her h.s. kümenin üstel Diofant kümesi olduğunu ispatladı [@davisputnamrobinson1961]. Robinson 1952'de, üstel büyüyen tek bir Diofant bağıntısının $m = n^k$ bağıntısını Diofant yapacağını göstermişti [@robinson1952]. Matiyasevich 1970'te böyle bir bağıntı buldu: $F$ Fibonacci sayıları olmak üzere $v = F_{2u}$ [@matiyasevich1970].

::: check chk:mrdp-bounded
1. İspatta $1 + kt$ sayısının her asal çarpanı neden $Q$'dan büyük olmak zorundadır?
2. $t = 6$ ve $y = 3$ için $c = 288$ sayısının $c \equiv 3 \pmod{19}$ koşulunu sağladığını kontrol edin.
3. İspat neden $u$ sınırına ihtiyaç duyar?
:::
