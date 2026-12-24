---
title: "Teorem"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/04-anbv-theorem.md
source_hash: "964b814a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün parçalar hazır. Kondüktörler aralıklara ayrılır ve her aralığın kendi aracı vardır.

::: theorem thm:anbv-bombieri-vinogradov (Bombieri ve Vinogradov)
$A > 0$ ve $B = A + 5$ olsun. Bütün $x \ge 3$ ve bütün $Q \le \sqrt x \, (\log x)^{-B}$ için şu geçerlidir:
$$ \sum_{q \le Q} \ \max_{y \le x} \ \max_{\gcd(a, q) = 1} \Big| \psi(y; q, a) - \frac{y}{\varphi(q)} \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-bombieri-vinogradov}
Sabit yalnızca $A$'ya bağlıdır ve bu ispat onu hesaplamanın bir yolunu vermez.
:::

Bu teoreme [[bombieri-vinogradov-theorem|**Bombieri-Vinogradov teoremi**]] (Bombieri-Vinogradov theorem) denir. Logaritmanın kuvveti farkıyla, genelleştirilmiş Riemann hipotezinin ulaştığı $Q$'ya ulaşır.

::: proof
$L = \log x$, $R_1 = L^{A + 5}$ ve $1 \le Q \le \sqrt x \, L^{-B}$ olsun. Sol taraf, $E^*(x, q)$'ların toplamıdır. @eq:anbv-collected eşitsizliğinden başlarız ve oradaki iç toplamları @lem:anbv-phi-sum içindeki üçüncü maddeyle sınırlarız; bu sınır en çok $\frac{C(1 + L)}{\varphi(r)}$'dir. Üç katkı vardır.

*Adım 1: indirgemenin maliyeti.* Bu, $2 Q L^2 \le 2 \sqrt x \, L^2 = O_A(x L^{-A})$'dır.

*Adım 2: küçük kondüktörler.* Bunlar, $r = 1$ olan esas kısımla birlikte, $r \le R_1$ olanlardır. $r$ modülünde en çok $\varphi(r)$ ilkel karakter vardır ve her birinin ağırlığı $\frac{C(1 + L)}{\varphi(r)}$'dir. $D = A + 5$ ile alınan @lem:anbv-small-conductors gereğince katkı en çok $R_1 \cdot C(1 + L) \cdot O_A\big( x e^{-\frac\kappa2 \sqrt L} \big) = O_A\big( x L^{A + 6} e^{-\frac\kappa2 \sqrt L} \big) = O_A(x L^{-A})$'dır.

