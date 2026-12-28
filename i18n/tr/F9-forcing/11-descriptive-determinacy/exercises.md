---
title: Alıştırmalar
source: content/F9-forcing/11-descriptive-determinacy/exercises.md
source_hash: "f66e9c47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayı, $\mathcal{N}$'nin bir elemanıdır. Başka bir teorinin adı verilmemişse alıştırmalar ZFC'yi kullanır.

::: exercise exr:dsdt-six-moves {level=1}
İki oyuncu sırayla altı bit yazar ve oyuncu I başlar. Birlerin sayısı $4$ ile bölünebiliyorsa oyuncu I kazanır. Kazanma stratejisi kimdedir? Bu stratejiyi verin. Oyuncu II başlarsa ne değişir?
:::

::: exercise exr:dsdt-rationals {level=1}
Rasyonel sayılar kümesi $\mathbb{Q}$'nun, $\boldsymbol{\Sigma}^0_2$ sınıfından bir $\mathbb{R}$ alt kümesi olduğunu ve $\boldsymbol{\Pi}^0_2$ olmadığını gösterin. (Sınıfların $\mathbb{R}$ için tanımı aynıdır.)
:::

::: exercise exr:dsdt-finite-win {level=1}
$A \subseteq \mathcal{N}$ sonlu olsun. $G(A)$ oyununda oyuncu II için bir kazanma stratejisi verin. Oyuncu II'nin kaç hamlesi önemlidir? Aynısını, elemanlarının bir listesi verilen sayılabilir bir $A$ kümesi için yapın.
:::

::: exercise exr:dsdt-singletons {level=1}
$a \in \mathcal{N}$ olsun. $\{a\}$ kümesinin kapalı olduğunu gösterin. Bu kümenin ağacını, yani $x \in \{a\}$ olmak üzere bütün $x \restriction n$'lerin kümesini betimleyin. $T$'nin her düğümü bir dalın başlangıç dilimiyse, $\omega$ üzerindeki hangi $T$ ağaçları için $[T]$'nin tek bir elemanı vardır?
:::

::: exercise exr:dsdt-countable-operations {level=2}
$A_0, A_1, \dots$ gerçek sayılardan oluşan analitik kümeler, $F_i$'ler de @def:dsdt-projective içindeki gibi kapalı kümeler olsun. İzdüşümleri $\bigcup_i A_i$ ve $\bigcap_i A_i$ olan kapalı kümeler verin. Program ya da kod kullanmayın. Sayılabilir seçimi nerede kullanıyorsunuz?
:::

::: exercise exr:dsdt-no-universal-borel {level=2}
Gerçek sayılardan oluşan her Borel kümesi bir $U_a$ kesiti olacak şekilde bir $U \subseteq \mathcal{N}^2$ Borel kümesinin bulunmadığını gösterin. Bu neden @prop:dsdt-borel-strict ile çelişmez?
:::

::: exercise exr:dsdt-borel-continuum {level=2}
$B$, gerçek sayılardan oluşan sayılamaz bir Borel kümesi olsun. Sayılabilir seçimle birlikte ZF'de, $B$ ile $\mathcal{N}$ arasında birebir örten bir fonksiyon bulunduğunu gösterin. Sonra ZFC'de, yalnızca $2^{\aleph_0}$ tane Borel kümesi ve gerçek sayılardan oluşan $2^{2^{\aleph_0}}$ tane küme bulunduğunu gösterin.
:::

::: exercise exr:dsdt-cantor-bendixson {level=2}
$F \subseteq \mathcal{N}$ kapalı olsun ve $T$, $x \in F$ olmak üzere bütün $x \restriction n$'lerin kümesi olsun. Bir $S$ ağacı için $S'$, $S$ içinde hiçbiri öbürünü genişletmeyen iki genişlemesi olan $s \in S$ düğümlerinin kümesi olsun. $T_0 = T$, $T_{\alpha + 1} = (T_\alpha)'$ ve limit $\lambda$ için $T_\lambda = \bigcap_{\alpha < \lambda} T_\alpha$ olsun.

1. En az bir $\alpha < \omega_1$ için $T_\alpha = T_{\alpha + 1}$ olduğunu gösterin. Bu ağaca $T_\infty$ deyin.
2. Her $\alpha$ için $[T_\alpha] \setminus [T_{\alpha + 1}]$ kümesinin sayılabilir olduğunu gösterin.
3. Şunu gösterin: $T_\infty = \emptyset$ ise $F$ sayılabilirdir, $T_\infty \ne \emptyset$ ise $[T_\infty]$, $F$'nin mükemmel bir alt kümesidir. En çok bir tane $1$ içeren $x \in \mathcal{C}$'lerin kümesi için $T_1$ ve $T_2$'yi bulun.
:::

