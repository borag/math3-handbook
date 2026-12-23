---
title: Negatif olmayan matrisler
source: content/A2-advanced-linear-algebra/13-matrix-analysis/06-man-perron-frobenius.md
source_hash: "d0f4bda1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, elemanları pozitif olan stokastik matrisler için Perron teoremini (@thm:perron-positive) kullandı ve ispatını bu cilde bıraktı. Burada, Perron [@perron1907] ve Frobenius [@frobenius1912] tarafından verilen, elemanları sıfır olabilen negatif olmayan matrisler için daha güçlü bir biçimi ispatlıyoruz.

$A$'nın her elemanı en az $0$ ise $A \ge 0$, her elemanı pozitif ise $A > 0$ yazarız. Aynı işaretler vektörler için de geçerlidir ve $|x|$, $|x_i|$ büyüklüklerinden oluşan vektördür. $A \ge 0$ ve $x \ge y$ ise $Ax \ge Ay$ olur. $A$'nın sıfırlarının örüntüsü, $1, \dots, n$ köşeleri üzerinde yönlü bir çizgedir. $a_{ij} > 0$ olduğunda $j \to i$ ayrıtı vardır. O zaman $A^k$'nin $(i, j)$ elemanı ancak ve ancak çizgede $j$'den $i$'ye uzunluğu $k$ olan bir yol varsa pozitiftir.

::: definition def:man-irreducible (İndirgenemez matris)
$A \ge 0$ olan bir kare matrise, her $i$ ve $j$ için, $i = j$ olduğunda da, çizgesinde $j$'den $i$'ye uzunluğu en az 1 olan bir yol varsa **indirgenemez matris** (irreducible matrix) deriz.
:::

::: lean def:man-irreducible
:::

::: definition def:man-primitive (İlkel matris)
$A \ge 0$ olan bir kare matrise, bir $m \ge 1$ için $A^m > 0$ ise **ilkel matris** (primitive matrix) deriz.
:::

::: lean def:man-primitive
:::

İlkel bir matris indirgenemezdir, çünkü $A^m > 0$ olması, herhangi iki köşe arasında uzunluğu $m$ olan bir yol verir. Karşıtı geçerli değildir. $C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ devirli kaydırması indirgenemezdir, ama kuvvetleri $C$ ve $I$'dır ve her zaman sıfır içerirler. Özdeğerleri $1$ ve $-1$ aynı büyüklüktedir. Bir stokastik matris için ilkel olmak, @def:regular-chain anlamında düzenli olmak demektir.

::: lemma lem:man-irreducible-positive (Pozitif bir kuvvet) {lean="none: the proof needs the paths of the graph of an irreducible matrix and a count of their lengths, and it is long"}
$n \times n$ bir $A \ge 0$ matrisi indirgenemez ise $(I + A)^{n - 1} > 0$ olur.
:::

::: proof
$(I + A)^{n - 1}$, $0 \le k \le n - 1$ için $\binom{n-1}{k} A^k$ terimlerinin toplamıdır. $i \ne j$ için, $j$'den $i$'ye giden en kısa yol hiçbir köşeye iki kez uğramaz, bu yüzden uzunluğu $k$ en çok $n - 1$'dir ve $(A^k)_{ij} > 0$ olur. $i = j$ için $k = 0$ terimi $1$ verir.
:::

$x \ge 0$ ve $x \ne 0$ için $r(x)$, $x_i > 0$ olan $i$'ler üzerinden $(Ax)_i / x_i$ oranlarının en küçüğü olsun. O zaman $r(x)$, $Ax \ge t x$ koşulunu sağlayan en büyük $t$'dir ve $c > 0$ için $r(cx) = r(x)$ olur. L. Collatz [@collatz1942] ve H. Wielandt [@wielandt1950], Perron özdeğerini bir maksimum olarak bulmak için bu fonksiyonu kullandılar.

::: theorem thm:man-perron-frobenius (Perron ve Frobenius)
$A \ge 0$, $n \times n$ indirgenemez bir matris ve $r = \rho(A)$ olsun.

1. $r > 0$ ve $r$, $A$'nın bir özdeğeridir; bu özdeğerin $x > 0$ olan bir özvektörü vardır.
2. $r$ özdeğerinin cebirsel katlılığı 1'dir.
3. $A$'nın her $y \ge 0$ özvektörü $x$'in bir katıdır.
4. $A$ ilkel ise $\lambda \ne r$ olan her özdeğer için $|\lambda| < r$ olur.
:::

