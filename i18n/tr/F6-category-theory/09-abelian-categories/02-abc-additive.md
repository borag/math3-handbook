---
title: "Toplamsal kategoriler"
source: content/F6-category-theory/09-abelian-categories/02-abc-additive.md
source_hash: "dd52de03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım her morfizma kümesine bir değişmeli grup yapısı ekler. Bu yapıyı taşıyan bir kategori ön toplamsaldır. Ön toplamsal bir kategoride sonlu bir çarpım aynı zamanda bir koçarpımdır ve bu nesne bir biçarpımdır. Bir sıfır nesnesi ve biçarpımları olan ön toplamsal bir kategori toplamsaldır ve orada biçarpımlar arasındaki bir morfizma, morfizmalardan oluşan bir matristir.

## Ön toplamsal kategoriler

Değişmeli grupların $f, g \colon A \to B$ homomorfizmalarının $(f + g)(x) = f(x) + g(x)$ toplamı vardır ve bu yine bir homomorfizmadır. Bu toplamla $\operatorname{Hom}(A, B)$ bir değişmeli gruptur ve sıfırı, sıfır dönüşümüdür. Bileşke toplam üzerine dağılır: $h \circ (f + g) = h \circ f + h \circ g$ ve $(f + g) \circ k = f \circ k + g \circ k$.

::: definition def:abc-preadditive (Ön toplamsal kategori)
Bir **ön toplamsal kategori** (preadditive category), bir $\mathcal{C}$ kategorisi ile her $\operatorname{Hom}(X, Y)$ kümesi üzerinde, bileşkeyi bilineer yapan bir değişmeli grup yapısından oluşur. Yani bütün $k \colon W \to X$, $f, g \colon X \to Y$ ve $h \colon Y \to Z$ morfizmaları için şunlar geçerlidir:
$$ h \circ (f + g) = h \circ f + h \circ g , \qquad (f + g) \circ k = f \circ k + g \circ k . $$
:::

::: lean def:abc-preadditive
:::

Bilineerlik $h \circ 0 = 0$ ve $0 \circ k = 0$ ile $h \circ (-f) = -(h \circ f)$ eşitliklerini verir. Üç örnek verelim.

1. $\mathsf{Ab}$, $\mathsf{Mod}_R$ ve $\mathsf{Vect}_K$ kategorileri, homomorfizmaların noktasal toplamıyla ön toplamsaldır. Değişmeli bir $R$ halkası için her $\operatorname{Hom}(M, N)$ bir $R$-modülüdür bile (@prop:modh-hom-module).
2. $\mathrm{Mat}_K$ kategorisi ön toplamsaldır: $n \times m$ matrisler, matris toplamına göre bir değişmeli grup oluşturur ve matris çarpımı bilineerdir.
3. Bir $R$ halkası, tek nesnesi $\ast$ olan ön toplamsal bir kategoridir. $\ast \to \ast$ morfizmaları $R$'nin elemanlarıdır, $a \circ b$ bileşkesi $ab$ çarpımıdır ve toplam $R$'nin toplamıdır. Tek nesneli bir ön toplamsal kategorinin aksiyomları, bir halkanın aksiyomlarıdır.

Tek nesneli $\mathbb{Z}$ halkasının gösterdiği gibi, ön toplamsal bir kategorinin bir sıfır nesnesi olması gerekmez. Varsa, sıfır morfizmaları $\operatorname{Hom}(X, Y)$ gruplarının sıfırlarıdır. Bir $Z$ nesnesi ancak ve ancak son nesne ise başlangıç nesnesidir ve o zaman bir sıfır nesnesidir. Gerçekten $Z$, ancak ve ancak her $\operatorname{Hom}(Z, Y)$ grubunun tek bir elemanı varsa başlangıç nesnesidir. $f = f \circ 1_Z$ ve $f \circ 0 = 0$ olduğundan bu, ancak ve ancak $1_Z = 0$ ise geçerlidir. Aynı $1_Z = 0$ koşulu, ancak ve ancak $Z$ son nesne ise geçerlidir.

