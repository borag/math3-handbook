---
title: Schröder-Bernstein teoremi
source: content/F1-proofs/10-cardinality/07-schroeder-bernstein.md
source_hash: "197541ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ aralığı $(0, 1)$ aralığına eşgüçlü müdür? Kapalı aralığın iki noktası fazladır ve bire bir örten bir fonksiyon bulmak kolay değildir (@exr:card-closed-open-interval bunu ister). Ama iki yönde bire bir fonksiyonlar bulmak kolaydır: $(0, 1) \to [0, 1]$ içerme fonksiyonu ve $[0, 1]$ aralığından $[\frac14, \frac34] \subseteq (0, 1)$ aralığına giden $x \mapsto \frac{x}{2} + \frac14$ fonksiyonu. Sonlu kümelerde iki yönde bire bir fonksiyon olması, eleman sayılarının eşit olması demektir. Bu kısmın teoremi, aynısının bütün kümeler için geçerli olduğunu söyler.

## Teorem

::: theorem thm:schroeder-bernstein (Schröder-Bernstein teoremi)
$A$ ve $B$ birer küme olsun. $f \colon A \to B$ ve $g \colon B \to A$ bire bir fonksiyonları varsa $A \approx B$ olur. Sembollerle: $A \preceq B$ ve $B \preceq A$ ise $A \approx B$.
:::

::: lean thm:schroeder-bernstein
:::

İspatın fikri, $A$'nın bir kısmında $f$'yi, geri kalanında $g$'nin tersini kullanmaktır. $g$'nin tersi yalnızca $g(B)$ üzerinde tanımlıdır, bu yüzden $A \setminus g(B)$ içindeki elemanlar $f$'yi kullanmak zorundadır. $x$ elemanı $f$'yi kullanıyorsa $g(f(x))$ elemanı da $f$'yi kullanmalıdır: aksi hâlde $x$ ile aynı yere, $g^{-1}(g(f(x))) = f(x)$ elemanına giderdi. Bu durum bir elemanlar zincirini $f$'yi kullanmaya zorlar ve ispat bu zincirleri toplar.

::: proof
$A$'nın $C_0, C_1, C_2, \dots$ alt kümelerini özyinelemeyle tanımlayalım:
$$ C_0 = A \setminus g(B), \qquad C_{n + 1} = g(f(C_n)) , $$
ve $C = \bigcup_{n \in \mathbb{N}} C_n$ olsun. $h \colon A \to B$ fonksiyonunu şöyle tanımlayalım:
$$ h(x) = \begin{cases} f(x) & \text{eğer } x \in C, \\ g^{-1}(x) & \text{eğer } x \notin C. \end{cases} $$
Burada $g^{-1}(x)$, $g(b) = x$ olan tek $b \in B$ elemanı demektir. Bu eleman vardır, çünkü $x \notin C$ ise $x \notin C_0$ olur, yani $x \in g(B)$ olur. Tektir, çünkü $g$ bire birdir. Demek ki $h$ bir fonksiyondur. $h$'nin bire bir örten olduğunu ispatlayalım.

Bire bir. $x, y \in A$ ve $h(x) = h(y)$ olsun. $x, y \in C$ ise $f(x) = f(y)$ olur, dolayısıyla $x = y$ olur. $x, y \notin C$ ise $g^{-1}(x) = g^{-1}(y)$ olur ve $g$ uygulanırsa $x = y$ bulunur. $x \in C$ ve $y \notin C$ olduğunu varsayalım. O zaman $f(x) = g^{-1}(y)$ olur, yani $y = g(f(x))$ olur. Bir $n$ için $x \in C_n$ olduğundan $y \in g(f(C_n)) = C_{n + 1} \subseteq C$ buluruz, bu bir çelişkidir. $x \notin C$, $y \in C$ durumu da aynıdır.

Örten. $b \in B$ olsun ve $A$'nın $g(b)$ elemanına bakın. $g(b) \notin C$ ise $h(g(b)) = g^{-1}(g(b)) = b$ olur. $g(b) \in C$ ise bir $n$ için $g(b) \in C_n$ olur. Burada $n \neq 0$ olur, çünkü $g(b) \in g(B)$ ve $C_0 = A \setminus g(B)$ kümesidir. Böylece $g(b) \in C_n = g(f(C_{n - 1}))$ olur, yani bir $x \in C_{n - 1}$ için $g(b) = g(f(x))$ olur. $g$ bire bir olduğundan $b = f(x)$ olur ve $x \in C$ olduğundan $h(x) = f(x) = b$ olur.
:::

İspat hiçbir seçim yapmaz: $C$ kümesi ve $h$ fonksiyonu kurallarla verilir. Bu yüzden teorem seçim aksiyomu olmadan geçerlidir.

::: example ex:card-sb-shift (Bir kaydırma için ispat)
$A = B = \mathbb{N}$ ve $f(n) = g(n) = n + 1$ olsun. İkisi de bire birdir ve teorem bir bire bir örten fonksiyon verir, oysa birim fonksiyon zaten böyledir. İspat başka bir tane kurar. Burada $g(B) = \{1, 2, 3, \dots\}$ olduğundan $C_0 = \{0\}$ olur. Sonra $C_1 = g(f(\{0\})) = \{2\}$, $C_2 = \{4\}$ ve $C_n = \{2n\}$ olur. Yani $C$, çift sayıların kümesidir. $h$ fonksiyonu çift sayılarda $f$, tek sayılarda $g^{-1}$ gibidir:
$$ h(x) = \begin{cases} x + 1 & \text{eğer } x \text{ çiftse}, \\ x - 1 & \text{eğer } x \text{ tekse}. \end{cases} $$
Bu fonksiyon 0 ile 1'i, 2 ile 3'ü, 4 ile 5'i ve böyle devam ederek yer değiştirir. @fig:schroeder-bernstein-chains iki bire bir fonksiyonu ve $h$ fonksiyonunu çiziyor.
:::

