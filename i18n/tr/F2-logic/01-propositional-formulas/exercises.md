---
title: Alıştırmalar
source: content/F2-logic/01-propositional-formulas/exercises.md
source_hash: "091b02b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:plf-is-formula {level=1}
Bu dizgilerden hangileri formüldür? Her formül için bir kuruluş dizisi verin. Formül olmayan her dizgi için nedenini, @lem:plf-forms ya da @lem:plf-parenthesis-count ile söyleyin.

1. $(p \wedge (q \vee r))$
2. $\neg (p) \to q$
3. $((p \to q))$
4. $(\neg p \leftrightarrow \neg \neg q)$
5. $(p \wedge q \wedge r)$
6. $\bot \bot$
:::

::: exercise exr:plf-trees {level=1}
Her formülün oluşum ağacını çizin ve ana bağlacını, derinliğini ve alt formül sayısını verin.

1. $((p \to q) \wedge (q \to p))$
2. $\neg \neg (p \vee \neg q)$
3. $(((p \wedge q) \wedge r) \vee \neg (p \to \bot))$
:::

::: exercise exr:plf-evaluate {level=1}
$v(p) = 1$, $v(q) = 0$ ve $v(r) = 1$ olsun. Her formül için $\overline{v}(\varphi)$ değerini düğüm düğüm hesaplayın.

1. $((p \to q) \vee (q \to r))$
2. $\neg (p \leftrightarrow (q \vee \neg r))$
3. $(((p \wedge q) \to r) \leftrightarrow (p \to (q \to r)))$
:::

::: exercise exr:plf-tautologies {level=1}
Hangi formüllerin totoloji olduğuna bir doğruluk tablosuyla karar verin. Totoloji olmayan her formül için değeri 0 olan bir atama verin.

1. $p \to (q \to p)$
2. $((p \to q) \to p) \to p$
3. $(p \to q) \vee (q \to p)$
4. $(p \vee q) \to (p \wedge q)$
5. $\bot \to p$
6. $((p \to q) \wedge (q \to r)) \to (p \to r)$
:::

::: exercise exr:plf-smallest-set {level=2}
Bir $S$ dizgi kümesi, her değişkeni ve $\bot$ sembolünü içeriyorsa, ayrıca her $\sigma, \tau \in S$ ve her ikili bağlaç $\circ$ için $\neg \sigma \in S$ ve $(\sigma \circ \tau) \in S$ ise kapalı diyelim.

1. Formüller kümesinin kapalı olduğunu ve her kapalı kümenin bir alt kümesi olduğunu ispatlayın. Yani bu küme, bütün kapalı kümelerin kesişimidir.
2. Sol parantez sayısının ikili bağlaç bulunuş sayısına eşit olduğu dizgiler kümesinin kapalı olduğunu ispatlayın. Buradan $(p)$ ve $((p \wedge q))$ dizgilerinin formül olmadığını çıkarın.
:::

::: exercise exr:plf-recursion-parts {level=2}
@thm:plf-recursion-formulas teoreminin, kuralların parçaların kendisini kullanabildiği şu biçimini ispatlayın. $a$ orada olduğu gibi olsun. $h_\neg$ ve $h_\circ$, her $\psi$, $\chi$ formülü ve her $x, y \in X$ için $h_\neg(\psi, x) \in X$ ve $h_\circ(\psi, \chi, x, y) \in X$ olan fonksiyonlar olsun. O zaman $F(\alpha) = a(\alpha)$, $F(\neg \psi) = h_\neg(\psi, F(\psi))$ ve $F((\psi \circ \chi)) = h_\circ(\psi, \chi, F(\psi), F(\chi))$ koşullarını sağlayan tek bir $F$ vardır. (Teoremi $(\varphi, x)$ ikililerinin kümesindeki değerlerle uygulayın.) $\operatorname{Sub}$ fonksiyonunun böyle bir özyinelemeyle tanımlandığını kontrol edin.
:::

::: exercise exr:plf-consequence-both {level=2}
$\Gamma$ ve $\Delta$ formül kümeleri olsun.

1. $\Gamma \models \varphi$ ve $\Gamma \models \neg \varphi$ bağıntılarının ikisinin birden ancak ve ancak $\Gamma$ sağlanamazsa sağlandığını ispatlayın.
2. $\Gamma \subseteq \Delta$ ve $\Gamma \models \varphi$ ise $\Delta \models \varphi$ olduğunu ispatlayın.
3. $\Gamma \models \varphi$ ve $\Gamma \cup \{\varphi\} \models \psi$ ise $\Gamma \models \psi$ olduğunu ispatlayın.
4. $\Gamma \models \varphi \wedge \psi$ bağıntısının ancak ve ancak $\Gamma \models \varphi$ ve $\Gamma \models \psi$ ise sağlandığını ispatlayın. $\Gamma \models \varphi \vee \psi$ bağıntısının $\Gamma \models \varphi$ ya da $\Gamma \models \psi$ sonucunu vermediğini bir örnekle gösterin.
:::

