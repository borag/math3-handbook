---
title: Young'ın SOR teorisi
source: content/C3-numerical-linear-algebra/09-classical-iteration/04-cit-young.md
source_hash: "0f6a5796"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, model problem için en iyi SOR parametresini verdi (@prop:itm-optimal-omega). Young'ın 1950 tarihli tezi bu formülü bütün bir matris sınıfı için ispatladı. Sınıf, matrisin çizgesiyle ve bilinmeyenlerin sırasıyla tanımlanır.

## A özelliği ve tutarlı sıralama

::: definition def:cit-property-a (A özelliği)
Bir kare $A$ matrisinin indisleri, $i \ne j$ olmak üzere $a_{ij} \ne 0$ olması $i$ ile $j$'nin farklı kümelerde bulunmasını gerektirecek biçimde $S_1$ ve $S_2$ gibi iki kümeye ayrılıyorsa, $A$ matrisi **A özelliği** (property A) taşır.
:::

::: lean def:cit-property-a
:::

Yani $A$'nın çizgesi iki parçalı olduğunda (@def:bipartite-graph) $A$ matrisi A özelliği taşır. Izgara için $(i, j)$ noktasını, $i + j$ çift olduğunda kırmızıya, $i + j$ tek olduğunda siyaha boyayın; tıpkı bir satranç tahtasındaki gibi. Kırmızı bir noktanın her komşusu siyahtır, bu yüzden 5 noktalı matris A özelliği taşır. **Kırmızı-siyah sıralama** (red-black ordering) önce bütün kırmızı noktaları, sonra bütün siyah noktaları numaralandırır.

::: definition def:cit-consistently-ordered (Tutarlı sıralama)
$A = D - L - U$ olsun ve $D$ tersinir olsun. Sıfırdan farklı her karmaşık $\alpha$ için $J(\alpha)$ şöyle tanımlansın:
$$ J(\alpha) = \alpha D^{-1} L + \alpha^{-1} D^{-1} U . $$
$J(\alpha)$'nın katlılıklarıyla birlikte özdeğerleri $\alpha$'ya bağlı değilse $A$ matrisine **tutarlı sıralı** (consistently ordered) denir.
:::

::: lean def:cit-consistently-ordered
:::

Burada $J(1) = G_J$ olur. $\alpha = -1$ için $J(-1) = -G_J$ elde ederiz. Dolayısıyla tutarlı sıralı bir matris için $G_J$'nin özdeğerleri $\pm \mu$ çiftleri hâlinde gelir. Bu, @fig:cit-jacobi-spectrum içindeki simetridir. A özelliğinin tersine, tutarlı sıralama bilinmeyenlerin sırasına bağlıdır.

::: proposition prop:cit-red-black (Kırmızı-siyah sıra)
$A$ matrisi A özelliği taşısın, köşegeni sıfırdan farklı olsun ve $S_1$'in indisleri önce numaralandırılsın. O zaman
$$ A = \begin{pmatrix} D_1 & -C \\ -E & D_2 \end{pmatrix} $$
olur; burada $D_1$ ve $D_2$ köşegendir ve $A$ tutarlı sıralıdır.
:::

::: proof
$i \ne j$ olmak üzere $a_{ij} \ne 0$ olan bir eleman $S_1$ ile $S_2$'yi birleştirir, bu yüzden iki köşegen blok köşegendir. O zaman $D^{-1} L$, köşegenin altındaki $D_2^{-1} E$ bloğudur ve $D^{-1} U$, köşegenin üstündeki $D_1^{-1} C$ bloğudur. $P = \operatorname{diag}(I, \alpha I)$ ile,
$$ P \, G_J \, P^{-1} = \begin{pmatrix} 0 & \alpha^{-1} D_1^{-1} C \\ \alpha D_2^{-1} E & 0 \end{pmatrix} = J(\alpha) , $$
olur, yani $J(\alpha)$, $G_J$'ye benzerdir.
:::

::: lean prop:cit-red-black
:::

@fig:cit-red-black, $7 \times 7$ ızgaranın kırmızı-siyah sırasını gösteriyor.

