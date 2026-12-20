---
title: Alıştırmalar
source: content/F3-set-theory/04-transfinite-recursion/exercises.md
source_hash: "8ed157bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tfr-induction-facts {level=1}
Her önermeyi sonlu ötesi tümevarımla ispatlayın. Yardımcı olduğu yerlerde @prop:tfr-induction-three içindeki üç durumu kullanın.

1. $F(0) = \emptyset$, $F(\alpha + 1) = F(\alpha) \cup \{F(\alpha)\}$ ve her $\lambda$ limiti için $F(\lambda) = \bigcup_{\beta < \lambda} F(\beta)$ olsun. O zaman her $\alpha$ için $F(\alpha) = \alpha$ olur.
2. $g(0) = 1$, $g(\alpha + 1) = g(\alpha) + 1$ ve her $\lambda$ limiti için $g(\lambda) = \lambda$ olsun. $g(3)$, $g(\omega)$ ve $g(\omega + 2)$ değerlerini hesaplayın. Sonra her $\alpha < \omega$ için $g(\alpha) = \alpha + 1$ ve her $\alpha \ge \omega$ için $g(\alpha) = \alpha$ olduğunu gösterin.
:::

::: exercise exr:tfr-ranks-small {level=1}
$A = \{1, 2, \dots, 12\}$ kümesinde, $y$ sayısı $x$ sayısını böler ve $y \ne x$ ise $y \mathrel{R} x$ olsun.

1. @sec:tfr-well-founded içindeki kuralla $A$'nın her elemanının rankını hesaplayın.
2. $12$'den başlayan en uzun azalan bir zincir verin.
3. $n$'nin rankının, katlılıklarıyla birlikte sayıldığında $n$'nin asal çarpanlarının sayısı olduğunu gösterin.
:::

::: exercise exr:tfr-which-well-founded {level=1}
Bu bağıntılardan hangileri iyi temellidir? İyi temelli olmayan her biri için minimal elemanı olmayan, boş olmayan bir küme verin.

1. $\omega$ üzerinde $y \mathrel{R} x \iff y > x$.
2. $\omega$'nın sonlu alt kümelerinin kümesi üzerinde $y \mathrel{R} x \iff y \subsetneq x$.
3. $\omega$ üzerinde $y \mathrel{R} x \iff y = x + 1$.
4. Tam sayılar kümesi üzerinde $y \mathrel{R} x \iff |y| < |x|$; burada $|y|$ mutlak değerdir.
5. Herhangi bir küme üzerinde $\in$.
6. $k \ge 0$ olmak üzere $x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$ biçiminde döngüsü olmayan sonlu bir bağıntı. Cevabınızı ispatlayın.
:::

::: exercise exr:tfr-which-extensional {level=1}
Bu bağıntılardan hangileri genişlemelidir (@def:tfr-extensional)?

1. $\omega$ üzerinde $<$.
2. $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ kümesi üzerinde $\in$.
3. $\{\{\emptyset\}, \{\{\emptyset\}\}\}$ kümesi üzerinde $\in$.
4. $\{1, 2, 3, 6\}$ üzerinde öz bölünebilme.
5. $\{1, 2, 4, 8\}$ üzerinde öz bölünebilme.
:::

