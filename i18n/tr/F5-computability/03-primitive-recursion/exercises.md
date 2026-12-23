---
title: Alıştırmalar
source: content/F5-computability/03-primitive-recursion/exercises.md
source_hash: "c85b1460"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:prec-pred {level=1}
1. $\operatorname{pred}$ fonksiyonunun başlangıç fonksiyonlarından yalnızca bileşkeyle elde edilemeyeceğini gösterin. (@sec:prec-initial içinde bu tür bileşkeler hakkında söylenenleri kullanın.)
2. $\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$ terimini $3$ noktasında özyinelemeyi açarak hesaplayın ve @alg:prec-eval anlamında çağrıları sayın.
:::

::: exercise exr:prec-ackermann-hand {level=1}
@eq:prec-ackermann denklemlerinden $A(1, 3)$ ve $A(2, 2)$ değerlerini hesaplayın, her denklem kullanımını yazın. Sonuçları $A(1, n) = n + 2$ ve $A(2, n) = 2n + 3$ ile kontrol edin.
:::

::: exercise exr:prec-loop-monus {level=1}
$\operatorname{sg}(x)$ için derinliği $1$ olan ve $x \mathbin{\dot -} y$ için derinliği $2$ olan LOOP programları yazın. İkincisini $5, 2$ ve $2, 5$ girdileriyle çalıştırın.
:::

