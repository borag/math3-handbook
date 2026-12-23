---
title: "Çatılar"
source: content/C6-signal-processing/06-time-frequency/04-tfrq-frames.md
source_hash: "cc9bb0bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısa zamanlı dönüşüm bir kaydı, örneklerinden daha çok sayıyla betimler. Bu kısım böyle vektör sistemlerini herhangi bir Hilbert uzayında inceler. En küçük örnek düzlemdedir: aralarında $120$ derece olan şu üç birim vektör:
$$ \varphi_1 = (1, 0) , \qquad \varphi_2 = \Big( {-\tfrac12}, \tfrac{\sqrt3}{2} \Big) , \qquad \varphi_3 = \Big( {-\tfrac12}, -\tfrac{\sqrt3}{2} \Big) $$ {#eq:tfrq-mercedes}
$f = (x, y)$ için üç iç çarpım $x$ ve $-\frac x2 \pm \frac{\sqrt3}{2} y$'dir ve karelerinin toplamı $\frac32 (x^2 + y^2)$'dir. Demek ki üç katsayı, $\frac32$ çarpanı dışında, $f$'nin enerjisini içerir.

::: definition def:tfrq-frame (Çatı)
$\mathcal{H} \neq \{0\}$ bir Hilbert uzayı, $I$ da sayılabilir bir küme olsun. $\mathcal{H}$'deki bir $(\varphi_n)_{n \in I}$ ailesi için şu koşulu sağlayan $0 < A \le B < \infty$ sayıları varsa bu aileye bir **Hilbert uzayının çatısı** (frame of a Hilbert space) denir:
$$ A \lVert f \rVert^2 \le \sum_{n \in I} |\langle \varphi_n, f \rangle|^2 \le B \lVert f \rVert^2 \quad \text{şu vektörlerin her biri için: } f \in \mathcal{H} . $$ {#eq:tfrq-frame}
$A$ ve $B$ sayılarına çatı sınırları denir. $A = B$ alınabiliyorsa çatıya bir **sıkı çatı** (tight frame) denir.
:::

::: lean def:tfrq-frame
:::

Bir ortonormal taban, $A = 1$ olan bir sıkı çatıdır. Yukarıdaki üç vektör $A = \frac32$ olan bir sıkı çatıdır. @def:tfrq-discrete-stft tanımının tablosu, periyodu $L$ olan bir kayıt için, $\varphi_{m, k}[n] = \overline{w[n - mH]} \, e^{2\pi i k (n - mH)/N}$ olmak üzere $\langle \varphi_{m, k}, x \rangle$ iç çarpımlarını içerir. @sec:tfrq-discrete kısmının $c[n]$ sayılarıyla bu vektörlerin sınırları $N \min c$ ve $N \max c$'dir. $\ell^2$'deki $e_1, \frac12 e_2, \frac13 e_3, \dots$ ailesi, bütün aileye yalnızca $0$ ortogonal olduğu hâlde, bir çatı değildir: $e_n$'nin katsayısının karesi $\frac{1}{n^2}$'dir, dolayısıyla hiçbir $A > 0$ işe yaramaz.

## Çatı operatörü

$(\varphi_n)$, sınırları $A$, $B$ olan bir çatı olsun. $\Phi f = (\langle \varphi_n, f \rangle)_{n \in I}$ analiz dönüşümü $\mathcal{H}$'den $\ell^2(I)$'ya gider ve $\lVert \Phi f \rVert \le \sqrt B \lVert f \rVert$'dir. Sonlu sayıda sıfırdan farklı elemanı olan $c \in \ell^2(I)$ için $\langle \Phi^* c, f \rangle = \langle c, \Phi f \rangle = \sum_n \overline{c_n} \langle \varphi_n, f \rangle$'dir, dolayısıyla şu geçerlidir:
$$ \Phi^* c = \sum_{n \in I} c_n \varphi_n , \qquad \Phi^* \Phi f = \sum_{n \in I} \langle \varphi_n, f \rangle \, \varphi_n . $$ {#eq:tfrq-frame-operator}
$\Phi^*$ sınırlı olduğundan birinci toplam her $c \in \ell^2(I)$ için, herhangi bir sırada, yakınsar. $\Phi^* \Phi$ operatörüne *çatı operatörü* denir. Bu operatör öz-eşleniktir ve @eq:tfrq-frame, $A \lVert f \rVert^2 \le \langle f, \Phi^* \Phi f \rangle \le B \lVert f \rVert^2$ olduğunu söyler.

Çatı operatörü tersinirdir. Cauchy-Schwarz eşitsizliği gereğince $\lVert \Phi^* \Phi f \rVert \ge A \lVert f \rVert$'dir, dolayısıyla operatör birebirdir ve görüntüsü kapalıdır (@thm:bop-closed-range). Görüntüye ortogonal olan bir vektör $(\Phi^* \Phi)^* = \Phi^* \Phi$'nin çekirdeğindedir, dolayısıyla $0$'dır. Demek ki görüntü $\mathcal{H}$'dir ve tersin normu en çok $\frac1A$'dır.

::: theorem thm:tfrq-dual-frame (Dual çatı) {lean="none: Mathlib has no frame operator with its inverse and the dual frame in a Hilbert space"}
$(\varphi_n)$, sınırları $A$, $B$ olan bir çatı ve $\tilde\varphi_n = (\Phi^* \Phi)^{-1} \varphi_n$ olsun.

1. $(\tilde\varphi_n)$, sınırları $\frac1B$, $\frac1A$ olan bir çatıdır ve her $f \in \mathcal{H}$ için şu geçerlidir:
$$ f = \sum_{n \in I} \langle \tilde\varphi_n, f \rangle \, \varphi_n = \sum_{n \in I} \langle \varphi_n, f \rangle \, \tilde\varphi_n . $$ {#eq:tfrq-dual}
2. $c \in \ell^2(I)$ ile $f = \sum_n c_n \varphi_n$ ise şu geçerlidir:
$$ \sum_{n \in I} |c_n|^2 = \sum_{n \in I} |\langle \tilde\varphi_n, f \rangle|^2 + \sum_{n \in I} |c_n - \langle \tilde\varphi_n, f \rangle|^2 . $$ {#eq:tfrq-least}
:::

::: proof
$T = \Phi^* \Phi$ olsun. Tersi öz-eşleniktir, dolayısıyla $\langle \tilde\varphi_n, f \rangle = \langle \varphi_n, T^{-1} f \rangle$'dir. Demek ki $\tilde c = (\langle \tilde\varphi_n, f \rangle)_n$ katsayıları $\tilde c = \Phi T^{-1} f$'dir ve $\Phi^* \tilde c = T T^{-1} f = f$'dir; bu, @eq:tfrq-dual içindeki birinci toplamdır. İkincisi, $T^{-1}$ toplamın içine alınarak $T^{-1} \Phi^* \Phi f = f$'dir.

Sınırlar için $\lVert \tilde c \rVert^2 = \langle T^{-1} f, \Phi^* \Phi T^{-1} f \rangle = \langle T^{-1} f, f \rangle \le \frac1A \lVert f \rVert^2$'dir. Alt sınır için $h = T^{-1} f$ alın. $\langle u, T v \rangle$ formu bir iç çarpımdır, dolayısıyla onun Cauchy-Schwarz eşitsizliği şunu verir:
$$ \lVert f \rVert^4 = |\langle f, T h \rangle|^2 \le \langle f, T f \rangle \, \langle h, T h \rangle \le B \lVert f \rVert^2 \, \langle T^{-1} f, f \rangle . $$
Demek ki $\lVert \tilde c \rVert^2 \ge \frac1B \lVert f \rVert^2$'dir.

2\. maddede $\Phi^*(c - \tilde c) = f - f = 0$'dır. Demek ki her $u \in \mathcal{H}$ için, özel olarak $\Phi u = \tilde c$ olan $u = T^{-1} f$ için, $\langle c - \tilde c, \Phi u \rangle = 0$'dır. Demek ki $c - \tilde c$ ve $\tilde c$ ortogonaldir ve @eq:tfrq-least Pisagor teoremidir.
:::

$(\tilde\varphi_n)$ ailesine **dual çatı** (dual frame) denir. $f$'yi yeniden kuran bütün katsayılar arasında enerjisi en küçük olanlar dual çatınınkilerdir. Bir sıkı çatı için $\Phi^* \Phi = A$'dır, dolayısıyla $\tilde\varphi_n = \frac1A \varphi_n$'dir ve şu geçerlidir:
$$ f = \frac1A \sum_{n \in I} \langle \varphi_n, f \rangle \, \varphi_n . $$ {#eq:tfrq-tight}

::: example ex:tfrq-dual (Üç vektörün duali)
$\varphi_1 = (1, 0)$, $\varphi_2 = (0, 1)$ ve $\varphi_3 = (1, 1)$ olsun. $f = (x, y)$'nin katsayılarının karelerinin toplamı $x^2 + y^2 + (x + y)^2$'dir ve çatı operatörünün matrisi şudur:
$$ \Phi^* \Phi = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} , \qquad (\Phi^* \Phi)^{-1} = \frac13 \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix} . $$
$1$ ve $3$ özdeğerleri en iyi çatı sınırlarıdır. Dual çatı şudur:
$$ \tilde\varphi_1 = \Big( \frac23, -\frac13 \Big) , \qquad \tilde\varphi_2 = \Big( {-\frac13}, \frac23 \Big) , \qquad \tilde\varphi_3 = \Big( \frac13, \frac13 \Big) . $$
$f = (2, 1)$ için dual katsayılar $1, 0, 1$'dir ve $1 \cdot \varphi_1 + 1 \cdot \varphi_3 = (2, 1)$'dir. Enerjileri $2$'dir. $2, 1, 0$ katsayıları da $f$'yi yeniden kurar; enerjileri, @eq:tfrq-least içindeki gibi, $5 = 2 + 3$'tür. Dual çatının en iyi sınırları $\frac13$ ve $1$'dir (@fig:tfrq-frames).
:::

::: figure fig:tfrq-frames {fig=c6-tfrq-frames width=0.9}
Solda: aralarında $120$ derece olan üç birim vektörün sıkı çatısı. Sağda: $(1, 0)$, $(0, 1)$, $(1, 1)$ çatısı (ince oklar) ve duali (kalın oklar).
:::

## Çatı operatörüyle çözmek

Boyutu büyük olan bir uzayda $\Phi^* \Phi$'nin tersini almak istemeyiz. Hatanın yönünde adımlar atarız.

::: algorithm alg:tfrq-frame (Çatı operatörüyle çözmek)
1. girdi: sınırları $A$, $B$ olan bir $(\varphi_n)$ çatısı, bir $h$ vektörü ve bir $K$ sayısı
2. $u = 0$ alın
3. $K$ kez yineleyin: $u$ yerine $u + \frac{2}{A + B} \big( h - \sum_n \langle \varphi_n, u \rangle \, \varphi_n \big)$ koyun
4. $u$'yu ve $\langle \varphi_n, u \rangle$ sayılarını döndürün
:::

```go file=examples/C6/timefreq/timefreq.go region=frame
for range K {
    r := append([]float64(nil), h...)
    for _, p := range phi {
        q := dot(p, u)
        for i := range r {
            r[i] -= q * p[i]
        }
    }
    for i := range u {
        u[i] += 2 / (a + b) * r[i]
    }
}
for n, p := range phi {
    c[n] = dot(p, u)
}
return u, c
```

::: proposition prop:tfrq-frame-algorithm (Hız) {lean="none: the rate of the frame algorithm needs the frame operator and the spectral bound of a self-adjoint operator between A and B, which Mathlib does not combine in this form"}
$u_K$, @alg:tfrq-frame algoritmasının sonucu, $u$ da $\Phi^* \Phi u = h$'nin çözümü olsun. O zaman şu geçerlidir:
$$ \lVert u - u_K \rVert \le \Big( \frac{B - A}{B + A} \Big)^K \lVert u \rVert . $$ {#eq:tfrq-frame-rate}
:::

Her adım hatayı $I - \frac{2}{A + B} \Phi^* \Phi$ ile çarpar. Birim $f$ vektörleri için $\langle f, (I - \frac{2}{A + B} \Phi^* \Phi) f \rangle$ sayıları $-\frac{B - A}{B + A}$ ile $\frac{B - A}{B + A}$ arasındadır. @exr:tfrq-frame-algorithm ispatı tamamlar.

Algoritmanın iki kullanımı vardır. $\langle \varphi_n, f \rangle$ katsayılarını biliyorsak $h = \sum_n \langle \varphi_n, f \rangle \varphi_n = \Phi^* \Phi f$ alırız ve $u_K$, $f$'ye yakınsar. $f$'yi biliyorsak $h = f$ alırız. O zaman $u_K$, $(\Phi^* \Phi)^{-1} f$'ye yakınsar ve döndürülen sayılar $\langle \tilde\varphi_n, f \rangle$ dual katsayılarına yakınsar. @ex:tfrq-dual için çarpan $\frac{3 - 1}{3 + 1} = \frac12$'dir. $h = \Phi^* \Phi f = (5, 4)$ ile program $(2.5, 2)$, $(1.5, 0.75)$, $(2.125, 1.25)$ verir ve her hata bir öncekinin yarısıdır.

::: check chk:tfrq-frames
1. $(1, 0)$, $(1, 0)$, $(0, 1)$, $\mathbb{R}^2$'nin bir çatısı mıdır? Sıkı mıdır?
2. Bir sıkı çatının sınırı $A = 2$'dir. Dual çatısı nedir?
3. Sınırları $9$ ve $11$ olan bir çatı için @alg:tfrq-frame algoritmasının kaç adımı hatayı $10^{-6}$ katına indirir?
:::
