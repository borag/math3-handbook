---
title: Geri çekmeler ve ileri itmeler
source: content/F6-category-theory/05-limits/03-lim-pullbacks.md
source_hash: "04fc8da9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ ile $Y$'nin bir çarpımı bütün ikilileri alır. Çoğu zaman yalnızca bir yerde uyuşan ikilileri isteriz: $f \colon X \to Z$ ve $g \colon Y \to Z$ iki fonksiyon olmak üzere $f(x) = g(y)$ koşulunu sağlayan $x$ ve $y$ noktalarını. Bu bir geri çekmedir. Duali, iki nesneyi üçüncü bir nesne boyunca yapıştırır ve G1'deki kama toplamlarını ve yapıştırma uzaylarını verir.

## Geri çekmeler

::: definition def:lim-pullback (Geri çekme ve ileri itme)
$f \colon X \to Z$ ve $g \colon Y \to Z$ bir kategorinin morfizmaları olsun. $f$ ve $g$ için bir **geri çekme karesi** (pullback square), $p_1 \colon P \to X$ ve $p_2 \colon P \to Y$ morfizmalarıyla birlikte bir $P$ nesnesidir; bunlar için $f \circ p_1 = g \circ p_2$ olmalı ve şu özellik sağlanmalıdır. $f \circ a = g \circ b$ koşulunu sağlayan $a \colon T \to X$ ve $b \colon T \to Y$ morfizmalarına sahip her $T$ için, $p_1 \circ u = a$ ve $p_2 \circ u = b$ olacak biçimde tek bir $u \colon T \to P$ vardır.

Dual olarak $f \colon A \to B$ ve $g \colon A \to C$ olsun. $f$ ve $g$ için bir **ileri itme karesi** (pushout square), $j_1 \colon B \to S$ ve $j_2 \colon C \to S$ morfizmalarıyla birlikte bir $S$ nesnesidir; bunlar için $j_1 \circ f = j_2 \circ g$ olmalıdır. Ayrıca $b \circ f = c \circ g$ koşulunu sağlayan her $b \colon B \to T$, $c \colon C \to T$ ikilisi, tek bir $v \colon S \to T$ için $b = v \circ j_1$ ve $c = v \circ j_2$ biçiminde çarpanlara ayrılmalıdır.
:::

::: lean def:lim-pullback
:::

$P$ nesnesini $X \times_Z Y$ ile yazarız ve ona $f$ ile $g$'nin lif çarpımı deriz. $S$ nesnesini $B \sqcup_A C$ ile yazarız. Bir çizimde $P$'deki küçük köşe işareti, karenin bir geri çekme olduğunu söyler. @fig:lim-pullback içindeki resim, kareyi ve sonlu kümelerin bir lif çarpımını çizer.

::: figure fig:lim-pullback {fig=f6-lim-pullback width=0.9}
Solda: $f \colon X \to Z$ ve $g \colon Y \to Z$ için geri çekme karesi, köşe işareti $X \times_Z Y$'dedir. $f a = g b$ koşulunu sağlayan $a \colon T \to X$, $b \colon T \to Y$ ikilisi, kesikli çizilen tek bir fonksiyonla $X \times_Z Y$'den geçer. Sağda: $X = \{0, 1, 2, 3\}$, $Y = \{0, 1, 2\}$ ve $Z = \{0, 1\}$; $f$ ve $g$ mod $2$ kalanlardır. Lif çarpımı, $f(x) = g(y)$ olan $(x, y)$ ikililerinin kümesidir, yani $X \times Y$ ızgarasının altı vurgulu noktasıdır. Program bunu hesaplar ve özelliğini, en çok iki elemanlı $T$ kümelerinden çıkan bütün fonksiyon ikilileri için kontrol eder.
:::

