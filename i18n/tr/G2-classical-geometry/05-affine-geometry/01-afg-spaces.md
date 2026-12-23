---
title: Afin uzaylar
source: content/G2-classical-geometry/05-affine-geometry/01-afg-spaces.md
source_hash: "3c433b82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[vector-space]] olan $\mathbb{R}^2$ içinde orijin özeldir: sıfır vektörüdür. Geometrinin düzleminde hiçbir nokta özel değildir. İki noktayı toplayamazsınız ama $Q - P$ farkı, $P$'yi $Q$'ya götüren vektördür.

::: definition def:afg-affine-space (Afin uzay)
$V$, bir $F$ cismi üzerinde bir vektör uzayı olsun. $V$ üzerinde bir **afin uzay** (affine space), bir noktaya bir vektör ekleyen bir kuralı olan boş olmayan bir $\mathcal{A}$ kümesidir: her $P$ noktası ve her $v \in V$ için kural bir $P + v$ noktası verir. Kural üç koşulu sağlamalıdır.

1. Her $P$ noktası için $P + 0 = P$.
2. Her $P$ noktası ve her $u, v \in V$ için $(P + u) + v = P + (u + v)$.
3. Herhangi iki $P$ ve $Q$ noktası için $P + v = Q$ olacak biçimde tek bir $v \in V$ vardır. $v = Q - P$ yazarız.

$\mathcal{A}$'nın elemanları noktalardır, $V$ uzayı $\mathcal{A}$'nın yönüdür ve $\mathcal{A}$'nın boyutu $\dim V$'dir.
:::

::: lean def:afg-affine-space
:::

Birçok kitap $Q - P$ için $\overrightarrow{PQ}$ yazar.

::: example ex:afg-spaces (Üç afin uzay)
1. Her $V$ vektör uzayı, kendisi üzerinde bir afin uzaydır ve $P + v$, $V$ içindeki toplamdır. Özel olarak $F^n$, $F^n$ üzerinde bir afin uzaydır ve $Q - P$ iki vektörün farkıdır.
2. $Mx = b$ doğrusal denklem sisteminin çözümlerinin $S$ kümesi boş değilse, $M$'nin sıfır uzayı $N$ üzerinde bir afin uzaydır. Bir çözüme $N$'nin bir vektörünü eklemek bir çözüm verir ve iki çözümün farkı $N$'nin bir vektörüdür.
3. $\mathbb{R}^3$ içindeki $z = 1$ düzlemi, $z = 0$ düzlemi üzerinde bir afin uzaydır.
:::

$P$, $Q$, $R$ noktaları için 2. koşul şunu verir:
$$ (Q - P) + (R - Q) = R - P . $$
Bu, [Chasles bağıntısı]{.idx}dır. Bu bağıntıdan $P - Q = -(Q - P)$ çıkar.

## Afin bileşimler

Bir $O$ orijini seçmek, $P \mapsto P - O$ ile $\mathcal{A}$'yı $V$'nin bir kopyası yapar. Noktaların bazı ağırlıklı toplamları bu seçime bağlı değildir.

::: definition def:afg-affine-combination (Afin bileşim)
$P_1, \dots, P_k$ noktalar ve $\lambda_1, \dots, \lambda_k \in F$, $\lambda_1 + \dots + \lambda_k = 1$ olsun. Noktaların bu ağırlıklarla **afin bileşim**i (affine combination), herhangi bir $O$ noktası için
$$ \lambda_1 P_1 + \dots + \lambda_k P_k = O + \lambda_1 (P_1 - O) + \dots + \lambda_k (P_k - O) , $$
noktasıdır.
:::

::: lean def:afg-affine-combination
:::

::: proposition prop:afg-combination-origin (Afin bileşimler orijine bağlı değildir)
$\lambda_1 + \dots + \lambda_k = 1$ ise $O + \sum_i \lambda_i (P_i - O)$ noktası her $O$ seçimi için aynıdır. $\lambda_1 + \dots + \lambda_k = 0$ ise $\sum_i \lambda_i (P_i - O)$ vektörü her $O$ seçimi için aynıdır.
:::

::: proof
$O'$ ikinci bir nokta ve $u = O - O'$ olsun. Chasles bağıntısına göre $P_i - O' = (P_i - O) + u$. Böylece
$$ O' + \sum_i \lambda_i (P_i - O') = O' + \Bigl( \sum_i \lambda_i \Bigr) u + \sum_i \lambda_i (P_i - O) . $$
Ağırlıkların toplamı $1$ ise sağ taraf $O' + u + \sum_i \lambda_i (P_i - O) = O + \sum_i \lambda_i (P_i - O)$ olur. Toplamları $0$ ise $u$'lu terim sıfırdır ve vektör kısmı $O$ ve $O'$ için aynıdır.
:::

