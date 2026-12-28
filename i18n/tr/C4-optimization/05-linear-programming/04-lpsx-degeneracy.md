---
title: Dejenerelik ve döngüye girme
source: content/C4-optimization/05-linear-programming/04-lpsx-degeneracy.md
source_hash: "9620680d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:lpsx-simplex-finite, her temel değişkenin pozitif olduğunu varsaymıştı. Uygulamadaki birçok problem bu varsayımı bozar ve o zaman bir pivot, noktayı yerinden oynatmadan tabanı değiştirebilir. Bu kısım, yöntemin o durumda daha önce uğradığı bir tabana dönebildiğini gösterir ve bunu önleyen bir pivot kuralı verir.

## Dejenere köşeler

::: definition def:lpsx-degenerate (Dejenere temel olurlu çözüm)
Bir $i$ için $x_{B(i)} = 0$ ise, yani $x$'in $m$'den az pozitif elemanı varsa, $B$ tabanının $x$ temel olurlu çözümüne **dejenere temel olurlu çözüm** (degenerate basic feasible solution) denir.
:::

::: lean def:lpsx-degenerate
:::

Dejenere bir $x$ noktasında $x_j \ge 0$ kısıtlarının $n - m$'den fazlası aktiftir. O zaman birkaç taban aynı noktayı adlandırabilir: pozitif elemanların sütunlarını içeren herhangi $m$ doğrusal bağımsız sütun, temel çözümü $x$ olan bir taban verir. Geometrik olarak, köşeden boyutunun gerektirdiğinden fazla hiperdüzlem geçer. @fig:lpsx-degenerate bunu düzlemde ve uzayda gösterir.

::: figure fig:lpsx-degenerate {fig=c4-lpsx-degenerate width=0.95}
Dejenere köşeler. (a) $x + y \le 2$ ek kısıtıyla birim kare. $(1, 1)$ köşesinden üç doğru geçer ve bunlardan herhangi ikisi köşeyi belirler. (b) Tepesi $(\frac12, \frac12, 1)$ olan bir kare piramit. Tepeden dört düzlem geçer ve bunlardan herhangi üçü tepeyi belirler. Standart biçimde, köşeyi belirleyen her aktif kısıt kümesi bir taban verir, bu yüzden birkaç taban tek bir köşeyi adlandırır.
:::

Dejenere bir tabanda oran testi $\theta^* = 0$ verebilir: $x_{B(i)} = 0$ ve $d_i > 0$ ise $x_s$ hiç artamaz. O zaman pivot, dejenere bir pivottur. Tabanı değiştirir, ama @prop:lpsx-ratio-test gereğince nokta ve maliyet aynı kalır. Dejenere bir pivot genel olarak boşa gitmez, çünkü sonraki taban pozitif bir adıma izin verebilir. Ancak bir dizi dejenere pivot, daha önce uğranmış bir tabana da dönebilir. O zaman deterministik bir pivot kuralı aynı pivotları sonsuza dek tekrarlar. Buna **döngüye girme** (cycling) denir.

## Beale örneği

