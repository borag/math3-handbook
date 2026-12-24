---
title: Çözümler
source: content/F9-forcing/05-forcing-theorem/solutions.md
source_hash: "5ebbe6d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fnam-opening
1. İçteki $\{(\emptyset, a)\}$ adının değeri $G_a$ için $1$, $G_b$ için $0$'dır. Bu yüzden değerler $\{1\}$ ve $\{0\} = 1$ olur.
2. $\{(\{(\emptyset, \mathbb{1})\}, a)\}$.
3. Bir koşul için $2$ ad vardır, bunlar $\emptyset$ ve $\{(\emptyset, \mathbb{1})\}$ adlarıdır; $n$ koşul için ise $2^n$ ad vardır.
:::

::: answer chk:fnam-names
1. $\check{3} = \{(\check{0}, \mathbb{1}), (\check{1}, \mathbb{1}), (\check{2}, \mathbb{1})\}$. Düzeyi $3$'tür.
2. $\dot{G} = \{(\check{\mathbb{1}}, \mathbb{1}), (\check{a}, a), (\check{b}, b)\}$. $G_a$ için ilk iki girdi sayılır ve değer $\{\mathbb{1}, a\} = G_a$ olur.
3. $\{(\check{n}, \{(n, 0)\}) : n \in \omega\}$. $g$ her $n$'de tanımlı olduğundan ya $\{(n, 0)\}$ ya da $\{(n, 1)\}$ koşulu $G$'dedir.
4. Madde 2'de, çünkü $\sigma \in \operatorname{dom}(\tau)$ adı $M$'de olmalıdır; madde 3'te, çünkü $\alpha \le \operatorname{rank}(\tau) \in M$ bilgisinden $\alpha \in M$ çıkmalıdır.
:::

::: answer chk:fnam-forcing
1. $\check{1} \in \dot{c}$ önermesini ve “$\dot{c}$ en az iki elemanlıdır” önermesini zorlar. $\check{2} \in \dot{c}$ önermesine karar vermez. $\dot{c} = \check{\omega}$ önermesine karar verir, çünkü değillemesini zorlar: $c$, $M$'de değildir, $\omega$ ise $M$'dedir.
2. Yalnız $b$, $\tau = \check{0}$ önermesini zorlar ve yalnız $a$, $\tau = \check{1}$ önermesini zorlar. $\mathbb{1}$ koşulu ikisinden hiçbirini zorlamaz.
3. Ortak bir genişletme $r$, @lem:fnam-forces-rules içindeki madde 1 gereğince $\varphi$ ve $\neg \varphi$ önermelerini zorlardı. Bu, madde 2 ile çelişir.
:::

::: answer chk:fnam-star
1. $\sigma = \{(\emptyset, a)\}$ ve $\tau = \{(\emptyset, b)\}$ olsun. Yalnız $q = a$, $q \Vdash^* \emptyset \in \sigma$ bağıntısını sağlar ve yalnız $q = b$, $q \Vdash^* \emptyset \in \tau$ bağıntısını sağlar. Her $p$'nin altında $a$ ya da $b$ vardır ve orada ikisi uyuşmaz. Bu yüzden hiçbir $p$ eşitliği sağlamaz ve bütün $p$'ler eşitliğin değillemesini sağlar.
2. Tümce 1'deki iki eleman olma önermesi $\sigma = \sigma$ için aynıdır. $(\sigma, r) \in \tau$ ve $p \le r$ olsun. Her $q \le p$ için $q \le r$ ve $q \Vdash^* \sigma = \sigma$ sağlanır. Bu yüzden tümce 2'deki küme bütün $q \le p$ koşullarını içerir.
3. $p \Vdash^* \neg \neg \varphi$, hiçbir $q \le p$ için $q \Vdash^* \neg \varphi$ sağlanmadığını söyler. @lem:fnam-star-rules içindeki madde 3 gereğince bu, $p \Vdash^* \varphi$ verir. Tersine, $p \Vdash^* \varphi$ ise her $q \le p$ koşulu $\varphi$'yi sağlar ve madde 4 gereğince $\neg \varphi$'yi sağlamaz.
:::

::: answer chk:fnam-theorem
1. Küme $D = \{p : p \Vdash^* \varphi \text{ ya da } p \Vdash^* \neg \varphi\}$ kümesidir. Ona $\varphi$, $M[G]$'de yanlış olduğunda ihtiyaç duyarız. O zaman $G$'nin hiçbir elemanı $\varphi$'yi sağlamaz ve $G$, $D$ ile kesiştiğinden bir elemanı $\neg \varphi$'yi sağlar.
2. $\{(\emptyset, a)\}$ adının $\{\mathbb{1}\}$ filtresi için değeri $\emptyset$'dir. Bu yüzden “$\{(\emptyset, a)\} = \check{0}$” değerler için doğrudur ve $\mathbb{1}$ onu zorlamaz, çünkü $a$ değillemesini zorlar.
3. İkinci yarısı: $q \Vdash^* \neg \varphi(\bar{\tau})$ olan $q$ koşulunu içeren bir jenerik filtreye ihtiyacımız vardır.
4. Evet. $p$ ve $q$'nun ortak bir genişletmesi $r$, $\varphi$ ve $\varphi \to \psi$ önermelerini zorlar, bu yüzden $\psi$'yi de zorlar.
:::