::: proof
$B = (I + A)^{n - 1}$ olsun. O zaman @lem:man-irreducible-positive gereğince $B > 0$ olur ve $B$ ile $A$ değişmelidir. Beş adım atıyoruz.

*Adım 1: bir maksimum.* $\Delta$, elemanlarının toplamı $1$ olan $x \ge 0$ vektörlerinin kümesi olsun. $Ax \ge tx$ ise $A Bx = B Ax \ge t Bx$ olur, yani $r(Bx) \ge r(x)$. $B(\Delta)$ kümesi kompakttır ve yalnızca pozitif vektörler içerir, $r$ da bu küme üzerinde süreklidir. Bu yüzden $r$, $B(\Delta)$ üzerinde bir $z > 0$ noktasında en büyük değeri $s$'yi alır ve her $x \in \Delta$ için $r(x) \le r(Bx) \le s$ olur.

*Adım 2: bir özvektör.* $Az - sz \ge 0$ olur. $Az - sz \ne 0$ ise $B(Az - sz) > 0$ olur, yani $A(Bz) > s Bz$ ve $r(Bz) > s$ çıkar, bu yanlıştır. Demek ki $Az = sz$. Ayrıca $s > 0$'dır, çünkü $z > 0$ iken $Az = 0$ olsaydı $A = 0$ olurdu. Bu akıl yürütme daha fazlasını gösterir: $w \ge 0$, $w \ne 0$ ve $Aw \ge sw$ ise $Aw = sw$ olur.

*Adım 3: $s = r$.* $w \ne 0$ için $Aw = \lambda w$ olsun. Üçgen eşitsizliği $|\lambda| \, |w| = |Aw| \le A|w|$ verir, yani $|\lambda| \le r(|w|) \le s$. Böylece $s = \rho(A) = r$ olur ve madde 1, $x = z$ ile sağlanır.

*Adım 4: tek özvektör.* $w$ gerçek ve $x$'in bir katı olmayan bir vektör olmak üzere $Aw = rw$ olsun. Gerekirse $w$'nin işaretini değiştirin, böylece $w$'nin pozitif bir elemanı olsun ve $x - tw \ge 0$ koşulunu sağlayan en büyük $t$'yi alın. O zaman $v = x - tw$, $r$ için sıfır elemanı olan bir özvektördür, ama $v = Bv / (1 + r)^{n - 1} > 0$ olur, bu yanlıştır. Karmaşık bir $w$ için bunu gerçek ve sanal kısımlara uygulayın. Böylece $r$'nin özuzayı $x$'in doğrusudur. $A^{\mathsf T}$ de indirgenemezdir, bu yüzden $u^{\mathsf T} A = r u^{\mathsf T}$ olacak şekilde bir $u > 0$ özvektörü vardır. $r$'nin cebirsel katlılığı en az 2 olsaydı, Jordan biçimi $(A - rI) v = x$ olan bir $v$ verirdi ve o zaman $u^{\mathsf T} x = u^{\mathsf T} (A - rI) v = 0$ olurdu. Ama $u^{\mathsf T} x > 0$'dır. Bu, madde 2'yi ispatlar. Madde 3 için $y \ge 0$, $y \ne 0$ olmak üzere $Ay = \mu y$ olsun. O zaman $r u^{\mathsf T} y = u^{\mathsf T} A y = \mu u^{\mathsf T} y$ olur ve $u^{\mathsf T} y > 0$ olduğundan $\mu = r$ çıkar.

*Adım 5: ilkel durum.* $A^m > 0$, $Aw = \lambda w$, $w \ne 0$ ve $|\lambda| = r$ olsun. Adım 3 $A|w| \ge r|w|$ verir, bu yüzden adım 2 gereğince $A|w| = r|w|$ olur ve $|w| = c x > 0$ bulunur. O zaman $|A^m w| = r^m |w| = A^m |w|$ olur. $i$. satırda bu, her $(A^m)_{ij} > 0$ olmak üzere $|\sum_j (A^m)_{ij} w_j| = \sum_j (A^m)_{ij} |w_j|$ demektir. Üçgen eşitsizliğinde eşitlik, bütün $w_j$'lerin aynı argümana sahip olmasını gerektirir, yani $w = e^{i\theta} |w|$. O zaman $\lambda w = e^{i\theta} A|w| = r w$ olur ve $\lambda = r$ çıkar.
:::

::: lean thm:man-perron-frobenius
:::

$r = \rho(A)$ sayısına $A$'nın **Perron kökü** (Perron root) deriz. Elemanlarının toplamı $1$ olan pozitif $x$ özvektörü, Perron vektörüdür. Adım 1, $r$'yi $r(x)$'in maksimumu olarak buldu ve adım 4'teki sol $u$ vektörü buna uyan bir üst sınır verir.

