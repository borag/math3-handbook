---
title: Serbest modüller ve değişmez taban sayısı
source: content/A6-modules/01-modules-over-rings/07-lmod-free.md
source_hash: "390a640b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, serbest modülleri tanımladı ve değişmeli bir halka üzerinde bir serbest modülün bütün tabanlarının aynı sayıda elemana sahip olduğunu ispatladı (@thm:modh-rank). Taban tanımı her halka üzerinde çalışır. Teorem ise çalışmaz: bu kısım, $R \cong R^2$ olan bir $R$ halkası bulur.

## Tabanlar ve matrisler

Bir $M$ sol $R$-modülünün tabanı, her $m \in M$ elemanının, sonlu sayıda terimi sıfırdan farklı olan $R$ elemanlarından oluşan tek bir $(r_j)$ ailesi için $\sum r_jb_j$ biçiminde yazıldığı bir $(b_j)$ ailesidir. Tabanı olan bir modüle [[free-module|serbest modül]] denir ve standart tabanı $e_1, \dots, e_n$ olan $R^n$ serbesttir. A4'te olduğu gibi, bir serbest modülden çıkan homomorfizma tabanı istediği yere gönderebilir (@thm:modh-free-universal). Oradaki ispat değişmeliliği kullanmamıştı.

$R^n$ elemanlarını satır olarak yazarız ve @thm:lmod-end-free ispatındaki gibi matrisin sağdan etki etmesini sağlarız. O zaman bir $R^m \to R^n$ homomorfizması, $R$ üzerinde bir $m \times n$ matrisi olan $A$ için $u \mapsto uA$ biçimindedir. $A$'nın $i$. satırı $e_i$'nin görüntüsüdür. Önce $u \mapsto uA$, sonra $w \mapsto wB$ uygulanırsa bileşke $u \mapsto uAB$ olur.

::: proposition prop:lmod-iso-matrices (Serbest modüllerin izomorfizmaları)
Sol $R$-modülleri olarak ancak ve ancak $R$ üzerinde $AB = I_m$ ve $BA = I_n$ koşulunu sağlayan bir $m \times n$ $A$ matrisi ile bir $n \times m$ $B$ matrisi varsa $R^m \cong R^n$ olur.
:::

::: proof
$u \mapsto uA$ izomorfizmasının tersi bir $w \mapsto wB$ homomorfizmasıdır ve iki bileşke birim dönüşümdür, dolayısıyla $AB = I_m$ ve $BA = I_n$ olur. Tersine, böyle matrisler birbirinin tersi olan iki homomorfizma verir.
:::

::: lean prop:lmod-iso-matrices
:::

::: definition def:lmod-ibn (Değişmez taban sayısı)
Sol $R$-modülleri olarak $R^m \cong R^n$ eşitliği yalnızca $m = n$ iken sağlanıyorsa, $R$ halkasının **değişmez taban sayısı** (invariant basis number) vardır denir.
:::

::: lean def:lmod-ibn
:::

Önerme, bunun $R$ üzerindeki matrislerin bir özelliği olduğunu gösterir. Devrik alınca, sağ modüller için aynı koşulun $R^{\mathrm{op}}$ üzerine bir koşul olduğu da görülür. @exr:lmod-ibn-op, iki koşulun örtüştüğünü kontrol etmenizi ister.

## Değişmez taban sayısı olan halkalar

::: theorem thm:lmod-ibn-division (Bir bölme halkasına giden dönüşüm değişmez taban sayısı verir)
$R$ bir halka olsun ve $\varphi : R \to D$, bir $D$ [[division-ring|bölme halkasına]] giden bir halka homomorfizması olsun. O zaman $R$'nin değişmez taban sayısı vardır.
:::

