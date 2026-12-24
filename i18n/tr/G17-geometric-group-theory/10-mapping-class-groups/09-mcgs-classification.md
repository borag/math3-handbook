---
title: Üç tür dönüşüm sınıfı
source: content/G17-geometric-group-theory/10-mapping-class-groups/09-mcgs-classification.md
source_hash: "b3ecba2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dönüşüm sınıfını tekrar tekrar uygularsak ne olur? Simit üzerinde cevabı iz verir (@fig:mcgs-classes).

::: proposition prop:mcgs-torus-classes (Simidin sınıfları) {lean="none: not in Mathlib"}
$M \in \mathrm{SL}(2, \mathbb{Z})$ matrisinin izi $t$ olsun ve $M \neq \pm 1$ olsun.

1. $|t| < 2$ ise $M$'nin mertebesi $3$, $4$ ya da $6$ olur; bunlar sırasıyla $t = -1, 0, 1$ değerlerine karşılık gelir.
2. $|t| = 2$ ise $\pm M$, $k \neq 0$ olmak üzere $T_a^k$ ile eşleniktir. Bu yüzden $M$'nin mertebesi sonsuzdur ve $M$ bir eğimi korur.
3. $|t| > 2$ ise $M$'nin özdeğerleri, işaretleri $t$'nin işareti olmak üzere $\pm\lambda, \pm\frac1\lambda$ sayılarıdır; burada $\lambda = \frac12(|t| + \sqrt{t^2 - 4}) > 1$ irrasyoneldir. Hiçbir $M^k$, $k \neq 0$, kuvveti bir eğimi korumaz.
:::

::: proof
Cayley ve Hamilton teoremi gereğince $M^2 = tM - 1$ olur.

1. $t = 0$ için $M^2 = -1$ elde ederiz. $t = \mp 1$ için $M^2 \pm M + 1 = 0$ elde ederiz, dolayısıyla $M^3 = \pm 1$ olur.
2. $\pm M$ matrislerinden birinin $1$ özdeğeri vardır ve buna ait, elemanlarının ortak böleni olmayan bir $v \in \mathbb{Z}^2$ özvektörü vardır. Bir $N \in \mathrm{SL}(2, \mathbb{Z})$ matrisi $v$'yi $\binom10$ vektörüne gönderir ve $N(\pm M)N^{-1}$, determinantı $1$ olan ve $\binom10$ vektörünü sabit bırakan bir matristir.
3. Formül $x^2 - |t|x + 1 = 0$ denklemini çözer. $(|t| - 1)^2 < t^2 - 4 < t^2$ olduğundan kök irrasyoneldir. $M^k$ bir eğimi korursa $\mathbb{Z}^2$ içinde, özdeğeri $\pm1$ olan bir özvektörü vardır. Ama özdeğerleri $\pm\lambda^k$ ve $\pm\lambda^{-k}$ sayılarıdır.
:::

::: figure fig:mcgs-classes {fig=g17-mcgs-classes width=1.0}
Birim kare ve üç matris altındaki görüntüsü. (a) İzi $1$ ve mertebesi $6$ olan $T_aT_b$. (b) İzi $2$ olan ve $\frac10$ eğimini koruyan $T_a$. (c) İzi $3$ olan $T_aT_b^{-1}$. Bu matris, kesikli çizgiyle gösterilen yönlerden birini $2.618$ çarpanıyla uzatır, öbürünü aynı çarpanla kısaltır.
:::

Üçüncü durumda dönüşüm, özvektörler boyunca alınan koordinatlarda $(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y)$ olur. Başka yüzeylerde birkaç istisnai noktaya izin vermemiz gerekir.

