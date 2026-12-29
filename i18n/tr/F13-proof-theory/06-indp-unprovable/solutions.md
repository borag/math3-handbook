---
title: Çözümler
source: content/F13-proof-theory/06-indp-unprovable/solutions.md
source_hash: "45f39fc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:indp-opening

1. 2 tabanı: $\omega$ ile $2$. 3 tabanı: $2$ ile $3 - 1 = 2$. 4 tabanı: $1$. 5 tabanı: $0$. Son taban 5'tir.
2. $19 = 2^{2^2} + 2 + 1$ ve $19 = 3^2 \cdot 2 + 1$.
3. 11 tabanında $11^2 \cdot 2 + 11 + 1 - 1 = 253$ elde ederiz. 12 tabanında $12^2 \cdot 2 + 12 - 1 = 299$ elde ederiz; bu $12^2 \cdot 2 + 11$'dir.
4. $2 + 1000 = 1002$.
:::

::: answer chk:indp-cichon

1. Ordinal, bir limit olan $\omega^2 \cdot 2 + \omega \cdot 2$'dir. 5 sayısıyla bir limit adımı $\omega^2 \cdot 2 + \omega + 6$, ardıl adımı da 6 sayısıyla $\omega^2 \cdot 2 + \omega + 5$ verir. Bu, $83 = 6^2 \cdot 2 + 6 + 5$'tir. 41'in ordinali bir ardıldır, demek ki limit adımı yoktur.
2. Yalnızca $\omega^\omega = o_2(4)$. 2 tabanında bütün derinliklerdeki bütün katsayılar 1'dir. Birinci kodun 2 katsayısı vardır, üçüncüde ise bu katsayı üstedir.
3. $4 = 3 + 1$, demek ki $o_3(4) = \omega + 1$ ve $H_{\omega + 1}(3) = H_\omega(4) = 9$. Dizi, $3, 4, \dots, 9$ tabanlarında $4, 4, 4, 3, 2, 1, 0$'dır.
4. $K(\gamma') \le b$ için. $\omega^\eta$, $\gamma$'da geçseydi oradaki katsayısı $b$ yeni terime eklenirdi ve toplam $b$'den büyük olabilirdi.
:::

::: answer chk:indp-goodstein

1. $\omega^\omega + \omega = e_1 + e_0$ ile $t(0) = 2_2 + 2_1 = 4 + 2 = 6$. $\omega^{\omega^\omega} + \omega^\omega = e_2 + e_1$ ile $t(1) = 2_3 + 2_2 = 16 + 4 = 20$.
2. Son taban $F_{e_n}(2)$ olurdu. $n > 2$ için bu $F_{e_n}(n)$'den küçüktür ve $F_{\varepsilon_0}(n)$ ile karşılaştırma bozulur.
3. Sonraki $m'$ terimi $b + 1$ tabanında durur. Hipotez bu tabandaki $\hat{o}(b + 1, m')$ ordinali için kullanılır.
4. $\alpha = o_2(16) = \omega^{\omega^\omega}$. 16'dan küçük bütün başlangıçların ordinalleri daha küçüktür.
:::

::: answer chk:indp-hydra

1. Kökün iki çocuğu vardır. Soldaki çocuğun üç çocuğu vardır: bir başı olan bir boyun ve iki baş. Sağdaki çocuğun bir başı vardır. Demek ki 4 baş vardır.
2. Dalın ordinali, kökteki toplamda $\omega^3$'tü. Kesimden sonra her biri iki başlı 4 dal vardır, demek ki $\omega^3$'ün yerine $\omega^2 \cdot 4$ konur.
3. Olağan toplamda soldaki terimler kaybolabilir: $1 + \omega = \omega$. Bu toplamla, kökteki bir başın kesilmesi ordinali değiştirmeden bırakabilirdi.
4. Evet. Her kesim ordinali küçültür ve bu, bir adımın ikinci kesimi için de doğrudur. Yalnızca bir baş kalmışsa ona yalnızca bir kesim gerekir.
:::

::: answer chk:indp-hydra-unprovable

1. $(\omega + 1, 1) \to (\omega, 2) \to (3, 3) \to (2, 4) \to (1, 5) \to (0, 6)$. Bunlar 5 adımdır.
2. $B_{\omega \cdot 2 + 1}(1) = B_{\omega \cdot 2}(2) = 2^2 \cdot 4 - 2 = 14$.
3. Tümevarımın başlangıcında: $B_0(n) = n$ ve $H_0(n + 1) = n + 1$.
4. Hayır. Eşitlik yalnızca sağdaki baştan söz eder ve soldaki bir kesim başka bir kod verir. Savaş, her stratejiyle geçerli olan @thm:indp-hydra-ends gereğince biter.
:::

::: answer chk:indp-ramsey

