---
title: "Pürüzsüz bir tüketme fonksiyonu"
source: content/N15-several-complex-variables/04-pseudoconvexity/06-plsh-exhaustion.md
source_hash: "88fe66ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lvert z \rvert^2 - \log d_\Omega(z)$ fonksiyonu süreklidir, ama pürüzsüz değildir. İki sınır noktasının eşit uzaklıkta en yakın olduğu yerde bir köşesi vardır. Bölüm 5 ve 6'da, her mertebeden türevi olan ve Levi formu pozitif tanımlı olan bir fonksiyona ihtiyacımız var. Onu verilen bir kompakt kümenin yakınında önceden belirlemek de istiyoruz.

::: theorem thm:plsh-exhaustion (Pürüzsüz kesin çoklu alt harmonik tüketme fonksiyonu) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey bir bölge, $K \subseteq \Omega$ kompakt ve $U \subseteq \Omega$, $\hat K_\Omega^{\mathrm{psh}} \subseteq U$ olan bir açık küme olsun. O zaman şu özellikleri taşıyan gerçek bir $p \in C^\infty(\Omega)$ fonksiyonu vardır.

1. Her $z \in \Omega$ ve $w \in \mathbb{C}^n \setminus \{0\}$ için $L_p(z; w) > 0$'dır.
2. Her $c \in \mathbb{R}$ için $\{ z \in \Omega : p(z) \le c \}$ kümesi kompakttır.
3. $K$ üzerinde $p < 0$'dır ve $\Omega \setminus U$ üzerinde $p > 0$'dır.
:::

$K$ ve $U$ kümeleri boş olabilir ve $U$, $\Omega$'nın sınırına kadar gelebilir. @fig:plsh-exhaustion içinde bir düzlem bölgesi için alt düzey kümelerini görüyoruz.

::: figure fig:plsh-exhaustion {fig=n15-plsh-exhaustion width=0.7}
$\lvert z \rvert < 2$ ve $\lvert z - 1 \rvert > \frac12$ olan bütün $z \in \mathbb{C}$'lerin $\Omega$ bölgesi ve $p(z) = \lvert z \rvert^2 - \log d_\Omega(z)$'nin dört değer için seviye eğrileri. Değer ne kadar büyükse eğri iki sınır çemberine de o kadar yaklaşır.
:::

İspatın 1. adımı, 2. ve 3. özellikleri taşıyan sürekli bir fonksiyon bulur. 2\. adım onu, dışbükey fonksiyonlardan oluşan bir toplamla, gittikçe büyüyen kümeler üzerinde pürüzsüz yapar.

::: proof
**Adım 1: sürekli bir fonksiyon.** $p_0$, $\Omega$'nın sürekli bir çoklu alt harmonik tüketme fonksiyonu olsun. $K$ üzerinde $p_0 < 0$ olacak biçimde bir sabit çıkarırız. $L = \{ p_0 \le 2 \}$ ve $L' = \{ z \in \Omega \setminus U : p_0(z) \le 0 \}$ kümeleri kompakttır. $L$'nin bir komşuluğu üzerinde çoklu alt harmonik olan, $K$ üzerinde $u_1 < 0$ ve $L'$ üzerinde $u_1 > 0$ olan sürekli bir $u_1$ fonksiyonu arıyoruz.

$x \in L'$ olsun. O zaman $x \notin \hat K_\Omega^{\mathrm{psh}}$'dir. Demek ki, bir sabit çıkardıktan sonra, $v(x) > 0$ ve $K$ üzerinde $v < 0$ olan bir $v \in \operatorname{PSH}(\Omega)$ vardır. ($K = \emptyset$ için $v = 1$ alın.) $v$'nin yerine, yerel olarak sınırlı olan $\max(v, -1)$'i koyun. Küçük $\varepsilon$ için @eq:plsh-psh-mollified içindeki $v_\varepsilon$ yumuşatılmış fonksiyonu $L$'nin bir komşuluğu üzerinde sürekli ve çoklu alt harmoniktir ve $v_\varepsilon(x) \ge v(x) > 0$'dır. $\{ z \in K : v_\varepsilon(z) \ge 0 \}$ kompakt kümeleri $\varepsilon \to 0$ iken küçülür ve hiçbir nokta hepsinde birden bulunmaz. Demek ki bunlardan biri boştur. Böyle bir $\varepsilon$ sabitleriz. $v_\varepsilon$ fonksiyonu $K$ üzerinde negatif, $x$'in bir komşuluğu üzerinde pozitiftir.

