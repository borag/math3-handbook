---
title: İleri, geriye doğru ve karma kararlılık
source: content/C3-numerical-linear-algebra/02-backward-stability/04-bks-stability.md
source_hash: "cbc4763d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir algoritma, $y = f(x)$ yerine $\hat{y}$ değerini hesaplar. C1 sonucu iki yolla ölçtü (@def:flp-forward-backward). İleri hata, $\hat{y}$ ile $y$ değerini karşılaştırır. Geri hata, $f(x + \Delta x) = \hat{y}$ olacak şekilde verinin en küçük bağıl değişimi $\Delta x$'tir. A2, bu değişim her $x$ için en çok $c u \lVert x \rVert$ ise algoritmaya geriye doğru kararlı dedi. Buradaki $c$ sabiti problemin boyutuna bağlıdır, $x$'e bağlı değildir (@def:nla-backward-stable). Bölümün açılışındaki @fig:bks-backward-forward iki hatayı çizer.

## Üç tür kararlılık

Geriye doğru kararlılık güçlü bir koşuldur ve bazı iyi algoritmalar bunu sağlamaz. @sec:bks-products içindeki matris çarpımı bunlardan biridir, nitekim @prop:bks-outer-product bunu gösterir. İki daha zayıf kavram bu tür algoritmaları kapsar.

::: definition def:bks-mixed-stable (İleri kararlı ve karma kararlı) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
Bir algoritma $y = f(x)$ için $\hat{y}$ değerini hesaplasın ve $\kappa_f(x)$, $f$ fonksiyonunun $x$ noktasındaki bağıl koşul sayısı olsun (@def:flp-condition-number).

