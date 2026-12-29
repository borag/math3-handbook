---
title: Dolu bir yapı
source: content/F8-model-theory/03-ultraproducts/04-ulpr-saturation.md
source_hash: "66d5b8c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir denklem, bir eşitsizlik, üçüncü bir koşul: bir ultraçarpımda, her sonlu parçasının bir çözümü varsa, sonsuz sayıda koşulu aynı anda çözebiliriz. Kompaktlık böyle bir çözümü bir elemanter genişlemede verir (@thm:lsk-compactness). Burada çözüm yapının kendi içindedir.

## İlk çözüm

::: example ex:ulpr-transcendental ($\mathbb{K}$'nin aşkın bir elemanı)
$\mathbb{K}$'nin, tam sayı katsayılı hiçbir $f \neq 0$ polinomunun kökü olmayan bir elemanı var mıdır? Böyle sayılabilir sayıda $f_0, f_1, f_2, \dots$ polinomu vardır, dolayısıyla koşullar $n \in \mathbb{N}$ için $f_n(x) \neq 0$'dır. $\mathbb{F}_p$ içinde bunların hepsini sağlayamayız, çünkü her eleman $x^p - x$ polinomunun bir köküdür. Ama $p$ büyükse birçoğunu sağlayabiliriz. Bir $p$ asalı için $n(p)$, bir $b \in \mathbb{F}_p$ elemanının her $j < n$ için $f_j(b) \neq 0$ koşulunu sağladığı en büyük $n \leq p$ sayısı olsun ve $b(p)$ böyle bir eleman olsun. Sabit bir $n$ için, $p$ baş katsayılarının hiçbirini bölmüyorsa, $f_0, \dots, f_{n - 1}$ polinomlarının $\mathbb{F}_p$ içinde birlikte en çok $d$ kökü vardır; burada $d$ derecelerinin toplamıdır. Dolayısıyla yeterince büyük bütün $p$ için $n(p) \geq n$ olur. Demek ki her $n$ için $\mathbb{K}$ içinde $f_n([b]) \neq 0$ olur ve $[b]$, $\mathbb{Q}$ üzerinde aşkındır.
:::

Genel ispat aynı şeyi yapar: her indiste, büyüyen bir sınıra kadar, olabildiğince çok koşulu sağlar. Buradaki sınır $n \leq p$ idi. Genel durumda sınır ultrafiltreden gelir.

::: definition def:ulpr-countably-incomplete (Sayılabilir tam olmayan ultrafiltre)
$I$ üzerinde bir **sayılabilir tam olmayan ultrafiltre** (countably incomplete ultrafilter), $I$ üzerinde, $U$ içinde $\bigcap_{n \in \mathbb{N}} X_n = \emptyset$ olan $X_0, X_1, X_2, \dots$ kümeleri bulunan bir $U$ ultrafiltresidir.
:::

$X_n$ yerine $X_0 \cap \dots \cap X_n$ koyarsak kümeler yine $U$ içindedir ve kesişimi boş olan, azalan bir $X_0 \supseteq X_1 \supseteq \cdots$ dizisi oluştururlar. O zaman her $i \in X_0$ için, $i$'yi içeren son bir $X_n$ vardır. $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre, $X_n = \{n, n + 1, \dots\}$ ile, sayılabilir tam değildir. Her düzenli ultrafiltre sayılabilir tam değildir: hiçbir indis $E$'nin sonsuz sayıda elemanının içinde değildir, bu yüzden sonsuz sayıda farklı eleman alın. Esas bir ultrafiltre sayılabilir tamdır. Sayılabilir tam olan başka ultrafiltreler büyük kümeler gerektirir ve ZFC aksiyomları böyle ultrafiltrelerin var olduğunu ispatlamaz [@keisler2010, Kısım 5].

## Sayılabilir sayıda koşul

::: theorem thm:ulpr-countable-saturation (Sayılabilir sayıda koşulun ortak bir çözümü vardır)
$\mathcal{L}$ sayılabilir, $U$, $I$ üzerinde sayılabilir tam olmayan bir ultrafiltre ve $\mathfrak{M} = \prod_{i \in I} \mathfrak{M}_i / U$ olsun. $A \subseteq M$ sayılabilir olsun ve $\Sigma(x)$, $x = (x_1, \dots, x_k)$ değişkenlerindeki $\mathcal{L}(A)$-formüllerinden oluşan bir küme olsun. Her sonlu $\Sigma_0 \subseteq \Sigma$ için $M^k$ içinde $\Sigma_0$'ın bütün formüllerini sağlayan bir sıralı varsa, $M^k$ içinde $\Sigma$'nın bütün formüllerini sağlayan bir sıralı vardır.
:::

İspat, @fig:ulpr-saturation içinde görüldüğü gibi, her çarpanda bir çözüm seçer.

::: figure fig:ulpr-saturation {fig=f8-ulpr-saturation width=0.9}
Çözümün seçilmesi. Bir $i$ indisinin üstündeki çubuk $i \in Y_n$ olan $n$ sayılarını gösterir; dolayısıyla ilk $n(i) + 1$ koşulun $\mathfrak{M}_i$ içinde ortak bir çözümü vardır ve $b(i)$ böyle bir çözümdür. Çubuğu verilen bir yüksekliğe ulaşan indisler $U$ içinde bir küme oluşturur. Resim on indis gösterir ve bunlardan birinin çubuğu yoktur.
:::

::: proof
$\mathcal{L}(A)$ sayılabilir olduğundan $\Sigma$ sayılabilirdir. $\Sigma$'nın boş olmadığını varsayabilir ve, belki tekrarlarla, $\Sigma = \{\varphi_0, \varphi_1, \dots\}$ yazabiliriz. $A$'daki her parametre için onu temsil eden bir fonksiyon seçin. Böylece $\varphi_n$, bir $\varphi_n(x, y_n)$ $\mathcal{L}$-formülü ve fonksiyonlardan oluşan bir $a_n$ sıralısı ile $\varphi_n(x, [a_n])$'dir. $X_0 \supseteq X_1 \supseteq \cdots$, $U$ içinde kesişimi boş olan kümeler olsun. $n \in \mathbb{N}$ için şöyle olsun:
$$ Y_n = X_n \cap \lVert \exists x \, (\varphi_0(x, a_0) \wedge \dots \wedge \varphi_n(x, a_n)) \rVert . $$
Hipotez gereğince $\exists x \, (\varphi_0(x, [a_0]) \wedge \dots \wedge \varphi_n(x, [a_n]))$ cümlesi $\mathfrak{M}$ içinde doğrudur, dolayısıyla Łoś teoremi gereğince $Y_n \in U$. Ayrıca $Y_0 \supseteq Y_1 \supseteq \cdots$ olur ve bütün $Y_n$'lerin kesişimi boştur.

Dolayısıyla her $i \in Y_0$ için $i \in Y_n$ olan en büyük bir $n$ vardır. Buna $n(i)$ deyin. Şu koşulu sağlayan bir $b(i) \in M_i^k$ seçin:
$$ \mathfrak{M}_i \models \varphi_0(b(i), a_0(i)) \wedge \dots \wedge \varphi_{n(i)}(b(i), a_{n(i)}(i)) . $$
$i \notin Y_0$ için $b(i)$, $M_i^k$ içinde herhangi bir sıralı olsun. Şimdi $j$'yi sabit tutalım. $i \in Y_j$ ise $n(i) \geq j$ olur, dolayısıyla $\mathfrak{M}_i \models \varphi_j(b(i), a_j(i))$. Bu $i$'lerin kümesi $Y_j$'yi içerir, dolayısıyla $U$ içindedir ve $\mathfrak{M} \models \varphi_j([b], [a_j])$ olur. Bu her $j$ için geçerlidir, dolayısıyla $[b]$ sıralısı $\Sigma$'yı sağlar.
:::

Bölüm 7 bu özelliğe bir ad verir ve onu inceler.

::: example ex:ulpr-cofinal (Hiçbir sayılabilir küme tepeye ulaşmaz)
$\mathfrak{M}$, $(\mathbb{N}, <)$ yapısının $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltreye göre ultrakuvveti olsun. Sayılabilir bir $A \subseteq M$ için, $m \in A$ olmak üzere $x > c_m$ formüllerini alın. Bunlardan alınan herhangi sonlu sayıda formülün ortak bir çözümü vardır, çünkü $\mathfrak{M}$'nin en büyük elemanı yoktur. Dolayısıyla $A$'nın bütün elemanlarının üstünde olan bir $b \in M$ vardır. $(\mathbb{R}, <)$ içinde sayılabilir $\mathbb{N}$ kümesinin üst sınırı yoktur. Demek ki $(\mathbb{R}, <)$, doğrusal sıralamaların sayılabilir tam olmayan bir ultrafiltre üzerindeki bir ultraçarpımına izomorf değildir.
:::

## Ne ters gidebilir

Teoremin ultrafiltre, parametreler ve dil üzerinde birer koşulu vardır. Bunlardan herhangi biri olmadan teorem geçerli olmayabilir.

- *Ultrafiltre.* $U$ esas olsun. $(\mathbb{N}, <)$ yapısının ultrakuvveti $(\mathbb{N}, <)$ ile izomorftur ve $x > 0$, $x > 1$, $x > 2$ ve benzeri koşulların orada ortak bir çözümü yoktur.
- *Parametreler.* $\mathfrak{M}$ sonsuz olsun ve $\Sigma$, her $m \in M$ için $x \neq c_m$ formülünü içersin. Her sonlu parçanın bir çözümü vardır, $\Sigma$'nın ise yoktur.
- *Dil.* $\mathcal{L}$'nin her $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu için bir $c_f$ sabiti olsun. $i \in \mathbb{N}$ için $\mathfrak{M}_i$, evreni $\mathbb{N}$ olan ve $c_f$'nin anlamının $f(i)$ olduğu yapı olsun. $\mathfrak{M}_i$'lerin esas olmayan bir $U$ üzerindeki bir ultraçarpımında her eleman bir sabitin $[f]$ değeridir. Ultraçarpımın sonsuz sayıda elemanı vardır. Dolayısıyla $x \neq c_f$ koşulları sonlu sağlanabilirdir ve, parametreleri olmadığı hâlde, ortak bir çözümleri yoktur.

Son durumda ispat ilk adımda durur: koşullar bir $\varphi_0, \varphi_1, \dots$ listesine konamaz, bu yüzden “en büyük $n$” sözünün bir anlamı yoktur.

::: check chk:ulpr-saturation
1. $\mathfrak{M}$, @ex:ulpr-cofinal örneğindeki gibi olsun ve $d_0 > d_1 > d_2 > \cdots$, $M$'nin $\mathbb{N}$'nin bütün elemanlarının üstünde olan elemanları olsun. $M$'nin, $\mathbb{N}$'nin üstünde ve her $d_n$'nin altında olan bir elemanı var mıdır?
2. İspatta $X_n$ kümelerinin hangi özelliği $n(i)$'nin var olmasını sağlar?
3. $\Sigma$ sonlu olsun. O zaman teoremin $U$ üzerinde bir koşula ihtiyacı var mıdır?
:::
