---
title: "Aynı anda birkaç yer"
source: content/T5-local-fields/01-absolute-values/05-labs-approximation.md
source_hash: "f0607ee7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir sayı için üç dilek

Aşağıdaki üç koşulu sağlayan bir $x$ rasyonel sayısı var mıdır?
$$ \lvert x - 1 \rvert_2 \leq \tfrac18 , \qquad \lvert x - 2 \rvert_3 \leq \tfrac19 , \qquad \lvert x - \tfrac12 \rvert_\infty < \tfrac{1}{100} . $$ {#eq:labs-three-wishes}
İlk ikisi denkliktir: $x \equiv 1 \pmod 8$ ve $x \equiv 2 \pmod 9$. Çin kalan teoremi $x \equiv 65 \pmod{72}$ verir. Ama hiçbir tam sayı $\frac12$'ye yakın değildir. Bir kesir gerekir ve paydası denklikleri bozmamalıdır.

::: example ex:labs-2657 ($\frac{2657}{5329}$ sayısı)
$73 \equiv 1 \pmod{72}$ olduğundan $73^2 = 5329 \equiv 1 \pmod{72}$'dir. Demek ki $m \equiv 65 \pmod{72}$ ise $x = \frac{m}{5329}$ her iki denkliği de sağlar. Bu kesirlerin birinden sonrakine uzaklığı $\frac{72}{5329} \approx 0.0135$'tir. Dolayısıyla $\frac{5329}{2} = 2664.5$'e yakın bir $m \equiv 65 \pmod{72}$ alıyoruz; $m = 65 + 36 \cdot 72 = 2657$ böyle bir sayıdır. Kontrol ediyoruz: $2657 = 8 \cdot 332 + 1 = 9 \cdot 295 + 2$ ve $5329 = 8 \cdot 666 + 1 = 9 \cdot 592 + 1$'dir; $\frac{2657}{5329} = 0.49859\dots$'un $\frac12$'ye uzaklığı ise $0.0015$'ten küçüktür. @fig:labs-approximation üç koşulu gösterir.
:::

::: figure fig:labs-approximation {fig=t5-labs-approximation width=0.95}
$x = \frac{2657}{5329}$ için üç koşul. Üstte: $8$ modülündeki sınıflar; $1$'in sınıfı doludur. Ortada: $9$ modülündeki sınıflar; $2$'nin sınıfı doludur. Altta: gerçek sayı doğrusunun $0.47$'den $0.53$'e kadar olan parçası ve $m \equiv 65 \pmod{72}$ olan $\frac{m}{5329}$ kesirleri. Üçüncü koşulun aralığı kalındır ve içindeki biricik kesir $x$ sayısıdır.
:::

Aynısı her cisim için, farklı yerlerin her sonlu kümesi için ve her doğruluk için olanaklıdır.

## Yerleri ayıran bir eleman

Önce bir yerde büyük, ötekilerde küçük olan bir eleman arıyoruz. $\mathbb{Q}$ ve $\infty, 2, 3$ yerleri için bunu, bu sırayla, $6$, $\frac{3}{10}$ ve $\frac{4}{15}$ sayıları yapar. Örneğin $\frac{3}{10}$'un büyüklükleri $\lvert \frac{3}{10} \rvert_2 = 2$, $\lvert \frac{3}{10} \rvert_3 = \frac13$ ve $\lvert \frac{3}{10} \rvert_\infty = 0.3$'tür. Genel olarak aşağıdaki limit yardım eder.

$x \in K$ için $\lvert x \rvert \neq 1$ olsun. O zaman bütün $m \geq 1$ için $x^m \neq -1$'dir ve $m \to \infty$ için
$$ \frac{x^m}{1 + x^m} \to \begin{cases} 0 & \text{eğer } \lvert x \rvert < 1 , \\ 1 & \text{eğer } \lvert x \rvert > 1 . \end{cases} $$ {#eq:labs-switch}
Birinci durumda büyüklük en çok $\frac{\lvert x \rvert^m}{1 - \lvert x \rvert^m}$'dir ve bu, $0$'a yakınsar. İkinci durumda kesri $y = x^{-1}$ ile $1 - \frac{y^m}{1 + y^m}$ olarak yazıyoruz. Demek ki fonksiyon $0$ ile $1$ arasında bir anahtardır.

::: lemma lem:labs-separate (Tek bir yer için bir eleman)
$\lvert x \rvert_1, \dots, \lvert x \rvert_n$, bir $K$ cismi üzerinde aşikâr olmayan mutlak değerler olsun ve bunların hiçbir ikisi denk olmasın. O zaman $\lvert a \rvert_1 > 1$ ve $i = 2, \dots, n$ için $\lvert a \rvert_i < 1$ olan bir $a \in K$ vardır.
:::

::: proof
$n$ üzerinde tümevarım kullanıyoruz. $n = 1$ için mutlak değer aşikâr değildir, dolayısıyla büyüklüğü $1$'den büyük olan bir eleman vardır.

$n = 2$ olsun. İki mutlak değer denk değildir. Demek ki @prop:padl-equivalent önermesinin 3. maddesi her iki yönde de geçersizdir. Şunları sağlayan $x, y \in K$ vardır:
$$ \lvert x \rvert_1 < 1 , \quad \lvert x \rvert_2 \geq 1 , \qquad \lvert y \rvert_2 < 1 , \quad \lvert y \rvert_1 \geq 1 . $$
O zaman $x \neq 0$'dır ve $a = \frac yx$ için $\lvert a \rvert_1 > 1$ ve $\lvert a \rvert_2 < 1$ olur.

$n \geq 3$ olsun. Tümevarımla $\lvert a \rvert_1 > 1$ ve $2 \leq i \leq n - 1$ için $\lvert a \rvert_i < 1$ olan bir $a$ vardır. $n = 2$ durumu gereğince $\lvert b \rvert_1 > 1$ ve $\lvert b \rvert_n < 1$ olan bir $b$ vardır.

$\lvert a \rvert_n \leq 1$ ise $a^mb$ alıyoruz. Büyüklüğü birinci yerde $1$'den büyüktür, son yerde ise en çok $\lvert b \rvert_n < 1$'dir. $2, \dots, n - 1$ yerlerinde $m \to \infty$ için $0$'a yakınsar, dolayısıyla büyük bir $m$ işe yarar.

$\lvert a \rvert_n > 1$ ise $c_m = \frac{a^m}{1 + a^m}\,b$ alıyoruz. @eq:labs-switch gereğince birinci çarpan $1$ ve $n$ yerlerinde $1$'e, ötekilerde $0$'a yakınsar. Demek ki $\lvert c_m \rvert_1 \to \lvert b \rvert_1 > 1$, $\lvert c_m \rvert_n \to \lvert b \rvert_n < 1$ ve $2 \leq i \leq n - 1$ için $\lvert c_m \rvert_i \to 0$ olur. Yine büyük bir $m$ işe yarar.
:::

::: lean lem:labs-separate
:::

## Teorem

::: theorem thm:labs-weak-approximation (Zayıf yaklaşım)
$K$ bir cisim, $\lvert x \rvert_1, \dots, \lvert x \rvert_n$, $K$ üzerinde hiçbir ikisi denk olmayan, aşikâr olmayan mutlak değerler ve $a_1, \dots, a_n \in K$ olsun. Her $\varepsilon > 0$ için şunu sağlayan bir $x \in K$ vardır:
$$ \lvert x - a_i \rvert_i < \varepsilon \quad \text{şu değerler için: } i = 1, \dots, n . $$ {#eq:labs-weak-approximation}
:::

::: lean thm:labs-weak-approximation
:::

Buna **zayıf yaklaşım teoremi** (weak approximation theorem) denir. Çin kalan teoreminde olduğu gibi, $i$ yerinde $1$'e, öteki bütün yerlerde $0$'a yakın olan $u_i$ elemanlarını arıyoruz. O zaman cevap $\sum_i a_iu_i$'dir.

::: proof
Her $i$ için lemma, $\lvert b_i \rvert_i > 1$ ve bütün $j \neq i$ için $\lvert b_i \rvert_j < 1$ olan bir $b_i \in K$ verir. $m \geq 1$ için şunlar olsun:
$$ u_{i, m} = \frac{b_i^m}{1 + b_i^m} , \qquad x_m = a_1u_{1, m} + \dots + a_nu_{n, m} . $$
$\lvert b_i \rvert_i > 1$ olduğundan paydalar $0$ değildir. @eq:labs-switch gereğince $i$ yerinde $u_{i, m} \to 1$ ve her $j \neq i$ yerinde $u_{i, m} \to 0$ olur. $i$ yerinde şu geçerlidir:
$$ \lvert x_m - a_i \rvert_i \leq \lvert a_i \rvert_i \lvert u_{i, m} - 1 \rvert_i + \sum_{j \neq i} \lvert a_j \rvert_i \lvert u_{j, m} \rvert_i , $$
ve sağ taraf $m \to \infty$ için $0$'a yakınsar. Sonlu sayıda yer vardır, dolayısıyla aynı büyük $m$, @eq:labs-weak-approximation koşulunu hepsi için verir.
:::

::: corollary cor:labs-dense (Cisim çarpımda yoğundur)
$v_1, \dots, v_n$, $K$'nin farklı yerleri, $K_1, \dots, K_n$ de tamlamaları olsun. O zaman $x \mapsto (x, \dots, x)$ altında $K$'nin görüntüsü $K_1 \times \dots \times K_n$'de yoğundur.
:::

::: proof
$(y_1, \dots, y_n)$ çarpımda ve $\varepsilon > 0$ olsun. $K$, $K_i$'de yoğun olduğundan $\lvert y_i - a_i \rvert_i < \frac{\varepsilon}{2}$ olan $a_i \in K$ vardır. Teorem, bütün $i$'ler için $\lvert x - a_i \rvert_i < \frac{\varepsilon}{2}$ olan bir $x \in K$ verir ve o zaman $\lvert x - y_i \rvert_i < \varepsilon$ olur.
:::

::: lean cor:labs-dense
:::

$\mathbb{Q}$ için bu, orada denkliklerle ispatlanan @exr:padl-density alıştırmasıdır. Sonuç, @sec:labs-opening kısmının ikinci sorusunu yanıtlar: sonlu sayıda yer bağımsızdır. Çarpım formülü buna bir çelişki değildir. O, bütün yerlerden söz eder ve denetlemediğimiz yerlerdeki büyüklükler çarpımı $1$ yapar. Örneğimizde $73$ böyle bir yerdir: $\lvert \frac{2657}{5329} \rvert_{73} = 73^2$.

::: pitfall pit:labs-infinitely-many (Yalnızca sonlu sayıda yer ve hepsi farklı)
Sonsuz sayıda yer için teorem yanlıştır. Hiçbir $x$ rasyonel sayısı bütün $p$ asalları için $\lvert x - \frac 1p \rvert_p < 1$ koşulunu sağlamaz, çünkü $x$'in paydasında yalnızca sonlu sayıda asal vardır. Teorem denk iki mutlak değer için de yanlıştır: hiçbir şey hem $\lvert x \rvert_5$ için $0$'a hem de $\lvert x \rvert_5^2$ için $1$'e yakın olamaz.
:::

## Çin kalan teoremiyle karşılaştırma

$A$, kesirler cismi $K$ olan bir Dedekind bölgesi, örneğin $\mathbb{Z}$ ya da $k[t]$ olsun. $A$'nın sıfırdan farklı her $\mathfrak{p}$ asalı, $v_{\mathfrak{p}}$ değerlemesiyle $K$'nin bir yerini verir. Verilen $a_i \in A$ için @prop:dede-crt, $x \equiv a_i \pmod{\mathfrak{p}_i^{n_i}}$ olan bir $x \in A$ bulur. $x$, $A$'da olduğundan listede olmayan bütün asallarda da tamdır. Zayıf yaklaşım bunu vaat etmez. Öte yandan, $\mathbb{Q}$'nun gerçek yeri gibi, $A$'dan gelmeyen yerlere izin verir.

“Zayıf” sözcüğü bu farka işaret eder. Güçlü yaklaşım, listenin dışındaki yerlerin, bizim seçebileceğimiz bir tanesi dışında hepsinde tam olan bir çözüm ister. $\frac{2657}{73^2}$ sayısı için serbest yer $73$'tür. Güçlü yaklaşım, T6'nın incelediği adeller teorisine aittir.

::: check chk:labs-approximation
1. $\lvert a \rvert_3 > 1$, $\lvert a \rvert_2 < 1$, $\lvert a \rvert_5 < 1$ ve $\lvert a \rvert_\infty < 1$ olan bir $a \in \mathbb{Q}$ bulun.
2. $\lvert x \rvert_2 = 8$, $\lvert x \rvert_3 = \frac19$ ve $\lvert x - 100 \rvert_\infty < 10^{-6}$ olan bir $x \in \mathbb{Q}$ var mıdır? Bir hesap değil, teoremi kullanın.
3. @lem:labs-separate lemmasının ispatı, mutlak değerlerin aşikâr olmadığını nerede kullanır?
:::
