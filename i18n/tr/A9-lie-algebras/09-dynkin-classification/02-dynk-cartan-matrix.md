---
title: "Cartan matrisleri"
source: content/A9-lie-algebras/09-dynkin-classification/02-dynk-cartan-matrix.md
source_hash: "473804b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tabanın $n$ vektörü vardır ve bunların eşleme sayılarını bir kare matrise yerleştiririz.

## Bir tabanın matrisi

::: definition def:dynk-cartan-matrix (Cartan matrisi)
$\alpha_1, \dots, \alpha_n$, $\Phi$'nin bir $\Delta$ tabanının sabit bir sırada alınmış elemanları olsun. $c_{ij} = \langle\alpha_i, \alpha_j\rangle$ olmak üzere $C = (c_{ij})$ matrisine tabanın **Cartan matrisi** (Cartan matrix) denir.
:::

::: lean def:dynk-cartan-matrix
:::

Birinci indis, doğrusal yerdeki köktür. İkincisi ise uzunluğunun karesine böldüğümüz köktür:
$$ c_{ij} = \frac{2(\alpha_i, \alpha_j)}{(\alpha_j, \alpha_j)}, \qquad s_{\alpha_j}(\alpha_i) = \alpha_i - c_{ij}\alpha_j . $$ {#eq:dynk-entry}
Bu, Bourbaki'nin ve Humphreys'in uzlaşımıdır. Bazı kitaplar devrik matrisi kullanır.

Tabanın başka bir sırası, $C$'nin satırlarını ve sütunlarını aynı biçimde permüte eder. Buna $C$'nin bir yeniden sıralanışı deriz.

Elemanlar neye benzer? Köşegen elemanlar $2$'dir. $i \neq j$ olsun. @lem:rsys-obtuse gereğince $(\alpha_i, \alpha_j) \leq 0$'dır, dolayısıyla $c_{ij}$ ve $c_{ji}$ sayıları $\leq 0$'dır ve ya ikisi de $0$'dır ya da hiçbiri $0$ değildir. @prop:rsys-pairs gereğince $c_{ij}c_{ji}$ çarpımı $0$, $1$, $2$ ya da $3$'tür. Demek ki $0$ olmayan elemanlardan oluşan bir $(c_{ij}, c_{ji})$ ikilisi $(-1, -1)$'dir ya da $m \in \{2, 3\}$ olmak üzere $(-1, -m)$ veya $(-m, -1)$'dir.

::: example ex:dynk-rank-two-matrices (Rank 2)
$A_1 \times A_1$ için köşegen dışındaki iki eleman da $0$'dır, $A_2$ için ise $-1$'dir. $B_2$'nin $\alpha_1 = \varepsilon_1 - \varepsilon_2$, $\alpha_2 = \varepsilon_2$ tabanında $(\alpha_1, \alpha_2) = -1$'dir. Demek ki $c_{12} = -2/1 = -2$ ve $c_{21} = -2/2 = -1$'dir. $G_2$ için $\alpha_1$ ve $\alpha_2$'yi @ex:rsys-g2-coordinates örneğinden alırız. $B_2$ ve $G_2$'nin matrisleri şunlardır:
$$ \begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}, \qquad \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} . $$
$B_2$'de ikinci kök, $G_2$'de ise birinci kök kısadır. Her iki durumda da $-1$'den küçük olan eleman kısa kökün sütunundadır, çünkü o kökün uzunluğunun karesine böleriz.
:::

@fig:dynk-cartan-g2 içindeki resim, $G_2$'nin matrisini diyagramının ve iki basit kökünün yanında gösterir.

::: figure fig:dynk-cartan-g2 {fig=a9-dynk-cartan-g2 width=1}
$G_2$'nin Cartan matrisi (a), diyagramı (b) ve $\alpha_1$ (kısa) ve $\alpha_2$ (uzun) basit kökleriyle birlikte kök sistemi (c). $-3$ elemanı, $\alpha_1$'in yansımasının $\alpha_2$'yi kesikli çizgi boyunca $\alpha_2 + 3\alpha_1$'e taşıdığını söyler.
:::