1. $\{1\}$, $\{2, 3\}$ ve $\{0\}$ görece büyüktür. $\{5, 6, 7, 8\}$'in yalnızca 4 elemanı vardır ve görece büyük değildir.
2. $N = 5$. $N = 4$ için 2'ye bir renk, 3 ve 4'e öbür rengi verin. $N = 5$ için, en az bir sayı 2'nin rengindeyse ikisi görece büyük bir küme oluşturur. Değilse $\{3, 4, 5\}$ tek renklidir.
3. $\{x_i\} \cup s$'nin rengi yalnızca $x_i$'ye bağlı olmalıdır. Bu, en küçük elemanı $x_i$ olan kümeler hakkında bir ifadedir ve $f_0$ yalnızca en küçük elemanı $x_0$ olanları bilir.
4. Adım 4'te. $H$'nin en küçük elemanı olan $a$ herhangi bir sayı olabilir ve $H$'nin en az $a$ elemanı olmalıdır.
:::

::: answer chk:indp-paris-harrington

1. Birincisi 3'tür: $\omega^\omega$'daki katsayılar aynıdır, $\omega^3$'teki katsayılar 2 ve 1'dir. İkincisi $\omega + 1$'dir; bunun katsayısı birinci kodda 1, ikincide 0'dır.
2. $\{5, 6, 7\}$ için farklar 1 ve 0'dır, demek ki renk $>$'dir. $\{3, 5, 6\}$ için 0 ve 1'dir, demek ki renk $<$'dir.
3. $n$ tabanına ait kod $e_d$'dir ve $e_d$'den küçük değildir. Lemmanın 2. adımındaki iddia 0 numaralı satır için bozulurdu.
4. Yalnızca $H$'de komşu elemanlardan oluşan $\{x_j, x_{j + 1}, \dots, x_{j + d + 1}\}$ kümelerine.
:::

::: answer chk:indp-outlook

1. Yıldıza gömülemez. Üç düğümün görüntüleri kökten çıkan bir yol üzerinde birbiri ardında durmalıdır ve yıldızda böyle bir yolun yalnızca iki düğümü vardır. Beş düğümlü yola gömülebilir.
2. $|1000|_1 = 10$, $|1000|_2 = 4$ ve $|1000|_3 = 3$. Sonraki değer 2'dir, demek ki $\operatorname{inv}(1000) = 4$.
3. İkincisinde ve üçüncüsünde. İkiz asallar için: her $x$ için, $y$ ve $y + 2$ asal olacak biçimde bir $y > x$ vardır. Sanı açık olduğundan bu $y$ için kimse önceden bir sınır veremez. Goldbach sanısında iki asal sayı çift sayıdan küçüktür. Demek ki bir program bütün ikilileri kontrol edebilir ve cümle “bütün $x$ için $R(x)$” biçimindedir.
:::

::: answer chk:indp-computing

1. Tabanı. Taban, $\omega$'nın yerine taban artı 1'in konduğu limit adımlarında girer.
2. Ordinal etkilenmez, çünkü doğal toplam sıraya bağlı değildir. @eq:indp-right-cut etkilenir: $q$'nun başka dalları varsa yeni hidra sıralı olmayabilir. Herkül önce, hâlâ sağda duran zarar görmüş dalı tüketir. Bundan sonra sağdaki baş bir kopyaya değil, daha eski ve daha büyük bir dala aittir.
3. 21 ikili ve $2^{21} = 2\,097\,152$ boyama vardır.
:::

## Alıştırmalar

::: solution exr:indp-from-five

| Taban | Sayı | Ordinal |
| --- | --- | --- |
| 2 | $5 = 2^2 + 1$ | $\omega^\omega + 1$ |
| 3 | $27 = 3^3$ | $\omega^\omega$ |
| 4 | $255 = 4^3 \cdot 3 + 4^2 \cdot 3 + 4 \cdot 3 + 3$ | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 3$ |
| 5 | $467 = 5^3 \cdot 3 + 5^2 \cdot 3 + 5 \cdot 3 + 2$ | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 2$ |
| 6 | $775 = 6^3 \cdot 3 + 6^2 \cdot 3 + 6 \cdot 3 + 1$ | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 1$ |
:::

::: solution exr:indp-small-ordinals
$5 = 2^2 + 1$ sayısı $\omega^\omega + 1$ verir; $6 = 2^2 + 2$ sayısı $\omega^\omega + \omega$ verir. $7$ sayısı $\omega^\omega + \omega + 1$ verir. $8 = 2^{2 + 1}$ sayısı $\omega^{\omega + 1}$ verir; $9$ sayısı $\omega^{\omega + 1} + 1$ ve $10$ sayısı $\omega^{\omega + 1} + \omega$ verir. 6, 8 ve 10 çift sayıları limit verir.
:::