::: exercise exr:tfr-wf-induction-proof {level=2}
@prop:tfr-well-founded-induction önermesini ispatlayın. Sonra bunu şunu ispatlamak için kullanın: $R$, $A$ üzerinde iyi temelli ise ve $F$ ile $F'$, her $x$ için $F(x) = G(x, F \restriction \operatorname{pred}_R(x))$ ve $F'(x) = G(x, F' \restriction \operatorname{pred}_R(x))$ koşullarını sağlayan, $A$ üzerinde tanımlı fonksiyonlar ise $F = F'$ olur.
:::

::: exercise exr:tfr-descending {level=2}
$R$, bir $A$ kümesi üzerinde bir bağıntı olsun.

1. $R$ iyi temelli ise, her $n$ için $x_{n+1} \mathrel{R} x_n$ olacak biçimde $A$'da bir $(x_n)_{n \in \omega}$ dizisi olmadığını ispatlayın.
2. $R$'nin iyi temelli olmadığını ve $X$'in $A$'nın minimal elemanı olmayan, boş olmayan bir alt kümesi olduğunu varsayın. Madde 1'deki gibi bir dizi kurun; $x_0$'ı ve sonra her $x_{n+1}$'i $x_n$'den seçin. Kurulumun hangi seçimleri yaptığını söyleyin. Bölüm 7, bunlara izin veren ilkeye bağımlı seçim aksiyomu adını verir.
3. Sonlu bir $A$ kümesi için hiçbir seçim ilkesinin gerekmediğini gösterin: $R$ iyi temellidir ancak ve ancak döngüsü yoktur.
:::

::: exercise exr:tfr-iterates {level=2}
$f$ ve $g$ normal fonksiyonlar olsun.

1. $f \circ g$'nin normal olduğunu ispatlayın.
2. $f(\alpha) > \alpha$ ise $f^n(\alpha)$ yinelemelerinin kesin olarak arttığını, dolayısıyla supremumlarının bir limit ordinal olduğunu ispatlayın.
3. $f(\alpha) = \omega + \alpha$ için $n \le 3$ olmak üzere $f^n(1)$ yinelemelerini ve supremumlarını hesaplayın. Bunu $\sup_n f^n(0)$ ile karşılaştırın.
4. $h(\alpha) = \alpha + 1$ için $\sup_n h^n(0)$ değerini hesaplayın. Bu, $h$'nin bir sabit noktası mıdır? @thm:tfr-fixed-point teoreminin hangi hipotezi sağlanmaz?
:::

::: exercise exr:tfr-hf-ranks {level=2}
Her küme üzerinde üyelik bağıntısı iyi temellidir, bu yüzden geçişken sonlu bir $T$ kümesinin her elemanının $(T, \in)$ içinde bir rankı vardır.

1. $x$'in rankının, $x$'i içeren geçişken $T$ kümesine bağlı olmadığını gösterin.
2. $\emptyset$, $\{\emptyset\}$, $\{\{\emptyset\}\}$, $\{\emptyset, \{\emptyset\}\}$ ve $\{\{\{\emptyset\}\}\}$ kümelerinin ranklarını hesaplayın.
3. $n$ doğal sayısının rankının $n$ olduğunu ispatlayın.
4. @sec:zfc-hereditarily-finite içindeki $H_n$ kümeleriyle, kalıtsal sonlu bir kümenin rankının ancak ve ancak küme $H_{n+1}$ içinde olup $H_n$ içinde değilse $n$ olduğunu ispatlayın.
:::

::: exercise exr:tfr-which-normal {level=2}
Bu sınıf fonksiyonlarından hangileri normaldir? Normal olmayan her biri için @def:tfr-normal tanımının hangi koşulunun sağlanmadığını söyleyin.

1. $f(\alpha) = \alpha + 2$.
2. $f(0) = 5$, $f(\alpha + 1) = f(\alpha) + 1$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta)$.
3. $f(0) = 0$, $f(\alpha + 1) = f(\alpha) + 2$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta) + 1$.
4. $f(\alpha) = \sup \{\beta + 1 : \beta < \alpha\}$.
:::

::: exercise exr:tfr-recursion-proof {level=3}
@thm:tfr-recursion-wf teoremini ispatlayın. $y \mathrel{R} x$ ve $x \in D$ olduğunda $y \in D$ oluyorsa, $D \subseteq A$ kümesine aşağı doğru kapalı deyin. Tanım kümesi aşağı doğru kapalı bir $D$ kümesi olan ve her $x \in D$ için $g(x) = G(x, g \restriction \operatorname{pred}_R(x))$ koşulunu sağlayan bir $g$ fonksiyonuna yaklaşım deyin.

