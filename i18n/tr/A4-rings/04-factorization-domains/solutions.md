---
title: Çözümler
source: content/A4-rings/04-factorization-domains/solutions.md
source_hash: "3bd6ec77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ufd-divisibility
1. İlişkili elemanlar $2 - i$, $i(2 - i) = 1 + 2i$, $-2 + i$ ve $-1 - 2i$'dir. Çeyrek düzlemdeki eleman $1 + 2i$'dir.
2. Evet: $(3 + 5i)/(1 + i) = (3 + 5i)(1 - i)/2 = 4 + i$. Hayır: $N(2 + i) = 5$, $N(3 + 5i) = 34$'ü bölmez.
3. İlişkili elemanlar $c \in \mathbb{Q}$, $c \neq 0$ için $c(2x^2 - 4)$'tür. Monik olan $x^2 - 2$'dir.
4. $1 - i = -i(1 + i)$ ve $-i$ tersinir bir elemandır, bu yüzden iki eleman ilişkilidir ve aynı ideali üretir (@prop:ufd-associates-ideal).
:::

::: answer chk:ufd-irreducible
1. $5 = (2 + i)(2 - i)$ ve iki çarpan da tersinir değildir, bu yüzden $5$ indirgenemez değildir. $N(1 + 2i) = 5$ asaldır, bu yüzden $1 + 2i$ indirgenemezdir: bir çarpanlara ayırma için normu 1 olan bir çarpan gerekir ve bu çarpan tersinirdir.
2. $a + b\sqrt{-5} \mapsto a \bmod 5$ dönüşümü $\mathbb{Z}/5$'e giden örten bir halka homomorfizmasıdır, çünkü $(\sqrt{-5})^2 = -5 \equiv 0$. Çekirdeği $(\sqrt{-5})$'tir: $a = 5c$ ise $a + b\sqrt{-5} = \sqrt{-5}\,(b - c\sqrt{-5})$. Bu yüzden bölüm halkası $\mathbb{Z}/5$ cismidir, ideal asaldır ve $\sqrt{-5}$ asaldır, dolayısıyla indirgenemezdir (@prop:ufd-prime-irreducible).
3. $x = fg$ ise dereceler sabit bir $c$ çarpanı verir ve $c$, $1$ katsayısını böler, bu yüzden $c = \pm 1$ tersinirdir. Yani $x$ indirgenemezdir. Ama $2x = 2 \cdot x$ ve iki çarpan da tersinir değildir, çünkü $2$, $\mathbb{Z}[x]$'in tersinir elemanı değildir.
4. $a^2 + 5b^2 = 9$ denklemi $\pm 3$ ve $\pm 2 \pm \sqrt{-5}$ değerlerini verir. Tersinir elemanlar $\pm 1$ olduğundan yalnızca $\pm 3$, $3$'ün ilişkili elemanlarıdır. Yani $9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$.
:::

::: answer chk:ufd-euclidean
1. $(7 + 5i)(2 - 3i)/13 = (29 - 11i)/13$ ve bu sayı $q = 2 - i$'ye yuvarlanır. Sonra $r = 7 + 5i - (2 - i)(2 + 3i) = 7 + 5i - (7 + 4i) = i$ ve $N(r) = 1 \leq 13/2$.
2. $5 = 2(3 + i) + (-1 - 2i)$ ve $3 + i = (-1 + i)(-1 - 2i)$. Yani en büyük ortak bölen $-1 - 2i$'dir, birinci çeyrek düzlemde ise $1 + 2i$'dir.
3. Hayır. $1 = 0 \cdot 2 + 1 = 1 \cdot 2 + (-1)$ ve iki kalanın da normu $1 \leq 4/2$'dir.
4. $1$'i $b$'ye bölün: $1 = qb + r$ ve $r = 0$ ya da $\delta(r) < \delta(b)$. İkinci durum olanaksızdır, çünkü $\delta(b)$ en küçüktür. Yani $qb = 1$.
:::