Bu komşuluklardan sonlu sayıdası $L'$'yü örter. $u_1$, bu sonlu sayıdaki fonksiyonun maksimumu ya da $L' = \emptyset$ ise $u_1 = -1$ olsun. $L$ üzerinde $u_1 \le C$ olan bir $C \ge 1$ seçin ve $u$'yu şöyle tanımlayın:
$$ u = \max(u_1, C p_0) \ \text{, şu küme üzerinde: } \{ p_0 < 2 \} , \qquad u = C p_0 \ \text{, şu küme üzerinde: } \{ p_0 > 1 \} . $$ {#eq:plsh-glued-exhaustion}
$1 < p_0 < 2$ için $u_1 \le C < C p_0$'dır, dolayısıyla iki tanım uyuşur. Bu yüzden $u$, $\Omega$ üzerinde sürekli ve çoklu alt harmoniktir. $\{ u \le c \}$ kümesi, $\{ p_0 \le c / C \}$ kompakt kümesinin kapalı bir altkümesidir. $K$ üzerinde iki fonksiyon da negatiftir, dolayısıyla $u < 0$'dır. $\Omega \setminus U$ üzerinde, $p_0 \le 0$ ise $u \ge u_1 > 0$, değilse $u \ge C p_0 > 0$'dır.

**Adım 2: pürüzsüz bir fonksiyon.** $j = 0, 1, 2, \ldots$ için $K_j = \{ u \le j \}$ olsun ve $K$ üzerinde $u < -\eta$ olan bir $\eta \in (0, 1]$ seçin. Her $j$ için, $K_j$ yakınında şunu sağlayan bir $v_j \in C^\infty(\Omega)$ vardır:
$$ u < v_j < u + \eta , \qquad v_j \text{ kesin çoklu alt harmoniktir} . $$ {#eq:plsh-local-smooth}
Onu bulmak için $K_{j+1}$'in dışında $u$'nun yerine 0 koyun, sonucu küçük bir $\varepsilon$ ile yumuşatın ve $\varepsilon (1 + \lvert z \rvert^2)$ ekleyin. $K_j$ yakınında yumuşatılmış fonksiyon, @prop:plsh-calculus gereğince, en az $u$'dur ve çoklu alt harmoniktir. $u$ sürekli olduğundan orada $u$'ya düzgün yakınsar.

$\chi \in C^\infty(\mathbb{R})$, $t \le 0$ için 0 olsun ve $t > 0$ için $\chi' > 0$ ve $\chi'' > 0$ olsun. Örneğin $\chi$, $\chi(0) = \chi'(0) = 0$ ve $t > 0$ için $\chi''(t) = e^{-1/t}$ olan fonksiyon olsun. Aşağıda seçeceğimiz $a_j > 0$ sayılarıyla
$$ p = v_0 + \sum_{j=1}^\infty a_j \, \chi(v_j + 1 - j) $$ {#eq:plsh-smooth-sum}
fonksiyonunu tanımlarız. $q_m$, $v_0$ ile $j \le m$ olan terimlerin toplamı olsun.

*Toplam yerel olarak sonludur.* $K_{j-2}$ yakınında $v_j + 1 - j < u + 2 - j$'dir ve $K_{j-2}$ üzerinde sağ taraf en çok 0'dır. Demek ki indisi $j$ olan terim $K_{j-2}$ yakınında 0'dır ve $K_m$ yakınında $p = q_{m+1}$'dir.

*$a_m$'nin seçimi.* $a_1, a_2, \ldots$ sayılarının, her $m$ için şu geçerli olacak biçimde seçilebildiğini iddia ediyoruz:
$$ q_m > u \ \text{ ve } \ q_m \text{ kesin çoklu alt harmoniktir, şunun bir komşuluğu üzerinde: } K_m . $$ {#eq:plsh-induction}
$m = 0$ için bu, @eq:plsh-local-smooth ifadesidir. $m - 1$ için, $K_{m-1}$'in $N$ komşuluğu üzerinde doğru olsun. $\chi(v_m + 1 - m)$ fonksiyonu $K_m$ yakınında negatif değildir ve çoklu alt harmoniktir. Demek ki $N \cap K_m$ üzerinde $q_m$ için olan iddia her $a_m > 0$ ile doğrudur. $K_m \setminus N$ kompakt kümesi üzerinde $u > m - 1$'dir, dolayısıyla $v_m + 1 - m > 0$'dır. Orada $\chi(v_m + 1 - m)$ pozitiftir ve @eq:plsh-levi-chi gereğince Levi formu en az $\chi'(v_m + 1 - m) \, L_{v_m}$'dir. Bu, $\lvert w \rvert = 1$ için pozitiftir, dolayısıyla pozitif bir minimumu vardır. Bu yüzden $a_m$ büyükse @eq:plsh-induction, $K_m \setminus N$ üzerinde geçerlidir. İki özellik de açık koşuldur, dolayısıyla $K_m$ yakınında geçerlidirler.

*$p$'nin özellikleri.* Son iki nokta gereğince $\Omega$ üzerinde $p > u$'dur ve $p$ kesin çoklu alt harmoniktir. $\{ p \le c \}$ kümesi $\Omega$ içinde kapalıdır ve $\{ u \le c \}$ kompakt kümesinin içindedir, dolayısıyla kompakttır. $\Omega \setminus U$ üzerinde $p > u > 0$'dır. $K$ üzerinde $v_1 < u + \eta < 0$ ve $p = v_0 + a_1 \chi(v_1) = v_0 < u + \eta < 0$'dır.
:::

::: corollary cor:plsh-hull (Örtü kompakttır) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey, $K \subseteq \Omega$ kompakt ve $x \in \Omega \setminus \hat K_\Omega^{\mathrm{psh}}$ olsun. O zaman $K$ üzerinde $p < 0$ ve $p(x) > 0$ olan, kesin çoklu alt harmonik bir $p \in C^\infty(\Omega)$ tüketme fonksiyonu vardır. $\hat K_\Omega^{\mathrm{psh}}$ örtüsü kompakttır.
:::

::: proof
Teoremi $U = \Omega \setminus \{ x \}$ ile kullanın. $x$'in $\{ p > 0 \}$ açık komşuluğu örtüyle kesişmez. Demek ki örtü $\Omega$ içinde kapalıdır. @thm:plsh-pseudoconvex gereğince $\Omega$'nın kompakt bir altkümesinin içindedir.
:::

Demek ki sözde dışbükey bir bölgede, yalnızca pürüzsüz fonksiyonlarla test edersek örtü değişmez.

::: check chk:plsh-exhaustion
1. Adım 1, $\hat K_\Omega^{\mathrm{psh}} \subseteq U$ olduğunu nerede kullanır?
2. $\Omega = \mathbb{C}^n$ ve $K = \overline{B}(0, 1)$ alın ve $U$, yarıçapı 2 olan açık yuvar olsun. Teoremdeki gibi bir $p$ fonksiyonu verin.
3. $v_j$'yi yalnızca $K_j$ yakınında bildiğimiz halde, $a_j \, \chi(v_j + 1 - j)$ terimi neden $\Omega$'nın tamamı üzerinde $C^\infty$ sınıfındandır?
:::
