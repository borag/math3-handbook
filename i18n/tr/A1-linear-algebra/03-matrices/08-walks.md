---
title: Çizgede yürüyüşler
source: content/A1-linear-algebra/03-matrices/08-walks.md
source_hash: "baa1030d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matris çarpımı sayar. $\sum_k a_{ik}b_{kj}$ elemanı, bütün ara noktalar $k$ üzerinden, iki sayının çarpımlarını toplar. Sayılar $i$'den $k$'ye ve $k$'den $j$'ye gitmenin yollarını sayıyorsa, toplam $i$'den $j$'ye gitmenin yollarını sayar. Bu kısım bu fikri bir ağ üzerinde kullanır.

## Komşuluk matrisi

Bir [çizge]{.idx}, [köşe]{.idx} denen noktalardan oluşan sonlu bir kümedir; bu kümede bazı farklı köşe çiftleri [ayrıt]{.idx}larla birleştirilmiştir. Yollarla birleşen kasabaları ya da arkadaşlıklarla birleşen insanları düşünün. Köşeleri $1, \dots, n$ diye numaralandırırız.

::: definition def:adjacency-matrix (Komşuluk matrisi)
Bir çizgenin köşeleri $1, \dots, n$ olsun. Bu çizgenin **komşuluk matrisi** (adjacency matrix), $i$ ve $j$ köşeleri bir ayrıtla birleşiyorsa $a_{ij} = 1$, birleşmiyorsa $a_{ij} = 0$ olan $n \times n$ boyutlu $A$ matrisidir.
:::

::: lean def:adjacency-matrix
:::

Bir ayrıt $i$'yi $j$'ye ve aynı zamanda $j$'yi $i$'ye birleştirir, bu yüzden $A$ simetriktir. Hiçbir köşe kendisiyle birleşmez, bu yüzden $A$'nın köşegeni sıfırdır. $A$'nın $i$. satırında $i$'nin her komşusu için bir 1 vardır ve $i$. satırın toplamı $i$ köşesindeki ayrıtların sayısıdır, yani $i$'nin [derece]{.idx}sidir.

$i$'den $j$'ye $k$ uzunluğunda bir [yürüyüş]{.idx}, art arda gelen her $v_{t-1}$ ve $v_t$ köşesinin bir ayrıtla birleştiği $i = v_0, v_1, \dots, v_k = j$ köşe listesidir. Bir yürüyüş bir köşeye geri dönebilir ve bir ayrıtı birden çok kez kullanabilir. Örneğin $1$-$2$ ve $1$-$3$ ayrıtları varsa $1, 2, 1, 3$ uzunluğu 3 olan bir yürüyüştür.

## Kuvvetler yürüyüşleri sayar

::: theorem thm:walks (Yürüyüşler ve kuvvetler)
$A$ bir çizgenin komşuluk matrisi olsun ve $k \ge 1$ olsun. $A^k$'nin $(i, j)$ elemanı, $i$ köşesinden $j$ köşesine uzunluğu $k$ olan yürüyüşlerin sayısıdır.
:::

::: proof
$k$ üzerinden tümevarımla. $k = 1$ için, $i$'den $j$'ye uzunluğu 1 olan bir yürüyüş tek bir ayrıttır. $a_{ij} = 1$ ise böyle tek bir yürüyüş vardır, $a_{ij} = 0$ ise hiç yoktur. Önermenin $k$ için doğru olduğunu varsayalım. $i$'den $j$'ye uzunluğu $k + 1$ olan bir yürüyüş, $i$'den bir $l$ köşesine uzunluğu $k$ olan bir yürüyüşten ve onu izleyen, $l$'den $j$'ye bir ayrıttan oluşur. Sabit bir son durak $l$ için bu yürüyüşlerin sayısı $(A^k)_{il} \cdot a_{lj}$'dir: $l$, $j$ ile birleşiyorsa $l$'ye giden yürüyüşlerin sayısı, birleşmiyorsa 0. Farklı $l$ değerleriyle elde edilen yürüyüşler farklıdır, bu yüzden toplam
$$ \sum_{l=1}^{n} (A^k)_{il}\, a_{lj} = (A^k A)_{ij} = (A^{k+1})_{ij} , $$
olur; son eşitlik @eq:product-entry formülünden gelir.
:::

::: lean thm:walks
:::