::: answer chk:ufd-pid
1. $(4, 6) = (2)$, çünkü $2 = 6 - 4$. $x^2 - 1 = (x - 1)(x + 1)$ ve $x^2 - 3x + 2 = (x - 1)(x - 2)$ olduğundan en büyük ortak bölen $x - 1$'dir ve ideal $(x - 1)$'dir.
2. @chk:ufd-euclidean cevabına göre $5$ ve $3 + i$'nin en büyük ortak böleni $1 + 2i$'dir, bu yüzden ideal $(1 + 2i)$'dir.
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$, 9 elemanlı bir cisimdir (@ex:rquo-two-steps). $\mathbb{Z}[i]/(5)$ cisim değildir, çünkü orada $(2 + i)(2 - i) = 0$ ve iki çarpan da sıfırdan farklıdır.
4. Bir $F$ cisminin yalnızca $0 = (0)$ ve $F = (1)$ idealleri vardır ve ikisi de esastır. Sıfırdan farklı her eleman tersinirdir, bu yüzden indirgenemez eleman yoktur.
:::

::: answer chk:ufd-ufd
1. $-360 = (-1) \cdot 2^3 \cdot 3^2 \cdot 5$.
2. $\mathbb{Q}$ ve $\mathbb{R}$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, çünkü $x^2 + 1$'in gerçek kökü yoktur. $\mathbb{C}$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$.
3. $72 = 2^3 \cdot 3^2$ sayısının beş asal çarpanı vardır, bu yüzden bir zincirin en çok beş adımı vardır: $(72) \subset (36) \subset (18) \subset (9) \subset (3) \subset (1)$.
4. $x^3 - x = x(x - 1)(x + 1)$ ve $x^3 + x^2 = x^2(x + 1)$. En küçük üsler $\gcd = x(x + 1) = x^2 + x$ verir.
:::

::: answer chk:ufd-gaussian
1. $5 = (2 + i)(2 - i)$, $7$ bir Gauss asalıdır çünkü $7 \equiv 3 \pmod 4$, ve $13 = (3 + 2i)(3 - 2i)$.
2. $N(4 + i) = 17$ asaldır, bu yüzden $4 + i$ bir Gauss asalıdır. $6 = -i (1 + i)^2 \cdot 3$ değildir.
3. $N(3 + 4i) = 25$ ve $(2 + i)^2 = 3 + 4i$.
4. $29 = 5^2 + 2^2$ ve $29$'un üzerindeki asallar $5 + 2i$ ile $5 - 2i$'dir.
:::

::: answer chk:ufd-failure
1. $a + b\sqrt{-5}$ elemanını $a - b \bmod 3$'e gönderin. Bu, $\mathbb{F}_3$'e giden örten bir halka homomorfizmasıdır, çünkü $(-1)^2 = 1 \equiv -5 \pmod 3$. $3$ ve $1 + \sqrt{-5}$'i $0$'a gönderir, bu yüzden çekirdeği $Q$'yu içerir. $1$'i $0$'a göndermez, bu yüzden $1 \notin Q$.
2. $-2\omega = -2 \cdot \tfrac{-1 + \sqrt{-3}}{2} = 1 - \sqrt{-3}$.
3. $a^2 + 3b^2 = 1$ denklemi $b = 0$ ve $a = \pm 1$ olmasını gerektirir. Yani tersinir elemanlar $\pm 1$'dir.
4. $x^8 = x^2 \cdot x^2 \cdot x^2 \cdot x^2 = x^2 \cdot x^3 \cdot x^3$. İlk çarpımın dört, ikincinin üç çarpanı vardır.
:::

## Alıştırmalar

