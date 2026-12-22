---
title: Hacim ölçekleme
source: content/A1-linear-algebra/07-determinants/08-volume-scaling.md
source_hash: "5c051f2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alanlar ve hacimlerle başladık, onlarla bitiriyoruz. Gerçek $n \times n$ boyutlu bir $A$ matrisi, $\mathbb{R}^n$ uzayının $\mathbf{x} \mapsto A\mathbf{x}$ dönüşümüdür. Bu dönüşüm birim küpü $A$'nın sütunları üzerindeki paralelyüze, her diğer $S$ kümesini de bir $A(S)$ kümesine, yani $S$ içindeki $\mathbf{x}$ için $A\mathbf{x}$ noktalarının kümesine gönderir. Determinant, hacmin nasıl değiştiğini söyler.

::: theorem thm:det-volume (Bir matris hacimleri determinantıyla çarpar)
$A$ gerçek bir $n \times n$ matrisi olsun ve $S$, $\mathbb{R}^n$ içinde hacmi olan bir küme olsun. O zaman $A(S)$ kümesinin de hacmi vardır ve
$$ \operatorname{vol} A(S) = |\det A| \operatorname{vol} S . $$ {#eq:volume-scaling}
Özel olarak, $A$'nın sütunları üzerindeki paralelyüzün ve dolayısıyla satırları üzerindeki paralelyüzün hacmi $|\det A|$'dır.
:::

“Hacmi olan bir küme”nin ne demek olduğu ve eğri bir kümenin hacminin ne olduğu, sonraki bir ciltteki ölçü teorisine aittir. Orada teorem bu tür bütün kümeler için ispatlanır. İspattan sonraki Lean kutusunun adını verdiği Lean ispatı, Mathlib'deki bu teoriyi kullanır ve her kümeyi kapsar. Burada teoremi kutular için ispatlıyoruz. Kutular, hacmi $q_i - p_i$ uzunluklarının çarpımı olan $[p_1, q_1] \times \dots \times [p_n, q_n]$ kümeleridir. Geri kalanın bundan neden çıktığını da açıklıyoruz.

::: proof
Önce $A$ tekil olsun. Sütunları $\mathbb{R}^n$ uzayını germez (@sec:product-rule), bu yüzden bütün $A\mathbf{x}$ noktaları daha küçük boyutlu bir alt uzayda yer alır. Bu alt uzayın $\mathbb{R}^n$ içindeki hacmi 0'dır. @eq:volume-scaling denkleminin iki tarafı da 0'dır.

Şimdi $A$ tersinir olsun. O zaman $A = E_1 \cdots E_k$ olacak biçimde elemanter matrisler vardır ve $A(S) = E_1(E_2(\cdots E_k(S)))$ olur. Çarpım kuralına göre $|\det A| = |\det E_1| \cdots |\det E_k|$. Bu yüzden @eq:volume-scaling denklemini her seferinde tek bir $E$ elemanter matrisi için ve hacmi olan her küme için ispatlamak yeter.

Bir $S$ kutusu alın. $P_{ij}$ yer değiştirmesi her noktanın $i$ ve $j$ koordinatlarını değiş tokuş eder. Bu yüzden $P_{ij}(S)$, aynı kenar uzunluklarına başka bir sırayla sahip bir kutudur: hacim değişmez ve $|\det P_{ij}| = 1$. $D_i(c)$ ölçeklemesi $i$ koordinatını $c$ ile çarpar. Bu yüzden $D_i(c)(S)$, $i$ kenarı $|c|$ ile çarpılmış bir kutudur: hacim $|c| = |\det D_i(c)|$ ile çarpılır. $E_{ij}(c)$ kayması $i$ koordinatına $c x_j$ ekler ve diğer koordinatları korur. $i$ ve $j$ dışındaki bütün koordinatları sabitleyerek kutuyu kesin. Her kesit $(x_i, x_j)$ düzleminde bir dikdörtgendir ve kayma onu aynı tabana ve aynı yüksekliğe, yani aynı alana sahip bir paralelkenara çevirir. Bunu @fig:shear-preserves-area gösteriyor. $E_{ij}(c)(S)$ kümesinin hacmi, bu kesitlerin alanlarının diğer koordinatlar üzerinden toplamıdır. Bu yüzden $S$'nin hacmine eşittir ve $|\det E_{ij}(c)| = 1$.

Hacmi olan genel bir $S$ kümesi için $\mathbb{R}^n$ uzayını küçük küplerden oluşan bir ızgarayla örtün. $S$ içinde kalan küpler ve $S$ ile kesişen küpler, biri $S$'nin içinde, biri etrafında olan iki kutu birleşimi verir. Izgara ince olduğunda bunların hacimleri $\operatorname{vol} S$ değerine istediğimiz kadar yaklaşır. $E$ dönüşümü bunları $E(S)$'nin içindeki ve etrafındaki kümelere gönderir ve hacimleri $|\det E|$ katına çıkar, çünkü farklı küplerin görüntüleri yalnızca sınırlarında çakışır. Böylece $\operatorname{vol} E(S)$, $|\det E| \operatorname{vol} S$ olur. Bu son adımı kesin hâle getirmek, ölçü teorisinin yaptığı iştir.
:::

::: lean thm:det-volume
:::

Düzlemde @fig:volume-scaling teoremi bir disk için gösteriyor. Birim diskin tersinir bir matris altındaki görüntüsü bir elipstir ve alanı $|\det A|\,\pi$ olur. Izgara kareleri nedenini gösterir: her birim kare alanı $|\det A|$ olan bir paralelkenara gider ve disk çok sayıda küçük kareden oluşur.

::: figure fig:volume-scaling {fig=a1-volume-scaling width=0.95}
Bir matris bütün alanları aynı sayıyla çarpar. (a) Kare ızgarası üzerinde birim disk. (b) $A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$ altındaki görüntüsü, paralelkenar ızgarası üzerinde bir elipstir. Alanı 1 olan her kare, alanı $\det A = 2.5$ olan bir paralelkenara gider ve elipsin alanı $2.5\pi \approx 7.85$ olur.
:::

## Yönelim

Mutlak değer, $\det A$'nın işaretini unutur. İşaret, dönüşümün uzayın yönelimini koruduğunu mu yoksa ters çevirdiğini mi söyler. Düzlemde $\det A > 0$, $A\mathbf{e}_1$ vektöründen $A\mathbf{e}_2$ vektörüne dönüşün, $\mathbf{e}_1$ vektöründen $\mathbf{e}_2$ vektörüne dönüş gibi saat yönünün tersine olduğu anlamına gelir. $\det A < 0$ ise dönüşüm @fig:determinants-opening içindeki gibi bir ayna gibi davranır. Her boyutta bu işareti bir ad vermek için kullanırız.

::: remark rem:orientation (Yönelim)
$\mathbb{R}^n$ içinde sıralı $n$ vektörlük bir $\mathbf{v}_1, \dots, \mathbf{v}_n$ listesi, bu vektörleri satır olarak alan matrisin determinantı pozitifse [pozitif yönelimli]{.idx}, negatifse [negatif yönelimli]{.idx} adını alır. $\mathbb{R}^3$ içinde pozitif yönelimli bir listeye sağ elli liste de denir. Vektörler sürekli hareket eder ve hiçbir zaman bağımlı olmazsa determinant sürekli hareket eder ve hiçbir zaman 0 olmaz, bu yüzden işaretini korur.
:::

Bu, @rem:right-hand içindeki sağ el kuralının kesin biçimidir. $\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$ olsun. @eq:det-triple ve @prop:triple-product sonuçlarına göre
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{u} \times \mathbf{v} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times (\mathbf{u} \times \mathbf{v})) = (\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 > 0 . $$
Yani $\mathbf{u}$, $\mathbf{v}$, $\mathbf{u} \times \mathbf{v}$ listesi, tıpkı $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ gibi her zaman sağ ellidir. Sağ elin parmaklarıyla verilen kural, çizimlerimizdeki $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ yönelimine yalnızca ad verir.

Vektörel çarpımın kendisi bir determinanttır. $\mathbb{R}^3$ içindeki her $\mathbf{x}$ için @eq:det-triple, $\mathbf{x} \cdot (\mathbf{v} \times \mathbf{w}) = \det[\mathbf{x}; \mathbf{v}; \mathbf{w}]$ eşitliğini verir. Bu, satırları $\mathbf{x}$, $\mathbf{v}$, $\mathbf{w}$ olan determinanttır. Onu ilk satır boyunca açın: $x_1$, $x_2$ ve $x_3$'ün katsayıları $C_{11}$, $C_{12}$, $C_{13}$ kofaktörleridir, dolayısıyla bunlar $\mathbf{v} \times \mathbf{w}$ vektörünün koordinatlarıdır. Hatırlatma amaçlı
$$ \mathbf{v} \times \mathbf{w} = \begin{vmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ v_1 & v_2 & v_3 \\ w_1 & w_2 & w_3 \end{vmatrix} , $$
yazımının nedeni budur. Burada ilk satır vektörlerden oluşur ve çubukların tek anlamı o satır boyunca açılımdır.

## Doğrusal dönüşümlerin ötesi

Doğrusal olmayan bir dönüşüm farklı yerleri farklı çarpanlarla uzatır. Bir noktanın yakınında pürüzsüz bir dönüşüm, neredeyse doğrusal bir dönüşüm gibi davranır. Bu doğrusal dönüşüm onun türevidir ve bir matristir. Bu matrisin determinantı, hacimler için yerel çarpandır. Bu, çok değişkenli integrallerde değişken değiştirme kuralıdır ve sonraki bir ciltte işlenir. Kutupsal koordinatlar için $dx\,dy = r\,dr\,d\theta$ ifadesindeki $r$ çarpanı böyle bir determinanttır.

::: pitfall pit:volume-not-dimension
@thm:det-volume, $n \times n$ matrisler ve $\mathbb{R}^n$ içindeki hacimlerle ilgilidir. $3 \times 2$ boyutlu bir matris düzlemi uzaydaki bir düzleme gönderir ve alanlar da bir çarpanla değişir. Ancak bu çarpan $\sqrt{\det(A^{\mathsf T}A)}$ değeridir. Kare olmayan $A$ matrisinin determinantı değildir. $A^{\mathsf T}A$ matrisiyle Bölüm 11'de karşılaşacaksınız.
:::

::: check chk:volume-scaling
1. Bir $A$ matrisi için $\det A = -3$ olsun. Alanı 2 olan bir üçgenin $A$ altındaki görüntüsünün alanı nedir? $A$ yönelimi korur mu?
2. $\{(2x, 3y) : x^2 + y^2 \le 1\}$ elipsinin alanını, birim diskin görüntüsü olarak bulun.
3. $(1, 0, 0)$, $(0, 0, 1)$, $(0, 1, 0)$ listesi sağ elli midir?
:::
