---
title: "Gerçek kapalı cisimler"
source: content/F8-model-theory/06-real-closed-fields/03-rcfm-closed.md
source_hash: "3cf21565"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ cisminin bir sıralaması vardır, daha büyük hiçbir cebirsel genişlemenin ise yoktur: onun üstündeki bir sonraki cisim $\mathbb{C}$'dir. Bu kısım bu özelliği tanım olarak alır ve dört biçimi olduğunu ispatlar. Bunlardan biri, Sturm'ün yönteminin gerektirdiği, polinomlar için ara değer özelliğidir.

::: definition def:rcfm-real-closed (Gerçek kapalı cisim)
$R$ biçimsel olarak gerçek ise ve $R$'nin hiçbir $L \neq R$ cebirsel genişlemesi biçimsel olarak gerçek değilse $R$ cismine **gerçek kapalı cisim** (real closed field) denir.
:::

$R$ içinde $-1$ bir kare değilken $R[x] / (x^2 + 1)$ cismi için $R(i)$, $x$'in sınıfı için $i$ yazarız. Elemanları $u, v \in R$ olmak üzere $u + v i$'dir. Sıralı bir cisimde $(a, b)$ aralığı, $a < x < b$ olan $x$'lerin kümesidir ve $\lvert x \rvert$, $x$ ile $-x$'in büyük olanıdır.

Aşağıdaki ispat bir kestirim kullanır, bu yüzden önce onu ispatlarız.

::: lemma lem:rcfm-root-bound (Büyük argümanlar)
$K$ sıralı bir cisim ve $n \geq 1$, $c_j \in K$ olmak üzere $p = x^n + c_{n-1} x^{n-1} + \dots + c_0$ olsun. $M = 1 + \lvert c_0 \rvert + \dots + \lvert c_{n-1} \rvert$ diyelim. $\lvert x \rvert \geq M$ ise $p(x)$'in işareti $x^n$'nin işaretidir. Özel olarak $p$'nin $K$ içindeki bütün kökleri $(-M, M)$ içindedir.
:::

::: proof
$\lvert x \rvert \geq M$ olsun. O zaman $\lvert x \rvert \geq 1$'dir, dolayısıyla $j \leq n - 1$ için $\lvert x \rvert^j \leq \lvert x \rvert^{n-1}$ olur. Buradan
$$ \lvert c_{n-1} x^{n-1} + \dots + c_0 \rvert \leq (\lvert c_{n-1} \rvert + \dots + \lvert c_0 \rvert) \, \lvert x \rvert^{n-1} < M \lvert x \rvert^{n-1} \leq \lvert x \rvert^n . $$
Demek ki $p(x) = x^n + (\text{mutlak değeri şundan küçük bir terim: } \lvert x^n \rvert)$'nin işareti $x^n$'nin işaretidir.
:::

## Dört denk koşul

::: theorem thm:rcfm-equivalents (Gerçek kapalı cisimler)
Bir $R$ cismi için aşağıdakiler denktir.

1. $R$ gerçek kapalıdır.
2. $R$ biçimsel olarak gerçektir, her $a \in R$ için $a$ ile $-a$'dan biri bir karedir ve $R$ üzerinde derecesi tek sayı olan her polinomun $R$ içinde bir kökü vardır.
3. $-1$, $R$ içinde bir kare değildir ve $R(i)$ cebirsel kapalıdır.
4. $R$'nin, polinomlar için ara değer özelliğini taşıyan bir sıralaması vardır: $p \in R[x]$, $a < b$ ve $p(a) < 0 < p(b)$ ise bir $c \in (a, b)$ için $p(c) = 0$ olur.
:::

::: proof
Önce $1 \Rightarrow 2 \Rightarrow 3 \Rightarrow 1$'i, sonra $3 \Rightarrow 4 \Rightarrow 2$'yi ispatlarız.

$1 \Rightarrow 2$. Gerçek kapalı bir cisim biçimsel olarak gerçektir. $s \neq 0$ bir kareler toplamı olsun ve $s$'nin bir kare olmadığını varsayalım. O zaman $L = R(\sqrt{s}) = R[x]/(x^2 - s)$, derecesi $2$ olan bir genişlemedir. $-1 = \sum_j (u_j + v_j \sqrt{s})^2$ ise $\sqrt{s}$ içermeyen kısım $-1 = \sum_j u_j^2 + s \sum_j v_j^2$ verir ve bu $R$ içinde bir kareler toplamıdır. Demek ki $L$ biçimsel olarak gerçektir ve bu 1 ile çelişir. Böylece her kareler toplamı bir karedir.