::: figure fig:cit-red-black {fig=c3-cit-red-black width=0.85}
$7 \times 7$ ızgarada kırmızı-siyah sıra. (a) $i + j$'nin çift olduğu 25 kırmızı nokta (dolu) ve 24 siyah nokta (boş); her ayrıt bir kırmızı noktayı bir siyah noktaya bağlar. (b) Kırmızı-siyah sırada 5 noktalı matris, kırmızı noktalar önde. Boyutları 25 ve 24 olan iki köşegen blok köşegendir.
:::

Izgaranın doğal satır satır sırası da tutarlı sıralıdır. $(i, j)$ noktasına $t = i + j$ düzeyini verin. Alt komşular $(i - 1, j)$ ve $(i, j - 1)$ için düzey $t - 1$'dir, üst komşular için düzey $t + 1$'dir. $P$, $\alpha^{i + j}$ sayılarından oluşan köşegen matris olsun. O zaman $P G_J P^{-1}$ matrisinin köşegenin altındaki elemanları $\alpha$ ile, üstündeki elemanları $\alpha^{-1}$ ile çarpılır. Yani yine $J(\alpha) = P G_J P^{-1}$ olur. @exr:cit-tridiagonal aynı fikri üç köşegenli matrislere uygular.

## Young bağıntısı

