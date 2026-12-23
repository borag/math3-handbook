---
title: "(u | u + v) kuruluşu"
source: content/D5-coding-theory/09-reed-muller/03-rmc-plotkin.md
source_hash: "554cc88c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{RM}(r, m)$ kodu iki yarıya kesilebilir: $x_m = 0$ olan noktalar ve $x_m = 1$ olan noktalar. Bunların arasındaki bağıntı bütün kodlar için anlamlıdır.

::: definition def:rmc-uuv ((u | u + v) kuruluşu)
$C_1$ ve $C_2$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan doğrusal kodlar olsun. Bunlardan **(u | u + v) kuruluşu** ((u | u + v) construction), uzunluğu $2n$ olan şu kodu verir:
$$ \{ (u, u + v) : u \in C_1, \ v \in C_2 \} . $$ {#eq:rmc-uuv}
:::

::: lean def:rmc-uuv
:::

::: theorem thm:rmc-uuv ((u | u + v) kuruluşunun parametreleri)
$k_1, k_2 \ge 1$ olmak üzere $C_1$ bir $[n, k_1, d_1]_q$ kodu ve $C_2$ bir $[n, k_2, d_2]_q$ kodu olsun. O zaman @eq:rmc-uuv kodu bir $[2n, \, k_1 + k_2, \, \min(2 d_1, d_2)]_q$ kodudur.
:::

::: proof
$(u, v) \mapsto (u, u + v)$ dönüşümü doğrusaldır. Birebirdir, çünkü birinci yarı $u$'yu, sonra da ikinci yarı $v$'yi verir. Demek ki boyut $k_1 + k_2$'dir.

Sıfırdan farklı bir $(u, u + v)$ kelimesi alın. $v = 0$ ise $u \ne 0$'dır ve ağırlık $2 \operatorname{wt}(u) \ge 2 d_1$'dir. $v \ne 0$ olsun. $v_i \ne 0$ olan bir konumda $u_i$ ve $u_i + v_i$ harfleri farklıdır, dolayısıyla en az biri sıfırdan farklıdır. Demek ki ağırlık en az $\operatorname{wt}(v) \ge d_2$'dir.

İki sınıra da ulaşılır: $\operatorname{wt}(u) = d_1$ olan $(u, u)$ ile ve $\operatorname{wt}(v) = d_2$ olan $(0, v)$ ile.
:::

::: lean thm:rmc-uuv
:::

Kodlardan biri $\{0\}$ ise uzaklığının anlamı yoktur. $C_2 = \{0\}$ ve $C_1 \ne \{0\}$ için yeni kodun uzaklığı $2 d_1$'dir; $C_1 = \{0\}$ ve $C_2 \ne \{0\}$ için uzaklığı $d_2$'dir.

## Özyineleme

::: proposition prop:rmc-recursion (Daha kısa olanlardan Reed-Muller kodları) {lean="none: needs the split of a Boolean polynomial by its last variable and a new numbering of the points of the cube; the proof is long"}
$1 \le r \le m - 1$ olsun. O zaman $\operatorname{RM}(r, m)$, $C_1 = \operatorname{RM}(r, m - 1)$ ve $C_2 = \operatorname{RM}(r - 1, m - 1)$ için @eq:rmc-uuv kodudur.
:::

::: proof
Derecesi en çok $r$ olan indirgenmiş bir polinomda $x_m$ içeren terimleri bir araya toplayın:
$$ f = g + x_m h , $$ {#eq:rmc-split}
burada $g$ ve $h$, $x_1, \dots, x_{m-1}$ değişkenlerinin polinomlarıdır. O zaman $\deg g \le r$ ve $\deg h \le r - 1$'dir ve böyle bütün $g$ ve $h$'ler ortaya çıkar. Sıramızda noktaların birinci yarısında $x_m = 0$'dır ve orada $f = g$'dir. İkinci yarısında $x_m = 1$'dir ve orada $f = g + h$'dir. Demek ki $f$'nin kelimesi $(u, u + v)$'dir; burada $u$, $g$'nin kelimesi, $v$ de $h$'nin kelimesidir.
:::

@fig:rmc-recursion, bütün kodların bir üçgenin iki kenarından nasıl büyüdüğünü gösterir.

::: figure fig:rmc-recursion {fig=d5-rmc-recursion width=1}
$m \le 5$ için $\operatorname{RM}(r, m)$ kodları. Üçgenin içindeki her kod, üstündeki iki kodun $(u \mid u + v)$ kodudur; $u$ sağdakinden, $v$ soldakinden gelir. Sol kenarda tekrar kodları, sağ kenarda uzayların tamamı vardır.
:::

::: theorem thm:rmc-distance (En küçük uzaklık) {lean="none: rests on prop:rmc-recursion"}
$0 \le r \le m$ için $\operatorname{RM}(r, m)$'nin en küçük uzaklığı $2^{m-r}$'dir.
:::

::: proof
$m$ üzerinde tümevarım kullanın. $r = 0$ için kod, uzunluğu $2^m$ olan tekrar kodudur ve uzaklığı $2^m$'dir. $r = m$ için kod $\mathbb{F}_2^{2^m}$'dir ve uzaklığı 1'dir. Şimdi $1 \le r \le m - 1$ olsun. Tümevarım varsayımı gereğince @prop:rmc-recursion önermesindeki iki kısa kodun uzaklıkları $2^{m-1-r}$ ve $2^{m-r}$'dir. Demek ki @thm:rmc-uuv gereğince $d = \min(2 \cdot 2^{m-1-r}, 2^{m-r}) = 2^{m-r}$ olur.
:::

Demek ki $\operatorname{RM}(1, 5)$ bir $[32, 6, 16]$ kodudur ve @thm:chan-correct-detect gereğince 7 hatayı düzeltir. $\operatorname{RM}(2, 5)$ kodu bir $[32, 16, 8]$ kodudur ve 3 hatayı düzeltir. $x_1 x_2 \cdots x_r$ tek terimlisinin kelimesinin ağırlığı $2^{m-r}$'dir ve 1'leri, @fig:rmc-cube içindeki gibi bir alt küp oluşturur.

## Dual kod

::: theorem thm:rmc-dual (Dual bir Reed-Muller kodudur)
$0 \le r \le m$ için $\operatorname{RM}(r, m)$'nin dual kodu $\operatorname{RM}(m - r - 1, m)$'dir.
:::

::: proof
$f$ ve $g$, $\deg f \le r$ ve $\deg g \le m - r - 1$ olan indirgenmiş polinomlar olsun. Onları çarpın ve her $x_i^2$ yerine $x_i$ koyun. Bu, değerleri değiştirmez ve dereceyi yükseltmez. Demek ki $fg$ fonksiyonunun derecesi en çok $m - 1$'dir. @lem:rmc-sum gereğince bütün değerlerinin toplamı 0'dır. Bu toplam, $f$ ve $g$'nin kelimelerinin iç çarpımıdır. Demek ki $\operatorname{RM}(m - r - 1, m)$ dual kodun içindedir.

@thm:lcod-dual-dimension gereğince dual kodun boyutu $2^m - \sum_{i \le r} \binom{m}{i} = \sum_{i \ge r+1} \binom{m}{i}$'dir. $i$ yerine $m - i$ koyun: bu, $\sum_{i \le m - r - 1} \binom{m}{i}$, yani $\operatorname{RM}(m - r - 1, m)$'nin boyutudur. Demek ki iki kod eşittir.
:::

::: lean thm:rmc-dual
:::

$m = 2r + 1$ için $m - r - 1 = r$'dir, dolayısıyla $\operatorname{RM}(r, 2r + 1)$ kodu öz-dualdir (@def:lcod-self-dual). $\operatorname{RM}(1, 3)$ ve $\operatorname{RM}(2, 5)$ buna örnektir.

::: proposition prop:rmc-extended-hamming (Genişletilmiş Hamming kodları) {lean="none: rests on prop:hgol-modify"}
$m \ge 2$ olsun. O zaman $\operatorname{RM}(m - 2, m)$, ikili $\operatorname{Ham}(m, 2)$ Hamming kodunun genişletilmiş kodudur. Parite biti, 0 noktasındaki harftir.
:::

::: proof
@thm:rmc-dual gereğince bir $c$ kelimesi, ancak ve ancak $1, x_1, \dots, x_m$'nin kelimelerine ortogonalse $\operatorname{RM}(m - 2, m)$'dedir. $x_1, \dots, x_m$ kelimeleri için bu, $\sum_{x \ne 0} c(x) \, x$ vektörünün 0 olduğunu söyler. 0 noktasındaki harf burada bulunmaz. Demek ki öteki $2^m - 1$ harf, denetim matrisinin sütunları sıfırdan farklı bütün vektörler olan kodun bir kelimesini oluşturur. Bu kod $\operatorname{Ham}(m, 2)$'dir (@def:hgol-hamming). 1 kelimesi, bütün harflerin toplamının 0 olduğunu söyler, dolayısıyla $c(0)$ öteki harflerin parite bitidir.
:::

$m = 2$ için bu, uzunluğu 4 olan tekrar kodudur; o da $\operatorname{Ham}(2, 2)$'nin genişletilmiş kodudur.

::: check chk:rmc-plotkin
1. $\operatorname{RM}(3, 7)$'nin ve dual kodunun parametrelerini verin.
2. $C_1$ bir $[24, 12, 8]$ kodu ve $C_2$ bir $[24, 1, 24]$ kodu olsun. @eq:rmc-uuv kodunun parametrelerini bulun.
3. $\operatorname{RM}(r, 4)$ kodlarından hangileri kendi dual kodunun içindedir?
:::