::: solution exr:indp-two-heads
Hidranın ordinali $\omega^2$'dir. 1 numaralı aşamada Herkül iki baştan birini keser ve 2 numaralı aşamada hidranın iki boynu vardır: $\omega \cdot 2$. 2 numaralı aşamadaki kesim, 3 numaralı aşamada $\omega + 3$ verir. Kökteki başların üç kesimi, 6 numaralı aşamada $\omega$'ya götürür. 6 numaralı aşamadaki kesim, 7 numaralı aşamada kökte 7 baş verir ve 7 adım daha sonra savaş 14 numaralı aşamada biter. Demek ki 13 adım sürer. Kökte olmayan bir başa gelen üç kesim 1, 2 ve 6 numaralı aşamalardadır.
:::

::: solution exr:indp-large-subsets
En küçük eleman 1 ise bütün kümeler sayılır: 16. En küçük eleman 2 ise 3, 4, 5 arasından en az bir eleman daha olmalıdır: 7 küme. En küçük eleman 3 ise yalnızca $\{3, 4, 5\}$ yeterince büyüktür: 1 küme. 4 ya da 5 ise geriye yeterince sayı kalmaz. Toplam 24'tür.
:::

::: solution exr:indp-last-phase

1. $g$ terimi en az $b$ ise yazımında $e \ge 1$ olan bir $b^e$ kuvveti geçer. Artırma onu büyütür, demek ki $B_b(g) \ge g + 1$ ve sonraki terim en az $g$'dir. $0 < g < b$ ise $g$ bir basamaktır, $B_b(g) = g$'dir ve sonraki terim $g - 1$'dir.
2. $g \ge b$ terim olsun. Sonraki $B_b(g) - 1$ terimi $b + 1$ tabanından küçüktür, demek ki $B_b(g) \le b + 1$. @lem:oar-hereditary gereğince artırma kesin artandır ve $B_b(b) = b + 1$'dir. Demek ki $g \le b$ ve $g = b$.
3. Sonraki terim $b + 1$ tabanında $b$'dir. Oradan sonra her adım 1 çıkarır ve 0 terimi $2b + 1$ tabanında gelir. Bir terim tabanından küçükse sonraki bütün terimler de öyledir. Demek ki 1. madde gereğince terimler $b$ tabanına kadar düşmez, $b + 1$ tabanından sonra düşer. Demek ki $b$ en büyük terimdir. 4 başlangıcı için $L = 3 \cdot 2^{402\,653\,211} - 1$ ve en büyük terim $(L - 1)/2 = 3 \cdot 2^{402\,653\,210} - 1$'dir.
:::

::: solution exr:indp-other-bases

1. $m_i > 0$ terim olmak üzere $\alpha = o_{b_i}(m_i)$ olsun. Katsayıları en çok $b_i - 1 \le b_{i + 1} - 1$'dir. Demek ki @eq:indp-back gereğince $v_{b_{i + 1}}(\alpha)$ sayısının $b_{i + 1}$ tabanındaki ordinali $\alpha$'dır. Sonraki terim 1 eksiktir ve $o_{b_{i + 1}}$ kesin artan olduğundan ordinali $\alpha$'dan küçüktür. Demek ki ordinaller, terim 0 olana kadar düşer.
2. Sabit 2 tabanıyla her adım yalnızca 1 çıkarır ve 3 adım vardır. $b_i = 2^{i + 1}$ için terimler 2 tabanında $3 = 2 + 1$, sonra 4 tabanında $4$, sonra 8 tabanında $8 - 1 = 7$'dir. Oradan sonra her adım 1 çıkarır. Demek ki $2 + 7 = 9$ adım vardır.
3. Hayır. Bir adım sonra terim $b_1$ tabanında $b_1$, iki adım sonra $b_2 - 1$'dir. Bu bir basamaktır, demek ki $b_2 + 1$ adım vardır ve rakip $b_2$'yi istediği kadar büyük seçebilir. Bu türden her dizi tek başına sonludur ve ortak bir sınır yoktur.
:::

::: solution exr:indp-hardy-omega-one

1. $(\omega + 1, 2) \to (\omega, 3) \to (4, 3) \to (3, 4) \to (2, 5) \to (1, 6) \to (0, 7)$. Dizinin terimleri, 2'den 7'ye kadarki tabanlarda $\omega + 1$, $\omega$, $3$, $2$, $1$, $0$'dır. $(4, 3)$ durumu geriye kalır. 3 tabanından 4 tabanına giden adımda çıkarmayı yalnızca hazırlayan limit adımından gelir.
2. $o_b(m) = \omega \cdot a + c$'dir. @thm:indp-cichon gereğince son taban, $H_c(b) = b + c$ olmak üzere $H_{\omega \cdot a}(H_c(b))$'dir. $H_\omega(x) + 1 = 2(x + 1)$ olduğundan $H_{\omega \cdot a}$ fonksiyonu $x + 1$'i $a$ kez iki katına çıkarır. Demek ki son taban $2^a (b + c + 1) - 1$'dir.
3. $a = c = 9$ ve $b = 10$, son taban olarak $2^9 \cdot 20 - 1 = 10\,239$ verir. Adım sayısı $10\,229$'dur.
:::