::: example ex:graph-walks (Küçük bir çizgede yürüyüşler)
Dört köşeyi ve $1$-$2$, $2$-$3$, $3$-$4$, $4$-$1$, $1$-$3$ ayrıtlarını alın: bir köşegeni olan bir kare. O zaman
$$ A = \begin{bmatrix} 0 & 1 & 1 & 1 \\ 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 \\ 1 & 0 & 1 & 0 \end{bmatrix}, \quad A^2 = \begin{bmatrix} 3 & 1 & 2 & 1 \\ 1 & 2 & 1 & 2 \\ 2 & 1 & 3 & 1 \\ 1 & 2 & 1 & 2 \end{bmatrix}, \quad A^3 = \begin{bmatrix} 4 & 5 & 5 & 5 \\ 5 & 2 & 5 & 2 \\ 5 & 5 & 4 & 5 \\ 5 & 2 & 5 & 2 \end{bmatrix}. $$
$(A^2)_{11} = 3$ elemanı, 1 köşesinin üç komşusu $l = 2, 3, 4$ için $1, l, 1$ yürüyüşlerini sayar. $(A^3)_{24} = 2$ elemanı $2, 1, 3, 4$ ve $2, 3, 1, 4$ yürüyüşlerini sayar. $(A^2)_{24} = 2$ elemanı, 2 ve 4 köşelerinin iki ortak komşusu olduğunu söyler: 1 ve 3.
:::

@fig:graph-walks, $A^3$'ün bir elemanının saydığı yürüyüşleri çiziyor.

::: figure fig:graph-walks {fig=a1-graph-walks width=1.0}
@ex:graph-walks içindeki çizge için yürüyüşler ve komşuluk matrisinin kuvvetleri. (a) Çizge ve 2 köşesinden 4 köşesine uzunluğu 3 olan iki yürüyüş renkli çizilmiş. (b) $A^3$ matrisi, $(2, 4)$ elemanı renkli. (c) 1 köşesinden yine 1 köşesine uzunluğu 3 olan yürüyüşler: iki üçgenin her biri için iki tane, bu da $(A^3)_{11} = 4$ verir.
:::

## Sayılar ne söyler

$A^2$'nin köşegeni dereceleri tutar, çünkü bir $i, l, i$ yürüyüşü bir ayrıt boyunca gidip gelir. $i$'den yine $i$'ye uzunluğu 3 olan bir yürüyüş, iki yönden birinde bir üçgenin çevresini dolaşır. Her üçgenin üç köşesi vardır, bu yüzden $A^3$'ün köşegeninin toplamı her üçgeni altı kez sayar. @ex:graph-walks içindeki çizge için $4 + 2 + 4 + 2 = 12$ ve $12 / 6 = 2$ üçgen vardır: $1, 2, 3$ ve $1, 3, 4$.

$i$ ve $j$ köşeleri, ancak ve ancak $A + A^2 + \dots + A^{n-1}$ matrisinin $(i, j)$ elemanı pozitifse bir yürüyüşle bağlıdır. En kısa yürüyüş bir köşeyi hiçbir zaman iki kez ziyaret etmez, bu yüzden uzunluğu en fazla $n - 1$'dir. $i$'den $j$'ye [uzaklık]{.idx}, $(A^k)_{ij} > 0$ olan en küçük $k$'dir.

Aynı çarpımlar bir [yönlü çizge]{.idx} içinde de sayar. Yönlü çizgede, tek yönlü bir sokakta ya da bir web sayfasından diğerine giden bir bağlantıda olduğu gibi, her ayrıtın bir yönü vardır. O zaman $i$'den $j$'ye bir ayrıt varsa $a_{ij} = 1$ olur, matris simetrik olmak zorunda değildir ve @thm:walks ispatı değişmez. Bölüm 9, 1'leri olasılıklarla değiştirir ve matrisin kuvvetleri o zaman rastgele bir yürüyüşün olasılıklarını verir.

::: pitfall pit:walk-not-path
Yürüyüş bir yol değildir: köşeleri ve ayrıtları tekrar edebilir. $(A^k)_{ij}$ bütün yürüyüşleri sayar ve hiçbir köşenin tekrar edilmediği yolların sayısı genelde daha küçüktür. @ex:graph-walks içindeki çizge için $(A^3)_{11} = 4$'tür ama 1 köşesinde başlayıp yine 1 köşesinde biten, uzunluğu 3 olan hiçbir yol yoktur.
:::

::: check chk:walks
1. $1$-$2$-$3$ yolunun komşuluk matrisini yazın ve $A^2$'yi hesaplayın. $(A^2)_{13}$ neyi sayar?
2. @ex:graph-walks içindeki çizge için, 1 köşesinden 2 köşesine uzunluğu 3 olan beş yürüyüşü sıralayın.
3. $A$ bir çizgenin komşuluk matrisi olduğunda $A^k$ neden her $k$ için simetriktir?
:::