::: corollary cor:man-collatz-wielandt (Collatz ve Wielandt)
$A \ge 0$ indirgenemez ve Perron kökü $r$ olsun. Her $x > 0$ için
$$ \min_i \frac{(Ax)_i}{x_i} \le r \le \max_i \frac{(Ax)_i}{x_i} . $$
Özel olarak $r$, $A$'nın en küçük ve en büyük satır toplamı arasındadır.
:::

::: proof
$m$ ve $M$ iki sınır olsun, yani $mx \le Ax \le Mx$. Adım 4'teki gibi $u > 0$ olan $u^{\mathsf T}$ ile çarpın: $m \, u^{\mathsf T} x \le r \, u^{\mathsf T} x \le M \, u^{\mathsf T} x$. $u^{\mathsf T} x > 0$ ile bölün. Satır toplamları için $x = (1, \dots, 1)$ alın.
:::

::: lean cor:man-collatz-wielandt
:::

@fig:man-perron-cone geometriyi gösteriyor. Pozitif bir matris, $x \ge 0$ vektörlerinin $Q$ konisini kendi içine gönderir ve kuvvetleri koniyi Perron vektörünün doğrusu üzerinde toplar. Bu sırada @cor:man-collatz-wielandt içindeki iki sınır $r$'ye yaklaşır.

::: figure fig:man-perron-cone {fig=a2-man-perron-cone width=0.95}
(a) Özdeğerleri $3/2$ ve $1/2$ olan $A = \begin{bmatrix} 1 & 1 \\ 1/4 & 1 \end{bmatrix}$ için, $A(Q) \supset A^2(Q) \supset A^3(Q)$ konileri Perron vektörü $(2, 1)$'in doğrusuna yaklaşır. (b) $r \approx 3.548$ olan negatif olmayan bir $4 \times 4$ $M$ matrisi için, $x = M^k (1, 1, 1, 1)$, $k = 0, \dots, 12$ değerlerinde @cor:man-collatz-wielandt içindeki sınırlar. Satır toplamları olan $3$ ve $4$'ten başlarlar.
:::

Sınırlar, kendi hata payı olan bir hesap verir. `examples/A2/perron`, A1'deki kuvvet yöntemini $A + I$ üzerinde çalıştırır ve sınırlar belirli bir bağıl toleransa kadar uyuştuğunda durur:

```go file=examples/A2/perron/perron.go region=power
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n)
}
y := make([]float64, n)
for step := 1; step <= maxSteps; step++ {
    sum := 0.0
    for i, row := range a {
        s := x[i] // the shift: (A + I)x
        for j, v := range row {
            s += v * x[j]
        }
        y[i] = s
        sum += s
    }
    for i := range x {
        x[i] = y[i] / sum
    }
    lo, hi := Bounds(a, x)
    if hi-lo <= tol*hi {
        return Result{Lower: lo, Upper: hi, X: x, Steps: step}, nil
    }
}
```

$I$ ile yapılan kaydırma önemlidir. $A + I$'nın özdeğerleri $\lambda + 1$ sayılarıdır ve $|\lambda + 1| \le |\lambda| + 1 \le r + 1$ olur; eşitlik yalnızca $\lambda = r$ için geçerlidir. Bu yüzden $r + 1$, devirli kaydırmada olduğu gibi $A$ ilkel olmadığında da $A + I$'nın bütün öbür özdeğerlerinden büyüklükçe daha büyüktür.

Artık @thm:perron-positive teoreminin ispatı kısadır. $P > 0$ stokastik olsun. O zaman $P$ ilkeldir ve $(1, \dots, 1)$ vektörü, $P^{\mathsf T}$'nin $1$ özdeğeri için pozitif bir özvektörüdür. $P^{\mathsf T}$ için madde 3 gereğince $\rho(P) = 1$ olur. Madde 1, 2 ve 4 de pozitif bir durağan durum $q$'yu, katlılığın 1 olduğunu ve $|\lambda| < 1$ sınırını verir. $P^k x \to q$ yakınsaması bir sonraki kısmın konusudur.

::: check chk:man-perron-frobenius
1. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ matrislerinden hangileri indirgenemez, hangileri ilkeldir?
2. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 1 & 1 \end{bmatrix}$ matrisinin Perron kökü için sınırlar bulun.
3. $\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$ matrisinin Perron kökünü ve Perron vektörünü bulun.
:::