::: exercise exr:dsdt-codes-of-omega {level=2}
$W$, $(\omega, <_x)$'in sıra tipi $\omega$ olan $x \in \mathrm{WO}$'ların kümesi olsun. $W$'nin yalnızca sayılar üzerinde niceleyiciler kullanan bir tanımını yazın ve Borel hiyerarşisinin $W$'yi içeren bir düzeyini bulun. Bunu @prop:dsdt-wo ile karşılaştırın.
:::

::: exercise exr:dsdt-other-first {level=2}
$A \subseteq \mathcal{N}$ için $A^+ = \{x \in \mathcal{N} : (x_1, x_2, x_3, \dots) \notin A\}$ olsun. $G(A)$'nın ancak ve ancak $G(A^+)$ belirlenmişse belirlenmiş olduğunu gösterin ve hangi oyunu kimin kazandığını söyleyin. Sonra oyuncu I'in hem $G(A)$ hem de $G(\mathcal{N} \setminus A)$ oyununu kazandığı bir $A$ kümesi bulun.
:::

::: exercise exr:dsdt-ad-no-wellorder {level=2}
$\mathsf{AD}$ ile birlikte ZF'de çalışın ve yalnızca @thm:dsdt-perfect-set-game sonucunu kullanın. Gerçek sayıların bir iyi sıralaması olduğunu varsayın. Ne $A$'nın ne de $\mathcal{C} \setminus A$'nın mükemmel bir alt kümesi olacak şekilde bir $A \subseteq \mathcal{C}$ kümesi kurun ve bir çelişki elde edin.
:::

::: exercise exr:dsdt-ad-choice {level=2 source=mycielski1964}
$\mathsf{AD}$ ile birlikte ZF'de çalışın. $A_0, A_1, A_2, \dots$ gerçek sayılardan oluşan, boş olmayan kümeler olsun. Öyle bir oyun bulun ki oyuncu II'nin bir kazanma stratejisi, bütün $n$ için $f(n) \in A_n$ olan bir $f$ fonksiyonu versin. İspat neden bir $(A_x)_{x \in \mathcal{N}}$ ailesi için ya da gerçek sayılardan oluşmayan kümeler için işlemez?
:::

::: exercise exr:dsdt-real-in-l {level=3}
“Her gerçek sayı $\mathbf{L}$'dedir” cümlesinin $\Pi^1_3$ olduğunu gösterin. Sonra ZFC'de şunu gösterin: bu cümle ZFC'de bir $\Sigma^1_2$ ya da bir $\Pi^1_2$ cümlesine denk olsaydı, ZFC'nin hiçbir sayılabilir geçişken modeli olmazdı.
:::

::: exercise exr:dsdt-coanalytic-thin {level=3 source=moschovakis2009}
Bu alıştırma @prop:dsdt-l-thin-set için bir ispat verir. $\mathbf{V} = \mathbf{L}$ olduğunu varsayın. $D$, $\sigma^+$ cümlesi $L_\delta$'da doğru olacak ve $L_\delta$'nın her elemanı $(L_\delta, \in)$ içinde parametresiz bir formülle tanımlanabilir olacak şekildeki $\delta < \omega_1$'lerin kümesi olsun. $\delta \in D$ için $t_\delta \in \mathcal{C}$, $L_\delta$'da doğru olan cümlelerin numaralarının kümesinin karakteristik fonksiyonu olsun. $A = \{t_\delta : \delta \in D\}$ olsun.

1. $\delta \mapsto t_\delta$ fonksiyonunun birebir olduğunu gösterin.
2. $D$'nin sayılamaz olduğunu gösterin. $D$'nin bütün elemanlarının sayılabilir bir ordinalden küçük olduğunu varsayın, $\gamma$ böyle ordinallerin en küçüğü olsun ve $L_{\omega_2}$'nin tanımlanabilir elemanlarına bakın.
3. $t \in \mathcal{C}$ için, $t$'ye göre bir eleman tanımlayan formüllerden $\omega$ üzerinde bir $H_t$ yapısı kurun. $A$'nın $\Pi^1_1$ olduğunu gösterin.
4. $P \subseteq A$'nın mükemmel olduğunu varsayın. $t_\delta \in P$ olan $\delta$ ordinallerinin $\omega_1$'in altında sınırlı olmadığını gösterin. Buradan $\mathrm{WO}$'nun analitik olduğu sonucunu çıkarın; bu bir çelişkidir.
:::

::: exercise exr:dsdt-covering-game {level=3 source=mycielskiswierczkowski1964}
$\mathsf{AD}$ ile birlikte ZF'de çalışın. $A \subseteq \mathcal{C}$ için $\mu^*(A)$, $\mu(O)$'nun $O \supseteq A$ açık kümeleri üzerindeki en büyük alt sınırı olsun. $\varepsilon > 0$ rasyonel olsun. *Örtme oyunu*nda oyuncu I $x_0, x_1, \dots$ bitlerini oynar. Oyuncu II, $n$ numaralı hamlesinde, $[s]$ temel kümelerinin sonlu bir birleşimi olan ve $\mu(O_n) \le \varepsilon / 4^{n + 1}$ koşulunu sağlayan bir $O_n$ kümesi oynar. $x = (x_0, x_1, \dots) \in A$ ve $x \notin \bigcup_n O_n$ ise oyuncu I kazanır.

