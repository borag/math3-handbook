---
title: Schur teoremi
source: content/D1-discrete-mathematics/14-ramsey/05-schur.md
source_hash: "072a493d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ramsey teorisi yalnızca çizgelerle ilgili değildir. 1916'da I. Schur, $x^m + y^m = z^m$ denklemini bir $p$ asalı modülünde inceledi [@schur1916]. Bu çalışma sırasında pozitif tam sayılarda $x + y = z$ denklemi hakkında bir önerme ispatladı. O zaman Ramsey teoremi bilinmiyordu ama bugün bu teorem kısa bir ispat verir.

## Toplamsız kümeler

::: definition def:sum-free (Toplamsız küme)
Pozitif tam sayılardan oluşan bir $A$ kümesinde $x + y \in A$ olacak biçimde hiçbir $x, y \in A$ yoksa $A$ kümesine **toplamsız küme** (sum-free set) denir. Burada $x = y$ olabilir: toplamsız bir küme hiçbir zaman hem $x$'i hem de $2x$'i içermez.
:::

::: lean def:sum-free
:::

Tek sayılar toplamsız bir küme oluşturur, çünkü iki tek sayının toplamı çifttir. $\{n + 1, \dots, 2n\}$ kümesi toplamsızdır, çünkü elemanlarından ikisinin toplamı en az $2n + 2$'dir. $\{1, 2, 3\}$ kümesi toplamsız değildir, çünkü $1 + 2 = 3$. $\{2, 4\}$ kümesi de toplamsız değildir, çünkü $2 + 2 = 4$.

$1, \dots, N$ tam sayılarını $r$ renkle boyayın. O zaman ancak ve ancak hiçbir $x$, $y$ ve $x + y$ aynı renkte değilse her renk sınıfı toplamsızdır. $\{1, \dots, N\}$ kümesini $r$ toplamsız kümeye ayırabilir misiniz? $r = 2$ için $\{1, 4\}$ ve $\{2, 3\}$ ayrımı $N = 4$ için işe yarar. $N = 5$ için iki toplamsız kümeye hiçbir ayrım yoktur (@chk:ram-schur). Schur teoremi, her $r$ için $N$ yeterince büyük olduğunda cevabın hayır olduğunu söyler.

## Teorem

::: theorem thm:schur (Schur teoremi)
$r \ge 1$ ve $N = R_r(3) - 1$ olsun. O zaman $\{1, \dots, N\}$ kümesinin $r$ renkli her boyaması için, $x$, $y$ ve $x + y$ aynı renkte olacak biçimde $x, y \in \{1, \dots, N\}$ vardır.
:::

::: proof
$c$, $\{1, \dots, N\}$ kümesinin $r$ renkli bir boyaması olsun. $1, \dots, N + 1$ köşelerinden oluşan $N + 1$ köşeli tam çizgeyi alın. $\{i, j\}$ ayrıtına $c(|i - j|)$ rengini verin. $|i - j|$ değeri 1 ile $N$ arasında kaldığı için bu, $K_{N+1}$ çizgesinin ayrıtlarının $r$ renkle bir boyamasıdır. $N + 1 = R_r(3)$ olduğundan tek renkli bir $\{i, j, k\}$ üçgeni vardır; $i < j < k$ olsun. $x = j - i$, $y = k - j$ ve $z = k - i$ alın. O zaman $x + y = z$ olur ve $x$, $y$, $z$ değerlerinin $c$ altındaki renkleri sırasıyla $\{i, j\}$, $\{j, k\}$ ve $\{i, k\}$ ayrıtlarının renkleridir. Bu üç ayrıt aynı renkte olduğundan $c(x) = c(y) = c(z)$ olur.
:::

::: lean thm:schur
:::

İspat, sayıların bir boyamasını farklar yoluyla ayrıtların bir boyamasına çevirir. Tek renkli bir üçgen üç fark verir ve üç sayının farkları her zaman $x + y = z$ eşitliğini sağlar.

Toplamsız kümeler diliyle: $N \ge R_r(3) - 1$ olduğunda $\{1, \dots, N\}$ kümesi $r$ toplamsız kümeye ayrılamaz. $r = 2$ ile bu, $N = R(3, 3) - 1 = 5$ değerini verir ve bu kesin cevaptır. $r = 3$ ile @prop:ram-r333 sayesinde $N = 16$ elde edilir.

## Ne kadar ileri gidebilirsiniz?

$S(r)$, $\{1, \dots, N\}$ kümesinin $r$ toplamsız kümeye ayrılabildiği en büyük $N$ olsun. @thm:schur sayesinde $S(r) \le R_r(3) - 2$ olur. İlk değerler $S(1) = 1$, $S(2) = 4$ ve $S(3) = 13$'tür. @fig:schur-coloring, $\{1, \dots, 13\}$ kümesinin üç toplamsız kümeye bir ayrımını gösteriyor. $\{1, \dots, 14\}$ kümesinin böyle bir ayrımı yoktur.

::: figure fig:schur-coloring {fig=d1-schur-coloring width=0.95}
$1, \dots, 13$ sayıları üç renkte, her sınıf toplamsız: $\{1, 4, 10, 13\}$, $\{2, 3, 11, 12\}$ ve $\{5, 6, 7, 8, 9\}$. Her yay, bir sınıfın toplamı 14 olan iki sayısını birleştirir. Bu yüzden 14 sayısı üç sınıfın hiçbirine katılamaz.
:::

::: example ex:ram-schur-check (Üç sınıfı kontrol etmek)
$\{5, 6, 7, 8, 9\}$ sınıfında her toplam en az 10'dur, bu yüzden sınıf toplamsızdır. $\{1, 4, 10, 13\}$ sınıfında iki elemanın farkları $3$, $9$, $12$, $6$, $9$ ve $3$'tür; elemanların iki katları $2$, $8$, $20$ ve $26$'dır. Bunların hiçbiri sınıfın içinde değildir, bu yüzden sınıftaki hiçbir $x + y$ toplamı sınıfın başka bir elemanına eşit değildir. $\{2, 3, 11, 12\}$ sınıfının farkları $1$, $9$, $10$, $8$, $9$, $1$'dir ve iki katları $4$, $6$, $22$, $24$'tür; yine hiçbiri sınıfın içinde değildir.
:::

Sonraki değerler $S(4) = 44$ ve $S(5) = 160$'tır. $S(4)$ değerini L. D. Baumert 1965'te bir bilgisayarla buldu. M. Heule, $S(5) = 160$ değerini 2017'de bir SAT çözücüyle, 14 yıllık işlemci süresi tutan bir hesaplamayla ispatladı [@heule2018]. $S(6)$ değeri bilinmiyor.

Schur teoremini denkliklerde kullandı. Her $m$ için ve yeterince büyük her $p$ asalı için, $x^m + y^m \equiv z^m \pmod p$ denkliğinin, $x$, $y$, $z$ sayıları $p$ ile bölünmeyecek biçimde bir çözümü olduğunu ispatladı. Böylece Fermat denklemi $x^m + y^m = z^m$, tek bir asal modülünde çalışarak dışlanamaz.

::: check chk:ram-schur
1. $\{1, \dots, 5\}$ kümesinin iki toplamsız kümeye ayrılamayacağını gösterin. (1'in sınıfı ve 2'nin sınıfıyla başlayın.)
2. $\{1, 4, 10, 13\}$ kümesinin toplamsız olduğunu doğrulamak için Go fonksiyonu `Schur`'u ya da elle bir kontrol kullanın.
3. $x \equiv 1 \pmod 3$ olan $x$ sayılarının kümesinin toplamsız olduğunu gösterin.
:::
