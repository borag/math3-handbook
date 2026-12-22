---
title: Yine değişmeli gruplar
source: content/A4-rings/09-pid-modules/09-snf-abelian.md
source_hash: "5328b38b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R = \mathbb{Z}$ alın. $\mathbb{Z}$ üzerinde bir modül bir değişmeli gruptur (@prop:modh-abelian-z), bu yüzden bu bölümün sonuçları özel durum olarak A3'ün sonuçlarını verir.

::: corollary cor:snf-abelian-groups (Sonlu üreteçli değişmeli gruplar)
1. $\mathbb{Z}^n$'nin bir alt grubu, serbesttir ve rankı en çok $n$'dir (@thm:fab-subgroup-free).
2. Sonlu üreteçli bir değişmeli grup, $1 < d_1 \mid d_2 \mid \dots \mid d_t$ olacak biçimde $d_i$ tam sayıları için $\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_t$ grubuna izomorftur. $s$ ve $d_i$ sayıları grup tarafından belirlenir (@thm:fab-structure ve @thm:fab-uniqueness).
3. Grup ayrıca $\mathbb{Z}^s$ ile asal kuvvet mertebeli devirli grupların bir direkt toplamına da izomorftur. Bu mertebeler, tekrarlarıyla birlikte, grup tarafından belirlenir.
:::

::: proof
Bunlar $R = \mathbb{Z}$ için @thm:snf-submodule-free, @thm:snf-structure, @thm:snf-uniqueness ve @thm:snf-elementary sonuçlarıdır. $\mathbb{Z}$'nin tersinir elemanları $\pm 1$'dir, bu yüzden her $d_i$'yi pozitif alabiliriz ve o zaman tek türlü belirlenir.
:::

A3'teki ispatlar ve buradaki ispatlar aynı algoritmayı çalıştırır. A3, $\mathbb{Z}$ üzerindeki bir matrisi kalanlı bölmeyle indirgedi ve bir elemanın $|a|$ büyüklüğü her adımda azaldı. Burada bölmenin yerini bir Bézout adımı alır ve $\ell(a)$ uzunluğu azalır. Bu yüzden bu bölümün ispatları her esas ideal bölgesi için, kalanlı bölmesi olmayan $\mathbb{Z}[(1 + \sqrt{-19})/2]$ gibi halkalar için de çalışır. $R = F[x]$ için bu bölüm, A2'nin kanonik biçimlerini verir. Bu, Bölüm 10'un konusudur.

Yapı teoremi bir şeyleri saymaya da yarar. $\mathbb{Z}^2$ içinde indeksi $n$ olan bir $N$ alt grubu bir kafestir ve $\mathbb{Z}^2 / N$ bölüm grubu mertebesi $n$ olan bir gruptur. @cor:snf-cyclic-test gereğince bölüm grubu, ancak ve ancak $d_1 = 1$ ise, yani $N$'nin bir tabanının matrisinin elemanlarının en büyük ortak böleni $1$ ise devirlidir.

::: proposition prop:snf-sublattice-count (Düzlemde sonlu indeksli alt gruplar)
Her $n \geq 1$ için $\mathbb{Z}^2$ içindeki indeksi $n$ olan alt gruplar, $ad = n$ ve $0 \leq b < d$ olmak üzere $(a, b)$ ve $(0, d)$ tarafından gerilen alt gruplardır ve her biri bir kez görünür. Dolayısıyla bunlardan $\sigma(n) = \sum_{d \mid n} d$ tane vardır. Böyle bir alt gruba göre bölüm grubu, ancak ve ancak $\gcd(a, b, d) = 1$ ise devirlidir.
:::

