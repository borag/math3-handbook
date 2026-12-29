---
title: "Hilbert'in on yedinci problemi"
source: content/F8-model-theory/06-real-closed-fields/08-rcfm-hilbert.md
source_hash: "9cadbc40"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Polinomların karelerinin toplamı olan bir polinom hiçbir zaman negatif değildir. Karşıtı iki değişkende yanlıştır ve Hilbert, on yedinci probleminde rasyonel fonksiyonların karelerinin yetip yetmediğini sordu. Artin 1927'de evet cevabını verdi. Tarski teoremiyle cevap birkaç satır sürer.

## Artin'in cevabı

::: theorem thm:rcfm-hilbert (Artin)
$R$ gerçek kapalı bir cisim ve $f \in R[x_1, \dots, x_n]$, bütün $a \in R^n$ için $f(a) \geq 0$ koşulunu sağlayan bir polinom olsun. O zaman $f$, rasyonel fonksiyonların $R(x_1, \dots, x_n)$ cisminde bir kareler toplamıdır. $R = \mathbb{R}$ ise ve $f$'nin katsayıları rasyonelse $f$, $\mathbb{Q}(x_1, \dots, x_n)$ içinde bir kareler toplamıdır.
:::

::: proof
$K = R(x_1, \dots, x_n)$ olsun. Karakteristiği $0$'dır. @cor:rcfm-positive gereğince $K$'nin her sıralamasında $f \geq 0$ olduğunu göstermek yeter. $K$'nin bir $<$ sıralamasında $f < 0$ olduğunu varsayalım. $R$ üzerinde bu, $R$'nin tek sıralamasıdır (@cor:rcfm-intermediate). $S$, $(K, <)$'nin bir gerçek kapanışı olsun (@thm:rcfm-real-closure). O zaman sıralı cisim olarak $R \subseteq S$'dir ve $S$'nin $x_1, \dots, x_n$ elemanları $f(x_1, \dots, x_n) < 0$ koşulunu sağlar. Demek ki $f$'nin katsayıları parametre olmak üzere $\exists y_1 \dots \exists y_n \, f(y_1, \dots, y_n) < 0$ formülü $S$ içinde geçerlidir. @cor:rcfm-decidable sonucunun 2. maddesi gereğince $R \preccurlyeq S$'dir, dolayısıyla formül $R$ içinde geçerlidir. Bu, varsayımla çelişir.

İkinci ifade için $K = \mathbb{Q}(x_1, \dots, x_n)$ ve $f < 0$ olan bir sıralama alın. $\mathbb{Q}$'nun tek bir sıralaması olduğundan, $\mathbb{Q}$ üzerinde bu olağan sıralamadır. $f$'yi, katsayıları tam sayı olacak biçimde pozitif bir tam sayıyla çarpın. O zaman $\exists y \, f(y) < 0$, $(K, <)$'nin bir gerçek kapanışında geçerli olan bir $\mathcal{L}_{\mathrm{or}}$ cümlesidir. @cor:rcfm-decidable sonucunun 1. maddesi gereğince $\mathbb{R}$ içinde geçerlidir ve bu yine bir çelişkidir.
:::

Teoremin cevapladığı soru **Hilbert'in on yedinci problemi**dir (Hilbert's seventeenth problem): $\mathbb{R}^n$ üzerinde negatif olmayan her gerçek polinom, rasyonel fonksiyonların karelerinin bir toplamı mıdır? İspat kareler için bir formül vermez. Zorn lemmasını iki kez kullanır: bir kez sıralama için, bir kez gerçek kapanış için. Teorem, birden çok sıralaması olan sıralı bir cisim için geçerli değildir. Olağan sıralamayla $\mathbb{Q}(\sqrt{2})$ içinde $\sqrt{2}$ sabiti pozitiftir, ama bir kareler toplamı değildir, çünkü öteki sıralamada negatiftir.

## Kareler toplamı olmayan bir polinom

::: proposition prop:rcfm-motzkin (Motzkin polinomu)
$M = x^4 y^2 + x^2 y^4 - 3 x^2 y^2 + 1$ olsun. O zaman gerçek kapalı bir cisimdeki bütün $a, b$ için $M(a, b) \geq 0$'dır, ama $M$, $\mathbb{R}[x, y]$ içinde bir kareler toplamı değildir.
:::

::: proof
Şu özdeşlik vardır:
$$ M \cdot (x^2 + y^2)^2 = x^2 y^2 (x^2 + y^2 + 1)(x^2 + y^2 - 2)^2 + (x^2 - y^2)^2 , $$
bunu iki tarafı bir programla açarak doğruladık. Sağ taraf her yerde $\geq 0$'dır. Demek ki $(a, b) \neq (0, 0)$ ise $M(a, b) \geq 0$'dır ve $M(0, 0) = 1$'dir.

