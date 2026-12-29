---
title: "Stein manifoldları"
source: content/N15-several-complex-variables/10-stein-manifolds/03-stei-stein.md
source_hash: "b1c1cce5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir manifold üzerindeki fonksiyonlardan ne isteriz? Noktaları ayırmalı, her noktada koordinat vermeli ve bir dizinin her kompakt kümeden ne zaman çıktığını bize göstermelidirler. Son istek için @def:dhol-hull tanımındaki örtüyü kullanırız. Bir $X$ karmaşık manifoldunun kompakt bir $K \ne \emptyset$ alt kümesi için
$$ \hat K_X = \bigl\{x \in X : |f(x)| \le \max_K |f| \text{, şu fonksiyonların hepsi için: } f \in \mathcal{O}(X)\bigr\} , $$ {#eq:stei-hull}
ve $\hat\emptyset_X = \emptyset$ olsun. @prop:dhol-hull önermesindeki gibi örtü $X$'te kapalıdır, daha büyük bir $K$'nin örtüsü daha büyüktür ve kompakt bir örtü kendi örtüsüdür.

::: definition def:stei-stein (Stein manifoldu) {lean="none: not in Mathlib"}
$n$ boyutlu bir $X$ karmaşık manifoldunun şu üç özelliği varsa ona **Stein manifoldu** (Stein manifold) denir.

1. *Holomorf dışbükeydir:* her kompakt $K \subseteq X$ için $\hat K_X$ kompakttır.
2. *Fonksiyonlar noktaları ayırır:* $X$'teki $x \ne y$ için $f(x) \ne f(y)$ olan bir $f \in \mathcal{O}(X)$ vardır.
3. *Fonksiyonlar koordinat verir:* her $x \in X$ için, $(f_1, \dots, f_n)$, $x$ yakınında bir harita olacak biçimde $f_1, \dots, f_n \in \mathcal{O}(X)$ vardır.
:::

@thm:hsev-inverse gereğince üçüncü özellik, $f_1, \dots, f_n$'nin $x$'teki diferansiyellerinin doğrusal bağımsız olduğunu söyler. Bir Stein manifoldunun sonsuz çoklukta bileşeni olabilir. $n = 0$ için sayılabilir ayrık bir kümedir ve böyle her küme Stein'dır: değerleri $\infty$'a giden bir fonksiyon bütün örtülerin sonlu olduğunu gösterir.

::: proposition prop:stei-examples (Stein manifoldlarının kaynakları) {lean="none: rests on def:stei-stein"}
1. Açık bir $\Omega \subseteq \mathbb{C}^n$ kümesi ancak ve ancak bir holomorfluk bölgesiyse bir Stein manifoldudur.
2. Bir Stein manifoldunun kapalı bir altmanifoldu bir Stein manifoldudur.
3. İki Stein manifoldunun çarpımı bir Stein manifoldudur.
4. $n \ge 1$ boyutlu bir Stein manifoldunun kompakt bileşeni yoktur.
:::

::: proof
1. $\mathbb{C}^n$'nin koordinatları her $\Omega$ için 2. ve 3. özellikleri verir. 1\. özellik, @thm:dhol-cartan-thullen gereğince holomorfluk bölgesi olmaya denktir.
2. $Y \subseteq X$, $k$ boyutlu ve kapalı, $K \subseteq Y$ kompakt olsun. $X$ üzerindeki fonksiyonlar $Y$'ye kısıtlanır. Demek ki $\hat K_Y \subseteq \hat K_X \cap Y$'dir; bu kompakt bir kümedir ve $\hat K_Y$ onda kapalıdır. Kısıtlamalar $Y$'nin noktalarını ayırır. $x \in Y$'de $X$'in fonksiyonlarının diferansiyelleri $X$'in teğet uzayının dualini gerer. Demek ki kısıtlamaları $Y$'nin teğet uzayının dualini gerer ve bunların $k$ tanesi orada bağımsızdır.
3. $K \subseteq X \times Y$ kompakt, izdüşümleri $K_1$ ve $K_2$ olsun. İki değişkenin yalnızca birine bağlı fonksiyonlar, $K$'nin örtüsünün $K_1$ ile $K_2$'nin örtülerinin çarpımının içinde olduğunu gösterir. Farklı iki nokta bir bileşende farklıdır. $X$ ve $Y$ üzerindeki fonksiyonlardan gelen haritalar birlikte çarpımın bir haritasıdır.
4. Kompakt bir bileşen üzerinde @prop:stei-constant gereğince bütün fonksiyonlar sabittir ve $n \ge 1$ için bu, 2. özellikle çelişir.
:::

Demek ki $\mathbb{C}^N$'nin her kapalı altmanifoldu Stein'dır. Özel olarak bu, her pürüzsüz *afin cebirsel manifold* için, yani bir altmanifold oluşturuyorsa polinomların ortak sıfırları için geçerlidir. $\{zw = 1\}$ eğrisi bir örnektir. 4\. madde gereğince $n \ge 1$ olan $\mathbb{P}^n$, pozitif boyutlu simitler ve Hopf yüzeyi Stein değildir. $\mathbb{C}^2 \setminus \{0\}$ manifoldu Stein değildir, çünkü bir holomorfluk bölgesi değildir.

::: example ex:stei-conic (Bir koniğin tümleyeni)
$q(z) = z_0^2 + z_1^2 + z_2^2$ ve $X = \mathbb{P}^2 \setminus \{q = 0\}$ olsun. $\mathbb{P}^2$ manifoldunun sabitlerden başka fonksiyonu yoktur. $X$ üzerinde ise şu altı fonksiyon vardır:
$$ S_{jk}(z) = \frac{z_jz_k}{q(z)} , \qquad 0 \le j \le k \le 2 . $$ {#eq:stei-conic}
$z$'yi bir sayıyla çarparsak bunlar değişmez. Üç özelliği kontrol ederiz. $j > k$ için $S_{jk} = S_{kj}$ koyalım.

- *Örtüler.* Bütün $j$'ler için $K$ üzerinde $|S_{jj}| \le c$ olsun. $\hat K_X$'in bir noktasının $|z| = 1$ olan bir temsilcisi vardır ve orada $1 = \sum_j |z_j|^2 \le 3c|q(z)|$'dir. $\{|z| = 1, |q(z)| \ge 1/(3c)\}$ kümesi kompakttır, $X$'teki görüntüsü de öyledir. Bu görüntü $\hat K_X$'i içerir.
- *Noktalar ve koordinatlar.* $\sum_j S_{jj} = 1$'dir. Demek ki her noktada en az bir $S_{jj}$ $0$ değildir, yani $z_j \ne 0$'dır. O noktanın yakınında $k \ne j$ olan $z_k/z_j = S_{jk}/S_{jj}$ bölümleri bir haritadır. Diferansiyelleri $S_{jk}$'lerin diferansiyellerinin bileşimleridir, dolayısıyla bunların ikisi bağımsızdır. Bütün $S_{jk}$'ler iki noktada uyuşuyorsa bu bölümler de uyuşur ve noktalar eşittir.

Demek ki $X$ Stein'dır. $S = (S_{jk})$ dönüşümü $X$'i, $S^2 = S$ olan ve izi $1$ olan simetrik matrislerin kümesi üzerine götürür. Gerçekten de böyle bir matrisin rankı 1'dir, dolayısıyla $v^Tv = 1$ olmak üzere $vv^T$'dir ve $[v]$ noktasından gelir.
:::

## Çokyüzlülerle bir tüketme

$X$ üzerindeki teoremleri, $X$'in parçalarını kutulara gömerek ispatlayacağız.
$$ Q = \{\zeta \in \mathbb{C} : |\operatorname{Re}\zeta| \le 1, \ |\operatorname{Im}\zeta| \le 1\} $$ {#eq:stei-square}
kapalı kare, $sQ$ bu karenin $s > 0$ ile ölçeklenmişi ve $sQ^\circ$ onun iç noktaları kümesi olsun.

::: proposition prop:stei-polyhedra (Çokyüzlülerle tüketme) {lean="none: rests on def:stei-stein"}
$X$ bir Stein manifoldu olsun. $X$'te şunları sağlayan açık $P_\nu$ ve kompakt $K_\nu$ kümeleri, $\nu \ge 1$, vardır:
$$ P_\nu \subseteq K_\nu \subseteq P_{\nu + 1} , \qquad \bigcup_\nu P_\nu = X . $$
Her $\nu$ için şu özellikleri taşıyan açık bir $U \supseteq K_\nu$ kümesi ve bir $F = (f_1, \dots, f_N) \in \mathcal{O}(X)^N$ dönüşümü vardır.

1. $K_\nu = \{x \in U : F(x) \in Q^N\}$ ve $P_\nu = \{x \in U : F(x) \in (Q^\circ)^N\}$'dir.
2. $B = (\tfrac{3}{2}Q^\circ)^N$ olsun. $F$ dönüşümü $P' = \{x \in U : F(x) \in B\}$'yi biholomorf olarak açık $B$ kutusunun kapalı bir altmanifoldu üzerine götürür.
3. $K_\nu$'nün her komşuluğu, bir $s > 1$ için $\{x \in U : F(x) \in (sQ^\circ)^N\}$ kümesini içerir.
:::

$K_\nu$ kümesi, $U$'da $|\operatorname{Re} f_j| \le 1$ ve $|\operatorname{Im} f_j| \le 1$ eşitsizlikleriyle verilen bir *çokyüzlüdür*. $X$'te aynı eşitsizliklerin $U$ dışında da çözümleri olabilir. Böyle bir durumu @fig:stei-polyhedron içinde görüyorsunuz.

::: figure fig:stei-polyhedron {fig=n15-stei-polyhedron width=1.0 panels=2}
Solda: $X = \mathbb{C}$'de gerçek doğru ve $f_1(x) = x^2 - 2$'nin grafiği. $|f_1| \le 1$ koşulu iki aralık üzerinde geçerlidir ve $U$ bunlardan birini, $K$'yi seçer. Sağda: gerçek doğrunun $F = (x^2 - 2, x/2)$ altındaki görüntüsü, kutunun içinde. İki aralık, bir kenardan öteki kenara giden iki yay olur.
:::

::: proof
*Adım 1. Örtülerle bir tüketme.* $X = \emptyset$ durumu açıktır. Aksi hâlde pürüzsüz $X$ manifoldunun, birleşimi $X$ olan ve her $L_j$, $L_{j + 1}$'in iç noktaları kümesinin içinde olacak biçimde $L_1 \subseteq L_2 \subseteq \dots$ kompakt kümeleri vardır (@lem:pou-compact-exhaustion). $L_1 \ne \emptyset$ alabiliriz. $H_1$, $L_1$'in örtüsü olsun. $H_\nu$ biliniyorsa kompakttır ve $j > \nu$ olan bir $L_j$'nin iç noktaları kümesinin içindedir. $H_{\nu + 1}$ bu $L_j$'nin örtüsü olsun. Bütün $H_\nu$'ler kompakttır ve kendi örtülerine eşittir, $H_\nu$, $H_{\nu + 1}$'in $U_\nu$ iç noktaları kümesinin içindedir ve $\bigcup_\nu H_\nu = X$'tir. $H_\nu \subseteq P_\nu \subseteq K_\nu \subseteq U_\nu$ olan $K_\nu$ ve $P_\nu$'yü kurarız. O zaman, istediğimiz gibi, $K_\nu \subseteq H_{\nu + 1} \subseteq P_{\nu + 1}$'dir. $\nu$'yü sabitleyelim ve $H = H_\nu$, $U = U_\nu$ yazalım.

*Adım 2. Kenarda büyük olan fonksiyonlar.* $p$, $\partial U$ sınırında olsun. O zaman $p \notin H = \hat H_X$'tir, dolayısıyla $f(p) = 1$ ve $H$ üzerinde $|f| < 1$ olan bir $f \in \mathcal{O}(X)$ vardır. Büyük $m$ için $g = 2f^m$ fonksiyonu $g(p) = 2$'yi ve $H$ üzerinde $|g| < \frac12$'yi sağlar. $p$ yakınında $\operatorname{Re} g > \frac32$'dir. $\partial U$ kümesi kompakttır, dolayısıyla $H$ üzerinde $|f_j| < \frac12$ olan ve $\partial U$'nun her noktasında en az bir $\operatorname{Re} f_j$'si $\frac32$'den büyük olan sonlu sayıda $f_1, \dots, f_M \in \mathcal{O}(X)$ fonksiyonu vardır. $1 \le s \le \frac32$ için şunu koyalım:
$$ L^s = \{x \in U : f_j(x) \in sQ \text{, şu sayılar için: } j = 1, \dots, M\} . $$
Kompakt $\bar U$ kümesi üzerinde aynı koşulların $\partial U$'da çözümü yoktur. Demek ki $L^s$ kompakttır.

*Adım 3. Gömen fonksiyonlar.* $L = L^{3/2}$ olsun. Her $a \in L$'nin, $\mathcal{O}(X)$'in $n$ fonksiyonunun üzerinde bir harita olduğu açık bir $W_a$ komşuluğu vardır. Sonlu sayıda $W_a$, $L$'yi örter. Bu sonlu örtünün hiçbir $W_a \times W_a$ kümesinde bulunmayan $(x, y) \in L \times L$ ikililerine bakalım. Bunlar kompakt bir küme oluşturur ve her biri için $x \ne y$'dir. Demek ki sonlu sayıda fonksiyon bütün bu ikilileri ayırır. Sonlu sayıdaki haritanın fonksiyonlarını ve bu fonksiyonları alın ve mutlak değerleri $\bar U$ üzerinde $\frac12$'den küçük olacak biçimde küçük bir pozitif sabitle çarpın. Bunlara $f_{M + 1}, \dots, f_N$ deyin ve $F = (f_1, \dots, f_N)$ olsun. $L$'nin aynı $W_a$'da bulunan iki noktasını harita, bütün öteki ikilileri öteki fonksiyonlar ayırır. Demek ki $F$, $L$ üzerinde birebirdir ve diferansiyeli $L$'nin her noktasında birebirdir. Yeni fonksiyonların $U$ üzerindeki değerleri $Q^\circ$'dedir, dolayısıyla şu geçerlidir:
$$ L^s = \{x \in U : F(x) \in (sQ)^N\} . $$ {#eq:stei-polyhedron}
$K_\nu = L^1$ ve $P_\nu = \{x \in U : F(x) \in (Q^\circ)^N\}$ olsun. O zaman $H \subseteq P_\nu \subseteq K_\nu \subseteq U$'dur ve 1. madde geçerlidir.

*Adım 4. Görüntü kapalıdır.* $P' \subseteq L$'dir. $C \subseteq B$ kompakt olsun. $\{x \in P' : F(x) \in C\} = \{x \in L : F(x) \in C\}$ kümesi $L$'de kapalıdır, dolayısıyla kompakttır. Buna göre $F : P' \to B$ bir [[proper-map|has dönüşümdür]]. Demek ki kapalı kümeleri kapalı kümelere götürür, $Y = F(P')$, $B$'de kapalıdır ve $F : P' \to Y$ bir homeomorfizmadır.

$a \in P'$ olsun. Sıra değiştirildikten sonra $f_1, \dots, f_n$'nin diferansiyelleri $a$'da bağımsızdır. @thm:hsev-inverse gereğince $a$'nın, üzerinde $(f_1, \dots, f_n)$'nin bir harita olduğu bir $W$ komşuluğu vardır. Bu haritada $F$, holomorf bir $h$ ile $\zeta \mapsto (\zeta, h(\zeta))$'dir. $F(W)$, $Y$'de açık olduğundan $F(a)$ yakınında $Y$ kümesi $h$'nin grafiğidir. Bir grafik bir altmanifolddur ve ilk $n$ koordinat onun bir haritasıdır. Demek ki $Y$ kapalı bir altmanifolddur ve $F$ onun üzerine biholomorftur.

*Adım 5. Komşuluklar.* $V$, $K_\nu$'nün açık bir komşuluğu olsun. Kompakt $L^s \setminus V$ kümeleri $s \to 1$ iken küçülür ve kesişimleri $L^1 \setminus V = \emptyset$'dir. Demek ki bir $s > 1$ için $L^s \subseteq V$'dir ve 3. madde @eq:stei-polyhedron eşitliğinden çıkar.
:::

::: check chk:stei-stein
1. $\mathbb{C} \times (\mathbb{C} \setminus \{0\})$ bir Stein manifoldu mudur? $\{(z, w) \in \mathbb{C}^2 : z \ne 0 \text{ ya da } w \ne 0\}$ bir Stein manifoldu mudur?
2. @ex:stei-conic içindeki $S$'yi $[1 : 0 : 0]$ ve $[1 : 1 : 0]$ noktalarında hesaplayın ve $S^2 = S$ olduğunu kontrol edin.
3. @fig:stei-polyhedron içindeki gibi $X = \mathbb{C}$ ve $F = (x^2 - 2, x/2)$ olsun. $F$ birebir midir? İki aralığı iki fonksiyondan hangisi ayırır?
:::