::: example ex:lim-pullbacks (Kümelerde geri çekmeler)
1. *Lif çarpımları.* $\mathsf{Set}$ içinde, iki izdüşümle birlikte $X \times_Z Y = \{(x, y) \in X \times Y : f(x) = g(y)\}$ kümesi bir geri çekmedir. İspat @ex:lim-equalizers örneğindekiyle aynıdır: bu küme, $X \times Y$ üzerinde $f \circ p_1$ ve $g \circ p_2$'nin eşitleyicisidir. $\mathsf{Grp}$ içinde direkt çarpımın bir alt grubudur, $\mathsf{Top}$ içinde çarpım uzayının bir alt uzayıdır.
2. *Lifler.* $Y = \{z\}$, $Z$'nin bir noktası ve $g$ onun içerme fonksiyonu olsun. O zaman $X \times_Z Y$, $f(x) = z$ olan $(x, z)$ ikililerinin kümesidir, yani $f^{-1}(z)$ lifinin bir kopyasıdır. Ad buradan gelir.
3. *Ters görüntüler ve kesişimler.* $g$, bir $Y \subseteq Z$ alt kümesinin içerme fonksiyonu olsun. O zaman $X \times_Z Y$, $f^{-1}(Y)$ ters görüntüsünün bir kopyasıdır ve $p_1$ onun içerme fonksiyonudur. $f$ de bir $X \subseteq Z$ içermesiyse lif çarpımı $X \cap Y$ olur.
4. *Çarpımlar.* $Z$ son nesne ise bütün $a$ ve $b$ için $f \circ a = g \circ b$ sağlanır ve bir geri çekme, bir $X \times Y$ çarpımıdır.
:::

@fig:lim-pullback içindeki parite fonksiyonları için $x \equiv y \pmod 2$ olan $(x, y)$ ikilileri $(0, 0)$, $(0, 2)$, $(2, 0)$, $(2, 2)$, $(1, 1)$ ve $(3, 1)$'dir. Genel olarak $|X \times_Z Y| = \sum_{z \in Z} |f^{-1}(z)| \, |g^{-1}(z)|$ olur; burada $2 \cdot 2 + 2 \cdot 1 = 6$.

## Yapıştırma lemması

Geri çekme kareleri iyi birleşir. @fig:lim-pasting içindeki gibi yan yana iki kareyi ele alın:
$$ \begin{array}{ccccc} A & \xrightarrow{\ a\ } & B & \xrightarrow{\ b\ } & C \\ \downarrow x & & \downarrow y & & \downarrow z \\ D & \xrightarrow{\ d\ } & E & \xrightarrow{\ e\ } & F \end{array} $$
İki karenin de değişmeli olduğunu, yani $y \circ a = d \circ x$ ve $z \circ b = e \circ y$ olduğunu varsayın. O zaman üstü $b \circ a$, altı $e \circ d$ olan dış dikdörtgen de değişmelidir.

::: proposition prop:lim-pasting (Yapıştırma lemması)
Yukarıdaki diyagramda sağ karenin bir geri çekme olduğunu varsayın. O zaman sol kare ancak ve ancak dış dikdörtgen bir geri çekme ise bir geri çekmedir.
:::

::: proof
Önce sol karenin bir geri çekme olduğunu varsayalım. $e \circ d \circ s = z \circ t$ koşulunu sağlayan $s \colon T \to D$ ve $t \colon T \to C$ alalım. $d \circ s$, $t$ ikilisi $F$ üzerinde değişmelidir ve sağ kare bir geri çekmedir. Bu yüzden $y \circ m = d \circ s$ ve $b \circ m = t$ olacak biçimde tek bir $m \colon T \to B$ vardır. $s$, $m$ ikilisi $E$ üzerinde değişmelidir, bu yüzden $x \circ n = s$ ve $a \circ n = m$ olacak biçimde tek bir $n \colon T \to A$ vardır. O zaman $x \circ n = s$ ve $b \circ a \circ n = t$ olur, yani $n$ bir çarpanlara ayırmadır. $n'$ başka bir çarpanlara ayırma ise $a \circ n'$, $m$'nin iki eşitliğini sağlar, dolayısıyla $a \circ n' = m$ olur ve sol kare gereğince $n' = n$ bulunur.

