---
title: "Toplamsız alt kümeler"
source: content/D4-probabilistic-method/01-first-moment/06-fmm-sum-free.md
source_hash: "4c1f8263"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam sayılardan oluşan bir $A$ kümesinde $x + y \in A$ olan $x, y \in A$ yoksa $A$ [[sum-free-set|toplamsızdır]]; burada $x = y$ de olabilir. D1'in tanımını (@def:sum-free) her tam sayı kümesi için kullanıyoruz. D1 toplamsız kümeleri Schur teoremi için kullandı; bu teorem, $N$ yeterince büyük olunca $1, \dots, N$ sayılarının $r$ toplamsız kümeye ayrılamayacağını söyler (@thm:schur). Sıfırdan farklı $n$ tam sayı verildiğinde, bunlar ne kadar büyük bir toplamsız alt küme içermek zorundadır?

$1, \dots, n$ sayıları, $n/2$'den büyük olanların oluşturduğu toplamsız kümeyi içerir; bu, sayıların yaklaşık yarısıdır. Keyfî bir küme için rastgele bir çarpan, kümeyi bir asal modülünde toplamsız bir aralığa taşır.

## Ortadaki üçte bir

$p = 3k + 2$ bir asal olsun ve $C = \{k + 1, \dots, 2k + 1\}$, $p$ modülünde $k + 1$ kalan sınıfından oluşan bir küme olsun. $C$'nin iki elemanının toplamı $2k + 2$ ile $4k + 2$ arasındadır. $p$ modülünde $2k + 2, \dots, 3k + 1$ sayıları $2k + 1$'in üstünde kalır, $3k + 2$ sayısı $0$ olur, $3k + 3, \dots, 4k + 2$ sayıları da $1, \dots, k$ olur. Bunların hiçbiri $C$'de değildir. Demek ki $C$, $p$ modülünde toplamsızdır: hiçbir $x, y \in C$ için $x + y \equiv z \pmod p$ olan bir $z \in C$ yoktur.

$C$ kümesi, sıfırdan farklı $3k + 1$ kalan sınıfının $k + 1$ tanesini içerir; bu, üçte birden biraz fazladır.

## Teorem

::: theorem thm:fmm-sum-free (Erdős) {lean="none: the proof embeds the set in `ℤ/p` for a prime `p ≡ 2 (mod 3)` and averages; the proof is long"}
Sıfırdan farklı $n$ tam sayıdan oluşan her $B$ kümesi, $n/3$'ten çok elemanlı bir toplamsız alt küme içerir.
:::

::: proof
Önce her $b \in B$ için $p > |b|$ olan bir $p \equiv 2 \pmod 3$ asalı buluruz. $M = \max_{b \in B} |b|$ ve $N = 3 \cdot M! - 1$ olsun. O zaman $N > 1$'dir ve hiçbir $q \le M$ asalı $N$'yi bölmez, çünkü $q$, $M!$'i böler. $3$ de $N$'yi bölmez. $N$'nin her asal çarpanı $\equiv 1 \pmod 3$ olsaydı $N \equiv 1 \pmod 3$ olurdu; ama $N \equiv 2 \pmod 3$'tür. Demek ki $N$'nin, $p \equiv 2 \pmod 3$ ve $p > M$ olan bir $p$ asal çarpanı vardır. $p = 3k + 2$ yazın ve $C$ yukarıdaki ortadaki üçte bir olsun.

$x$'i $\{1, \dots, p - 1\}$'den düzgün dağılımla seçin. $b \in B$'yi sabitleyin. $0 < |b| < p$ olduğundan $b$'nin kalan sınıfı sıfırdan farklıdır ve $x \mapsto xb$, $p$ modülünde sıfırdan farklı kalan sınıflarının birebir örten bir dönüşümüdür. Demek ki $xb$'nin kalan sınıfı bunlar arasında düzgün dağılımlıdır ve
$$
\mathbb{P}(xb \bmod p \in C) = \frac{k + 1}{3k + 1} > \frac13.
$$
$A_x = \{b \in B : xb \bmod p \in C\}$ olsun. @eq:fmm-mean-count gereğince
$$
\mathbb{E}|A_x| = \sum_{b \in B} \mathbb{P}(xb \bmod p \in C) = n \, \frac{k + 1}{3k + 1} > \frac{n}{3},
$$
olur ve @prop:dp-first-moment gereğince $|A_x| \ge \mathbb{E}|A_x| > n/3$ olan bir $x$ vardır.

$A_x$ kümesi toplamsızdır. $b, b', b'' \in A_x$ için $b + b' = b''$ olsaydı, üç kalan sınıfının hepsi $C$'de olmak üzere $xb + xb' \equiv xb'' \pmod p$ olurdu. $C$, $p$ modülünde toplamsız olduğundan bu imkânsızdır.
:::

@fig:fmm-sum-free, ispatı altı sayı üzerinde iş başında gösteriyor.

::: figure fig:fmm-sum-free {fig=d4-fmm-sum-free width=0.95}
$B = \{2, 3, 5, 7, 11, 13\}$ için rastgele bir çarpan; $p = 17 = 3 \cdot 5 + 2$ ve ortadaki üçte bir $C = \{6, \dots, 11\}$'dir. (a) Bir çember üzerinde 17 modülünde $2b$ kalan sınıfları; $C$ kalın bir yaydır. Bunların üçü, $6$, $10$ ve $9$, $C$'ye düşer; bunlar $\{3, 5, 13\}$ toplamsız kümesinden gelir. (b) Her $x = 1, \dots, 16$ için $xb \bmod 17 \in C$ olan $b \in B$'lerin sayısı. Kesikli çizilen, $x$ üzerinden ortalama $6 \cdot 6/16 = 2.25$'tir ve noktalı $n/3 = 2$ düzeyinin üstündedir.
:::

İspat $p$ modülünde çalışır ve sonunda tam sayılara döner. Tam sayılar arasındaki bir $b + b' = b''$ bağıntısı $p$ modülünde indirgemeden sonra da kalır, ama $p$ modülündeki bir bağıntı tam sayılar arasındaki birinden gelmeyebilir. Asal olma, $x \mapsto xb$'yi sıfırdan farklı kalan sınıflarının birebir örten bir dönüşümü yapar; böylece her $b$, $C$'ye aynı olasılıkla düşer.

## $1/3$ sabiti

Bourgain, Fourier analiziyle sınırı $(n + 2)/3$'e iyileştirdi, ama $1/3$ sabiti yükseltilemez.

::: remark rem:fmm-sum-free-sharp
Her $\varepsilon > 0$ ve her büyük $n$ için, en büyük toplamsız alt kümesinin eleman sayısı $(1/3 + \varepsilon) n$'den küçük olan $n$ pozitif tam sayılı bir küme vardır [@eberhard2014]. Demek ki $1/3$, @thm:fmm-sum-free teoremindeki en iyi sabittir.
:::

::: check chk:fmm-sum-free
1. $\{1, 2, 3, 4\}$ kümesinin $4/3$'ten çok elemanlı bir toplamsız alt kümesini bulun.
2. $C = \{2, 3\}$ 5 modülünde neden toplamsızdır?
3. @fig:fmm-sum-free içinde $x = 1$ için $B$'nin hangi sayıları $C$'ye düşer?
:::