::: answer chk:fnam-zfc
1. Hiçbir koşul $\emptyset \ne \emptyset$ önermesini zorlamaz, bu yüzden $\emptyset$ içeren bir girdi yoktur. $a$ koşulu $\check{1} \in \tau \wedge \check{1} \ne \emptyset$ önermesini zorlar. $b$ ve $\mathbb{1}$ koşulları zorlamaz, çünkü $\tau_{G_b} = \{\emptyset\}$ olur. Bu yüzden $\nu = \{(\check{1}, a)\}$ olur.
2. Genel olarak bu adlar $M$'de bir küme oluşturmaz. $\{\mathbb{1}, a, b\}$ ve $\tau = \check{1}$ alın. Her $\mu$ adı için $\{(\emptyset, \mathbb{1}), (\{(\mu, b)\}, a)\}$ adının değeri her iki filtre için $\{\emptyset\}$'dir.
3. Sonunda. $S$'deki $\pi'$ adı $y$ için değil, $p$ koşulu için seçildi. Bu özelliği yalnız $y$ kümesi taşıdığından $\pi'_G = y$ olur.
4. Seçim için olan sonuncusu dışında bütün adımlar. Bu yüzden $M[G]$, ZF'nin sayılabilir geçişken bir modelidir.
:::

::: answer chk:fnam-working
1. $\{(\check{0}, q_0), (\check{0}, q_1), (\check{1}, q_1)\}$; burada $q_0 = \{(0, 1)\}$ ve $q_1 = \{(0, 0)\}$. İlk girdi $\check{1}$ adından, diğerleri $\check{2}$ adından gelir.
2. Değer $\emptyset$'dir, çünkü $\pi$'nin bir girdisindeki her koşul $A$'nın bir elemanının altındadır.
3. Antizincirler $\emptyset$, $\{\mathbb{1}\}$, $\{a\}$, $\{b\}$ ve $\{a, b\}$ kümeleridir. Bu yüzden beş güzel ad vardır.
4. Hayır, çünkü iki koşul bağdaşır. $\{(\check{0}, \{(0, 1)\}), (\check{0}, \{(0, 0), (1, 1)\})\}$ adı güzeldir. Her jenerik filtre için aynı değeri alır: $g(0) = 1$ ya da $g(1) = 1$ ise $\{0\}$, değilse $\emptyset$.
:::

::: answer chk:fnam-metatheory
1. Bu varsayım gerekli değildir. @thm:fnam-consistency gereğince ZFC'nin tutarlı olması yeterlidir; bu olmazsa ZFC her şeyi ispatlar. İspat, aksiyomların sonlu listelerinin modellerini kullanır ve ZFC bu modellerin var olduğunu ispatlar.
2. “$x$ sonludur” önermesi $x \in M$ için aynıdır: bir $n$ sayısıyla birebir örten bir fonksiyon, sonlu bir ikililer kümesidir, bu yüzden $M[G]$'de ise $M$'dedir. “$x$, $\omega$'nın bütün alt kümelerinin kümesidir” önermesi, yeni bir alt küme varsa, $M$'de doğru ve $M[G]$'de yanlış olabilir.
3. $\lVert \check{0} \in \dot{c} \rVert = \{p : p(0) = 1\}$; bu, $(0, 1)$ ikilisini içeren koşulların kümesidir. Tümleyeni $\{p : p(0) = 0\}$ kümesidir. Tanım kümesinde $0$ olmayan koşullar iki kümenin hiçbirinde değildir.
4. $\emptyset$ değildir, çünkü öyle olsaydı $\mathbb{1} \Vdash \neg \varphi$ olurdu. $\mathbb{P}$ değildir, çünkü $\mathbb{1}$'i içermez. Bu yüzden $\mathbb{B}$'nin $0$ ile $1$ arasında bir elemanıdır.
:::

::: answer chk:fnam-computing
1. Değer $\{1, 2\}$'dir. $1$ ve $2$'nin kodları $1$ ve $3$'tür, bu yüzden kod $2^1 + 2^3 = 10$ olur.
2. Yalnız $a_1$. $a_1$'i içeren filtre için değer $\{0\} = 1$, $a_2$ için $\emptyset$, $b$ için $\{1\}$ olur.
3. Tümceler yalnızca verilen bir koşullar kümesinin $p$'nin altında yoğun olup olmadığını sorar. Program bunu böyle her küme için doğrudan kontrol eder.
:::

## Alıştırmalar

::: solution exr:fnam-level-three
Düzeyler $1$, $2$ ve $3$'tür.

*$G_a$ için.* $\sigma_{G_a} = \emptyset = 0$. $\rho$'da her iki girdi sayılır ve her ikisi $0$ elemanını verir, bu yüzden $\rho_{G_a} = \{0\} = 1$ olur. $\tau$'da $\mathbb{1}$ ve $a$ içeren girdiler sayılır, bu yüzden $\tau_{G_a} = \{1, 0\} = 2$ olur.

*$G_b$ için.* $\sigma_{G_b} = \{\emptyset\} = 1$. $\rho$'da yalnız $\mathbb{1}$ içeren girdi sayılır, bu yüzden $\rho_{G_b} = \{1\}$ olur. $\tau$'da $\mathbb{1}$ ve $b$ içeren girdiler sayılır, bu yüzden $\tau_{G_b} = \{\{1\}, 1\}$ olur.
:::

