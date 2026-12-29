---
title: Bir ispatta ne kadar tümevarım vardır?
source: content/F13-proof-theory/08-fragments/01-frag-opening.md
source_hash: "66569ab6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Peano aritmetiğinde her formül için bir tümevarım aksiyomu vardır. Bir tek ispat bunlardan yalnızca sonlu sayıda, çoğu zaman da yalnızca bir ya da iki tanesini kullanır. Bu yüzden her ispat için şunu sorabiliriz: tümevarımı hangi formüller için kullanır? Bu kısım dört ispata bakar. Her birinde tümevarım formülünü işaretler ve niceleyicilerini sayarız.

## Dört ispat

::: example ex:frag-four-proofs (Dört tümevarım)
*Toplama değişmelidir.* $x$'i sabitleyin ve $y + x = x + y$ formülü için $y$ üzerinde tümevarım kullanın. $y = 0$ için bu, $0 + x = x$'tir. Adım $S(y) + x = S(y + x) = S(x + y) = x + S(y)$'dir. $0 + x = x$ eşitliğinin ve $S(y) + x = S(y + x)$ yasasının, yine eşitlikler için, $x$ üzerinde kendi tümevarımları vardır. Ayrıntılar @ex:hilp-commutative içindedir. Bu ispatın hiçbir tümevarım formülünde niceleyici yoktur. Öbür değişken bir *parametredir*: tümevarım boyunca sabit kalır.