## Biçarpımlar

$\mathsf{Ab}$'de $A \oplus B$ direkt toplamının $p_1(a, b) = a$ ve $p_2(a, b) = b$ izdüşümleri ile $i_1(a) = (a, 0)$ ve $i_2(b) = (0, b)$ içermeleri vardır. İzdüşümlerle bir çarpım, içermelerle bir koçarpımdır (@def:lim-product). Bu dört dönüşümü beş eşitlik birbirine bağlar. Ön toplamsal bir $\mathcal{C}$ kategorisinde $A$ ve $B$ nesnelerinin bir **biçarpım**ı (biproduct), $i_1 \colon A \to A \oplus B$, $i_2 \colon B \to A \oplus B$, $p_1 \colon A \oplus B \to A$ ve $p_2 \colon A \oplus B \to B$ morfizmaları olan ve şu eşitlikleri sağlayan bir $A \oplus B$ nesnesidir:
$$ p_1 i_1 = 1_A , \quad p_2 i_2 = 1_B , \quad p_2 i_1 = 0 , \quad p_1 i_2 = 0 , \quad i_1 p_1 + i_2 p_2 = 1_{A \oplus B} . $$
$n$ tane $A_1, \dots, A_n$ nesnesinin bir biçarpımı, $i_j \colon A_j \to A_1 \oplus \dots \oplus A_n$ morfizmaları ve ters yöndeki $p_j$ morfizmaları olan, $k = j$ için $p_k i_j = 1$, $k \ne j$ için $p_k i_j = 0$ ve $\sum_j i_j p_j = 1$ eşitliklerini sağlayan bir nesnedir. $n = 0$ için son eşitlik $1 = 0$ der, dolayısıyla sıfır tane nesnenin bir biçarpımı bir sıfır nesnesidir. @fig:abc-biproduct içindeki resim, iki nesnenin bir biçarpımının dört dönüşümünü gösterir.

::: figure fig:abc-biproduct {fig=f6-abc-biproduct width=0.95}
İki nesnenin dört dönüşümüyle birlikte bir biçarpımı ve $\mathsf{Ab}$'deki $\mathbb{Z} \oplus \mathbb{Z}$ için aynı dört dönüşüm. Solda: $A$, $A \oplus B$ ve $B$ nesneleri, $i_1$, $i_2$ içermeleri ve $p_1$, $p_2$ izdüşümleri. $p_1 \circ i_1 = 1$, $p_2 \circ i_2 = 1$, $p_2 \circ i_1 = 0$, $p_1 \circ i_2 = 0$ ve $i_1 \circ p_1 + i_2 \circ p_2 = 1$ eşitlikleri $A \oplus B$'yi bir çarpım ve bir koçarpım yapar. Sağda: $\mathbb{Z} \oplus \mathbb{Z} = \mathbb{Z}^2$ için tam sayı matrisleri olarak dört dönüşüm. Program beş eşitliği tam sayı matrislerinin çarpımları olarak kontrol eder. Ayrıca, elemanları $-3$ ile $3$ arasında olan, $\mathbb{Z}$'den çıkan ve $\mathbb{Z}$'ye giden bütün dönüşümler üzerinde, izdüşümlerin ve içermelerin çarpımı ve koçarpımı verdiğini kontrol eder.
:::

::: theorem thm:abc-biproduct (Biçarpımlar çarpım ve koçarpımdır)
$\mathcal{C}$ ön toplamsal bir kategori, $A$ ve $B$ de nesneler olsun.

1. $(A \oplus B, i_1, i_2, p_1, p_2)$ bir biçarpım ise $(A \oplus B, p_1, p_2)$, $A$ ile $B$'nin bir çarpımıdır ve $(A \oplus B, i_1, i_2)$, $A$ ile $B$'nin bir koçarpımıdır.
2. $(P, p_1, p_2)$, $A$ ile $B$'nin bir çarpımı olsun; $i_1 \colon A \to P$ ve $i_2 \colon B \to P$ de $p_1 i_1 = 1$, $p_2 i_1 = 0$, $p_1 i_2 = 0$ ve $p_2 i_2 = 1$ olan morfizmalar olsun. O zaman $(P, i_1, i_2, p_1, p_2)$ bir biçarpımdır. Dual önerme bir koçarpım için geçerlidir.
:::