::: solution exr:indp-star-hydra

1. $n_i$ numaralı aşamada bir boyundaki başın kesilmesi, bu boynu kökte $n_i + 1$ başa çevirir. Bütün bu başların kesilmesi gerekir ve onlardan hiçbir şey büyümez. Demek ki adım sayısı $c + (n_1 + 1) + \dots + (n_c + 1)$'dir.
2. Her zaman $n_i \ge i$'dir. Herkül önce boyunlardaki başları keserse bütün $i$ için $n_i = i$ olur ve bu, $2c + c(c + 1)/2 = c(c + 5)/2$ adımla en kısa savaştır. En uzunu için $n_i$'lere bir üst sınır gerekir. $n_{i + 1}$ numaralı aşamadan önce Herkül boyunlarda $i$ kesim ve kökte yeni başların en çok $n_1 + 1, \dots, n_i + 1$ kesimini yapmıştır. Demek ki
$$ n_{i + 1} \le 1 + i + \sum_{j = 1}^i (n_j + 1) = 1 + \sum_{j = 1}^i (n_j + 2) . $$
Buradan $i$ üzerinde tümevarımla $n_i + 2 \le 3 \cdot 2^{i - 1}$ çıkar: sağ taraf en çok $1 + 3(2^i - 1) = 3 \cdot 2^i - 2$'dir. Her zaman önce kökü temizlerse bütün $i$ için eşitlik vardır. O zaman adım sayısı şudur:
$$ \sum_{i = 1}^c (n_i + 2) = 3 (2^c - 1) = 3 \cdot 2^c - 3 . $$
:::

::: solution exr:indp-stupid

1. İlk kesim zorunludur. 2 numaralı aşamada iki boyun verir ve 2 numaralı aşamada yalnızca boyunlar üzerinde başlar vardır. Demek ki @exr:indp-star-hydra alıştırmasının gösterimiyle $n_1 = 2$'dir ve bu kesimden sonra kökte üç baş ve bir boyun vardır. İkinci boyun, başların 0, 1, 2 ya da 3'ünden sonra, $n_2 \in \{3, 4, 5, 6\}$ numaralı aşamada kesilir. Adım sayısı $1 + (n_1 + 2) + (n_2 + 2) = n_2 + 7$'dir. Demek ki uzunluklar 10, 11, 12 ve 13'tür. En uzun savaş için bir boyuna dokunmadan önce kökü temizler.
2. İlk kesimden sonra $s + 1$ numaralı aşamada $s + 1$ boyun vardır. Önceki alıştırmanın formülü, $n_1 = s + 1$ ile $1 + \sum_{i = 1}^{s + 1} (n_i + 2)$ olur. En kısa savaşta $n_i = s + i$'dir ve adım sayısı şudur:
$$ 1 + (s + 1)(s + 2) + \frac{(s + 1)(s + 2)}{2} = 1 + \frac{3 (s + 1)(s + 2)}{2} . $$
En uzun savaş için önceki alıştırmanın sınırı $n_i + 2 \le (s + 3) 2^{i - 1}$ olur; her zaman önce kökü temizlerse eşitlik vardır. Sayı şudur:
$$ 1 + (s + 3)(2^{s + 1} - 1) = 2^{s + 1}(s + 3) - s - 2 = B_{\omega^2}(s) - s . $$
$s = 1$ için bu 10 ve 13 verir. En kısa savaş 2. dereceden bir polinom gibi, en uzunu ise $2^s$'den daha hızlı büyür.
:::

::: solution exr:indp-embedding

1. $S$'nin düğüm sayısı üzerinde tümevarım kullanırız. $S$'nin bir düğümü varsa ordinali 0'dır. $S$'nin kökü $r$ ve dalları $S_1, \dots, S_k$ olsun, $f$ gömme olsun ve $t = f(r)$ olsun. $S$'nin bir $x$ düğümü için $r \wedge x = r$, demek ki $t \wedge f(x) = t$. Böylece $f(x)$, $t$'nin üstündedir ya da $t$'dir. $x$ ve $y$ farklı dallardaysa $f(x) \wedge f(y) = f(x \wedge y) = t$ olur. Demek ki $f(x)$ ve $f(y)$, $t$'deki farklı dallardadır. Aynı daldaysalar $x \wedge y \ne r$ ve $f(x) \wedge f(y) \ne t$ olur, demek ki görüntüleri aynı daldadır. Demek ki $f$, $S_i$ ağaçlarını $t$'deki farklı $T_1, \dots, T_k$ dallarına gömer. $\operatorname{ord}$ ordinali göstermek üzere, hipotez gereğince $\operatorname{ord}(S_i) \le \operatorname{ord}(T_i)$ olur. Doğal toplam her teriminde artandır, demek ki
$$ \operatorname{ord}(S) = \omega^{\operatorname{ord}(S_1)} \oplus \dots \oplus \omega^{\operatorname{ord}(S_k)} \le \omega^{\operatorname{ord}(T_1)} \oplus \dots \oplus \omega^{\operatorname{ord}(T_k)} \le \beta , $$
   burada $\beta$, $t$ düğümünün $T$'deki ordinalidir. $y$, $x$'in ordinali $\eta$ olan bir çocuğuysa $x$'in ordinali en az $\omega^\eta \ge \eta$'dır. Demek ki $t$'den köke kadar ordinaller düşmez ve $\beta \le \operatorname{ord}(T)$ olur.
