---
title: "Bağlantı: üniter operatörler ve tensör çarpımları"
source: content/D14-computational-complexity/08-quantum/09-bqpc-link-unitary.md
source_hash: "248dde9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım A2 İleri Doğrusal Cebir okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Tensör çarpımları ve karmaşık genlikler {#sec:bqpc-link-tensor link=A2}

A2'de $m$ kübitin uzayı, bir kübitin $V$ uzayının $m$ kopyasının $V \otimes \dots \otimes V$ tensör çarpımıdır (@def:tp-tensor-product) ve $\lvert x \rangle$, $\lvert x_1 \rangle \otimes \dots \otimes \lvert x_m \rangle$ tensörüdür. Bir çarpım durumu bir $\lvert \psi \rangle \otimes \lvert \varphi \rangle$ saf tensörüdür. Dolanık bir durum, @pit:tp-not-pure içindeki gibi, saf olmayan bir durumdur. İlk $k$ kübit üzerindeki bir $U$ kapısı, matrisi bir Kronecker çarpımı olan $U \otimes I$ dönüşümüdür (@sec:tp-kronecker). A2'de $\langle u, v \rangle$ işareti bir iç çarpımdır, burada ise bir ikilinin kodudur.

Bir kopya, $\lvert \psi \rangle$'yi $\lvert \psi \rangle \otimes \lvert \psi \rangle$'ye gönderirdi. Bu dönüşüm doğrusal değildir: $2 \lvert \psi \rangle$ için $4$ çarpanı verir.

Kuantum hesaplama kitapları, $a_x$ karmaşık genlikleri ve $\sum_x |a_x|^2 = 1$ olan durumlar alır. Kapılar üniter matrislerdir (@def:cip-unitary) ve bir $x$ kelimesinin olasılığı $|a_x|^2$'dir. Bir kübit daha, karmaşık sayıların yerini tutar.

::: proposition prop:bqpc-real (Gerçek genlikler yeterlidir) {lean="none: a computation with blocks; Mathlib has no quantum states"}
$A$ ve $B$ gerçek matrisler olmak üzere bir $U = A + \mathrm{i} B$ kare matrisi için şu olsun:
$$ \widetilde U = \begin{pmatrix} A & -B \\ B & A \end{pmatrix} . $$
$\lvert a \rangle$ ve $\lvert b \rangle$ gerçek vektörler olmak üzere bir $\lvert \psi \rangle = \lvert a \rangle + \mathrm{i} \lvert b \rangle$ vektörü için, önde bir kübit daha olmak üzere $\lvert \widetilde \psi \rangle = \lvert 0 \rangle \lvert a \rangle + \lvert 1 \rangle \lvert b \rangle$ olsun.

1. $U$ üniter ise $\widetilde U$ ortogonaldir ve $\lvert \varphi \rangle = U \lvert \psi \rangle$ için $\widetilde U \lvert \widetilde \psi \rangle = \lvert \widetilde \varphi \rangle$ olur.
2. $\lvert \widetilde \psi \rangle$'nin eski kübitlerinin bir ölçümünün olasılıkları, $\lvert \psi \rangle$'nin ölçümününkilerle aynıdır.
:::

::: proof
$U \lvert \psi \rangle = (A \lvert a \rangle - B \lvert b \rangle) + \mathrm{i} (B \lvert a \rangle + A \lvert b \rangle)$ olur. Bu iki gerçek vektör $\widetilde U \lvert \widetilde \psi \rangle$'nin iki yarısıdır. $\lvert \widetilde \psi \rangle$ vektörünün uzunluğu $\lvert \psi \rangle$'ninkiyle aynıdır, çünkü $\sum_x (a_x^2 + b_x^2) = \sum_x |a_x + \mathrm{i} b_x|^2$'dir. Üniter bir $U$ uzunlukları korur (@thm:cip-unitary-equivalent), dolayısıyla gerçek $\widetilde U$ matrisi her gerçek vektörün uzunluğunu korur ve ortogonaldir. Madde 2'deki ölçümde $x$ kelimesinin olasılığı $a_x^2 + b_x^2 = |a_x + \mathrm{i} b_x|^2$'dir. Aynısı kelimeler üzerindeki toplamlar için, dolayısıyla eski kübitlerin yalnızca bazılarını ölçtüğümüzde de geçerlidir.
:::

$k$ kübit üzerinde karmaşık kapıları olan bir devre, $k + 1$ kübit üzerinde gerçek kapıları olan bir devre olur. Bütün kapılar tek yeni kübiti paylaşır. Yalnızca ifade edilen @thm:bqpc-shi gereğince Hadamard kapıları ve Toffoli kapıları bu gerçek kapılara yaklaşır.

::: check chk:bqpc-link-unitary
1. Üçüncü Pauli kapısı $Y = \begin{pmatrix} 0 & -\mathrm{i} \\ \mathrm{i} & 0 \end{pmatrix}$'dir. $\widetilde Y$'yi yazın.
2. $\lvert \varphi \rangle = \mathrm{i} \lvert \psi \rangle$'ye hangi $\lvert \widetilde \varphi \rangle$ vektörü karşılık gelir? Eski kübitlerin bir ölçümü $\mathrm{i}$ çarpanını gösterir mi?
:::
