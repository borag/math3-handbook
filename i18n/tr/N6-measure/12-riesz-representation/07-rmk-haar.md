---
title: Haar ölçüsü
source: content/N6-measure/12-riesz-representation/07-rmk-haar.md
source_hash: "8cd92394"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü, $\mathbb{R}^n$ üzerindeki öteleme altında değişmez ölçüdür (@thm:omeas-translation-unique). Pek çok grup böyle bir ölçü taşır. $(x, y) \mapsto xy$ ve $x \mapsto x^{-1}$ dönüşümlerinin sürekli olduğu bir topolojisi olan bir $G$ grubuna [[topological-group|topolojik grup]] denir. $g \in G$ ve $E \subseteq G$ için $gE = \{gx : x \in E\}$ olsun. $x \mapsto gx$ dönüşümü, tersi $x \mapsto g^{-1} x$ olan bir homeomorfizmadır. Bu yüzden $E$ bir Borel kümesiyse $gE$ de bir Borel kümesidir.

::: definition def:rmk-haar (Haar ölçüsü)
$G$, aynı zamanda yerel kompakt bir Hausdorff uzayı olan bir topolojik grup olsun. $G$ üzerinde sol **Haar ölçüsü** (Haar measure), her $g \in G$ ve her Borel kümesi $E$ için $\mu(gE) = \mu(E)$ koşulunu sağlayan bir $\mu \ne 0$ Radon ölçüsüdür. Sağ Haar ölçüsünde bunun yerine $\mu(Eg) = \mu(E)$ sağlanır.
:::

::: theorem thm:rmk-haar (Haar ölçüsünün varlığı ve tekliği)
Yerel kompakt bir Hausdorff uzayı olan her topolojik grubun bir sol Haar ölçüsü vardır. Herhangi iki sol Haar ölçüsünden biri, diğerinin bir $c > 0$ sabitiyle çarpımıdır.
:::

Bu teoremi ispatlamıyoruz. Alfred Haar ölçüyü 1933'te sayılabilir tabanlı gruplar için kurdu [@haar1933], André Weil ise teoremi bu tür bütün gruplar için ispatladı [@weil1940]. Temel fikir saymaktır. Kompakt bir $K$ ve boş olmayan açık bir $V$ için $(K : V)$, $K$'yi örten $gV$ kümelerinin en küçük sayısı olsun. İçi boş olmayan kompakt bir $K_0$ seçin. $V$ küçüldükçe, $V$ kümeleri uygun seçildiğinde, $(K : V)/(K_0 : V)$ oranları sol değişmez bir içeriğe yakınsar. Bu, kompakt $K$ kümelerinin bir fonksiyonudur, ayrık kümelerde toplamsaldır ve $K_0$'da $1$ değerini alır. Haar ölçüsü bu içerikten kurulur. @exr:rmk-haar1933 alıştırması bunu $\mathbb{R}$ üzerinde hesaplar.

::: proposition prop:rmk-haar-examples (Haar ölçüleri)
1. Lebesgue ölçüsü $m_n$, toplama altında $\mathbb{R}^n$ grubu üzerinde bir Haar ölçüsüdür.
2. Çarpma altında çember grubu $\mathbb{T} = \{z \in \mathbb{C} : |z| = 1\}$ üzerinde, yay uzunluğu $\mu(E) = m(\{t \in [0, 2\pi) : e^{it} \in E\})$ bir Haar ölçüsüdür.
3. Çarpma altında $(0, \infty)$ grubu üzerinde $\mu(E) = \int_E dx/x$ bir Haar ölçüsüdür.
4. Tersinir gerçek $n \times n$ matrislerin oluşturduğu $\mathrm{GL}_n(\mathbb{R})$ grubu üzerinde $\mu(E) = \int_E |\det X|^{-n} \, dX$ hem sol hem sağ Haar ölçüsüdür. Burada $dX$, bütün $n \times n$ matrislerin $\mathbb{R}^{n^2}$ uzayı üzerindeki Lebesgue ölçüsüdür.
:::

::: proof
Her durumda grup, bir $\mathbb{R}^k$ uzayının açık ya da kapalı bir alt kümesidir ve ölçü kompakt kümelerde sonludur. Dolayısıyla ölçü, @thm:rmk-regular gereğince ve ondan sonraki açıklamayla bir Radon ölçüsüdür. Değişmezliği kontrol edelim.

