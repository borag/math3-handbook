---
title: Alıştırmalar
source: content/N3-real-analysis/09-baire/exercises.md
source_hash: "722f2075"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:baire-nowhere-dense-sets {level=1}
Verilen uzayda hangi kümelerin hiçbir yerde yoğun olmayan küme olduğunu belirleyin.

1. $\mathbb{R}$ içinde $\{ 1/n : n \ge 1 \} \cup \{ 0 \}$ kümesi.
2. $\mathbb{R}$ içinde $\mathbb{Q} \cap [0, 1]$ kümesi.
3. $\mathbb{R}$ içinde, ondalık açılımında $5$ basamağı bulunmayan, $[0, 1]$ aralığındaki sayıların kümesi.
4. $\mathbb{R}^2$ içinde, $f \colon \mathbb{R} \to \mathbb{R}$ sürekli fonksiyonunun grafiği $\{ (x, f(x)) : x \in \mathbb{R} \}$.
5. $\mathbb{R}^2$ içinde ve kendi içinde birim çember $\{ (x, y) : x^2 + y^2 = 1 \}$.
:::

::: exercise exr:baire-meagre-sets {level=1}
1. $\mathbb{Q}$ ile Cantor kümesinin birleşiminin $\mathbb{R}$ içinde birinci kategoriden olduğunu gösterin. Demek ki birinci kategoriden bir küme yoğun ve sayılamaz olabilir.
2. $[0, 1]$ aralığının $\mathbb{R}$ içinde birinci kategoriden olmadığını gösterin.
3. $\mathbb{R} \times \{0\}$ kümesi $\mathbb{R}^2$ içinde birinci kategoriden midir? $\mathbb{Q} \times \mathbb{R}$ kümesi $\mathbb{R}^2$ içinde birinci kategoriden midir?
:::

::: exercise exr:baire-g-delta-forms {level=1}
Her kümeyi $\mathbb{R}$'nin açık kümelerinin sayılabilir bir kesişimi olarak ve, mümkün olduğunda, $\mathbb{R}$'nin kapalı kümelerinin sayılabilir bir birleşimi olarak yazın.

1. $[0, 1]$ kapalı aralığı.
2. $(0, 1)$ açık aralığı.
3. $\{ 1/n : n \ge 1 \}$ kümesi.
4. $\mathbb{R} \setminus \{ 1/n : n \ge 1 \}$ kümesi.
:::

::: exercise exr:baire-continuity-points-examples {level=1}
Aşağıdaki her $\mathbb{R} \to \mathbb{R}$ fonksiyonunun süreklilik noktalarının kümesini bulun ve onu bir $G_\delta$ kümesi olarak yazın.

1. Rasyonel sayılarda $x$'e, irrasyonel sayılarda $0$'a eşit olan $f(x) = x \, \mathbf{1}_{\mathbb{Q}}(x)$ fonksiyonu.
2. $x \ne 0$ için $\sin(1/x)$'e, $0$'da $0$'a eşit olan fonksiyon.
3. $\mathbf{1}_{[0, 1)}$ fonksiyonu.
:::

::: exercise exr:baire-closed-sets {level=2}
$X$ bir metrik uzay olsun.

1. $X$'in kapalı bir kümesinin ancak ve ancak içi boşsa hiçbir yerde yoğun olmayan bir küme olduğunu gösterin.
2. Açık bir $U$ kümesinin $\overline{U} \setminus U$ sınırının hiçbir yerde yoğun olmayan bir küme olduğunu gösterin.
3. Bir kümenin ancak ve ancak kapanışı hiçbir yerde yoğun olmayan bir kümeyse hiçbir yerde yoğun olmayan bir küme olduğunu gösterin ve içi boş olduğu hâlde hiçbir yerde yoğun olmayan bir küme olmayan bir küme bulun.
:::

::: exercise exr:baire-real-line {level=2}
@thm:baire-category teoremini kullanmadan, $\mathbb{R}$'nin hiçbir yerde yoğun olmayan $A_1, A_2, \dots$ kümelerinin sayılabilir bir birleşimi olmadığını ispatlayın. İpucu: $I_n \cap A_n = \varnothing$ olacak biçimde, uzunlukları pozitif olan $I_1 \supseteq I_2 \supseteq \cdots$ kapalı sınırlı aralıklarını seçin ve iç içe aralıklar özelliğini (@prop:reals-nested-intervals) kullanın.
:::

