---
title: İş ve iç çarpım
source: content/S23-vectors-and-complex-numbers/03-dot-product/01-work.md
source_hash: "b3efef6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fizikte, bir cismi $\mathbf{d}$ vektörü kadar yer değiştiren sabit bir $\mathbf{F}$ kuvveti iş yapar. Kuvvet hareketin yönünü gösteriyorsa iş, kuvvetin büyüklüğü ile yolun çarpımıdır: $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert$. 20 m boyunca 50 N'luk bir çekme 1000 J (joule) iş yapar. Kuvvet harekete bir açıyla etki ediyorsa yalnızca hareket boyunca olan kısmı sayılır (@fig:dot-work).

::: figure fig:dot-work {fig=s23-dot-work width=0.95}
Bir kuvvetin işi üç adımda. (a) $\mathbf{F}$ kuvveti $\mathbf{d}$ hareketinin yönünü gösterir. (b) Kuvvet hareketle bir açı yapar. (c) $\mathbf{F}$'yi, $\mathbf{d}$ boyunca olan bir kısma ve ona dik olan bir kısma ayırın; yalnızca ilk kısım iş yapar.
:::

$x$ eksenini hareket boyunca alın. Böylece $d_1 > 0$ olmak üzere $\mathbf{d} = (d_1, 0)$ olur. $\mathbf{F} = (F_1, F_2)$ olsun. Kuvvetin hareket boyunca olan kısmı $F_1\mathbf{e}_1$, harekete dik olan kısmı $F_2\mathbf{e}_2$'dir. Demek ki iş $F_1 d_1$'dir. $d_2 = 0$ olduğu için bunu $F_1 d_1 + F_2 d_2$ diye de yazabiliriz. Bileşenlerin çarpımlarının bu toplamı yeni çarpımdır.

::: definition def:dot-coordinates (Bileşenlerle iç çarpım)
$\mathbf{u} = (u_1, u_2)$ ve $\mathbf{v} = (v_1, v_2)$ olsun. $\mathbf{u}$ ile $\mathbf{v}$'nin iç çarpımı şu sayıdır:
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2. $$ {#eq:dot-coordinates}
:::

::: lean def:dot-coordinates
:::

[[dot-product>|İç çarpım]] birinci bileşenleri çarpar, ikinci bileşenleri çarpar ve iki sonucu toplar. Sonucu bir vektör değil, bir sayıdır. Bu yüzden ona [skaler çarpım]{.idx} da denir. $\mathbf{u} \cdot \mathbf{v}$ ifadesini “u nokta v” diye okuruz. Kısım 3'te iç çarpımın yalnızca $x$ ekseni boyunca değil, her yöndeki hareket için işi verdiğini ispatlayacağız.

::: example ex:dot-compute
$$ \begin{bmatrix} 3 \\ -1 \end{bmatrix} \cdot \begin{bmatrix} 2 \\ 5 \end{bmatrix} = 3 \cdot 2 + (-1) \cdot 5 = 1, \qquad \begin{bmatrix} 1 \\ 2 \end{bmatrix} \cdot \begin{bmatrix} -2 \\ 1 \end{bmatrix} = -2 + 2 = 0. $$
Ayrıca $\mathbf{e}_1 \cdot \mathbf{e}_1 = 1$, $\mathbf{e}_2 \cdot \mathbf{e}_2 = 1$ ve $\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$ olur.
:::

::: example ex:dot-sled
Başlangıçtaki çocuk, yerle $30^\circ$ açı yapan bir ip boyunca 50 N'luk kuvvetle çekiyor ve kızak 20 m gidiyor. $x$ ekseni yer boyunca alınırsa
$$ \mathbf{F} = 50\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 43.3 \\ 25 \end{bmatrix}, \qquad \mathbf{d} = \begin{bmatrix} 20 \\ 0 \end{bmatrix}. $$
İş $\mathbf{F} \cdot \mathbf{d} \approx 43.3 \cdot 20 + 25 \cdot 0 = 866$ J'dür. 25 N'luk yukarı doğru kısım iş yapmaz. Aynı 50 N'luk kuvvetle yer boyunca çekmek 1000 J iş yapardı.
:::

## Bir vektörün kendisiyle iç çarpımı

İç çarpım ile uzunluk arasındaki ilk bağ doğrudandır.

::: proposition prop:dot-self (Bir vektörün kendisiyle iç çarpımı)
Her $\mathbf{v}$ vektörü için
$$ \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-self}
:::

::: proof
$\mathbf{v} = (v_1, v_2)$ için $\mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2$ olur ve bu, @eq:coord-length gereğince $\lVert \mathbf{v} \rVert^2$'dir.
:::

::: lean prop:dot-self
:::

Böylece $\lVert \mathbf{v} \rVert = \sqrt{\mathbf{v} \cdot \mathbf{v}}$ olur. A1 Doğrusal Cebir'de bu, herhangi sayıda bileşeni olan vektörler için uzunluğun tanımıdır.

::: pitfall pit:dot-is-a-number (İç çarpım bir sayıdır)
$(1, 2) \cdot (3, 4)$ ifadesi $3 + 8 = 11$ eder, yani bir sayıdır. $(3, 8)$ vektörü değildir. Sonuç bir sayı olduğu için bazı ifadelerin anlamı yoktur. $\mathbf{u} \cdot \mathbf{v} \cdot \mathbf{w}$ ifadesinde ilk iç çarpım bir sayı verir ve bir sayı, $\mathbf{w}$ vektörüyle iç çarpıma sokulamaz. $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ ifadesinin anlamı vardır: $\mathbf{w}$ vektörünün $\mathbf{u} \cdot \mathbf{v}$ sayısıyla çarpımıdır. Hesaplamadan önce her parça için şunu sorun: bu bir sayı mı, bir vektör mü?
:::

Aynı soru ikinci bir hatayı da yakalar. Bir vektörün uzunluğu çift çubukla yazılır: $\lVert \mathbf{v} \rVert$. İç çarpım bir sayıdır, bu yüzden büyüklüğü mutlak değerin tek çubuklarıyla yazılır: $|\mathbf{u} \cdot \mathbf{v}|$.

::: check chk:dot-work
1. $(4, -3) \cdot (2, 6)$ ve $(-1, -5) \cdot (-2, 3)$ değerlerini hesaplayın.
2. $(\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w})$ bir sayı mı, bir vektör mü, yoksa anlamsız mı? $\mathbf{u} + \mathbf{v} \cdot \mathbf{w}$ için de söyleyin.
3. $(6, 8)$ N'luk bir kuvvet bir cismi $(3, 0)$ m kadar yer değiştiriyor. İşi bulun.
:::
