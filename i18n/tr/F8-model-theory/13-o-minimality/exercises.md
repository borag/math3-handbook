---
title: "Alıştırmalar"
source: content/F8-model-theory/13-o-minimality/exercises.md
source_hash: "b562ea36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $\mathfrak{M}$ o-minimal bir yapıdır ve “tanımlanabilir”, $\mathfrak{M}$ içinde parametrelerle tanımlanabilir demektir.

::: exercise exr:omin-square {level=1}
$\mathbb{R}^2$'nin, $[0, 1]^2$ karesiyle uyumlu olan ve hücre sayısı bulabildiğiniz kadar az olan bir hücre ayrışımını bulun. Kaç hücresi vardır ve bunların kaçı karenin içindedir? $E([0, 1]^2)$'yi bunlardan hesaplayın.
:::

::: exercise exr:omin-which {level=1}
$(\mathbb{Q}, <)$, $(\mathbb{Z}, <)$ ve $(\mathbb{R}, <, \mathbb{Q})$ yapılarından hangileri @def:omin-structure tanımının anlamında o-minimaldir? Üçüncüsünde $\mathbb{Q}$ alt kümesi için bir ad vardır.
:::

::: exercise exr:omin-segment {level=1}
$S = \{(x, x) \in \mathbb{R}^2 : 0 \leq x < 1\}$ olsun. $\dim S$ ve $E(S)$'yi hesaplayın. Sıralı $\mathbb{R}$ cisminde $S$'den $S \cup \{(1, 1)\}$'e tanımlanabilir birebir örten bir dönüşüm var mıdır?
:::

::: exercise exr:omin-two-cuts {level=1}
Yalın $(\mathbb{R}, <)$ sıralamasında tanımlanabilir olan ve @thm:omin-monotonicity teoreminin tam olarak iki kesim noktası gerektirdiği sürekli bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu bulun.
:::

::: exercise exr:omin-subgroup {level=2}
$\mathfrak{M}$, sıralı $(\mathbb{R}, +, <)$ grubunun o-minimal bir zenginleştirmesi olsun.

1. $(\mathbb{R}, +)$'nın tanımlanabilir bir alt grubunun $\{0\}$ ya da $\mathbb{R}$ olduğunu @thm:omin-groups-fields teoremini kullanmadan gösterin.
2. $f \colon \mathbb{R} \to \mathbb{R}$ tanımlanabilir olsun ve bütün $x, y$ için $f(x + y) = f(x) + f(y)$ olsun. Çarpma $\mathfrak{M}$ içinde tanımlanabilirse bütün $x$'ler için $f(x) = f(1) x$ olduğunu gösterin.
:::

::: exercise exr:omin-circle-bijection {level=2}
$[0, 1)$'den birim çembere, sıralı $\mathbb{R}$ cisminde tanımlanabilir birebir örten bir dönüşüm bulun. Sürekli bir tane bulabilir misiniz? Tersi sürekli midir?
:::

::: exercise exr:omin-inverse {level=2}
$f \colon (a, b) \to M$ tanımlanabilir ve kesin artan olsun.

1. $f((a, b))$ üzerindeki $f^{-1}$ ters fonksiyonunun tanımlanabilir ve kesin artan olduğunu gösterin.
2. $f((a, b))$'nin ancak ve ancak $f$ sürekli ise bir aralık olduğunu gösterin.
:::

::: exercise exr:omin-isolated {level=2}
$A \subseteq M$ tanımlanabilir olsun. $J \cap A = \{a\}$ olan bir $J$ aralığı varsa $a \in A$ noktası $A$ içinde *yalıtılmış*tır. $A$'nın yalnızca sonlu sayıda yalıtılmış noktası olduğunu gösterin. $A$'yı bir birleşim olarak veren bir formül kullanmayın.
:::

::: exercise exr:omin-closure {level=2}
Tanımlanabilir bir $X \subseteq M^n$ kümesinin kapanışının tanımlanabilir olduğunu gösterin. Bir hücrenin kapanışı bir hücre midir?
:::

::: exercise exr:omin-boundary {level=2}
$X \subseteq M^2$ tanımlanabilir olsun. $X$'in *sınırı*, $M^2$'nin, çevresindeki her kutu hem $X$ ile hem $M^2 \setminus X$ ile kesişen noktalarının kümesidir.

1. $X$'in sınırının boyutunun en çok $1$ olduğunu gösterin.
2. $\mathbb{R}^2$ içinde, sınırının boyutu $0$ olan açık bir küme verin.
:::

::: exercise exr:omin-two-lines {level=2}
$\mathbb{R}^2$ içinde farklı iki doğru, katsayıları rasyonel olan denklemlerle verilsin. @alg:omin-plane-cells kaç hücre döndürür? Doğruların bütün konumlarını ele alın.
:::

::: exercise exr:omin-rational-plane {level=2}
$\mathbb{Q}^2$'nin tam olarak $2^{13}$ alt kümesinin $(\mathbb{Q}, <)$ içinde, $0$ dışında parametre kullanmadan tanımlanabilir olduğunu gösterin. İpucu: düzlemi $13$ parçaya ayırın ve bir parçanın noktalarını otomorfizmalarla hareket ettirin.
:::