::: exercise exr:baire-irrationals {level=2}
1. $\mathbb{R} \setminus \mathbb{Q}$ kümesinin bir $G_\delta$ kümesi olduğunu ve bir $F_\sigma$ kümesi olmadığını gösterin.
2. $\{ x \in \mathbb{R} : x \sqrt 2 \notin \mathbb{Q} \}$ kümesinin yoğun bir $G_\delta$ kümesi olduğunu gösterin.
3. Yalıtılmış noktası olmayan, boş olmayan bir tam metrik uzayın sayılabilir yoğun bir kümesinin $G_\delta$ kümesi olmadığını gösterin.
:::

::: exercise exr:baire-dense-g-delta {level=2}
$X$, yalıtılmış noktası olmayan, boş olmayan bir tam metrik uzay olsun ve $G$, $X$'in yoğun bir $G_\delta$ kümesi olsun.

1. $G$'nin sayılamaz olduğunu gösterin. İpucu: $G = \{ g_1, g_2, \dots \}$ ise $G$'yi $X \setminus \{g_n\}$ yoğun açık kümeleriyle kesiştirin.
2. $X$'in iki yoğun $G_\delta$ kümesinin kesişiminin yoğun bir $G_\delta$ kümesi olduğunu gösterin.
3. $\mathbb{R}$'nin hiçbir $G_\delta$ alt kümesinin hem yoğun hem sayılabilir olmadığını ve her açık aralığın $\mathbb{R}$'nin yoğun bir $G_\delta$ kümesiyle kesişiminin sayılamaz olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:baire-quotients-compute {level=2 compute=true}
@alg:baire-difference-quotients için, `examples/N3/weierstrass` paketi gibi bir program kullanın.

1. $a = \tfrac12$ ve $b = 3$ ile ve $a = \tfrac12$ ve $b = 13$ ile Weierstrass fonksiyonu için, $\tfrac13$'e en yakın, $46$ ikili basamaklı ikili noktada $k = 4, \dots, 40$ için $Q_k$ değerlerini hesaplayın. $\log_2 Q_k$ değerlerinin eğimlerini bulun ve bunları $1 - \log 2/\log b$ ile karşılaştırın.
2. Takagi fonksiyonu için $0$ noktasında ve bir ikili noktaya yuvarlanmış $\tfrac{3}{10}$ noktasında $Q_k$ değerlerini hesaplayın. $0$'daki büyümeyi N1'deki $D_n = n$ eğimleriyle açıklayın.
3. $f(x) = x^2$ için $\tfrac12$ noktasında $Q_k$ değerlerini hesaplayın ve büyük $k$ için değerlerin neden $1 + 2^{-k}$ ile uyuşmaz olduğunu açıklayın.
:::

::: exercise exr:baire-lean {level=2 lean=true}
Bu olguları Mathlib ile Lean 4'te ifade edin. Mathlib `Dense s`, `IsOpen s` ve `IsGδ s` yazar, bir Baire uzayı için de `BaireSpace X` yazar.

1. Tam bir metrik uzayda, yoğun açık kümelerden oluşan bir dizinin kesişimi yoğundur.
2. İrrasyonel sayıların kümesi $\mathbb{R}$'nin bir $G_\delta$ kümesidir.
3. $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonunun sürekli olduğu noktaların kümesi bir $G_\delta$ kümesidir.
4. Düzgün sınırlılık ilkesi, yani @thm:baire-uniform-boundedness teoreminin 1. maddesi.
:::

::: lean exr:baire-lean
:::

::: exercise exr:baire-hamel {level=3}
Bir $V$ vektör uzayının Hamel tabanı, $V$'nin her vektörünün $B$'nin vektörlerinin sonlu bir doğrusal bileşimi olarak tek bir biçimde yazılabildiği bir $B$ kümesidir.

1. $V$, sayılabilir bir $e_1, e_2, \dots$ Hamel tabanı olan bir Banach uzayı olsun. $e_1, \dots, e_n$ vektörlerinin gerdiği $V_n$ uzayının kapalı ve içinin boş olduğunu gösterin. İpucu: @cor:nsp-finite-dim sonucunu kullanın ve bir yuvar içeren bir alt uzayın bütün uzay olduğunu gösterin.
2. Sayılabilir bir Hamel tabanı olan bir Banach uzayının sonlu boyutlu olduğunu sonuç olarak çıkarın.
3. Polinomlar uzayında onu bir Banach uzayı yapan hiçbir normun olmadığını sonuç olarak çıkarın.
:::

::: exercise exr:baire-monotone {level=3}
$[0, 1]$ içindeki rasyonel $c < d$ için $M_{c,d}$, $[c, d]$ üzerinde artan olan $f \in C[0, 1]$ fonksiyonlarının kümesi olsun.

1. $M_{c,d}$ kümesinin $C[0, 1]$ içinde kapalı olduğunu gösterin.
2. $M_{c,d}$ kümesinin içinin boş olduğunu gösterin. İpucu: dik eğimli küçük bir testere dişi ekleyin.
3. $C[0, 1]$ içinde bir aralık üzerinde monoton olan fonksiyonların birinci kategoriden bir küme oluşturduğunu sonuç olarak çıkarın.
:::

