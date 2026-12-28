---
title: Alıştırmalar
source: content/F9-forcing/05-forcing-theorem/exercises.md
source_hash: "2fb8453d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modeli, $\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jeneriktir. $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesinde $a \perp b$ olur ve jenerik filtreler $G_a = \{\mathbb{1}, a\}$ ile $G_b = \{\mathbb{1}, b\}$'dir.

::: exercise exr:fnam-level-three {level=1}
$\{\mathbb{1}, a, b\}$ üzerinde $\sigma = \{(\emptyset, b)\}$, $\rho = \{(\sigma, \mathbb{1}), (\emptyset, a)\}$ ve $\tau = \{(\rho, \mathbb{1}), (\sigma, a), (\check{1}, b)\}$ olsun. Bu üç adın düzeylerini ve $G_a$ ile $G_b$ için değerlerini bulun.
:::

::: exercise exr:fnam-check-two {level=1}
$\check{2}$ kanonik adını yalnızca $\emptyset$, $\mathbb{1}$, küme parantezleri ve ikililer kullanarak bir küme olarak yazın. $\mathbb{1}$ bu yazımda kaç kez geçer?
:::

::: exercise exr:fnam-other-name {level=1}
$\mathbb{P}$'nin bir $p \ne \mathbb{1}$ koşulu olsun. $\check{1}$'den farklı olan ve her jenerik filtre için değeri $\{0\}$ olan bir ad verin. $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesi için, bütün elemanlarının koşulları $\mathbb{1}$'den farklı olan ikinci bir ad verin.
:::

::: exercise exr:fnam-old-membership {level=1}
$x, y \in M$ olsun. $x \in y$ ise $\mathbb{1} \Vdash \check{x} \in \check{y}$, $x \notin y$ ise $\mathbb{1} \Vdash \check{x} \notin \check{y}$ olduğunu gösterin. Yalnızca değerleri kullanın, @lem:fnam-forces-rules içindeki madde 6'yı kullanmayın.
:::

::: exercise exr:fnam-dense-decision {level=2}
$\varphi$, zorlama dilinin bir önermesi olsun. $D = \{p \in \mathbb{P} : p \Vdash \varphi \text{ veya } p \Vdash \neg \varphi\}$ kümesinin $M$'de olduğunu, açık ve yoğun olduğunu gösterin. İspatın hangi kısmı @thm:fnam-definability sonucunu gerektirir?
:::

::: exercise exr:fnam-or {level=2}
1. $p \Vdash \varphi$ veya $p \Vdash \psi$ olmasının $p \Vdash \varphi \vee \psi$ olmasını gerektirdiğini gösterin.
2. Karşıtın yanlış olduğu bir kısmi sıralı küme, bir koşul ve iki önerme verin.
3. $p$'nin bağdaşmayan iki genişlemesi olmadığını varsayın. $p$, $\varphi \vee \psi$'yi zorluyorsa ikisinden birini zorladığını gösterin.
:::

::: exercise exr:fnam-union {level=2}
$\tau \in M^{\mathbb{P}}$ olsun. @thm:fnam-zfc ispatında birleşim için verilen adın değeri fazla büyük olabilir.

1. $\{\mathbb{1}, a, b\}$ ile bunun gerçekleştiği bir örnek verin.
2. Şu adın
$$ \nu = \{(\rho, p) : \text{şunlar vardır: } (\sigma, r) \in \tau \text{ ve } (\rho, s) \in \sigma \text{ öyle ki } p \le r \text{ ve } p \le s\} $$
her $G$ jenerik filtresi için $\nu_G = \bigcup \tau_G$ değerini aldığını gösterin. $p = r = s$ olmasını istemek neden yetmez?
:::

