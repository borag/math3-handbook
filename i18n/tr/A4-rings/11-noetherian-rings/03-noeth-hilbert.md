---
title: Hilbert taban teoremi
source: content/A4-rings/11-noetherian-rings/03-noeth-hilbert.md
source_hash: "674a8e98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Baş katsayıların idealleri

$R$ bir halka ve $I$, $R[x]$ halkasının bir ideali olsun. $a_d \neq 0$ olmak üzere sıfırdan farklı bir $f = a_d x^d + \dots + a_0$ polinomunun derecesi $d$, *baş katsayısı* $a_d$'dir. Her $d \geq 0$ için
$$ L_d(I) = \{ 0 \} \cup \{ \text{şu polinomların baş katsayıları: } I \text{ içinde ve derecesi } d \} . $$

::: lemma lem:noeth-leading (Baş katsayıların idealleri)
Her $L_d(I)$, $R$ halkasının bir idealidir ve $L_0(I) \subseteq L_1(I) \subseteq L_2(I) \subseteq \cdots$.
:::

::: proof
$a, b \in L_d(I)$ ve $r \in R$ olsun. $a$ ve $b$ sıfır değilse, baş katsayıları $a$ ve $b$ olan, derecesi $d$ olan $f, g \in I$ seçin. $f - g$ polinomu $I$ içindedir ve $x^d$ katsayısı $a - b$'dir. $a - b \neq 0$ ise $f - g$ polinomunun derecesi $d$, baş katsayısı $a - b$'dir, yani $a - b \in L_d(I)$. $a - b = 0$ ise yine $a - b \in L_d(I)$. $a = 0$ ya da $b = 0$ olan durumlar da aynıdır, yalnızca $f$ ya da $g$ yerine $0$ alınır. Aynı biçimde $rf \in I$ polinomunun $x^d$ katsayısı $ra$'dır, yani $ra \in L_d(I)$. Böylece $L_d(I)$ bir idealdir. $f \in I$ polinomunun derecesi $d$, baş katsayısı $a$ ise $xf \in I$ polinomunun derecesi $d + 1$'dir ve baş katsayısı aynıdır. Dolayısıyla $L_d(I) \subseteq L_{d+1}(I)$.
:::

::: lean lem:noeth-leading
:::

::: example ex:noeth-leading (Tam sayılarda baş katsayılar)
$\mathbb{Z}[x]$ içinde $I = (4, 2x + 2, x^2 + 3)$ olsun. İlk $L_d(I)$ ideallerini bulalım. $x \mapsto 1$ ile verilen $\mathbb{Z}[x] \to \mathbb{Z}/4$ homomorfizması üç üreteci de sıfırlar, dolayısıyla $I$'yı sıfırlar. Bu yüzden $I$ içindeki bir $c$ sabiti için $4$ modülünde $c \equiv 0$ olur ve $L_0(I) = (4)$ bulunur. $2x + 2$ polinomu $2 \in L_1(I)$ verir. $x + c$ polinomu $I$ içinde olsaydı, $\mathbb{F}_2[x]$ içindeki görüntüsü $x + c$, $I$'nın görüntüsünün içinde olurdu. Bu görüntü $\mathbb{F}_2[x]$ içindeki $(x^2 + 1) = ((x + 1)^2)$ idealidir. Birinci dereceden bir polinom $(x + 1)^2$'nin katı değildir. Bu yüzden $L_1(I) = (2)$. Son olarak $x^2 + 3$ polinomu $1 \in L_2(I)$ verir ve $d \geq 2$ için $L_d(I) = (1)$ olur. Zincir şudur:
$$ (4) \subsetneq (2) \subsetneq (1) = (1) = \cdots , $$
ve @fig:noeth-leading içindeki resim bunu gösterir.
:::