*Kalanlı bölme.* Bir $y \ne 0$ sayısını sabitleyin ve şu formül için $x$ üzerinde tümevarım kullanın:
$$ \exists q \le x \; \exists r < y \; \bigl( x = y \cdot q + r \bigr) . $$ {#eq:frag-division}
$x = 0$ için $q = r = 0$ alın. $x = y \cdot q + r$ olduğunu varsayalım. $S(r) < y$ ise $q$ ve $S(r)$, $S(x)$ için iyidir. Değilse $S(r) = y$'dir. Demek ki $S(x) = y \cdot q + y = y \cdot S(q)$ ve $S(q)$ ile 0 iyidir. Formülün iki niceleyicisi vardır ve ikisi de sınırlıdır. Verilen $x$ ve $y$ için sonlu bir kontrol ona karar verir.

*İkinin kuvvetleri vardır.* $P(x, y)$, $y = 2^x$ olduğunu söyleyen bir formül olsun. Şimdilik onun hakkında yalnızca iki şeye ihtiyacımız vardır: $P(0, 1)$ ve $P(x, y) \rightarrow P(S(x), y + y)$. Şu formül için $x$ üzerinde tümevarım kullanırız:
$$ \exists y \, P(x, y) . $$ {#eq:frag-power-exists}
$y$, $x$ için iyiyse $y + y$, $S(x)$ için iyidir. Burada niceleyicinin sınırı yoktur. Ona bir sınır verebilir miydik? Bir sınır, dilin bir terimi olmalıdır. Terimler $x$, $0$, $S$, $+$ ve $\cdot$'dan kurulur, dolayısıyla polinomdurlar ve $x$ büyükse $2^x$ her polinomdan büyüktür.

*Ackermann fonksiyonunun değerleri vardır.* $A$ fonksiyonunun eşitlikleri $A(0, y) = y + 1$, $A(x + 1, 0) = A(x, 1)$ ve $A(x + 1, y + 1) = A(x, A(x + 1, y))$'dir (@def:prec-ackermann). İki tümevarım vardır. Dıştaki $x$ üzerindedir ve şu formül içindir:
$$ \forall y \, \exists z \, \bigl( A(x, y) = z \bigr) . $$ {#eq:frag-ackermann-exists}
Bunun $x$ için sağlandığını varsayalım. İçteki tümevarım $y$ üzerindedir ve $\exists z \, ( A(S(x), y) = z )$ içindir. $z$, $S(x), y$'deki değer olsun. O zaman $S(x), S(y)$'deki değer $A(x, z)$'dir ve $z$ sayısı için dıştaki hipotez gereğince vardır.
:::

Son ispatta dıştaki hipotez $y$'de değil, $z$ yerinde kullanılır. Formül bu yüzden $\forall y$'yi gerektirir. Sayılara bakın. $A(2, 3)$'ü hesaplamak için içteki tümevarım önce $A(2, 0) = A(1, 1) = 3$, sonra $A(2, 1) = A(1, 3) = 5$, sonra $A(2, 2) = A(1, 5) = 7$ ve $A(2, 3) = A(1, 7) = 9$ değerlerini bulur. Demek ki $x = 2$ satırındaki bir tek değer için $x = 1$ satırına 1, 3, 5 ve 7 yerlerinde ihtiyacımız vardır. $x = 4$ satırı için yerler devasa olur: $A(4, 1) = 65\,533$ değeri zaten $x = 3$ satırını 13 yerinde kullanır. Önceden bilinen bir sınır yoktur, bu yüzden hipotez bütün $y$'ler için sağlanmalıdır.

## Sayının anlamı

Bu tablo dört ispatı sıralar.

| Teorem | Tümevarım formülü | Niceleyiciler |
| --- | --- | --- |
| $x + y = y + x$ | $y + x = x + y$ | yok |
| kalanlı bölme | @eq:frag-division | yalnızca sınırlı |
| $2^x$ vardır | @eq:frag-power-exists | bir $\exists$ |
| $A(x, y)$ vardır | @eq:frag-ackermann-exists | bir $\exists$'ten önce bir $\forall$ |

Teoremde değil, bir ispatta bir şey sayarız. Bir teoremin birçok ispatı olabilir ve zekice bir ispat, akla ilk gelenden daha basit bir formül kullanabilir. Toplamanın değişmeli olduğunun @prop:pa-add-commutative içindeki ispatı, tümevarım formülünde bir $\forall x$ niceleyicisiyle okunabilir ve bu niceleyiciye ihtiyacı yoktur.

Demek ki ilginç olan iddia, bütün ispatlar hakkında olandır: bu teoremin her ispatı, bu kadar çok niceleyicisi olan bir formül için tümevarım kullanır. Tablonun son iki satırında böyle bir iddia doğrudur. Yalnızca sınırlı formüller için tümevarım kullanan hiçbir ispat, bütün $x$'ler için $2^x$'in var olduğunu göstermez. Bunu Bölüm 9 ispatlar. Yalnızca bir $\exists$'li formüller için tümevarım kullanan hiçbir ispat da Ackermann fonksiyonunun bütün değerlerinin var olduğunu göstermez. Bunu @sec:frag-parsons kısmında, böyle ispatların neyi hesaplayabildiğine bakarak ispatlarız. Tümevarımlardaki niceleyicilerin sayısı bir güç ölçüsüdür.

## Bu bölümün teorileri

Burada, daha sonrası için genel bir bakış vardır. Kesin tanımlar @sec:frag-principles kısmında gelir ve tablonun her elemanının ispatı ya da kaynağı bu bölümde ya da Bölüm 9'dadır. “Tam” sözü, teorinin fonksiyonun her sayı için bir değeri olduğunu ispatladığı anlamına gelir.

| Teori | İçerdiği | İspatladığı | İspatlamadığı |
| --- | --- | --- | --- |
| $\mathsf{I}\Sigma_0$ | sınırlı formüller için tümevarım | kalanlı bölme | $2^x$ tamdır |
| $\mathsf{PRA}$ | bütün ilkel özyinelemeli fonksiyonlar için semboller ve niceleyicisiz tümevarım | $2^x$ tamdır | $\exists y \, \theta$ formülleri için tümevarım |
| $\mathsf{I}\Sigma_1$ | $\exists y \, \theta$ formülleri için tümevarım | $\mathsf{PRA}$'nın ispatladığı her şey | Ackermann fonksiyonu tamdır |
| $\mathsf{B}\Sigma_2$ | koleksiyon: sonlu sayıda tanık için ortak bir sınır | $\mathsf{I}\Sigma_1$'in ispatladığı her şey | $\exists y \, \forall z \, \theta$ formülleri için tümevarım |
| $\mathsf{I}\Sigma_2$ | $\exists y \, \forall z \, \theta$ formülleri için tümevarım | Ackermann fonksiyonu tamdır | $F_{\omega^\omega}$ tamdır |
| $\mathsf{I}\Sigma_n$ | $n$ tane sırayla değişen niceleyici için tümevarım | $n \ge 2$ için, $\mathsf{I}\Sigma_{n - 1}$ tutarlıdır | $\mathsf{I}\Sigma_n$ tutarlıdır |
| $\mathsf{PA}$ | bütün formüller için tümevarım | her $\mathsf{I}\Sigma_n$ tutarlıdır | bütün $\mathsf{I}\Sigma_n$'ler tutarlıdır |

Son satırda küçük bir sürpriz vardır. Her sabit $n$ için $\mathsf{PA}$'da $\mathsf{I}\Sigma_n$'nin tutarlı olduğunun bir ispatı vardır. Ama $\mathsf{PA}$ bunu bütün $n$'ler için söyleyen tek cümleyi ispatlamaz. Bu cümle $\mathsf{PA}$'nın tutarlılığını gerektirirdi, çünkü her ispat yalnızca sonlu sayıda aksiyom kullanır.

::: check chk:frag-opening

1. @eq:frag-division içindeki tümevarımın parametresi $y$'dir. Tümevarım formülünün içine $\forall y \, (y \ne 0 \rightarrow \dots)$ koyarsanız ispat yine işler mi? Bunun bedeli nedir?
2. $A(2, 4)$'ü metindeki yolla hesaplamak için $x = 1$ satırına hangi yerlerde ihtiyacınız vardır?
3. Bir arkadaşınız şöyle diyor: “$x + y = y + x$ teoreminin önünde iki evrensel niceleyici vardır, demek ki ispatı niceleyicili formüller için tümevarım gerektirir.” Yanlış olan nedir?
:::