::: exercise exr:fnam-ordinals {level=2}
1. $\tau$, düzeyi $\alpha$ olan bir ad olsun. $\operatorname{rank}(\tau_G) \le \alpha$ olduğunu gösterin.
2. Her $\alpha \in M$ ordinali için düzeyi $\alpha$ olan bir ad bulunduğunu gösterin. Buradan, $M[G]$'nin ordinallerinin $M^{\mathbb{P}}$ içindeki adların düzeyleri olduğu sonucunu çıkarın.
3. Her $\alpha \in M$ için $\bigl( V_\alpha \bigr)^M \subseteq \bigl( V_\alpha \bigr)^{M[G]}$ olduğunu gösterin. Hangi $\alpha$'lar için bu, her kısmi sıralı kümede bir eşitliktir?
:::

::: exercise exr:fnam-old-filter {level=2}
1. $G \in M$ ise $M[G] = M$ olduğunu gösterin.
2. $M[G] = M$ eşitliğinin ancak ve ancak $G \in M$ ise doğru olduğunu gösterin.
3. $\mathbb{P}$'nin her koşulunun bağdaşmayan iki genişlemesi varsa $M[G] \ne M$ olduğu sonucunu çıkarın.
:::

::: exercise exr:fnam-function {level=2}
$A, B \in M$ olsun, $C$, $C \in M$ olan bir maksimal antizincir olsun ve her $q \in C$ için $f_q: A \to B$ bir fonksiyon olsun, öyle ki $(f_q)_{q \in C} \in M$. Elemanları $(\operatorname{op}(\check{x}, \check{y}), q)$ biçiminde olan ve değeri, biricik $q \in C \cap G$ için $f_q$ olan bir $\dot{f}$ adı yazın. Sonra, her $x \in A$ için ayrı ayrı bir $C_x$ maksimal antizinciri ve $q \in C_x$ olmak üzere $y_{x, q}$ değerleri verildiğinde böyle bir ad yazın. İkinci durumdaki değer her zaman $M$'de midir?
:::

::: exercise exr:fnam-count-nice {level=2}
$M$ içinde çalışıyoruz. $\mathbb{P}$, $|\mathbb{P}| = \lambda$ olan sonsuz bir kısmi sıralı küme olsun ve $\mathbb{P}$'nin her antizincirinin sayılabilir olduğunu varsayın.

1. $\omega$'nın alt kümeleri için en çok $\lambda^{\aleph_0}$ güzel ad bulunduğunu gösterin.
2. $\kappa$, $M$'nin sonsuz bir kardinali olsun. $\kappa$'nın alt kümeleri için en çok $\lambda^\kappa$ güzel ad bulunduğunu gösterin.
3. Yalnızca $|\mathbb{P}| = \lambda$ olduğunu biliyorsak madde 1'deki sınır ne olur?
:::

::: exercise exr:fnam-trivial-poset {level=2}
$\mathbb{P} = \{\mathbb{1}\}$ olsun.

1. Jenerik filtreleri ve $M[G]$'yi bulun. $\mathbb{1} \Vdash \varphi(\tau)$ ne anlama gelir?
2. Her $\tau$ adı için $\mathbb{1} \Vdash \tau = \check{x}$ olacak şekilde yalnız bir $x$ bulunduğunu gösterin.
3. Şimdi $\mathbb{P}$, herhangi iki koşulu bağdaşan herhangi bir kısmi sıralı küme olsun. $M[G] = M$ olduğunu ve her önermenin $\mathbb{1}$ tarafından karara bağlandığını gösterin.
:::

::: exercise exr:fnam-minimal {level=3}
$N$, $M \subseteq N \subseteq M[G]$ ve $G \in N$ koşullarını sağlayan, ZF'nin geçişken bir modeli olsun.

1. $N = M[G]$ olduğunu gösterin. $N$'de hangi aksiyomlara ihtiyacınız var?
2. $\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun, $c$, @ex:fnam-cohen-name içindeki yeni küme olsun ve $N$, $M \subseteq N$ ve $c \in N$ koşullarını sağlayan, ZF'nin geçişken bir modeli olsun. $M[G] \subseteq N$ olduğunu gösterin. Demek ki $M[G]$ yerine $M[c]$ yazmak anlamlıdır.
3. $g = \bigcup G$ ve $c_0 = \{n \in \omega : g(2n) = 1\}$ olsun. $c_0 \notin M$ olduğunu gösterin.
:::