1. Her $x$ için $\lVert \hat{y} - y \rVert \le c \, \kappa_f(x) \, u \lVert y \rVert$ ise algoritma **ileri kararlı**dır (forward stable).
2. Her $x$ için şu koşul sağlanıyorsa algoritma **karma ileri-geri kararlı**dır (mixed forward-backward stable):
$$ \hat{y} + \Delta y = f(x + \Delta x) , \qquad \lVert \Delta y \rVert \le c u \lVert y \rVert , \quad \lVert \Delta x \rVert \le c u \lVert x \rVert . $$ {#eq:bks-mixed}

Burada $c$, problemin boyutuna bağlıdır, $x$'e bağlı değildir.
:::

Yani [[forward-stability|ileri kararlı]] bir algoritma, geriye doğru kararlı bir algoritmanın sahip olacağı ileri hataya sahiptir, ama geri hata koşulu yoktur. [[mixed-stability|Karma ileri-geri kararlı]] bir algoritma, neredeyse doğru veri için neredeyse doğru cevabı verir. Geriye doğru kararlılık, karma kararlılığın $\Delta y = 0$ durumudur. Bir sonraki teorem, $\kappa_f(x) \ge 1$ olduğunda karma kararlılığın ileri kararlılığı gerektirdiğini gösterir. Bu cildin algoritmalarının çoğu geriye doğru kararlıdır ve analiz iki adıma iner: geri hatayı bulun ve onu koşul sayısıyla çarpın.

## Geri hatadan ileri hataya

C1, tek değişkenli bir fonksiyon için “ileri hata ≤ koşul sayısı × geri hata” kuralını ispatladı (@thm:flp-forward-backward). Burada bu kuralı $\mathbb{R}^n$ içindeki veriler ve $\mathbb{R}^m$ içindeki sonuçlar için, iki uzayda da herhangi birer normla veriyoruz.

::: theorem thm:bks-forward-from-backward (Geri hatadan ileri hata) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$f$, $\mathbb{R}^n$ içinde $x \ne 0$ noktasının bir komşuluğunu $\mathbb{R}^m$ içine gönderen, $f(x) \ne 0$ olan ve iki kez sürekli türevlenebilen bir fonksiyon olsun. $J$, onun $x$ noktasındaki Jacobi matrisi olsun. $J$'nin operatör normuyla şu sayıyı tanımlayalım:
$$ \kappa = \frac{\lVert J \rVert \, \lVert x \rVert}{\lVert f(x) \rVert} , $$ {#eq:bks-kappa-jacobian}
$\lVert \Delta x \rVert \le \varepsilon \lVert x \rVert$ ve $\lVert \Delta y \rVert \le \varepsilon' \lVert y \rVert$ olmak üzere $\hat{y} + \Delta y = f(x + \Delta x)$ ise, $f$ ve $x$'e bağlı bir $C$ sabiti vardır ve yeterince küçük $\varepsilon$ için şu eşitsizlik geçerlidir:
$$ \frac{\lVert \hat{y} - y \rVert}{\lVert y \rVert} \le \kappa \, \varepsilon + \varepsilon' + C \varepsilon^2 . $$ {#eq:bks-forward-from-backward}
:::

::: proof
Kalanlı Taylor teoremine göre, $x$ çevresinde bir yuvar ve bir $K$ sabiti vardır; öyle ki yuvar içindeki her $x + h$ için $\lVert f(x + h) - f(x) - J h \rVert \le K \lVert h \rVert^2$ olur. Yeterince küçük $\varepsilon$ için $x + \Delta x$ noktası yuvarın içinde kalır. O zaman şunu buluruz:
$$ \lVert \hat{y} - y \rVert \le \lVert f(x + \Delta x) - f(x) \rVert + \lVert \Delta y \rVert \le \lVert J \rVert \, \lVert \Delta x \rVert + K \lVert \Delta x \rVert^2 + \varepsilon' \lVert y \rVert . $$
$\lVert \Delta x \rVert \le \varepsilon \lVert x \rVert$ eşitsizliğini yerine koyun ve $\lVert y \rVert = \lVert f(x) \rVert$ ile bölün. Bu, $C = K \lVert x \rVert^2 / \lVert f(x) \rVert$ ile @eq:bks-forward-from-backward eşitsizliğini verir.
:::

@eq:bks-kappa-jacobian içindeki $\kappa$ sayısı, seçilen normlar için $f$ fonksiyonunun $x$ noktasındaki bağıl koşul sayısıdır. $f(b) = A^{-1} b$ için bu sayı $\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert A^{-1} b \rVert$ olur ve @prop:cond-matvec içindeki sayıdır. $\Delta y = 0$ için teorem, A2'nin pratik kuralıdır (@eq:nla-rule). $\Delta y \ne 0$ ise teorem, $\kappa \ge 1$ olduğu sürece karma kararlı bir algoritmanın, $u$ cinsinden birinci mertebeden yaklaşık $2c$ sabitiyle ileri kararlı olduğunu gösterir.

## Dış çarpım

İki vektörün dış çarpımı $A = x y^{\mathsf T}$, her eleman için bir çarpma gerektirir; bu yüzden $\lvert \delta_{ij} \rvert \le u$ olmak üzere $\hat{a}_{ij} = x_i y_j (1 + \delta_{ij})$ olur. Bu, her elemanda küçük bir hatadır. Yine de algoritma, yapıdan kaynaklanan bir nedenle geriye doğru kararlı değildir.

::: proposition prop:bks-outer-product (Dış çarpım geriye doğru kararlı değildir) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
Hesaplanan dış çarpım $\lvert \hat{A} - x y^{\mathsf T} \rvert \le u \lvert x \rvert \, \lvert y \rvert^{\mathsf T}$ eşitsizliğini sağlar; bu yüzden ileri kararlı ve karma kararlıdır. Genel olarak $\hat{A}$ rankı bir olan bir matris değildir ve bu durumda $\hat{A} = (x + \Delta x)(y + \Delta y)^{\mathsf T}$ olacak şekilde $\Delta x$ ve $\Delta y$ vektörleri yoktur.
:::

::: proof
İlk ifade $\lvert \hat{a}_{ij} - x_i y_j \rvert = \lvert \delta_{ij} \rvert \, \lvert x_i y_j \rvert$ eşitliğidir. Bu, $\Delta x = 0$ ile ve $E = x y^{\mathsf T} - \hat{A}$ matrisi $\Delta y$ çıktı pertürbasyonunun yerini alacak şekilde @eq:bks-mixed koşulunu verir. İkincisi için çift duyarlığı ve $a = 1 + 2^{-52}$ olmak üzere $x = y = (1, a)$ vektörünü alın. O zaman $a^2 = 1 + 2^{-51} + 2^{-104}$ olur ve bu sayı $1 + 2^{-51}$ değerine yuvarlanır. Öbür üç çarpım kesindir, dolayısıyla şunu buluruz:
$$ \hat{A} = \begin{bmatrix} 1 & a \\ a & 1 + 2^{-51} \end{bmatrix} , \qquad \det \hat{A} = 1 + 2^{-51} - a^2 = -2^{-104} \ne 0 . $$
$(x + \Delta x)(y + \Delta y)^{\mathsf T}$ biçimindeki bir matrisin rankı en çok birdir; $2 \times 2$ ise determinantı 0'dır. Yani $\hat{A}$ bu biçimde değildir.
:::

`TestOuterProduct` testi bu $\hat{A}$ matrisini ve $-2^{-104}$ determinantını kesin aritmetikle hesaplar. Aynı argüman matris çarpımlarına da uygulanır: $\hat{C}$, $AB$ çarpımına eleman eleman yakındır; ama $AB$ düşük rankta olduğunda genel olarak küçük $\Delta A$ ve $\Delta B$ ile $\hat{C} = (A + \Delta A)(B + \Delta B)$ olmaz. Bu yüzden @thm:bks-matmul bir ileri sınırdır ve çarpımın koşullanmasının izin verdiği kadar iyidir.

::: check chk:bks-stability
1. $\mathbb{R}^2$ üzerinde $\infty$-normu ile $f(x) = x_1 - x_2$ için, @eq:bks-kappa-jacobian içindeki $\kappa$ sayısını $x = (1, 1 - 10^{-6})$ noktasında hesaplayın.
2. Hesaplanan toplam $\operatorname{fl}(x_1 + x_2) = (x_1 + x_2)(1 + \delta)$ geriye doğru kararlıdır. Bunu $f(x + \Delta x)$ biçiminde yazın ve @thm:bks-forward-from-backward ile ileri hatasını sınırlayın.
3. @prop:bks-outer-product ispatındaki hesaplanan $\hat{A}$ tersinir mi? Bu, onun rankı bir olan matrislere uzaklığı hakkında ne söyler?
:::
