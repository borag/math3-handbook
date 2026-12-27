---
title: "Çift kompleksler"
source: content/A10-homological-algebra/01-chain-complexes/08-chcx-double.md
source_hash: "349b98ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Toplam kompleks

$A^i \otimes_R B^j$ grupları, her yönde bir diferansiyelle, düzlemi doldurur.

::: definition def:chcx-total (Çift kompleks ve toplam kompleks)
Bir toplamsal kategoride bir $C$ **çift kompleks**i (double complex), $p, q \in \mathbb{Z}$ için $C^{p,q}$ nesnelerinden oluşan bir ailedir; $d_I\colon C^{p,q} \to C^{p+1,q}$ ve $d_{II}\colon C^{p,q} \to C^{p,q+1}$ morfizmaları vardır ve şunlar geçerlidir:
$$ d_I^2 = 0, \qquad d_{II}^2 = 0, \qquad d_I d_{II} = d_{II} d_I . $$
Her $n$ için, $p + q = n$ olan $C^{p,q}$'lerden yalnızca sonlu tanesinin sıfırdan farklı olduğunu varsayın. $\operatorname{Tot}(C)$ **toplam kompleks**inin (total complex) terimleri ve diferansiyeli şunlardır:
$$ \operatorname{Tot}(C)^n = \bigoplus_{p+q=n} C^{p,q}, \qquad D = d_I + (-1)^p d_{II} \ \text{ şurada: } C^{p,q} . $$ {#eq:chcx-total}
:::

::: lean def:chcx-total
:::

Birinci indis yataydır ve kareler değişmelidir. İşaret onları ters değişmeli karelere dönüştürür, dolayısıyla $D^2 = 0$ olur: $C^{p,q}$'den $C^{p+1,q+1}$'e giden iki yol $(-1)^{p+1} d_{II}d_I + (-1)^p d_I d_{II} = 0$ verir. Bir köşegen üzerinde sonsuz sayıda terim varsa, kategoride bu sayılabilir toplamlar ve çarpımlar bulunduğunda, iki toplam kompleks vardır: direkt toplamlarla $\operatorname{Tot}^{\oplus}$ ve çarpımlarla $\operatorname{Tot}^{\Pi}$. Bunların kohomolojileri farklı olabilir (@exr:chcx-two-totals). $A \otimes_R B$ tensör çarpımı, $A^p \otimes_R B^q$ çift kompleksinin $\operatorname{Tot}^{\oplus}$'udur. @fig:chcx-total köşegenleri gösterir.

::: figure fig:chcx-total {fig=a10-chcx-total width=0.95}
Bir çift kompleks ve toplam kompleksi. Bir $p + q = n$ köşegeni üzerindeki terimler $\operatorname{Tot}^n$'yi oluşturur. $p$'si tek sayı olan sütunlardaki düşey oklar toplam diferansiyelde bir eksi işareti alır.
:::

::: example ex:chcx-square (Tam sayılardan bir kare)
$d_I = 2$ ve $d_{II} = 3$ olmak üzere $p, q \in \{0, 1\}$ için $C^{p,q} = \mathbb{Z}$, öteki durumlarda $0$ olsun. O zaman $\operatorname{Tot}(C)$ şudur:
$$ \mathbb{Z} \xrightarrow{\ (2,\, 3)\ } \mathbb{Z}^2 \xrightarrow{\ (u, v) \mapsto -3u + 2v\ } \mathbb{Z} , $$
Burada $u$, $C^{1,0}$'a ve $v$, $C^{0,1}$'e aittir. İkinci dönüşümün çekirdeği $(2, 3)$ tarafından üretilir ve $2$ ile $3$ aralarında asal olduğundan dönüşüm örtendir. Demek ki, hiçbir satır ve hiçbir sütun tam olmadığı hâlde $\operatorname{Tot}(C)$ asikliktir. $2$ ve $3$ yerine sıfırdan farklı $m$ ve $n$ tam sayılarıyla aynı hesap $H^1 \cong H^2 \cong \mathbb{Z}/\gcd(m, n)$ verir.
:::

::: algorithm alg:chcx-total (Matrislerin toplam kompleksi)
Girdi: $d_I$ ve $d_{II}$'nin matrisleriyle, serbest grupların sınırlı bir çift kompleksi. Çıktı: $D$'nin matrisleri.

1. Her $n$ için $p + q = n$ olan $(p, q)$ ikililerini $p$'nin sırasıyla listeleyin. Her ikiliye $C^{p,q}$'nun büyüklüğünde bir blok verin.
2. Her $(p, q)$ için $d_I$'in matrisini $(p, q)$'dan $(p + 1, q)$'ya giden bloğa koyun.
3. $d_{II}$'nin matrisinin $(-1)^p$ katını $(p, q)$'dan $(p, q + 1)$'e giden bloğa koyun.
:::

```go file=examples/A10/chcx/total.go region=total
for _, s := range at[n] { // the blocks (p, q) with p + q = n
    if t, ok := offset[[2]int{s.p + 1, s.q}]; ok {
        put(d, t, s.offset, 1, c.DI(s.p, s.q))
    }
    if t, ok := offset[[2]int{s.p, s.q + 1}]; ok {
        put(d, t, s.offset, sign(s.p), c.DII(s.p, s.q))
    }
}
```

Paketin testleri $1000$ rastgele tensör çarpımı kurar ve her birinde $D^2 = 0$ olduğunu kontrol eder.

## Tam satırlar

Sonraki teorem bu kitaptaki karşılaştırmaların çoğunu taşır. Sütunlar ne olursa olsun, satırların tam olmasının yettiğini söyler.

::: theorem thm:chcx-acyclic-rows (Asiklik satırlar) {lean="none: the statement uses the acyclicity of the total complex of a double complex with acyclic rows, which Mathlib does not have"}
$C$ bir Abel kategorisinde bir çift kompleks olsun ve $p < p_0$ için ve $q < q_0$ için $C^{p,q} = 0$ olacak biçimde $p_0$ ve $q_0$ bulunduğunu varsayın. Her $C^{\bullet, q}$ satırı tam ise $\operatorname{Tot}(C)$ asikliktir. Her $C^{p, \bullet}$ sütunu tam ise de aynısı geçerlidir.
:::

::: proof
@fig:chcx-staircase adımları gösterir. $x\colon X \to \operatorname{Tot}(C)^n$, $Dx = 0$ eşitliğini sağlasın. $C^{p, n-p}$'deki bileşeni için $x^p$ yazın. $Dx$'in $C^{p+1, n-p}$'deki bileşeni şudur:
$$ d_I x^p + (-1)^{p+1} d_{II} x^{p+1} = 0 . $$ {#eq:chcx-staircase}
Yalnızca $p_0 \leq p \leq n - q_0$ olan $p$'ler geçer. $P$, $x^p \neq 0$ olan en büyük $p$ olsun. @eq:chcx-staircase gereğince $d_I x^P = 0$'dır. Satır tamdır, dolayısıyla bir örtüden sonra $C^{P-1, n-P}$'ye giden bir $y$ ile $x^P = d_I y$ olur. O zaman $x - Dy$ yine $D$ ile $0$'a gider ve bileşenleri $p \geq P$ için $0$'dır, çünkü $Dy$'nin bileşenleri, $P$ ve $P - 1$ sütunlarında, $d_I y$ ve $\pm d_{II} y$'dir. Bunu tekrarlarız. En büyük sütun azalır ve sonlu sayıda adımdan sonra hiçbir bileşen kalmaz. Demek ki $x$, bir örtüden sonra, $y$'lerin bir toplamının $D$ altındaki görüntüsüdür. @prop:chcx-exact-covers gereğince $\operatorname{Tot}(C)$ tamdır.

Sütunlar için $p$ ile $q$'nun yerlerini değiştirin. Yeni toplam diferansiyel $C^{p,q}$ üzerinde $d_{II} + (-1)^q d_I$'dir ve $C^{p,q}$ üzerinde $(-1)^{pq}$, eski toplam kompleksten yenisine bir izomorfizmadır.
:::

::: figure fig:chcx-staircase {fig=a10-chcx-staircase width=0.95}
$p_0 = q_0 = 0$ ve $n = 3$ için ispattaki merdiven. $x$ koçevriminin köşegenin her noktasında tek bir bileşeni vardır. Takip, $d_I x^3 = 0$ olan sağ altta başlar. Her $y$ son bileşeni yok eder ve ondan öncekini değiştirir.
:::

Birinci sütunda bir satırın tamlığı $d_I$'in mono olduğunu söyler ve orada son bileşen kendiliğinden $0$'dır. Sıfırlar hakkındaki varsayım gereklidir, çünkü merdiven bitmek zorundadır (@exr:chcx-two-totals).

Teoremi bir karşılaştırmaya dönüştürüyoruz. Bunun için komplekslerin bir morfizmasını tek bir komplekse yerleştiririz; bu kompleks, morfizma bir kuazi izomorfizma olduğunda tamdır.

::: lemma lem:chcx-row-cone (Bir kompleks olarak bir morfizma) {lean="none: the proof is long and is left to a later pass"}
$f\colon A \to B$ bir Abel kategorisinde komplekslerin bir morfizması olsun. $d(a, b) = (-da, fa + db)$ ile $E^i = A^{i+1} \oplus B^i$ olsun. O zaman $E$ bir komplekstir ve $E$, ancak ve ancak $f$ bir kuazi izomorfizma ise asikliktir.
:::

::: proof
Bir $X$ nesnesinden gelen morfizmalar için $a$ ve $b$ yazarız. Önce, $d^2(a, b) = (d^2a, -fda + dfa + d^2b) = 0$'dır.

$E$ asiklik olsun. $a$, $A$'nın bir koçevrimi ise ve bir örtüden sonra $fa = db$ ise $d(a, -b) = 0$'dır; dolayısıyla bir örtüden sonra $(a, -b) = d(a', b')$ ve $a = d(-a')$ olur. Demek ki $H^i(f)$ monodur. $b$, $B$'nin bir koçevrimi ise $d(0, b) = 0$'dır, dolayısıyla bir örtüden sonra $(0, b) = (-da', fa' + db')$ olur. Demek ki $a'$ bir koçevrimdir ve $b$ ile $fa'$'nün sınıfı aynıdır. Demek ki $H^i(f)$ epidir.

Tersine, $f$ bir kuazi izomorfizma ve $d(a, b) = 0$ olsun. O zaman $da = 0$ ve $fa = d(-b)$'dir. $H^{i+1}(f)$ mono olduğundan bir örtüden sonra $a = da'$ olur ve $b_1 = b + fa'$ ve $db_1 = 0$ ile $(a, b) + d(a', 0) = (0, b_1)$'dir. $H^i(f)$ epi olduğundan bir örtüden sonra, $da'' = 0$ ile, $b_1 = fa'' + db''$ olur. Demek ki $(0, b_1) = d(a'', b'')$ ve $(a, b) = d(a'' - a', b'')$'dir.
:::