Şimdi $a \in R$ olsun ve $a$'nın bir kare olmadığını varsayalım. Yukarıdaki gibi $R(\sqrt{a})$ biçimsel olarak gerçek değildir, dolayısıyla $u_j, v_j \in R$ ile $-1 = \sum_j u_j^2 + a \sum_j v_j^2$ olur. $R$ biçimsel olarak gerçek olduğundan burada $w = \sum_j v_j^2$, $0$ değildir. O zaman $1/w = w \cdot (1/w)^2$ olduğundan $-a = (1 + \sum_j u_j^2) / w$ bir kareler toplamıdır. Demek ki $-a$ bir karedir.

Derecesi tek sayı olan bir polinomun $R$ içinde kökü olmadığını varsayalım ve $f$, bunlardan derecesi en küçük olan biri, $d$ de derecesi olsun. O zaman $d > 1$'dir. $f$'nin bir çarpanlara ayrılışında, derecesi $d$'den küçük bir tek sayı olan ve $R$ içinde bir kökü bulunan bir çarpan olurdu, dolayısıyla $f$ indirgenemezdir. O zaman $L = R[x]/(f)$, $R$ üzerinde derecesi $d$ olan bir cisimdir ve 1 gereğince biçimsel olarak gerçek değildir. Demek ki derecesi en çok $d - 1$ olan bazı $g_j \in R[x]$ polinomları için şu olur:
$$ 1 + \sum_j g_j^2 = h f \quad \text{uygun bir polinom: } h \in R[x] . $$
$m$, $g_j$'lerin en büyük derecesi olsun. $m \geq 1$ ise soldaki $x^{2m}$ katsayısı sıfırdan farklı karelerin bir toplamıdır. $m = 0$ ise sol taraf $1 + \sum_j g_j^2$ sabitidir. $R$ biçimsel olarak gerçek olduğundan iki durumda da bu eleman $0$ değildir. Demek ki sol tarafın derecesi $2m \leq 2d - 2$ çift sayısı, $h$'nin derecesi ise $2m - d \leq d - 2$ tek sayısıdır. $d$'nin seçimi gereğince $h$ polinomunun bir $c \in R$ kökü vardır. O zaman $1 + \sum_j g_j(c)^2 = 0$ olur ve bu, biçimsel olarak gerçek bir cisimde yanlıştır.

$2 \Rightarrow 3$. $R$ biçimsel olarak gerçek olduğundan $-1$ bir kare değildir. Bir $a^2 + b^2$ toplamı bir karedir: aksi hâlde $-(a^2 + b^2) = c^2$ olurdu ve $a \neq 0$ ya da $b \neq 0$ iken $a^2 + b^2 + c^2 = 0$, $-1$'i bir kareler toplamı olarak verirdi. Demek ki kareler, $P \cup (-P) = R$ olan bir $P$ konisi oluşturur ve @lem:rcfm-maximal-cone ispatındaki gibi, bir sıralamanın $\geq 0$ olan elemanlarıdır. Bu sıralamada her $a \geq 0$'ın bir $\sqrt{a} \geq 0$ karekökü vardır.

Önce, $R(i)$ içindeki her $z = a + bi$ bir karedir. $r = \sqrt{a^2 + b^2}$ olsun. O zaman $r \geq \lvert a \rvert$'dır, dolayısıyla $(r + a)/2$ ve $(r - a)/2$, $\geq 0$'dır. $x = \sqrt{(r + a)/2}$ ve $y = \pm \sqrt{(r - a)/2}$ olsun. O zaman $x^2 - y^2 = a$ ve $(2xy)^2 = r^2 - a^2 = b^2$'dir, dolayısıyla $y$'nin işaretini $2xy = b$ olacak biçimde seçebiliriz. O zaman $(x + yi)^2 = z$ olur. Karakteristik $0$ olduğundan, karekökler bulununca $R(i)$ üzerindeki her ikinci dereceden denklemin bir kökü vardır. Demek ki $R(i)$'nin derecesi $2$ olan genişlemesi yoktur.