::: solution exr:ufd-associates-zi
1. $3 + 2i$'nin ilişkili elemanları $3 + 2i$, $-2 + 3i$, $-3 - 2i$, $2 - 3i$'dir. $4 - i$'nin ilişkili elemanları $4 - i$, $1 + 4i$, $-4 + i$, $-1 - 4i$'dir.
2. Hiçbiri. $3 + i$'nin ilişkili elemanları $3 + i$, $-1 + 3i$, $-3 - i$, $1 - 3i$'dir. Verilen dört sayı, $3 - i$ eşleniğinin ilişkili elemanlarıdır.
3. $-(-5 - 2i) = 5 + 2i$.
:::

::: solution exr:ufd-3-prime-zi
@ex:rquo-two-steps gereğince $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$ ve bu bir cisimdir, çünkü $x^2 + 1$'in $\mathbb{F}_3$'te kökü yoktur. Yani $(3)$ asal idealdir ve $3$ asaldır. $5$ asal değildir: $(2 + i)(2 - i) = 5$ çarpımını böler ama iki çarpanın hiçbirini bölmez, çünkü $(2 \pm i)/5 \notin \mathbb{Z}[i]$.
:::

::: solution exr:ufd-gcd-algorithm
$(4 + 7i)(2 + i)/5 = (1 + 18i)/5$ sayısı $4i$'ye yuvarlanır ve $4 + 7i = 4i(2 - i) + (-i)$. Sonra $2 - i = (1 + 2i)(-i) + 0$. Yani en büyük ortak bölen $-i$'dir, tersinir bir elemandır ve normal biçimi $1$'dir. İlk adımdan $-i = (4 + 7i) - 4i(2 - i)$. $i$ ile çarpın: $1 = i(4 + 7i) + 4(2 - i)$. Yani $s = i$ ve $t = 4$, ki bu `ExtGCD` çıktısıdır.
:::

::: solution exr:ufd-sqrt-minus-two
1. $a/b = x + y\sqrt{-2}$ yazın, $x, y \in \mathbb{Q}$. $|x - m| \leq \tfrac12$ ve $|y - k| \leq \tfrac12$ olan $m$ ve $k$ tam sayılarını alın ve $q = m + k\sqrt{-2}$ olsun. O zaman $N(a/b - q) \leq \tfrac14 + 2 \cdot \tfrac14 = \tfrac34$ ve $r = a - qb$ için $N(r) = N(b) N(a/b - q) \leq \tfrac34 N(b)$.
2. $3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$ ve $11 = (3 + \sqrt{-2})(3 - \sqrt{-2})$ olur; çarpanların normları $3$ ve $11$ asallarıdır, bu yüzden çarpanlar indirgenemezdir (@exr:ufd-norm-prime). Ayrıca $2 = -(\sqrt{-2})^2$, bu yüzden $6 = -(\sqrt{-2})^2 (1 + \sqrt{-2})(1 - \sqrt{-2})$.
3. $a^2 + 2b^2 = 1$ denklemi $b = 0$ ve $a = \pm 1$ olmasını gerektirir. $-(1 - \sqrt{-2}) \neq 1 + \sqrt{-2}$ olduğundan $3$'ün iki çarpanı ilişkili değildir.
:::