::: example ex:dynk-classical-matrices (Klasik tipler)
@prop:rsys-classical önermesindeki tabanlarda, $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, \dots$ zincirindeki komşuların iç çarpımı $-1$, uzunluğu $\sqrt2$'dir, dolayısıyla elemanları $-1$'dir. Zincirin komşu olmayan iki kökü birbirine ortogonaldir. Bu, $A_n$'yi verir. Öteki tiplerde son kök olan $\alpha_n$ farklıdır.

- $B_n$'de $\alpha_n = \varepsilon_n$ için $(\alpha_{n-1}, \alpha_n) = -1$ ve $(\alpha_n, \alpha_n) = 1$'dir. Demek ki $c_{n-1,n} = -2$ ve $c_{n,n-1} = -1$'dir.
- $C_n$'de $\alpha_n = 2\varepsilon_n$ için $(\alpha_{n-1}, \alpha_n) = -2$ ve $(\alpha_n, \alpha_n) = 4$'tür. Demek ki $c_{n-1,n} = -1$ ve $c_{n,n-1} = -2$'dir.
- $n \geq 3$ olan $D_n$'de $\alpha_n = \varepsilon_{n-1} + \varepsilon_n$, $\alpha_{n-1}$'e ortogonaldir ve $\alpha_{n-2}$ ile iç çarpımı $-1$'dir. Demek ki $c_{n-2,n} = c_{n,n-2} = -1$'dir.

Bunlar, Kısım 9.1'deki kuralın @fig:dynk-opening içindeki ilk dört diyagramdan okuduğu tam sayılardır.
:::

Bir program, matrisi vektörlerden kesin kesirlerle hesaplar.

::: algorithm alg:dynk-cartan (Bir tabanın Cartan matrisi ve diyagramı)
Girdi: bir $\alpha_1, \dots, \alpha_n$ tabanı. Çıktı: $C$ matrisi ve diyagramın ayrıtlarının listesi.

1. Bütün $i$ ve $j$'ler için $c_{ij} = 2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$ sayısını hesaplayın.
2. $c_{ij} \neq 0$ olan her $i < j$ ikilisi için $i$ ile $j$ arasında $c_{ij}c_{ji}$ çizgi kaydedin. $c_{ij} < -1$ ise $i$'den $j$'ye bir ok kaydedin. $c_{ji} < -1$ ise $j$'den $i$'ye bir ok kaydedin.
:::

```go file=examples/A9/dynkin/dynkin.go region=cartan
for i := range base {
    c[i] = make([]int, n)
    for j := range base {
        c[i][j] = int(rootsys.Pairing(base[i], base[j]).Num().Int64())
    }
}
```

## Matris kök sistemini belirler

Cartan matrisi yalnızca $n^2$ tam sayı içerir. @ex:rsys-g2-positive örneğinde $G_2$'nin bütün köklerini bulmak için bunların ikisi yetmişti. Bu, genel olarak da böyledir.

::: theorem thm:dynk-cartan-determines (Cartan matrisi kök sistemini belirler)
$\alpha_1, \dots, \alpha_n$, $E$ içindeki $\Phi$'nin bir tabanı ve $\alpha'_1, \dots, \alpha'_n$, $E'$ içindeki bir $\Phi'$ kök sisteminin bir tabanı olsun. İki Cartan matrisinin eşit olduğunu varsayalım. O zaman her $i$ için $f(\alpha_i) = \alpha'_i$ olan $f \colon E \to E'$ doğrusal dönüşümü, $\Phi$'den $\Phi'$'ye bir izomorfizmadır.
:::

::: proof
(B1) gereğince $f$ doğrusal bir izomorfizmadır. $(c_{ij})$ ortak Cartan matrisi olsun.

*Pozitif kökler.* $h \geq 1$ üzerinde tümevarımla şunu gösteririz: $\sum k_i = h$ olan $k_i \geq 0$ tam sayıları için $\sum k_i\alpha_i$ vektörü ancak ve ancak $\sum k_i\alpha'_i$ bir kök ise bir köktür. $h = 1$ için ikisi de basit köktür. İddianın, toplamı en çok $h$ olan bütün durumlar için geçerli olduğunu varsayalım.