::: exercise exr:fnam-well-order {level=3}
$\tau \in M^{\mathbb{P}}$ olsun ve $\operatorname{dom}(\tau) = \{\sigma_\xi : \xi < \alpha\}$, $\alpha$ bir ordinal olmak üzere, $M$'de bir liste olsun.

1. $x \in \tau_G$ için $\xi(x)$, $(\sigma_\xi)_G = x$ olan en küçük $\xi < \alpha$ olsun. $x \prec y \iff \xi(x) < \xi(y)$ bağıntısının $\tau_G$ üzerinde bir iyi sıralama tanımladığını gösterin.
2. Değeri, sıralı ikililerin bir kümesi olarak bu iyi sıralama olan bir $\dot{R} \in M^{\mathbb{P}}$ adı yazın. Elemanlarındaki koşullar zorlama bağıntısıyla tanımlanabilir.
3. $M$'nin yalnızca ZF'yi sağladığını ve $\operatorname{dom}(\tau)$'nun $M$'de bir iyi sıralaması olduğunu varsayın. Madde 1 ve 2, $M[G]$ hakkında ne gösterir?
:::

::: exercise exr:fnam-maximum-choice {level=3}
ZF içinde çalışıyoruz. $(X_i)_{i \in I}$, ikişer ikişer ayrık olan boş olmayan kümelerin bir ailesi olsun ve $I \ne \emptyset$ olsun. $\mathbb{P}$, $I$'nın elemanlarından ve bunlara ek bir $\mathbb{1}$ elemanından oluşan kısmi sıralı küme olsun; burada bütün $i \in I$ için $i \le \mathbb{1}$ olur ve $p \le p$ dışında başka bağıntı yoktur. $\Vdash^*$ bağıntısı, bütün kümelerin sınıfı için @def:fnam-star ile tanımlanan bağıntıdır.

1. $\tau = \{(\check{x}, i) : i \in I, x \in X_i\}$ olsun. $\mathbb{1} \Vdash^* \exists x\, (x \in \tau)$ olduğunu gösterin.
2. $\mathbb{1} \Vdash^* \pi \in \tau$ olan bir $\pi$ adının bulunduğunu varsayın. Her $i \in I$ için $i \Vdash^* \pi = \check{x}$ olacak şekilde yalnız bir $x \in X_i$ bulunduğunu gösterin.
3. Şu sonucu çıkarın: maksimum ilkesi bütün kısmi sıralı kümeler için doğruysa seçim aksiyomu doğrudur.
:::

::: exercise exr:fnam-delta-zero {level=4 source=kunen2011}
Burada, bütün $\Delta_0$ formülleri için zorlamanın ortak bir tanımı veriliyor. $\ulcorner \varphi \urcorner$; $=$, $\in$, $\neg$, $\wedge$ ve $\forall x \in y$ ile kurulan bir $\Delta_0$ formülünün kodu olsun ve $s$, değişkenlerden $\mathbb{P}$-adlarına giden sonlu bir fonksiyon olsun. $p \Vdash^* \varphi(s)$ olduğunu söyleyen bir $F(\mathbb{P}, p, \ulcorner \varphi \urcorner, s)$ formülü arıyoruz; burada sınırlı niceleyici için @prop:fnam-bounded içindeki madde geçerlidir.

