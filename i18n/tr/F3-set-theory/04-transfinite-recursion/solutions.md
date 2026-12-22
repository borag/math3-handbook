---
title: Çözümler
source: content/F3-set-theory/04-transfinite-recursion/solutions.md
source_hash: "b3368e99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tfr-induction
1. $W_a = \emptyset$ yalnızca $a = 0$ için olur, bu da en küçük elemandır. $W_a = \omega$ yalnızca $a = \omega$ için olur, bu da en büyük elemandır.
2. Her $\beta < \alpha$ için $F(\beta) = \beta$ olsun. O zaman $F(\alpha) = \bigcup \{\beta + 1 : \beta < \alpha\}$ olur. $\beta < \alpha$ olan her $\beta + 1$, $\alpha$'nın bir alt kümesidir, çünkü $\beta \in \alpha$ ve $\beta \subseteq \alpha$. Her $\beta \in \alpha$, $\beta + 1$ içindedir. Bu yüzden birleşim $\alpha$'dır ve @thm:tfr-induction her $\alpha$ için $F(\alpha) = \alpha$ sonucunu verir.
3. İspat, $S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$ kümesini kurar. Karşı örnekler bir küme oluşturmayabilir ve bir sınıfın, ispatın @prop:wo-sup içinden alabileceği bir en küçük elemanı yoktur, çünkü o önerme kümeler hakkındadır.
:::

::: answer chk:tfr-well-founded
1. Birincisi iyi temelli değildir: her $x$'in öncülü $x + 1$'dir, bu yüzden $\omega$'nın minimal elemanı yoktur. İkincisi iyi temellidir: $x$'in öncülü $x - 1$'dir ve boş olmayan bir kümede en küçük sayı minimaldir.
2. $\operatorname{rk}(0) = 0$, $\operatorname{rk}(1) = \operatorname{rk}(2) = 1$ ve $\operatorname{rk}(3) = 2$.
3. $x$'in $\in$ altındaki öncülleri, $y \in x$ olan $y \in A$ elemanlarıdır. $A$ geçişken olduğundan her $y \in x$, $A$ içindedir. Bu yüzden $\operatorname{pred}_\in(x) = x \cap A = x$.
:::

::: answer chk:tfr-recursion
1. $F(\alpha) = \bigcup \{F(\beta) : \beta < \alpha\}$. Tümevarımla her $\alpha$ için $F(\alpha) = \emptyset$ olur: boş kümelerden oluşan bir kümenin birleşimi boştur.
2. $F(0) = \{\operatorname{ran} \emptyset\} = \{\emptyset\}$. $F(1) = \{\{F(0)\}\} = \{\{\{\emptyset\}\}\}$. $F(2) = \{\{F(0), F(1)\}\} = \{\{\{\emptyset\}, \{\{\{\emptyset\}\}\}\}\}$.
3. Değiştirme, $\alpha$ kümesi üzerinde $\beta \mapsto (\beta, G(g_\beta))$ sınıf fonksiyonuna uygulanır. Yaklaşımlar, her ordinal için bir elemanı olan bir sınıf oluşturur, bu yüzden @thm:wo-burali-forti gereğince bir küme olamayacak kadar çoktur.
:::

::: answer chk:tfr-three-cases
1. @prop:tfr-induction-three ile. $F(0) = 0$. $F(\alpha) = \alpha$ ise $F(\alpha + 1) = \alpha + 1$. Her $\beta < \lambda$ için $F(\beta) = \beta$ ise $F(\lambda) = \sup_{\beta < \lambda} \beta = \lambda$ olur, bu da @prop:wo-three-kinds içindeki madde 2'den gelir.
2. Her doğal $n$ için $2 + n = n + 2$ olduğundan $2 + \omega = \sup_n (n + 2) = \omega$. Ayrıca $\omega + 2 = (\omega + 1) + 1$ ve bu, $\omega$'nın üstündedir. Eşit değillerdir.
3. $g$'nin tanım kümesi $1 = 0 + 1$'dir, bu yüzden $G(g) = G_1(g(0)) = G_1(5)$.
:::