Bölüm 2 bu kompleksi $f$'nin konisi adıyla inceler.

::: corollary cor:chcx-rows-qis (Satırlarda kuazi izomorfizmalar) {lean="none: the proof needs the acyclicity of the total complex of a double complex with acyclic rows, which Mathlib does not have"}
$f\colon C \to C'$, @thm:chcx-acyclic-rows teoremindeki sıfırlar hakkındaki varsayımı sağlayan çift komplekslerin bir morfizması olsun. $f$ her satırda bir kuazi izomorfizma ise $\operatorname{Tot}(f)$ bir kuazi izomorfizmadır. Aynısı sütunlar için de geçerlidir.
:::

::: proof
$E^{p,q} = C^{p+1,q} \oplus C'^{p,q}$ olsun; her satırda diferansiyel @lem:chcx-row-cone lemmasındaki, iki toplam terimi üzerinde de öteki diferansiyel $d_{II}$ olsun. $f$ ve $d_I$, $d_{II}$ ile değişmeli olduğundan kareler değişmelidir. Lemma gereğince $E$'nin satırları tamdır, dolayısıyla $\operatorname{Tot}(E)$ asikliktir. $c \in C^{p+1,q}$ üzerinde $E$'nin toplam diferansiyeli şudur:
$$ (-d_I c + (-1)^p d_{II} c,\ fc) = (-Dc,\ fc) , $$
çünkü $C^{p+1,q}$ üzerinde $D = d_I + (-1)^{p+1} d_{II}$'dir. Demek ki $\operatorname{Tot}(E)$, $\operatorname{Tot}(f)$ için @lem:chcx-row-cone lemmasındaki komplekstir ve $\operatorname{Tot}(f)$ bir kuazi izomorfizmadır. Sütunlar için $p$ ile $q$'nun yerlerini değiştirin.
:::