::: figure fig:schroeder-bernstein-chains {fig=f1-schroeder-bernstein-chains width=1.0}
$\mathbb{N}$ üzerinde $f(n) = g(n) = n + 1$ için ispat. (a) $f$'nin okları $A$'dan $B$'ye doğru aşağı, $g$'nin okları $B$'den $A$'ya doğru yukarı gider. Renkli $C$ elemanları, $g$'nin değer olarak almadığı eleman olan $C_0 = \{0\}$ ile başlar ve $g \circ f$'yi izler. (b) $h$ bire bir örten fonksiyonu: $C$ üzerinde $f$'yi izler, $C$ dışında $g$'yi geriye doğru izler.
:::

## Teoremi kullanmak

Teorem sayesinde iki kümenin aynı büyüklükte olduğunu ispatlamak için iki bire bir fonksiyon yeter ve bire bir fonksiyon bulmak çoğu zaman bire bir örten fonksiyon bulmaktan kolaydır.

::: example ex:card-closed-open (Kapalı ve açık aralıklar)
Girişteki iki bire bir fonksiyon, $(0, 1) \to [0, 1]$ ve $[0, 1] \to (0, 1)$, @thm:schroeder-bernstein ile $[0, 1] \approx (0, 1)$ verir. @ex:card-interval-line ile $[0, 1] \approx \mathbb{R}$ olur. Aynı biçimde, birden çok noktası olan her aralık $\mathbb{R}$'ye eşgüçlüdür.
:::

::: example ex:card-reals-power-set (Doğru ve doğal sayıların alt kümeleri)
$\mathbb{R} \approx \mathcal{P}(\mathbb{N})$ olduğunu gösterelim. Bir yönde, @sec:diagonal-argument $\{0, 1\}^{\mathbb{N}}$ kümesinden $[0, 1)$ aralığına bire bir bir fonksiyon verir, dolayısıyla @cor:card-power-nat-uncountable ile $\mathcal{P}(\mathbb{N}) \preceq \mathbb{R}$ olur. Öbür yönde, her $x$ gerçek sayısını $\{q \in \mathbb{Q} \mid q < x\}$ kümesine, yani $\mathbb{Q}$'nun bir alt kümesine gönderin. $x < y$ ise $x < q < y$ olan bir rasyonel sayı $q$ vardır (N1, Bölüm 1 bunu ispatlar) ve $q$, $y$'nin kümesindedir ama $x$'in kümesinde değildir. Böylece fonksiyon bire birdir ve $\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$ olur. Son olarak $\mathbb{Q} \approx \mathbb{N}$ olduğundan (@exr:card-equinumerous-power) $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$ olur. Teoremle $\mathbb{R} \approx \mathcal{P}(\mathbb{N})$ bulunur.
:::

::: example ex:card-pairs-sb (Eşleme formülü olmadan ikililer)
$n \mapsto (n, 0)$ fonksiyonu bire bir bir $\mathbb{N} \to \mathbb{N} \times \mathbb{N}$ fonksiyonudur. $(m, n) \mapsto 2^m 3^n$ fonksiyonu da asal çarpanlara ayrılışın tekliği sayesinde bire bir bir $\mathbb{N} \times \mathbb{N} \to \mathbb{N}$ fonksiyonudur. Böylece teoremle, @prop:card-pairing formülü olmadan $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ olur.
:::

::: pitfall pit:card-sb-two-directions
Teorem her yönde bir bire bir fonksiyon ister. Aynı yönde iki bire bir fonksiyon hiçbir şey ispatlamaz. $\mathbb{N} \to \mathbb{R}$ içerme fonksiyonu ve $n \mapsto -n$ fonksiyonu $\mathbb{N}$'den $\mathbb{R}$'ye giden iki bire bir fonksiyondur, ama $\mathbb{N} \not\approx \mathbb{R}$ olur. Teoremi uygulamadan önce iki bire bir fonksiyonu tanım ve değer kümeleriyle birlikte yazın.
:::

::: pitfall pit:card-sb-inverse-domain
İspatta $g^{-1}(x)$, bire bir örten bir fonksiyonun tersi değildir, çünkü $g$ örten olmak zorunda değildir. Yalnızca $x \in g(B)$ için tanımlıdır. İspat, $g^{-1}(x)$ kullanılmadan önce $C$ dışındaki her $x$'in $g(B)$ içinde olduğunu kontrol etmelidir ve bunu $C_0 \subseteq C$ ile yapar.
:::

::: check chk:card-sb
1. @ex:card-sb-shift örneğinde $h(6)$ ve $h(7)$ değerlerini hesaplayın.
2. $A = B = \mathbb{N}$, $f(n) = 2n$ ve $g(n) = 2n$ olsun. $C_0$, $C_1$ ve $C_2$ kümelerini hesaplayın.
3. $\mathbb{N}$ ile $\mathbb{Z}$ arasında iki yönde bire bir fonksiyonlar verin.
:::
