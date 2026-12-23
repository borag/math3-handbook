---
title: "Yerine koymalar"
source: content/N16-ergodic-theory/05-invariant-measures/07-uqe-substitutions.md
source_hash: "3310a7fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0$ ile başlayın ve tekrar tekrar her $0$'ın yerine $01$, her $1$'in yerine $10$ koyun (@fig:uqe-substitution). $0, 01, 0110, 01101001, \dots$ elde ederiz. Her [[word|kelime]] kendinden öncekiyle başlar, dolayısıyla bunların bir limiti vardır: sonsuz bir $t_0t_1t_2\ldots$ dizisi, yani **Thue-Morse dizisi** (Thue-Morse sequence). $t_{2n} = t_n$ ve $t_{2n+1} = 1 - t_n$ olduğundan $t_n$ sembolü, $n$'nin ikili basamaklarındaki $1$'lerin sayısının paritesidir. $00$ kelimesinin, ya da $010$ kelimesinin, sıklığı nedir?

::: figure fig:uqe-substitution {fig=n16-uqe-substitution width=0.95}
Thue-Morse yerine koymasının beş adımı, $0$ için beyaz, $1$ için renkli şeritler olarak. Bir satırın her hücresinin yerine, sonraki satırda yarı genişlikte iki hücre konur.
:::

::: definition def:uqe-substitution (Yerine koyma)
$\mathcal{A}$, harf denen sembollerin sonlu bir kümesi olsun. Her harfi $\mathcal{A}$ üzerinde boş olmayan bir kelimeye gönderen bir $\zeta$ dönüşümüne **kelimeler üzerinde yerine koyma** (substitution on words) denir. Kelimeler üzerinde $\zeta(w_0 \dots w_{l-1}) = \zeta(w_0) \dots \zeta(w_{l-1})$ ile etki eder. $Q$ matrisinin $Q_{ab}$ elemanı, $a$'nın $\zeta(b)$ içinde kaç kez bulunduğudur. $Q$ bir [[primitive-matrix|ilkel matris]] ise, yani $Q$'nun bir kuvvetinin yalnızca pozitif elemanları varsa, yerine koyma ilkeldir.
:::

$\lvert w \rvert$, $w$'nin uzunluğu; $\lvert w \rvert_u$ da $w$ içinde $u$'nun bulunduğu yerlerin sayısı olsun. $\lvert \zeta(w) \rvert_a$ sayılarının vektörü, $Q$ çarpı $\lvert w \rvert_b$ sayılarının vektörüdür. Demek ki $Q^n$, $\zeta^n$'nin matrisidir. $Q^{n_0} > 0$ ise, $Q$'nun hiçbir sütunu $0$ olmadığından, her $n \ge n_0$ için $Q^n > 0$ olur: o zaman her harf, her $\zeta^n(b)$ kelimesinde bulunur. En az iki harf alırız. O zaman $\zeta^{n_0}(b)$'nin her $b$ için en az iki harfi vardır, dolayısıyla $\zeta^n(b)$ kelimelerinin uzunlukları sınırsız büyür.

::: definition def:uqe-substitution-system (Bir yerine koymanın sistemi)
$\zeta$, en az iki harf üzerinde ilkel bir yerine koyma olsun. $L$ dili, bir $a$ harfi ve bir $n \ge 0$ için $\zeta^n(a)$ içinde bulunan kelimelerin kümesidir. Bütün sonlu kelimeleri $L$'de olan iki yönlü $x \in \mathcal{A}^{\mathbb{Z}}$ dizilerinin $X_\zeta$ kümesine, $\sigma$ kaydırmasıyla birlikte, $\zeta$'nın **yerine koyma sistemi** (substitution system) denir.
:::

$X_\zeta$ kümesi kapalıdır ve $\sigma(X_\zeta) = X_\zeta$'dır. Kompaktlık gereğince boş değildir: $L$'nin gittikçe uzayan kelimelerini, ortaları $0$ yerine gelecek biçimde koyun.

::: theorem thm:uqe-substitution (İlkel yerine koymalar)
$\zeta$, en az iki harf üzerinde ilkel bir yerine koyma olsun.

1. $X_\zeta$ üzerindeki $\sigma$ kaydırması minimaldir: $X_\zeta$, $\sigma$'nın bir minimal kümesidir.
2. Tek türlü ergodiktir. $\mu$ değişmez ölçüsü her $u \in L$ için $\mu([u]) > 0$ koşulunu sağlar.
3. $a$ harfleri için $\mu([a])$ sayıları, $Q$'nun, toplamı $1$ olan pozitif özvektörünü oluşturur.
:::