Şimdi dış dikdörtgenin bir geri çekme olduğunu varsayalım. $d \circ s = y \circ m$ koşulunu sağlayan $s \colon T \to D$ ve $m \colon T \to B$ alalım. O zaman $e \circ d \circ s = e \circ y \circ m = z \circ b \circ m$ olur. Bu yüzden $x \circ n = s$ ve $b \circ a \circ n = b \circ m$ olacak biçimde tek bir $n \colon T \to A$ vardır. $a \circ n = m$ olduğunu göstermeliyiz. $a \circ n$ ve $m$ iki $T \to B$ morfizmasıdır; $b$ ile bileşkeleri aynıdır ve $y$ ile bileşkeleri de aynıdır, çünkü $y \circ a \circ n = d \circ x \circ n = d \circ s = y \circ m$. Sağ kare bir geri çekmedir, bu yüzden $(d \circ s, b \circ m)$ ikilisinin $B$ üzerinden çarpanlara ayrılması tektir ve $a \circ n = m$ olur. $x \circ n' = s$ ve $a \circ n' = m$ koşullarını sağlayan ikinci bir $n'$ de dikdörtgenin eşitliklerini sağlar, dolayısıyla $n' = n$ olur.
:::

::: lean prop:lim-pasting
:::

::: figure fig:lim-pasting {fig=f6-lim-pasting width=0.85}
Yapıştırma lemması. Solda: yan yana iki kare, her biri bir geri çekme, köşe işaretleri $A$ ve $B$'dedir. Sağda: dış dikdörtgen, o da bir geri çekmedir. Program, en çok dört elemanlı kümeler arasında $300$ rastgele $d \colon D \to E$, $e \colon E \to F$ ve $z \colon C \to F$ fonksiyonu alır. $B = E \times_F C$ ve $A = D \times_E B$ kümelerini ikililer kümesi olarak oluşturur ve $(p, (q, r)) \mapsto (p, r)$ fonksiyonunun $A$'dan $D \times_F C$'ye birebir örten olduğunu kontrol eder. Aynı veriler üzerinde öbür yarıyı da kontrol eder: dikdörtgen ve sağ kare geri çekme ise sol kare de bir geri çekmedir.
:::

Lemma, sağ karenin bir geri çekme olmasını ister. $C = E = F$ bir nokta olsun, $B$ iki nokta olsun ve $b$ ile $y$ olabilecek tek fonksiyonlar olsun. $A = D$ bir nokta olsun, $x$ birim fonksiyon olsun ve $a$, $B$'ye giden iki fonksiyondan biri olsun. Dış dikdörtgen bir geri çekmedir, çünkü $D \times_F C$ bir noktadır. Sol kare geri çekme değildir, çünkü $D \times_E B$ iki noktalıdır.

Geri çekmelerin ilk bir kullanımı: bir monomorfizmanın geri çekmesi bir monomorfizmadır.

::: proposition prop:lim-mono-pullback (Geri çekmeler monomorfizmaları korur)
$g \colon Y \to Z$ bir monomorfizma, $f \colon X \to Z$ herhangi bir morfizma ve $(P, p_1, p_2)$, $f$ ile $g$'nin bir geri çekmesi olsun. O zaman $p_1 \colon P \to X$ bir monomorfizmadır.
:::

::: proof
$p_1 \circ u = p_1 \circ u'$ koşulunu sağlayan $u, u' \colon T \to P$ alalım. O zaman
$$ g \circ p_2 \circ u = f \circ p_1 \circ u = f \circ p_1 \circ u' = g \circ p_2 \circ u' . $$
$g$ bir monomorfizma olduğundan $p_2 \circ u = p_2 \circ u'$ olur. Böylece $u$ ve $u'$, $(p_1 \circ u, p_2 \circ u)$ ikilisinin $P$ üzerinden iki çarpanlara ayrılışıdır, dolayısıyla eşittirler.
:::

::: lean prop:lim-mono-pullback
:::

$\mathsf{Set}$ içinde bu, @ex:lim-pullbacks örneğindeki gibi, bir alt kümenin ters görüntüsünün bir alt küme olduğunu söyler. Dual önerme, bir epimorfizmanın ileri itmesinin bir epimorfizma olduğunu söyler.

## İleri itmeler

Bir ileri itme, $B$ ve $C$'yi $A$'nın görüntüleri boyunca yapıştırır. @sec:lim-equalizers kısmındaki yapılar onu hesaplar: o, $A$'dan $B \sqcup C$ koçarpımına giden iki morfizma olan $\iota_1 \circ f$ ve $\iota_2 \circ g$'nin koeşitleyicisidir.