E. Beale, Dantzig kuralının döngüye girdiği, $7$ değişkenli ve $3$ denklemli bir problem buldu [@beale1955]. [@bertsimas1997] kaynağındaki biçimi kullanırız:
$$ \begin{aligned} \text{minimize edin: } \ & -\tfrac34 x_4 + 20 x_5 - \tfrac12 x_6 + 6 x_7 \\ \text{kısıtlar: } \ & x_1 + \tfrac14 x_4 - 8 x_5 - x_6 + 9 x_7 = 0 , \\ & x_2 + \tfrac12 x_4 - 12 x_5 - \tfrac12 x_6 + 3 x_7 = 0 , \\ & x_3 + x_6 = 1 , \qquad x \ge 0 . \end{aligned} $$ {#eq:lpsx-beale}
$x_1, x_2, x_3$ tabanının temel olurlu çözümü $x = (0, 0, 1, 0, 0, 0, 0)$'dır. Bu çözüm dejeneredir, çünkü $x_1 = x_2 = 0$.

::: proposition prop:lpsx-beale-cycles (Beale örneği döngüye girer) {lean="none: the claim is about a run of the simplex method, which has no Lean version in Mathlib"}
@alg:lpsx-tableau algoritmasını @eq:lpsx-beale üzerinde $x_1, x_2, x_3$ tabanından başlatın. Girecek değişken için Dantzig kuralını, oran testindeki beraberlikte ise en küçük indisi kullanın. O zaman şu altı pivot

| Pivot | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Giren | $x_4$ | $x_5$ | $x_6$ | $x_7$ | $x_1$ | $x_2$ |
| Çıkan | $x_1$ | $x_2$ | $x_4$ | $x_5$ | $x_6$ | $x_7$ |

hep dejeneredir ve tabanı $x_1, x_2, x_3$'e geri getirir. Yani yöntem döngüye girer.
:::

::: proof
Her adım, tabloyla yapılan bir hesaptır. Başlangıçta $c_B = 0$ olduğu için indirgenmiş maliyetler maliyetlerin kendisidir. En negatif olanı $-\frac34$'tür, bu yüzden $x_4$ girer. Sütununun $x_1$ ve $x_2$ satırlarındaki elemanları $\frac14$ ve $\frac12$'dir, ikisinin de oranı $0$'dır ve beraberlik $x_1$'e gider. Diğer beş pivot da aynı biçimde bulunur. Her birinde çıkan değişkenin değeri $0$'dır, yani $\theta^* = 0$ olur ve nokta $x$'te kalır. Paketin `TestBeale` testi altı tablonun hepsini kesin aritmetikle kontrol eder.
:::

Maliyet hiçbir zaman $0$'dan oynamaz, oysa optimal değer $(\frac34, 0, 0, 1, 0, 1, 0)$ noktasında $-\frac54$'tür. $x$ noktası optimal değildir ve yine de yöntem ondan hiç ayrılmaz.

## Bland kuralı

::: definition def:lpsx-bland (Bland kuralı)
Girecek $x_s$ değişkenini $\bar c_s < 0$ olanlar arasından en küçük $s$ indisli olarak seçen, oran testinde ise minimuma ulaşan satırlar arasından temel değişkeni en küçük indisli olan satırı seçen kurala **Bland kuralı** (Bland's rule) denir.
:::

::: lean def:lpsx-bland
:::

Kural R. Bland'e aittir [@bland1977]. @alg:lpsx-tableau algoritmasının 2. ve 4. adımlarındaki kuraldır ve iki yerde de en küçük indis kullanılır. Beale örneğinde ilk üç pivotu Dantzig kuralıyla aynı yapar. Dördüncü tabanda Dantzig kuralı $x_7$'yi getirirken o $x_1$'i getirir ve altı pivottan sonra optimal noktada biter.

::: theorem thm:lpsx-bland (Bland kuralı döngüye girmez) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
Bland kuralıyla @alg:lpsx-tableau hiçbir tabana iki kez uğramaz. Bu yüzden en çok $\binom{n}{m}$ pivottan sonra durur; ya optimal bir temel olurlu çözümle ya da $p^* = -\infty$ olduğunun ispatıyla.
:::

İspat üç adımdan oluşur. Birincisi, bir döngü tek bir noktada kalır ve döngüde giren ya da çıkan değişkenler orada $0$'dır. İkincisi, böyle değişkenlerin indislerinin en büyüğü olan $q$ alınır ve $q$'nun çıktığı taban ile $q$'nun girdiği taban karşılaştırılır. Birinci tabanın bir yönü ve ikinci tabanın indirgenmiş maliyetleri, işareti bilinen bir toplam verir. Üçüncüsü, bu işaret, oran testinde $q$ ile berabere kalan daha küçük bir indisi zorunlu kılar ve Bland kuralı onu seçmiş olurdu.

::: proof
Yöntemin bir tabana iki kez uğradığını varsayalım. Kural deterministik olduğu için, iki uğrama arasındaki tabanlar bir $B^0, B^1, \dots, B^k = B^0$ döngüsü oluşturur. Maliyet hiç artmaz ve başlangıç değerine geri döner, bu yüzden döngünün her pivotunda $\theta^* = 0$'dır ve döngünün bütün tabanları aynı $x$ temel çözümüne sahiptir. Döngünün bir pivotunda giren değişkene oynak diyelim. Her oynak değişken, döngünün bir tabanında temel olmayan değişkendir, bu yüzden her oynak $j$ için $x_j = 0$'dır. $q$, en büyük oynak indis olsun.

$x_q$ döngünün bir pivotunda girer ve döngü o pivottan önceki tabana geri döner; orada $x_q$ temel olmayan değişkendir. Yani $x_q$ bir pivotta da çıkar. $B$, $x_q$'nun çıktığı bir döngü tabanı olsun ve orada giren değişken $x_s$ olsun. O zaman $s$ oynaktır ve $s \ne q$ olduğundan $s < q$'dur. $B'$, $x_q$'nun girdiği ve indirgenmiş maliyetleri $\bar c'$ olan bir döngü tabanı olsun. Bland kuralı $B'$'de $q$'yu seçtiği için
$$ \bar c'_q < 0 \quad \text{ve} \quad \bar c'_j \ge 0 \ \text{şu değerlerin her biri için: } j < q . $$ {#eq:lpsx-bland-choice}

$d = A_B^{-1} A_s$ olsun ve $z \in \mathbb{R}^n$ vektörünü $z_s = 1$, $z_{B(i)} = -d_i$ ve diğer $j$ için $z_j = 0$ olarak tanımlayalım. O zaman $Az = A_s - A_B d = 0$ olur. Her $y$ vektörü için $\langle c - A^{\mathsf T} y, z \rangle = \langle c, z \rangle$ olur. $B$'nin çarpanlarıyla bu, $\langle c, z \rangle = \bar c_s$ verir, çünkü $B$'nin indirgenmiş maliyetleri $B$ üzerinde $0$'dır. $B'$'nin çarpanlarıyla ise şu eşitlik elde edilir:
$$ \sum_{j} \bar c'_j z_j = \bar c_s < 0 . $$ {#eq:lpsx-bland-sum}

@eq:lpsx-bland-sum toplamının terimlerine bakalım. $j = s$ için terim $\bar c'_s \ge 0$'dır; bu, @eq:lpsx-bland-choice ve $s < q$ ile sağlanır. $j = q$ için $x_q$, $B$'de $r$ satırında olsun. $q$, $B$'de çıktığı için $d_r > 0$'dır, yani $z_q = -d_r < 0$ ve $\bar c'_q z_q$ terimi pozitiftir. O hâlde başka bir terim negatiftir: $\bar c'_j z_j < 0$ olan bir $j \ne s, q$ vardır. $z_j \ne 0$ olduğundan $j$, $B$'de temeldir. $\bar c'_j \ne 0$ olduğundan $j$, $B'$'de temel olmayan değişkendir. Yani $x_j$, $B$ ile $B'$ arasındaki bir pivotta çıkar. Döngü $B$'ye geri döndüğü için $x_j$ daha sonraki bir pivotta yeniden girer. Demek ki $j$ oynaktır ve $j < q$'dur. @eq:lpsx-bland-choice gereğince $\bar c'_j \ge 0$'dır, yani $\bar c'_j > 0$ ve $z_j < 0$ olur. $x_j$'nin $B$'deki $i$ satırında bu, $d_i > 0$ demektir. $j$ oynak olduğu için $x_j = 0$'dır ve $i$ satırının oranı $0 = \theta^*$'dır. Böylece $x_j$ ve $x_q$ satırları $B$'deki oran testinde berabere kalır ve Bland kuralı $q$'yu değil, daha küçük olan $j$ indisini alır. Bu çelişki, hiçbir tabana iki kez uğranmadığını gösterir.

En çok $\binom{n}{m}$ taban vardır. Bu yüzden yöntem, @alg:lpsx-tableau algoritmasının 1. ya da 3. adımında, en çok $\binom{n}{m}$ pivottan sonra durur.
:::

Bland kuralı güvenliğinin bedelini hızından vererek öder. İndirgenmiş maliyetlerin büyüklüğünü yok sayar ve çoğu problemde, @sec:lpsx-applications kısmının gösterdiği gibi, Dantzig kuralından daha çok pivot gerektirir. Başka iki çıkış yolu daha eskidir. Dantzig, Orden ve Wolfe'un sözlük sıralı kuralı, oran testindeki beraberlikleri, her biri kendi $d_i$ değerine bölünmüş $A_B^{-1}$ satırlarıyla, eleman eleman karşılaştırarak bozar. Bunun etkisi, küçücük bir $\varepsilon > 0$ için $b$'nin $(\varepsilon, \varepsilon^2, \dots, \varepsilon^m)$ kadar pertürbe edilmesiyle aynıdır [@dantzig1963]. Bu kural da hiç döngüye girmez ve girecek değişkenin seçimini serbest bırakır. Kayan noktalı kodlar zaten kesin bir $0$ testi yapmaz: $b$'yi küçük rastgele miktarlarda pertürbe ederler ve döngüye girme uygulamada nadirdir. Ancak büyük problemlerde, takılma denen uzun dejenere pivot dizileri yaygındır.

::: check chk:lpsx-degeneracy
@fig:lpsx-degenerate (a) içindeki kareyi, $x \le 1$, $y \le 1$ ve $x + y \le 2$ kısıtlarının $s_1$, $s_2$, $s_3$ aylak değişkenleriyle standart biçimde yazın. $(1, 1)$ köşesini adlandıran tabanları listeleyin ve her birinin dejenere olduğunu gösterin.
:::
