---
title: "Bir modül, üç halka"
source: content/A10-homological-algebra/03-resolutions/01-resl-opening.md
source_hash: "a44827f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üreteçler, bağıntılar ve sonrası

**$\mathbb{Z}$ üzerinde.** $\mathbb{Z}/2$ grubunun tek bir üreteci vardır ve bağıntıları $2$'nin katlarıdır. Başka bağıntı yoktur, dolayısıyla şu tam diziyi elde ederiz:
$$ 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-over-z}

**$\mathbb{Z}/4$ üzerinde.** Üretecin bağıntıları, üreteci $2$ olan $\{0, 2\}$'dir. $2 \cdot 2 = 0$ olduğundan $2$'nin bağıntıları yine $\{0, 2\}$'dir. Adım sonsuza kadar geri gelir:
$$ \cdots \to \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \xrightarrow{\ 2\ } \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-over-z4}

**$R = \mathbb{Z}[C_2]$ üzerinde.** $g$, iki elemanlı bir $C_2$ grubunun üreteci olsun. $R$ halkasının elemanları, $u, v \in \mathbb{Z}$ ve $g^2 = 1$ olmak üzere, $u + vg$'lerdir. $R$, $g$ birim dönüşüm olarak etki etmek üzere, $\mathbb{Z}/2$ üzerinde etki eder. Üretecin bağıntıları, $u + v$'si çift sayı olan $u + vg$'lerdir ve iki üreteçleri vardır: $2$ ve $1 - g$. $P_0 = R$ ve $n \geq 1$ için $P_n = R^2$ alırız ve şunu yazarız:
$$ d_1(a, b) = 2a + (1 - g)b, \qquad d_n(a, b) = \bigl(-(1 \mp g)a,\ 2a + (1 \pm g)b\bigr) \quad (n \geq 2) . $$ {#eq:resl-over-zc2}
Üst işaretler $n$'nin çift sayı, alt işaretler $n$'nin tek sayı olduğu durum için geçerlidir. $(1 - g)(1 + g) = 1 - g^2 = 0$ olduğundan $d_1d_2 = 0$ ve $d_{n}d_{n+1} = 0$ olur.

::: proposition prop:resl-three-rings (Üçüncü satır tamdır) {lean="none: the proof is long and is left to a later pass"}
@eq:resl-over-zc2 dönüşümleriyle $\cdots \to P_2 \to P_1 \to P_0 \to \mathbb{Z}/2 \to 0$ dizisi tamdır.
:::

::: proof
$R$ üzerinde $1 - g$ ile çarpmanın çekirdeği $(1 + g)R$, $1 + g$ ile çarpmanın çekirdeği $(1 - g)R$'dir. İkisi de $(1 \mp g)(u + vg) = (u \mp v) \mp (u \mp v)g$'den çıkar. $\varepsilon\colon R \to \mathbb{Z}$, $\varepsilon(g) = 1$ olan halka homomorfizması olsun. Onun çekirdeği de $(1 - g)R$'dir. $2$ ve $1 - g$'nin görüntüleri, $u + v$'si çift sayı olan $u + vg$'lerin idealini üretir, dolayısıyla dizi $P_0$'da tamdır.

$2a + (1 - g)b = 0$ olsun. O zaman $2\varepsilon(a) = 0$'dır, dolayısıyla bir $a'$ için $a = -(1 - g)a'$ olur. Buradan $(1 - g)(b - 2a') = 0$ ve $b - 2a' = (1 + g)b'$ çıkar. Demek ki $(a, b) = d_2(a', b')$'dür.

$n \geq 2$ ve $d_n(a, b) = 0$ olsun. O zaman $(1 \mp g)a = 0$'dır, dolayısıyla $a = -(1 \pm g)a'$ ve $(1 \pm g)(b - 2a') = 0$ olur. Demek ki $b - 2a' = (1 \mp g)b'$ ve $(a, b) = d_{n+1}(a', b')$'dür.
:::

## İkinci bir kişi

İkinci bir kişi $\mathbb{Z}/2$'yi $\mathbb{Z}$ üzerinde, ikisi de $1$'e eşit olan iki üreteçle betimler. $\mathbb{Z}^2 \to \mathbb{Z}/2$ dönüşümü, $2$ modülünde $(u, v) \mapsto u + v$'dir. Çekirdeğinin tabanı $(1, 1), (1, -1)$'dir, dolayısıyla betimleme şudur:
$$ 0 \to \mathbb{Z}^2 \xrightarrow{\ \left(\begin{smallmatrix} 1 & 1 \\ 1 & -1 \end{smallmatrix}\right)\ } \mathbb{Z}^2 \to \mathbb{Z}/2 \to 0 . $$ {#eq:resl-second-person}
Ranklar ve dönüşümler @eq:resl-over-z içindekilerden farklıdır. Ama $\mathbb{Z}/2$'yi çıkarır ve iki kompleksi de $\mathbb{Z}/2$ ile tensörlersek, birinci dönüşüm $\mathbb{Z}/2$ üzerinde $0$, ikincisi $(\mathbb{Z}/2)^2$ üzerinde rankı $1$ olan bir matris olur. O zaman iki kompleksin de kohomolojisi iki derecede $\mathbb{Z}/2$'dir. İki kompleks homotopi denk olduğundan (@sec:resl-comparison) $- \otimes \mathbb{Z}/2$ yerine her toplamsal funktör için de aynısı geçerlidir. Bundan, @fig:resl-three-rings içindeki ikinci ve üçüncü satırın yerini hiçbir sonlu satırın alamayacağı da çıkar (@ex:resl-infinite).

::: check chk:resl-opening
1. $\mathbb{Z}/2$ terimi olmadan @eq:resl-over-z4 dizisini, $\mathbb{Z}/4$ üzerinde $\mathbb{Z}/2$ ile tensörleyin. Kohomoloji nedir?
2. @eq:resl-over-zc2 içinde $d_2d_3 = 0$ olduğunu kontrol edin.
3. İkinci kişi şimdi, hepsi $1$'e eşit olan üç üreteç alıyor. Ranklar nelerdir?
:::