1. Bu, Bölüm 3'te ispatlanan $m_n$ ölçüsünün öteleme altında değişmezliğidir.
2. $g = e^{is}$ ile çarpmak, $t$ açıları kümesini $2\pi$ modülünde $s$ kadar kaydırır. $[0, 2\pi)$ aralığını $2\pi - s$ noktasında iki aralığa bölün ve her parçayı öteleyin. Lebesgue ölçüsü değişmez. @fig:rmk-haar-circle içindeki resim, bir $A$ yayını ve $gA$ görüntüsünü gösterir.
3. $c > 0$ için $E \mapsto \mu(cE)$ ve $\mu$ ölçüleri, $0 < a < b$ olan $[a, b)$ aralıklarında aynıdır, çünkü $\int_{ca}^{cb} dx/x = \log(b/a) = \int_a^b dx/x$. Bu aralıklar boş kümeyle birlikte, $(0, \infty)$ üzerindeki Borel kümelerini üreten bir $\pi$-sistemi oluşturur. $(0, \infty)$ ise ölçüsü sonlu olan $[1/k, k)$ aralıklarının birleşimidir. @prop:salg-sigma-finite-uniqueness gereğince iki ölçü aynıdır. @fig:rmk-haar-multiplicative içindeki resim eşit alanları gösterir.
4. Matris çarpımı ve Cramer kuralıyla verilen ters matris sürekli dönüşümlerdir ve $\mathrm{GL}_n(\mathbb{R})$, $\{\det X \ne 0\}$ açık kümesidir. $A \in \mathrm{GL}_n(\mathbb{R})$ olsun. $\mathbb{R}^{n^2}$ uzayının $T(X) = AX$ doğrusal dönüşümü, $X$'in her $x_j$ sütununu $A x_j$ vektörüne götürür. $X$'in elemanları sütun sütun sıralandığında, bu dönüşümün matrisinin köşegeninde $n$ tane $A$ bloğu vardır, dolayısıyla $\det T = (\det A)^n$ olur. Bölüm 11, doğrusal $T$ dönüşümleri için $m(T(E)) = |\det T| \, m(E)$ eşitliğini ispatlar. Basit fonksiyonlar ve monoton yakınsaklıkla bu, Borel $h \ge 0$ için $\int_{T(E)} h(X) \, dX = |\det T| \int_E h(AY) \, dY$ eşitliğini verir. $h(X) = |\det X|^{-n}$ için şu elde edilir:
$$ \mu(AE) = |\det A|^n \int_E |\det A|^{-n} |\det Y|^{-n} \, dY = \mu(E) . $$
$X \mapsto XA$ dönüşümü, $X$'in her $r$ satırını $rA$ satırına götürür. Bu, $A^{\mathsf T}$ matrisinin sütun olarak alınan $r$ üzerindeki etkisidir. Determinantı $(\det A^{\mathsf T})^n = (\det A)^n$ olur ve aynı hesap $\mu(EA) = \mu(E)$ sonucunu verir.
:::

::: figure fig:rmk-haar-circle {fig=n6-rmk-haar-circle width=0.45}
$\mathbb{T}$ çember grubu, $20^\circ$ açısından $70^\circ$ açısına giden $A$ yayı ve onun $g = e^{i \cdot 110^\circ}$ altındaki $gA$ görüntüsü. İki yayın da uzunluğu $5\pi/18 \approx 0.873$'tür.
:::

::: figure fig:rmk-haar-multiplicative {fig=n6-rmk-haar-multiplicative width=0.95}
$1/x$ fonksiyonunun grafiği ve altında kalan, $a = \frac14, \frac12, 1, 2$ için $[a, 2a]$ üzerindeki bölgeler. Her bölgenin alanı $\int_a^{2a} dx/x = \log 2 \approx 0.693$'tür, dolayısıyla $[a, 2a]$ aralıklarının Haar ölçüsü aynıdır.
:::

Sol ve sağ Haar ölçüleri aynı olmak zorunda değildir. $a > 0$ olmak üzere $x \mapsto ax + b$ dönüşümlerinin grubunda aynı Jacobi determinantı hesabı, sol Haar ölçüsü olarak $da \, db/a^2$ ve sağ Haar ölçüsü olarak $da \, db/a$ ölçüsünü verir. Gruplar üzerindeki harmonik analiz Haar ölçüsünden başlar.

::: check chk:rmk-haar
1. $E = [1, e]$ ve $3E$ kümelerinin $\int_E dx/x$ Haar ölçüsünü bulun.
2. Sayma ölçüsü, toplama altında $\mathbb{Z}$ grubu üzerinde bir Haar ölçüsü müdür?
3. @prop:rmk-haar-examples önermesinin 4. maddesindeki Haar ölçüsünü $n = 1$ için yazın.
:::
