---
title: "Rank boyuttur"
source: content/F8-model-theory/10-morley-rank/07-morr-rank-dimension.md
source_hash: "6dbe69f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, güçlü minimal bir kümede Morley rankının boyut olduğunu ve ailelerde hesaplanabildiğini ispatlar.

::: lemma lem:morr-algebraic-rank (Cebirsel bileşenler)
$b$ ve $c$, $\mathfrak{M}$ içinde $c \in \operatorname{acl}(A \cup b)$ olan sıralılar olsun. O zaman $\operatorname{MR}(b, c / A) = \operatorname{MR}(b / A)$ olur.
:::

::: proof
$A$ üzerindeki $\theta(x, y)$, $(b, c)$ için geçerli olsun ve $\theta(x, y')$'yi en çok $m$ tane $y'$ sıralısının sağladığını söylesin. Her $\varphi(x) \in \operatorname{tp}(b/A)$ formülü için $\varphi(x) \wedge \theta(x, y)$'nin kümesinin, $\varphi$'nin kümesinin bir alt kümesi üzerinde sonlu lifleri vardır. Demek ki @prop:morr-rank-rules önermesinin 6. maddesi gereğince rankı en çok $\operatorname{MR}(\varphi)$'dir ve “$\leq$” çıkar. Her $\psi(x, y) \in \operatorname{tp}(b, c / A)$ için $\exists y \, \psi(x, y)$ formülü $\operatorname{tp}(b/A)$ içindedir ve 5. madde gereğince rankı en çok $\operatorname{MR}(\psi)$'dir. Demek ki “$\geq$” çıkar.
:::

::: theorem thm:morr-rank-dimension (Rank boyuttur)
$D$, $\mathfrak{M}$ içinde, $A \subseteq M$ üzerinde tanımlı güçlü minimal bir küme ve $a \in D^n$ olsun. O zaman şu geçerlidir:
$$ \operatorname{MR}(a / A) = \dim(a / A) . $$
Özel olarak $\operatorname{MR}(D^n) = n$ ve $\operatorname{MD}(D^n) = 1$ olur. Tanımlanabilir bir $X \subseteq D^n$ kümesi boş değilse ve $A$ üzerinde tanımlıysa, $\operatorname{MR}(X)$, $X$ içindeki bir $a$ sıralısının, bir elemanter genişlemede alınmak üzere, en büyük $\dim(a/A)$ değeridir.
:::

::: proof
Bir elemanter genişlemede iki yan da değişmez. Bu yüzden $\mathfrak{M}$'nin sonsuz bir $\kappa > \lvert A \rvert$ için $\kappa$-doygun olduğunu varsayarız (@cor:mtyp-saturated-size). O zaman her $k$ ve her sonlu $F \subseteq M$ için $D$ içinde $A \cup F$ üzerinde bağımsız sıralı $k$-liler vardır.

*Adım 1: $\operatorname{MR}(a/A) \geq \dim(a/A)$.* $k = \dim(a/A)$ olsun. Bütün $A$ ve $n$ için, $k$ üzerinde tümevarım kullanırız. $k = 0$ durumu geçerlidir. $k \geq 1$ olsun. Sıra değiştirildikten sonra $a_1 \notin \operatorname{acl}(A)$ olur ve o zaman $\dim(a / A \cup a_1) = k - 1$'dir. $X$, $A$ üzerinde, $a$'yı içeren bir küme olsun. $c \in D$ için $X_c = \{x \in X : x_1 = c\}$ olsun. Tümevarımla $\operatorname{MR}(X_{a_1}) \geq k - 1$ olur. @lem:morr-independent-type gereğince her $c \in D \setminus \operatorname{acl}(A)$'nın $A$ üzerindeki tipi $a_1$'inkiyle aynıdır. Demek ki @prop:morr-rank-invariant gereğince $\operatorname{MR}(X_c) \geq k - 1$ olur. Böyle sonsuz sayıda $c$ vardır ve $X_c$ kümeleri ayrıktır. Demek ki $\operatorname{MR}(X) \geq k$ olur.

*Adım 2: $\operatorname{MR}(a/A) \leq \dim(a/A)$ ve $D^k$'nin rankı $k$, derecesi $1$'dir.* $k$ üzerinde tümevarım kullanırız. $k = 0$ için $D^0$ kümesi tek bir noktadır. Bütün $j < k$ için $\operatorname{MR}(D^j) \leq j$ olduğunu varsayalım. $D$ içindeki bir $c$ sıralısı ve bir $B \supseteq A$ kümesi için $\dim(c/B) = j$ olsun; $c$'nin bileşenleri arasında bir $c'$ tabanı alınsın. $j < k$ ise @lem:morr-algebraic-rank gereğince $\operatorname{MR}(c / B) = \operatorname{MR}(c' / B) \leq \operatorname{MR}(D^j) \leq j$ elde ederiz. $X_0, X_1 \subseteq D^k$, $F$ sonlu olmak üzere $B = A \cup F$ üzerinde tanımlı, ayrık tanımlanabilir kümeler olsun. $B$ üzerinde bağımsız bütün sıralı $k$-lilerin $B$ üzerindeki tipi aynıdır, dolayısıyla iki kümeden biri, diyelim $X_0$, böyle hiçbir sıralı içermez. Demek ki $X_0$'daki her sıralının $B$ üzerindeki tipinin rankı en çok $k - 1$'dir ve sıralı, $B$ üzerinde, rankı en çok $k - 1$ olan bir kümenin içindedir. Bu kümelerden sonlu sayıda uygun küme $X_0$'ı birlikte örter: yoksa $X_0$'ın formülü ve bütün bu formüllerin değillemeleri $B$ üzerinde bir kısmi tip oluşturur ve $\mathfrak{M}$'nin bir sıralısı onu gerçeklerdi. Demek ki $\operatorname{MR}(X_0) \leq k - 1$ olur. O hâlde $D^k$, rankı en az $k$ olan ayrık iki tanımlanabilir küme içermez. Bu, $\operatorname{MR}(D^k) \leq k$ ve adım 1 ile birlikte $k$ rankını ve $1$ derecesini verir. $\operatorname{MR}(c/B) \leq j$ eşitsizliği artık $j = k$ için de geçerlidir.

*Son ifade.* @prop:morr-type-formula önermesinin 2. maddesi gereğince $X$, bir genişlemede, $\operatorname{MR}(a/A) = \operatorname{MR}(X)$ olan bir $a$ sıralısı içerir ve $X$ içindeki hiçbir sıralının $A$ üzerindeki rankı daha büyük değildir.
:::

::: proposition prop:morr-rank-definable (Ailelerde rank)
$D$, $A \subseteq M$ üzerinde güçlü minimal ve $\psi(x, y)$, $D^n$ içindeki $x = (x_1, \dots, x_n)$ ile $A$ üzerinde bir formül olsun. Her $k \in \mathbb{N}$ için $A$ üzerinde öyle bir $\delta_k(y)$ formülü vardır ki $\mathfrak{M}$'nin her $\mathfrak{N}$ elemanter genişlemesinde ve $N$ içindeki her $b$ için şu geçerlidir:
$$ \mathfrak{N} \models \delta_k(b) \iff \operatorname{MR}(\psi(x, b)) \geq k . $$
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $k = 0$ için $\exists x \, \psi$ alın. $n = 1$ olsun. $k = 1$ için koşul, $\psi(x, b)$'nin sonsuz sayıda çözümü olduğunu söyler. @prop:morr-sm-tests önermesinin 3. maddesi gereğince bu, yalnızca $\psi$'ye bağlı bir $m$ sayısı için, $m$'den çok çözüm olmasıyla aynıdır. $k \geq 2$ için yanlış bir formül alın.

İddia $n$ için geçerli olsun ve $\psi$'nin değişkenleri $x_1, x'$ olsun; burada $x' = (x_2, \dots, x_{n+1})$'dir. $X$, $\psi(x_1, x', b)$'nin kümesi, $X_c$ de onun $x_1 = c$ olan parçası olsun. $k \geq 1$ için, ancak ve ancak aşağıdakilerden biri geçerliyse $\operatorname{MR}(X) \geq k$ olduğunu öne sürüyoruz:

1. $\operatorname{MR}(X_c) \geq k$ olan bir $c$ vardır ya da
2. $\operatorname{MR}(X_c) \geq k - 1$ olan sonsuz sayıda $c$ vardır.

İki koşulun her biri $\operatorname{MR}(X) \geq k$ verir; ikincisi, $X_c$ kümeleri ayrık olduğu için verir. Tersine, $\operatorname{MR}(X) \geq k$ olsun. @thm:morr-rank-dimension gereğince bir genişlemede $\dim(a / A \cup b) \geq k$ olan bir $a \in X$ vardır. $a_1 \in \operatorname{acl}(A \cup b)$ ise $\dim(a / A \cup b \cup a_1) \geq k$ olur ve $c = a_1$, 1. koşulu sağlar. Değilse bu boyut en az $k - 1$'dir. $\{c : \operatorname{MR}(X_c) \geq k - 1\}$ kümesi tümevarımla $A \cup b$ üzerinde tanımlanabilirdir ve $a_1$'i içerir. Demek ki sonsuzdur; bu da 2. koşuldur.

Tümevarımla $\delta'_k(x_1, y)$ ve $\delta'_{k-1}(x_1, y)$ formülleri $\operatorname{MR}(X_c) \geq k$ ve $\operatorname{MR}(X_c) \geq k - 1$'i ifade eder. $n = 1$ durumu “sonsuz sayıda $c$”yi ifade eder. Demek ki iki koşul $b$ hakkında bir formülle verilir.
:::

İspat bir hesaplama yoludur: kümeyi ilk koordinatına göre kesin, liflerin ranklarını bulun ve her ranktaki lifleri sayın. Başka teorilerde $\operatorname{MR}(\psi(x, b)) \geq k$ olan $b$'lerin kümesi tanımlanabilir olmayabilir. @ex:morr-minimal-not-strongly örneğinde “$b$'nin sınıfı sonsuzdur” birinci mertebeden bir koşul değildir.

::: corollary cor:morr-transcendence-degree (Rank aşkınlık derecesidir)
$K$ cebirsel kapalı bir cisim, $k \subseteq K$ bir alt cisim ve $a \in K^n$ olsun. O zaman şu geçerlidir:
$$ \operatorname{MR}(a / k) = \operatorname{trdeg}_k k(a_1, \dots, a_n) . $$
:::

::: proof
$K$ cismi güçlü minimaldir (@ex:morr-sm-examples). @thm:acfm-closure gereğince $\operatorname{acl}(k \cup B)$ kümesi, $k(B)$ cismi üzerinde cebirsel olan elemanlardan oluşur. Demek ki $k$ üzerinde bağımsız, $k$ üzerinde cebirsel bağımsız demektir ve $\{a_1, \dots, a_n\}$'nin bir tabanı, $k(a_1, \dots, a_n)$'nin $k$ üzerinde bir aşkınlık tabanıdır. Şimdi @thm:morr-rank-dimension teoremini kullanın.
:::

::: example ex:morr-cubic (Bir doğru üzerinde bir eğri)
$X = \{(x, y) \in \mathbb{C}^2 : y^2 = x^3 - x\}$ olsun. $x$'e izdüşüm $\mathbb{C}$ üzerine örtendir. $x$ üzerindeki lifin iki noktası vardır; yalnızca $x = 0, 1, -1$ üzerinde bir noktası vardır (@fig:morr-fibers). Demek ki @prop:morr-rank-rules önermesinin 6. maddesi gereğince $\operatorname{MR}(X) = \operatorname{MR}(\mathbb{C}) = 1$ olur. İkinci yol cisimleri kullanır: $(x, y) \in X$ ise ve $x$, $\mathbb{Q}$ üzerinde aşkınsa, $y$, $\mathbb{Q}(x)$ üzerinde cebirseldir ve $\mathbb{Q}(x, y)$'nin aşkınlık derecesi $1$'dir.
:::

::: figure fig:morr-fibers {fig=f8-morr-fibers width=0.72}
$y^2 = x^3 - x$'in gerçek doğru üzerindeki gerçek noktaları. $\mathbb{C}$ içinde her $x$'in üzerinde eğrinin bir ya da iki noktası vardır. Gerçek resimde boş lifler vardır; örneğin $y$'nin iki değerinin gerçek olmadığı $x = \frac{1}{2}$ üzerinde.
:::

$k$ üzerinde indirgenemez kapalı bir $V$ kümesi için, bir noktanın en büyük aşkınlık derecesi, $V$'nin cebirsel geometrideki boyutudur.

::: check chk:morr-rank-dimension

1. $D$ güçlü minimal olsun. $\{(x, y, z) \in D^3 : x = y \text{ ya da } y = z\}$ kümesinin rankını ve derecesini bulun.
2. $a = (\pi, \pi^2, \sqrt{2}) \in \mathbb{C}^3$ için $\operatorname{MR}(a/\mathbb{Q})$'yu hesaplayın.
3. $X_b = \{(x, y) \in \mathbb{C}^2 : b x = b y^2\}$ olsun. Hangi $b$ için $\operatorname{MR}(X_b) \geq 2$ olur? @prop:morr-rank-definable ispatındaki iki koşulu izleyin.
:::