::: answer chk:tfr-normal
1. Hayır: $\omega$ noktasında $\sup_n (n + 2) = \omega \ne \omega + 2$. İkinci dönüşüm de normal değildir: kesin artandır ama $f(\omega) = \omega + 1$ iken $\sup_n f(n) = \omega$.
2. $f^0(1) = 1$, $f(1) = \omega + 1$, $f^2(1) = \omega \cdot 2 + 1$ ve $f^3(1) = \omega \cdot 3 + 1$. Supremum $\omega^2$'dir, $0$'ın yinelemelerindeki ile aynıdır.
3. En büyük elemanı olmayan bir ordinaller kümesinin supremumu o kümede değildir ve $\delta + 1$ biçiminde bir ardıl da değildir. Aksi hâlde $\delta$ bir yinelemenin altında kalırdı ve o yineleme $\ge \delta + 1$, yani supremumun kendisi olurdu. Supremum $0$ da değildir, çünkü yinelemelerin hepsi $0$ değildir.
:::

::: answer chk:tfr-mostowski
1. Evet: $\emptyset$, $\{a\}$ ve $\{a, b\}$ öncül kümeleri farklıdır. Çöküş $\pi(a) = 0$, $\pi(b) = 1$ ve $\pi(c) = 2$'dir.
2. $\pi(a) = \emptyset$, $\pi(b) = \{\emptyset\}$, $\pi(c) = \{\{\emptyset\}\}$ ve $\pi(d) = \{\emptyset\}$. Birebir değildir, çünkü $b$ ve $d$'nin ikisinin de öncül kümesi $\{a\}$'dır.
3. $\pi(x)$'in bir elemanı, bir $y \mathrel{R} x$ için $\pi(y)$'dir ve $\pi(y)$ görüntüdedir. Bu, genişlemeliliği kullanmaz.
:::

::: answer chk:tfr-lean
1. Bu `∀ y, r y x → β` ifadesidir: `y` ile `y`'nin `x`'in öncülü olduğuna dair bir ispatı alıp bir değer veren bir fonksiyon. $F \restriction \operatorname{pred}_R(x)$ yerine geçer.
2. Üçüncü durum, yani bir limit `o` için olan durum. Supremum, `o`'nun altındaki ordinallerin oluşturduğu `Set.Iio o` kümesi üzerindendir.
3. Bu $f^n(a)$'dır, yani `f`'nin `a`'ya $n$ kez uygulanmasının sonucu. `f a = a` ise bütün yinelemeler `a`'dır, bu yüzden `Ordinal.nfp f a = a`.
:::

## Alıştırmalar

::: solution exr:tfr-induction-facts
1. @prop:tfr-induction-three kullanırız. $F(0) = \emptyset = 0$. $F(\alpha) = \alpha$ ise $F(\alpha + 1) = \alpha \cup \{\alpha\} = \alpha + 1$. Her $\beta < \lambda$ için $F(\beta) = \beta$ ise $F(\lambda) = \bigcup_{\beta < \lambda} \beta = \sup \lambda = \lambda$ olur, bu da @prop:wo-three-kinds içindeki madde 2'den gelir.
2. $g(3) = 4$, $g(\omega) = \omega$ ve $g(\omega + 2) = g(\omega + 1) + 1 = (\omega + 1) + 1 = \omega + 2$. $\alpha < \omega$ için $\omega$ üzerinde tümevarım $g(n) = n + 1$ verir. $\alpha \ge \omega$ için $\varphi(\alpha)$ şunu söylesin: $\alpha \ge \omega$ ise $g(\alpha) = \alpha$. Bu, $0$ için geçerlidir, çünkü $0 < \omega$. Bir $\lambda$ limitinde kurala göre $g(\lambda) = \lambda$. $\alpha + 1 \ge \omega$ iken $\alpha$ da $\ge \omega$'dır, çünkü $\alpha + 1$ bir doğal sayı değildir. Bu yüzden $g(\alpha + 1) = g(\alpha) + 1 = \alpha + 1$.
:::

