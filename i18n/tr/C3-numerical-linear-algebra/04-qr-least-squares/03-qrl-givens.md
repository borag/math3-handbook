---
title: Givens dönmeleri
source: content/C3-numerical-linear-algebra/04-qr-least-squares/03-qrl-givens.md
source_hash: "0fcdd9ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yansıma, bir sütunun tamamında aynı anda sıfır oluşturur. Bazen yalnızca tek bir elemanın yok edilmesi gerekir, çünkü diğerleri zaten sıfırdır. O zaman iki koordinatın düzlemindeki bir dönme, sütunun uzunluğuna bağlı olmayan bir maliyetle işi görür.

## Dönmeler

::: definition def:qrl-givens (Givens dönmesi)
$1 \le i < k \le m$ olsun ve $c$ ile $s$, $c^{2} + s^{2} = 1$ olacak şekilde gerçek sayılar olsun. **Givens dönmesi** (Givens rotation) $G(i, k)$, $m$ mertebeli birim matrisin $i$ ve $k$ numaralı satır ve sütunlarındaki elemanları şunlarla değiştirilerek elde edilen matristir:
$$ \begin{pmatrix} g_{ii} & g_{ik} \\ g_{ki} & g_{kk} \end{pmatrix} = \begin{pmatrix} c & s \\ -s & c \end{pmatrix} . $$
:::

::: lean def:qrl-givens
:::

$G(i, k) A$ çarpımı, $A$'nın yalnızca $i$ ve $k$ numaralı satırlarını değiştirir. $i$ numaralı satır, $i$ numaralı satırın $c$ katı artı $k$ numaralı satırın $s$ katı olur. $k$ numaralı satır ise $i$ numaralı satırın $-s$ katı artı $k$ numaralı satırın $c$ katı olur. Bunun maliyeti sütun başına $6$ flop'tur. Matris ortogonaldir, çünkü $i$ ve $k$ numaralı sütunları ortonormaldir ve diğerleri $I$'nın sütunlarıdır. $(a, b) \ne (0, 0)$ sayı çifti için
$$ r = \pm \sqrt{a^{2} + b^{2}} , \qquad c = \frac{a}{r} , \qquad s = \frac{b}{r} $$ {#eq:qrl-givens-cs}
seçimi $\begin{pmatrix} c & s \\ -s & c \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} r \\ 0 \end{pmatrix}$ sonucunu verir, çünkü $c a + s b = (a^{2} + b^{2})/r = r$ ve $-s a + c b = (-b a + a b)/r = 0$. $(a, b) = (3, 4)$ için bu, $c = \tfrac35$, $s = \tfrac45$ ve $r = 5$ demektir.

Hem bir dönme hem de bir yansıma $(3, 4)$'ü $(5, 0)$'a gönderebilir, ama bunlar farklı dönüşümlerdir. Aynası $(-1, 2)$'ye ortogonal olan $\begin{pmatrix} 0.6 & 0.8 \\ 0.8 & -0.6 \end{pmatrix}$ yansımasının determinantı $-1$'dir ve düzlemin yönünü tersine çevirir. Dönmenin determinantı $c^{2} + s^{2} = 1$'dir ve yönü korur.

## c ve s'yi taşma olmadan hesaplamak

@eq:qrl-givens-cs formülü $a$ ve $b$'nin karesini alır. Çift duyarlıkta $a^{2}$, $\lvert a \rvert > 1.3 \cdot 10^{154}$ olduğunda taşar ve $\lvert a \rvert < 1.5 \cdot 10^{-162}$ olduğunda, $r$ normal bir sayı olsa bile, 0'a düşer. Çare, önce büyük sayıya bölmektir.

::: algorithm alg:qrl-givens (Taşmasız bir Givens dönmesi)
1. $b = 0$ ise: $c = 1$, $s = 0$, $r = a$ değerlerini döndürün
2. $\lvert b \rvert > \lvert a \rvert$ ise:
3. | $t \leftarrow a/b$, $\tau \leftarrow \operatorname{sign}(b) \sqrt{1 + t^{2}}$, $s \leftarrow 1/\tau$, $c \leftarrow t/\tau$, $r \leftarrow b \tau$
4. değilse:
5. | $t \leftarrow b/a$, $\tau \leftarrow \operatorname{sign}(a) \sqrt{1 + t^{2}}$, $c \leftarrow 1/\tau$, $s \leftarrow t/\tau$, $r \leftarrow a \tau$
:::

::: proposition prop:qrl-givens-safe (Dönme güvenlidir) {lean="none: the claim is about the intermediate quantities of an algorithm in pseudocode and about overflow in floating point, which Mathlib does not model"}
Kesin aritmetikte @alg:qrl-givens, $c^{2} + s^{2} = 1$ ve $\begin{pmatrix} c & s \\ -s & c \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} r \\ 0 \end{pmatrix}$ koşullarını sağlayan $c$, $s$ ve $r$ değerlerini verir ve $\lvert r \rvert = \sqrt{a^{2} + b^{2}}$ olur. Her ara nicelik mutlak değerce 2 ile ya da $\lvert r \rvert$ ile sınırlıdır. Bu yüzden kayan noktada, $r$ taşmadıkça hiçbir ara sonuç taşmaz.
:::