1. İki yaklaşımın, tanım kümelerinin kesişiminde aynı değerleri aldığını ispatlayın.
2. $x \in A$ için $\downarrow x$, $x$'i içeren aşağı doğru kapalı en küçük küme olsun. Bu kümenin var olduğunu gösterin ve @prop:tfr-well-founded-induction ile her $x$ için tanım kümesi $\downarrow x$ olan bir yaklaşım bulunduğunu ispatlayın.
3. Bu yaklaşımların birleşiminin teoremdeki $F$ fonksiyonu olduğunu ve bu fonksiyonun tek olduğunu gösterin.
4. İspatınızın değiştirme aksiyomunu nerede kullandığını söyleyin.
:::

::: exercise exr:tfr-fixed-point-proof {level=3}
@thm:tfr-fixed-point teoremini ispatlayın. $f$ normal olsun ve $\beta = \sup_n f^n(\alpha)$ olsun.

1. Metindeki iki durumda $f(\beta) = \beta$ olduğunu ispatlayın: yinelemeler bir sabit noktada durur ya da kesin olarak artar.
2. $\alpha \le \beta$ olduğunu ve $\delta \ge \alpha$ olan her sabit nokta $\delta$ için her $n$'de $f^n(\alpha) \le \delta$ olduğunu ispatlayın. $\beta$'nın $\ge \alpha$ olan en küçük sabit nokta olduğu sonucuna varın.
3. $S$, sabit noktalardan oluşan boş olmayan bir küme olsun. $\sup S$'nin bir sabit nokta olduğunu ispatlayın. $S$'nin en büyük elemanı olduğu durumu ayrıca ele alın.
4. Değerleri $f$'nin sabit noktaları olan ve bu noktaları artan sırayla alan normal bir $g$ fonksiyonunun bulunduğunu ispatlayın.
:::

::: exercise exr:tfr-mostowski-proof {level=3}
@thm:tfr-mostowski teoreminin ispatını tamamlayın. $R$, $A$ üzerinde iyi temelli ve genişlemeli olsun; $\pi$ ve $T$ ispattaki gibi olsun.

1. $\pi$'nin bire bir olduğunu ispatlayın. Her $y \in A$ için $\pi(x) = \pi(y)$ olmasının $x = y$ olmasını gerektirdiği $x$'lerin kümesi üzerinde @prop:tfr-well-founded-induction önermesini kullanın.
2. $\pi(y) \in \pi(x)$ olmasının $y \mathrel{R} x$ olmasını gerektirdiğini ispatlayın.
3. $T'$ geçişken bir küme ve $\sigma : A \to T'$, $y \mathrel{R} x \iff \sigma(y) \in \sigma(x)$ koşulunu sağlayan bir bire bir örten fonksiyon olsun. Her $x$ için $\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$ olduğunu ispatlayın. $\sigma = \pi$ ve $T' = T$ sonucuna varın.
:::

::: exercise exr:tfr-collapse-omega {level=3}
1. $(\omega, <)$ yapısının Mostowski çöküşünü hesaplayın. Cevabınızı tümevarımla ispatlayın.
2. $\omega$ üzerinde $\prec$ sıralaması $1 \prec 2 \prec 3 \prec \dots \prec 0$ olsun: pozitif tam sayılar üzerinde olağan sıralama, $0$ hepsinden sonra. $(\omega, \prec)$ yapısının çöküşünü ve görüntüsünü hesaplayın.
3. $\omega \times \omega$ sözlük sıralamasıyla donatılsın. $(1, 0)$ noktasının, $(1, 3)$ noktasının ve $(2, 0)$ noktasının çöküşünü hesaplayın.
:::

::: exercise exr:tfr-hartogs {level=4 source=hartogs1915}
Bu alıştırma Hartogs teoremini seçim aksiyomunu kullanmadan ispatlar. $X$ bir küme olsun.