::: exercise exr:plf-depth {level=2}
$\varphi$ formülünün uzunluğu $\ell$, derinliği $d$ olsun.

1. $\ell \leq 2^{d+2} - 3$ olduğunu ispatlayın.
2. $d \leq \ell - 1$ olduğunu ispatlayın.
3. Her $d$ için, 1. maddede eşitlik sağlayan bir formül ve 2. maddede eşitlik sağlayan bir formül bulun.
:::

::: exercise exr:plf-equivalences {level=2}
1-3 numaralı denklikleri tablolarla ya da @sec:plf-substitution kısmındaki gibi bir değiştirme zinciriyle ispatlayın, 4'ün doğru olmadığını gösterin.

1. $p \leftrightarrow q \equiv (p \to q) \wedge (q \to p)$
2. $\neg (p \leftrightarrow q) \equiv p \leftrightarrow \neg q$
3. $(p \leftrightarrow q) \leftrightarrow r \equiv p \leftrightarrow (q \leftrightarrow r)$
4. $p \to (q \to r) \equiv (p \to q) \to r$
:::

::: exercise exr:plf-count-neg-and {level=2}
$N_k$, $p$ ve $q$ değişkenlerinden, $\neg$ ve $\wedge$ bağlaçlarıyla, toplam $k$ bağlaç bulunuşu olacak biçimde kurulan formüllerin sayısı olsun. $N_0 = 2$ ve $k \geq 1$ için $N_k = N_{k-1} + \sum_{i=0}^{k-1} N_i N_{k-1-i}$ olduğunu ispatlayın ve $N_1, \dots, N_4$ değerlerini hesaplayın.
:::

::: exercise exr:plf-readability-by-count {level=3}
$\varphi = (\psi \circ \chi)$ bir formül olsun. $\varphi$ içindeki bir ikili bağlaç bulunuşunun sayısı $c(\tau)$ olsun. Burada $\tau$, $\varphi$ içinde o bulunuştan önceki parçadır.

1. Ana bağlaç $\circ$ için sayının 1 olduğunu ve $\varphi$ içindeki her diğer ikili bağlacın sayısının en az 2 olduğunu ispatlayın.
2. @cor:plf-no-prefix olmadan @thm:plf-unique-readability teoremini yeniden çıkarın.
3. Bir formülün ana bağlacını soldan sağa tek bir geçişle bulan bir algoritma tanımlayın.
:::

::: exercise exr:plf-replacement-direct {level=3}
@prop:plf-replacement önermesini, @lem:plf-substitution-values olmadan, doğrudan $\chi$ üzerinde tümevarımla ispatlayın. Sonra daha güçlü bir biçimini ispatlayın: $\Gamma \models \psi \leftrightarrow \psi'$ ise $\Gamma \models \chi[\psi/p] \leftrightarrow \chi[\psi'/p]$.
:::

::: exercise exr:plf-polish {level=3}
Her değişkene ve $\bot$ sembolüne 1, $\neg$ sembolüne 0, her ikili bağlaca $-1$ ağırlığını verin. Bir dizginin ağırlığı, sembollerinin ağırlıklarının toplamıdır.

1. Her formülün Polonya biçiminin ağırlığının 1 olduğunu ve boş olmayan her öz başlangıç diliminin ağırlığının en çok 0 olduğunu ispatlayın.
2. Bir Polonya biçiminin hiçbir öz başlangıç diliminin Polonya biçimi olmadığını ispatlayın ve buradan Polonya biçimleri için tek türlü okunabilirliği çıkarın.
3. Madde 1'in karşıtını ispatlayın: ağırlığı 1 olan ve boş olmayan her öz başlangıç diliminin ağırlığı en çok 0 olan, bu sembollerden oluşan her boş olmayan dizgi bir formülün Polonya biçimidir.
:::

::: exercise exr:plf-catalan {level=3}
$T_n$, @prop:plf-catalan önermesindeki gibi olsun. $T_n$ ile sayılan bir formülün Polonya biçimi, bir sırayla dizilmiş $n$ tane $\wedge$ ve $n + 1$ tane $p$ sembolünden oluşur.

1. @exr:plf-polish alıştırmasını kullanarak $T_n$ sayısının, boş olmayan öz başlangıç dilimlerinin ağırlığı en çok 0 olan, $n$ tane $\wedge$ ve $n + 1$ tane $p$ sembolünden oluşan dizgilerin sayısı olduğunu gösterin.
2. $n$ tane $\wedge$ ve $n + 1$ tane $p$ sembolünden oluşan herhangi bir dizgi alın. Bu dizginin $2n + 1$ döndürmesinden (son bir parçayı öne taşıyın) tek birinin 1. maddedeki özelliğe sahip olduğunu ispatlayın.
3. $T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{1}{n+1} \binom{2n}{n}$ olduğunu çıkarın.
:::

