---
title: Anormal eğriler
source: content/C9-cryptography/07-elliptic-curves/04-eccp-anomalous.md
source_hash: "9bdda240"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hasse sınırı (@thm:ecff-hasse) gereğince $\mathbb{F}_p$ üzerindeki bir eğrinin, $|t| \le 2\sqrt{p}$ olmak üzere, $p + 1 - t$ noktası vardır. Asal mertebeli bir grup kriptografi için ideal görünür ve $t = 1$ ile $p$ mertebesinin kendisi, bu aralıktaki asallardan biridir. $\mathbb{F}_p$ üzerinde tam $p$ noktası olan bir eliptik eğriye **anormal eğri** (anomalous curve) denir. Üçüncü örnek eğri olan $\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 + 5x + 33$ böyle bir eğridir. Böyle bir eğride @thm:eccr-rho-bound ile verilen rho yöntemi yine yaklaşık $\sqrt{p}$ adım gerektirir, ama başka bir yöntem yalnızca $O(\log p)$ işlem gerektirir. Bu kısım bunu ispatlar.

Düşünce, $\mathbb{F}_p$'den çıkmaktır. İki noktayı $\mathbb{Q}$ üzerindeki bir eğriye yükseltin ve $p$ ile çarpın. Çarpımlar indirgemenin çekirdeğindedir ve orada T4, Bölüm 3, grup işlemini $p$'nin bir kuvveti modülünde toplamaya dönüştüren bir $t$ koordinatı verir. Bu koordinatta ayrık logaritma bir bölmedir.

## Yükseltme