::: solution exr:ufd-3-sqrt-minus-five
1. $3$'ün tersinir olmayan elemanlara çarpanlara ayrılması normu $3$ olan iki çarpan gerektirir, ama $a^2 + 5b^2 = 3$'ün çözümü yoktur. Yani $3$ indirgenemezdir. $9 = (2 + \sqrt{-5})(2 - \sqrt{-5})$'i böler ama iki çarpanın hiçbirini bölmez, çünkü $\tfrac23 \notin \mathbb{Z}$. Yani $3$ asal değildir.
2. $a + b\sqrt{-5} \mapsto a + b \bmod 2$ dönüşümü $\mathbb{F}_2$'ye giden örten bir halka homomorfizmasıdır, çünkü $1^2 = 1 \equiv -5 \pmod 2$. Çekirdeği $K$, $a \equiv b \pmod 2$ olan kümedir ve $2$ ile $1 + \sqrt{-5}$'i içerir, bu yüzden $P \subseteq K$. Tersine, $a \equiv b$ ise $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ ve $a - b$ çifttir, bu yüzden $P$'dedir. Aynı biçimde $Q$, $a + b\sqrt{-5} \mapsto a - b \bmod 3$ dönüşümünün çekirdeğidir ve $Q' = \{a \equiv -b \pmod 3\}$, $a + b\sqrt{-5} \mapsto a + b \bmod 3$ dönüşümünün çekirdeğidir. Bölüm halkaları $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_3$'tür.
3. $QQ'$; $9$, $3(1 - \sqrt{-5})$, $3(1 + \sqrt{-5})$ ve $(1 + \sqrt{-5})(1 - \sqrt{-5}) = 6$ ile üretilir. Hepsi $3$'ün katıdır ve $3 = 9 - 6 \in QQ'$. Yani $QQ' = (3)$. Sonra $PQ$; $6$, $2(1 + \sqrt{-5})$, $3(1 + \sqrt{-5})$ ve $(1 + \sqrt{-5})^2$ ile üretilir. Hepsi $1 + \sqrt{-5}$'in katıdır ve $1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in PQ$. Son olarak $PQ'$; $6$, $2(1 - \sqrt{-5})$, $3(1 + \sqrt{-5}) = (1 - \sqrt{-5})(-2 + \sqrt{-5})$ ve $6$ ile üretilir. $1 - \sqrt{-5} \in P$ ve $3 \in Q'$ olduğundan $3(1 - \sqrt{-5})$'i de içerir. Yani $1 - \sqrt{-5} = 3(1 - \sqrt{-5}) - 2(1 - \sqrt{-5}) \in PQ'$ ve $PQ' = (1 - \sqrt{-5})$.
:::

::: solution exr:ufd-associate-of-prime
1. $u$ tersinir olduğundan, $up$ ancak ve ancak $p$ sıfırdan farklıysa ve tersinir değilse sıfırdan farklıdır ve tersinir değildir. $up = ab$ ise $p = (u^{-1}a)b$, bu yüzden $u^{-1}a$ ya da $b$ tersinirdir ve o zaman $a$ ya da $b$ tersinirdir. $p$ asal ve $up \mid ab$ ise $p \mid ab$, bu yüzden $p \mid a$, diyelim $a = pc$. O zaman $a = (up)(u^{-1}c)$, bu yüzden $up \mid a$.
2. $p = ac$ olsun. O zaman $p \mid ac$, bu yüzden $p \mid a$ ya da $p \mid c$. $p \mid a$ ise $(a) \subseteq (p)$, bu yüzden $(a) = (p)$. $c = pd$ ise $p = apd$ ve sadeleştirme $1 = ad$ verir. O zaman $a$ tersinirdir ve $(a) = R$. Yani $p$ indirgenemezdir: $p = ac$ ve $a$ tersinir değilse $(a) = (p)$, bu yüzden $a = pv$ ve $p = pvc$ ifadesi $vc = 1$ verir.
:::

::: solution exr:ufd-pid-prime-maximal
$I \neq 0$ asal ideal olsun. $R$ bir PID olduğundan $I = (p)$ ve $p \neq 0$. O zaman $p$ asaldır (@prop:ufd-prime-ideal), bu yüzden indirgenemezdir (@prop:ufd-prime-irreducible) ve $(p)$ maksimaldir (@prop:ufd-pid-irreducible-maximal). $\mathbb{Z}[x]$'te $(x)$ ideali asaldır ve maksimal değildir, çünkü $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$ bir tamlık bölgesidir ve cisim değildir.
:::