::: solution exr:fnam-check-two
$\check{0} = \emptyset$ ve $\check{1} = \{(\emptyset, \mathbb{1})\}$ olduğundan şunu elde ederiz:
$$ \check{2} = \{(\emptyset, \mathbb{1}), (\{(\emptyset, \mathbb{1})\}, \mathbb{1})\} . $$
$\mathbb{1}$ koşulu üç kez geçer.
:::

::: solution exr:fnam-other-name
$\{(\emptyset, \mathbb{1}), (\emptyset, p)\}$ adının değeri $\{0\}$'dır, çünkü ilk girdi her zaman sayılır. Bu ad $\check{1}$ değildir, çünkü iki girdisi vardır. $\{\mathbb{1}, a, b\}$ için $\{(\emptyset, a), (\emptyset, b)\}$ adının değeri her iki jenerik filtre için $\{0\}$'dır. Jenerik olmayan $\{\mathbb{1}\}$ filtresi için değeri $\emptyset$'dir.
:::

::: solution exr:fnam-old-membership
$G$ herhangi bir jenerik filtre olsun. @lem:fnam-check gereğince $\check{x}_G = x$ ve $\check{y}_G = y$ olur. $x \in y$ ise $\check{x} \in \check{y}$ önermesi her $G$ için $M[G]$'de doğrudur. Bütün jenerik filtreler $\mathbb{1}$'i içerir, bu yüzden $\mathbb{1} \Vdash \check{x} \in \check{y}$ olur. $x \notin y$ ise $\check{x} \notin \check{y}$ önermesi her $M[G]$'de doğrudur, bu yüzden $\mathbb{1}$ onu zorlar.
:::

::: solution exr:fnam-dense-decision
$D$, $\{p : p \Vdash \varphi\}$ ile $\{p : p \Vdash \neg \varphi\}$ kümelerinin birleşimidir. @thm:fnam-definability gereğince her iki küme $M$'dedir, $D$ de öyledir. Bu teoreme yalnız burada ihtiyaç duyarız.

$D$, @lem:fnam-forces-rules içindeki madde 1 gereğince açıktır. Yoğunluk için $p \in \mathbb{P}$ olsun ve $p \in G$ olan bir jenerik $G$ filtresi alın. $\varphi$ ve $\neg \varphi$ önermelerinden biri $M[G]$'de doğrudur. @thm:fnam-truth gereğince bir $q \in G$ bu önermeyi zorlar. $p$ ve $q$'nun ortak bir genişletmesi $D$'dedir.
:::

::: solution exr:fnam-or
1. $p \in G$ ve $p \Vdash \varphi$ ise $\varphi$, $M[G]$'de doğrudur, $\varphi \vee \psi$ de öyledir. Aynısı $\psi$ için de geçerlidir.
2. $\{\mathbb{1}, a, b\}$ kümesini, $\mathbb{1}$ koşulunu ve $\tau = \{(\emptyset, a)\}$ adını alın. $\varphi$, $\tau = \check{0}$ önermesi ve $\psi$, $\tau = \check{1}$ önermesi olsun. Her jenerik filtre için bunlardan biri doğrudur, bu yüzden $\mathbb{1} \Vdash \varphi \vee \psi$ olur. Ama $\mathbb{1}$, $\varphi$'yi $G_a$ nedeniyle zorlamaz ve $\psi$'yi $G_b$ nedeniyle zorlamaz.
3. $p \Vdash \varphi \vee \psi$ olsun. @cor:fnam-rules içindeki kural 3 gereğince bir $q \le p$ ikisinden birini zorlar, bu $\varphi$ olsun. $r \le p$ olsun. O zaman $r$ ve $q$ bağdaşır ve ortak bir genişletme $\varphi$'yi zorlar. Bu yüzden $\{s \le p : s \Vdash \varphi\}$ kümesi $p$'nin altında yoğundur ve kural 1 gereğince $p \Vdash \varphi$ olur.
:::

::: solution exr:fnam-union
1. $\tau = \{(\{(\emptyset, a)\}, \mathbb{1})\}$ olsun. İspattaki ad, değeri $\{\emptyset\}$ olan $\{(\emptyset, \mathbb{1})\}$ adıdır. Ama $\tau_{G_b} = \{\emptyset\}$ ve $\bigcup \tau_{G_b} = \emptyset$ olur.
2. $p \in G$ olmak üzere $(\rho, p) \in \nu$ olsun ve tanımdaki gibi $(\sigma, r)$ ile $(\rho, s)$ alın. $G$ yukarıya doğru kapalı olduğundan $r, s \in G$ olur. Bu yüzden $\rho_G \in \sigma_G \in \tau_G$ ve $\nu_G \subseteq \bigcup \tau_G$ olur. Tersine, $y \in x \in \tau_G$ olsun. O zaman $(\sigma, r) \in \tau$ ve $r \in G$ olmak üzere $x = \sigma_G$, $(\rho, s) \in \sigma$ ve $s \in G$ olmak üzere $y = \rho_G$ olur. $p \in G$, $r$ ve $s$'nin ortak bir genişletmesi olsun. O zaman $(\rho, p) \in \nu$ ve $y \in \nu_G$ olur.

   Madde 1'deki örnekte $r = \mathbb{1}$ ve $s = a$'dır. $p = r = s$ koşulu istenseydi $\nu$ adı boş olurdu, ama $\bigcup \tau_{G_a} = \{\emptyset\}$ olur. İki koşul farklı olabilir ve bir koşul ikisinin yerine konuşmalıdır.
:::