::: proof
Madde 1 için $f_1 \colon X \to A$ ve $f_2 \colon X \to B$ olsun ve $u = i_1 f_1 + i_2 f_2$ alın. O zaman $p_1 u = p_1 i_1 f_1 + p_1 i_2 f_2 = f_1 + 0 = f_1$ ve aynı biçimde $p_2 u = f_2$ olur. $v \colon X \to A \oplus B$ de $p_1 v = f_1$ ve $p_2 v = f_2$ eşitliklerini sağlıyorsa şu bulunur:
$$ v = (i_1 p_1 + i_2 p_2) v = i_1 f_1 + i_2 f_2 = u . $$
Demek ki $A \oplus B$ bir çarpımdır. Bütün morfizmaları ters çevirip $i_k$ ile $p_k$'nin yerlerini değiştirdiğimizde ön toplamsal bir kategorinin ve bir biçarpımın aksiyomları değişmez. Bu yüzden, $g_1 \colon A \to Y$ ve $g_2 \colon B \to Y$ için $u = g_1 p_1 + g_2 p_2$ ile yapılan dual argüman, $A \oplus B$'nin bir koçarpım olduğunu gösterir.

Madde 2 için, dört $p_k i_j$ eşitliği $i_1$ ve $i_2$'nin seçimi gereğince geçerlidir. $e = i_1 p_1 + i_2 p_2$ alın. O zaman $p_1 e = p_1 i_1 p_1 + p_1 i_2 p_2 = p_1$ ve aynı biçimde $p_2 e = p_2$ olur. $1_P$ birim morfizması da $p_1 1_P = p_1$ ve $p_2 1_P = p_2$ eşitliklerini sağlar. Çarpımın evrensel özelliğindeki teklik gereğince $e = 1_P$ olur. Dual argüman önermeyi bir koçarpım için ispatlar.
:::

::: lean thm:abc-biproduct
:::

Demek ki ön toplamsal bir kategoride aynı nesnelerin sonlu bir çarpımı ile sonlu bir koçarpımı aynı nesnedir. A3'ün gösterdiği gibi $\mathsf{Ab}$'de $A \times B$ çarpımı ile $A \oplus B$ direkt toplamı uyuşur. $\mathsf{Grp}$'de $G \times H$ çarpımı ile $G \ast H$ serbest çarpımı farklıdır ve @exr:abc-grp-not-additive, $\mathsf{Grp}$'nin ön toplamsal bir yapısı olmadığını gösterir. @exr:abc-prove-biproduct, madde 1'in koçarpım yarısını dualite kullanmadan yazar.

## Toplamsal kategoriler ve toplamsal funktörler

::: definition def:abc-additive (Toplamsal kategori ve toplamsal funktör)
Bir **toplamsal kategori** (additive category), bir sıfır nesnesi ve herhangi iki nesnesinin bir biçarpımı olan ön toplamsal bir kategoridir. Ön toplamsal kategoriler arasındaki bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü, $\mathcal{C}$'nin bütün $f, g \colon X \to Y$ morfizmaları için $F(f + g) = F(f) + F(g)$ ise bir **toplamsal funktör**dür (additive functor).
:::

::: lean def:abc-additive
:::

Nesne sayısı üzerinde tümevarımla, bir toplamsal kategoride nesnelerin her sonlu ailesinin bir biçarpımı vardır. Bir toplamsal funktör bir biçarpımın beş eşitliğini korur, çünkü bunlar yalnızca bileşkeleri, toplamları, sıfırları ve birim morfizmaları kullanır. Demek ki her biçarpımı bir biçarpıma gönderir. $F(0) = F(0 + 0) = F(0) + F(0)$ olduğundan sıfır morfizmalarını da sıfır morfizmalarına gönderir. Toplamsal kategorilere üç örnek verelim.