$\beta = \sum k_j\alpha_j$, yüksekliği $h$ olan bir kök olsun. Tümevarım gereğince $f(\beta)$ bir köktür. $i$'yi sabit tutalım. Ancak ve ancak $f(\beta) + \alpha'_i \in \Phi'$ ise $\beta + \alpha_i \in \Phi$ olduğunu iddia ediyoruz. $\beta = \alpha_i$ ise (R2) gereğince ikisi de yanlıştır. Değilse $r$ ve $q$, $\beta$'nın $\alpha_i$ boyunca dizisinin sayıları olsun. $\beta$, $\alpha_i$'nin bir katı olmadığından, başka bir basit kökte pozitif bir katsayısı vardır. Demek ki $j \geq 1$ olan $\beta - j\alpha_i$ ancak pozitifse bir kök olabilir ve o zaman yüksekliği $h$'den küçüktür. Tümevarım gereğince $\beta - j\alpha_i$ ancak ve ancak $f(\beta) - j\alpha'_i$ bir kök ise bir köktür. Demek ki $r$, $f(\beta)$'nın $\alpha'_i$ boyunca dizisi için de aynı sayıdır. Ayrıca
$$ \langle\beta, \alpha_i\rangle = \sum_j k_jc_{ji} = \langle f(\beta), \alpha'_i\rangle . $$
@prop:rsys-strings gereğince $q = r - \langle\beta, \alpha_i\rangle$ iki dizi için de aynı sayıdır. $\beta + \alpha_i$ vektörü ancak ve ancak $q \geq 1$ ise bir köktür ve bu, iddiayı ispatlar.

@prop:rsys-add-simple önermesinin 2. maddesi gereğince, yüksekliği $h + 1$ olan her pozitif kök, yüksekliği $h$ olan bir $\beta$ kökü ve bir $i$ için $\beta + \alpha_i$'dir; aynısı $\Phi'$ içinde de geçerlidir. Demek ki ifade $h + 1$ için geçerlidir.

*Bütün kökler ve eşleme sayıları.* Tümevarım, $f$'nin $\Phi$'nin pozitif köklerini $\Phi'$'nün pozitif köklerinin üzerine gönderdiğini gösterir. Negatifleriyle birlikte $f(\Phi) = \Phi'$ elde ederiz. $\alpha, \beta \in \Phi$ olsun. $\beta = \pm\alpha$ ise $\langle\beta, \alpha\rangle = \pm2 = \langle f(\beta), f(\alpha)\rangle$ olur. Değilse @prop:rsys-strings gereğince $\langle\beta, \alpha\rangle = r - q$'dur. $f(\beta + i\alpha) = f(\beta) + if(\alpha)$ ve $f(\Phi) = \Phi'$ olduğundan iki dizinin $r$'si de $q$'su da aynıdır. Demek ki eşleme sayıları uyuşur.
:::

::: lean thm:dynk-cartan-determines
:::

İspat aynı zamanda bir yöntemdir: bütün pozitif kökleri matristen, birbiri ardına gelen yüksekliklere göre bulur. Karşıtı kolaydır. Bir $f$ izomorfizması, eşleme sayılarını koruduğundan, bir tabanı aynı Cartan matrisi olan bir tabana gönderir.

## Determinant

Hangi tam sayı matrisleri Cartan matrisidir? Sonraki ifade, bir bilgisayarın test edebileceği bir koşul verir. Bir matrisin esas minörü, bazı satırları, ya da hiçbir satırı, aynı numaralı sütunlarla birlikte sildiğimizde geriye kalan determinanttır.

::: proposition prop:dynk-det (Cartan matrislerinin determinantları) {lean="none: this library has only the positive determinant and the values of the exceptional types, not the principal minors and not the values of the types A to D"}
1. Bir Cartan matrisinin bütün esas minörleri pozitiftir. Özel olarak $\det C > 0$'dır.
2. Dokuz diyagramın matrislerinin determinantları şunlardır.

| Tip | $A_n$ | $B_n$ | $C_n$ | $D_n$ | $E_6$ | $E_7$ | $E_8$ | $F_4$ | $G_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Determinant | $n + 1$ | $2$ | $2$ | $4$ | $3$ | $2$ | $1$ | $1$ | $1$ |
:::