::: theorem thm:cit-young (Young) {lean="none: the proof compares the characteristic polynomials of the SOR and Jacobi matrices through the scaling of def:cit-consistently-ordered, a long determinant computation that is not done here"}
$A$ tutarlı sıralı olsun ve $\omega \ne 0$ olsun. Bir $\lambda \ne 0$ sayısı, ancak ve ancak $G_J$'nin bir $\mu$ özdeğeri için
$$ (\lambda + \omega - 1)^{2} = \lambda \, \omega^{2} \mu^{2} $$ {#eq:cit-young}
ise $G_\omega$'nın bir özdeğeridir.
:::

::: proof
$L_B = D^{-1} L$ ve $U_B = D^{-1} U$ olsun. O zaman $G_\omega = (I - \omega L_B)^{-1} \bigl( (1 - \omega) I + \omega U_B \bigr)$ olur ve $L_B$ kesin alt üçgen olduğundan $\det(I - \omega L_B) = 1$ olur. Böylece
$$ \det(\lambda I - G_\omega) = \det\bigl( \lambda (I - \omega L_B) - (1 - \omega) I - \omega U_B \bigr) = \det\bigl( (\lambda + \omega - 1) I - \omega (\lambda L_B + U_B) \bigr) . $$
$s$, $\lambda$'nın bir karekökü olsun. O zaman $\lambda L_B + U_B = s J(s)$ olur ve $J(s)$, $G_J$'nin $\mu_1, \dots, \mu_n$ özdeğerlerine sahiptir. Böylece
$$ \det(\lambda I - G_\omega) = \prod_{i=1}^{n} (\lambda + \omega - 1 - \omega s \mu_i) . $$
Demek ki $\lambda$, ancak ve ancak $G_J$'nin bir $\mu$ özdeğeri için $\lambda + \omega - 1 = \omega s \mu$ ise $G_\omega$'nın bir özdeğeridir. $\mu$ bir özdeğer olduğunda $-\mu$ da özdeğer olduğundan, bu @eq:cit-young ile aynı şeydir.
:::

::: proposition prop:cit-gs-jacobi-square (Gauss-Seidel ve Jacobi) {lean="none: it is the case omega = 1 of the theorem of Young, thm:cit-young, which is also not stated"}
$A$ tutarlı sıralıysa $\rho(G_{GS}) = \rho(G_J)^{2}$ olur.
:::

::: proof
$\omega = 1$ için @eq:cit-young denklemi $\lambda^{2} = \lambda \mu^{2}$ olur, bu yüzden $G_{GS}$'nin $\lambda \ne 0$ özdeğerleri $\mu^{2}$ sayılarıdır.
:::

Yani tutarlı sıralı bir matris için Gauss-Seidel yöntemi, Jacobi yönteminin yarısı kadar adım gerektirir. Bu, yalnızca $\rho(G_{GS}) \le \rho(G_J)$ veren @thm:cit-stein-rosenberg sonucundan daha keskindir.

## En iyi parametre

::: theorem thm:cit-best-omega (En iyi SOR parametresi) {lean="none: it rests on the theorem of Young, thm:cit-young, which is also not stated, and on a study of the roots of a quadratic for each eigenvalue of the Jacobi matrix"}
$A$ tutarlı sıralı olsun, $G_J$'nin özdeğerleri gerçek olsun ve $\rho_J = \rho(G_J) < 1$ olsun. $\omega_{\mathrm{opt}}$ şöyle tanımlansın:
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sqrt{1 - \rho_J^{2}}} . $$ {#eq:cit-omega-opt}
$0 < \omega < 2$ için
$$ \rho(G_\omega) = \begin{cases} \frac{1}{4} \Bigl( \omega \rho_J + \sqrt{\omega^{2} \rho_J^{2} - 4(\omega - 1)} \Bigr)^{2} , & 0 < \omega \le \omega_{\mathrm{opt}} , \\ \omega - 1 , & \omega_{\mathrm{opt}} \le \omega < 2 . \end{cases} $$
olur. Yarıçap $(0, \omega_{\mathrm{opt}}]$ üzerinde azalır, $[\omega_{\mathrm{opt}}, 2)$ üzerinde artar ve en küçük değeri $\omega_{\mathrm{opt}} - 1$'dir.
:::

::: proof
@thm:cit-young ispatına göre $\lambda \ne 0$ özdeğerleri $\lambda = s^{2}$ biçimindedir; burada $s$, $G_J$'nin bir $\mu \ge 0$ özdeğeri için
$$ s^{2} - \omega \mu s + (\omega - 1) = 0 $$
denkleminin bir köküdür. $\omega^{2} \mu^{2} < 4(\omega - 1)$ ise iki kök, çarpımı $\omega - 1$ olan karmaşık eşleniklerdir, bu yüzden $|\lambda| = |s|^{2} = \omega - 1$ olur. Aksi hâlde kökler gerçektir ve büyük olanı $s = \frac{1}{2} \bigl( \omega \mu + \sqrt{\omega^{2} \mu^{2} - 4(\omega - 1)} \bigr)$'dir. Bu kök $\mu$ ile artar ve iki kökün çarpımı $\omega - 1$ olduğundan $s^{2} \ge |\omega - 1|$ olur. Böylece en büyük $|\lambda|$, $\mu = \rho_J$ değerinden gelir.

$\omega^{2} \rho_J^{2} = 4(\omega - 1)$ denkleminin küçük kökü $\omega_{\mathrm{opt}}$'tur. $\omega \ge \omega_{\mathrm{opt}}$ için her $\mu$ değerinde kökler karmaşıktır ya da çifttir, bu yüzden $\rho(G_\omega) = \omega - 1$ olur. $\omega \le \omega_{\mathrm{opt}}$ için yarıçap, $\mu = \rho_J$ ile $s^{2}$'dir ve bu formüldür.

Monotonluk için $f(s) = s^{2} - \omega \rho_J s + \omega - 1$ olsun. O zaman $f(1) = \omega (1 - \rho_J) > 0$ olur ve $f$'nin tepe noktası $\omega \rho_J / 2 < 1$ konumundadır, dolayısıyla büyük kök için $s < 1$ olur. $f(s) = 0$ denklemini $\omega$'ya göre türetin:
$$ s' \, (2s - \omega \rho_J) = \rho_J s - 1 < 0 . $$
$\omega < \omega_{\mathrm{opt}}$ için $2s - \omega \rho_J > 0$ olur, bu yüzden $s' < 0$'dır. $\omega_{\mathrm{opt}}$ noktasında çift kök $s = \omega_{\mathrm{opt}} \rho_J / 2$'dir ve $s^{2} = \omega_{\mathrm{opt}} - 1$ olur.
:::

$\omega \ge 2$ için Kahan sınırı $\rho(G_\omega) \ge |\omega - 1|$ (@prop:itm-kahan-bound), SOR'un yakınsamadığını gösterir. @fig:cit-young-map, ispatın iki durumunu $\rho_J = \cos(\pi/8)$ ve $\omega_{\mathrm{opt}} = 1.446$ olan $7 \times 7$ ızgara için gösteriyor.

::: figure fig:cit-young-map {fig=c3-cit-young-map width=0.85}
$7 \times 7$ ızgaranın 5 noktalı matrisi için $G_\omega$'nın 49 özdeğeri, karmaşık düzlemde birim çemberle birlikte. (a) $\omega_{\mathrm{opt}} = 1.446$ değerinin altındaki $\omega = 1.2$ için karmaşık özdeğerler yarıçapı $\omega - 1 = 0.2$ olan çember üzerindedir ve 13 tanesi gerçektir, en büyüğü 0.778'dedir. (b) $\omega = 1.7$ için 49 özdeğerin hepsi yarıçapı 0.7 olan çember üzerindedir.
:::

@fig:cit-omega içindeki resimde görüldüğü gibi, @thm:cit-best-omega eğrisinin sol yanı diktir ve sağ yanının eğimi 1'dir. $\omega$ için biraz fazla büyük bir kestirim, biraz fazla küçük bir kestirimden daha az zarar verir. Model problem için $\rho_J = \cos \pi h$ olduğundan $\sqrt{1 - \rho_J^{2}} = \sin \pi h$ olur ve şu sonuç çıkar:
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sin \pi h} , \qquad \omega_{\mathrm{opt}} - 1 = \frac{1 - \sin \pi h}{1 + \sin \pi h} \approx 1 - 2\pi h . $$