::: solution exr:ufd-lcm
1. $d \mid a$ ve $d \mid b$, çünkü $\min(e_j, f_j) \leq e_j, f_j$. $c$ bir ortak bölen olsun ve onu çarpanlarına ayırın. $c$'nin her indirgenemez çarpanı $a$'yı böler, bu yüzden asaldır ve bir $p_j$'nin ilişkili elemanıdır. Yani $c = w \prod p_j^{g_j}$ ve $c$ ile $a/c$'nin bir çarpanının çarpımı $a$'nın bir çarpanlara ayrılışı olduğundan teklik $g_j \leq e_j$ verir. Aynı biçimde $g_j \leq f_j$. Yani $g_j \leq \min(e_j, f_j)$ ve $c \mid d$.
2. Bir $c$ ortak katının çarpanlara ayrılışıyla aynı argüman $g_j \geq \max(e_j, f_j)$ verir, bu yüzden $m \mid c$. Ve $m$ bir ortak kattır.
3. $\min(e, f) + \max(e, f) = e + f$, bu yüzden $dm = \prod p_j^{e_j + f_j} = (uv)^{-1} ab$.
:::

::: solution exr:ufd-norm-prime
1. $N(\alpha) = p$ olsun. O zaman $\alpha \neq 0$ ve $\alpha$ tersinir değildir, çünkü tersinir elemanların normu 1'dir (@prop:idom-units-norm). $\alpha = \beta\gamma$ ise $N(\beta)N(\gamma) = p$, bu yüzden bir çarpanın normu 1'dir ve tersinirdir.
2. $\mathbb{Z}[i]$'nin $3$ elemanı indirgenemezdir (@thm:ufd-gaussian-primes) ve $N(3) = 9$.
3. Tersinir olmayan elemanlara çarpanlara ayırma, normu $2$ ya da $3$ olan bir çarpan gerektirir ve $a^2 + 5b^2$ bu değerlerin hiçbirini almaz.
:::

::: solution exr:ufd-factor-length
1. Sıfırdan farklı, tersinir olmayan bir elemanın normu en az 2'dir ve $a^2 + 5b^2 \neq 2, 3$.
2. $a$ indirgenemezse işimiz biter. Değilse $a = bc$ ve çarpanlar tersinir değildir, ayrıca ikisi de en az 4 olduğundan $N(b), N(c) < N(a)$. Tümevarımla $b$ ve $c$ indirgenemezlerin çarpımıdır, $a$ da öyledir. $n$ indirgenemezin çarpımının normu en az $4^n$'dir, bu yüzden $n \leq \log_4 N(a)$.
3. $N(6) = 36 < 4^3$, bu yüzden $6$'nın bir çarpanlara ayrılışının iki çarpanı vardır; normları $4$ ve $9$ ya da $6$ ve $6$'dır. Normu 4 olan elemanlar $\pm 2$, normu 6 olanlar $\pm 1 \pm \sqrt{-5}$, normu 9 olanlar $\pm 3$ ve $\pm 2 \pm \sqrt{-5}$'tir. Yani çarpanlara ayrılışlar $2 \cdot 3$ ve $(1 + \sqrt{-5})(1 - \sqrt{-5})$'tir. $9$ için $N(9) = 81$ ve $81$'i normları en az 4 olan bir çarpım olarak yazmanın tek yolu $9 \cdot 9$'dur. Yani çarpanlara ayrılışlar $3 \cdot 3$ ve $(2 + \sqrt{-5})(2 - \sqrt{-5})$'tir.
:::

::: solution exr:ufd-gaussian-primes-quotient
1. Çekirdek $p = \pi\bar\pi$'yi içerir ve $\mathbb{Z}$ değildir, çünkü $1 \notin (\pi)$. Yani $p\mathbb{Z}$'dir. $\pi = a + bi$ olsun. $p \mid b$ ise $p \mid a^2 + b^2$ olduğundan $p \mid a$ da olur ve o zaman $p^2 \mid N(\pi) = p$, bu yanlıştır. Yani $b$'nin $p$ modülünde bir $b'$ tersi vardır. Bölüm halkasında $bi \equiv -a$, bu yüzden $i \equiv -ab'$ ve her $x + yi$ sınıfı $x - yab'$ tam sayısının sınıfıdır. Yani dönüşüm örtendir ve $\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$.
2. @prop:ufd-gaussian-mod-p gereğince bölüm halkası $\mathbb{F}_q[x]/(x^2 + 1)$'dir. @lem:ufd-minus-one-square gereğince $x^2 + 1$'in $\mathbb{F}_q$'da kökü yoktur, bu yüzden indirgenemezdir ve bölüm halkası bir cisimdir. Elemanları $q^2$ tane $a + b\alpha$ sınıfıdır.
3. @thm:ufd-gaussian-primes gereğince $\pi$, asal normlu bir elemanın ya da $q \equiv 3 \pmod 4$ olan bir $q$ asalının ilişkili elemanıdır. İlişkili elemanlar aynı ideali üretir ve normları eşittir.
:::

