---
title: Doğrusal denklikler
source: content/T1-elementary-number-theory/01-integers-mod-n/03-zn-linear.md
source_hash: "fbb8e269"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $a$ tersinir elemanına bölme yapılabilir, bu yüzden $ax \equiv b \pmod n$ denkliğinin tek çözümü $x \equiv a^{-1} b$'dir. Bu kısım tersinir elemanlar ve sıfır bölenler dahil her $a$'yı ele alır.

::: definition def:zn-linear-congruence (Doğrusal denklik)
$n \geq 2$ olsun ve $a$ ile $b$ tam sayılar olsun. $x$ bilinmeyenli bir $ax \equiv b \pmod n$ denkliğine **doğrusal denklik** (linear congruence) denir. Bu denkliğin $n$ modülündeki çözümleri, $\mathbb{Z}/n\mathbb{Z}$'nin $ax = b$ eşitliğini sağlayan $x$ sınıflarıdır.
:::

::: lean def:zn-linear-congruence
:::

$6x \equiv 4 \pmod{10}$ denkliğine bakın. 6 ile çarpma $0, 1, \dots, 9$ sayılarını $0, 6, 2, 8, 4, 0, 6, 2, 8, 4$ sayılarına gönderir. Değerler çift sınıflardır ve her biri ikişer kez alınır; @fig:zn-linear içindeki resim 4'te biten iki oku gösterir. Böylece denkliğin iki çözümü vardır, 4 ve 9; $6x \equiv 5 \pmod{10}$ denkliğinin ise hiç çözümü yoktur.

::: figure fig:zn-linear {fig=t1-zn-linear width=0.5}
$\mathbb{Z}/10\mathbb{Z}$ üzerinde $x \mapsto 6x$ dönüşümü. Her ok, dış halkadaki $x$'ten iç halkadaki $6x$'e gider. Yalnızca beş çift sınıfa ulaşılır ve her birine iki ok gelir. 4 ve 9'dan çıkan mavi oklar 4'te biter; bunlar $6x \equiv 4 \pmod{10}$ denkliğinin çözümleridir.
:::

::: theorem thm:zn-linear-congruence (Doğrusal denkliği çözmek)
$n \geq 2$ ve $d = \gcd(a, n)$ olsun. $ax \equiv b \pmod n$ denkliğinin ancak ve ancak $d \mid b$ ise bir çözümü vardır. Bu durumda denkliğin $n$ modülünde tam $d$ tane çözümü vardır. $x_0$ bunlardan biriyse çözümler şunlardır:
$$ x_0, \quad x_0 + \frac{n}{d}, \quad x_0 + 2 \frac{n}{d}, \quad \dots, \quad x_0 + (d - 1) \frac{n}{d} . $$
:::

::: proof
$x$ ve $y$ tam sayıları için $ax - b = ny$ ise $d$, $ax - ny = b$ sayısını böler. Tersine, $d \mid b$ olsun. Bézout özdeşliği (@thm:bezout) gereğince $au + nv = d$ eşitliğini sağlayan $u$ ve $v$ tam sayıları vardır. Bu eşitliği $b/d$ ile çarpın: o zaman $x_0 = u b/d$ sayısı $a x_0 \equiv b \pmod n$ denkliğini sağlar.

Şimdi $x$ herhangi bir tam sayı olsun. $ax \equiv b$ denkliği ancak ve ancak $a(x - x_0) \equiv 0 \pmod n$, yani $n \mid a(x - x_0)$ ise sağlanır. $d$'ye bölün: bu, $\frac{n}{d} \mid \frac{a}{d}(x - x_0)$ demektir. $\gcd(a/d, n/d) = 1$ olduğundan @lem:div-coprime-divides gereğince bu, $\frac{n}{d} \mid x - x_0$ koşuluna denktir. Demek ki çözümler $x_0 + k n/d$ sayılarıdır. $k = 0, 1, \dots, d - 1$ için bunlar $n$ modülünde birbirinden farklıdır ve diğer her $k$ yine bu sınıflardan birini verir.
:::

İspat bir algoritmadır: $a$, $b$ ve $n$'yi $d$'ye bölün, katsayısı tersinir eleman olan yeni denkliği $n/d$ modülünde çözün ve bu çözümün üstündeki $n$ modülündeki $d$ sınıfı listeleyin. F1 aynı olguyu $ax + ny = b$ denklemi için ispatlamıştı (@prop:div-linear-solvable). Teorem, bu olgunun $n$ modülünde okunmuş hâlidir.

::: example ex:zn-linear-91 (Yedi çözümlü bir denklik)
$91x \equiv 35 \pmod{133}$ denkliğini çözün. Öklid algoritması $133 = 91 + 42$, $91 = 2 \cdot 42 + 7$ ve $42 = 6 \cdot 7$ verir, bu yüzden $d = 7$ olur. $7 \mid 35$ olduğundan yedi çözüm vardır. 7'ye bölün: $13x \equiv 5 \pmod{19}$. $39 = 2 \cdot 19 + 1$ olduğundan 13'ün 19 modülündeki tersi 3'tür, bu yüzden $x \equiv 15 \pmod{19}$ olur. 133 modülündeki çözümler 15, 34, 53, 72, 91, 110 ve 129'dur.
:::

## Tek modüllü sistemler

Aynı modüllü, iki bilinmeyenli iki doğrusal denklik okuldaki gibi yok etme yöntemiyle çözülebilir, ama yalnızca tersinir elemanlarla çarpmak güvenlidir. Örneğin şu sistemi alın:
$$ x + 2y \equiv 5, \qquad 3x + 4y \equiv 1 \pmod{11} . $$
İkinci denklikten birincinin üç katını çıkarın: $-2y \equiv -14$, yani $2y \equiv 14$ olur ve 2 bir tersinir eleman olduğundan $y \equiv 7$ bulunur. O zaman $x \equiv 5 - 14 = -9 \equiv 2$ olur. Kontrol: $3 \cdot 2 + 4 \cdot 7 = 34 = 3 \cdot 11 + 1$. A1 böyle sistemleri her cisim üzerinde Gauss yok etme yöntemiyle çözer. Bileşik bir $n$ için $\mathbb{Z}/n\mathbb{Z}$ üzerinde her pivot bir tersinir eleman olmalıdır ve bu sağlanmayabilir.

::: pitfall pit:zn-divide-modulus (Modülü de bölün)
$12x \equiv 18 \pmod{30}$ denkliğinde 6'ya bölüp $2x \equiv 3 \pmod{30}$ yazmak istenebilir. Bu denkliğin çözümü yoktur, çünkü $2x - 3$ tek sayıdır. Doğru adımda modül de bölünür: $2x \equiv 3 \pmod 5$, yani $x \equiv 4 \pmod 5$. Bu, @thm:zn-linear-congruence teoreminin $d = 6$ için söylediği gibi, 30 modülünde 4, 9, 14, 19, 24 ve 29 olmak üzere altı çözüm verir.
:::

::: check chk:zn-linear
1. $15x \equiv 25 \pmod{35}$ denkliğinin kaç çözümü vardır? Çözümleri bulun.
2. Hangi $b$ değerleri için $8x \equiv b \pmod{12}$ denkliğinin bir çözümü vardır?
3. $x + y \equiv 3$, $x - y \equiv 1 \pmod 7$ sistemini çözün.
:::