2. $S$ iki başlı bir kök, $T$ de üç düğümlü ve kökü bir ucunda olan bir yol olsun. Ordinaller $2$ ve $\omega$'dır. $T$'de hiçbir düğümün iki dalı yoktur, demek ki $S$ gömülemez.
3. @thm:indp-hydra-ends gereğince savaşın sonraki bir hidrasının ordinali daha küçüktür. 1. madde gereğince önceki bir hidrayı içeremez.
:::

::: solution exr:indp-finite-ramsey

1. En az bir $k$, $c$ ve $m$ için her $N$'nin, $m$ elemanlı homojen kümesi olmayan bir boyaması olduğunu varsayalım. @thm:indp-paris-harrington-true teoreminin ispatındaki 1-3. adımlar “kötü”nün bu anlamıyla işler, çünkü kötü bir boyamanın kısıtlaması yine kötüdür. Demek ki $\{1, 2, 3, \dots\}$'nin bütün $k$ elemanlı alt kümelerinin, $\{1, \dots, N\}$'ye her kısıtlaması kötü olan bir $F$ boyaması vardır. @thm:indp-ramsey gereğince $F$ için sonsuz bir homojen küme vardır. Onun ilk $m$ elemanı en az bir kısıtlama için homojen bir kümedir. Bu bir çelişkidir.
2. $[1, N] \to_* (m)^k_c$ olan bir $N$ sayısının bu özelliği vardır, çünkü oradaki homojen kümenin en az $m$ elemanı vardır ve homojen bir kümenin her alt kümesi homojendir.
:::

::: solution exr:indp-pigeonhole-formulas
$\mathsf{PA}$ içinde çalışın. Hipotezlerin geçerli olduğunu ve hiçbir $i < c$ için $A(x) \wedge F(x, i)$ formülünün sınırsız olmadığını varsayın. Demek ki her $i < c$ için, hiçbir $x > y$ için $A(x) \wedge F(x, i)$ sağlanmayacak biçimde bir $y$ vardır. $j$ üzerinde tümevarımla şunu gösteririz: *$j \le c$ ise öyle ortak bir $y$ vardır ki bütün $i < j$ için hiçbir $x > y$ için $A(x) \wedge F(x, i)$ sağlanmaz.* $j = 0$ için $y = 0$ alın. $j$'den $j + 1$'e geçerken $j$ için olan $y$ ile yalnızca $i = j$ için olan $y$'nin büyüğünü alın.

$j = c$ için, bütün $i < c$ için iş gören bir $y$ vardır. $A$ sınırsız olduğundan $A(x)$'i sağlayan bir $x > y$ vardır. Bunun, $F(x, i)$ olan bir $i < c$'si vardır ve bu bir çelişkidir.

Tümevarım, $A$ ve $F$'yi içeren “$j \le c \rightarrow \exists y \, \forall i < j \, \forall x > y \; \neg ( A(x) \wedge F(x, i) )$” formülü içindir. Demek ki boyamanın ne kadar çok niceleyicisi varsa tümevarım o kadar güçlüdür.
:::

::: solution exr:indp-smallest-member

1. $n = 2$ olsun. Her $H \subseteq \{2, \dots, N\}$ kümesinin en çok $\max H - 1$ elemanı vardır. Demek ki hiçbir küme koşulu sağlamaz ve hiçbir $N$ iş görmez.
2. @thm:indp-paris-harrington-true teoreminin ispatının yalnızca 4. adımı değişir. $a = \min H$ olsun ve $H'$, $H$'nin ilk $\max(f(a), m, 1)$ elemanından oluşsun.
3. Evet. $a_2$, $H$'nin en küçük ikinci elemanı olsun. $H$'nin ilk $\max(a_2, m, 2)$ elemanını alın. Büyüklük, $H$'nin başlangıcının herhangi bir sonlu parçasına bağlı olabilir, çünkü $H$ sonsuzdur.
4. Elemanlar üzerinde hiçbir koşul olmaması, yalnızca $|H| \ge m$. @sec:indp-ramsey kısmının söylediği gibi $\mathsf{PA}$ bu teoremi ispatlar.
:::