::: solution exr:fnam-ordinals
1. Tümevarım kullanırız. $\tau_G$'nin her elemanı, $\sigma \in \operatorname{dom}(\tau)$ olmak üzere $\sigma_G$ biçimindedir. Tümevarım hipotezi gereğince $\operatorname{rank}(\sigma_G) \le \operatorname{level}(\sigma) < \alpha$ olur. $\tau_G$'nin rankı, elemanlarının ranklarından büyük olan en küçük ordinaldir, bu yüzden en çok $\alpha$'dır.
2. $\check{\alpha}$ adının düzeyi $\alpha$'dır: tanım kümesi $\{\check{\beta} : \beta < \alpha\}$ kümesidir ve tümevarımla bu adların düzeyleri $\beta < \alpha$ olur. $\beta$, $M[G]$'nin bir ordinali ve $\beta = \tau_G$ olsun. Düzey, mutlak kavramlardan özyinelemeyle tanımlanır, bu yüzden $\operatorname{level}(\tau) \in M$ olur. Madde 1 gereğince $\beta = \operatorname{rank}(\beta) \le \operatorname{level}(\tau)$ ve $\beta \in M$ olur. Bu yüzden $M[G]$'nin ordinalleri $M$'ninkilerdir. İlk cümle gereğince bunların her biri bir düzeydir ve $M^{\mathbb{P}}$'deki her adın düzeyi $M$'nin bir ordinalidir.
3. Rank mutlaktır, bu yüzden $V_\alpha^M = V_\alpha \cap M \subseteq V_\alpha \cap M[G] = V_\alpha^{M[G]}$ olur. $\alpha \le \omega$ için her iki küme $V_\alpha$'dır, çünkü her geçişken model kalıtsal sonlu kümeleri içerir. $\alpha > \omega$ için $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi, $V_{\omega + 1} \subseteq V_\alpha$ içinde yeni bir $c \subseteq \omega$ kümesi verir. Bu yüzden eşitlik, ancak ve ancak $\alpha \le \omega$ ise her kısmi sıralı küme için geçerlidir.
:::

::: solution exr:fnam-old-filter
1. @thm:fnam-extension içindeki madde 4'ü $N = M$ ile kullanın. $N$, $M \subseteq N$ ve $G \in N$ olan, ZF'nin geçişken bir modelidir, bu yüzden $M[G] \subseteq M$ olur. Teoremin 1 numaralı maddesi $M \subseteq M[G]$ verir.
2. $M[G] = M$ ise $G \in M[G] = M$ olur. Karşıtı madde 1'dir.
3. Böyle bir kısmi sıralı küme için @prop:fpos-not-in-model gereğince $G \notin M$ olur. Bu yüzden madde 2 gereğince $M[G] \ne M$ olur.
:::

::: solution exr:fnam-function
Şöyle tanımlayalım:
$$ \dot{f} = \{(\operatorname{op}(\check{x}, \check{y}), q) : q \in C,\ x \in A,\ y = f_q(x)\} . $$
Aile $M$'dedir, bu yüzden $\dot{f} \in M$ olur. $G$ filtresi maksimal $C$ antizinciriyle tek bir $q$ koşulunda kesişir (@prop:fpos-equivalent). Sayılan girdiler bu $q$'yu içerenlerdir. Bu yüzden değer $\{(x, f_q(x)) : x \in A\} = f_q$ olur.

İkinci durumda şöyle tanımlayalım:
$$ \dot{f} = \{(\operatorname{op}(\check{x}, \check{y}), q) : x \in A,\ q \in C_x,\ y = y_{x, q}\} . $$
Her $x$ için yalnız bir $q \in C_x \cap G$ vardır. Bu yüzden $\dot{f}_G$, $A$ üzerinde $x$'i bu $q$ için $y_{x, q}$'ya gönderen fonksiyondur. Değerin $M$'de olması gerekmez. $\operatorname{Fn}(\omega, 2)$, $A = \omega$ ve $C_n = \{\{(n, 0)\}, \{(n, 1)\}\}$ için, $0$ ve $1$ değerleriyle, ad $\dot{g}$ olur ve değeri olan $g$, $M$'de değildir. Birinci durumda değer her zaman $M$'dedir, çünkü bir koşul bütün fonksiyona karar verir.
:::

::: solution exr:fnam-count-nice
1. $\omega$'nın bir alt kümesi için güzel bir ad, antizincirlerin bir $(C_n)_{n \in \omega}$ dizisiyle verilir. Her antizincir $\mathbb{P}$'nin sayılabilir bir alt kümesidir. En çok $\lambda^{\aleph_0}$ sayılabilir alt küme vardır, çünkü boş olmayan her biri $\omega$'dan $\mathbb{P}$'ye bir fonksiyonun görüntü kümesidir. Bu yüzden en çok $(\lambda^{\aleph_0})^{\aleph_0} = \lambda^{\aleph_0 \cdot \aleph_0} = \lambda^{\aleph_0}$ güzel ad vardır.
2. Şimdi uzunluğu $\kappa$ olan dizilere ihtiyacımız var. Bunlardan en çok $(\lambda^{\aleph_0})^\kappa = \lambda^{\aleph_0 \cdot \kappa} = \lambda^\kappa$ tane vardır.
3. En çok $2^\lambda$ antizincir vardır, çünkü bunlar $\mathbb{P}$'nin alt kümeleridir. Bu yüzden en çok $(2^\lambda)^{\aleph_0} = 2^{\lambda \cdot \aleph_0} = 2^\lambda$ güzel ad vardır.
:::