1. Adlardan oluşan geçişken bir $T$ kümesi için, tanım kümesi $T \times T$ olan ve şu eşitliği sağlayan bir $h$ fonksiyonuna $T$ için bir *zorlama tablosu* deyin:
$$ h(\sigma, \tau) = \{p \in \mathbb{P} : p \Vdash^* \sigma = \tau\} . $$
Burada “geçişken”, $\sigma \in \operatorname{dom}(\tau)$ ve $\tau \in T$ olmasının $\sigma \in T$ olmasını gerektirdiği anlamına gelir. “$h$, $T$ için bir zorlama tablosudur” için yalnızca $h$, $T$ ve $\mathbb{P}$'nin elemanlarından söz eden bir koşul yazın. Bunun $h$, $T$, $\mathbb{P}$ cinsinden bir $\Delta_0$ formülü olduğunu ve onu yalnız bir $h$'nin sağladığını gösterin.
2. Aynısını formüller için yapın. Alt formüller altında kapalı olan bir $C$ kod kümesi için, bütün $\ulcorner \varphi \urcorner \in C$ kodlarına ve değerleri $T$'de olan bütün $s$ atamalarına ait bir tablo tanımlayın.
3. $F$'nin hem bir $\Sigma_1$ formülü hem de bir $\Pi_1$ formülü olarak yazılabileceği ve ZFC'nin bu ikisinin denk olduğunu ispatladığı sonucunu çıkarın. Demek ki $F$, ZFC'de $\Delta_1$'dir ve ZFC'nin geçişken modelleri için mutlaktır.
4. Şunu gösterin: bir $\Delta_0$ formülü $\varphi$ için “$p \Vdash \varphi(\bar{\tau})$” bağıntısı, ZFC'nin $\mathbb{P}, \bar{\tau} \in M$ olan bütün sayılabilir geçişken $M$ modelleri için aynıdır.
5. Bu akıl yürütme neden bütün $\varphi$ formülleri için ortak bir formül vermez?
:::

::: exercise exr:fnam-behaviours {level=2 compute=true}
$\{\mathbb{1}, a, b\}$ üzerindeki iki ad, $G_a$ için aynı değeri ve $G_b$ için aynı değeri alıyorsa aynı biçimde davranır.

1. Düzeyi en çok $2$ olan kaç ad vardır?
2. Bu adlar için kaç tane $(\tau_{G_a}, \tau_{G_b})$ değer ikilisinin ortaya çıktığını bulan bir program yazın. Bütün adları tek tek dolaşmayın.
3. Kaç adın değerleri $(\emptyset, \emptyset)$, kaç adın değerleri $(2, 2)$'dir? Birinci sayıyı açıklayın.
:::

::: exercise exr:fnam-lean {level=2 lean=true}
Lean'de, koşulların bir `P` tipi üzerindeki adların tümevarımsal tipi `Name P`'yi tanımlayın. Bir adın, koşulların bir `G` kümesi için değerini de `ZFSet`'in bir elemanı olarak tanımlayın. Elemanları $p \in s$ için $(\emptyset, p)$ olan bir adın değerinin, $s$ ile $G$ kesişiyorsa $\{\emptyset\}$, kesişmiyorsa $\emptyset$ olduğunu ispatlayın. Sonra Kısım 5.1'deki tablonun üç satırını kontrol edin.
:::

## Konuşalım

- Bir arkadaşınıza, birinin bir küme için, bunun hangi küme olduğunu bilmeden, bir listeyi nasıl yazabileceğini açıklayın. Filtre yerine bir madenî parayla oynanan bir oyun kullanın.
- “$M$'deki bir kişi $M[G]$'de neyin doğru olduğunu söyleyebilir.” Bu hangi anlamda doğru, hangi anlamda yanlıştır?
- *Öğretin.* “$p$, $\varphi$'yi zorlamaz” ile “$p$, $\neg \varphi$'yi zorlar” önermelerinin neden farklı olduğunu $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesiyle gösterin.
- Proje: Kısım 5.9'daki programı “$x$ bir fonksiyondur” önermesiyle genişletin. Altı koşullu bir kısmi sıralı küme seçin ve $2$ kümesi üzerindeki fonksiyonlar için, bazı jenerik filtrelerde aynı değeri alan, diğerlerinde almayan iki ad bulun.