::: exercise exr:prec-divides {level=2}
$x \mid y$ (“$x$, $y$'yi böler”) yükleminin ilkel özyinelemeli olduğunu iki yolla gösterin: sınırlı varlıksal niceleyiciyle ve $\operatorname{rem}$ ile. $0 \mid y$ ifadesinin ancak ve ancak $y = 0$ ise doğru olduğu $x = 0$ durumuna dikkat edin ve iki yolun orada aynı sonucu verdiğini kontrol edin.
:::

::: exercise exr:prec-prime-bound {level=2}
1. $p_{n + 1} \le p_0 p_1 \cdots p_n + 1$ olduğunu ispatlayın ve $p_n \le 2^{2^n}$ sonucunu çıkarın.
2. 1\. maddeyi kullanarak $p_n$'yi, @prop:prec-nth-prime içindeki özyineleme olmadan tek bir sınırlı minimizasyonla tanımlayın. (İpucu: $p_n$, altında tam $n$ tane asal bulunan asaldır.)
:::

::: exercise exr:prec-row-three {level=2}
Her $n$ için $A(3, n) = 2^{n + 3} - 3$ olduğunu ispatlayın.
:::

::: exercise exr:prec-ackermann-rows {level=2}
$2 \uparrow\uparrow k$, $k$ tane ikiden oluşan kule olsun: $2 \uparrow\uparrow 1 = 2$ ve $2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$.

1. $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$ olduğunu ispatlayın.
2. $A(4, 2)$ kaç ondalık basamaklıdır?
:::

::: exercise exr:prec-fibonacci {level=2}
Fibonacci sayılarını değerler geçmişi özyinelemesiyle tanımlayın: @eq:prec-course-of-values içindeki $g$ adımını verin ve $\overline{F}(4)$ değerini bir liste olarak hesaplayın. @sec:prec-course-of-values içindeki $a, b$ ikilisiyle karşılaştırın: iki tanımdan hangisi bir adımdan ötekine daha çok bilgi taşır?
:::

::: exercise exr:prec-rows-pr {level=2}
1. Her sabit $m$ için $n \mapsto A(m, n)$ satırının ilkel özyinelemeli olduğunu, @eq:prec-ackermann-iterate ile $m$ üzerinden tümevarımla ispatlayın.
2. İspat her satır için bir $t_m$ terimi verir. Bu neden $A$'nın ilkel özyinelemeli olduğunu göstermez?
:::

::: exercise exr:prec-ackermann-steps {level=2}
$N(m, n)$, @sec:prec-ackermann içindeki özyinelemeyle @alg:prec-ackermann algoritmasının adım sayısı olsun. $N(1, n) = 2n + 2$ ve $N(2, n) = 2n^2 + 7n + 5$ olduğunu ispatlayın ve ikincisini oradaki tabloyla kontrol edin.
:::

::: exercise exr:prec-diagonal-max {level=2}
$f_0, f_1, \dots$, @thm:prec-diagonal içindeki liste ve $D(x) = \max_{e \le x} f_e(x) + 1$ olsun.

1. $D$'nin tam ve hesaplanabilir olduğunu ve her tek değişkenli ilkel özyinelemeli $f$ için, her $x \ge e$ değerinde $D(x) > f(x)$ olacak şekilde bir $e$ bulunduğunu gösterin.
2. $D$'nin ilkel özyinelemeli olmadığı sonucunu çıkarın. Bu bölümdeki iki ispattan hangisine, büyümeyle olana mı köşegen yöntemiyle olana mı, bu akıl yürütme benziyor?
:::

::: exercise exr:prec-loop-depth-one {level=3}
Derinliği en çok $1$ olan her LOOP programı $P$ için, $P$'nin hesapladığı $f$ fonksiyonunun her $x$ için $f(x) \le c\,(\max x + 1)$ eşitsizliğini sağladığı bir $c$ sabiti bulunduğunu ispatlayın. (Çalışma boyunca her yazmacın böyle bir sınırın altında kaldığını gösterin.) Derinliği $1$ olan hiçbir programın $x \cdot y$'yi hesaplamadığı sonucunu çıkarın.
:::

::: exercise exr:prec-loop-while {level=3}
1. LOOP programlarına $R_i \leftarrow R_i \mathbin{\dot -} 1$ ve $\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$ komutlarını ekleyin. Her yeni komutu bir LOOP programına çevirerek yeni programların daha fazla fonksiyon hesaplamadığını gösterin.
2. Bunun yerine $R_i \ne 0$ olduğu sürece $Q$'yu çalıştıran ve her turdan önce $R_i$'yi yeniden okuyan $\mathrm{WHILE}\ R_i \ne 0\ \mathrm{DO}\ Q\ \mathrm{END}$ komutunu ekleyin. Tek bir WHILE içeren ve $A$'yı hesaplayan bir program bulunduğunu, ayrıca WHILE içeren ve durmayan bir program bulunduğunu gösterin.
:::

::: exercise exr:prec-ackermann-graph {level=3}
$A$'nın *grafiği*, $m, n, v$ için $A(m, n) = v$ yüklemidir. $A$ ilkel özyinelemeli olmadığı hâlde bu yüklemin ilkel özyinelemeli olduğunu ispatlayın.

1. @alg:prec-ackermann içindeki, tepesinde $b$ bulunan bir $a_1, \dots, a_j, b$ yığınının *değeri* $A(a_1, A(a_2, \dots A(a_j, b) \dots))$ olsun. Bir adımın değeri değiştirmediğini ve değerin en az $b + j$ olduğunu gösterin.
2. $A(m, n) = v$ olan $m, n$ girdili çalışmada her yığının en çok $v + 1$ sayı içerdiği, her sayının en çok $\max(m, v)$ olduğu ve çalışmanın en çok $K(m, v) = (v + 1)^2 (m + 1)^{v}$ adım sürdüğü sonucunu çıkarın.
3. Kodlanmış bir yığın üzerinde @alg:prec-ackermann algoritmasının $t$ adımını çalıştıran fonksiyonun ilkel özyinelemeli olduğunu gösterin ve ispatı tamamlayın.
4. Bu neden $A(m, n)$'yi $v$ için sınırlı bir aramayla hesaplamanıza izin vermez?
:::

::: exercise exr:prec-ackermann1928 {level=4 source=ackermann1928}
Ackermann'ın makalesini okuyun [@ackermann1928]. $\varphi(a, b, n)$ fonksiyonunun üç argümanı vardır: $\varphi(a, b, 0) = a + b$ ve her $n + 1$ düzeyi $n$ düzeyini yineler.

1. Denklemlerini yazın ve $n = 1$ ile $n = 2$ düzeylerinin $a \cdot b$ ve $a^b$ olduğunu kontrol edin. $n = 3$ düzeyi nedir?
2. $\varphi$'nin bu bölümdeki özyinelemelerle tanımlanamayacağını ispatladığı yeri bulun ve ispatının planını @thm:prec-ackermann-dominates ispatının planıyla karşılaştırın.
:::

::: exercise exr:prec-peter1935 {level=4 source=peter1935}
Péter'in makalesini [@peter1935] ve Robinson'ın makalesini [@robinson1948] okuyun.

1. Péter'in iki argümanlı fonksiyonu, @def:prec-ackermann içindeki $A$'nın tıpatıp aynısı değildir. Robinson hangi sadeleştirmeleri yapmıştır?
2. Péter, büyümeye dayanan ispatın yanında sınıfın dışına bir köşegen yöntemiyle de çıkar. Onun köşegen yöntemini @thm:prec-diagonal ile karşılaştırın.
:::

::: exercise exr:prec-compute {level=2 compute=true}
`examples` dizininde `go test ./F5/prec` ile çalışan `examples/F5/prec` Go paketini ya da kendi programınızı kullanın.

1. $m \le 3$ ve $n \le 6$ için `AckStack` fonksiyonunun $A(m, n)$ değerini $N(m, n)$ adımda döndürdüğünü ve $m \ge 1$ için en yüksek yığının $A(m, n)$ sayı içerdiğini kontrol edin. $m = 0$ için yükseklik nedir?
2. `AckStack(4, 1, nil)` çağrısını çalıştırın ve süresini ölçün. Bir adımın yığındaki en büyük sayıyı en çok $1$ artırdığını gösterin ve $4, 2$ girdili çalışmanın en az $2^{65\,536} - 7$ adım sürdüğü sonucunu çıkarın.
3. $\operatorname{mult}(3, 4)$ ve $4!$ değerlerini `Eval` ile hesaplayın ve @sec:prec-recursion içindeki $2 + y(3x + 5)$ ve $178$ sayımlarını kontrol edin.
:::

::: exercise exr:prec-lean {level=2 lean=true}
Mathlib, Ackermann-Péter fonksiyonunu `ack` olarak tanımlar, ilk satırlar için `ack_one`, `ack_two` ve `ack_three` lemmalarını verir ve tek değişkenli fonksiyonlar için @thm:prec-ackermann-dominates teoreminin biçimi olan `exists_lt_ack_of_nat_primrec` önermesini ispatlar. `ack 3 2 = 29` eşitliğini Lean'de `ack_three` ile ispatlayın. `exists_lt_ack_of_nat_primrec` önermesini okuyun ve @thm:prec-ackermann-dominates ile karşılaştırın.
:::

::: lean exr:prec-lean
:::