1. Biçarpımı direkt toplam olan $\mathsf{Ab}$, $\mathsf{Mod}_R$ ve $\mathsf{Vect}_K$ kategorileri (@def:modh-direct-sum).
2. $\mathrm{Mat}_K$ kategorisi. $m$ ile $n$'nin biçarpımı $m + n$'dir; burada $i_1$, $(m + n) \times m$ boyutlu $\left(\begin{smallmatrix} I_m \\ 0 \end{smallmatrix}\right)$ matrisi, $p_1$ de $m \times (m + n)$ boyutlu $\left(\begin{smallmatrix} I_m & 0 \end{smallmatrix}\right)$ matrisidir.
3. $\mathsf{Ab}$'nin, sonlu ranklı [[free-abelian-group|serbest Abel gruplarından]] oluşan tam alt kategorisi ve sonlu değişmeli gruplardan oluşan tam alt kategorisi. İkisi de $0$'ı içerir ve direkt toplamlar altında kapalıdır.

Toplamsal funktörlere üç örnek verelim.

1. Ön toplamsal bir $\mathcal{C}$ kategorisinin bir $X$ nesnesi için $\operatorname{Hom}(X, -)$ hom-funktörü bir $\mathcal{C} \to \mathsf{Ab}$ toplamsal funktörüdür, çünkü $(f + g) \circ h = f \circ h + g \circ h$. $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Ab}$ de öyledir.
2. Bir $B$ değişmeli grubu için $- \otimes B \colon \mathsf{Ab} \to \mathsf{Ab}$ funktörü toplamsaldır, çünkü $(f + g) \otimes 1 = f \otimes 1 + g \otimes 1$. $A \mapsto A / 2A$ funktörü toplamsaldır ve $- \otimes \mathbb{Z}/2$'ye izomorftur.
3. $\mathsf{Mod}_R \to \mathsf{Ab}$ unutkan funktörü toplamsaldır, çünkü homomorfizmaların toplamlarını değiştirmez.

$\mathsf{Ab}$ üzerindeki $A \mapsto A \oplus A$ funktörü toplamsaldır; grubu unutan $\mathsf{Ab} \to \mathsf{Set}$ funktörü ise ön toplamsal kategoriler arasında bir funktör bile değildir. Toplamsal kategoriler arasında biçarpımları koruyan bir funktör toplamsaldır, çünkü $f + g$; köşegenin, $\left(\begin{smallmatrix} f & 0 \\ 0 & g \end{smallmatrix}\right)$ matrisinin ve koköşegenin $X \to X \oplus X \to Y \oplus Y \to Y$ bileşkesidir.

## Morfizmalardan oluşan matrisler

Bir $f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$ homomorfizması $3 \times 2$ bir tam sayı matrisiyle verilir ve her eleman bir $\mathbb{Z} \to \mathbb{Z}$ homomorfizmasıdır. @fig:abc-matrices içindeki resim, elemanları biçarpımların içermeleri ve izdüşümleriyle çıkarır.

::: figure fig:abc-matrices {fig=f6-abc-matrices width=0.95}
$\mathsf{Ab}$'deki bir $f \colon \mathbb{Z}^2 \to \mathbb{Z}^3$ morfizması, $\mathbb{Z} \to \mathbb{Z}$ morfizmalarından oluşan $3 \times 2$ bir matristir ve bileşke, matris çarpımıdır. Solda: $f_{ij} = p_i \circ f \circ i_j \colon \mathbb{Z} \to \mathbb{Z}$ elemanı, $i_j$ içermesinin, $f$ dönüşümünün ve $p_i$ izdüşümünün bileşkesidir. Sağda: satırları $(1, 2)$, $(0, 3)$, $(4, -1)$ olan $f$ ve satırı $(1, -1, 2)$ olan $g \colon \mathbb{Z}^3 \to \mathbb{Z}$ için $g \circ f$ bileşkesi $(9, -3)$ satırıdır. Program her $f_{ij}$'yi $p_i \circ f \circ i_j$ ile karşılaştırır ve elemanları $-3$ ile $3$ arasında olan $\mathbb{Z}^2$'deki bütün $x$'ler için $g(f(x)) = 9 x_1 - 3 x_2$ olduğunu kontrol eder.
:::