::: proof
$R^m \cong R^n$ olsun. @prop:lmod-iso-matrices gereğince $AB = I_m$ ve $BA = I_n$ olan matrisler vardır. $\varphi$'yi her elemana uygulayın. $\varphi$ toplamları, çarpımları ve $1$'i koruduğu için $D$ üzerindeki $\varphi(A)$ ve $\varphi(B)$ matrisleri aynı denklemleri sağlar, dolayısıyla $D^m \cong D^n$ olur (sol $D$-modülleri olarak). Şimdi $D^m$, $m$ elemanlı bir tabanı olan, $D$ üzerinde bir vektör uzayıdır. A1'deki değişim lemması yalnızca skalerlerin toplamlarını ve çarpımlarını ve sıfırdan farklı skalerlerin terslerini, yazıldıkları sırayla kullanır. Bu yüzden $D$ üzerinde kelimesi kelimesine geçerlidir ve $D$ üzerindeki bir sol vektör uzayının bütün tabanları aynı sayıda elemana sahiptir. Buradan $m = n$ çıkar.
:::

::: lean thm:lmod-ibn-division
:::

::: corollary cor:lmod-ibn-commutative (Değişmeli halkalar)
Sıfırdan farklı her değişmeli halkanın değişmez taban sayısı vardır.
:::

::: proof
$\mathfrak{m}$, $R$'nin bir maksimal ideali olsun. @prop:rquo-maximal-exists gereğince böyle bir ideal vardır. O zaman $R \to R/\mathfrak{m}$, bir cisme giden bir homomorfizmadır. Şimdi @thm:lmod-ibn-division sonucunu uygulayın.
:::

::: lean cor:lmod-ibn-commutative
:::

Bu, A4'teki @thm:modh-rank ispatıdır. Yalnızca $R^n/\mathfrak{m}R^n$ bölüm modülünün yerine @prop:lmod-iso-matrices içindeki matrisler gelmiştir ve bu biçimiyle artık değişmeliliğe ihtiyaç duymaz. Teorem bölme halkalarını ve $k[G]$ grup cebirlerini de kapsar (her $g$'yi $k$ içindeki $1$'e gönderin). Üçgen $T_2(k)$ halkasını (bir matrisi $a_{11}$ elemanına gönderin) ve her yol cebirini de kapsar (her oku $0$'a, $e_1$'i $1$'e ve diğer her $e_i$'yi $0$'a gönderin). $d \geq 2$ iken $M_d(D)$ matris halkalarının bir bölme halkasına giden homomorfizması yoktur, çünkü sıfır bölenleri vardır ve $0$ ile bütün halka dışında iki yanlı idealleri yoktur. Yine de bu kısmın sonundaki boyut sayımı ile değişmez taban sayıları vardır.

## Değişmez taban sayısı olmayan bir halka

$V$, $v_0, v_1, v_2, \dots$ gibi sayılabilir bir tabanı olan, bir $k$ cismi üzerinde bir vektör uzayı olsun. Örneğin $V = k[x]$ ve $v_i = x^i$. $R = \operatorname{End}_k(V)$ olsun ve çarpım bileşke ile verilsin. $R$'nin dört elemanını taban üzerinde tanımlayın:
$$
\begin{aligned} &s_1(v_i) = v_{2i}, && t_1(v_{2i}) = v_i, && t_1(v_{2i+1}) = 0, \\ &s_2(v_i) = v_{2i+1}, && t_2(v_{2i}) = 0, && t_2(v_{2i+1}) = v_i. \end{aligned}
$$
$s_1$ ve $s_2$ dönüşümleri $V$'yi çift ve tek indisli taban vektörlerinin üzerine kopyalar, $t_1$ ve $t_2$ onları geri okur (@fig:lmod-no-ibn).

::: figure fig:lmod-no-ibn {fig=a6-lmod-no-ibn width=0.9}
$v_0, v_1, \dots, v_7$ tabanı üzerinde dört kaydırma dönüşümü. Üstte: $s_1$, $v_i$'yi $v_{2i}$'ye ve $s_2$, $v_i$'yi $v_{2i+1}$'e gönderir, böylece birlikte $V$'nin iki kopyasını bire sığdırırlar. Altta: $t_1$ ve $t_2$ onları çift ve tek indisli taban vektörleri üzerinde geri alır.
:::