::: proof
$\lvert b \rvert > \lvert a \rvert$ durumunu alalım. Diğer durum, $a$ ile $b$'nin yerleri değiştirilerek aynı biçimde görülür, $b = 0$ durumu ise doğrudandır. O zaman $\lvert t \rvert < 1$ olur, dolayısıyla $1 \le \lvert \tau \rvert < \sqrt{2}$ olur. $s = 1/\tau$ ve $c = t/\tau$ sayıları büyüklükçe en çok 1'dir ve $c^{2} + s^{2} = (t^{2} + 1)/\tau^{2} = 1$ olur. Sonra, $r = b \tau$ için $r^{2} = b^{2} (1 + a^{2}/b^{2}) = a^{2} + b^{2}$ olur. Son olarak $c a + s b = (t a + b)/\tau = (a^{2}/b + b)/\tau = b \tau^{2}/\tau = r$ ve $-s a + c b = (-a + t b)/\tau = 0$ bulunur. Ara nicelikler $t$, $1 + t^{2}$, $\tau$, $s$ ve $c$'dir ve hepsi mutlak değerce en çok 2'dir. Bir de $r$ vardır.
:::

$\lvert a \rvert \ll \lvert b \rvert$ olduğunda $t$ bölümü alttan taşabilir. Bu zararsızdır: o zaman $c$ çok küçüktür ve mutlak hatası en küçük normal sayıdan düşüktür. `Givens` fonksiyonu algoritmayı izler. $(3, 4)$ için `TestGivens` testi çift duyarlıkta $c = 0.6$, $s = 0.8$ ve $r = 5$ bulur. $(3 \cdot 10^{200}, 4 \cdot 10^{200})$ için @eq:qrl-givens-cs formülü $r = +\infty$ verir, `Givens` ise $r = 4.9999999999999995 \cdot 10^{200}$ döndürür; bu, $5 \cdot 10^{200}$'ün bir son basamak birimi altındadır. $(3 \cdot 10^{-200}, 4 \cdot 10^{-200})$ için formül, iki kare de 0'a düştüğünden $r = 0$ verir, `Givens` ise $5 \cdot 10^{-200}$ döndürür.

## Dönmelerle QR

Dönmeler, dolu bir $m \times n$ matrisi baş mertebeye kadar $3 m n^{2} - n^{3}$ flop ile üçgen biçime indirger. Bu, Householder QR'nin bir buçuk katıdır. Köşegenin altındaki elemanların çoğu zaten sıfır olduğunda, örneğin Bölüm 7'deki QR algoritmasının üzerinde çalıştığı biçim olan bir Hessenberg matrisinde, dönmeler kazandırır.

$n$ mertebeli bir üst Hessenberg matrisi $H$'yi ayrıştırmak için $k$ numaralı dönme $k$ ve $k + 1$ numaralı satırlara etki eder ve $(k + 1, k)$ elemanını sıfır yapar:
$$ G_{n - 1} \cdots G_2 G_1 H = R , \qquad H = G_1^{\mathsf T} G_2^{\mathsf T} \cdots G_{n - 1}^{\mathsf T} R = Q R . $$ {#eq:qrl-hessenberg-qr}
$k$ numaralı dönmenin maliyeti $6 (n - k + 1)$ flop'tur. Bu yüzden ayrışımın maliyeti baş mertebeye kadar $3 n^{2}$ flop'tur. Dolu bir matrisin Householder QR'si için bu, $\tfrac43 n^{3}$'tür. `HessenbergQR` fonksiyonu $R$'yi ve $(c_k, s_k)$ çiftlerini döndürür. `TestHessenbergQR` testi, 8 mertebeli rastgele bir Hessenberg matrisini 7 dönmeyle ayrıştırır ve $\lVert H - Q R \rVert_F / \lVert H \rVert_F = 1.7 \cdot 10^{-16}$ bulur.

$R Q = R G_1^{\mathsf T} \cdots G_{n - 1}^{\mathsf T}$ çarpımı yine bir üst Hessenberg matrisidir. Sağdaki $G_k^{\mathsf T}$ dönmesi $k$ ve $k + 1$ numaralı sütunları birleştirir, bu yüzden sıfırdan farklı bir eleman yalnızca $(k + 1, k)$ konumunda oluşabilir. Bu, Bölüm 7'deki QR algoritmasının adımıdır ve bir Hessenberg matrisinde $O(n^{2})$ flop'a mal olur.

::: check chk:qrl-givens
1. @alg:qrl-givens ile $(a, b) = (-1, 1)$ için $c$, $s$ ve $r$'yi bulun.
2. $G(i, k) A$ çarpımı, satır sayısı ne olursa olsun neden sütun başına $6$ flop'a mal olur?
3. Bir yansıma ve bir dönme, ikisi de $(3, 4)$'ü $(5, 0)$'a gönderiyor. Determinantları kaçtır?
:::