::: solution exr:indp-good-colourings
24 kötü boyama vardır. `examples/F13/largesets` testi bu sayıyı bulur.

Bunların her biri 4, 5, 6, 7'den iki farklı $a$ ve $b$ sayısına aittir. Renklere kırmızı ve mavi dersek örüntü şudur.

- $\{2, 3\}$ ikilisi kırmızıdır.
- $\{2, a\}$ ve $\{3, b\}$ kırmızıdır, $x \ge 4$ olan öbür bütün $\{2, x\}$ ve $\{3, x\}$ ikilileri mavidir.
- $\{a, b\}$ mavidir, 4, 5, 6, 7'nin öbür bütün ikilileri kırmızıdır.

$(a, b)$ için $4 \cdot 3 = 12$, renklerin adları için 2 seçenek vardır. Bu 24 verir.

*İspat.* En küçük elemanı 2 ya da 3 olan bir üçlü görece büyüktür, demek ki böyle hiçbir üçlü homojen olamaz. 4, 5, 6, 7 arasında homojen bir üçlüye izin vardır, kümenin tamamına yoktur. $\{2, 3\}$ kırmızı olsun, $R_2$, $\{2, x\}$'in kırmızı olduğu $x \ge 4$'lerin kümesi, $R_3$ de 3 için aynısı olsun. $\{2, 3, x\}$ üçlüleri $R_2$ ile $R_3$'ün ortak elemanı olmadığını gösterir. $\{2, x, y\}$ üçlüleri $R_2$'deki bütün ikililerin mavi, $R_2$ dışındaki bütün ikililerin kırmızı olduğunu gösterir. Aynısı $R_3$ için geçerlidir. $R_2$, $R_3$'ün dışındadır, demek ki ikilileri aynı anda hem kırmızı hem mavidir. Demek ki $R_2$'nin en çok bir elemanı vardır, aynı biçimde $R_3$'ün de. $R_2$ boş olsaydı 4'ten 7'ye bütün ikililer kırmızı olurdu ve buna izin yoktur. Demek ki $a \ne b$ olmak üzere $R_2 = \{a\}$ ve $R_3 = \{b\}$. $a$'yı içermeyen bütün ikililer ve $b$'yi içermeyen bütün ikililer kırmızıdır. Geriye yalnızca $\{a, b\}$ kalır ve o mavi olmalıdır. Ters yönde, bu biçimdeki bir boyamanın 2'yi ya da 3'ü içeren homojen bir üçlüsü yoktur ve $\{4, 5, 6, 7\}$ iki renklidir. Demek ki kötüdür.
:::

::: solution exr:indp-lean-values
Aşağıdaki dosya Lean 4 ve Mathlib ile kontrol edildi. İçinde `sorry` yoktur ve yalnızca Lean'in standart aksiyomlarını kullanır. Artırma için özyineleme basamakların ve üslerin içine girer. Lean'in bittiğini hemen görmesi için ona derinlik için bir sınır veririz. $2n$ sınırı 2'den başlayarak her taban için yeterince büyüktür. $n$'nin $i$ üssünde 0'dan farklı bir basamağı varsa $n \ge 2^i$'dir. Özyineleme bu basamağa ve üssüne gelmek için $i + 1$ çağrı, $i$'nin artırması için de en çok $2i$ çağrı daha gerektirir. Ve $3i + 1 \le 2 \cdot 2^i \le 2n$.

```lean
import Mathlib.Data.Nat.Notation

/-- The second argument is a limit for the depth of the recursion. The digits of `n` in base `b`
stand at the exponents `i`, `i + 1`, and so on. -/
def bumpFrom (b : ℕ) : ℕ → ℕ → ℕ → ℕ
  | 0, _, _ => 0
  | d + 1, n, i =>
    if n = 0 then 0
    else n % b * (b + 1) ^ bumpFrom b d i 0 + bumpFrom b d (n / b) (i + 1)

def bump (b n : ℕ) : ℕ := bumpFrom b (2 * n) n 0

/-- The first `k` terms of the sequence from `m` in base `b`. -/
def goodstein : ℕ → ℕ → ℕ → List ℕ
  | 0, _, _ => []
  | k + 1, b, m => m :: goodstein k (b + 1) (bump b m - 1)

example : goodstein 8 2 4 = [4, 26, 41, 60, 83, 109, 139, 173] := by decide

example : goodstein 6 2 3 = [3, 3, 3, 2, 1, 0] := by decide

example : bump 2 100 = 3 ^ (3 ^ 3 + 3) + 3 ^ (3 ^ 3 + 1) + 3 ^ 3 := by decide

theorem bumpFrom_zero (b d i : ℕ) : bumpFrom b d 0 i = 0 := by
  cases d <;> simp [bumpFrom]

theorem bump_of_lt {b n : ℕ} (h : n < b) : bump b n = n := by
  cases n with
  | zero => exact bumpFrom_zero b _ 0
  | succ n =>
    have e : 2 * (n + 1) = 2 * n + 1 + 1 := by omega
    simp [bump, e, bumpFrom, Nat.mod_eq_of_lt h, Nat.div_eq_of_lt h]
```
:::