1. Bunu $\omega$ üzerinde bir oyun olarak kodlayın.
2. Şunu gösterin: Oyuncu II'nin bir kazanma stratejisi varsa $\mu^*(A) \le \varepsilon$ olur.
3. Şunu gösterin: Oyuncu I'in bir kazanma stratejisi varsa $A$, sıfır ölçülü olmayan bir analitik kümeyi kapsar.
4. $A \subseteq \mathcal{C}$ herhangi bir küme olsun. $B \setminus A$ pozitif ölçülü hiçbir analitik kümeyi kapsamayacak şekilde bir $B \supseteq A$ Borel kümesi bulun ve $A$'nın ölçülebilir olduğunu gösterin.
:::

::: exercise exr:dsdt-delta-two {level=4 source=moschovakis2009}
Bu alıştırma şunu adım adım ispatlar: $A \subseteq \mathcal{N}$ kümesi $\boldsymbol{\Delta}^0_2$ ise $G(A)$ belirlenmiştir. Bir $p$ konumu için $G(A, p)$, $p$'den başlayan oyun olsun. $G(A)$'nın belirlenmiş olmadığını varsayın ve $S$, $i \le \operatorname{len}(p)$ olan $G(A, p \restriction i)$ oyunlarından hiçbiri belirlenmiş olmayacak şekildeki $p$ konumlarının kümesi olsun.

1. $S$'nin, her düğümünün daha uzun bir genişlemesi olan bir ağaç olduğunu gösterin. $p \in S$ konumunda hamle sırası oyuncu I'deyse, $p^\frown m \notin S$ olan $p^\frown m$ hamleleri hakkında ne biliyorsunuz?
2. $[S]$ uzayında Baire kategori teoremini kullanarak $[S] \cap [p] \subseteq A$ ya da $[S] \cap [p] \cap A = \emptyset$ olacak şekilde bir $p \in S$ bulun.
3. $[S] \cap [p] \subseteq A$ olsun. Oyuncu I'in $G(A, p)$ oyununda bir kazanma stratejisi olduğunu gösterin. Oyuncu II $S$'de kaldığı sürece oyuncu I de $S$'de kalır. Oyuncu II $S$'den çıkınca oyuncu I ne yapar?
4. İspatı bitirin. İspat, $\boldsymbol{\Sigma}^0_2$ olan bir $A$ kümesi için nerede başarısız olur?
:::

::: exercise exr:dsdt-ones-program {level=2 compute=true}
$n$ bit arasındaki birlerin sayısı $m$ ile bölünebiliyorsa oyuncu I kazanır. `examples/F9/games` paketini kullanın ya da kendi programınızı yazın ve bütün $m \le 8$ ve $n \le 20$ için kazananı bulun. Bir kural ifade edin ve onu ispatlayın. ($m \ge 2$ için çift ve tek $n$'lere ayrı ayrı bakın.)
:::

::: exercise exr:dsdt-lean {level=2 lean=true}
Sonlu bir oyun ağacı, ya kazananı belirten bir yapraktır ya da sonlu sayıda, ama en az bir, sonraki ağacı olan bir düğümdür. Bu tipi Lean'de tanımlayın. Oyuncuların sırayla hamle yaptığı durumda, oyuncu I'in ya da oyuncu II'nin kazanmayı garantileyebilmesinin ne demek olduğunu tanımlayın. İkisinden yalnız birinin bunu yapabildiğini ispatlayın. Bu neden sonlu ağaçlar üzerindeki açık oyunlar için olan teoremdir?
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Oyuncu II'nin beş bitli oyunu neden kaybettiğini @fig:dsdt-opening ile açıklayın. Sonra oyunu oyuncu II kazanacak şekilde değiştirin ve onun planını arkadaşınızın bulmasını isteyin.
- Biri şöyle diyor: “Seçim aksiyomu doğrudur ve belirlenmişlik aksiyomu yanlıştır, bu yüzden belirlenmişlik ilginç değildir.” Ne cevap verirsiniz? $\mathbf{L}(\mathbb{R})$ sınıfını kullanın.
- *Öğretin.* Banach-Mazur oyununu çizilmiş bir doğru üzerinde aralıklarla oynayın. Oyuncu II bütün rasyonel sayılardan kaçınmak istiyor. Onun planını hangi cümle betimler?
- Zorlama, Riemann hipotezini karara bağlayamaz ama CH'yi her iki yönde de karara bağlar. O hâlde CH gerçek bir şey hakkında bir soru mudur? “Evet” için bir, “hayır” için bir gerekçe bulun.
- Proje: paketi, kazananın birlerden oluşan *en uzun blok*a bağlı olduğu oyunlara genişletin. Oyuncu I hangi uzunluklar için kazanır? Bulgularınızdan hangilerini ispatlayabilirsiniz?