Bir $p > 3$ asalını ve $\mathbb{F}_p$ üzerinde $\# \tilde{E}(\mathbb{F}_p) = p$ olan bir $\tilde{E} : y^2 = x^3 + ax + b$ eliptik eğrisini sabit tutalım. $\tilde{P} \ne O$ ve $0 \le k < p$ ile $\tilde{Q} = k\tilde{P}$ olsun. $\tilde{Q}$, $O$ ya da $\pm \tilde{P}$ ise $k$, $0$, $1$ ya da $p - 1$'dir. Aksi hâlde iki noktanın birinci koordinatları farklıdır. Kalanları $\tilde{P}$'nin koordinatları olan $x_1, y_1$ tam sayılarını ve $\tilde{Q}$ için $x_2, y_2$ tam sayılarını seçin; o zaman $u = x_1 - x_2$, $p$ ile aralarında asaldır. $\mathbb{Q}$ üzerinde
$$ E : y^2 = x^3 + Ax + B , \qquad A = \frac{(y_1^2 - x_1^3) - (y_2^2 - x_2^3)}{x_1 - x_2} , \quad B = y_1^2 - x_1^3 - Ax_1 , $$ {#eq:eccp-lift}
eğrisi, $P = (x_1, y_1)$ ve $Q = (x_2, y_2)$'den geçen bu biçimdeki tek eğridir. $A$ ve $B$'nin paydaları $u$'yu böler, bu yüzden $p$ ile aralarında asaldır ve $A, B$'nin indirgenmişleri $a, b$'dir. $\tilde{x}_1 \ne \tilde{x}_2$ olduğundan $A$ ve $B$ için iki doğrusal denklemin $p$ modülündeki tek çözümü $(a, b)$'dir.

T4 tam sayı katsayılarla çalışır. $(x, y) \mapsto (u^2 x, u^3 y)$ değişimi, tam sayı katsayılı $y^2 = x^3 + u^4 A x + u^6 B$ eğrisini verir ve grubu izomorf olarak taşır. $v_p(x)$ ve $v_p(y)$'yi değiştirmez ve $t = x/y$'yi, tersinir olan $u$'ya böler. Bu yüzden T4'ün kullandığımız sonuçları $E$ için de geçerlidir ve onları doğrudan $E$'ye uygularız. Burada rasyonel sayıların $p^j$ modülünde bir denkliği, farkın $p$-adik değerlemesinin en az $j$ olması demektir.

T4'ten üç olgu gerekir. İndirgemenin çekirdeği $E(p)$, $E(\mathbb{Q})$'nun $v_p(x) < 0$ olan $(x, y)$ noktalarının $O$ ile birlikte oluşturduğu kümedir. @thm:tors-reduction-injective gereğince indirgeme, çekirdeği $E(p)$ olan bir $E(\mathbb{Q}) \to \tilde{E}(\mathbb{F}_p)$ homomorfizmasıdır; $p$, $2(4a^3 + 27b^2)$'yi bölmediği için bu teorem uygulanır. @lem:tors-denominators gereğince $E(p)$'nin bir noktasında, bir $j \ge 1$ için $v_p(x) = -2j$ ve $v_p(y) = -3j$ olur; bu yüzden $t = x/y$ için $v_p(t) = j$'dir. Nokta, ancak ve ancak $j \ge 2$, yani $v_p(t) \ge 2$ ise daha küçük $E(p^2)$ grubundadır. @thm:tors-filtration gereğince $S_1, S_2 \in E(p)$ için $t(S_1 + S_2) \equiv t(S_1) + t(S_2) \pmod{p^5}$ olur. Tümevarım ve $t(-S) = -t(S)$, her $j$ tam sayısı için $t(jS) \equiv j\,t(S) \pmod{p^5}$ verir.

::: theorem thm:eccp-anomalous (Anormal bir eğride logaritma)
$p > 3$, $\tilde{E}$, $\tilde{P}$, $\tilde{Q} = k\tilde{P}$ ve $E$ üzerindeki $P, Q$ yükseltmeleri yukarıdaki gibi olsun.

1. $pP$ ve $pQ$ noktaları $E(p)$ içindedir ve $t(pQ) \equiv k\, t(pP) \pmod{p^2}$ olur.
2. $pP \notin E(p^2)$ ise $t(pP)/p$, $p$ ile aralarında asaldır ve $k \equiv \dfrac{t(pQ)/p}{t(pP)/p} \pmod p$ olur.
3. $S = (p - 1)P$ olsun. O zaman $t(pP) \equiv (x_S - x_1)/(y_1 - y_S) \pmod{p^2}$ olur. $p^2$ modülünde $S$ noktası, dolayısıyla $p^2$ modülünde $t(pP)$, $p^2$ modülünde $O(\log p)$ toplama, çarpma ve ters almayla hesaplanabilir. Aynısı $Q$ için de geçerlidir.
:::

::: proof
Madde 1. $P$ noktasının indirgenmişi $\tilde{P}$'dir ve $\tilde{E}(\mathbb{F}_p)$ grubunun mertebesi $p$ olduğundan $p\tilde{P} = O$ olur. Bu yüzden $pP$'nin indirgenmişi $O$'dur ve $pP$, $E(p)$ içindedir. Aynısı $pQ$ için de geçerlidir. $R = Q - kP$ noktasının indirgenmişi $\tilde{Q} - k\tilde{P} = O$'dur, bu yüzden $R \in E(p)$ ve $v_p(t(R)) \ge 1$ olur. O zaman $t(pR) \equiv p\, t(R) \pmod{p^5}$, $v_p(t(pR)) \ge 2$ verir. Şimdi $pQ = k(pP) + pR$, $E(p)$ içinde bir toplamdır, bu yüzden
$$ t(pQ) \equiv k\, t(pP) + t(pR) \equiv k\, t(pP) \pmod{p^2} . $$

Madde 2. $pP \in E(p) \setminus E(p^2)$ ise $v_p(t(pP)) = 1$ olur, bu yüzden $t(pP)/p$'nin değerlemesi 0'dır. Madde 1'deki denkliği $p$'ye bölün; $p$ modülünde bir denklik olur ve onu, tersinir olan $t(pP)/p$'ye böleriz.

Madde 3. $S$'yi $P$'den ikiye katla ve topla yöntemiyle (@alg:eccr-double-add) hesaplayın. Her adım, $1 \le j < p$ olan bir $jP$ noktasını ikiye katlar ya da $2 \le j \le p - 2$ olan $jP$'ye $P$'yi ekler. $j\tilde{P}$ indirgenmişleri $O$ değildir ve ikinci durumda $j\tilde{P} \ne \pm \tilde{P}$ olur. Ayrıca $\tilde{E}(\mathbb{F}_p)$'nin mertebesi tek sayıdır, bu yüzden hiçbir noktasında $\tilde{y} = 0$ olmaz. Demek ki @prop:glaw-formulas önermesinin formüllerindeki her $x_2 - x_1$ ya da $2y_1$ paydası $p$ ile aralarında asaldır. O zaman $p^2$ modülünde hesaplanan formüller, rasyonel koordinatların $p^2$ modülündeki kalanlarını verir. @prop:eccr-double-add-cost gereğince en çok $2\log_2 p$ adım vardır.

Formül için $pP = S + P = (x_3, y_3)$ olsun. $pP = O$ ise $x_S = x_1$ olur ve iki taraf da 0'dır. Aksi hâlde $\tilde{S} = -\tilde{P}$'dir, bu yüzden $x_S \equiv x_1$ ve $y_1 - y_S \equiv 2y_1 \not\equiv 0 \pmod p$ olur. $S$ ve $P$'den geçen kirişin eğimi $\lambda$ için $\mu = 1/\lambda = (x_1 - x_S)/(y_1 - y_S)$ ve $v_p(\mu) \ge 1$ olur. @eq:glaw-short-add gereğince $x_3 = \lambda^2 - x_1 - x_S$ ve $y_3 = \lambda(x_1 - x_3) - y_1$'dir. İkisini de $\mu^3$ ile çarpın:
$$ \mu^3 x_3 = \mu \bigl( 1 - (x_1 + x_S)\mu^2 \bigr) , \qquad \mu^3 y_3 = -1 + (2x_1 + x_S)\mu^2 - y_1 \mu^3 . $$
İkincinin sağ tarafı $\equiv -1 \pmod{p^2}$, birincininki $\equiv \mu \pmod{p^3}$ olur. Demek ki $t(pP) = x_3/y_3 \equiv -\mu \pmod{p^3}$'tür; formül budur.
:::

@fig:eccp-lift ispatın yolunu gösterir. Madde 3'te $p^2$'yi gerektiren adım $x_S - x_1$ çıkarmasıdır: $p$ modülünde 0'dır ve bilgiyi yalnızca $p$ tabanındaki sonraki basamağı taşır.

::: figure fig:eccp-lift {fig=c9-eccp-lift width=0.85}
$\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 + 5x + 33$ eğrisine yükseltme saldırısı. $\tilde{P}$ ve $\tilde{Q} = 700\tilde{P}$ noktaları, $\mathbb{Q}$ üzerindeki bir eğride $P$ ve $Q$'ya yükseltilir. İndirgeme, yükseltilmiş eğriyi $\mathbb{F}_{1019}$ üzerindeki eğrinin üzerine götürür; çekirdeği $E(p)$'dir. $p$ ile çarpma, $P$ ve $Q$'yu $t/p$'nin $p$ modülünde okunduğu $E(p)$ içine taşır. $p(Q - 700P)$ noktası daha derinde, $E(p^2)$ içindedir ve $t(pQ) \equiv 700\, t(pP)$ olmasının nedeni budur.
:::

## Saldırı

::: algorithm alg:eccp-smart (Anormal bir eğride logaritma)
Girdi: bir $p > 3$ asalı, $\mathbb{F}_p$ üzerinde $p$ noktalı bir $\tilde{E} : y^2 = x^3 + ax + b$ eğrisi, $\tilde{P} \ne O$ ve $\tilde{Q} = k\tilde{P}$.

1. $\tilde{Q} = O$, $\tilde{P}$ ya da $-\tilde{P}$ ise sırasıyla $0$, $1$ ya da $p - 1$ döndürün.
2. $p^2$ modülünde, indirgenmişleri $\tilde{P}$ ve $\tilde{Q}$'nun koordinatları olan rastgele $x_1, y_1, x_2, y_2$ tam sayıları seçin.
3. @eq:eccp-lift ile $A$ ve $B$'yi $p^2$ modülünde hesaplayın.
4. $p^2$ modülündeki $y^2 = x^3 + Ax + B$ üzerinde $S = (p - 1)(x_1, y_1)$ ve $T = (p - 1)(x_2, y_2)$ noktalarını hesaplayın.
5. $\psi_P = \frac{x_S - x_1}{p} \cdot \frac{1}{y_1 - y_S} \bmod p$ ve $\psi_Q = \frac{x_T - x_2}{p} \cdot \frac{1}{y_2 - y_T} \bmod p$ koyun.
6. $\psi_P = 0$ ise adım 2'ye dönün. Aksi hâlde $k = \psi_Q / \psi_P \bmod p$ döndürün.
:::

@thm:eccp-anomalous gereğince $\psi_P \ne 0$ olduğu her durumda cevap doğrudur ve bir geçiş $p^2$ modülünde $O(\log p)$ işleme mal olur. $pP \in E(p^2)$ olduğunda geçiş başarısız olur. Bu, yükseltme üzerinde $p$ modülünde tek bir koşuldur ve yaklaşık $p$ yükseltmeden birinde sağlanması beklenir. Örnek eğri ve $\tilde{P} = (2, 207)$ için bir program $10^6$ rastgele yükseltme denedi: bunların 975'i başarısız oldu, bu $10^6/1019 \approx 981$'e yakındır ve hiçbiri yanlış bir $k$ vermedi. Demek ki adım 6 neredeyse hiç tekrarlamaz ve beklenen maliyet $p^2$ modülünde $O(\log p)$ işlemdir. Bu, rho'nun $\sqrt{p}$ adımından üstel olarak daha hızlıdır.

```go file=examples/C9/curves/smart.go region=smart
// Smart finds k with Q = kP on a curve E over F_p with exactly p points,
// for P != O. It lifts P and Q to a curve modulo p^2 through both lifts,
// multiplies them by p - 1 there, and reads t(pP)/p and t(pQ)/p modulo p.
// It returns the number of lifts that it tried, since a lift fails when
// t(pP) is divisible by p^2.
func Smart(E Curve, P, Q Point, rng *rand.Rand) (k int64, tries int) {
    p := E.M
    switch {
    case Q.Inf:
        return 0, 0
    case Q == P:
        return 1, 0
    case Q == E.Neg(P):
        return p - 1, 0
    }
    m := p * p
    for {
        tries++
        x1, y1 := P.X+p*rng.Int63n(p), P.Y+p*rng.Int63n(p)
        x2, y2 := Q.X+p*rng.Int63n(p), Q.Y+p*rng.Int63n(p)
        // The curve y^2 = x^3 + Ax + B modulo p^2 through both lifts.
        c1 := Mod(y1*y1-x1*x1%m*x1, m)
        c2 := Mod(y2*y2-x2*x2%m*x2, m)
        A := Mod(c1-c2, m) * Inv(x1-x2, m) % m
        L := Curve{A: A, B: Mod(c1-A*x1, m), M: m}
        psiP, ok1 := psi(L, Point{X: x1, Y: y1}, p)
        psiQ, ok2 := psi(L, Point{X: x2, Y: y2}, p)
        if !ok1 || !ok2 || psiP == 0 {
            continue // this lift fails: take another one
        }
        return psiQ * Inv(psiP, p) % p, tries
    }
}

// psi is t(pR)/p modulo p for a lift R, where pR = (p-1)R + R and
// t(pR) = (x(S) - x(R)) / (y(R) - y(S)) modulo p^2 with S = (p-1)R.
func psi(L Curve, R Point, p int64) (int64, bool) {
    S, ok := L.Mul(p-1, R)
    if !ok || S.Inf {
        return 0, false
    }
    num := Mod(S.X-R.X, L.M) // divisible by p
    return (num / p) * Inv(R.Y-S.Y, p) % p, true
}
```

::: example ex:eccp-anomalous (Anormal eğride bir logaritma)
$\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 + 5x + 33$ eğrisinde $\tilde{P} = (2, 207)$ ve $\tilde{Q} = (505, 839)$ alın. İkisini de aynı tam sayılarla yükseltin. O zaman @eq:eccp-lift, $1019^2 = 1\,038\,361$ modülünde şunları verir:
$$ A \equiv 63183 , \qquad B \equiv 954836 , $$
gerçekten $63\,183 \equiv 5$ ve $954\,836 \equiv 33 \pmod{1019}$ olur. Program, $p^2$ modülündeki bu eğri üzerinde $S = 1018P \equiv (920\,159, 962\,748)$ ve $T = 1018Q \equiv (349\,003, 283\,462)$ bulur. Şimdi $x_S - x_1 = 920\,157 = 903 \cdot 1019$ ve $y_1 - y_S \equiv 414 \pmod{1019}$ olur, bu yüzden $\mathbb{F}_{1019}$ içinde $\psi_P = 903/414 = 364$'tür. Aynı şekilde $x_T - x_2 = 348\,498 = 342 \cdot 1019$ ve $y_2 - y_T \equiv 659$ olur, bu yüzden $\psi_Q = 342/659 = 50$'dir. Cevap şudur:
$$ k = 50/364 = 700 \quad \text{cisim: } \mathbb{F}_{1019} , $$
gerçekten $364 \cdot 700 = 254\,800 = 250 \cdot 1019 + 50$'dir. Bütün katlar üzerinde bir arama $700\tilde{P} = \tilde{Q}$ olduğunu doğrular.
:::

Saldırıyı Semaev [@semaev1998] ve Smart [@smart1999] birbirinden bağımsız olarak buldu. Yükseltmeyi kullanan Smart'ın biçimini izliyoruz. Eğri seçimi için çıkan ders, standartlarda bir kuraldır: $\mathbb{F}_q$ üzerindeki bir eğrinin nokta sayısı tam $q$ olmamalıdır. SP 800-186 bunu ölçütleri arasında, “toplamsal aktarımlar kullanan saldırılardan kaçınmak için” diye belirtir [@sp800186, Ek C.1]. Aktarım sözcüğü yerindedir: $\psi$, noktalar grubundan $\mathbb{F}_p$'nin toplamsal grubu üzerine bir homomorfizmadır ve orada logaritmalar bölmelerdir. @sec:eccp-mov, çarpımsal bir gruba giden ikinci bir aktarımla karşılaşır.

::: check chk:eccp-anomalous
1. $p + 1 - t$ içinde $t$'nin hangi değerleri anormal bir eğri verir ve neden en çok bir tane vardır?
2. @thm:eccp-anomalous teoreminin 3. maddesinde, $(p - 1)P$'nin $p^2$ modülündeki hesabı neden $p$ ile bölünen bir paydayla karşılaşamaz da $pP$'ye geçen adım karşılaşır?
3. $pP \in E(p^2)$ olan bir yükseltme başarısız olur. O zaman algoritma $\psi_P$ ve $\psi_Q$ için ne hesaplar?
:::