$g_i \in \mathbb{R}[x, y]$ ile $M = \sum_i g_i^2$ olduğunu varsayalım. $d$, $g_i$'lerin en büyük derecesi olsun. $\sum_i g_i^2$'nin $2d$ dereceli kısmı, $g_i$'lerin $d$ dereceli kısımlarının karelerinin toplamıdır. Gerçek polinomların karelerinin toplamı yalnızca hepsi $0$ ise $0$'dır, dolayısıyla bu kısım $0$ değildir ve $2d \leq 6$ olur. Demek ki her $g_i$'nin derecesi en çok $3$'tür. $y = 0$ koyun. O zaman $\sum_i g_i(x, 0)^2 = M(x, 0) = 1$ olur ve aynı akıl yürütme her $g_i(x, 0)$'ın bir sabit olduğunu gösterir. Demek ki hiçbir $g_i$, $k \geq 1$ olan bir $x^k$ tek terimlisi içermez ve aynı biçimde hiçbiri $k \geq 1$ olan bir $y^k$ içermez. Derecesi en çok $3$ olan geri kalan tek terimliler $1$, $xy$, $x^2 y$ ve $x y^2$'dir. Demek ki
$$ g_i = a_i + xy \, h_i , \qquad h_i = b_i + c_i x + d_i y . $$
$g_i^2 = a_i^2 + 2 a_i \, xy \, h_i + x^2 y^2 h_i^2$ içinde $x^2 y^2$ tek terimlisi yalnızca son terimde, $b_i^2$ katsayısıyla geçer. Demek ki $\sum_i g_i^2$ içinde $x^2 y^2$'nin katsayısı $\sum_i b_i^2 \geq 0$'dır. $M$ içinde ise $-3$'tür.
:::

Özdeşlik, $M$'yi rasyonel fonksiyonların dört karesinin toplamı olarak da yazar:
$$ M = \left( \frac{x^2 y \, (x^2 + y^2 - 2)}{x^2 + y^2} \right)^2 + \left( \frac{x y^2 \, (x^2 + y^2 - 2)}{x^2 + y^2} \right)^2 + \left( \frac{x y \, (x^2 + y^2 - 2)}{x^2 + y^2} \right)^2 + \left( \frac{x^2 - y^2}{x^2 + y^2} \right)^2 . $$
Bu, @thm:rcfm-hilbert ile uyuşur ve payda yalnızca orijinde sıfır olur.

@fig:rcfm-motzkin, $M$'nin grafiğini gösterir.

::: figure fig:rcfm-motzkin {fig=f8-rcfm-motzkin width=0.7}
$M(x, y)$ Motzkin polinomunun, bir ızgara üzerinde hesaplanmış, $-1.5 \leq x, y \leq 1.5$ karesi üzerindeki grafiği. $z = 0$ düzlemine dört $(\pm 1, \pm 1)$ noktasında değer ve $M(0, 0) = 1$'dir. Noktalar $(0, 0, 1)$ noktasını ve dört sıfırdan üçünü işaretler. $(1, -1)$ sıfırı ön köşenin arkasında gizlidir. Yüzey $z = 2.5$ yüksekliğinde kesilmiştir, dolayısıyla karenin köşeleri yakınındaki dik kısımlar gösterilmemiştir.
:::

## Karelerin sayısı

Kaç kare gerekir? Pfister, yalnızca değişken sayısına bağlı bir sınır buldu.

::: theorem thm:rcfm-pfister (Pfister)
$f \in \mathbb{R}[x_1, \dots, x_n]$, bütün $a \in \mathbb{R}^n$ için $f(a) \geq 0$ koşulunu sağlasın. O zaman $f$, $\mathbb{R}(x_1, \dots, x_n)$ içinde en çok $2^n$ karenin bir toplamıdır.
:::

Bunu ispatsız ifade ediyoruz [@pfister1967]. İspat kuadratik formlar teorisini kullanır. Motzkin polinomu için $n = 2$'dir ve sınır $4$'tür; bu, yukarıdaki karelerin sayısıdır.

Planlanan C32 cildi, polinomların karelerinin toplamlarını yarı tanımlı programlarla bulur. Bu yöntem $M$'nin kendisini polinomların karelerinin toplamı olarak yazamaz. Ama özdeşliğin gösterdiği gibi, bunu $(x^2 + y^2)^2 M$ için yapabilir. Planlanan F18 cildi, üstel fonksiyonlu cisim gibi, $\mathbb{R}$ üzerindeki daha büyük yapıları inceler. Bölüm 13, bu bölümün tanımlanabilir kümelerinin geometrisini daha genel bir çerçevede, o-minimal yapılarda verir.

::: check chk:rcfm-hilbert

1. $x^2 - 2xy + 2y^2$ ve $x^4 + 1$'i $\mathbb{R}$ üzerinde polinomların karelerinin toplamı olarak yazın.
2. $M(1, 1) = 0$ olduğunu ve $(1, 1)$'in, $M$'nin en küçük değerini aldığı bir nokta olduğunu gösterin.
3. @thm:rcfm-hilbert ispatı, $R$'nin yalnızca sıralı bir cisim değil de gerçek kapalı olduğunu nerede kullanır?
:::