Şimdi $f \in R(i)[x]$ sabit olmayan bir polinom, $\alpha$ da $f$'nin $R(i)$'nin bir cebirsel kapanışı içindeki bir kökü olsun (@thm:aclo-existence). O zaman $\alpha$, $R$ üzerinde cebirseldir. $g$, $\alpha$'nın $R$ üzerindeki minimal polinomu olmak üzere $L$, $(x^2 + 1) g$'nin $R$ üzerindeki parçalanma cismi olsun. $0$ karakteristiğinde her polinom ayrılabilirdir (@thm:sepn-perfect-fields), dolayısıyla $L$, $R$'nin sonlu bir Galois genişlemesidir ve $R(i)$ ile $\alpha$'yı içerir. $G$ onun Galois grubu olsun; mertebesi, $m$ tek sayı olmak üzere $2^k m$'dir. Bir $H$ Sylow $2$-alt grubunun (@thm:syl-first) indeksi $m$'dir, dolayısıyla $F$ sabit cisminin $R$ üzerindeki derecesi $m$'dir (@thm:ftgt-fundamental). İlkel eleman teoremi (@thm:sepn-primitive-element) gereğince $F = R(\beta)$'dır ve $\beta$'nın minimal polinomu, derecesi $m$ tek sayısı olan indirgenemez bir polinomdur. 2 gereğince bunun $R$ içinde bir kökü vardır, dolayısıyla $m = 1$ olur. Böylece $G$'nin mertebesi $2^k$, $\operatorname{Gal}(L / R(i))$'nin mertebesi $2^{k-1}$'dir. $k \geq 2$ ise bu grubun indeksi $2$ olan bir alt grubu vardır (@exr:syl-wielandt-general, 4. madde) ve onun sabit cismi, $R(i)$'nin derecesi $2$ olan bir genişlemesidir. Bu imkânsızdır, dolayısıyla $L = R(i)$ ve $\alpha \in R(i)$ olur.

$3 \Rightarrow 1$. $\sigma(u + vi) = u - vi$, $R(i)$'nin $R$ üzerindeki bir otomorfizması ve $N(z) = z \, \sigma(z)$ olsun. O zaman $N(u + vi) = u^2 + v^2$ ve $N(zw) = N(z) N(w)$ olur. $a, b \in R$ olsun. 3 gereğince $z^2 = a + bi$ olan bir $z = x + yi$ vardır, dolayısıyla $a^2 + b^2 = N(z^2) = (x^2 + y^2)^2$ olur. Tümevarımla $R$ içindeki her kareler toplamı bir karedir. $-1$ bir kare olmadığından $R$ biçimsel olarak gerçektir.

$L$, $R$'nin biçimsel olarak gerçek bir cebirsel genişlemesi olsun. O zaman $-1$, $L$ içinde bir kare değildir ve $L(i) = L[x]/(x^2 + 1)$, $R(i)$'nin bir kopyasını içerir. $L(i)$, $R(i)$ üzerinde cebirseldir ve cebirsel kapalı bir cismin has cebirsel genişlemesi yoktur. Demek ki $L(i)$'nin $R$ üzerindeki derecesi $2$'dir. $L(i)$'nin $L$ üzerindeki derecesi $2$ olduğundan $L = R$ elde ederiz.

$3 \Rightarrow 4$. Bir önceki adımdan $R$'nin biçimsel olarak gerçek olduğunu ve kareler toplamlarının kare olduğunu biliyoruz. $a \in R$ ise bazı $x, y \in R$ için $a = (x + yi)^2$'dir, dolayısıyla $2xy = 0$ ve $a = x^2$ ya da $a = -y^2$ olur. $2 \Rightarrow 3$'teki gibi kareler, bir sıralamanın $\geq 0$ olan elemanlarıdır. $q \in R[x]$ indirgenemez ve $z$, $q$'nun $R(i)$ içindeki bir kökü olsun. O zaman $R(z) \subseteq R(i)$'dir, dolayısıyla $q$'nun derecesi $1$ ya da $2$'dir. $q = x^2 + bx + c$ ise $q = (x + b/2)^2 + (c - b^2/4)$'tür ve $c - b^2/4$, $-w^2$ biçiminde değildir, çünkü aksi hâlde $q = (x + b/2 - w)(x + b/2 + w)$ olurdu. Demek ki $c - b^2/4$ bir $\neq 0$ karesidir ve $> 0$'dır; bütün $t$'ler için $q(t) > 0$ olur. Buradan
$$ p = \kappa \, (x - c_1) \cdots (x - c_r) \, q_1 \cdots q_s $$
olur; burada $\kappa \in R$, $c_j \in R$ ve $q_k$'ler yalnızca pozitif değerler alan ikinci dereceden polinomlardır. $p(a) < 0 < p(b)$ ise en az bir $t - c_j$ çarpanının işareti $t = a$ ile $t = b$'de farklıdır. Demek ki $a < c_j < b$ ve $p(c_j) = 0$ olur.