::: figure fig:cit-omega {fig=c3-cit-omega width=0.8}
$m = 15$, 31 ve 63 için 5 noktalı matrisin $G_\omega$ spektral yarıçapının $\omega$'ya göre grafiği; $\rho_J = \cos \pi h$ ile @thm:cit-best-omega sonucundan. $m = 15$ eğrisi üzerindeki noktalar hesaplanmış özdeğerlerdir. Minimumlar $\omega = 1.67$, 1.82 ve 1.91 noktalarındadır ve $\omega - 1$ doğrusu üzerindedir.
:::

## Program

Bir SOR taraması bilinmeyenleri verilen bir sırayla gezer ve her birini yerinde günceller.

::: algorithm alg:cit-sor (Bir SOR taraması)
1. sıradaki her $i$ indisi için:
2. | $s \leftarrow b_i - \sum_{j \ne i} a_{ij} x_j$
3. | $x_i \leftarrow x_i + \omega (s / a_{ii} - x_i)$
:::

```go file=examples/C3/classical/classical.go region=sor
for _, i := range order {
    s, d := b[i], 0.0
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        if j := A.Col[p]; j == i {
            d = A.Val[p]
        } else {
            s -= A.Val[p] * x[j]
        }
    }
    x[i] += omega * (s/d - x[i])
}
```

$\omega = 1$ ile tarama Gauss-Seidel yöntemidir. Kırmızı-siyah sırada kırmızı bilinmeyenler birbirine bağlı değildir, bu yüzden paralel güncellenebilirler, sonra siyah olanlar güncellenir. @fig:cit-opening içindeki toleransla $31 \times 31$ ızgarada, $\omega_{\mathrm{opt}}$ ile kırmızı-siyah SOR 100 adım, kırmızı-siyah Gauss-Seidel 1449 adım gerektirir; doğal sırada bu sayılar 94 ve 1414'tür. İki sıra da benzer bir $G_J$ ile (aynı özdeğerlerle) tutarlı sıralıdır, bu yüzden hızlar aynıdır.

::: check chk:cit-young
1. Tutarlı sıralı bir matris için $\rho_J = 0.6$ ise $\omega_{\mathrm{opt}}$ ve $\rho(G_{\omega_{\mathrm{opt}}})$ kaçtır?
2. Noktaları rastgele bir sırada olan 5 noktalı matris A özelliği taşır mı? Tutarlı sıralı mıdır?
3. $\rho_J = \cos(\pi/8)$ iken $\omega = 1.9$ için $\rho(G_\omega)$ kaçtır?
:::