::: proof
*Her kelime çabuk geri gelir.* $u \in L$, $\zeta^n(a)$ içinde bulunsun. $k = n + n_0$ deyin. $N \ge k$ ve her $c$ harfi için $\zeta^{N}(c) = \zeta^n(\zeta^{N - n}(c))$ kelimesi $\zeta^n(a)$'yı içerir, dolayısıyla $u$ onda bulunur. $\Lambda$, en uzun $\zeta^k(c)$ kelimesinin uzunluğu olsun. $u$'nun, $\lvert z \rvert \ge 2\Lambda$ olan her $z \in L$ içinde bulunduğunu ileri sürüyoruz. Aynı akıl yürütmeyle $z$, bütün büyük $i$'ler için $\zeta^i(b)$ içinde bulunur. Bu, uzunluğu en çok $\Lambda$ olan $\zeta^k(c)$ bloklarının bir sırasıdır. Demek ki $z$ tam bir bloğu, dolayısıyla $u$'yu içerir.

*Minimal.* $Y \subseteq X_\zeta$ boş olmayan, kapalı ve $\sigma(Y) \subseteq Y$ olan bir küme olsun. $y \in Y$ ve $x \in X_\zeta$ olsun. Her $j$ için $x_{-j} \dots x_j$ kelimesi $L$'dedir, dolayısıyla $y_0 y_1 y_2 \dots$ içinde bulunur. Buradan, $i \ge 0$ olan bir $\sigma^i y$, $-j$'den $j$'ye kadar $x$ ile uyuşur. Demek ki $x \in Y$ ve $Y = X_\zeta$ olur.

*Harfler.* $r$, $Q$'nun [[perron-root|Perron kökü]] olsun. $Q$ ve devriği için @thm:man-perron-frobenius gereğince $Qv = rv$ olan $v > 0$ ve her $y$ için $\ell \cdot Qy = r \ell \cdot y$ olan $\ell > 0$ vektörleri vardır. $v$'yi toplamı $1$ olacak, $\ell$'yi de $\ell \cdot v = 1$ olacak biçimde ölçekleriz. $Q$ dönüşümü $\ell \cdot y = 0$ alt uzayını kendi içine gönderir. $Q$ ilkel ve $r$ basit bir özdeğer olduğundan, oradaki bütün özdeğerlerinin modülü $r$'den küçüktür. Demek ki orada $r^{-n}Q^n y \to 0$, her $y$ için ise $r^{-n} Q^n y \to (\ell \cdot y) \, v$ olur. $b$ harfinin $y$ vektörü için $Q^n y$'nin koordinatları $\lvert \zeta^n(b) \rvert_a$ sayılarıdır ve $\ell \cdot y > 0$'dır. Demek ki her $b$ harfi için $\zeta^n(b)$ içinde $a$'nın oranı $v_a$'ya yakınsar.

*Kelimeler.* $l \ge 2$ olsun ve $\mathcal{A}_l$, $L$'deki $l$ uzunluğundaki kelimelerin kümesi olsun. Bunlar yeni harflerimizdir. $w \in \mathcal{A}_l$ için $\zeta_l(w)$, $\zeta(w)$ içinde $0, 1, \dots, \lvert \zeta(w_0) \rvert - 1$ yerlerinden başlayan $l$ uzunluğundaki kelimelerin sırası olsun. $\zeta(w_1), \dots, \zeta(w_{l-1})$'in birlikte en az $l - 1$ harfi olduğundan bunlar $\zeta(w)$'ye sığar. Tümevarımla $(\zeta_l)^n(w)$, $\zeta^n(w)$ içinde ilk $\zeta^n(w_0)$ bloğunun içinden başlayan $l$ uzunluğundaki kelimelerin sırasıdır. İlk adım gereğince öyle bir $N$ vardır ki, $w$ ne olursa olsun, $\zeta^N(w_0)$ her $u \in \mathcal{A}_l$'yi içerir. Demek ki $\zeta_l$ ilkeldir ve harfler için olan adım ona uygulanır. Bu adım öyle $p_u > 0$ sayıları verir ki her $w$ için, $(\zeta_l)^n(w)$ sırasında $u$'nun oranı $p_u$'ya yakınsar. Sıranın en çok $l - 1$ kelimesi $\zeta^n(w_0)$'ın içinde değildir. İlk adım gereğince $\zeta^i(b)$, büyük $i$ için, $l$'den uzun olan ve her biri $b$'yi içeren en az iki bloğun bir sırasıdır. Demek ki $b$, bir $w \in \mathcal{A}_l$'nin ilk harfidir ve $\lvert \zeta^n(b) \rvert_u / \lvert \zeta^n(b) \rvert$ oranı her $b$ için $p_u$'ya yakınsar. $l = 1$ için bu, $p_a = v_a$ ile, harfler için olan adımdır.