*Adım 3: büyük kondüktörler.* Geriye $R_1 < r \le Q$ kalır. Bunu, $R = 2^i R_1 < Q$ olmak üzere $R < r \le 2R$ bloklarına ayırırız. Bir blokta $\frac{1}{\varphi(r)} \le \frac1R \cdot \frac{r}{\varphi(r)}$'dir. Demek ki bloğun katkısı en çok şudur:
$$ \frac{C(1 + L)}{R} \sum_{r \le 2R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| = O\Big( L^5 \Big( \frac xR + x^{5/6} + x^{1/2} R \Big) \Big) $$
Burada $Q$ yerine $\lfloor 2R \rfloor$ ile @thm:anbv-vaughan-mean kullanılmıştır. Şimdi blokları toplayın. $\frac1R$ ve $R$ sayıları, toplamları en çok $\frac{2}{R_1}$ ve $2Q$ olan geometrik seriler oluşturur. Blokların sayısı $O(L)$'dir. Büyük kondüktörlerin katkısı şudur:
$$ O\Big( \frac{x L^5}{R_1} + x^{5/6} L^6 + x^{1/2} Q L^5 \Big) . $$ {#eq:anbv-large-conductors}
$R_1$'in seçiminden dolayı birinci terim $x L^{-A}$'dır. İkincisi $O_A(x L^{-A})$'dır. $B$'nin seçiminden dolayı üçüncüsü en çok $x L^{5 - B} = x L^{-A}$'dır.
:::

@fig:anbv-ranges, ispatın her parçasının nerede işlediğini gösteriyor. @eq:anbv-large-conductors ifadesinin üçüncü terimi bizi $\sqrt x$'te durdurur. Bu terim, büyük elekteki, karakterleri bir sabit çarpan farkıyla sayan $Q^2$ teriminden gelir. $Q > \sqrt x$ için $Q^2$ terimi toplamın $x$ uzunluğundan büyüktür ve büyük elek bu uzunluktan hiçbir şey kazanmaz. Birinci terim bizi öbür uçta durdurur: yalnızca $r$, $\log x$'in bir kuvvetinden büyükse iyidir. Demek ki küçük kondüktörler için büyük eleğe yardım gerekir.

::: figure fig:anbv-ranges {fig=t3-anbv-ranges width=0.95}
Logaritmik bir ölçekte $r$ kondüktörleri ve her aralığın aracı: $(\log x)^{A + 5}$'e kadar Siegel ve Walfisz, sonra $U = x^{1/3}$ ile ve $U = x^{2/3} r^{-1}$ ile ortalama değer teoremi. $\sqrt x$'in ötesinde sınır, aşikâr sınırdan daha kötüdür.
:::

## Ne hesaplanabilir

Adım 1 ve 3'teki sabitler en çok $A$'ya bağlıdır ve ispatlardan hesaplanabilir. Adım 2'de @thm:ansg-siegel-walfisz teoremini, logaritmanın 5'ten büyük bir kuvvetine kadar olan modüller için kullandık. Orada sabit Siegel teoreminden gelir ve bu teoremin ispatı onu hesaplamanın bir yolunu vermez. Demek ki verilen bir $x$ ve $Q$ için teorem hiçbir sayı vermez.

::: remark rem:anbv-effective (Etkin bir biçim)
Engel, en çok bir modüldür. @thm:anzr-page gereğince, modülü $r_1 \le R_1$ olan ve $\beta_1 > 1 - \frac{c}{2 \log R_1}$ gerçek sıfırı bulunan en çok bir $\chi_1$ ilkel karakteri vardır. $r_1$'in katı olan bütün $q$'leri dışarıda bırakırsak, Adım 2'de ne $\chi_1$ ne de $\chi_1$'li herhangi bir modül ortaya çıkar. Öbür $r \le R_1$'ler için @thm:ansg-exceptional teoremini kullanırız. Oradaki bir istisnai sıfır $\beta \le 1 - \frac{c}{2 \log R_1}$ koşulunu sağlar ve terimi en çok $\frac{x^\beta}{\beta} = O\big( x \exp(-\frac{cL}{2 \log R_1}) \big)$'dir. Bu, her $N$ için, hesaplanabilen bir sabitle, $O_{A,N}(x L^{-N})$'dir. Demek ki $r_1$'in katları olmadan teorem etkindir.
:::

::: pitfall pit:anbv-empty-range
Teorem büyük $x$ üzerinedir. $A = 1$ için $B = 6$'dır. $x = 10^6$ için bu, $(\log x)^6 = 6.95 \cdot 10^6$ verir; $\sqrt x$ ise yalnızca 1000'dir. O zaman hiçbir $q$ koşulu sağlamaz. Aralığın boş olmadığı ilk $x > 3$ yaklaşık $9 \cdot 10^{19}$'dur. $x = 10^6$ için olan tablo teoremi örneklemez. Gerçeğin ispattan çok daha iyi olduğunu gösterir.
:::

$B = A + \frac72$ gibi daha küçük bir $B$ bilinir [@vaughan1975], ama bu bölümün uygulamalarında $B$'nin hiçbir değeri önemli değildir. Önemli olan, $x$'in $\frac12$ üssüdür.

::: check chk:anbv-theorem
1. $A = 3$ için teorem hangi $B$'yi verir? $x = e^{400}$ için hangi $Q$'ya kadar geçerlidir? $e$'nin bir kuvveti olarak yazın.
2. Neden $R_1 = 1$ alıp Adım 2'yi atamayız?
3. $x \ge 3$ ve $Q \le \sqrt x (\log x)^{-6}$ olsun. $q \in (\frac Q2, Q]$ modüllerinden, bir sabit çarpan farkıyla, en çok kaçı için $E^*(x, q) > \frac{x}{Q \sqrt{\log x}}$ olabilir?
:::