::: solution exr:fnam-trivial-poset
1. Yalnız bir filtre vardır, o da $\{\mathbb{1}\}$'dir. Bu filtre, biricik yoğun küme olan $\{\mathbb{1}\}$ ile kesişir, bu yüzden jeneriktir. $M$'dedir ve @exr:fnam-old-filter gereğince $M[G] = M$ olur. O zaman $\mathbb{1} \Vdash \varphi(\tau)$, $\varphi(\tau_G)$'nin $M$'de doğru olduğu anlamına gelir.
2. $G = \{\mathbb{1}\}$ için $x = \tau_G$ olsun. O zaman $x \in M$ olur ve biricik jenerik filtre için $\tau_G = \check{x}_G$ olur. Bu yüzden $\mathbb{1} \Vdash \tau = \check{x}$ olur. $y \ne x$ için $\check{y}$ ve $\tau$ adlarının değerleri farklıdır.
3. $\mathbb{P}$ kümesinin tamamı bir filtredir, çünkü herhangi iki koşulun ortak bir genişletmesi vardır. $G$ jenerik olsun. O zaman $G \subseteq \mathbb{P}$ olur ve $G$ jeneriktir, bu yüzden @prop:fpos-dense-below içindeki madde 3 gereğince $G = \mathbb{P}$ olur. Bu yüzden $G \in M$ ve $M[G] = M$ olur. Yalnız bir jenerik filtre vardır. Bir önerme onun genişlemesinde doğrudur ya da orada yanlıştır ve $\mathbb{1}$ onu ya da değillemesini zorlar.
:::

::: solution exr:fnam-minimal
1. @thm:fnam-extension içindeki madde 4 gereğince $M[G] \subseteq N$ olur. $N \subseteq M[G]$ varsayımıyla $N = M[G]$ elde ederiz. $N$'de, değerler için özyinelemenin bir çözümü olduğunu ve bu çözümün mutlak olduğunu ispatlayan aksiyomlara ihtiyacımız vardır (@thm:absm-recursion). Bunlar, ZF'nin kuvvet kümesi aksiyomu dışındaki sonlu sayıda aksiyomudur.
2. $N$'de $g$, $c$'nin karakteristik fonksiyonu olsun ve $G' = \{p \in \mathbb{P} : p \subseteq g\}$ olsun. $\mathbb{P} \in M \subseteq N$ olduğundan bu küme ayırma aksiyomu gereğince $N$'dedir. @prop:fpos-generic-function içindeki madde 1 gereğince $G' = G$ olur. Bu yüzden $G \in N$ ve $M[G] \subseteq N$ olur. Dolayısıyla $M[G]$, ZF'nin $M$'yi ve $c$'yi içeren en küçük geçişken modelidir.
3. $b \subseteq \omega$ olmak üzere $b \in M$ olsun. Şu küme $M$'dedir:
$$ D_b = \{p \in \mathbb{P} : \text{öyle bir } n \text{ vardır ki } 2n \in \operatorname{dom}(p) \text{ ve } (p(2n) = 1 \iff n \notin b)\} $$
Bu küme yoğundur, çünkü her koşul en az bir $2n$ çift sayısını serbest bırakır. Bu yüzden $G$ bir $p \in D_b$ içerir ve $c_0 \ne b$ olur. Bu, her $b \in M$ için doğrudur, dolayısıyla $c_0 \notin M$ olur.
:::

::: solution exr:fnam-well-order
1. Her $x \in \tau_G$, en az bir $\xi < \alpha$ için $(\sigma_\xi)_G$'dir, bu yüzden $\xi(x)$ vardır. $\xi(x) = \xi(y)$ ise $x = (\sigma_{\xi(x)})_G = y$ olur. Bu yüzden $x \mapsto \xi(x)$, $\tau_G$'den $\alpha$'ya birebir bir dönüşümdür. $\prec$ sıralaması ordinallerin sıralamasından kopyalanmıştır, bu yüzden bir iyi sıralamadır.
2. $\dot{f} = \{(\operatorname{op}(\check{\xi}, \sigma_\xi), \mathbb{1}) : \xi < \alpha\}$, $\xi \mapsto (\sigma_\xi)_G$ fonksiyonu için ad olsun. $\psi(\xi, f, t)$, “$f(\xi) \in t$ ve $f(\zeta) \ne f(\xi)$, bütün $\zeta < \xi$ için” formülü olsun. Bu formül $M[G]$'de değerler hakkında $\xi = \xi(x)$ olduğunu söyler; burada $x = f(\xi)$'dir. Şöyle tanımlayalım:
$$ \dot{R} = \{(\operatorname{op}(\sigma_\xi, \sigma_\eta), p) : \xi < \eta < \alpha,\ p \in \mathbb{P},\ p \Vdash \psi(\check{\xi}, \dot{f}, \tau) \wedge \psi(\check{\eta}, \dot{f}, \tau)\} . $$
Bu ad @thm:fnam-definability gereğince $M$'dedir. $p \in G$ olan bir girdi sayılırsa $\xi = \xi(x)$ ve $\eta = \xi(y)$ olur; burada $x = (\sigma_\xi)_G$ ve $y = (\sigma_\eta)_G$'dir ve $x \prec y$ olur. Tersine, $x \prec y$, $\xi = \xi(x)$ ve $\eta = \xi(y)$ olsun. İki önerme $M[G]$'de doğrudur. @thm:fnam-truth gereğince bir $p \in G$ her ikisini zorlar, bu yüzden $(x, y)$ ikilisi $\dot{R}_G$'dedir.

   $\psi$'nin, $\zeta < \xi$ üzerinde bir niceleyicisi olan tek bir önerme olduğuna dikkat edin. Her $\zeta$ için ayrı ayrı $\sigma_\zeta \ne \sigma_\xi$ önermesini zorlayan koşullar isteseydik $G$'de sonsuz çoklukta koşul elde ederdik ve bunların ortak bir genişletmesinin olması gerekmez.