::: exercise exr:plf-iff-parity {level=3}
$\varphi$, içinde yalnızca değişkenlerin, $\neg$ ve $\leftrightarrow$ sembollerinin bulunduğu bir formül olsun.

1. $\varphi$ üzerinde tümevarımla, her $v$ ataması için $\overline{v}(\varphi) \equiv c + \sum_p n_p v(p) \pmod 2$ olduğunu ispatlayın. Burada $n_p$, $p$ değişkeninin $\varphi$ içindeki bulunuş sayısıdır ve $c$, $\neg$ ile $\leftrightarrow$ sembollerinin bulunuş sayısıdır.
2. $\varphi$ formülünün ancak ve ancak her değişken $\varphi$ içinde çift sayıda bulunuyorsa ve $\neg$ sembolü de çift sayıda bulunuyorsa bir totoloji olduğunu çıkarın.
3. $((p \leftrightarrow q) \leftrightarrow (q \leftrightarrow p))$ bir totoloji midir? $(p \leftrightarrow (\neg p \leftrightarrow q))$ bir totoloji midir?
:::

::: exercise exr:plf-post {level=4 source=post1921}
Emil Post, *Principia Mathematica* kitabının önerme kısmını inceledi. Bu kısmın formülleri $\neg$ ve $\vee$ kullanır ve $\varphi \to \psi$, $\neg \varphi \vee \psi$ için bir kısaltmadır. Teoremler, beş aksiyomdan iki kuralla türetilen formüllerdir. Aksiyomlar şunlardır:
$$ \begin{gathered} (p \vee p) \to p, \quad q \to (p \vee q), \quad (p \vee q) \to (q \vee p), \\ (p \vee (q \vee r)) \to (q \vee (p \vee r)), \quad (q \to r) \to ((p \vee q) \to (p \vee r)) . \end{gathered} $$
Kurallar yerine koyma ($\varphi$ formülünden $\varphi[\psi/p]$ türetilir) ve modus ponens'tir ($\varphi$ ve $\varphi \to \psi$ formüllerinden $\psi$ türetilir).

1. Her aksiyomun bir totoloji olduğunu ispatlayın.
2. Her teoremin bir totoloji olduğunu, bir türetimin uzunluğu üzerinde tümevarımla ispatlayın.
3. Sistemin tutarlı olduğunu çıkarın: hiçbir $\varphi$ formülü için hem $\varphi$ hem $\neg \varphi$ teoremler arasında değildir. Ayrıca $p$ formülünün bir teorem olmadığını gösterin.
:::

::: exercise exr:plf-frege {level=4 source=frege1879}
Gottlob Frege'nin *Begriffsschrift* kitabı formülleri iki boyutlu yazdı. “$B$ ise $A$” ifadesi, $A$ yatay bir çizgi üzerinde, $B$ ise ona dikey bir çizgiyle bağlanan daha alttaki bir çizgi üzerinde olacak biçimde çizilir. Bir çizginin altındaki küçük dikey çizgi, ardından gelen ifadeyi değiller. Kitabın önerme aksiyomları bizim gösterimimizle şunlardır: $a \to (b \to a)$; $(c \to (b \to a)) \to ((c \to b) \to (c \to a))$; $(d \to (b \to a)) \to (b \to (d \to a))$; $(b \to a) \to (\neg a \to \neg b)$; $\neg \neg a \to a$; ve $a \to \neg \neg a$.

1. Altı aksiyomun totoloji olduğunu ispatlayın.
2. Frege'nin bir formül çizimi, yan yatırılmış bir ağaçtır. Gösteriminin neden parantez gerektirmediğini açıklayın.
3. $\neg$, $\wedge$, $\vee$, $\to$ ve $\leftrightarrow$ ile yazılmış her formülün, $\neg$ ve $\to$ ile yazılmış bir formüle denk olduğunu gösterin. Böylece Frege'nin iki bağlacı hiçbir şey kaybettirmez.
:::

::: exercise exr:plf-compute-table {level=2 compute=true}
Dizgi olarak verilen bir formülün doğruluk tablosunu yazdırmak için examples/F2/formula paketini kullanın ya da kendi okuyucunuzu yazın.

1. @exr:plf-tautologies alıştırmasındaki formüllerin tablolarını yazdırın ve cevaplarınızı kontrol edin.
2. $\varphi_n = ((\dots((p_1 \leftrightarrow p_2) \leftrightarrow p_3) \dots) \leftrightarrow p_n)$ olsun. $n = 1, \dots, 12$ için değeri 1 olan satırları sayın ve sayıları @exr:plf-iff-parity ile açıklayın.
3. $\varphi_n$ tablosunun süresini $n = 16, 18, 20, 22$ için ölçün ve $n = 40$ için süreyi tahmin edin.
:::