::: figure fig:noeth-leading {fig=a4-noeth-leading width=0.85}
$\mathbb{Z}[x]$ içinde $I = (4, 2x + 2, x^2 + 3)$ için baş katsayıların $L_d(I)$ idealleri. $d$ satırı, $-8$ ile $8$ arasındaki tam sayılardan $L_d(I)$ içinde olanları işaretler. Sağında, $I$ içinde derecesi $d$ olan ve baş katsayısı en küçük pozitif sayı olan bir polinom vardır. Zincir $(4)$'ten $(2)$'ye, sonra $(1)$'e büyür ve $(1)$'de kalır.
:::

## Teorem

Sıradaki teorem **Hilbert taban teoremi**dir (Hilbert's basis theorem). Zincir koşulunun $R$'den $R[x]$'e geçtiğini söyler.

::: theorem thm:noeth-hilbert-basis (Hilbert taban teoremi)
$R$ bir Noether halkası ise $R[x]$ de bir Noether halkasıdır.
:::

::: proof
$I$, $R[x]$ halkasının bir ideali olsun. $I$'nın sonlu üreteçli olduğunu göstereceğiz. @lem:noeth-leading gereğince $L_d = L_d(I)$ idealleri $R$ içinde artan bir zincir oluşturur. $R$ Noether halkası olduğu için zincir durur: her $d \geq N$ için $L_d = L_N$ olacak şekilde bir $N$ vardır. $L_0, \dots, L_N$ ideallerinin her biri sonlu üreteçlidir. Her $d \leq N$ için, $I$ içinde derecesi $d$ olan ve baş katsayıları $L_d$'yi üreten $f_{d,1}, \dots, f_{d,k_d}$ polinomlarını seçin. $J$, bütün $f_{d,j}$ polinomlarının, yani sonlu sayıda polinomun ürettiği ideal olsun. O zaman $J \subseteq I$.

Her $f \in I$ polinomunun $J$ içinde olduğunu, $f$'nin derecesi üzerinden tümevarımla göstereceğiz. $f = 0$ ise $f \in J$. $f \neq 0$ olsun, derecesi $e$, baş katsayısı $a$ olsun ve $I$ içindeki derecesi $e$'den küçük her polinomun $J$ içinde olduğunu varsayın. $d = \min(e, N)$ alın. O zaman $a \in L_e = L_d$, yani $a = r_1 c_1 + \dots + r_k c_k$ yazılır; burada $r_j \in R$'dir, $c_j$ ise $f_{d,j}$'nin baş katsayısıdır ve $k = k_d$'dir. Şu polinom
$$ g = f - x^{e - d} (r_1 f_{d,1} + \dots + r_k f_{d,k}) $$
$I$ içindedir. Çıkarılan polinomun derecesi en çok $e$'dir ve $x^e$ katsayısı $r_1 c_1 + \dots + r_k c_k = a$'dır. Böylece $a x^e$ terimi sadeleşir ve $g$ ya $0$'dır ya da derecesi $e$'den küçüktür. Tümevarım varsayımına göre $g \in J$. Dolayısıyla $f = g + x^{e - d}(\dots)$ polinomu $J$ içindedir. Demek ki $I = J$ sonlu üreteçlidir.
:::

::: lean thm:noeth-hilbert-basis
:::

@ex:noeth-leading örneğinde $N = 2$ alabiliriz ve ispat $4$, $2x + 2$ ve $x^2 + 3$ üreteçlerini geri verir. İspat, ifadeden daha fazlasını gösterir. $R$'nin her idealinin en çok $s$ üreteci varsa bile bu, $R[x]$'in bir idealinin üreteç sayısını sınırlamaz: $k_0 + \dots + k_N$ tane üreteç elde ederiz ve $N$, $I$'ya bağlıdır.

İspat bir inşa değildir. $I$'nın verilen sonsuz bir tanımından $N$'yi ya da $f_{d,j}$ polinomlarını nasıl bulacağımızı söylemez. Bir cisim üzerinde Gröbner tabanları ve Buchberger algoritması ispatı yapıcı hâle getirir. Hesaplama rafı bunları ele alır ve @sec:noeth-dickson ilk adımı atar.

## Çok değişkenli polinomlar

::: corollary cor:noeth-polynomials (Polinom halkaları Noether halkasıdır)
$R$ bir Noether halkası ise $R[x_1, \dots, x_n]$ de öyledir. Özel olarak, bir $F$ cismi için $F[x_1, \dots, x_n]$ ve $\mathbb{Z}[x_1, \dots, x_n]$ birer Noether halkasıdır, bu halkaların her bölüm halkası da öyledir.
:::

::: proof
$R[x_1, \dots, x_n]$ halkası $R[x_1, \dots, x_{n-1}][x_n]$'dir, yani $n - 1$ değişkenli bir polinom halkası üzerinde tek değişkenli bir polinom halkasıdır. @thm:noeth-hilbert-basis ve $n$ üzerinden tümevarımı kullanın. Cisimler ve $\mathbb{Z}$, @prop:noeth-pid gereğince Noether halkasıdır. Bölüm halkaları da @prop:noeth-quotient gereğince Noether halkasıdır.
:::

::: lean cor:noeth-polynomials
:::

Bir $R$ Noether halkasına sonlu sayıda eleman eklenerek elde edilen halkalar bu türdendir. $S$ bir halka olsun ve $R \to S$ bir homomorfizma olsun. $s_1, \dots, s_n \in S$ öyle olsun ki $S$'nin her elemanı, katsayıları $R$'nin görüntüsünde olan, $s_1, \dots, s_n$ cinsinden bir polinom olsun. $S$'ye $R$ üzerinde *sonlu üreteçli bir cebir* diyoruz. $x_i$'yi $s_i$'ye götüren $R[x_1, \dots, x_n] \to S$ homomorfizması örtendir. Bu yüzden $S$, $R[x_1, \dots, x_n]$'in bir bölüm halkasıdır ve $S$ bir Noether halkasıdır.

::: example ex:noeth-algebras (Sonlu üreteçli cebirler)
1. $\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$ ve $\mathbb{Z}[\sqrt{-5}] \cong \mathbb{Z}[x]/(x^2 + 5)$ Noether halkasıdır.
2. $\mathbb{Z}[\tfrac12]$, $\mathbb{Z}$ üzerinde $\tfrac12$ ile üretilir ve $\mathbb{Z}[\tfrac12] \cong \mathbb{Z}[x]/(2x - 1)$'dir. Bir $\mathbb{Z}$-modülü olarak sonlu üreteçli olmasa da Noether halkasıdır.
3. $y^2 = x^3$ eğrisi üzerindeki polinom fonksiyonların $\mathbb{C}[x, y]/(y^2 - x^3)$ halkası bir Noether halkasıdır.
4. $\mathbb{Q}$, $\mathbb{Z}$ üzerinde sonlu üreteçli bir cebir değildir: sonlu sayıda kesrin paydalarında sonlu sayıda asal vardır ve bu kesirlerin polinomlarında paydada başka asal olmaz. Ama $\mathbb{Q}$ bir cisimdir, dolayısıyla bir Noether halkasıdır. Sonuç yeter koşul verir, gerek koşul vermez.
:::

Hilbert teoremi 1890'da, çok değişkenli homojen polinomlar olan formlar için ispatladı [@hilbert1890]. Amacı, bölüm sonundaki notların anlattığı gibi, değişmezler teorisiydi.

::: check chk:noeth-hilbert
1. $\mathbb{Z}[x]$ içinde $I = (2x, x^2)$ için $L_0(I)$, $L_1(I)$ ve $L_2(I)$'yi bulun.
2. $\mathbb{Z}[x, y]/(x^2 - y^3, xy - 1)$ neden bir Noether halkasıdır?
3. @thm:noeth-hilbert-basis ispatında, neden yalnızca $d = N$ için değil, her $d \leq N$ için $L_d$'nin üreteçlerine ihtiyacımız var?
:::