::: exercise exr:omin-sine-integers {level=2}
$\mathfrak{M}$, sıralı $\mathbb{R}$ cisminin, $\mathbb{R}$'nin tamamı üzerindeki sinüsün tanımlanabilir olduğu, o-minimal olması gerekmeyen bir zenginleştirmesi olsun. $\mathbb{Z}$ ve $\mathbb{Q}$'nun $\mathfrak{M}$ içinde tanımlanabilir olduğunu gösterin.
:::

::: exercise exr:omin-same-numbers {level=3}
$\mathfrak{M}$ gerçek kapalı bir cismin o-minimal bir zenginleştirmesi olsun. $X \subseteq M^n$ ve $Y \subseteq M^k$ tanımlanabilir olsun ve $\dim X = \dim Y = 1$, $E(X) = E(Y)$ olsun. Tanımlanabilir birebir örten bir $X \to Y$ dönüşümü olduğunu gösterin. İpucu: bir aralık, iki aralığın ve bir noktanın birleşimidir.
:::

::: exercise exr:omin-real-power {level=3}
$x > 0$ için $g(x) = x^{\sqrt{2}}$ olsun.

1. $g$'nin $\mathbb{R}_{\mathrm{exp}}$ içinde tanımlanabilir olduğunu gösterin. $+$, $\cdot$, $<$ ve $g$ ile $\mathbb{R}$ o-minimal midir?
2. $g$'nin sıralı $\mathbb{R}$ cisminde tanımlanabilir olmadığını gösterin. İpucu: yarı cebirsel bir fonksiyon, bir $P \neq 0$ polinomuyla, bir $(c, \infty)$ aralığında $P(x, g(x)) = 0$ koşulunu sağlar.
3. @thm:omin-miller, 1'deki yapı hakkında ne söyler? İki durumdan hangisinin geçerli olduğunu $g$'nin kendisi belirler mi?
:::

::: exercise exr:omin-circle-group {level=3}
$x, y \in G = [0, 1)$ için $x + y < 1$ ise $x \oplus y$, $x + y$ olsun; aksi hâlde $x + y - 1$ olsun.

1. $(G, \oplus)$'nun, $(\mathbb{R}, +, <)$ içinde tanımlanabilir bir grup olduğunu gösterin.
2. $\oplus$'nun $G$ üzerindeki bilinen topoloji için sürekli olmadığını gösterin.
3. $G$ kümesi üzerindeki hiçbir grup işleminin bu topoloji için sürekli olmadığını gösterin. İpucu: $G$'den bir nokta çıkarın.
4. $G$'den birim çembere, $\oplus$'yu sürekli bir işleme çeviren birebir örten bir dönüşüm bulun.
:::

::: exercise exr:omin-patterns {level=4}
$Z \subseteq M^{m+1}$ tanımlanabilir olsun. Ailenin sonlu bir $F \subseteq M$ kümesi üzerindeki *örüntü*lerinin sayısı, $x \in M^m$ olan farklı $F \cap Z_x$ kümelerinin sayısıdır. Bunun en çok $\lvert F \rvert$'nin bir polinomu olduğunu gösteriyoruz.

1. $p_1 < \dots < p_n$, $F$'nin elemanları olsun. Bir blok, boş olmayan bir $\{p_i, p_{i+1}, \dots, p_j\}$ kümesidir. Yalnızca $Z$'ye bağlı öyle bir $k$ olduğunu gösterin ki her $F \cap Z_x$ en çok $k$ bloğun birleşimi olsun.
2. $F$'nin, $j$ bloğun birleşimi olan ama daha az sayıda bloğun birleşimi olmayan tam olarak $\binom{n+1}{2j}$ alt kümesi olduğunu gösterin.
3. $F$ üzerinde en çok $2 (n+1)^{2k}$ örüntü olduğu sonucuna varın.
4. Şimdi $a \in \mathbb{R}$ için $S_a = \{x \in \mathbb{R} : \sin(ax) > 0\}$ olsun. Bu ailenin, $10^{-1}, \dots, 10^{-n}$ noktalarının kümesi üzerinde $2^n$ örüntünün hepsine sahip olduğunu gösterin. İpucu: $\varepsilon_i \in \{0, 1\}$ olmak üzere $a = \pi (1 + \sum_i \varepsilon_i 10^i)$.
5. O hâlde hangi yapılar o-minimal değildir?
:::

::: exercise exr:omin-two-circles {level=2 compute=true}
İki çemberin yarıçapı $1$, merkezlerinin uzaklığı $d > 0$'dır. $d = 1$, $2$ ve $3$ olmak üzere $(0, 0)$ ve $(d, 0)$ merkezleri için hücreleri saymak üzere `cad` paketini kullanın. Sonra her $d > 0$ için sayıyı elle bulun.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “O-minimal, az sayıda tanımlanabilir küme olması demektir.” Bu hangi anlamda doğrudur ve @thm:omin-wilkie buna karşı ne söyler?
- *Öğretin.* Çemberi alın ve bir arkadaşınıza $1, 3, 5, 3, 1$ sayılarının nasıl ortaya çıktığını ve kapalı diskin Euler karakteristiğinin, kesim noktalarının her seçimi için neden $1$ olduğunu açıklayın.
- Proje: `cad` paketini, katsayıları rasyonel olan seçtiğiniz bir eğri için kullanın; örneğin $y^2 = x^3 + x^2$ ya da $x^4 + y^4 = 1$. Hücreleri çizin ve eğrinin Euler karakteristiğini ikinci bir ayrışımla kontrol edin.