::: proposition prop:abc-matrices (Biçarpımlar arasındaki morfizmalar matristir)
$\mathcal{C}$ bir toplamsal kategori, $A = A_1 \oplus \dots \oplus A_n$ ve $B = B_1 \oplus \dots \oplus B_m$ biçarpımlar olsun. $f \colon A \to B$ için $f_{ij} = p_i f i_j \colon A_j \to B_i$ alın. O zaman şu geçerlidir:
$$ f = \sum_{i = 1}^{m} \sum_{j = 1}^{n} i_i f_{ij} p_j , $$
dolayısıyla $f \mapsto (f_{ij})$, $\operatorname{Hom}(A, B)$'den, elemanları $f_{ij} \in \operatorname{Hom}(A_j, B_i)$ olan $m \times n$ matrislere birebir örten bir fonksiyondur. $f + g$'yi $(f_{ij} + g_{ij})$'ye gönderir. $g \colon B \to C = C_1 \oplus \dots \oplus C_l$ için bileşkenin elemanları $(g f)_{kj} = \sum_i g_{ki} f_{ij}$'dir.
:::

::: proof
$f$'nin iki yanına $1_B = \sum_i i_i p_i$ ve $1_A = \sum_j i_j p_j$ yerleştirin. Bilineerlik $f = \sum_{i, j} i_i (p_i f i_j) p_j$ verir ve bu, gösterilen formüldür. Demek ki elemanlar $f$'yi belirler. Tersine, herhangi bir $(h_{ij})$ matrisi için $h = \sum_{i, j} i_i h_{ij} p_j$ morfizması $p_k h i_l = h_{kl}$ eşitliğini sağlar, çünkü $i \ne k$ için $p_k i_i = 0$ ve $j \ne l$ için $p_j i_l = 0$ olur. Demek ki fonksiyon birebir örtendir. Bilineerlik gereğince toplam eleman eleman alınır. Bileşke için şu bulunur:
$$ (g f)_{kj} = p_k g f i_j = p_k g \Big( \sum_i i_i p_i \Big) f i_j = \sum_i g_{ki} f_{ij} . $$
:::

::: lean prop:abc-matrices
:::

$\mathsf{Ab}$'de $A_j = B_i = \mathbb{Z}$ olduğunda her $f_{ij}$ bir tam sayıyla çarpmadır ve @prop:abc-matrices, $f$'nin tam sayı matrisini verir (@prop:modh-free-matrices). Biçarpımın dönüşümleri de matristir: $i_1 = \left(\begin{smallmatrix} 1 \\ 0 \end{smallmatrix}\right)$ ve $p_1 = \left(\begin{smallmatrix} 1 & 0 \end{smallmatrix}\right)$. Bir $R$ halkası ve bir $M$ modülü için $M^n$'nin endomorfizmaları, $\operatorname{End}(M)$ halkası üzerindeki $n \times n$ matrislerdir. $M = R$ için, dönüşümler soldan etki ettiğinde bu halka $R^{\mathrm{op}}$'tur ve A4'ün matrisleri geri gelir.

::: check chk:abc-additive
1. $\mathsf{Ab}$'de $\mathbb{Z}/2 \oplus \mathbb{Z}/3$ biçarpımının dört dönüşümünü yazın ve beş eşitliği kontrol edin.
2. $f \colon A \oplus B \to A \oplus B$'nin matrisi, $h \colon B \to A$ olmak üzere $\left(\begin{smallmatrix} 1 & h \\ 0 & 1 \end{smallmatrix}\right)$ olsun. $f$'nin tersini bulun.
3. Tek nesneli bir kategori olarak $\mathbb{Z}$ halkası bir toplamsal kategori midir?
:::