Taban üzerinde şunu kontrol edin:
$$
t_1s_1 = 1, \quad t_2s_2 = 1, \quad t_1s_2 = 0, \quad t_2s_1 = 0, \quad s_1t_1 + s_2t_2 = 1.
$$ {#eq:lmod-cuntz}
Örneğin $t_1s_2(v_i) = t_1(v_{2i+1}) = 0$ ve $s_1t_1 + s_2t_2$, $v_{2i}$'yi $s_1(v_i) = v_{2i}$'ye, $v_{2i+1}$'i $s_2(v_i) = v_{2i+1}$'e gönderir.

::: proposition prop:lmod-no-ibn (Değişmez taban sayısı olmayan bir halka)
$V$, sayılabilir boyutlu bir vektör uzayı ve $R = \operatorname{End}_k(V)$ olsun. O zaman $R \cong R^2$ (sol $R$-modülleri olarak) ve bütün $m, n \geq 1$ için $R^m \cong R^n$ olur.
:::

::: proof
@prop:lmod-iso-matrices diliyle, $A = (s_1 \ \ s_2)$ $1 \times 2$ matrisini ve elemanları $t_1$ ile $t_2$ olan $2 \times 1$ $B$ matrisini alın. O zaman $AB = s_1t_1 + s_2t_2 = 1$ olur ve şu eşitlik geçerlidir:
$$
BA = \begin{pmatrix} t_1s_1 & t_1s_2 \\ t_2s_1 & t_2s_2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
$$
(@eq:lmod-cuntz gereğince). Yani $R \cong R^2$ ve izomorfizma $r \mapsto (rs_1, rs_2)$, tersi $(r_1, r_2) \mapsto r_1t_1 + r_2t_2$ ile verilir. O zaman her $n \geq 1$ için $R^n = R^{n-1} \oplus R \cong R^{n-1} \oplus R^2 = R^{n+1}$ olur ve böylece bütün $m, n \geq 1$ için $R^m \cong R^n$ olur.
:::

::: lean prop:lmod-no-ibn
:::

@thm:lmod-ibn-division gereğince bu $R$ halkasının hiçbir bölme halkasına giden homomorfizması yoktur. Sonuç şunu söyler: $V$'nin bir tabanı, her biri bütünle birebir eşleşen iki sonsuz yarıya bölünebilir. Halka bunu $R \cong R^2$ olarak görür. Sonlu $d$ boyutlu bir vektör uzayı için $\operatorname{End}_k(V) = M_d(k)$ olur ve $M_d(k)^m \cong M_d(k)^n$ eşitliği, $k$ üzerinde boyut sayımıyla $m = n$ olmasını gerektirir: $M_d(k)$-modüllerinin bir izomorfizması $k$-doğrusaldır ve iki tarafın boyutları $d^2m$ ve $d^2n$'dir. Aynı sayım $D$ üzerinde $M_d(D)$ için de çalışır.

::: pitfall pit:lmod-rank (Değişmez taban sayısı olmadan rank)
Değişmez taban sayısı olmayan bir halka üzerinde bir serbest modülün iyi tanımlı bir rankı yoktur ve tek yanlı tersi olan bir kare matris tersinir olmak zorunda değildir: $t_1s_1 = 1$ iken $s_1t_1 \neq 1$.
:::

::: check chk:lmod-free
1. @cor:lmod-ibn-commutative sonucunu $\mathbb{Z} \to \mathbb{F}_2$ dönüşümüyle kullanarak $\mathbb{Z}^2 \not\cong \mathbb{Z}^3$ olduğunu gösterin.
2. $R = \operatorname{End}_k(V)$ içinde $s_1t_1(v_5)$ ve $s_2t_2(v_5)$ değerlerini hesaplayın.
3. @prop:lmod-no-ibn içindeki $R^2 \cong R^3$ izomorfizmasını bir matris çifti olarak yazın.
:::