::: example ex:lim-pushouts (Kümelerde, uzaylarda ve gruplarda ileri itmeler)
1. *Kümeler.* $\mathsf{Set}$ içinde $B \sqcup_A C$, $B \sqcup C$ kümesinin, $a \in A$ için $f(a) \sim g(a)$ ile üretilen denklik bağıntısına göre bölüm kümesidir. $f$ ve $g$ ortak bir $A$ alt kümesinin içermeleriyse, $A$ bir kez sayılarak $B$ ile $C$'nin birleşimidir.
2. *Kama toplamları.* $X$ ve $Y$, $x_0$ ve $y_0$ noktalı uzaylar olsun ve $A = \{\ast\}$, $x_0$'a ve $y_0$'a gitsin. $\mathsf{Top}$ içindeki ileri itme, $X \sqcup Y$'nin $x_0$'ı $y_0$'a yapıştıran bölüm uzayıdır. Bu, $X \vee Y$ [[wedge-sum|kama toplamı]]dır (G1, @def:spq-wedge). İki çember için bu, @fig:lim-pushout içindeki sekiz biçimidir.
3. *Yapıştırma uzayları.* $A \subseteq X$ kapalı ve $f \colon A \to Y$ sürekli olsun. $A \to X$ içermesinin ve $f$'nin ileri itmesi, $X \sqcup Y$'nin $a \sim f(a)$ ile bölüm uzayıdır. Bu, $X \cup_f Y$ [[adjunction-space|yapıştırma uzayı]]dır (G1, @def:spq-adjunction). Bir uzaya bir diski sınır çemberi boyunca eklemek bu türden bir ileri itmedir.
4. *Gruplar.* $f \colon H \to G$ ve $g \colon H \to K$ homomorfizma olsun. $\mathsf{Grp}$ içindeki ileri itme, $G \ast K$ serbest çarpımının, $f(h) g(h)^{-1}$ elemanlarının normal kapanışına göre bölüm grubudur. Bu, $G$ ile $K$'nin $H$ üzerinde birleştirilmiş serbest çarpımıdır ve $G \ast_H K$ ile yazılır. $H$ aşikâr ise $G \ast K$ olur.
:::

Grupların ileri itmesi yapıştırmanın cebiridir. G5'teki van Kampen teoremi, yol bağlantılı iki açık kümenin birleşiminin temel grubunun, kesişimleri yol bağlantılı ve taban noktasını içeriyorsa, bu türden bir ileri itme olduğunu söyler. Sekiz biçimi için iki üreteçli serbest grubu, $\mathbb{Z} \ast \mathbb{Z}$'yi verir.

`finlim` paketinin `Pushout` fonksiyonu, $B$'nin elemanlarını $0, \dots, |B| - 1$ olarak, $C$'nin elemanlarını da onlardan sonra numaralandırır. Her $a \in A$ için $f(a)$ ve $|B| + g(a)$ sınıflarını birleştirir. `TestPushout` testi, iki elemanlı iki kümeyi bir noktada yapıştırır ve üç nokta bulur; bu, iki sonlu kümenin kama toplamıdır. Ayrıca $\{0, 1, 2\}$ kümesinin $0$ ve $2$ noktalarını tek noktalı bir kümeye yapıştırır, iki sınıf bulur ve @sec:lim-general kısmındaki genel kolimitin bu diyagramda aynı sayıyı verdiğini kontrol eder.

::: check chk:lim-pullbacks
1. $f, g \colon \mathbb{Z} \to \mathbb{Z}/3$ ikisi de mod $3$ indirgeme olsun. $\mathbb{Z} \times_{\mathbb{Z}/3} \mathbb{Z}$ kümesini $\mathbb{Z}^2$'nin bir alt kümesi olarak betimleyin.
2. $X = \{0, \dots, 5\}$, $Y = \{0, \dots, 3\}$, $Z = \{0, 1, 2\}$ ve $f$, $g$ mod $3$ kalanlar olmak üzere $|X \times_Z Y|$ değerini hesaplayın.
3. $\{1\}$ kümesinin $\{1, 2\}$ ve $\{1, 3\}$ kümelerine içermelerinin $\mathsf{Set}$ içindeki ileri itmesini bulun.
:::
