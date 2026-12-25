---
title: Basit halkalar
source: content/A6-modules/11-artin-wedderburn/02-artw-simple-rings.md
source_hash: "a0d360fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir matris halkasının iki yanlı idealleri

$M_2(\mathbb{Z})$ içinde, elemanları çift olan matrisler $M_2(2\mathbb{Z})$ iki yanlı idealini oluşturur. Demek ki $M_2(\mathbb{Z})$ basit değildir. @prop:artw-matrix-ideals gereğince $M_2(\mathbb{Z})$ halkasının iki yanlı idealleri tam olarak $M_2(n\mathbb{Z})$ idealleridir. @thm:artw-matrix-simple ispatı burada uygulanamaz, çünkü $a_{kl}$ elemanı $\mathbb{Z}$ üzerinde tersinir değildir.

::: proposition prop:artw-matrix-ideals (Bir matris halkasının iki yanlı idealleri)
$R$ bir halka ve $n \geq 1$ olsun. $M_n(R)$ halkasının iki yanlı idealleri, $I$, $R$ halkasının bir iki yanlı ideali olmak üzere, $M_n(I)$ kümeleridir ve farklı $I$ idealleri farklı idealler verir. Özel olarak $M_n(R)$ ancak ve ancak $R$ basit ise basittir.
:::

::: proof
$R$ halkasının bir iki yanlı ideali $I$ için $M_n(I)$ kümesi toplama altında kapalıdır ve $BA$ ile $AB$ matrislerinin elemanları, bir çarpanı $I$ içinde olan çarpımların toplamlarıdır. Dolayısıyla $M_n(I)$ bir iki yanlı idealdir. $M_n(I)$ ideali, $I$ idealini $(1, 1)$ elemanlarının kümesi olarak belirler.

$J$, $M_n(R)$ halkasının bir iki yanlı ideali olsun ve $I = \{ a \in R : a E_{11} \in J \}$ alalım. $(rE_{11})(aE_{11})(sE_{11}) = ras E_{11}$ olduğundan $I$ bir iki yanlı idealdir. $A \in J$ için
$$ E_{1k} \, A \, E_{l1} = a_{kl} E_{11} \in J , $$
olur. Böylece $A$ matrisinin her elemanı $I$ içindedir ve $J \subseteq M_n(I)$ elde edilir. Tersine, $A \in M_n(I)$ için $A = \sum_{k,l} E_{k1}(a_{kl} E_{11}) E_{1l}$ toplamının her terimi $J$ içindedir, dolayısıyla $M_n(I) \subseteq J$ olur.
:::

::: lean prop:artw-matrix-ideals
:::

Böylece $M_2(\mathbb{Z})$ halkasının iki yanlı idealleri $n \geq 0$ için $M_2(n\mathbb{Z})$ idealleridir ve $\mathbb{Z}$ halkasının idealleri gibi sıralanırlar (@fig:artw-two-sided). Sol idealler çok daha fazladır. Satırları $\mathbb{Z} \cdot (1, 2)$ içinde olan matrisler, @prop:artw-left-ideals içindeki argümanla bir sol ideal oluşturur ve bu ideal $M_2(I)$ biçiminde değildir.

::: figure fig:artw-two-sided {fig=a6-artw-two-sided width=0.9}
$\mathbb{Z}$'nin $12\mathbb{Z}$'yi içeren idealleri ve $M_2(\mathbb{Z})$'nin $M_2(12\mathbb{Z})$'yi içeren iki yanlı idealleri. Bir çizgi, her ideali içindeki en büyük ideallere bağlar. @prop:artw-matrix-ideals içindeki $I \mapsto M_2(I)$ dönüşümü iki diyagramı eşleştirir.
:::

## Weyl cebiri

Basit bir halka Artin halkası olmak zorunda değildir. $k$, karakteristiği $0$ olan bir cisim olsun ve $A_1 = A_1(k)$, @def:lmod-weyl-algebra içindeki, $\partial X - X \partial = 1$ bağıntısıyla (@eq:lmod-weyl) $X$ ve $\partial$ tarafından üretilen Weyl cebiri olsun. $k[x]$ halkasının $x^m$ tabanında $X$ operatörü bir basamak yukarı çıkar, $\partial$ operatörü ise $m$ çarpanıyla bir basamak aşağı iner (@fig:artw-weyl).

::: figure fig:artw-weyl {fig=a6-artw-weyl width=0.9}
$X$ ve $\partial$ operatörlerinin $1, x, \dots, x^4$ üzerindeki etkisi. Sağa doğru her ok $x$ ile çarpmadır. Sola doğru her ok türevdir; $x^m$ ifadesini $m x^{m-1}$ ifadesine götürür ve etiketi $m$'dir. Karakteristik $0$ iken hiçbir etiket $0$ değildir, dolayısıyla $\partial^m x^m = m!$ sıfırdan farklı bir sabittir.
:::

