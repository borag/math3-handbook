---
title: Bol bağıntılar için teorem
source: content/G9-differential-topology/11-immersions-h-principle/06-hpri-ample.md
source_hash: "267d90f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Oluklama, türevi tek bir yönde onarır. Bu kısım onu önce koordinatlara birer birer, sonra haritalara birer birer uygular. Sonuç, ilmeklere yeterince yer bırakan bütün bağıntılar üzerine bir teoremdir.

## Bol bağıntılar

::: definition def:hpri-ample (Bol bağıntı) {lean="none: Mathlib has no jets and no ample relations; the Lean project on the sphere eversion defines them outside of Mathlib"}
$\mathcal{R} \subseteq J^1(M, N)$ olsun. $x \in M$ ve $y \in N$ olsun, $L \colon T_xM \to T_yN$ doğrusal olsun, $H \subset T_xM$ bir hiperdüzlem olsun ve $v \in T_xM$, $H$'nin dışında bir vektör olsun. $\mathcal{R}(L, H, v)$ *dilimi*, şu özelliği taşıyan bütün $w \in T_yN$ vektörlerinin kümesidir: $L'|_H = L|_H$ ve $L'(v) = w$ koşullarını sağlayan $L'$ doğrusal dönüşümü için $(x, y, L') \in \mathcal{R}$ olur.

Bütün bu veriler için $\mathcal{R}(L, H, v)$ diliminin her bileşeninin dışbükey örtüsü $T_yN$'nin tamamı ise $\mathcal{R}$ bağıntısı bir **bol bağıntı**dır (ample relation). Boş bir dilimin bileşeni yoktur, bu yüzden boş dilime izin verilir.
:::

Dilim yalnızca $L|_H$'ye bağlıdır. $v$'nin seçimi önemli değildir. $H$'nin dışındaki başka bir vektör, $a \neq 0$ ve $z \in H$ olmak üzere $v' = av + z$ biçimindedir ve $L'(v') = a L'(v) + L(z)$ olur. Böylece $v'$ için dilim, $v$ için dilimin $w \mapsto aw + L(z)$ birebir örten afin dönüşümü altındaki görüntüsüdür. Bu dönüşüm bileşenleri bileşenlere, dışbükey örtüleri dışbükey örtülere götürür.

::: example ex:hpri-slices (Üç dilim)
@fig:hpri-ample üç dilim gösteriyor.

- Bir eğrinin düzleme daldırmaları, $m = 1$ ve $n = 2$. Burada $H = \{0\}$ olur ve dilim $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ kümesidir. Bu küme bağlantılıdır ve örtüsü düzlemdir.
- Bir yüzeyin uzaya daldırmaları, $m = 2$ ve $n = 3$. $L$, $H$ doğrusu üzerinde birebir ise dilim, $L(H)$ doğrusunun $\mathbb{R}^3$ içindeki tümleyenidir. Bu küme bağlantılıdır ve örtüsü $\mathbb{R}^3$'tür.
- Bir yüzeyin düzleme daldırmaları, $m = n = 2$. Dilim, bir doğrunun $\mathbb{R}^2$ içindeki tümleyenidir. İki bileşeni vardır ve her biri bir yarı düzlemdir ve kendi örtüsüdür. Bu yüzden bu bağıntı bol değildir.

Çember üzerinde $f' \neq 0$ koşulunu sağlayan fonksiyonlar için dilim $\mathbb{R} \setminus \{0\}$ kümesidir ve bileşenleri iki yarı doğrudur. Bu bağıntı da bol değildir.
:::

::: figure fig:hpri-ample {fig=g9-hpri-ample width=1.0}
Daldırma bağıntısının üç dilimi. (a) Düzlemdeki bir eğri için dilim, bir noktası çıkarılmış düzlemdir: bol. (b) Uzaydaki bir yüzey için dilim, bir doğrusu çıkarılmış uzaydır: bol. (c) Düzlemdeki bir yüzey için dilim, bir doğrusu çıkarılmış düzlemdir. İki yarı düzlem dışbükeydir, bu yüzden bağıntı bol değildir.
:::