::: proof
$N$'nin indeksi $n$ olsun. O zaman $n \mathbb{Z}^2 \subseteq N$ olur, çünkü $n$ bölüm grubunu sıfırlar. $N$'nin $(0, y)$ biçimindeki vektörleri $0 \oplus d\mathbb{Z}$ alt grubunu oluşturur ve $(0, n)$'yi içerdiği için $d \geq 1$'dir. $N$'nin vektörlerinin birinci koordinatları $a\mathbb{Z}$ alt grubunu oluşturur ve $a \geq 1$'dir. $(a, b) \in N$ seçin. $(0, d)$'nin katlarını ekleyebiliriz, bu yüzden $0 \leq b < d$ olan böyle tek bir vektör vardır.

$(x, y) \in N$ olsun. O zaman bir $k$ tam sayısı için $x = ka$ olur ve $(x, y) - k(a, b) = (0, y - kb)$ vektörü $N$ içindedir, yani $(0, d)$'nin bir katıdır. Dolayısıyla $(a, b)$ ve $(0, d)$, $N$'yi gerer. $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}$ matrisinin determinantı $ad$'dir, bu yüzden @prop:fab-index-det gereğince indeks $ad$'dir ve $ad = n$ olur. $a$, $d$ ve $b$ sayıları $N$ tarafından belirlenir, bu yüzden farklı üçlüler farklı alt gruplar verir. $n$'nin her $d$ böleni için $b$'nin $d$ seçeneği vardır ve bu $\sigma(n)$ alt grup verir.

Bölüm grubu, ancak ve ancak $d_1 = 1$ ise devirlidir. @prop:snf-minors gereğince $d_1$, $a$, $b$, $0$ ve $d$ elemanlarının en büyük ortak bölenidir.
:::

@fig:snf-sublattice-count, $n \leq 40$ için sayımı gösteriyor. Kare çarpanı olmayan $n$ için her bölüm grubu devirlidir, nitekim @cor:snf-cyclic-test bunu öngörür: $d_1 \mid d_2$ olmak üzere $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ olan ve mertebesi $n$ olan bir grup için $d_1^2 \mid n$ olur. @exr:snf-sublattice-count, bölüm grubu devirli olanların sayısının $n \prod_{p \mid n} (1 + 1/p)$ olduğunu gösterir.

::: figure fig:snf-sublattice-count {fig=a4-snf-sublattice-count width=0.95}
$n = 1, \dots, 40$ için $\mathbb{Z}^2$ içindeki indeksi $n$ olan alt grupların $\sigma(n)$ sayısı. Her çubuğun alt kısmı bölüm grubu devirli olan alt grupları sayar. Yalnızca $n$'nin bir kare çarpanı olduğunda bulunan üst kısım, bölüm grubu $\mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2$ ve $d_1 > 1$ olan alt grupları sayar. $n = 36$ için kısımlar $72$ ve $19$'dur.
:::

::: example ex:snf-index-four (İndeksi 4 olan alt gruplar)
$4$'ün bölenleri $1 + 2 + 4 = 7$ alt grup verir. $a = 4$, $d = 1$ ile: $(4, 0), (0, 1)$ tarafından gerilen alt grup. $a = 2$, $d = 2$ ile: $(2, 0), (0, 2)$ ve $(2, 1), (0, 2)$. $a = 1$, $d = 4$ ile: $b = 0, 1, 2, 3$ için $(1, b), (0, 4)$. Yalnızca $(2, 0)$ ve $(0, 2)$ tarafından gerilen $2\mathbb{Z}^2$ için $\gcd(a, b, d) = 2$ olur. Bölüm grubu $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir. Diğer altı bölüm grubu $\mathbb{Z}/4$'tür.
:::

::: check chk:snf-abelian
1. Mertebesi $72$ olan, izomorfizma farkıyla kaç değişmeli grup vardır?
2. $\mathbb{Z}^2$'nin indeksi $6$ olan kaç alt grubu vardır ve bütün bölüm grupları devirli midir?
3. $(2, 2)$ ve $(0, 4)$ tarafından gerilen alt grup, @prop:snf-sublattice-count içindeki alt gruplardan biri midir? Bölüm grubu nedir?
:::