::: exercise exr:baire-c-one-meagre {level=3}
$C^1[0, 1]$, $[0, 1]$ üzerinde (uçlarda tek yanlı) sürekli bir türevi olan $C[0, 1]$ fonksiyonlarının kümesi olsun.

1. $n \ge 1$ için, her $s, t$ için $|f(t) - f(s)| \le n |t - s|$ olan fonksiyonların $L_n$ kümesinin $C[0, 1]$ içinde kapalı ve içinin boş olduğunu gösterin.
2. @thm:baire-nowhere-differentiable teoremini kullanmadan, $C^1[0, 1]$ kümesinin $C[0, 1]$ içinde birinci kategoriden olduğunu sonuç olarak çıkarın.
3. $C^1[0, 1]$, $C[0, 1]$ içinde yoğun mudur?
:::

::: exercise exr:baire-smooth {level=3}
$f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonunun her mertebeden türevi olsun ve her $x$ için $f^{(n)}(x) = 0$ olacak biçimde bir $n \ge 0$ bulunduğunu varsayın.

1. $A_n = \{ x : f^{(n)}(x) = 0 \}$ kümelerinin kapalı olduğunu ve $\mathbb{R}$'yi örttüğünü gösterin.
2. $f$'nin, uzunluğu pozitif olan bir aralıkta bir polinomla çakıştığını sonuç olarak çıkarın.
3. Polinom parçalarının yoğun olduğunu gösterin: her açık aralık, üzerinde $f$'nin bir polinom olduğu bir aralık içerir.
:::

::: exercise exr:baire-one-sided {level=4 source=banach1931}
$R_n$, bir $x \in [0, 1 - \tfrac1n]$ noktasının her $h \in (0, \tfrac1n]$ için $|f(x + h) - f(x)| \le n h$ koşulunu sağladığı $f \in C[0, 1]$ fonksiyonlarının kümesi olsun.

1. $R_n$ kümesinin kapalı olduğunu ve içinin boş olduğunu gösterin.
2. $[0, 1)$'in bir noktasında sonlu sağ türevi olan her fonksiyonun bir $R_n$ kümesinde yer aldığını gösterin.
3. $[0, 1)$'in hiçbir noktasında sonlu sağ türevi olmayan fonksiyonların $C[0, 1]$'in rezidüel bir kümesini oluşturduğunu sonuç olarak çıkarın.
:::

::: exercise exr:baire-holder {level=4 source=hardy1916}
$0 < a < 1$, $b > 1$ ve $ab > 1$ olsun, $W$, @eq:baire-weierstrass ile verilen fonksiyon olsun ve $\alpha = \log(1/a)/\log b$ olsun; böylece $0 < \alpha < 1$ olur.

1. Bir $C$ sabiti için, her $x$ ve $0 < |h| \le 1$ olan her $h$ için $|W(x + h) - W(x)| \le C |h|^\alpha$ olduğunu gösterin. İpucu: seriyi $b^{-m} \le |h| < b^{1-m}$ koşulunu sağlayan $m$ indisinde ikiye ayırın ve $k < m$ olan terimler için ortalama değer teoremini kullanın.
2. $b$, $ab > 1 + \tfrac{3\pi}{2}$ koşulunu sağlayan tek sayı olan bir tam sayı olsun. @prop:baire-weierstrass-function önermesinin ispatındaki $y_m$ noktalarını kullanarak, hiçbir $x$ ve hiçbir $\beta > \alpha$ için, $x$'e yakın her $t$ için geçerli bir $|W(t) - W(x)| \le C |t - x|^\beta$ sınırı bulunmadığını gösterin.
:::

::: exercise exr:baire-class-one-closed {level=4 source=baire1899}
$X$ tam bir metrik uzay olsun ve $f \colon X \to \mathbb{R}$ olsun.

1. $f$ birinci Baire sınıfından olsun. $X$'in boş olmayan her kapalı $F$ alt kümesi için, $f$'nin $F$ üzerindeki kısıtlamasının bir süreklilik noktası olduğunu gösterin.
2. $E$, Cantor kümesinin $C_n$ aşamalarını oluşturan aralıkların uç noktalarının kümesi olsun. $\mathbf{1}_E$ fonksiyonunun $\mathbb{R}$ üzerinde birinci Baire sınıfından olmadığını gösterin.
3. Baire, 1. maddenin karşıtını $X = \mathbb{R}$ için ispatladı. Bunu kullanarak Thomae fonksiyonunun birinci Baire sınıfından olduğunu gösterin.
:::