## Teorem

::: theorem thm:hpri-ample (Açık bol bağıntılar için h-ilkesi) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
$P$, $M$ ve $N$ sınırı olmayan, kompakt olan ya da olmayan manifoldlar olsun; burada $N$, bir $\mathbb{R}^K$'nin altmanifoldudur ve alt küme olarak kapalıdır. $\mathcal{R} \subseteq J^1(M, N)$ açık ve bol olsun. $F_p = (f_p, A_p)$, $p \in P$, $\mathcal{R}$'nin biçimsel çözümlerinin $(p, x)$'e göre pürüzsüz bir ailesi olsun. $C \subseteq P \times M$ kapalı olsun ve $C$'nin bir komşuluğundaki bütün $(p, x)$ için $F_p$, $x$'te holonom olsun. $\delta \colon P \times M \to (0, \infty)$ sürekli olsun.

O zaman $p \in P$ ve $0 \leq t \leq 1$ için $\mathcal{R}$'nin $(p, x, t)$'ye göre pürüzsüz olan öyle $F_{p,t} = (f_{p,t}, A_{p,t})$ biçimsel çözümleri vardır ki

1. $F_{p,0} = F_p$ olur ve $F_{p,1}$ her $p$ için holonomdur;
2. bütün $t$ için ve $C$'nin bir komşuluğundaki bütün $(p, x)$ için $x$'te $F_{p,t} = F_p$ olur;
3. bütün $(p, x, t)$ için $|f_{p,t}(x) - f_p(x)| < \delta(p, x)$ olur.
:::

Demek ki açık bir bol bağıntı, h-ilkesini @def:hpri-h-principle içindeki bütün biçimleriyle sağlar. Bir bağıntıyı çözmenin bu yolu, Gromov'un **dışbükey integrasyon** (convex integration) yöntemidir [@gromov1973]. Tek bir biçimsel çözüm için $P$ olarak bir nokta alın. İspatın bir yerel adımı ve bir global adımı vardır. $Q = P \times M$'nin noktaları için $q = (p, x)$ yazarız ve aileyi, $A_q \colon T_xM \to T_{f(q)}N$ doğrusal dönüşümleriyle birlikte bir $f \colon Q \to N$ dönüşümü olarak görürüz. $P$ yönündeki türevlere hiçbir koşul konmaz.

::: proposition prop:hpri-local (Yerel adım) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion has a local statement of this kind outside of Mathlib"}
@thm:hpri-ample içindeki durumda $U \subseteq Q$ açık olsun ve $P$'nin bir haritası ile $M$'nin bir haritasının çarpımı olan bir haritası bulunsun. $f(U)$'nun $N$'nin bir haritasının tanım kümesinde kaldığını varsayalım. $K \subset U$ kompakt ve $\varepsilon > 0$ olsun. O zaman biçimsel çözüm ailelerinin $F^0 = F$ koşulunu sağlayan öyle bir $F^t = (f^t, A^t)$, $0 \leq t \leq 1$, homotopisi vardır ki

1. $F^1$, $C \cup K$ yakınındaki bütün noktalarda holonomdur;
2. bütün $t$ için, $C$ yakınında ve $U$'nun kompakt bir alt kümesinin dışında $F^t = F$ olur;
3. $|f^t - f| < \varepsilon$ olur.
:::

::: proof
*Plan.* Haritalarda $1, \dots, m$ yönlerini birer birer ele alırız. Her adımda, eski $A_j$ türevinden başlayan ve ortalaması $\partial_jf$ olan ilmekler alır ve oluklama yaparız. Doğrusal dönüşümlerin homotopisi ilmekler boyunca ilerler.

