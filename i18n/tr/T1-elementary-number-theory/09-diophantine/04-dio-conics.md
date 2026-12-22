---
title: Konikler üzerindeki rasyonel noktalar
source: content/T1-elementary-number-theory/09-diophantine/04-dio-conics.md
source_hash: "934a0493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ rasyonel katsayılı olmak üzere $f(x, y) = 0$ ile verilen bir $C$ eğrisi için, iki koordinatı da rasyonel olan ve $f(x, y) = 0$ eşitliğini sağlayan bir $(x, y)$ noktasına $C$'nin bir **rasyonel nokta**sı (rational point) denir. Rasyonel noktaların kümesini $C(\mathbb{Q})$ ile yazarız. Konik, derecesi 2 olan bir eğridir. @prop:dio-rational-circle içindeki yöntem her konik için işe yarar.

::: proposition prop:dio-conic-line (Bir noktadan geçen doğru)
$C$, rasyonel katsayılı, iki doğrunun birleşimi olmayan bir $f(x, y) = 0$ koniği olsun ve $P \in C(\mathbb{Q})$ olsun. O zaman $P$'den geçen rasyonel eğimli her doğru ve düşey doğru, $C$ ile en çok bir noktada daha kesişir ve bu nokta rasyoneldir. $C(\mathbb{Q})$ içinde $P$'den farklı her nokta bu yolla elde edilir.
:::

::: proof
$P = (x_0, y_0)$ olsun ve rasyonel bir $t$ için $x = x_0 + s$, $y = y_0 + ts$ doğrusunu alın. $f(x_0, y_0) = 0$ olduğundan $g(s) = f(x_0 + s, y_0 + ts)$ polinomunun sabit terimi yoktur. Derecesi en çok 2'dir, bu yüzden rasyonel $A(t)$ ve $B(t)$ ile $g(s) = s\bigl(A(t)s + B(t)\bigr)$ olur. $A(t) \neq 0$ ise ikinci noktada $s = -B(t)/A(t)$ olur ve bu rasyoneldir. $A(t) = 0$ ise ikinci nokta yoktur ya da doğru $C$ üzerindedir, bunu da varsayım dışlar. Düşey doğru aynı biçimde ele alınır. Tersine, $P$ ile rasyonel bir $Q$ noktasından geçen doğrunun eğimi rasyoneldir ya da doğru düşeydir.
:::

Demek ki bir rasyonel noktası olan konik sonsuz sayıda rasyonel noktaya sahiptir ve bunlar tek bir $t$ parametresinin rasyonel fonksiyonlarıyla verilir. Örneğin $x^2 - 2y^2 = 1$ koniğinin $(-1, 0)$ noktası vardır ve bu noktadan geçen doğrular onun bütün rasyonel noktalarını verir (@exr:dio-rational-slope).

## İlk nokta ne zaman vardır?

Paydaları temizlemek, $x^2 + y^2 = 3$ denkleminin bir rasyonel noktasını, $z \neq 0$ olan $x^2 + y^2 = 3z^2$ denkleminin bir tam sayı çözümüne dönüştürür. Her konik, değişken değiştirildikten sonra aynı yolla $ax^2 + by^2 + cz^2 = 0$ denklemine varır. Kareleri ve ortak çarpanları böldükten sonra $a$, $b$, $c$ sayılarını karesiz ve ikişer ikişer aralarında asal alabiliriz. Legendre, $(0, 0, 0)$ dışında bir çözümün varlığı için tam koşulları buldu. Bunları 1785 yılına ait bir makalede ispatladı ve 1798 tarihli Essai'sinde yeniden verdi [@legendre1798; @weil1984].

::: theorem thm:dio-legendre (Legendre teoremi)
$a$, $b$, $c$ karesiz ve ikişer ikişer aralarında asal, sıfırdan farklı tam sayılar olsun. O zaman $ax^2 + by^2 + cz^2 = 0$ denkleminin, bileşenlerinin en az biri sıfırdan farklı olan bir tam sayı çözümü ancak ve ancak şu iki koşul sağlanıyorsa vardır:

1. $a$, $b$, $c$ sayılarının hepsi aynı işaretli değildir ve
2. $-bc$ sayısı $|a|$ modülünde, $-ca$ sayısı $|b|$ modülünde ve $-ab$ sayısı $|c|$ modülünde bir karedir.
:::

::: proof
Koşulların gerekli olduğunu ispatlarız. $a, b, c$ aynı işaretliyse sol taraf yalnızca $(0, 0, 0)$ noktasında sıfırdır. Şimdi $(x, y, z)$, bileşenlerinin en az biri sıfırdan farklı olan bir çözüm olsun ve $\gcd(x, y, z) = 1$ olacak biçimde en büyük ortak bölene bölelim. $p$, $a$'yı bölen bir asal olsun. O zaman $by^2 + cz^2 \equiv 0 \pmod p$ olur. $p \mid z$ ise $p \mid by^2$ olur ve $p \nmid b$ olduğundan $p \mid y$ çıkar. O zaman $p^2$, $by^2 + cz^2 = -ax^2$ sayısını böler. $a$ karesiz olduğundan $p \mid x$ olur ve bu $\gcd(x, y, z) = 1$ ile çelişir. Demek ki $p \nmid z$ olur ve $w \equiv byz^{-1} \pmod p$ ile şunu elde ederiz:
$$
w^2 \equiv b^2 y^2 z^{-2} \equiv b \cdot (-c) \pmod p .
$$
Yani $-bc$, $a$'nın her asal çarpanı modülünde bir karedir. $a$ karesiz olduğundan Çin kalan teoremi onu $|a|$ modülünde de bir kare yapar. Öbür iki koşul simetriyle çıkar. Koşulların yeterli olduğunu ispatlamıyoruz. [@irelandrosen1990] bir ispat verir.
:::

Koşullar, denklemin gerçek sayılarda ve her asalın her kuvveti modülünde sıfırdan farklı bir çözümü olduğunu söyler. @fig:dio-conic-local içindeki resim altı denklemi test eder.

::: figure fig:dio-conic-local {fig=t1-dio-conic-local width=0.95}
Altı denklem için @thm:dio-legendre teoreminin koşulları. Sağlanmayan koşul renklidir. Dört koşulun hepsi sağlandığında, teoremin vaat ettiği gibi bir arama küçük bir çözüm bulur.
:::

Örneğin $x^2 + y^2 - 3z^2 = 0$ denklemi, $-ab = -1$ sayısının 3 modülünde kare olması koşulunu sağlamaz, çünkü $-1$, 3 modülünde bir kare değildir. Bu yüzden $x^2 + y^2 = 3z^2$ denkleminin tek çözümü $(0, 0, 0)$'dır ve $x^2 + y^2 = 3$ çemberinin rasyonel noktası yoktur. $x^2 + y^2 = 5z^2$ denklemi koşulları sağlar, çünkü $-1 \equiv 2^2 \pmod 5$ ve gerçekten $1 + 4 = 5$.

Gerçek sayılarda ve bütün asal kuvvetler modülünde bir çözüm varsa bir rasyonel çözümün de var olduğu önermesi, konikler için Hasse ilkesidir. Bu ilke herhangi sayıda değişkenli kuadratik formlar için geçerlidir ve derecesi 3 olan bazı eğriler için geçerli değildir.

::: check chk:dio-conics
1. $x^2 + y^2 = 2$ denkleminin $(1, 1)$ noktasını ve bu noktadan geçen eğimi $t$ olan doğruyu kullanarak başka bir rasyonel nokta bulun.
2. $x^2 + y^2 = 7z^2$ denkleminin sıfırdan farklı bir çözümü var mı?
3. $a$, $b$, $c$ sayılarının hepsi neden aynı işaretli olmamalıdır?
:::