::: solution exr:ufd-zx-not-pid
1. $\mathbb{Z}[x]$'te $2$'nin bölenleri $\pm 1$ ve $\pm 2$'dir ve $\pm 2$, $x$'i bölmez. Yani ortak bölenler tersinir elemanlardır ve $1$ bir en büyük ortak bölendir. Ama $2s + xt$'nin sabit terimi $2s(0)$ çifttir, bu yüzden hiçbir zaman $1$ olmaz.
2. $x$, @chk:ufd-irreducible cevabına göre indirgenemezdir. $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$ bir tamlık bölgesidir ve cisim değildir, bu yüzden $(x)$ asaldır ve maksimal değildir.
3. Derecelere göre $x$'in bölenleri sıfırdan farklı sabitler ve bunların $x$ ile çarpımlarıdır, ve $x \nmid y$. Yani $x$ ve $y$'nin ortak bölenleri tersinirdir ve $\gcd(x, y) = 1$. $(x, y) = (d)$ ise $d$, $x$ ve $y$'yi böler, bu yüzden $d$ tersinirdir ve $(x, y)$ bütün halkadır. Ama $(x, y)$'nin her elemanının sabit terimi $0$'dır.
:::

::: solution exr:ufd-semigroup-ring
1. $R$'nin bir tersinir elemanı $\mathbb{Z}[x]$'in de tersinir elemanıdır, yani $\pm 1$'dir. $\mathbb{Z}[x]$'te $x^n$'nin bölenleri $0 \leq k \leq n$ için $\pm x^k$'dir. $R$'de $1$ üssü yoktur. Yani $R$'de $x^2 = fg$ olması $f = \pm 1$ ya da $g = \pm 1$ olmasını gerektirir ve $x^3 = fg$ olması $0$ ve $3$ üslerini gerektirir, çünkü $3 = 2 + 1$ için $x$ gerekir.
2. Birinci madde gereğince bunlar indirgenemez çarpanlara ayrılışlardır ve sırasıyla üç ve iki çarpanlıdır.
3. $R$'de $x^n$'nin bölenleri $k \neq 1$ ve $n - k \neq 1$ olan $\pm x^k$'dir. Yani $x^5$ ve $x^6$'nın ortak bölenleri $k \in \{0, 2, 3\}$ olan $\pm x^k$'dir. Bir en büyük ortak bölen bunlardan biri olurdu ve hem $x^2$ hem $x^3$ ile bölünürdü. Ama $R$'de $x^3 \nmid x^2$, $x^2 \nmid x^3$ ve $x^2$, $x^3$ elemanları $1$'i bölmez. Yani en büyük ortak bölen yoktur.
:::