## İşaretler tablosu {#sec:chcx-signs}

Bu tablo, bu bölümün uzlaşımlarını toplar. Bunlar kitabın tamamında geçerlidir ve sonraki her bölüm kendi uzlaşımlarını ekler.

| Nesne | Uzlaşım |
| --- | --- |
| Dereceler | $d^i\colon C^i \to C^{i+1}$ ve bir zincir kompleksi için $C^i = C_{-i}$ |
| Kaydırma | $C[1]^i = C^{i+1}$ ve $d_{C[1]} = -d_C$; bir morfizma işaretsiz kaydırılır |
| Homotopi | $s^i\colon A^i \to B^{i-1}$ ile $f - g = ds + sd$ |
| Hom kompleksi | derecesi $n$ olan $f$ için $d(f) = d_B f - (-1)^n f d_A$ ve $H^n = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B[n])$ |
| Tensör çarpımı | $a \in A^i$ için $d(a \otimes b) = da \otimes b + (-1)^i a \otimes db$ |
| İkisinde kaydırmalar | $\operatorname{Hom}^\bullet(A, B[1])$ ve $A[1] \otimes B$ için işaret yok; $\operatorname{Hom}^\bullet(A[1], B)$ için $n$ derecesinde $(-1)^n$ işareti, $A \otimes B[1]$ için $A^i$ üzerinde $(-1)^i$ (@prop:chcx-shift-signs) |
| Eşleniklik | $f(a \otimes b)$ için işaret yok; A6'daki biçimde $(-1)^{\lvert m \rvert \lvert y \rvert}$ işareti |
| Çift kompleks | kareler değişmelidir ve $D = d_I + (-1)^p d_{II}$ |
| Bağlantı morfizması | @eq:chcx-snake-rule kuralında işaretsiz olarak $\delta x p = \pi w$ |