::: solution exr:indp-square-by-hand

1. $x$ tabanında terim $M + x$'tir; burada $M$, $\gamma$'ya aittir. Sonraki terim $x + 1$ tabanında $M' + x$'tir; burada $M'$, $M$'den artırmayla gelir ve şimdi $x$ bir basamaktır. $x$ adım daha sonra basamak 0'dır. Demek ki $\gamma$ ordinali $x + 1 + x = 2x + 1$ tabanında gelir.
2. 1\. maddeyi $e$ kez uygularız ve her seferinde $x + 1$ iki katına çıkar. Demek ki $\gamma$, $2^e (x + 1) - 1$ tabanında gelir.
3. $x$ tabanında terim $M + x^2$'dir. Sonraki terim $x + 1$ tabanında $M' + (x + 1)^2 - 1 = M' + x (x + 1) + x$'tir. Ordinali $\gamma + \omega \cdot x + x$'tir. $x$ adım sonra $x$ basamağı tükenir ve $2x + 1$ tabanında ordinal $\gamma + \omega \cdot x$'tir. 2. madde gereğince $\gamma$, $2^x (2x + 2) - 1 = 2^{x + 1}(x + 1) - 1$ tabanında gelir.
4. 3 tabanındaki 26 sayısının ordinali $\omega^2 \cdot 2 + \omega \cdot 2 + 2$'dir. İki adım sonra basamak tükenir ve 5 tabanında $\omega^2 \cdot 2 + \omega \cdot 2$ elde ederiz. 1. madde gereğince $\omega^2 \cdot 2 + \omega$ 11 tabanında, $\omega^2 \cdot 2$ ise 23 tabanında gelir. 3. madde gereğince $\omega^2$'nin geldiği taban
$$ 2^{24} \cdot 24 - 1 = 3 \cdot 2^{27} - 1 = 402\,653\,183 , $$
   ve 0'ın geldiği taban
$$ 2^{402\,653\,184} \cdot 402\,653\,184 - 1 = 3 \cdot 2^{27} \cdot 2^{402\,653\,184} - 1 = 3 \cdot 2^{402\,653\,211} - 1 . $$
:::

::: solution exr:indp-ph-pairs

1. @thm:indp-paris-harrington-true teoreminin ispatındaki “zengin” sözcüğü, sonlu boyamaların kod numaraları hakkında bir formül olarak yazılabilir. O ispatın 2. adımı sonlu sayıda $M_f$ sayısı için sınırlar kullanır. $\mathsf{PA}$ ortak bir sınırı @exr:indp-pigeonhole-formulas alıştırmasındaki gibi bir tümevarımla bulur. Demek ki $\mathsf{PA}$, $n$ için zengin bir boyama olduğunu ve $N$ için her zengin boyamanın $N + 1$ için zengin bir genişlemesi olduğunu ispatlar. $s$, şöyle bir $(f_n, \dots, f_N)$ dizisi olsun: $f_n$, $n$ için kod numarası en küçük olan zengin boyamadır ve her $f_{i + 1}$, $f_i$'nin kod numarası en küçük olan zengin genişlemesidir. $N$ üzerinde tümevarımla, tam olarak bir böyle dizi vardır. $F(x, y, i)$ şunu söylesin: $N = y$ olan dizide son boyama, $x < y$ olmak üzere, $\{x, y\}$ ikilisine $i$ rengini verir. İstenen formül budur.
2. Sonlu bir $x_0, c_0, x_1, c_1, \dots, x_{i - 1}, c_{i - 1}$ listesi şu kümeyi betimler:
$$ X_i = \{ x \ge n : x > x_j \text{ ve } F(x_j, x, c_j) \text{ şunlar için: bütün } j < i \} . $$
   $P(s)$ şunu söylesin: $s$ böyle bir listedir, her $x_j$, $X_j$'nin en küçük elemanıdır ve $c_j$, $X_{j + 1}$'in sınırsız olduğu en küçük renktir. $i$ üzerinde tümevarımla, $i$ ikilisi olan tam olarak bir böyle liste bulunduğunu ve onun $X_i$ kümesinin sınırsız olduğunu gösteririz. $X_i$ sınırsızsa $x_i$ onun en küçük elemanı olsun. $X_i$'nin daha büyük $x$ elemanları $\{x_i, x\}$'in rengiyle boyanır. @exr:indp-pigeonhole-formulas gereğince en az bir renk, bunların sınırsız bir kümesinde görülür. Tümevarımın formülü sabittir ve $F$ ile “sınırsız” sözcüğünü içerir.