::: proof
1. $S$ bir indis kümesi ve $G_S$, elemanları $i, j \in S$ için $(\alpha_i, \alpha_j)$ olan matris olsun. $\sum x_ix_j(\alpha_i, \alpha_j)$, $\sum x_i\alpha_i$'nin uzunluğunun karesi olduğundan $G_S$ pozitif tanımlıdır. Demek ki $\det G_S > 0$'dır. $C$'nin, satırları ve sütunları $S$'de olan parçası, her $j$ sütununu $2/(\alpha_j, \alpha_j) > 0$ ile çarptığımızda $G_S$'den elde edilir. Demek ki determinantı pozitiftir.

2. $v$, yalnızca bir $w$ köşesiyle birleştirilmiş bir köşe olsun. $v$'nin satırı ve sütunu olmayan matris için $C - v$ yazarız. $\det C$'yi $v$'nin satırına göre, sonra $v$'nin sütununa göre açar ve şunu elde ederiz:
$$ \det C = 2\det(C - v) - c_{vw}c_{wv}\det(C - v - w) . $$ {#eq:dynk-leaf}
Boş matrisin determinantı $1$'dir.

$A_n$ için $a_n = \det C$ sayıları $a_0 = 1$, $a_1 = 2$ ve $a_n = 2a_{n-1} - a_{n-2}$ eşitliklerini sağlar, dolayısıyla $a_n = n + 1$'dir. $B_n$ ve $C_n$ için son köşeyi kaldırın. Geriye $A_{n-1}$ kalır ve $2n - 2(n - 1) = 2$'dir. $D_n$ için, $n - 2$ ile birleştirilmiş olan $n$ köşesini kaldırın. Geriye $A_{n-1}$ kalır. $n - 2$ de kaldırılınca geriye $A_{n-3}$ ile yalnız kalan $n - 1$ köşesi kalır. $2n - (n - 2) \cdot 2 = 4$ elde ederiz.

E tipleri için son köşeyi, sonra ondan öncekini kaldırın. $E_6$'nın $1, \dots, 5$ köşeleri, determinantı $4$ olan bir $D_5$ diyagramı oluşturur; $1, \dots, 4$ köşeleri ise determinantı $5$ olan $A_4$'ü oluşturur. Demek ki $E_6$ için $2 \cdot 4 - 5 = 3$, $E_7$ için $2 \cdot 3 - 4 = 2$ ve $E_8$ için $2 \cdot 2 - 3 = 1$ elde ederiz. $F_4$ için $4$ köşesini kaldırın. Geriye $B_3$ kalır, $3$ köşesi de kaldırılınca $A_2$ kalır. Demek ki determinant $2 \cdot 2 - 3 = 1$'dir. $G_2$ için $4 - 3 = 1$'dir.
:::

$E_7$'den $E_8$'e geçen adım, serinin neden durduğunu gösterir. $E_8$'in uzun koluna bir köşe daha eklersek determinant $2 \cdot 1 - 2 = 0$ olur. Demek ki bu matris bir Cartan matrisi değildir ve aynı indirgeme bağıntısı ondan sonra negatif sayılar verir.

::: pitfall pit:dynk-transpose
İki uzunluk varsa $C$ simetrik değildir ve devrik matris dual kök sistemine aittir. $B_n$'nin devrik matrisi $C_n$'nin matrisidir ve $n \geq 3$ için bunlar farklı tiplerdir. Bir tabloyu ya da programı kullanmadan önce hangi indisin doğrusal yere ait olduğunu öğrenin.
:::

::: check chk:dynk-cartan-matrix
1. $C_3$'ün $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3, 2\varepsilon_3$ tabanının Cartan matrisini ve onun determinantını bulun.
2. $\langle\alpha_1, \alpha_2\rangle = -2$ ve $\langle\alpha_2, \alpha_1\rangle = -1$ olsun. Bütün pozitif kökleri @thm:dynk-cartan-determines teoreminin ispatındaki yöntemle bulun.
3. Satırları $(2, -1, -1)$, $(-1, 2, -1)$, $(-1, -1, 2)$ olan matris bir Cartan matrisi olabilir mi?
:::