::: solution exr:tfr-ranks-small
1. Rank $0$: $1$. Rank $1$: $2, 3, 5, 7, 11$. Rank $2$: $4, 6, 9, 10$. Rank $3$: $8, 12$.
2. $12, 6, 3, 1$ ya da $12, 4, 2, 1$ ya da $12, 6, 2, 1$. Her birinin uzunluğu $3$'tür.
3. $n$'nin katlılıklarıyla birlikte sayılan asal çarpanlarının sayısına $\Omega(n)$ deyin. $n$'nin bir öz böleni $d$ için $\Omega(d) < \Omega(n)$ olur ve $n$'yi bölen her $p$ asalı için $n / p$, $\Omega(n / p) = \Omega(n) - 1$ olan bir öz bölendir. $R$ üzerinde tümevarımla $n > 1$ için $\operatorname{rk}(n) = \max\{\Omega(d) + 1\} = \Omega(n)$ olur ve $\operatorname{rk}(1) = 0 = \Omega(1)$.
:::

::: solution exr:tfr-which-well-founded
1. İyi temelli değildir: $m + 1 \mathrel{R} m$ olduğundan $\omega$'nın minimal elemanı yoktur.
2. İyi temellidir: sonlu kümelerden oluşan boş olmayan bir kümede, en az elemanlı küme minimaldir.
3. İyi temelli değildir: $x + 1 \mathrel{R} x$ olduğundan $\omega$'nın minimal elemanı yoktur.
4. İyi temellidir: tam sayılardan oluşan boş olmayan bir kümede, mutlak değeri en küçük olan eleman minimaldir.
5. @prop:tfr-epsilon-well-founded gereğince iyi temellidir.
6. İyi temellidir. Boş olmayan bir $X \subseteq A$ kümesinin minimal elemanı olmadığını varsayın. $x_0 \in X$ alın, sonra $x_1 \mathrel{R} x_0$ olan $x_1 \in X$ alın ve böyle sürdürün. Her aşamada sonlu bir kümeden sonlu sayıda seçim yapılır, bu yüzden bir seçim ilkesi gerekmez: $A$'nın sabit bir listesinde uygun ilk noktayı alın. $|A| + 1$ adımdan sonra iki nokta tekrar eder, $i < j$ için $x_i = x_j$, ve $x_j \mathrel{R} \dots \mathrel{R} x_i$ bir döngüdür.
:::

::: solution exr:tfr-which-extensional
1. Evet, bir iyi sıralama olarak (@ex:tfr-extensional-examples).
2. Evet. Öncül kümeleri $\emptyset$, $\{\emptyset\}$ ve $\{\{\emptyset\}\}$'dir. Küme geçişkendir, bu yüzden bu aynı zamanda @ex:tfr-extensional-examples içindeki madde 1'dir.
3. Evet. $\{\emptyset\}$'nin öncül kümesi boştur, çünkü $\emptyset$ kümenin içinde değildir, ve $\{\{\emptyset\}\}$'nin öncül kümesi $\{\{\emptyset\}\}$'dir. Küme geçişken değildir, yani genişlemeli bağıntılar geçişken kümelerde olmak zorunda değildir. Çöküşü $\{\emptyset\}$'yi $\emptyset$'ye ve $\{\{\emptyset\}\}$'yi $\{\emptyset\}$'ye gönderir.
4. Hayır: $2$ ve $3$'ün ikisinin de öncül kümesi $\{1\}$'dir.
5. Evet: $\emptyset$, $\{1\}$, $\{1, 2\}$ ve $\{1, 2, 4\}$ öncül kümeleri farklıdır.
:::

::: solution exr:tfr-wf-induction-proof
$X \ne A$ olduğunu varsayalım. O zaman $A \setminus X$, $A$'nın boş olmayan bir alt kümesidir ve bir $R$-minimal elemanı $m$ vardır. Minimallik gereğince her $y \mathrel{R} m$, $A \setminus X$ içinde değildir, yani $X$ içindedir. Böylece $\operatorname{pred}_R(m) \subseteq X$ olur ve hipotez $m \in X$ verir; bu bir çelişkidir.