1. $Y \subseteq X$ ve $<$, $Y$ üzerinde bir iyi sıralama olmak üzere $(Y, <)$ ikililerinin, $\mathcal{P}(X) \times \mathcal{P}(X \times X)$ kümesinden ayırma ile bir $W(X)$ kümesi oluşturduğunu gösterin.
2. $W(X)$'teki her ikiliyi, Mostowski çöküşünün görüntüsü olan sıra tipine gönderin (@ex:tfr-collapse-well-order). Sıra tiplerinin, değiştirme ile bir $h(X)$ kümesi oluşturduğunu gösterin.
3. $h(X)$'in, $\alpha \to X$ biçiminde bire bir bir fonksiyonun bulunduğu $\alpha$ ordinallerinin kümesi olduğunu, $h(X)$'in bir ordinal olduğunu ve $h(X) \to X$ biçiminde bire bir fonksiyon bulunmadığını gösterin.
4. Herhangi iki $A$ ve $B$ kümesi için $A \to B$ biçiminde ya da $B \to A$ biçiminde bire bir bir fonksiyon bulunduğunu varsayın. Her kümenin iyi sıralanabileceğini ispatlayın.
5. Notlardaki Hartogs'un 1915 tarihli makalesinin özetini okuyun. Hangi aksiyom sisteminde çalıştı ve sonucu kümelerin karşılaştırılabilirliği ile seçim aksiyomu hakkında ne gösterdi?
:::

::: exercise exr:tfr-cantor-derived {level=4 source=cantor1883}
Gerçek sayıların kapalı bir $P$ kümesi için türev kümesi $P'$, $P$'nin yığılma noktalarının kümesidir. Bunlar, $x$ çevresindeki her açık aralığın $P$'nin $x$'ten başka bir noktasını içerdiği $x$'lerdir. $P^{(0)} = P$, $P^{(\alpha + 1)} = (P^{(\alpha)})'$ ve limit $\lambda$ için $P^{(\lambda)} = \bigcap_{\beta < \lambda} P^{(\beta)}$ tanımlayın.

1. $P = \{0\} \cup \{1/n : n \ge 1\}$ için $P'$ ve $P''$ kümelerini hesaplayın. $P = \{0\} \cup \{1/m + 1/n : m, n \ge 1\}$ kümesinin kapalı olduğunu gösterin ve $P'$, $P''$ ile $P'''$ kümelerini hesaplayın.
2. Her $P^{(\alpha)}$ kümesinin kapalı olduğunu ve $\alpha \le \beta$ için $P^{(\beta)} \subseteq P^{(\alpha)}$ olduğunu ispatlayın.
3. $P^{(\alpha + 1)} = P^{(\alpha)}$ ise her $\beta \ge \alpha$ için $P^{(\beta)} = P^{(\alpha)}$ olduğunu ispatlayın.
4. $P^{(\alpha + 1)} = P^{(\alpha)}$ olacak biçimde sayılabilir bir $\alpha$ ordinalinin bulunduğunu ispatlayın. $P^{(\alpha + 1)} \ne P^{(\alpha)}$ olan her $\alpha$'yı, uçları rasyonel olan ve $P^{(\alpha)}$ ile tek bir noktada kesişen bir aralığa gönderin ve bu dönüşümün bire bir olduğunu gösterin.
5. Cantor'un nokta kümeleri üzerine makalelerine ilişkin notları okuyun. Cantor türev kümeleri indekslemek için hangi sayıları kullandı ve yineleme kapalı kümeler hakkında hangi teoreme götürdü?
:::

::: exercise exr:tfr-collapse-compute {level=2 compute=true}
$A = \{a, b, c, d, e, f\}$ üzerinde $R$ bağıntısının ikilileri şunlar olsun:
$$ a \mathrel{R} b , \quad b \mathrel{R} c , \quad a \mathrel{R} d , \quad b \mathrel{R} d , \quad a \mathrel{R} e , \quad c \mathrel{R} e , \quad d \mathrel{R} f , \quad e \mathrel{R} f . $$

1. @alg:tfr-rank ile rankları hesaplayın ve $R$'nin genişlemeli olduğunu kontrol edin.
2. Her noktanın $\pi(x)$ çöküşünü bir küme olarak ve @alg:tfr-collapse ile Ackermann kodunu hesaplayın.
3. $a \mathrel{R} g$ olacak biçimde bir $g$ noktası ekleyin. Bağıntı hâlâ genişlemeli midir? $g$ hangi kodu alır?
:::