Başka kitaplar farklıdır, dolayısıyla bir formülü kopyalamadan önce karşılaştırın. A6 ve G5 zincir komplekslerini alt indislerle yazar ve onları $H_i = H^{-i}$ çevirir. Mathlib'in kaydırması, homotopileri, Hom kompleksi ve toplam kompleksi bu tablodakilerle aynıdır. Weibel [@weibel1994] bir çift komplekste ters değişmeli kareler ister ve onun kaydırması öbür yöne gider. Zincir kompleksleri için onun kuralı $C[p]_n = C_{n+p}$'dir ve @eq:chcx-index bunu $C[p]^n = C^{n-p}$'ye dönüştürür. Demek ki bu kitabın $C[1]$'i onun $C[-1]$'idir.

::: check chk:chcx-double
1. @ex:chcx-square örneğinde, $C^{1,0}$'dan ve $C^{0,1}$'den çıkan iki dönüşümden hangisi işareti alır?
2. $C$, yalnızca $q = 0$ ve $q = 1$ satırları olan ve ikisi de tam ve alttan sınırlı olan bir çift kompleks olsun. $\operatorname{Tot}(C)$ neden asikliktir ve terimleri nelerdir?
3. $C$ sıfırlar hakkındaki varsayımı sağlasın ve $H$, $p \neq 0$ için $H^{p,q} = 0$ ve $H^{0,q} = \ker(C^{0,q} \to C^{1,q})$ olan çift kompleks olsun. $p < 0$ için $C^{p,q} = 0$ olduğunu ve satırların her $p > 0$'da tam olduğunu varsayın. $\operatorname{Tot}(H)$ ile $\operatorname{Tot}(C)$'yi karşılaştırın.
:::
