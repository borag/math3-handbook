---
title: "Alt sınır: büyük adlarla tırmanmak"
source: content/F13-proof-theory/12-beyond-predicativity/06-impd-lower.md
source_hash: "a1903d68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4'te $\mathsf{PA}(X)$, ulaştığı ordinaller boyunca $\varepsilon_0$'a tırmanır: her seferinde bir Gentzen sıçramasıyla $\alpha$'dan $\omega^\alpha$'ya (@thm:gent-lower). $\mathsf{ID}_1$ teorisi aynı Gentzen sıçramalarını yapar, ama $\Omega + 1$ adında başlar. Her Gentzen sıçraması $\Omega$'nın üstünde yeni bir ad verir ve $\psi$ onu sayılabilir bir ordinale indirir.

## Teorem

Bütün *gösterimler* artık, kod olarak, @def:impd-notation içindeki gösterimlerdir ve $<$ onların sıralamasıdır. $\mathsf{PRA}$ sıralamayı, toplamı ve $K$ fonksiyonunu tanımlar, $\mathsf{ID}_1$ ise $\mathsf{PA}$'yı içerir. $\mathsf{ID}_1$'in bir $F(x)$ formülünün daha çok serbest değişkeni olabilir. *$F$ için $t$'ye kadar sonlu ötesi tümevarım* şu formüldür:
$$ \forall x \, \bigl( \forall y < x \; F(y) \rightarrow F(x) \bigr) \rightarrow \forall y < t \; F(y) , $$ {#eq:impd-ti}
burada $x$ ve $y$ gösterimleri temsil eder.

::: theorem thm:impd-lower ($\mathsf{ID}_1$ içinde iyi sıralama ispatı) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Her $t < \Omega$ gösterimi ve $\mathsf{ID}_1$'in dilinin her $F(x)$ formülü için $\mathsf{ID}_1$, $F$ için $t$'ye kadar sonlu ötesi tümevarımı ispatlar. Demek ki $\mathsf{ID}_1$'in ispat teorisi ordinali en az $\psi(\varepsilon_{\Omega + 1})$'dir.
:::

İspat, gösterimler hakkında bazı olgular kullanır. $\mathsf{PRA}$ bunları @def:impd-notation içindeki kurallardan, boyut üzerinde tümevarımla ispatlar. $e$, $\Omega$ ya da $\psi(c)$ ise $\omega^e$'yi $e$ olarak okuruz.

1. Sıralama doğrusaldır ve @lem:gent-blocks toplamlar ve $\omega$'nın kuvvetleri için geçerlidir. $c \ge a$ ise $c = a + d$'dir ve $d$'nin bütün terimleri $c$'nin terimleridir.
2. $K(a + b) \subseteq K(a) \cup K(b)$, $K(\omega^a) = K(a)$ ve $K(0) = K(\Omega) = \emptyset$.
3. $a < \Omega$ ise $K(a)$'nın bütün elemanları en çok $a$'dır. $a$ ise onlardan ve $0$'dan toplamlar ve $\omega$'nın kuvvetleriyle kurulur.

## Erişilebilir gösterimlerin kümesi

$W$, $\Omega$'nın altındaki gösterimlerin erişilebilir kısmı olsun. Operatörü, “$x$, $\Omega$'nın altında bir gösterimdir ve bütün $y < x$ gösterimleri için $P(y)$” pozitif formülüdür. @eq:impd-id-closed ve @ex:impd-id1-uses içindeki birinci kullanım gereğince
$$ a \in W \quad \Longleftrightarrow \quad a < \Omega \text{ ve } b \in W \text{, şunlar için: } b < a . $$ {#eq:impd-w-fixed}
Demek ki $W$ aşağıya doğru kapalıdır: $a \in W$ ve $b < a$ ise $b \in W$ olur. En küçük küme şeması @eq:impd-id-least, *$W$ üzerinde tümevarımı* verir. Her $a \in W$ için $F(a)$, bütün $b < a$ için $F(b)$'den çıkıyorsa $F$, $W$ üzerinde geçerlidir. Bunu görmek için şemayı $a \in W \rightarrow F(a)$ formülüyle kullanın.

::: lemma lem:impd-w-closed (Toplamlar ve kuvvetler) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$\mathsf{ID}_1$ şunu ispatlar: $a, b \in W$ ise $a + b \in W$ ve $\omega^a \in W$ olur.
:::

::: proof
*Toplamlar.* $a \in W$'yi sabit tutun. $a + b \in W$ olduğunu $b \in W$ üzerinde tümevarımla gösteririz. $c < a + b$ olsun. O zaman $c < a$'dır ya da $d < b$ olmak üzere $c = a + d$'dir. İki durumda da, @eq:impd-w-fixed ya da hipotez gereğince, $c \in W$ olur. Demek ki $a + b \in W$'dir.

*Kuvvetler.* $a \in W$ üzerinde tümevarım kullanırız. $c < \omega^a$ olsun. $c = 0$ ise $c \in W$'dir, çünkü altında hiçbir şey yoktur. Değilse bir $d < a$ ve bir $n$ sayısı için $c < \omega^{d} \cdot n$'dir. Hipotez gereğince $\omega^{d} \in W$'dir. Birinci kısım ve $n$ üzerinde olağan tümevarım gereğince $\omega^{d} \cdot n \in W$, dolayısıyla $c \in W$ olur.
:::

## $\Omega$'nın üstündeki adlar

$\Omega$'nın üstündeki bir gösterim $W$'de değildir. Ama onun $W$'nin elemanlarından kurulduğunu söyleyebiliriz. Şunu koyalım:
$$ M = \{ a : K(a) \subseteq W \} . $$ {#eq:impd-m}
Olgu 2 gereğince $0$ ve $\Omega$, $M$'dedir ve $M$, toplamlar ve $\omega$'nın kuvvetleri altında kapalıdır. $a \in M$ ise ve $\omega^d$, $a$'nın bir terimiyse $d \in M$ olur, çünkü $K(d) \subseteq K(a)$'dır. Dahası bir $a < \Omega$ gösterimi, ancak ve ancak $W$'deyse $M$'dedir. Bu, olgu 3'ten çıkar: $a \in W$ ise $K(a)$'nın elemanları $W$'dedir, çünkü $W$ aşağıya doğru kapalıdır. $K(a) \subseteq W$ ise @lem:impd-w-closed gereğince $a \in W$ olur.

$M$'deki bütün $b < a$ için $F(b)$'nin geçerli olduğu her $a \in M$ için $F(a)$ geçerliyse $F$'ye *$M$ üzerinde ilerleyici* deriz. $\Omega_0 = \Omega + 1$ ve $\Omega_{n + 1} = \omega^{\Omega_n}$ olsun. Bütün $\Omega_n$'ler $M$'dedir, çünkü $K(\Omega_n) = \emptyset$'dır.

::: lemma lem:impd-m-induction ($M$ üzerinde tümevarım) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Her $n$ sayısı ve her $F$ formülü için $\mathsf{ID}_1$ şunu ispatlar: $F$, $M$ üzerinde ilerleyiciyse $M$'deki bütün $a < \Omega_n$ için $F(a)$ geçerlidir.
:::

::: proof
Teorinin dışında, $n$ üzerinde tümevarım kullanırız. $F$, $M$ üzerinde ilerleyici olsun.

*$n = 0$.* $M$'nin $\Omega$'nın altındaki elemanları $W$'nin elemanlarıdır. Demek ki $F$ onlar için $W$ üzerinde tümevarımla, sonra $F$ ilerleyici olduğundan $\Omega$ için geçerlidir.

*$n$'den $n + 1$'e.* @eq:gent-jump içindeki gibi, ama yalnızca $M$ üzerinde, $F'(\xi)$ şu formül olsun: Her $a \in M$ için, $F$, $M$'de $a$'nın altında geçerliyse $M$'de $a + \omega^\xi$'nin altında geçerlidir. $F'$'nin $M$ üzerinde ilerleyici olduğunu gösteririz. $\xi \in M$ olsun, $M$'deki bütün $\xi' < \xi$ için $F'(\xi')$ geçerli olsun ve $F$, $M$'de $a \in M$'nin altında geçerli olsun. $c < a + \omega^\xi$ olan bir $c \in M$ alın. $c < a$ ise iş bitmiştir. $c = a$ ise $F$ ilerleyici olduğundan $F(c)$ geçerlidir. Değilse $0 \ne d < \omega^\xi$ olmak üzere $c = a + d$'dir. $\omega^{\xi'}$, $d$'nin birinci terimi ve $k$, terimlerinin sayısından büyük olsun. O zaman $\xi' < \xi$ ve $d < \omega^{\xi'} \cdot k$'dir. $\omega^{\xi'}$, $c \in M$'nin bir terimi olduğundan $\xi' \in M$'dir. Demek ki $F'(\xi')$'yü $a$ için, sonra $a + \omega^{\xi'}$ için ve böylece sürdürerek kullanabiliriz. $k$ üzerinde olağan tümevarımla $F$, $M$'de $a + \omega^{\xi'} \cdot k$'nin altında geçerlidir. Bu, $F(c)$'yi verir.

$n$ için hipotez ve $F'$ formülü gereğince $M$'deki bütün $\xi < \Omega_n$ için $F'(\xi)$ geçerlidir. $\Omega_n \in M$ ve $F'$ ilerleyici olduğundan $F'(\Omega_n)$ de geçerlidir. $a = 0$ ile bu, $F$'nin $M$'de $\omega^{\Omega_n} = \Omega_{n + 1}$'in altında geçerli olduğunu söyler.
:::

## Aşağı iniş

::: lemma lem:impd-psi-w ($\psi$'nin değerleri erişilebilirdir) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$G(a)$ şunu söylesin: $\psi(a)$ bir gösterimse $\psi(a) \in W$'dir. $\mathsf{ID}_1$, $G$'nin $M$ üzerinde ilerleyici olduğunu ispatlar.
:::

::: proof
$\psi(a)$ bir gösterim olsun ve $M$'deki bütün $b < a$ için $G(b)$ geçerli olsun. @eq:impd-w-fixed gereğince bütün $c < \psi(a)$ için $c \in W$ olduğunu göstermek yeterlidir. $c$'nin boyutu üzerinde tümevarım kullanırız.

$c$ tek bir $\psi(b)$ terimi değilse $K(c)$'nin elemanlarının boyutu $c$'ninkinden küçüktür. Olgu 3 gereğince en çok $c$'dirler, dolayısıyla $\psi(a)$'nın altındadırlar. Hipotez gereğince $W$'dedirler. Demek ki $c \in M$'dir ve $c < \Omega$ olduğundan $c \in W$ olur.

$c = \psi(b)$ olsun. O zaman sıralama kuralı gereğince $b < a$'dır. $K(b)$'nin bir $\psi(d)$ elemanını alın. $\psi(b)$ bir gösterim olduğundan $d < b$'dir. Demek ki $\psi(d) < \psi(b) < \psi(a)$'dır ve $\psi(d)$'nin boyutu $c$'ninkinden küçüktür. Hipotez gereğince $\psi(d) \in W$'dir. Bu, $K(b)$'nin bütün elemanları için geçerlidir, dolayısıyla $b \in M$'dir. Şimdi $G(b)$, $\psi(b) \in W$ verir.
:::

::: proof {of=thm:impd-lower}
$n$ bir sayı olsun. $n + 1$ için @lem:impd-m-induction ve @lem:impd-psi-w gereğince $G(\Omega_n)$ geçerlidir. $K(\Omega_n) = \emptyset$ olduğundan $\psi(\Omega_n)$ bir gösterimdir. Demek ki $\mathsf{ID}_1$, $\psi(\Omega_n) \in W$ olduğunu ispatlar.

$t < \Omega$ bir gösterim olsun. $K(t)$'nin elemanları sonlu sayıda $\psi(b)$ terimidir. Her $b$ bir $\Omega_n$'nin altındadır, çünkü $\Omega_n$'lerin limiti $\varepsilon_{\Omega + 1}$'dir. Demek ki $K(t)$'nin bütün elemanlarının $\psi(\Omega_n)$'nin altında olduğu bir $n$ vardır. $\psi(\Omega_n)$ bir epsilon sayısıdır, dolayısıyla olgu 3 gereğince $t < \psi(\Omega_n)$ olur. @eq:impd-ti içindeki öncül geçerliyse $F$, $W$ üzerinde tümevarımla $W$ üzerinde, dolayısıyla bütün $y < t$ için geçerlidir.

$X(x)$ formülü için bu, @thm:impd-notation gereğince, tipi $t$ olan bir sıralama verir. Bütün $t < \Omega$'ların supremumu $\psi(\varepsilon_{\Omega + 1})$'dir.
:::

Tırmanış ne kadar hızlıdır? @eq:impd-base-omega gereğince $\Omega_1 = \Omega \cdot \omega$, $\Omega_2 = \Omega^\omega$ ve $\Omega_3 = \Omega^{\Omega^\omega}$'dır. @thm:impd-psi-values ile, $\Omega_1$ için de @exr:impd-psi-multiples ile, @fig:impd-lower içindeki değerleri elde ederiz: $\psi(\Omega_0) = \varepsilon_{\varphi_2(0) + 1}$, $\psi(\Omega_1) = \varphi_2(\omega)$ ve $\psi(\Omega_2) = \varphi_\omega(0)$. Demek ki $\varepsilon_0$ ve $\varphi_2(0)$ birinci adımda geçilir. Bölüm 11'in limiti olan $\Gamma_0 = \psi(\Omega^\Omega)$ ordinali $\psi(\Omega_3)$'ün altındadır.

::: figure fig:impd-lower {fig=f13-impd-lower width=0.95}
Tırmanış. Üst satırda Gentzen sıçramaları $\Omega_0 = \Omega + 1$'den $\Omega_1, \Omega_2, \Omega_3$'e götürür. $\psi$ fonksiyonu onların her birini alt satırda $W$'nin bir elemanına indirir.
:::

İspatın yüklemsel olmadığı yer neresidir? $G$ formülü $W$'den söz eder ve ispat, en küçük küme şemasını bu türden formüller için kullanır. @lem:impd-m-induction içindeki $n = 0$ durumunda $W$ kümesi, $W$ hakkında bir şey ispatlamak için kullanılır.

::: check chk:impd-lower

1. $\varphi_3(0) < \psi(\Omega_n)$ olan en küçük $n$ nedir?
2. @lem:impd-psi-w ispatı, $\psi(b)$'nin yalnızca bir ifade değil, bir gösterim olduğunu nerede kullanır?
3. $\Omega$ neden $M$'dedir ama $W$'de değildir?
:::