::: solution exr:ufd-eisenstein-integers
1. $\omega^2 = -1 - \omega$ olduğundan $(a + b\omega)(c + d\omega) = (ac - bd) + (ad + bc - bd)\omega$ çarpımı $R$'dedir. Ayrıca $\bar\omega = \omega^2 \in R$, $\omega + \bar\omega = -1$ ve $\omega\bar\omega = 1$, bu yüzden $(a + b\omega)(a + b\bar\omega) = a^2 - ab + b^2$. Tersinir bir elemanın normu 1'dir ve $4N = (2a - b)^2 + 3b^2 = 4$ denklemi $(a, b) = (\pm 1, 0)$, $\pm(0, 1)$ ya da $\pm(1, 1)$ verir. Bunlar $\pm 1$, $\pm\omega$ ve $\pm(1 + \omega) = \mp\omega^2$'dir.
2. $R$'nin noktaları, düzlemin kenarı 1 olan eşkenar üçgenlerle döşenmesinin köşeleridir. Bir üçgenin her noktası bir köşeye en çok $1/\sqrt 3 < 1$ uzaklıktadır. Bu yüzden $b \neq 0$ için $|a/b - q| < 1$ olan bir $q \in R$ vardır ve $r = a - qb$ için $N(r) = N(b)\,|a/b - q|^2 < N(b)$.
3. $(1 - \omega)^2 = 1 - 2\omega + \omega^2 = -3\omega$, bu yüzden $-\omega^2 (1 - \omega)^2 = 3\omega^3 = 3$. $2$'nin bir çarpanının normu 2 olurdu ve $(2a - b)^2 + 3b^2 = 8$'in çözümü yoktur, bu yüzden $2$ indirgenemezdir ve $R$ bir PID olduğundan asaldır. Son olarak $(3 + \omega)(3 + \omega^2) = 9 + 3(\omega + \omega^2) + 1 = 7$.
:::

::: solution exr:ufd-sum-two-squares-n
1. $a^2 + b^2 = N(a + bi)$.
2. Gauss asallarının normları $2$, $p \equiv 1 \pmod 4$ asalları ve $q \equiv 3 \pmod 4$ asallarının $q^2$ kareleridir. $n = N(\alpha)$ ise $\alpha$'yı çarpanlarına ayırın. Norm çarpımsal olduğundan her $q$, $n$'yi çift kuvvetle böler. Tersine, $n = 2^a \prod p^{b} \prod q^{2c}$ ise $p = \pi_p \bar\pi_p$ yazın. O zaman $n = N\bigl((1 + i)^a \prod \pi_p^{b} \prod q^{c}\bigr)$.
3. $65 = (2 + i)(2 - i)(3 + 2i)(3 - 2i)$. $(2 + i)(3 + 2i) = 4 + 7i$ ve $(2 + i)(3 - 2i) = 8 - i$ çarpımları $65 = 4^2 + 7^2 = 8^2 + 1^2$ verir. Öbür seçimler bu ikisinin eşleniklerini ve ilişkili elemanlarını verir.
:::