::: lean prop:afg-combination-origin
:::

Demek ki ağırlıklarının toplamı $0$ olan noktaların toplamı, $Q - P$ gibi bir vektördür ve onu da $\sum_i \lambda_i P_i$ diye yazarız. Diğer ağırlıklı toplamlar bir orijine ihtiyaç duyar.

$P \ne Q$ olan iki noktanın $(1 - t) P + t Q = P + t (Q - P)$ afin bileşimleri, @fig:afg-combination içindeki (a) resminde olduğu gibi $PQ$ doğrusunu oluşturur. $t = 1/2$ değeri orta noktayı verir. Üç noktanın $\tfrac13 P + \tfrac13 Q + \tfrac13 R$ afin bileşimi, onların [ağırlık merkezi]{.idx}dir.

::: figure fig:afg-combination {fig=g2-afg-combination}
Afin bileşimler. (a) $PQ$ doğrusu üzerindeki $(1 - t) P + t Q$ noktaları. (b) $X = \tfrac12 P + \tfrac14 Q + \tfrac14 R$ noktasının ağırlıkları pozitiftir ve üçgenin içinde yer alır, $Y = -\tfrac12 P + Q + \tfrac12 R$ ise dışında yer alır.
:::

## Barisentrik koordinatlar

$\mathcal{A}$'nın boyutu $n$ olsun ve $P_0, \dots, P_n$, $P_1 - P_0, \dots, P_n - P_0$ vektörleri $V$'nin bir [[basis]]ı olacak biçimde noktalar olsun. Böyle bir liste bir afin tabandır (@def:afg-affine-independent).

::: theorem thm:afg-barycentric-unique (Barisentrik koordinatlar)
$P_0, \dots, P_n$, $\mathcal{A}$'nın bir afin tabanı olsun. Her $X$ noktası, toplamı $1$ olan tek bir $(\lambda_0, \dots, \lambda_n)$ ağırlık listesi için $X = \lambda_0 P_0 + \dots + \lambda_n P_n$ afin bileşimidir.
:::

::: proof
$O = P_0$ alın. O zaman $\sum_i \lambda_i = 1$ olmak üzere $X = \sum_i \lambda_i P_i$ eşitliği, $X - P_0 = \sum_{i \ge 1} \lambda_i (P_i - P_0)$ ve $\lambda_0 = 1 - \lambda_1 - \dots - \lambda_n$ demektir. $P_i - P_0$ vektörleri bir taban oluşturur, bu yüzden $X - P_0$ vektörünün bu tabanda tek bir $\lambda_1, \dots, \lambda_n$ koordinat listesi vardır ve $\lambda_0$ bundan çıkar.
:::

::: lean thm:afg-barycentric-unique
:::

::: definition def:afg-barycentric (Barisentrik koordinatlar)
@thm:afg-barycentric-unique içindeki $(\lambda_0, \dots, \lambda_n)$ ağırlıkları, $X$'in $P_0, \dots, P_n$ afin tabanına göre **barisentrik koordinatlar**ıdır (barycentric coordinates).
:::

::: lean def:afg-barycentric
:::

@fig:afg-opening içindeki resimde olduğu gibi, bir $ABC$ üçgeninde bir koordinatı $0$ olan noktalar kenar doğrularını, bütün koordinatları pozitif olan noktalar da iç bölgeyi oluşturur.

::: example ex:afg-barycentric-triangle (Standart üçgen)
$\mathbb{R}^2$ içinde $A = (0, 0)$, $B = (1, 0)$, $C = (0, 1)$ afin tabanını alın. $X = (x, y)$ için $X - A = x (B - A) + y (C - A)$ olur, bu yüzden $X$'in barisentrik koordinatları $(1 - x - y, x, y)$'dir. $(1, 1)$ noktasının koordinatları $(-1, 1, 1)$'dir ve nokta $BC$ kenarının ötesinde yer alır.
:::

$P_i$ noktalarındaki toplamı $m > 0$ olan $m_i$ ağırlıklarının kütle merkezi $\sum_i (m_i / m) P_i$'dir. August Ferdinand Möbius barisentrik koordinatları 1827'de ortaya koydu [@mobius1827].

::: check chk:afg-spaces
1. $2P - Q$ bir nokta mıdır, bir vektör müdür, yoksa hiçbiri mi? $P + Q - 2R$ için ne diyebilirsiniz? $P + Q$ için?
2. $(2, 3)$ noktasının $(0, 0)$, $(1, 0)$, $(0, 1)$ afin tabanına göre barisentrik koordinatlarını bulun.
3. $ABC$ üçgenine göre barisentrik koordinatları $(1/2, 1/2, 0)$ olan nokta hangisidir?
:::
