---
title: Matris-ağaç teoremi
source: content/D1-discrete-mathematics/11-trees/07-matrix-tree-theorem.md
source_hash: "ad15eac9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cayley formülü tam çizgenin kapsayan ağaçlarını sayar. Başka çizgeler için tüm kapsayan ağaçların listesi çabuk uzar: $Q_3$ küp çizgesinin 384 kapsayan ağacı vardır. 1847'de Kirchhoff bir determinantla bir sayım yöntemi buldu [@kirchhoff1847]. Tellerden oluşan ağlardaki akımları inceliyordu ve kapsayan ağaçlar denklemlerinin çözümünde ortaya çıktı. Sonraki kısım, onun teoremini A1'deki matrislerle ifade eder.

## Ağaçlar ve determinantlar {#sec:tree-matrix-tree-link link=A1}

Bu kısım A1'deki determinantları kullanır. $G$, köşeleri $1, \dots, n$ olan bir çizge olsun. Onun [[graph-laplacian|Laplace matrisi]] $L = D - A$ matrisidir. Burada $A$ [[adjacency-matrix|komşuluk matrisi]] ve $D$ derecelerden oluşan köşegen matristir. Yani $L_{vv} = \deg v$, $u$ ile $v$ komşu olduğunda $L_{uv} = -1$ ve diğer durumlarda $L_{uv} = 0$ olur. $L$'nin her satırının toplamı 0'dır, bu yüzden $\det L = 0$ olur. Ağaçların sayısı daha küçük bir [[determinant]] içindedir.

::: theorem thm:tree-matrix-tree (Matris-ağaç teoremi) {lean="none: the matrix-tree theorem is not in Mathlib; Mathlib has the Laplacian `SimpleGraph.lapMatrix`, but not the Cauchy-Binet formula"}
$G$, köşeleri $1, \dots, n$ olan ve Laplace matrisi $L$ olan bir çizge olsun. $L_v$, $L$'den $v$ köşesinin satırı ve sütunu silindiğinde kalan matris olsun. O zaman her $v$ köşesi için $\tau(G) = \det L_v$ olur.
:::

Yani $L$'nin köşegen üzerindeki, $n - 1$ boyutlu her [[minor]] aynı değere sahiptir ve bu değer kapsayan ağaç sayısıdır. $G$ bağlantılı değilse değer 0'dır. Teoremi burada ispatlamıyoruz. İki kısa ispat vardır: biri A1'deki $B$ geliş matrisiyle $L = B^{\mathsf T} B$ için Cauchy-Binet formülünü kullanır, öbürü ayrıt sayısı üzerinden tümevarım kullanır. Bu bölümün notları kaynakları verir.

$K_4$ tam çizgesinde her köşenin derecesi 3'tür. 4 köşesinin satırını ve sütununu silin; Cayley formülünün söylediği gibi şunu buluruz:
$$ \det L_4 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 3 & -1 \\ -1 & -1 & 3 \end{bmatrix} = 16 = 4^{4-2} , $$
$34$ ayrıtı silinmiş $K_4$ için $v = 1$ alın. 2, 3, 4 köşelerinin dereceleri 3, 2, 2'dir ve şunu buluruz:
$$ \det L_1 = \det \begin{bmatrix} 3 & -1 & -1 \\ -1 & 2 & 0 \\ -1 & 0 & 2 \end{bmatrix} = 12 - 2 - 2 = 8 , $$
bu da @ex:tree-count-small örneğindeki sayıdır. $C_4$ döngü çizgesi için indirgenmiş matrisin köşegeninde 2, köşegenin yanındaki elemanlarda $-1$ vardır ve determinantı $4 = \tau(C_4)$ olur.

$n - 1$ boyutlu bir matrisin determinantı yok etmeyle yaklaşık $n^3$ adım alır. Bu yüzden teorem, bin köşeli bir çizge için $\tau(G)$ değerini kısa sürede verir. Oysa kapsayan ağaç sayısının kendisi binlerce basamaklı olabilir.

::: check chk:tree-matrix-tree
1. $(1, 2, 3)$ yolunun Laplace matrisini yazın ve $\det L_2$ değerini bulun.
2. $K_{1,3}$ yıldızı için her $v$ köşesinde $\det L_v$ kaçtır?
3. $G$, bir köşeyi paylaşan iki üçgenden oluşan çizge olsun. @chk:tree-spanning kullanarak $\det L_v$ değerini tahmin edin.
:::