::: definition def:mcgs-pseudo-anosov (Sözde Anosov dönüşüm sınıfı)
$S$ kapalı olsun. $S$ üzerinde bir düz yapı, sonlu bir $Q \subset S$ kümesinden ve $S \setminus Q$'dan $\mathbb{R}^2$'ye giden, geçişleri $v \mapsto \pm v + w$ biçiminde olan haritalardan oluşur. $Q$'nun bir noktasının çevresindeki açı, $k \geq 3$ olmak üzere $k\pi$'dir; işaretli noktalarda $k = 1$ ya da $k = 2$ olmasına da izin verilir. $Q$'yu koruyan ve bir düz yapının haritalarında, $\lambda > 1$ olmak üzere $(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y) + w$ biçiminde olan bir homeomorfizma içeren dönüşüm sınıfına **sözde Anosov dönüşüm sınıfı** (pseudo-Anosov mapping class) denir. $\lambda$ sayısı bu sınıfın *uzatma çarpanı*dır.
:::

Demek ki $|t| > 2$ olan matrisler simidin sözde Anosov sınıflarıdır ve uzatma çarpanları önermedeki $\lambda$'dır.

::: example ex:mcgs-four-points (Dört işaretli noktalı küre)
$\mathbb{T}$'nin $x \mapsto -x$ dönüşümü, $2x = 0$ olan dört noktayı sabit bırakır. Bölüm uzayı dört işaretli noktalı bir küredir ve $\mathbb{T}$ bu noktaların dışında onu iki kez örter. $\bar a$ ve $\bar b$, $v = \frac14$ ve $u = \frac14$ doğrularının görüntüleri olsun. Bunlar iki kez kesişir ve $i(\bar a, \bar b) = 2$ olur. $\bar a$'nın ters görüntüsü $v = \frac14$ ve $v = \frac34$ doğrularından oluşur. Bu yüzden $T_{\bar a}$ burgusu, paralel eğriler boyunca iki burguya yükselir. Bu yükseltme $(u, v) \mapsto (u + \varphi(v), v)$ biçimindedir; burada $\varphi$ tek fonksiyondur ve $\varphi(v + 1) = \varphi(v) + 2$ olur. $\varphi(v)$'yi bir doğru parçası üzerinde $2v$'ye taşıyın. Yol üzerindeki bütün dönüşümler $x \mapsto -x$ ile değişmelidir ve dört noktayı sabit bırakır, çünkü $\varphi(0) = 0$ ve $\varphi(\frac12) = 1$ olur. Dolayısıyla $T_{\bar a}$, $T_a^2$ tarafından indüklenir ve aynı şekilde $T_{\bar b}$, $T_b^2$ tarafından indüklenir. Buna göre $T_{\bar a}T_{\bar b}^{-1}$, $T_a^2T_b^{-2} = \begin{pmatrix} 5 & 2 \\ 2 & 1 \end{pmatrix}$ tarafından indüklenir. Simidin haritaları küre üzerinde, dört noktanın her birinde açısı $\pi$ olan bir düz yapı verir. Bu yüzden bu çarpım sözde Anosov'dur ve uzatma çarpanı $3 + 2\sqrt2 = 5.828$ olur.
:::

Bir $f$ dönüşüm sınıfı, bir $k \geq 1$ için $f^k = 1$ ise *periyodik*tir. Ayrık, esaslı, ikişer ikişer izotop olmayan eğrilerden oluşan ve $f$'nin izotopi farkıyla permüte ettiği, boş olmayan sonlu bir küme varsa $f$ *indirgenebilir*dir.

::: theorem thm:mcgs-nielsen-thurston (Nielsen, Thurston; yalnız ifade) {lean="none: not in Mathlib"}
$S$ kapalı ve $\chi(S \setminus P) < 0$ olsun. $\operatorname{Mod}(S)$ içindeki her sınıf periyodik, indirgenebilir ya da sözde Anosov'dur. Bir sözde Anosov sınıf ne periyodiktir ne de indirgenebilirdir.
:::

Thurston bu teoremi geometrik bir ispatla duyurdu [@thurston1988]. İspatlar, $S$ üzerindeki hiperbolik yapıların uzayı gibi, elimizde olmayan araçlar kullanır [@farbmargalit2012].

::: check chk:mcgs-classification
1. $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$ hangi tür bir sınıftır? Uzatma çarpanını hesaplayın.
2. $a, b$, $S_2$ üzerinde ayrık esaslı eğriler olsun. $T_aT_b$ hangi türdendir?
:::