*Haritalarda.* Artık $U$, noktaları $q = (p, x)$ olan $\mathbb{R}^d \times \mathbb{R}^m$'nin açık bir alt kümesidir; $f$ ile $A$'nın $A_1, \dots, A_m$ sütunları da $U$'dan $\mathbb{R}^n$'ye pürüzsüz dönüşümlerdir. $(q, f(q), A(q))$ jetleri, yine $\mathcal{R}$ dediğimiz açık bir kümede bulunur. Holonom olmak, $i = 1, \dots, m$ için $A_i = \partial_i f$ demektir. Şu kompakt kümeleri seçelim:
$$ K = K_m \subset \operatorname{int} K_{m-1} \subset \dots \subset \operatorname{int} K_0 \subset K_0 \subset U . $$
$F = F^{(0)}$'dan $F^{(1)}$'e, $F^{(1)}$'den $F^{(2)}$'ye ve böylece $F^{(m)}$'ye kadar homotopiler kurarız. Bunlar $C$ yakınında ve $K_0$'ın dışında sabittir ve şu sağlanır:
$$ A^{(j)}_i = \partial_i f^{(j)} \quad \text{şunun yakınında: } K_j \text{, şu değerler için: } i = 1, \dots, j . $$ {#eq:hpri-induction}
$j = m$ için bu, $K$ yakınında birinci iddiadır. $C$ yakınında hiçbir şey değişmez, bu yüzden $F^{(m)}$ orada da holonomdur.

*$j$ adımı.* $F^{(j-1)}$ verilmiş olsun ve onun için $(f, A)$ yazalım. $q \in U$ için $\Omega_q$, şu özelliği taşıyan $w$ vektörlerinin kümesi olsun: $A(q)$'nun $A_j(q)$ sütunu yerine $w$ konunca $\mathcal{R}$'de bir jet elde edilir. Bu, $\mathcal{R}$'nin bir dilimidir; burada $H$, $i \neq j$ yönleri tarafından gerilir. $\Omega = \{(q, w) : w \in \Omega_q\}$ kümesi açıktır ve $b(q) = A_j(q) \in \Omega_q$ olur. $\mathcal{R}$ bol olduğundan, $b(q)$'nun $\Omega_q$ içindeki bileşeninin dışbükey örtüsü $\mathbb{R}^n$'dir. Bu yüzden örtü $g(q) = \partial_j f(q)$'yu içerir ve $C$ yakınında $g = b$ olur. @lem:hpri-loop gereğince $\Omega_q$ içinde, $(q, s)$'ye göre pürüzsüz olan ve şunları sağlayan $\gamma_q$ ilmekleri vardır:
$$ \gamma_q(0) = A_j(q), \qquad \overline{\gamma_q} = \partial_j f(q), \qquad \gamma_q \text{ sabittir, eğer } q \text{ şuna yakınsa: } C . $$
Kompakt destekleri $\operatorname{int} K_{j-1}$ içinde olan öyle $\chi_1, \chi \colon U \to [0, 1]$ pürüzsüz fonksiyonları seçelim ki $K_j$ yakınında $\chi_1 = 1$ ve $\chi_1$'in desteğinin yakınında $\chi = 1$ olsun. $f_N$, $\chi$ ile yapılan @eq:hpri-corrugation oluklaması olsun. $0 \leq t \leq 1$ için şöyle tanımlayalım:
$$ \begin{aligned} f^t &= f + t (f_N - f) , \\ A_j^t &= \gamma_q(t \chi_1 N x_j) + t \chi_1 \bigl( \partial_j f_N - \gamma_q(N x_j) \bigr) , \\ A_i^t &= A_i + t \chi_1 (\partial_i f_N - \partial_i f) \quad \text{eğer } i < j , \qquad A_i^t = A_i \quad \text{eğer } i > j . \end{aligned} $$ {#eq:hpri-step}

*Uçlar.* $t = 0$'da $A_j^0 = \gamma_q(0) = A_j$ olur, yani $(f, A)$'dan başlarız. $t = 1$'de ve $\chi_1 = 1$ olan $K_j$ yakınında $A_j^1 = \partial_j f_N$ elde ederiz. $i < j$ için, $j - 1$ için yazılan @eq:hpri-induction gereğince $K_{j-1}$ yakınında $A_i = \partial_i f$ olur, bu yüzden $K_j$ yakınında $A_i^1 = \partial_i f_N$ olur. Bu, $j$ için @eq:hpri-induction eşitliğidir. $\chi = 0$ olan yerde $\chi_1 = 0$ da olur ve hiçbir şey değişmez. $C$ yakınındaki $q$ için ilmek sabittir, bu yüzden $\Gamma(q, u) = 0$, $f_N = f$ ve $A_j^t = A_j + t\chi_1(\partial_j f - A_j) = A_j$ olur. Demek ki $C$ yakınında hiçbir şey değişmez.

*Jetler $\mathcal{R}$'de kalır.* $\chi_1$'in desteği üzerinde $\chi = 1$ olur. Bu yüzden $\chi$'nin kompakt desteğine uygulanan @prop:hpri-corrugation, şunları sağlayan bir $c$ sabiti verir:
$$ |f_N - f| \leq \frac{c}{N}, \qquad \chi_1 |\partial_i f_N - \partial_i f| \leq \frac{c}{N} \ (i < j), \qquad \chi_1 |\partial_j f_N - \gamma_q(N x_j)| \leq \frac{c}{N} . $$
Demek ki $(q, f^t, A^t)$ jeti, $\bigl(q, f(q), A(q) \text{, yeni sütun: } \gamma_q(t\chi_1 N x_j) \text{, yerine geçtiği sütun: } A_j \bigr)$ jetine istediğimiz kadar yakındır. $q \in \operatorname{supp} \chi$ ve $s \in [0, 1]$ için bütün $(q, f(q), A(q)$, yeni sütun $\gamma_q(s)$, yerine geçtiği sütun $A_j)$ jetlerinin kümesi kompakttır ve $\mathcal{R}$ açık kümesinin içindedir. Bu yüzden büyük $N$ için $(q, f^t, A^t)$ jetleri bütün $q$ ve $t$ için $\mathcal{R}$'dedir. Büyük $N$ için ayrıca $|f^t - f| < \varepsilon/m$ olur.

Sonunda $m$ homotopiyi, @eq:pou-step ile verilen $h$ basamağıyla tek bir pürüzsüz homotopide birleştiririz.
:::

İki kesme fonksiyonu, önceki kısmın sorununu çözer. $\chi_1$'in $0$ ile $1$ arasında olduğu bölgede yeni sütun, $A_j$ ile $\gamma_q(Nx_j)$'nin bir karışımı değildir. İlmeğin daha erken bir andaki noktasıdır, bu yüzden $O(1/N)$ farkıyla $\Omega_q$ içinde kalır. Bu bölgede ikili holonom değildir ve olması da gerekmez.

::: proof (Teoremin ispatı)
*Plan.* $Q$'yu küçük haritalarla örteriz ve her birinde yerel adımı uygularız. Sonraki bir adım, $N$'nin kendisine ait haritasından çıkmamalı ve önceki adımların yaptığını bozmamalıdır.

*Örtü.* $Q$'nun her noktasının, kapanışı kompakt olan, bir çarpım haritasının içinde kalan ve $f$'nin $N$'nin bir haritasının tanım kümesine götürdüğü açık bir komşuluğu vardır. @lem:hpri-loop için verilen ispatın Adım 2'sindeki gibi, birimin bir ayrışımı, $Q$'nun böyle sayılabilir çoklukta $U_1, U_2, \dots$ açık kümesinden oluşan yerel sonlu bir örtüsünü ve $Q$'yu yine örten $K_i \subset U_i$ kapalı kümelerini verir. $K_i$'ler kompakttır. $V_i$, $N$'nin $f(\overline{U_i}) \subset V_i$ koşulunu sağlayan haritasının tanım kümesi olsun. $f(\overline{U_i})$ kompakt olduğundan öyle bir $\varepsilon_i > 0$ vardır ki $\overline{U_i}$ üzerinde $|\tilde{f} - f| < \varepsilon_i$ koşulunu sağlayan her $\tilde{f} \colon Q \to N$ dönüşümü için $\tilde{f}(\overline{U_i}) \subset V_i$ olur. Ayrıca $\overline{U_i}$ üzerinde $\varepsilon_i \leq \delta$ alırız. $Q$'nun her noktasının, $\overline{U_i}$'lerin yalnızca sonlu tanesiyle kesişen bir komşuluğu vardır. Bu yüzden @lem:trnv-small-function, $Q$ üzerinde, bütün $i$ için $\overline{U_i}$ üzerinde $\eta \leq \varepsilon_i$ olan sürekli bir $\eta > 0$ fonksiyonu verir.

*Aşamalar.* $F^{(0)} = F$ olsun. $F^{(i-1)}$'in, $C_i = C \cup K_1 \cup \dots \cup K_{i-1}$ yakınında holonom olan bir biçimsel çözüm ailesi olduğunu ve $i > 1$ ise $|f^{(i-1)} - f| < (1 - 2^{1-i}) \eta$ olduğunu varsayalım. O zaman $f^{(i-1)}$, $U_i$'yi $V_i$'nin içine götürür. @prop:hpri-local önermesini $F^{(i-1)}$'e, $U_i$ açık kümesine, $K_i$ kompakt kümesine, $C_i$ kapalı kümesine ve $\varepsilon = 2^{-i} \min_{\overline{U_i}} \eta$ sayısına uygulayalım. Elde edilen $F^{(i)}$, $C_i \cup K_i$ yakınında holonomdur ve $|f^{(i)} - f| < (1 - 2^{-i})\eta$ olur. Homotopi, $C_i$ yakınında ve $U_i$'nin kompakt bir alt kümesinin dışında sabittir.

*Limit.* $i$ aşamasının homotopisini, $[1 - 2^{1-i}, 1 - 2^{-i}]$ aralığındaki $t$ için, uçların yakınında sabit olacak şekilde $h$ basamağıyla yürütelim. $Q$'nun bir noktasının, yalnızca sonlu sayıda $U_i$ ile kesişen bir komşuluğu vardır. Orada yalnızca sonlu sayıda aşama bir şey değiştirir, bu yüzden $F_{p,t}$ ailesi $1$'e yakın $t$ için sabittir. Aile $t = 1$'e genişler ve $(p, x, t)$'ye göre pürüzsüzdür. $q \in K_i$ ise $F^{(i)}$, $q$ yakınında holonomdur ve sonraki aşamalar onu $q$ yakınında değiştirmez. Bu yüzden $F_{p,1}$ her yerde holonomdur. $C$ yakınında bütün aşamalar sabittir. Daha kesin olarak, $C$'nin bir noktasının yakınında yalnızca sonlu sayıda aşama etki eder ve her biri bu noktanın yakınında sabittir. Uzaklık $\eta \leq \delta$'dan küçüktür.
:::

$P \times M$ kompakt ise sonlu sayıda aşama yeter. Teorem sınırı olan manifoldlar hakkında hiçbir şey söylemez ve onlara ihtiyacımız yoktur.

::: pitfall pit:hpri-order (Seçimlerin sırası)
$j$ adımında $N$ sayısı ilmeklerden sonra, ilmekler de $j - 1$ adımından sonra seçilir. $i < j$ yönlerindeki türevler sonraki her adımda biraz değişir. Bu yüzden $A_i$, @eq:hpri-step içinde olduğu gibi onları izlemelidir. Bunu unutursak ikili yalnızca son yönde holonom olur.
:::

::: check chk:hpri-ample
1. $\mathcal{R}$, $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ dönüşümleri için $\partial_1 f \neq 0$ bağıntısı olsun. Bu bağıntı bol mudur?
2. $\mathbb{R} \to \mathbb{R}^2$ kısa dönüşümlerinin bağıntısı bol mudur?
3. @prop:hpri-local için verilen ispatta $A_j^t$ neden $\gamma_q(tNx_j)$ ile değil de $\gamma_q(t \chi_1 N x_j)$ ile tanımlanır?
:::
