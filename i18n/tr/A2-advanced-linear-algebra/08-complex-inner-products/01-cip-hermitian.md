---
title: Hermitsel iç çarpımlar
source: content/A2-advanced-linear-algebra/08-complex-inner-products/01-cip-hermitian.md
source_hash: "54f07831"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içinde bir vektörün uzunluğu standart iç çarpımdan gelir. $\mathbb{C}^n$ içinde aynı formül hemen bozulur. $(1, i)$ vektörü $1 \cdot 1 + i \cdot i = 0$ verir, $(1, 2i)$ vektörü ise $1 - 4 = -3$ verir. Yani “uzunluğun karesi” 0 ya da negatif olabilir. Tek bir karmaşık sayı için 0'a olan uzaklığın karesi $z^2$ değil, $|z|^2 = \overline{z} z$ olur. Bu yüzden $\mathbb{C}^n$ içinde uzunlukları veren çarpım, iki vektörden birinin elemanlarının eşleniğini almalıdır. Bu kısımda bu çarpımın kurallarını buluyor ve onları bir tanıma dönüştürüyoruz.

## $\mathbb{C}^n$ içindeki iç çarpım

$\mathbb{C}^n$ içindeki $z$ ve $w$ için şunu tanımlayın:
$$ \langle z, w \rangle = \overline{z_1} w_1 + \overline{z_2} w_2 + \dots + \overline{z_n} w_n . $$ {#eq:cip-standard}
O zaman $\langle z, z \rangle = |z_1|^2 + \dots + |z_n|^2$ olur ve bu, $z \neq 0$ için pozitiftir. Eşlenik birinci vektörün üzerinde durur, bu yüzden çarpım ikinci yuvada doğrusaldır. İki vektörün yeri değiştirilince her terimin eşleniği alınmış olur, dolayısıyla $\langle w, z \rangle = \overline{\langle z, w \rangle}$ olur.

::: example ex:cip-c2 ($\mathbb{C}^2$ içinde bir hesap)
$z = (1 + i, 1 + 2i)$ ve $w = (3, 1 - i)$ alın. $z$'nin elemanlarının eşlenikleri $1 - i$ ve $1 - 2i$'dir, bu yüzden
$$ \langle z, w \rangle = (1 - i) \cdot 3 + (1 - 2i)(1 - i) = (3 - 3i) + (-1 - 3i) = 2 - 6i . $$
Diğer sırayla, $\langle w, z \rangle = 3(1 + i) + (1 + i)(1 + 2i) = (3 + 3i) + (-1 + 3i) = 2 + 6i$ olur ve bu, $\langle z, w \rangle$'nin eşleniğidir. $z$'nin uzunluğu $\langle z, z \rangle = |1 + i|^2 + |1 + 2i|^2 = 2 + 5 = 7$ değerinden gelir, yani $\lVert z \rVert = \sqrt 7$.
:::

@fig:cip-c2-vector içindeki resim $z$'yi, her elemanın düzleminde bir ok olmak üzere iki ok olarak, $iz$ ile birlikte çizer. $\mathbb{R}^4$ içinde okunduğunda $z$ ve $iz$ vektörleri diktir. Ama $\langle z, iz \rangle = i\langle z, z \rangle = 7i$ olur: karmaşık iç çarpım $iz$'yi $z$'nin bir katı olarak görür.

::: figure fig:cip-c2-vector {fig=a2-cip-c2-vector width=0.9}
$\mathbb{C}^2$ içindeki $z = (1 + i, 1 + 2i)$ vektörü, her elemanın karmaşık düzleminde bir ok olmak üzere iki ok olarak çizilmiştir (renkli). Kesikli oklar $iz = (-1 + i, -2 + i)$ vektörünü gösterir: her ok çeyrek tur döner ve uzunluğunu korur. $\mathbb{R}^4$ içinde okunduğunda $z$ ve $iz$ diktir, ama $\langle z, iz \rangle = 7i$.
:::

Matris biçiminde, $(\overline{z_1}, \dots, \overline{z_n})$ satırına $z^*$ deyin. O zaman $\langle z, w \rangle = z^* w$ olur, yani bir satır çarpı bir sütun. Bu, A1'deki $\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$ formülünün yerini alır.

## Tanım

@eq:cip-standard içindeki üç özelliği tanım olarak alırız.

::: definition def:cip-hermitian-inner-product (Hermitsel iç çarpım)
$V$, $\mathbb{C}$ üzerinde bir vektör uzayı olsun. $V$'nin her $u$, $v$ vektör çiftine bir $\langle u, v \rangle$ karmaşık sayısı karşılık getiren ve $V$ içindeki bütün $u$, $v$, $w$ ile her $c$ karmaşık sayısı için aşağıdaki koşulları sağlayan kurala $V$ üzerinde bir **Hermitsel iç çarpım** (Hermitian inner product) denir:

1. $\langle u, v + w \rangle = \langle u, v \rangle + \langle u, w \rangle$ ve $\langle u, cv \rangle = c\langle u, v \rangle$ (ikinci yuvada doğrusallık);
2. $\langle v, u \rangle = \overline{\langle u, v \rangle}$ (eşlenik simetri);
3. $\langle v, v \rangle \ge 0$ ve $\langle v, v \rangle = 0$ yalnızca $v = 0$ için (pozitiflik).

$\mathbb{C}$ üzerinde bir vektör uzayı ile bu uzay üzerindeki bir Hermitsel iç çarpımın oluşturduğu ikiliye **karmaşık iç çarpım uzayı** (complex inner product space) denir. $v$'nin uzunluğu $\lVert v \rVert = \sqrt{\langle v, v \rangle}$'dir ve $\langle u, v \rangle = 0$ olduğunda $u$ ve $v$ ortogonaldir.
:::

::: lean def:cip-hermitian-inner-product
:::

Tanımın 2. maddesinde $u = v$ alınırsa $\langle v, v \rangle = \overline{\langle v, v \rangle}$ bulunur, yani $\langle v, v \rangle$ gerçektir ve 3. madde anlam kazanır. 1. ve 2. maddeler birlikte birinci yuvadaki davranışı verir:
$$ \langle u + w, v \rangle = \langle u, v \rangle + \langle w, v \rangle, \qquad \langle cu, v \rangle = \overline{c}\,\langle u, v \rangle . $$ {#eq:cip-first-slot}
İkinci formül için, $\langle cu, v \rangle = \overline{\langle v, cu \rangle} = \overline{c}\,\overline{\langle v, u \rangle} = \overline{c}\langle u, v \rangle$. Bu iki özelliği olan bir dönüşüme [eşlenik doğrusal]{.idx} denir. Bir yuvada doğrusal, öbür yuvada eşlenik doğrusal olan iki vektörlü bir fonksiyona [bir buçuk doğrusal]{.idx} denir.

Her vektör ve her skaler gerçek olduğunda eşlenikler hiçbir şey yapmaz. O zaman üç madde, gerçek bir [[inner-product|iç çarpım]] (@def:inner-product, A1) kurallarıdır. Bu yüzden bu bölümde $i$ kullanmayan her ispat $\mathbb{R}$ üzerinde de geçerlidir.

::: check chk:cip-first-slot
$\langle u, v \rangle = 2 + i$ olsun. $\langle iu, v \rangle$, $\langle u, iv \rangle$ ve $\langle v, u \rangle$ değerlerini bulun.
:::

## Eşlenik devrik

Matrisler için, eşleniklerden oluşan $z^*$ satırının genel bir biçimi vardır.

::: definition def:cip-conjugate-transpose (Eşlenik devrik)
$m \times n$ boyutlu karmaşık bir $A$ matrisi için elemanları $(A^*)_{jk} = \overline{a_{kj}}$ olan $n \times m$ boyutlu $A^*$ matrisine $A$'nın **eşlenik devrik** (conjugate transpose) matrisi denir. Bu matris, $A$'nın devriğinin her elemanının eşleniği alınarak elde edilir.
:::

::: lean def:cip-conjugate-transpose
:::

Örneğin,
$$ A = \begin{pmatrix} 1 & i \\ 2 - i & 3 \end{pmatrix}, \qquad A^* = \begin{pmatrix} 1 & 2 + i \\ -i & 3 \end{pmatrix} . $$
Gerçek bir matris için $A^* = A^{\mathsf T}$ olur. Devriğin kuralları geçerli kalır, ama bir skaler dışarıya eşleniği alınarak çıkar:
$$ (A + B)^* = A^* + B^*, \quad (cA)^* = \overline{c}A^*, \quad (AB)^* = B^*A^*, \quad (A^*)^* = A . $$
Eşlenik devrik, bir matrisi iç çarpımın bir yuvasından diğerine taşır. $m \times n$ boyutlu $A$, $\mathbb{C}^n$ içindeki $z$ ve $\mathbb{C}^m$ içindeki $w$ için,
$$ \langle Az, w \rangle = (Az)^* w = z^* A^* w = \langle z, A^*w \rangle . $$ {#eq:cip-move}
@sec:cip-adjoint, @eq:cip-move bağıntısını bir doğrusal dönüşümün eşleniğine dönüştürür.

## Başka iç çarpımlar

::: example ex:cip-weighted (Ağırlıklı bir çarpım)
$p_1, \dots, p_n$ pozitif gerçek sayılar olsun. O zaman $\langle z, w \rangle_p = p_1\overline{z_1}w_1 + \dots + p_n\overline{z_n}w_n$, $\mathbb{C}^n$ üzerinde bir Hermitsel iç çarpımdır. 2. madde her $p_k$'nin gerçek olmasını, 3. madde her $p_k$'nin pozitif olmasını ister.
:::

::: example ex:cip-functions (Bir çember üzerinde karmaşık fonksiyonlar)
$V$, $f(0) = f(2\pi)$ olan sürekli $f : [0, 2\pi] \to \mathbb{C}$ fonksiyonlarının uzayı olsun. Böyle bir fonksiyon, gerçek sürekli $g$ ve $h$ ile $f = g + ih$ biçimindedir ve integrali $\int f = \int g + i\int h$ olur. Şunu yazın:
$$ \langle f, g \rangle = \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g(x)\,dx . $$ {#eq:cip-integral}
Tanımın 1. ve 2. maddeleri integralin kurallarından çıkar. 3. madde için, $\langle f, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx$ olur ve A1'deki sürekli fonksiyon argümanı, $f \neq 0$ olduğunda bunun pozitif olduğunu gösterir. $k$ tam sayıları için $e_k(x) = e^{ikx}$ fonksiyonları $V$ içindedir. $j \neq k$ için,
$$ \langle e_j, e_k \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ijx}e^{ikx}\,dx = \frac{1}{2\pi}\left[\frac{e^{i(k - j)x}}{i(k - j)}\right]_0^{2\pi} = 0, $$
çünkü $e^{2\pi i(k - j)} = 1$. $j = k$ için integrali alınan fonksiyon 1'dir, bu yüzden $\langle e_k, e_k \rangle = 1$. $e_k$ fonksiyonları ortonormaldir ve @sec:cip-fourier bu olgu üzerine kurulur.
:::

## Yuvaların diğer sırası

Axler [@axler2024] ve Halmos [@halmos1958] dâhil birçok kitap eşleniği ikinci vektöre koyar. Onların $(u, v)$ çarpımı birinci yuvada doğrusaldır ve $(u, v) = \langle v, u \rangle$ olur. Biz üç nedenle ikinci yuvayı kullanıyoruz. Fizik, Dirac'tan [@dirac1939] beri $\langle u | v \rangle$ yazar ve eşlenik solda durur. Lean kütüphanesi Mathlib de aynı sırayı kullanır. Ayrıca $\langle z, w \rangle = z^*w$ soldan sağa okunur.

::: pitfall pit:cip-order (İki sırayı karıştırmak)
Diğer sırayı kullanan bir kitapta $(cu, v) = c\,(u, v)$ olur. Hiç değiştirmeden kopyalanırsa bu kural $\langle cu, v \rangle = c\langle u, v \rangle$ olur ve bu, $c = i$ için yanlıştır. Bir formülü kopyalamadan önce her $(x, y)$ ifadesini $\langle y, x \rangle$ olarak yeniden yazın.
:::

## İç çarpımı hesaplamak

Bu kitabın Go paketi `cmat`, karmaşık vektörleri `complex128` dilimleri olarak tutar. `Inner` fonksiyonu, eşlenik birinci argümanda olacak şekilde @eq:cip-standard formülünü hesaplar.

```go file=examples/A2/cmat/cmat.go region=inner
var s complex128
for k := range u {
    s += cmplx.Conj(u[k]) * v[k]
}
return s
```

Paketin testleri, rastgele girdilerle @ex:cip-c2 örneğini, doğrusallık kurallarını ve @eq:cip-move bağıntısını kontrol eder.