$4 \Rightarrow 2$. Sıralı bir cisim biçimsel olarak gerçektir. $a > 0$ olsun. O zaman $x^2 - a$, $0$'da $-a < 0$, $a + 1$'de $a^2 + a + 1 > 0$ değerini alır, dolayısıyla bir kökü vardır ve $a$ bir karedir. $a < 0$ ise $-a$ bir karedir. Derecesi tek sayı olan bir polinom, baş katsayısına bölündükten sonra @lem:rcfm-root-bound lemmasındaki biçimdedir. $-M$ ve $M$'deki değerlerinin işaretleri $(-M)^n < 0$ ve $M^n > 0$'ın işaretleridir, dolayısıyla bir kökü vardır.
:::

Demek ki $\mathbb{R}$ gerçek kapalıdır: ara değer teoremi (@thm:intermediate-value) gereğince 4'ü sağlar. @ex:rcfm-infinite örneğindeki $\mathbb{R}(t)$ cismi gerçek kapalı değildir, çünkü ne $t$ ne de $-t$ bir karedir. 2. koşul, Mathlib'deki tanımdır; oradaki sınıf `IsRealClosed`'dur [@mathlib2026].

## Sıralama ve ara değerler

::: corollary cor:rcfm-intermediate (Gerçek kapalı bir cismin sıralaması)
$R$ gerçek kapalı olsun.

1. $R$'nin tam olarak bir sıralaması vardır. Onda ancak ve ancak $x$ bir kare ise $x \geq 0$ olur. Gerçek kapalı cisimler arasındaki her cisim izomorfizması sıralamayı korur.
2. $p \in R[x]$, $a < b$ ise ve $p(a)$ ile $p(b)$'nin işaretleri zıtsa $p$'nin $(a, b)$ içinde bir kökü vardır.
3. $p \in R[x]$'in bir $I$ aralığında kökü yoksa $p$'nin işareti $I$'nın bütün noktalarında aynıdır.
:::

::: proof
Bir kare her sıralamada $\geq 0$'dır. @thm:rcfm-equivalents teoreminin 2. koşulu gereğince her $x$ için $x$ ile $-x$'ten biri bir karedir. Demek ki her sıralamada $x \geq 0$ tam olarak kareler için geçerlidir. Bir cisim izomorfizması kareleri karelere gönderir, dolayısıyla bu sıralamayı korur. 2. madde, $3 \Rightarrow 4$'te karelerin sıralaması için gösterildi ve bu tek sıralamadır. $p(a) > 0 > p(b)$ durumu için $-p$'yi kullanın. 3. madde 2. maddeden çıkar.
:::

1\. madde, $R$ cismi ile $R$ sıralı cisminin otomorfizmalarının aynı olduğu anlamına gelir. Sıralama tanımlanabilirdir: $x \leq y$, ancak ve ancak $\exists z \, (y - x = z^2)$ ise geçerlidir. Sık sık “$R$ gerçek kapalı cismi” der ve sıralamasını adını anmadan kullanırız.

::: check chk:rcfm-closed

1. $\mathbb{Q}$ neden gerçek kapalı değildir? Biri 2. koşul için, biri 4. koşul için olmak üzere iki neden verin.
2. $2 \Rightarrow 3$ ispatındaki formülle $\mathbb{R}(i) = \mathbb{C}$ içinde $3 + 4i$'nin bir karekökünü bulun.
3. $R$ gerçek kapalı olsun. $R[x]$'in indirgenemez polinomlarının, derecesi $1$ olanlar ile $b^2 < 4c$ olan $x^2 + bx + c$ biçimindeki ikinci dereceden polinomlar olduğunu gösterin.
:::