::: solution exr:ufd-kummer
1. @exr:ufd-3-sqrt-minus-five çözümüne göre üç test, cisimlere giden örten halka dönüşümlerinin $P$, $Q$ ve $Q'$ çekirdeklerini tanımlar. Yani her biri asal idealdir ve testler asaldır.
2. Böyle bir $\gamma$, $(\gamma) = P$ verirdi, ama $P$ esas değildir (@sec:ufd-failure).
3. $P^2 = (2)$ ve $P^3 = 2P$, bu ideal $2$'yi içermez, çünkü $1 \notin P$. $Q$ için 4. madde gereğince $Q^2 = (2 - \sqrt{-5})$. Üsler, $\mathfrak p$, $\mathfrak q$, $\mathfrak q'$ sırasıyla: $2$ için $(2, 0, 0)$; $3$ için $(0, 1, 1)$; $1 + \sqrt{-5}$ için $(1, 1, 0)$; $1 - \sqrt{-5}$ için $(1, 0, 1)$. Örneğin $1 + \sqrt{-5} \notin Q^2$, çünkü $(1 + \sqrt{-5})/(2 - \sqrt{-5}) = (-3 + 3\sqrt{-5})/9 \notin R$. Hem $2 \cdot 3$ hem $(1 + \sqrt{-5})(1 - \sqrt{-5})$ çarpımı $(2, 1, 1)$ üslerini verir, bu yüzden ikisi de $\mathfrak p^2 \mathfrak q \mathfrak q'$ biçimindedir.
4. @ex:ufd-ideal-factorization gereğince $P^2 = (2)$. $Q^2$; $9$, $3(1 + \sqrt{-5})$ ve $(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$ ile üretilir. Bunlar $(2 - \sqrt{-5})$'in sırasıyla $2 + \sqrt{-5}$, $-1 + \sqrt{-5}$ ve $-2$ katlarıdır. Tersine $2 - \sqrt{-5} = 9 - 3(1 + \sqrt{-5}) + (1 + \sqrt{-5})^2$. Yani $Q^2 = (2 - \sqrt{-5})$ ve eşlenik alarak $Q'^2 = (2 + \sqrt{-5})$.
:::

::: solution exr:ufd-motzkin
1. $\theta$, $x^2 - x + 5$'in köküdür, bu yüzden $\theta + \bar\theta = 1$, $\theta\bar\theta = 5$ ve $N(\alpha) = \alpha\bar\alpha$ çarpımsaldır. $4N(a + b\theta) = (2a + b)^2 + 19b^2$ olduğundan $4$, $8$ ve $12$ değerleri $b = 0$ olmasını gerektirir ve o zaman $4a^2 = 4$, $8$ ya da $12$. Yani tersinir elemanlar $\pm 1$'dir ve hiçbir elemanın normu 2 ya da 3 değildir.
2. $a$'yı $u$'ya bölün: $a = qu + r$ ve $r = 0$ ya da $\delta(r) < \delta(u)$. İkinci durumda $u$'nun seçimi gereğince $r$ sıfırdan farklı, tersinir olmayan bir eleman değildir, bu yüzden $r$ tersinirdir, yani $\pm 1$.
3. Yani $R/(u)$'nun en çok $0$, $1$ ve $-1$ sınıfları vardır ve orada $1 \neq 0$. $2$'nin sınıfı bu üçünden biridir. $1$ değildir, bu yüzden ya $0$'dır ve $u \mid 2$, ya da $-1$'dir ve $u \mid 3$. 1. madde gereğince $2$ ve $3$ indirgenemezdir, çünkü bir has çarpanın normu 2 ya da 3 olurdu. Yani $u \sim 2$ ya da $u \sim 3$.
4. $R = \mathbb{Z} \oplus \mathbb{Z}\theta$ ve $(2) = 2\mathbb{Z} \oplus 2\mathbb{Z}\theta$. Yani $R/(2)$'nin $a, b \in \{0, 1\}$ olan 4 tane $a + b\theta$ sınıfı vardır. Aynı biçimde $R/(3)$'ün 9 elemanı vardır. İkisinin de 3'ten fazla elemanı vardır, bu 3. maddeyle çelişir. Yani hiçbir Öklid fonksiyonu yoktur.
:::

::: solution exr:ufd-factor-compute
1. `FactorInt` şunları verir:
   - $2025 + 1000i = -(1 + 2i)^2 (2 + i)^2 (81 + 40i)$; $N(81 + 40i) = 8161$;
   - $10^6 + i = -i\,(3 + 8i)(11 + 4i)(9999 + 100i)$, $10^{12} + 1 = 73 \cdot 137 \cdot 99\,990\,001$ eşitliğinden;
   - $12\,345 + 6789i = -i\,(1 + i) \cdot 3 \cdot (926 + 3189i)$; $N(926 + 3189i) = 11\,027\,197$.

   Her durumda `Product` sayıyı geri verir.
2. Sayılar $167$, $1232$, $9601$ ve $78\,438$'dir. $x / \ln x$ değerleri yaklaşık $145$, $1086$, $8686$ ve $72\,382$'dir. Oran $1.15$'ten $1.08$'e düşer. $\mathbb{Z}$'nin asallarında olduğu gibi 1'e yakınsar, ama yavaş.
3. Böyle 39 175 asal vardır ve kontrol hepsi için geçer. Test makinemizin tek çekirdeğinde yaklaşık bir saniye sürdü.
:::