*Herhangi bir yer.* $u \in \mathcal{A}_l$ ve $\varepsilon > 0$ olsun. $n$'yi, her $z' = \zeta^n(b)$ bloğu için $\lvert \lvert z' \rvert_u - p_u \lvert z' \rvert \rvert \le \varepsilon \lvert z' \rvert$ ve $l \le \varepsilon \lvert z' \rvert$ olacak kadar büyük seçip sabit tutun. $\Lambda'$, en uzun bloğun uzunluğu olsun. Önceki gibi, bir $z \in L$ kelimesi tam blokların bir sırasıdır ve her iki ucunda bir bloğun bir parçası vardır. $u$'nun $z$ içinde bulunduğu yerler şunlardır: tam blokların içindekiler, her tam blok için en çok $l$ tane daha ve iki parçada başlayan en çok $2\Lambda'$ tane. Demek ki
$$ \big\lvert \lvert z \rvert_u - p_u \lvert z \rvert \big\rvert \le 3 \varepsilon \lvert z \rvert \qquad \text{eğer } \lvert z \rvert \ge \frac{4\Lambda'}{\varepsilon} . $$ {#eq:uqe-any-place}

*Tek türlü ergodik.* $x \in X_\zeta$ olsun. $\sigma^n x \in [u]$ olan $n < N$ sayılarının sayısı, $z = x_0 x_1 \dots x_{N + l - 2}$ için $\lvert z \rvert_u$'dur. Demek ki @eq:uqe-any-place, $X_\zeta$ üzerinde $A_N 1_{[u]} \to p_u$ yakınsamasının düzgün olduğunu söyler. $i \in \mathbb{Z}$ olmak üzere $1_{[u]} \circ \sigma^i$ için ortalama en çok $\frac{2 \lvert i \rvert}{N}$ kadar farklıdır. Bu fonksiyonların doğrusal bileşimleri, @thm:uqe-periodic-dense ispatındaki gibi, $C(X_\zeta)$'da yoğundur. Demek ki her $f \in C(X_\zeta)$ için ortalamalar bir sabite düzgün yakınsar. @thm:erg-unique-uniform teoreminin karşıt iddiası gereğince $\sigma$ tek türlü ergodiktir. $A_N 1_{[u]} \to p_u$'yu integralleriz ve $\mu([u]) = p_u$ elde ederiz. Bu, 2'yi ve 3'ü ispatlar.
:::

$l$ uzunluğundaki kelimeler için $\zeta_l$'nin $Q_l$ matrisini aynı biçimde kullanırız.

::: example ex:uqe-thue-morse (Thue-Morse dizisindeki kelimeler)
$\zeta(0) = 01$ ve $\zeta(1) = 10$ olsun. $Q$'nun bütün elemanları $1$'dir, dolayısıyla $\zeta$ ilkeldir ve her iki harfin sıklığı $\frac12$'dir. $l = 2$ için $00, 01, 10, 11$'in sıraları $(01, 10)$, $(01, 11)$, $(10, 00)$ ve $(10, 01)$'dir. Perron kökü $2$'dir. $Q_2 p = 2p$ denklemi $2p_{00} = p_{10}$, $2p_{11} = p_{01}$, $2p_{01} = p_{00} + p_{01} + p_{11}$ ve $2p_{10} = p_{00} + p_{10} + p_{11}$ der. Toplamı $1$ olan çözüm $p_{00} = p_{11} = \frac16$ ve $p_{01} = p_{10} = \frac13$'tür. $000$ ve $111$ kelimeleri bulunmaz, çünkü bir $01$ ya da $10$ bloğunun iki harfi farklıdır. Demek ki $001$'in sıklığı $p_{00} = \frac16$'dır; $100$, $110$ ve $011$'inki de öyledir. O zaman $010$'ın sıklığı $p_{01} - p_{011} = \frac16$'dır, $101$'inki de öyledir. $3$ uzunluğundaki bütün kelimeler bunlardır.
:::

::: example ex:uqe-fibonacci (Fibonacci kelimeleri)
$\zeta(a) = ab$ ve $\zeta(b) = a$ olsun. $\zeta^n(a)$ kelimeleri $a, ab, aba, abaab, \dots$, uzunlukları da [[fibonacci-sequence|Fibonacci sayıları]]dır. $Q$ matrisinin satırları $(1, 1)$ ve $(1, 0)$'dır ve $Q^2$ pozitiftir. Perron kökü, özvektörü $(r, 1)$ olan $r = \frac{1 + \sqrt5}{2}$'dir. Demek ki $a$'nın sıklığı $\frac{r}{r + 1} = \frac1r = 0.6180\ldots$'dır. @fig:uqe-perron, harf sayımlarının vektörlerinin bu yöne nasıl döndüğünü gösterir.
:::

::: figure fig:uqe-perron {fig=n16-uqe-perron width=0.95}
Fibonacci yerine koyması için $\zeta^n(a)$ ve $\zeta^n(b)$ içindeki $a$ ve $b$ sayımları. Sol: $n \le 6$ için vektörler ve Perron vektörünün doğrusu. Sağ: $n \le 12$ için $a$'nın oranı, her iki başlangıç harfi için de, $\frac1r$'ye iki yandan yakınsar.
:::

::: check chk:uqe-substitutions
1. $0 \to 01$, $1 \to 1$ yerine koyması ilkel midir? Bütün sonlu kelimeleri, bir $\zeta^n(a)$ içinde bulunan kelimeler arasında olan iki yönlü diziler hangileridir?
2. Fibonacci yerine koymasının sisteminde her $b$'nin komşuları $a$ ve $a$'dır. Buradan $\mu([ab])$, $\mu([ba])$ ve $\mu([aa])$'yı bulun.
3. Thue-Morse sisteminde $\mu([0110])$ nedir? $\mu([011]) = \frac16$ olduğunu kullanın.
:::
