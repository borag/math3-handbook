---
title: "Berlekamp-Welch algoritması"
source: content/D5-coding-theory/08-berlekamp-welch/02-bwd-welch.md
source_hash: "8249637f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda kod, noktaları $\alpha_1, \dots, \alpha_n$ olan $\operatorname{RS}_q[n, k]$'dir ve harfler 1'den $n$'ye kadar numaralanır. Gönderilen kelime $\deg f < k$ olmak üzere $c_i = f(\alpha_i)$, alınan kelime $y$'dir.

Bir $E \ne 0$ polinomunun bütün yanlış noktalarda sıfır olduğunu varsayın. O zaman her $i$ için $y_i E(\alpha_i) = f(\alpha_i) E(\alpha_i)$'dir: doğru bir noktada $y_i = f(\alpha_i)$'dir, yanlış bir noktada ise iki taraf da 0'dır. $fE$ çarpımı bilinmeyen katsayılara göre ikinci derecedendir. Ona yeni bir ad, $N$ adını verir ve onun bir çarpım olduğunu unuturuz. O zaman denklemler doğrusaldır.

Bu denklemleri çözen algoritmaya **Berlekamp-Welch algoritması** (Berlekamp-Welch algorithm) denir. Algoritma, $\mathbb{F}_q$ üzerinde şu koşulları sağlayan $E$ ve $N$ polinomlarını arar:
$$ N(\alpha_i) = y_i E(\alpha_i) \quad (1 \le i \le n), \qquad E \text{ monik, derecesi: } t, \quad \deg N < t + k . $$ {#eq:bwd-welch}
Bunlar, $N$'nin $t + k$ katsayısı ve $E$'nin baş katsayısı dışındaki $t$ katsayısı için $n$ doğrusal denklemdir. $2t + k \le n$ olduğundan denklemlerin sayısı en az bilinmeyenlerin sayısı kadardır.

::: proposition prop:bwd-welch-solvable (Bir çözüm vardır)
$w \le t$ ise @eq:bwd-welch sisteminin bir çözümü vardır.
:::

::: proof
$I$, $w$ yanlış konumun kümesi olsun. $E = x^{t-w} \prod_{i \in I} (x - \alpha_i)$ ve $N = fE$ alın. O zaman $E$ moniktir, derecesi $t$'dir ve $\deg N < k + t$'dir. Denklemler yukarıdaki gibi sağlanır.
:::

::: lean prop:bwd-welch-solvable
:::

::: theorem thm:bwd-welch (Berlekamp ve Welch)
$1 \le k \le n$ ve $t = \lfloor (n - k)/2 \rfloor$ olsun. $\deg f < k$ olsun ve en çok $t$ tane $i$ indisi için $y_i \ne f(\alpha_i)$ olduğunu varsayın. O zaman @eq:bwd-welch sisteminin her $(E, N)$ çözümü için $N = fE$'dir. Demek ki $f = N/E$'dir.
:::

::: proof
$P = N - fE$ olsun. Derecesi $t + k$'den küçüktür. $n - w$ doğru noktanın her birinde $P(\alpha_i) = y_i E(\alpha_i) - f(\alpha_i) E(\alpha_i) = 0$'dır. $2t \le n - k$ olduğu için $n - w \ge n - t \ge t + k$'dir. Demek ki $P$'nin, derecesinin izin verdiğinden çok kökü vardır ve @thm:pring-roots gereğince $P = 0$'dır.
:::

::: lean thm:bwd-welch
:::

::: proposition prop:bwd-welch-locator (E'nin sıfırları)
$w \le t$ olsun ve $I$ yanlış konumların kümesi olsun. @eq:bwd-welch sisteminin çözümleri, aşağıdaki koşulu sağlayan $(E, fE)$ ikilileridir:
$$ E = E_1 \prod_{i \in I} (x - \alpha_i) , \qquad E_1 \text{ monik, derecesi: } t - w . $$
Demek ki $E$ her yanlış noktada sıfırdır ve $q^{t-w}$ çözüm vardır.
:::

::: proof
$(E, N)$ bir çözüm olsun. Yanlış bir noktada, $y_i \ne f(\alpha_i)$ olmak üzere, $y_i E(\alpha_i) = N(\alpha_i) = f(\alpha_i) E(\alpha_i)$'dir, dolayısıyla $E(\alpha_i) = 0$'dır. Demek ki $E$ çarpımla bölünebilir (@thm:pring-roots) ve bölme sonucu, derecesi $t - w$ olan monik bir polinomdur. Tersine, böyle her $E$, @prop:bwd-welch-solvable ispatındaki gibi bir çözüm verir.
:::

::: lean prop:bwd-welch-locator
:::

$w = t$ için tek bir çözüm vardır ve $E$'nin sıfırları yanlış noktalardır (@fig:bwd-welch). $w < t$ için $E_1$ çarpanı keyfîdir, dolayısıyla $E$'nin bir sıfırı bir hatanın varlığını ispatlamaz.

::: figure fig:bwd-welch {fig=d5-bwd-welch width=0.95}
$f = x^2 + 5x + 3$ ile @fig:bwd-opening içindeki kelime. $E = (x - 1)(x - 4)(x - 6)$ polinomu yanlış noktalarda (gölgeli) 0'dır. Orada $f$ ile $y$ farklıdır, ama $yE$ ve $fE$ çarpımları her yerde uyuşur.
:::

::: algorithm alg:bwd-welch (Berlekamp ve Welch)
1. girdi: birbirinden farklı $\alpha_1, \dots, \alpha_n$ noktaları, bir $k \ge 1$ boyutu ve bir $y$ kelimesi
2. $t \leftarrow \lfloor (n - k)/2 \rfloor$
3. @eq:bwd-welch sistemini Gauss yok etme yöntemiyle çözün; çözüm yoksa başarısızlık bildirin
4. $N$'yi $E$'ye bölün; kalan 0 değilse ya da $\deg(N/E) \ge k$ ise başarısızlık bildirin
5. $c \leftarrow$ $N/E$'nin değerleri; $d(y, c) > t$ ise başarısızlık bildirin
6. çıktı: $N/E$ ve $c$
:::

::: lean alg:bwd-welch
:::

3, 4 ve 5. adımlardaki testler $w > t$ olduğunda önemlidir. O zaman sistemin çözümü olmayabilir, $E$, $N$'yi bölmeyebilir ya da $N/E$ başka bir kod kelimesine ait olabilir. Testlerle birlikte algoritma sınırlı uzaklıkla çözen bir çözücüdür: bir kod kelimesinin $y$'ye uzaklığı en çok $t$ ise teorem ona uygulanır. Sistemin herhangi bir çözümü yeter.

$n$ denklem için Gauss yok etme yöntemi $\mathbb{F}_q$'da $O(n^3)$ işlem alır. Yöntem herhangi noktalar için işler ve devirli bir yapı gerektirmez.

::: example ex:bwd-welch (Yedi elemanlı cisim üzerinde iki hata)
Noktaları $1, 3, 2, 6, 4, 5$ olan $\operatorname{RS}_7[6, 2]$'yi alın. Bunlar $3^0, \dots, 3^5$ kuvvetleridir ve $t = 2$'dir. $f = x + 2$ iletisinin kod kelimesi $(3, 5, 4, 1, 6, 0)$'dır. $y = (3, 6, 4, 1, 2, 0)$ alırız. $E = x^2 + E_1 x + E_0$ ve $N = N_3 x^3 + N_2 x^2 + N_1 x + N_0$ yazın. 1 noktası $N_0 + N_1 + N_2 + N_3 = 3(E_0 + E_1 + 1)$ denklemini verir. Altı denklemin çözümü $E = x^2 + 5$ ve $N = x^3 + 2x^2 + 5x + 3$'tür. Burada $E = (x - 3)(x - 4)$'tür, dolayısıyla ikinci ve beşinci harfler yanlıştır. Bölme $N = (x + 2)E$ verir.
:::

::: check chk:bwd-welch
1. @ex:bwd-welch örneğinde $y$ kod kelimesinin kendisi olsaydı sistemin kaç çözümü olurdu?
2. $t = 0$ için $E$ ve $N$ nedir?
3. @thm:bwd-welch ispatı, noktaların birbirinden farklı olduğunu nerede kullanır?
:::