İkinci iddia için $X = \{x \in A : F(x) = F'(x)\}$ olsun. $\operatorname{pred}_R(x) \subseteq X$ ise $F \restriction \operatorname{pred}_R(x) = F' \restriction \operatorname{pred}_R(x)$ olur, yani $F(x) = F'(x)$ ve $x \in X$. Önerme gereğince $X = A$.
:::

::: solution exr:tfr-descending
1. $\{x_n : n \in \omega\}$ kümesi boş değildir. Her $x_n$ elemanının altında $x_{n+1}$ elemanı vardır, bu yüzden kümenin minimal elemanı yoktur.
2. $x_0 \in X$ seçin. $x_n \in X$ verildiğinde o minimal değildir, bu yüzden $\{y \in X : y \mathrel{R} x_n\}$ kümesi boş değildir ve $x_{n+1}$'i bu kümeden seçeriz. Kurulum her $n$ için bir seçim yapar ve her seçim bir öncekine bağlıdır. $\omega$ üzerindeki özyineleme teoremi, $x_n$'den $x_{n+1}$'i veren bir fonksiyon ister ve ZF içinde böyle bir fonksiyon veren hiçbir şey yoktur. $A$'nın boş olmayan alt kümeleri üzerinde bir seçim fonksiyonu bunu verir, Bölüm 7'deki bağımlı seçim aksiyomu da verir.
3. @exr:tfr-which-well-founded içindeki madde 6'ya bakın: sonlu bir kümede sabit bir listeden uygun ilk noktayı alın. $R$'nin bir döngüsü varsa, döngünün noktalarından oluşan kümenin minimal elemanı yoktur.
:::

::: solution exr:tfr-iterates
1. $\alpha < \beta$ ise $g(\alpha) < g(\beta)$ ve $f(g(\alpha)) < f(g(\beta))$ olur. $\lambda$ bir limit olsun. $g$ kesin artan olduğundan $\beta < \lambda$ için $g(\beta)$ değerlerinin en büyük elemanı yoktur, bu yüzden $g(\lambda) = \sup_{\beta < \lambda} g(\beta)$ bir limittir. O zaman $f(g(\lambda)) = \sup_{\gamma < g(\lambda)} f(\gamma)$. Her $\gamma < g(\lambda)$ bir $g(\beta)$'nın altındadır, yani $f(\gamma) < f(g(\beta))$. Dolayısıyla $f(g(\lambda)) = \sup_{\beta < \lambda} f(g(\beta))$.
2. $f(\alpha) > \alpha$ ve $f$ artan olduğundan, $n$ üzerinde tümevarımla $f^{n+1}(\alpha) > f^n(\alpha)$. Kesin artan bir dizinin en büyük terimi yoktur, bu yüzden supremumu bir terim değildir. @chk:tfr-normal içindeki madde 3'te olduğu gibi, o bir limittir.
3. $1$, $\omega + 1$, $\omega \cdot 2 + 1$, $\omega \cdot 3 + 1$. Her $\omega \cdot k + 1$, $\omega \cdot k$ ile $\omega \cdot (k + 1)$ arasındadır, bu yüzden supremum $\omega^2 = \sup_n f^n(0)$'dır.
4. $h^n(0) = n$ olduğundan supremum $\omega$'dır. Ama $h(\omega) = \omega + 1 \ne \omega$. @ex:tfr-normal-examples örneğindeki gibi $h$ dönüşümü sürekli değildir.
:::

::: solution exr:tfr-hf-ranks
1. Geçişken bir $T$ kümesinde $x$'in öncülleri $x$'in elemanlarıdır (@chk:tfr-well-founded). Bu yüzden $\operatorname{rk}(x) = \max\{\operatorname{rk}(y) + 1 : y \in x\}$ özyinelemesi yalnızca $x$'i, elemanlarının elemanlarını ve böyle devam eden kümeleri kullanır. $\in$ üzerinde tümevarımla değer her $T$ içinde aynıdır.
2. $0$, $1$, $2$, $2$ ve $3$.
3. Tümevarımla: $\operatorname{rk}(0) = 0$ ve $\operatorname{rk}(n + 1) = \max\{\operatorname{rk}(k) + 1 : k \le n\} = n + 1$.
4. $n$ üzerinde tümevarımla şunu gösteririz: ancak ve ancak $\operatorname{rk}(x) \le n$ ise $x \in H_{n+1}$ olur. $n = 0$ için $H_1 = \{\emptyset\}$ ve rankı $0$ olan tek küme $\emptyset$'dir. Adım için, $x \in H_{n+2}$ demek $x \subseteq H_{n+1}$ demektir, yani $x$'in her elemanının rankı en çok $n$'dir, yani $\operatorname{rk}(x) \le n + 1$. Bu yüzden $x$'in rankı ancak ve ancak $x \in H_{n+1}$ ve $x \notin H_n$ ise $n$'dir.
:::

::: solution exr:tfr-which-normal
1. Normal değildir: kesin artandır ama $f(\omega) = \omega + 2$ iken $\sup_n f(n) = \omega$.
2. Normaldir: @prop:tfr-recursion-unique gereğince bu, @ex:tfr-ordinal-sum örneğindeki $\alpha \mapsto 5 + \alpha$ dönüşümüdür.
3. Normal değildir: kesin artandır ama her limitte $f(\lambda)$, önceki değerlerin supremumundan bir fazladır.
4. Normaldir: @chk:tfr-induction içindeki gibi her $\alpha$ için $f(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$, yani $f$ birim fonksiyondur.
:::

::: solution exr:tfr-recursion-proof
1. $g$ ve $h$, tanım kümeleri $D$ ve $E$ olan yaklaşımlar olsun. $D \cap E$ kümesi aşağı doğru kapalıdır. @prop:tfr-well-founded-induction önermesini, $D \cap E$ üzerinde iyi temelli olan $R$ bağıntısına ve $g(x) = h(x)$ olan $x$'lerin kümesine uygulayın. $g$ ve $h$, $\operatorname{pred}_R(x) \subseteq D \cap E$ üzerinde uyuşuyorsa $g(x) = G(x, g \restriction \operatorname{pred}_R(x)) = G(x, h \restriction \operatorname{pred}_R(x)) = h(x)$.
2. $x$'i içeren ve aşağı doğru kapalı olan bütün alt kümelerin kesişimi, aşağı doğru kapalıdır ve $x$'i içerir. Ona $\downarrow x$ deyin; bu, $\{x\}$ ile $y \mathrel{R} x$ için $\downarrow y$ kümelerinin birleşimidir. $X$, tanım kümesi $\downarrow x$ olan bir yaklaşımı bulunan $x \in A$ elemanlarının kümesi olsun. $\operatorname{pred}_R(x) \subseteq X$ olduğunu varsayın. Her $y \mathrel{R} x$ için $g_y$, $\downarrow y$ üzerindeki yaklaşım olsun; madde 1 gereğince bu yaklaşım tektir. Değiştirme ile $\{g_y : y \mathrel{R} x\}$ kümesi vardır. Birleşimi $h$, madde 1 gereğince bir fonksiyondur ve tanım kümesi $\bigcup_{y \mathrel{R} x} \downarrow y$ aşağı doğru kapalıdır. O zaman $g = h \cup \{(x, G(x, h \restriction \operatorname{pred}_R(x)))\}$, $\downarrow x$ üzerinde bir yaklaşımdır. Yani $x \in X$ ve $X = A$.
3. Değiştirme ile, $x \in A$ için $\downarrow x$ üzerindeki $g_x$ yaklaşımları bir küme oluşturur. Birleşimleri $F$, madde 1 gereğince tanım kümesi $A$ olan bir fonksiyondur. Her $x$ için $F$, $\operatorname{pred}_R(x)$'i içeren $\downarrow x$ üzerinde $g_x$ ile uyuşur, bu yüzden $F(x) = G(x, F \restriction \operatorname{pred}_R(x))$. Teklik @exr:tfr-wf-induction-proof alıştırmasıdır.
4. Madde 2'de $g_y$ yaklaşımlarının kümesini oluşturmak için, madde 3'te de $g_x$ kümesini oluşturmak için. Her adım, bir sınıf fonksiyonunu, $y \mapsto g_y$, bir kümeye uygular.
:::

::: solution exr:tfr-fixed-point-proof
1. Bir $n$ için $f^{n+1}(\alpha) = f^n(\alpha)$ ise sonraki bütün yinelemeler $f^n(\alpha)$'ya eşittir, yani $\beta = f^n(\alpha)$ ve bu bir sabit noktadır. Değilse yinelemeler kesin artar ve $\beta$ bir limittir (@exr:tfr-iterates). Her $\gamma < \beta$ için bir $n$ ile $\gamma < f^n(\alpha)$ olur, yani $f(\gamma) < f^{n+1}(\alpha) \le \beta$. Her $f^{n+1}(\alpha) = f(f^n(\alpha))$, $\beta$'nın altındaki bir noktadaki değerdir. Bu yüzden $\sup_{\gamma < \beta} f(\gamma) = \sup_n f^{n+1}(\alpha) = \beta$ ve süreklilik $f(\beta) = \beta$ verir.
2. $\alpha = f^0(\alpha) \le \beta$. $\delta \ge \alpha$ bir sabit nokta olsun. $n$ üzerinde tümevarımla $f^n(\alpha) \le \delta$: $f^n(\alpha) \le \delta$ ise $f$ artan olduğundan $f^{n+1}(\alpha) \le f(\delta) = \delta$. Dolayısıyla $\beta \le \delta$.
3. $S$'nin en büyük elemanı varsa $\sup S$ o elemandır, yani bir sabit noktadır. Yoksa $\mu = \sup S$ bir limittir ve $f(\mu) = \sup_{\gamma < \mu} f(\gamma)$. Her $\gamma < \mu$, bir $\delta \in S$'nin altındadır, yani $f(\gamma) < f(\delta) = \delta \le \mu$. Böylece $f(\mu) \le \mu$ ve @ex:tfr-increasing ile $f(\mu) \ge \mu$.
4. $g$'yi üç durumla tanımlayın: $g(0)$ en küçük sabit nokta olan $\sup_n f^n(0)$'dır; $g(\alpha + 1)$, $g(\alpha)$'nın üstündeki en küçük sabit noktadır, yani $\sup_n f^n(g(\alpha) + 1)$; ve $g(\lambda) = \sup_{\beta < \lambda} g(\beta)$ olup madde 3 gereğince bir sabit noktadır. O zaman $g$ normaldir. Tümevarımla $g(\alpha)$, $\alpha$'ncı sabit noktadır: her sabit nokta bir $\alpha$ için $g(\alpha)$'dır; bu $\alpha$, $g(\alpha)$ değeri o sabit noktaya eşit ya da ondan büyük olan en küçük $\alpha$'dır.
:::

::: solution exr:tfr-mostowski-proof
1. $X$, her $y \in A$ için $\pi(x) = \pi(y)$ olmasının $x = y$ olmasını gerektirdiği $x \in A$ elemanlarının kümesi olsun. $\operatorname{pred}_R(x) \subseteq X$ olduğunu varsayın ve $\pi(x) = \pi(y)$ olsun. $z \mathrel{R} x$ ise $\pi(z) \in \pi(x) = \pi(y)$, yani bir $w \mathrel{R} y$ için $\pi(z) = \pi(w)$. $z \in X$ olduğundan $z = w$, yani $z \mathrel{R} y$. Ters yönde, $w \mathrel{R} y$ ise $\pi(w) \in \pi(x)$, yani bir $z \mathrel{R} x$ için $\pi(w) = \pi(z)$ ve $z \in X$ olduğundan $z = w$. Böylece $x$ ve $y$'nin öncülleri aynıdır ve $R$ genişlemeli olduğundan $x = y$. Yani $x \in X$ ve $X = A$.
2. $\pi(y) \in \pi(x)$ ise bir $z \mathrel{R} x$ için $\pi(y) = \pi(z)$. Madde 1 gereğince $y = z$, yani $y \mathrel{R} x$.
3. $x \in A$ olsun. $\sigma(x)$'in her elemanı $T'$ içindedir, çünkü $T'$ geçişkendir, yani bir $y$ için $\sigma(y)$'dir ve o zaman $y \mathrel{R} x$. Tersine, $y \mathrel{R} x$ ise $\sigma(y) \in \sigma(x)$. Dolayısıyla $\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$. Bu, $\pi$'yi tanımlayan özyinelemedir, yani @thm:tfr-recursion-wf içindeki teklik gereğince $\sigma = \pi$ ve $T' = \sigma[A] = \pi[A] = T$.
:::

::: solution exr:tfr-collapse-omega
1. Her $n$ için $\pi(n) = n$ ve görüntü $\omega$'dır. Tümevarımla: $\pi(n) = \{\pi(m) : m < n\} = \{m : m < n\} = n$.
2. Madde 1'deki gibi tümevarımla, $n \ge 1$ için $\pi(n) = n - 1$. O zaman $\pi(0) = \{\pi(n) : n \ge 1\} = \omega$. Görüntü $\omega \cup \{\omega\} = \omega + 1$'dir.
3. Madde 1 gereğince $\pi(0, k) = k$. O zaman $\pi(1, 0) = \{\pi(0, k) : k \in \omega\} = \omega$ ve $n$ üzerinde tümevarımla $\pi(1, n) = \omega + n$, yani $\pi(1, 3) = \omega + 3$. Son olarak $\pi(2, 0) = \omega \cup \{\omega + n : n \in \omega\} = \omega \cdot 2$, bu da $\omega$'nın üstündeki en küçük limittir.
:::

::: solution exr:tfr-hartogs
1. $Y \subseteq X$ üzerindeki bir $<$ iyi sıralaması, $Y \times Y \subseteq X \times X$'in bir alt kümesidir. Yani $(Y, <) \in \mathcal{P}(X) \times \mathcal{P}(X \times X)$ ve “$<$, $Y$ üzerinde bir iyi sıralamadır” formülüyle ayırma $W(X)$'i verir.
2. $(Y, <)$'nin sıra tipi, çöküşünün görüntüsüdür ve @thm:tfr-mostowski bunu $(Y, <)$'den bir formülle tanımlar. Yani bu, $W(X)$ üzerinde bir sınıf fonksiyonudur ve değiştirme, değerlerinin kümesi $h(X)$'i verir.
3. $(Y, <) \in W(X)$'in sıra tipi $\alpha$ ise çöküşün tersi $\alpha$'dan $Y$ üzerine bir birebir örten fonksiyondur, yani bir $\alpha \to X$ birebir fonksiyonudur. Tersine, birebir bir $f : \alpha \to X$ fonksiyonu $\alpha$'nın sıralamasını görüntüsünün bir iyi sıralamasına taşır ve sıra tipi $\alpha$ olur. $\beta < \alpha$ ve $\alpha \in h(X)$ ise $f \restriction \beta$, $\beta \in h(X)$ olduğunu gösterir. Yani $h(X)$ ordinallerden oluşan geçişken bir kümedir ve @prop:wo-sup gereğince bir ordinaldir. Birebir bir $h(X) \to X$ fonksiyonu olsaydı $h(X) \in h(X)$ olurdu ve hiçbir ordinal bunu sağlamaz.
4. $X$ bir küme olsun. Birebir bir $h(X) \to X$ fonksiyonu yoktur, bu yüzden hipotez gereğince birebir bir $f : X \to h(X)$ fonksiyonu vardır. O zaman $x \prec y \iff f(x) < f(y)$, $X$ üzerinde bir iyi sıralamadır, çünkü $f[X]$ ordinallerden oluşan bir kümedir.
5. Hartogs, seçim aksiyomu olmayan Zermelo aksiyom sisteminde çalıştı. Her küme için, ona birebir olarak gönderilemeyen iyi sıralı bir küme verdi. Yani herhangi iki kümenin karşılaştırılabilirliği iyi sıralama teoremini, onunla birlikte seçim aksiyomunu gerektirir. Kanamori [@kanamori2012], Hessenberg'in Hartogs'a iyi sıralamaları son dilimler sistemleriyle nasıl ifade edeceğini anlattığını bildirir; bu, 1915'te henüz tanımlanmamış olan von Neumann ordinallerinden kaçınır. Bölüm 6, başlangıç ordinallerini kurmak için $h(X)$'i kullanır.
:::

::: solution exr:tfr-cantor-derived
1. $P' = \{0\}$, çünkü $0$ çevresindeki her aralık $1/n$ noktalarını içerir ve her $1/n$'in çevresinde $P$'nin başka noktası olmayan bir aralık vardır. $P'' = \emptyset$, çünkü tek bir noktanın yığılma noktası yoktur. İkinci küme için, $m$ ve $n$ sınırlı iken $1/m + 1/n$ noktalarından oluşan bir dizi sonlu sayıda değer alır. Aksi hâlde $m$ ile $n$'den biri bir alt dizi boyunca büyür ve limit bir $1/k$ ya da $0$ olur. Her $1/k = 1/(2k) + 1/(2k)$, $P$ içindedir, yani $P$ kapalıdır ve $P' = \{0\} \cup \{1/k : k \ge 1\}$. O zaman $P'' = \{0\}$ ve $P''' = \emptyset$.
2. Bir türev küme her zaman kapalıdır ve kapalı kümelerin kesişimi kapalıdır. Bu yüzden tümevarımla her $P^{(\alpha)}$ kapalıdır. Kapalı bir $Q$ kümesinin türev kümesi $Q$'nun alt kümesidir, yani $P^{(\alpha + 1)} \subseteq P^{(\alpha)}$. $\beta$ üzerinde tümevarımla, $\alpha \le \beta$ için $P^{(\beta)} \subseteq P^{(\alpha)}$: ardıl adımı son gözlemi kullanır ve bir $\beta$ limitinde $P^{(\beta)}$, terimleri arasında $P^{(\alpha)}$'yı içeren bir kesişimdir.
3. $\beta \ge \alpha$ üzerinde tümevarımla. $P^{(\beta)} = P^{(\alpha)}$ ise $P^{(\beta + 1)} = (P^{(\alpha)})' = P^{(\alpha)}$. $\lambda > \alpha$ limitinde, $\alpha \le \beta < \lambda$ olan $P^{(\beta)}$ kümelerinin hepsi $P^{(\alpha)}$'ya eşittir ve öncekiler madde 2 gereğince onu içerir. Bu yüzden kesişim $P^{(\alpha)}$'dır.
4. Uçları rasyonel olan açık aralıkların $I_0, I_1, \dots$ listesini sabitleyin. $P^{(\alpha + 1)} \ne P^{(\alpha)}$ olsun. $P^{(\alpha + 1)} \subseteq P^{(\alpha)}$ olduğundan $P^{(\alpha)}$'nın kendi yığılma noktası olmayan bir $x$ noktası vardır ve bir $I_k$ aralığı için $I_k \cap P^{(\alpha)} = \{x\}$ olur. $\alpha$'yı bu özellikteki en küçük $k$'ya gönderin. $\alpha < \beta$ ikisi de aynı $k$'ya gidiyorsa $I_k \cap P^{(\beta)} \subseteq I_k \cap P^{(\alpha)} = \{x\}$, yani $x \in P^{(\beta)} \subseteq P^{(\alpha + 1)}$ olur; bu bir çelişkidir. Dolayısıyla $P^{(\alpha + 1)} \ne P^{(\alpha)}$ olan $\alpha$'lar sayılabilir bir küme oluşturur. Madde 3 gereğince bunlar ordinallerin bir başlangıç dilimini, yani sayılabilir bir $\alpha^*$ ordinalini oluşturur ve $P^{(\alpha^* + 1)} = P^{(\alpha^*)}$.
5. Cantor, türev kümeleri $P^{(n)}$ 1872'de trigonometrik seriler üzerine makalesinde tanımladı [@cantor1872]. Hepsinin ötesine geçmek için doğal sayıların ötesinde indekslere ihtiyaç duydu ve makale dizisinin beşinci kısmı [@cantor1883] sonlu ötesi sayıları ortaya koydu. Aynı makale, $P' = P$ olan mükemmel kümeleri adlandırır ve kapalı bir kümenin, bir mükemmel küme ile sayılabilir bir kümenin birleşimi olduğu teoreminin ilk biçimini ifade eder. Madde 4 bu teoremin özüdür: $P^{(\alpha^*)}$ mükemmeldir ve yol boyunca çıkarılan noktalar sayılabilir bir küme oluşturur.
:::

::: solution exr:tfr-collapse-compute
1. Ranklar $a: 0$, $b: 1$, $c: 2$, $d: 2$, $e: 3$ ve $f: 4$'tür. $\emptyset$, $\{a\}$, $\{b\}$, $\{a, b\}$, $\{a, c\}$ ve $\{d, e\}$ öncül kümeleri farklıdır, yani $R$ genişlemelidir.
2. $\pi(a) = \emptyset$, kodu $0$; $\pi(b) = \{\emptyset\}$, kodu $1$; $\pi(c) = \{\{\emptyset\}\}$, kodu $2$; $\pi(d) = \{\emptyset, \{\emptyset\}\}$, kodu $3$; $\pi(e) = \{\emptyset, \{\{\emptyset\}\}\}$, kodu $2^0 + 2^2 = 5$; $\pi(f) = \{\pi(d), \pi(e)\}$, kodu $2^3 + 2^5 = 40$.
3. Hayır: $g$'nin öncül kümesi $\{a\}$'dır, $b$'nin öncül kümesiyle aynıdır. $g$ noktası $b$'nin kodu olan $1$ kodunu alır, yani çöküş birebir değildir.
:::