3. Zorlama teoremi ZF'nin modelleri için geçerlidir, çünkü ispatı $M$'de seçim kullanmaz. Bu yüzden madde 1 ve 2, $\tau_G$'nin $M[G]$'de bir iyi sıralaması olduğunu gösterir. $M[G]$'de seçim aksiyomu geçerli değilse bazı adların tanım kümelerinin $M$'de iyi sıralaması yoktur.
:::

::: solution exr:fnam-maximum-choice
$I = \emptyset$ için boş fonksiyon bir seçim fonksiyonudur, bu yüzden madde 3 için yalnızca $I \ne \emptyset$ durumu gerekir. Her $i \in I$, $\mathbb{P}$'de minimaldir, bu yüzden $q \le i$ yalnız $q = i$ için olur. $G_i = \{\mathbb{1}, i\}$ yazalım. Önce bütün adlar için şunu gösterelim:
$$ i \Vdash^* \sigma = \rho \iff \sigma_{G_i} = \rho_{G_i} , \qquad i \Vdash^* \pi \in \rho \iff \pi_{G_i} \in \rho_{G_i} . $$
$i$'nin altında yalnız $i$ vardır. Bu yüzden tümce 2, $i \Vdash^* \pi \in \rho$ bağıntısının ancak ve ancak $r \in G_i$ ve $i \Vdash^* \pi = \sigma$ olan bir $(\sigma, r) \in \rho$ girdisi varsa geçerli olduğunu söyler. $(\pi, \sigma)$ için birinci iddiayla bu, $\pi_{G_i} \in \rho_{G_i}$ demektir. Tümce 1, iki tanım kümesindeki bütün $\pi$ adları için, $\pi_{G_i} \in \sigma_{G_i}$ önermesinin ancak ve ancak $\pi_{G_i} \in \rho_{G_i}$ ise doğru olduğunu söyler. Bu, $\sigma_{G_i} = \rho_{G_i}$ demektir. Bu yüzden her iki iddia, @eq:fnam-levels içindeki gibi düzeyler üzerinde tümevarımla elde edilir.

1. @lem:fnam-star-derived içindeki madde 3 gereğince, en az bir $\nu$ adı için $q \Vdash^* \nu \in \tau$ olan $q$ koşullarının yoğun bir kümesine ihtiyacımız vardır. $I$ kümesi yoğundur. $i \in I$ için bir $x \in X_i$ vardır ve $(\check{x}, i) \in \tau$ olması $i \Vdash^* \check{x} \in \tau$ verir. Bütün $i$'ler için $x$'leri birlikte seçmemiz gerekmez: “bir ad vardır” yeterlidir.
2. $i \Vdash^* \pi \in \tau$ olduğundan $\pi_{G_i} \in \tau_{G_i} = X_i$ olur. $x = \pi_{G_i}$ olsun. O zaman $i \Vdash^* \pi = \check{x}$ olur, çünkü $\check{x}_{G_i} = x$'tir. $y \ne x$ için iddia, $i \Vdash^* \pi = \check{y}$ bağıntısının yanlış olduğunu verir.
3. Bu $\mathbb{P}$ ve $x \in y$ formülü için maksimum ilkesi, madde 2'deki gibi bir $\pi$ adı verir. $i \mapsto \pi_{G_i}$ fonksiyonu, başka bir seçim olmadan tek bir $\pi$ kümesiyle tanımlanır ve $\pi_{G_i} \in X_i$ olur. Bu yüzden boş olmayan ayrık kümelerin her ailesinin bir seçim fonksiyonu vardır. Boş olmayan kümelerin herhangi bir $(Y_i)_{i \in I}$ ailesi için ayrık $\{i\} \times Y_i$ kümelerini kullanın. Bu, seçim aksiyomudur ve temel teori ZF'dir. İlkeyi yalnızca bir formül için kullandık.
:::

::: solution exr:fnam-delta-zero
Niceleyicileri sınırlı olan bir formül $\Delta_0$'dır. Bir niceleyici, bir kümedeki ikililer üzerinde, bir ikilinin parçaları üzerinde ya da küme olarak verilen bir fonksiyonun tanım kümesi üzerinde gezinebilir. O zaman, @prop:absm-basic-notions içindeki gibi, sınırlı niceleyicilerle yazılabilir. Bunu ayrıca belirtmeden kullanırız.