$A_1$ cebirinin her elemanının $P = \sum_{i=0}^{m} f_i(x) \partial^i$ biçiminde tek bir yazılışı vardır. Böyle bir toplam operatör olarak $0$ ise, $f_i \neq 0$ olacak en küçük $i$ değerini alın ve toplamı $x^i$ üzerine uygulayın. Sonuç $i! \, f_i(x) = 0$ olur ve bu bir çelişkidir. $f_m \neq 0$ iken $m$ sayısına $P$ elemanının mertebesi denir. $i$ üzerinden tümevarımla @eq:lmod-weyl bağıntısı şunu verir:
$$ \partial^i X - X \partial^i = i \, \partial^{i-1} . $$ {#eq:artw-weyl-commutator}

::: proposition prop:artw-weyl-simple (Weyl cebiri basittir ve Artin halkası değildir) {lean="none: the proof needs the Weyl algebra as a ring of operators on polynomials and a long commutator argument, which are not in Lean yet"}
$k$, karakteristiği $0$ olan bir cisim olsun. O zaman $A_1(k)$ basit bir halkadır ve ne sol Artin halkasıdır ne de bir bölme halkası üzerinde bir matris halkasıdır.
:::

::: proof
$J \neq 0$ bir iki yanlı ideal olsun ve $P = \sum_{i \leq m} f_i \partial^i \in J$, en küçük $m$ mertebeli sıfırdan farklı bir eleman olsun. $f_i$ polinomları $X$ ile değişmelidir, dolayısıyla @eq:artw-weyl-commutator gereğince
$$ PX - XP = \sum_{i=1}^{m} i \, f_i \, \partial^{i-1} \in J . $$
$m \geq 1$ ise bu elemanın mertebesi $m - 1$ olur, çünkü karakteristik $0$ iken $m f_m \neq 0$ olur. Bu, $m$ seçimiyle çelişir. Demek ki $m = 0$ ve $P = f(x)$ sıfırdan farklı bir polinomdur. Operatör olarak $\partial f - f \partial = f'$ olur, çünkü $(fg)' - fg' = f'g$. Bu komütatörü $\deg f$ kez alın. Sonuç $J$ içinde sıfırdan farklı bir sabittir, dolayısıyla $J = A_1$.

$A_1 \partial \supseteq A_1 \partial^2 \supseteq \cdots$ sol ideal zinciri kesin azalandır. $\partial^m = Q \partial^{m+1}$ olsaydı iki tarafı $x^m$ üzerine uygulardık: sol taraf $m!$, sağ taraf $0$ verirdi. Demek ki $A_1$ sol Artin halkası değildir ve @thm:artw-matrix-simple gereğince bir bölme halkası üzerinde matris halkası da değildir.
:::

Karakteristik $p$ iken ispat, @fig:artw-weyl içindeki $p$ etiketinde bozulur ve neyin yanlış gittiğini @exr:artw-weyl-char-p alıştırması gösterir.

## Minimal sol ideali olan basit halkalar

Bir minimal sol ideali olan basit bir halka, bu idealin kopyalarından kurulur. Bu, bir sonraki kısmın ilk adımıdır.

::: lemma lem:artw-minimal-semisimple (Minimal sol ideali olan basit bir halka)
$R$, bir minimal sol ideali $L$ olan basit bir halka olsun. O zaman $R$ yarı basit bir halkadır, bir $n \geq 1$ için ${}_R R \cong L^n$ olur ve her basit sol $R$-modül $L$ ile izomorftur.
:::

::: proof
$r \in R$ için $L \to R$, $x \mapsto xr$ dönüşümü, görüntüsü $Lr$ olan bir sol modül dönüşümüdür. $L$ basit olduğundan çekirdeği $0$ ya da $L$'dir. Demek ki $Lr$ ya $0$'dır ya da $L$ ile izomorftur. $\sum_{r \in R} Lr$ toplamı bir sol idealdir ve $(Lr)s = L(rs)$ olduğundan sağdan çarpma altında kapalıdır. Dolayısıyla bir iki yanlı idealdir. $L = L \cdot 1 \neq 0$ idealini içerir, o hâlde $R$ halkasına eşittir. Böylece ${}_R R$, her biri $L$ ile izomorf olan basit alt modüllerin toplamıdır ve $R$ yarı basittir. @thm:ssm-equivalent ve @cor:ssm-ring-finite gereğince $R$, bazı $Lr$ alt modüllerinin sonlu bir direkt toplamıdır, yani $R \cong L^n$. Son iddia @cor:ssm-ring-finite sonucudur.
:::

::: lean lem:artw-minimal-semisimple
:::

::: check chk:artw-simple-rings
1. $\begin{bmatrix} 6 & 0 \\ 0 & 9 \end{bmatrix}$ matrisinin $M_2(\mathbb{Z})$ içinde ürettiği iki yanlı ideali bulun.
2. $M_3(\mathbb{H})$ basit bir halka mıdır? $M_2(\mathbb{Z}/4)$ basit midir?
3. $A_1(k)$ halkasının basit olduğunun ispatı $\operatorname{char} k = 0$ koşulunu nerede kullanır?
:::