3. $x_i$ sayıları sınırsız bir küme oluşturur ve $x_i$'nin rengi $c_i$'dir. @exr:indp-pigeonhole-formulas gereğince öyle bir $d$ rengi vardır ki $c_i = d$ olan $x_i$'ler sınırsızdır. Böyle sayıların bütün ikililerinin rengi $d$'dir. $a$ en küçüğü, $H'$ de bunların ilk $\max(a, m, 1)$ tanesinin kümesi olsun. Tümevarımla bu sonlu küme bir kod numarası olarak vardır. Görece büyüktür, en az $m$ elemanı vardır ve $F$'nin $N = \max H'$'ye kısıtlaması için homojendir. Bu bir çelişkidir, çünkü kısıtlama kötüdür.

   Sabit bir $k$ için bu türden $k - 1$ tur kullanılır ve her tur formülleri uzatır. Bütün $k$ için birlikte, tümevarım için ortak bir formül yoktur. Ortak bir ispat olsaydı bu, @thm:indp-paris-harrington teoremine aykırı olarak, Paris-Harrington ilkesinin bir ispatı olurdu.
:::

::: solution exr:indp-ph-goodstein

1. @prop:indp-each-start önermesinin ispatındaki, bir adım hakkındaki olgular gereğince $B_b$ artandır: $m \le m'$ ise artırılmış iki sayının $b + 1$ tabanındaki ordinalleri $\hat{o}(b, m) \preceq \hat{o}(b, m')$ olur ve böylece $B_b(m) \le B_b(m')$. $x \mathbin{\dot{-}} 1$ fonksiyonu da artandır. İddia $j$ üzerinde tümevarımla çıkar.
2. $\alpha_x$, bütün $x \ge n$ için $x$ tabanındaki terimin kodu olsun. Varsayım gereğince hiçbir terim 0 değildir. Demek ki $\mathsf{PA}$, bir adım hakkındaki olgularla, bütün $x \ge n$ için $\alpha_{x + 1} \prec \alpha_x$ olduğunu ispatlar. $m$ üzerinde tümevarımla $\hat{o}(x, m)$'deki bütün katsayılar $x$'ten küçüktür ve $d$ üzerinde tümevarımla başlangıçtaki kod $e_d$'dir. Her $M$ için $\{n + 1, \dots, M\}$'nin $d + 2$ elemanlı alt kümelerinin boyaması elimizdedir ve bir kod numarası vardır. $\delta$ ve $K$ fonksiyonları ilkel özyinelemelidir, (D1) ve (D2) de karşılaştırmanın tanımından çıkar (@prop:onot-arithmetization). Lemmanın ispatı, 2. adımın iddiası için, yalnızca sınırlı niceleyicileri olan bir formülle $r$ üzerinde bir tümevarım kullanır. “Kesin artar” için ve katsayılar için $j$ üzerinde tümevarımlar kullanır. Bir de $q + 1$ farklı sayının hepsinin $q$'dan küçük olamayacağını kullanır. Bunların hepsi $\mathsf{PA}$'dadır. Kodların iyi sıralı olduğu hiçbir yerde kullanılmaz. Metinde bu yalnızca $L$ son tabanını vermişti ve burada son taban yoktur.
3. İlke gereğince şunu sağlayan bir $N$ vardır:
$$ [n + 1 + 2d, \; N] \to_* (d + 3)^{d + 2}_{c} , \qquad c = 3^d . $$
   $N$'yi istediğimiz kadar büyük alabiliriz, bu yüzden $M = N - 2d > n$ olsun. $\{n + 1 + 2d, \dots, N\}$'nin $d + 2$ elemanlı alt kümelerini kaydırılmış boyamayla boyayın. @eq:indp-too-short gereğince en az $d + 2$ elemanlı homojen bir küme görece büyük değildir. Bu, $N$'nin seçimiyle çelişir.
4. $m$ herhangi bir sayı olsun. $E(2, d)$ sayısı $d + 1$ ikiden oluşan bir kuledir, demek ki $E(2, d) \ge m$ olan bir $d \ge 1$ vardır. 3. madde gereğince $G(2, E(2, d), j) = 0$ olan bir $j$ vardır. 1. madde gereğince $g(m, j) = G(2, m, j) = 0$ olur. Demek ki ilkeyle birlikte $\mathsf{PA}$, @eq:indp-goodstein cümlesini ispatlar. $\mathsf{PA}$ ilkeyi ispatlasaydı, @thm:indp-goodstein teoremine aykırı olarak, @eq:indp-goodstein cümlesini ispatlardı.
:::