1. “$T$ geçişken bir adlar kümesidir” şunu söyler: her $\tau \in T$ adının her elemanı, $\sigma \in T$ ve $p \in \mathbb{P}$ olmak üzere bir $(\sigma, p)$ ikilisidir. Bu, $T$ ve $\mathbb{P}$'ye göre $\Delta_0$'dır. $\in$ boyunca tümevarımla böyle bir $T$'nin bütün elemanları addır. $\pi, \tau \in T$ ve $T \times T$ üzerinde bir $h$ fonksiyonu için $m_h(p, \pi, \tau)$ şu formül olsun:
$$ \forall s \le p\ \exists q \le s\ \exists (\rho, r) \in \tau\ \bigl( q \le r \wedge q \in h(\pi, \rho) \bigr) . $$
Bu, $\pi = \rho$ sorusunun yerine $h$ konmuş hâliyle @def:fnam-star içindeki tümce 2'dir. Bir tablo için koşul şudur: bütün $\sigma, \tau \in T$ ve $p \in \mathbb{P}$ için $p \in h(\sigma, \tau)$ ancak ve ancak şu geçerli ise doğrudur:
$$ \forall \pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)\ \forall q \le p\ \bigl( m_h(q, \pi, \sigma) \leftrightarrow m_h(q, \pi, \tau) \bigr) , $$
ve $h(\sigma, \tau) \subseteq \mathbb{P}$ olur. Bütün niceleyiciler $\mathbb{P}$ ve $T$'nin elemanları üzerinde ve $T$'deki adların girdileri üzerinde gezinir. Bu yüzden bu bir $\Delta_0$ formülüdür. $h(\sigma, \tau) = \{p : p \Vdash^* \sigma = \tau\}$ fonksiyonu onu sağlar. $h$ ve $h'$ onu sağlıyorsa, düzeylerin maksimumu üzerinde tümevarımla eşittirler. Sağ taraf $h$'nin yalnızca maksimumu daha küçük olan ikililerdeki değerlerini sorar (@eq:fnam-levels).

2. Bir formülün kodu bir sıralı çoklu olsun. Kod, $x = y$ için $(0, x, y)$, $x \in y$ için $(1, x, y)$, değilleme için $(2, c)$ ve tümel evetleme için $(3, c, d)$ olur. Kodu $c$ olan formülle kurulan $\forall x \in y$ için ise kod $(4, x, y, c)$ olur; burada $x \ne y$ alınır. Değişkenler doğal sayılardır. $C$, her kodla birlikte onun içindeki kodları da içeren bir kodlar kümesi olsun. $v$, geçen değişkenlerin kümesi olsun. $A$, $v$'den $T$'ye fonksiyonların boş olmayan bir kümesi olsun. $s \in A$, $x \in v$ ve $\sigma \in T$ için $s[x \mapsto \sigma]$, $x$'te $\sigma$ değerini ve başka yerlerde $s$'nin değerlerini alan fonksiyon olsun. $A$'nın bütün bu fonksiyonları içermesini isteriz. Bütün bu koşullar $\Delta_0$'dır. Formüller için bir tablo, $C \times A$ üzerinde, değerleri $\mathbb{P}$'nin alt kümeleri olan ve bütün $s \in A$ ve $p \in \mathbb{P}$ için şunları sağlayan bir $k$ fonksiyonudur:

   - $k((0, x, y), s) = h(s(x), s(y))$;
   - $p \in k((1, x, y), s)$ ancak ve ancak $m_h(p, s(x), s(y))$ ise;
   - $p \in k((2, c), s)$ ancak ve ancak hiçbir $q \le p$, $k(c, s)$'de değilse;
   - $k((3, c, d), s) = k(c, s) \cap k(d, s)$;
   - $p \in k((4, x, y, c), s)$ ancak ve ancak her $(\sigma, r) \in s(y)$ girdisi ve $q \le p$ ve $q \le r$ olan her $q$ için $q \in k(c, s[x \mapsto \sigma])$ ise.

   Son tümcede $\sigma \in T$ olur, çünkü $T$ geçişkendir. Bu yüzden $s[x \mapsto \sigma] \in A$ olur. Bu da $k$, $h$, $C$, $v$, $A$, $T$, $\mathbb{P}$ üzerinde bir $\Delta_0$ koşuludur. Kodlar üzerinde tümevarımla böyle yalnız bir $k$ vardır. Daha büyük bir $T$ ya da $A$, aynı tümevarımlarla, ortak argümanlarda aynı değerleri verir.

3. $\Theta$ şu $\Delta_0$ koşullarının tümel evetlemesi olsun: $T$ geçişken bir adlar kümesidir, $h$, $T$ için bir tablodur ve $C, v, A, k$, $c \in C$ olmak üzere madde 2'deki gibidir. $\Theta$ ayrıca $t \in A$ olduğunu, $t(x) = s(x)$ eşitliğinin $x \in v \cap \operatorname{dom}(s)$ için geçerli olduğunu ve $t(x) = \emptyset$ eşitliğinin diğer bütün $x \in v$ için geçerli olduğunu söylesin. ZFC, bütün $c$ ve $s$ için böyle kümelerin var olduğunu ispatlar. $T$'yi $\emptyset$ adıyla, $s$'deki adlarla, onların tanım kümelerindeki adlarla ve böyle devam ederek alın. $A$'yı $v$'den $T$'ye bütün fonksiyonların kümesi olarak alın. $p \in k(c, t)$ olup olmadığı seçime bağlı değildir. Bu yüzden $F$ şunların her birine denktir:
$$ \exists T, h, C, v, A, k, t\ \bigl( \Theta \wedge p \in k(c, t) \bigr) \qquad \text{ve} \qquad \forall T, h, C, v, A, k, t\ \bigl( \Theta \to p \in k(c, t) \bigr) . $$
Birincisi $\Sigma_1$, ikincisi $\Pi_1$'dir. @cor:absm-sigma-one gereğince bağıntı ZFC'nin geçişken modelleri için mutlaktır.

4. $\varphi$ üzerinde tümevarımla, @cor:fnam-rules ve @prop:fnam-bounded kullanılarak, $p \Vdash_{M, \mathbb{P}} \varphi(\bar{\tau})$ bağıntısı tablonun tümcelerini $M$'de sağlar. Bu yüzden bu bağıntı, $M$'de okunan $F$'dir. Madde 3 gereğince bu, $\mathbf{V}$'de okunan $F$ ile aynıdır ve $\mathbf{V}$'de okunan $F$, $M$'den söz etmez.

5. Sınırsız bir niceleyici için son tümce “bütün $\sigma$ adları için” olur. O zaman $T$'nin bütün adları içermesi gerekirdi. Bu bir öz sınıftır ve hiçbir tablo bir küme olmaz. Sınırsız niceleyicilerin her sabit sayısı için, bu niceleyicileri başında taşıyan bir formül yazabiliriz. Hepsi için tek bir formül, Kısım 5.5'teki $\{\mathbb{1}\}$ kısmi sıralı kümesiyle yapılan akıl yürütme gereğince olanaksızdır.
:::

::: solution exr:fnam-behaviours
1. Böyle bir adın tanım kümesi, düzeyi en çok $1$ olan 8 adın bir kümesidir ve 3 koşul vardır. Bu yüzden $8 \cdot 3 = 24$ olası girdi ve $2^{24} = 16\,777\,216$ ad vardır.
2. Her değer şu dört kümeden biridir: $\emptyset$, $\{0\}$, $\{1\}$ ve $\{0, 1\}$. Bu yüzden en çok $4 \cdot 4 = 16$ ikili ortaya çıkabilir. Program 24 girdiyi birbiri ardına ekler. Her değer ikilisi için kaç adın o değerleri aldığını söyleyen bir tablo tutar. Bir $e$ girdisi $(u, v)$ ikilisini $(u \cup \{e\}_{G_a}, v \cup \{e\}_{G_b})$ ikilisine gönderir; burada $\{e\}$, yalnızca bu girdiyi içeren addır. Bu yüzden $k + 1$ girdi için tablo, $k$ girdi için olandan 16 adımda elde edilir. 16 ikilinin hepsi ortaya çıkar. `examples/F9/names` içindeki `TestBehavioursLevelTwo` testi bunu yapar.
3. Tek bir adın değerleri $(\emptyset, \emptyset)$'dir, bu da boş addır. Her girdinin $\mathbb{1}$, $a$ ya da $b$ koşulu vardır, bu yüzden filtrelerden en az biri için sayılır. Ayrıca $14\,804\,377$ adın değerleri $(2, 2)$'dir. Bu, bütün adların yaklaşık yüzde 88'idir.
:::

::: solution exr:fnam-lean
```lean
import Mathlib.SetTheory.ZFC.Basic

inductive Name (P : Type) : Type 1
  | mk (ι : Type) (name : ι → Name P) (cond : ι → P) : Name P

noncomputable def Name.value {P : Type} (G : Set P) : Name P → ZFSet.{0}
  | mk ι name cond => ZFSet.range fun i : {i : ι // cond i ∈ G} => (name i.1).value G

inductive Cond
  | one | a | b

def none' : Name Cond := ⟨Empty, Empty.elim, Empty.elim⟩

def nm (s : Set Cond) : Name Cond := ⟨s, fun _ => none', fun i => i⟩

theorem value_none (G : Set Cond) : none'.value G = ∅ := by
  ext x
  simp [none', Name.value]

theorem value_nm (s G : Set Cond) (h : (s ∩ G).Nonempty) : (nm s).value G = {∅} := by
  obtain ⟨p, hs, hG⟩ := h
  ext x
  simp only [nm, Name.value, ZFSet.mem_range, ZFSet.mem_singleton, value_none]
  exact ⟨fun ⟨_, hi⟩ => hi.symm, fun hx => ⟨⟨⟨p, hs⟩, hG⟩, hx.symm⟩⟩

theorem value_nm_empty (s G : Set Cond) (h : s ∩ G = ∅) : (nm s).value G = ∅ := by
  ext x
  simp only [nm, Name.value, ZFSet.mem_range, ZFSet.notMem_empty, iff_false]
  rintro ⟨⟨⟨p, hs⟩, hG⟩, -⟩
  exact (h ▸ ⟨hs, hG⟩ : p ∈ (∅ : Set Cond))

example : (nm {.a}).value {.one, .a} = {∅} := value_nm _ _ ⟨.a, by simp⟩

example : (nm {.a}).value {.one, .b} = ∅ := value_nm_empty _ _ (by ext x; cases x <;> simp)

example : (nm {.a, .b}).value {.one, .b} = {∅} := value_nm _ _ ⟨.b, by simp⟩
```

Bir ad, her indis için bir koşulla birlikte verilen bir adlar ailesidir. Bir adın değeri, koşulu $G$'de olan üyelerinin değerlerinin kümesidir. Lean özyinelemeyi kabul eder, çünkü her üye daha küçük bir addır. `none'` boş addır ve `nm s`, girdileri $p \in s$ için $(\emptyset, p)$ olan addır. İki lemma onun değerini verir ve üç örnek Kısım 5.1'deki tablonun satırlarıdır. Bir ailenin iki üyesi aynı koşulla aynı ad olabilir, bu yüzden bu tipin, ikililer kümelerinin sayısından daha çok elemanı vardır. Değerler için bu bir fark yaratmaz.
:::
