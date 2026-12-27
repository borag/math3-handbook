---
title: Sayılabilir geçişken modeller
source: content/F9-forcing/01-models-absoluteness/07-absm-ctm.md
source_hash: "e6dcac5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zorlama; sayılabilir, geçişken ve ihtiyaç duyduğumuz aksiyomların bir modeli olan bir $M$ kümesinden başlar. Bu kısım böyle kümeler kurar. Buradan itibaren yeniden ZFC içinde çalışıyoruz.

## Hangi aksiyom zordur?

Sayılabilir geçişken bir kümede çiftleme ve sonsuzluk aksiyomlarını doğru kılmak kolaydır. $M_0 = \omega \cup \{\omega\}$ ile başlayın ve $M_{n+1}$, $M_n$'ye $M_n$'nin elemanlarının bütün $\{a, b\}$ çiftleri eklenerek elde edilen küme olsun. O zaman $M = \bigcup_n M_n$ böyle bir kümedir.

Aynı yöntem kuvvet kümesi aksiyomu için başarısız olur gibi görünür. $\mathcal{P}(\omega)$ kümesini ekler ve geçişken kalırsak, $M$ kümesi $\omega$'nın bütün alt kümelerini alır ve sayılamaz olur. Ama Kısım 1.3'teki test $\mathcal{P}(\omega)$ kümesini istemez. $\omega$'nın *$M$'de olan* alt kümelerini içeren bir $p \in M$ kümesi ister. Alt kümelerin büyük bölümünü dışarıda bırakabiliriz.

## Teorem

::: definition def:absm-ctm (Sayılabilir geçişken model)
$\Lambda$, kümeler teorisinin cümlelerinden oluşan bir küme olsun. $\Lambda$'nın her cümlesi $M$'de doğru olacak şekildeki sayılabilir geçişken bir $M$ kümesine $\Lambda$'nın bir **sayılabilir geçişken model**i (countable transitive model) denir.
:::

::: theorem thm:absm-ctm (Sonlu listelerin sayılabilir geçişken modelleri)
$\varphi_1, \dots, \varphi_n$, ZFC'nin ispatladığı cümleler olsun. O zaman ZFC şunu ispatlar: içinde $\varphi_1, \dots, \varphi_n$ cümlelerinin doğru olduğu sayılabilir geçişken bir $M$ kümesi vardır.
:::

Bu yine bir şemadır: her sonlu liste için ZFC'nin bir teoremi vardır. @fig:absm-ctm ispatın üç adımını gösteriyor.

::: figure fig:absm-ctm {fig=f9-absm-ctm width=0.95}
Üç adım. Solda: içinde listenin doğru olduğu bir $V_\beta$ aşaması. Ortada: $V_\beta$'nın sayılabilir bir elemanter alt modeli $N$. Boşlukları vardır, bu yüzden geçişken değildir. Sağda: çöküş boşlukları kapatır ve sayılabilir geçişken $M$ kümesini verir. Kesikli çizgiler $N$'nin üç noktasının nereye gittiğini gösterir.
:::

::: proof
Listede yoksa genişleme aksiyomunu listeye ekleriz.

*Yansıma.* @thm:cum-reflection gereğince öyle bir $\beta$ ordinali vardır ki $V_\beta$ her $\varphi_i$'yi yansıtır. $\varphi_i$ cümleleri doğrudur, çünkü ZFC onları ispatlar. Dolayısıyla $V_\beta$'da doğrudurlar.

*Sayılabilir bir alt model.* Löwenheim ve Skolem'in aşağı doğru teoremi (@thm:lsk-downward) gereğince, $(N, \in) \preccurlyeq (V_\beta, \in)$ olan sayılabilir bir $N$ kümesi vardır. Dolayısıyla $\varphi_i$ cümleleri $N$'de doğrudur.

*Çöküş.* $\in$ bağıntısı temel aksiyomu gereğince $N$ üzerinde iyi temellidir. $N$ üzerinde genişlemelidir, çünkü genişleme aksiyomu $N$'de doğrudur. Mostowski teoremi (@thm:tfr-mostowski) gereğince geçişken bir $M$ kümesi ve $(N, \in)$ yapısından $(M, \in)$ yapısına bir $\pi$ izomorfizması vardır. Bir izomorfizma bütün cümlelerin doğruluğunu korur (@thm:fol-isomorphism-invariance). Dolayısıyla $\varphi_i$'ler $M$'de doğrudur. $M$ sayılabilirdir, çünkü $N$ sayılabilirdir.
:::

Son iki adımda doğruluk, bir kümede sağlanma demektir; ilk adımda ise görelileştirmedir. @lem:absm-two-readings bu ikisini birbirine bağlar.

::: lemma lem:absm-collapse (Çöküşün sabit bıraktıkları)
$N$, genişleme aksiyomu $(N, \in)$ içinde doğru olacak şekilde bir küme ve $\pi: N \to M$ onun çöküşü olsun.

1. Her $x \in N$ için $\pi(x) = \{\pi(y) : y \in x \cap N\}$ olur.
2. $T \subseteq N$ geçişken ise her $x \in T$ için $\pi(x) = x$ olur.
:::

::: proof
Madde 1, @thm:tfr-mostowski içindeki özyinelemenin $\in$ bağıntısı için yazılmış hâlidir. Madde 2 için $\in$-tümevarımını kullanırız. $x \in T$ ve bütün $y \in x$ için $\pi(y) = y$ olsun. $T$ geçişken olduğundan $x \subseteq T \subseteq N$, dolayısıyla $x \cap N = x$ olur. Madde 1 gereğince $\pi(x) = \{\pi(y) : y \in x\} = x$ olur.
:::

Örneğin $N = \{0, 2, \{2\}\}$ olsun. Burada $1$ eksiktir, bu yüzden $\pi(0) = 0$, $\pi(2) = \{\pi(0)\} = 1$ ve $\pi(\{2\}) = \{1\}$ olur.

::: corollary cor:absm-ctm-parameters (Verilen elemanları içeren modeller)
$\varphi_1, \dots, \varphi_n$, ZFC'nin ispatladığı cümleler, $\psi_1(\bar{x}), \dots, \psi_k(\bar{x})$ de formüller olsun. ZFC şunu ispatlar: her sayılabilir geçişken $T$ kümesi için öyle bir sayılabilir geçişken $M$ kümesi vardır ki $T \subseteq M$ ve $T \in M$ olur, bu kümede $\varphi_i$'ler doğrudur ve $\psi_j^M(\bar{a}) \iff \psi_j(\bar{a})$ denkliği bütün $\bar{a} \in T$ ve bütün $j$ için geçerlidir.
:::

::: proof
Yukarıdaki ispatta $\beta$, $T$'nin rankından büyük ve $V_\beta$ ayrıca $\psi_j$'leri de yansıtacak şekilde olsun. $T' = T \cup \{T\}$ kümesi sayılabilir ve geçişkendir, ayrıca $T' \subseteq V_\beta$ olur. $N$'yi, @thm:lsk-downward teoreminin izin verdiği gibi, $T' \subseteq N$ olacak şekilde seçin. @lem:absm-collapse gereğince $\pi$, $T'$ üzerinde özdeşliktir. Dolayısıyla $T' \subseteq M$ olur. $\bar{a} \in T$ için şu geçerlidir:
$$ \psi_j(\bar{a}) \iff \psi_j^{V_\beta}(\bar{a}) \iff \psi_j^N(\bar{a}) \iff \psi_j^M(\pi(\bar{a})) , $$
ve $\pi(\bar{a}) = \bar{a}$ olur.
:::

Demek ki sayılabilir geçişken bir model, verilen herhangi bir gerçek sayıyı ya da verilen herhangi bir sayılabilir ordinali içerebilir. Hepsini aynı anda içeremez.

## İçeriden ve dışarıdan

::: example ex:absm-two-views (Sayılabilir bir modelde gerçek sayı doğrusu)
$M$; genişleme, çiftleme, birleşim, kuvvet kümesi, sonsuzluk aksiyomlarını ve aşağıda kullandığımız sonlu sayıda ayırma aksiyomunu içeren bir listenin sayılabilir geçişken bir modeli olsun. $M$'nin $\mathcal{P}(\omega)$ hakkında söylediklerini, $\mathbf{V}$'de bildiklerimizle karşılaştırıyoruz.

*Kuvvet kümesi.* @prop:absm-axiom-tests önermesinin 5 numaralı maddesi gereğince $P = \mathcal{P}(\omega) \cap M$ kümesi $M$'dedir ve $M$, $P$'nin $\omega$'nın kuvvet kümesi olduğunu söyler. $\mathbf{V}$'de $P$ kümesi sayılabilirdir, çünkü $M$ sayılabilirdir. Sonsuzdur, çünkü her $\{n\}$ kümesini içerir. Dolayısıyla $\mathbf{V}$'de birebir örten bir $g : \omega \to P$ fonksiyonu vardır.

*$M$'nin dışında bir gerçek sayı.* Şöyle tanımlayalım:
$$ d = \{n \in \omega : n \notin g(n)\} . $$
O zaman her $n$ için $d \ne g(n)$ olur, çünkü $n$ bu iki kümenin tek birindedir. Dolayısıyla $d$, $P$'de değildir. Ama $d \subseteq \omega$ olduğundan $d \notin M$ olur.

*Birebir örten fonksiyon $M$'nin dışındadır.* $g$, $M$'de olsaydı, $M$'deki ayırma gereğince $d$ de $M$'de olurdu, çünkü “$n \notin g(n)$”, $g$ parametreli bir $\Delta_0$ formülüdür. Dolayısıyla $g \notin M$ olur. Aynı akıl yürütme, $\omega$'dan $P$'ye giden herhangi bir $h \in M$ fonksiyonuyla yapılırsa, $h$'nin bir değeri olmayan bir $d_h \in P$ kümesi verir. Demek ki $M$, $P$'nin sayılamaz olduğunu söylerken haklıdır. Bu, $M$'deki hiçbir fonksiyonun $\omega$'yı $P$ üzerine örten olarak götürmediği anlamına gelir.
:::

@fig:absm-two-views iki bakışı gösteriyor.

::: figure fig:absm-two-views {fig=f9-absm-two-views width=0.95}
Aynı $P = \mathcal{P}(\omega) \cap M$ kümesi, içeriden ve dışarıdan. Solda: $M$'deki kişi, $M$'deki her $h$ listesinin $P$'nin bir elemanını kaçırdığını görür. Sağda: $\mathbf{V}$'de, kesikli oklarla gösterilen birebir örten $g$ fonksiyonu $P$'nin tamamına ulaşır. Birebir örten $g$ fonksiyonu ve $d$ köşegen kümesi $M$'nin çerçevesinin dışındadır.
:::

Bu olgu Skolem paradoksu olarak bilinir. Bir çelişki yoktur: “sayılamaz” bir $\Pi_1$ kavramıdır ve yalnızca aşağı doğru geçmesi gerekir. Bölüm 4'te yeni bir $d$ kümesini daha dikkatli seçeceğiz, çünkü gelişigüzel bir küme aksiyomları bozabilir: $\omega$'dan $M$'nin ordinalleri üzerine birebir örten bir fonksiyonu kodlayabilir.

## Bir modelin ordinalleri

::: proposition prop:absm-height (Bir modelin yüksekliği)
$M$, içinde ZF aksiyomlarının ya da bunların ispat için yeterince uzun olan sonlu bir listesinin geçerli olduğu sayılabilir geçişken bir küme olsun. $\alpha = M \cap \mathbf{Ord}$ olsun.

1. $\alpha$, $\omega$'dan büyük, sayılabilir bir limit ordinaldir. $M$'de olmayan en küçük ordinaldir.
2. $M \subseteq V_\alpha$ olur ve her $\beta < \alpha$ için $V_\beta^M = V_\beta \cap M$ olur.
3. $M$'de olup $M$'nin sayılamaz dediği en küçük ordinal, $\omega < \omega_1^M < \alpha$ koşulunu sağlayan sayılabilir bir $\omega_1^M$ ordinalidir.
:::

::: proof
*Madde 1.* “$x$ bir ordinaldir” mutlaktır, bu yüzden $\alpha$, $M$'de olan bütün ordinallerin kümesidir. Geçişkendir, çünkü $M$ geçişkendir; ordinallerden oluşan geçişken bir küme de bir ordinaldir. Sayılabilirdir, çünkü $M$ sayılabilirdir. $\beta \in M$ ise $M$'deki çiftleme ve birleşim gereğince $\beta \cup \{\beta\} \in M$ olur. Dolayısıyla $\alpha$ bir limittir. @prop:absm-axiom-tests önermesinin 7 numaralı maddesi gereğince $\omega \in M$ olur. $\alpha \notin \alpha$ olduğundan $\alpha$, $M$'de değildir; daha küçük bütün ordinaller ise $M$'dedir.

*Madde 2.* Rank, @prop:absm-recursive-notions gereğince mutlaktır. Dolayısıyla $x \in M$ için $\operatorname{rank}(x) \in M$ olur; bu da $\operatorname{rank}(x) < \alpha$ ve $x \in V_\alpha$ verir. $V_\beta$, $\operatorname{rank}(x) < \beta$ olan bütün $x$'lerin kümesidir. $M$'de bu, $\{x \in M : \operatorname{rank}(x) < \beta\} = V_\beta \cap M$ verir.

*Madde 3.* Hartogs teoremi (@thm:crd-hartogs), liste onun ispatındaki aksiyomları içeriyorsa $M$'de doğrudur. Dolayısıyla $M$'nin, sayılamaz dediği bir ordinali vardır. $M$'deki bütün ordinaller $\alpha$'nın altındadır, bu yüzden sayılabilirdirler. $\omega_1^M > \omega$ olur, çünkü $M$, $\omega$ üzerindeki özdeşlik fonksiyonunu içerir.
:::

@fig:absm-ctm, $\alpha$'yı $M$'nin yüksekliği olarak gösteriyor. $M$'deki gerçekten kardinal olan ordinaller yalnızca $0, 1, 2, \dots$ ve $\omega$'dır. $M$'nin bütün öbür kardinalleri, örneğin $\omega_1^M$ ve $\omega_2^M$, $M$'nin kardinal sandığı sayılabilir ordinallerdir.

## Neden bütün aksiyomlar aynı anda değil?

ZFC'nin bütün aksiyomları için ortak bir model bulunduğu, Kısım 1.2 gereğince, tek bir cümledir. ZFC tutarlıysa bu cümleyi ispatlamaz.

::: proposition prop:absm-no-model (ZFC'nin bir modelinin ispatı yoktur)
ZFC tutarlıysa, ZFC, $(M, E)$ ZFC'nin bir modeli olacak şekilde bir $M$ kümesi ve üzerinde bir $E$ bağıntısı bulunduğunu ispatlamaz.
:::

::: proof
Bir teorinin bir modeli varsa teori tutarlıdır ve ZFC bu olguyu ispatlar. Dolayısıyla ZFC'nin bir modelinin varlığının bir ispatı, ZFC içinde $\mathrm{Con}(\text{ZFC})$ için bir ispat verir. O zaman Gödel'in ikinci teoremi (@thm:inc-second) gereğince ZFC tutarsızdır. O teorem, aritmetiğin dilindeki teoriler için ifade edilmiştir. ZFC'ye, @cor:cum-not-finite sonucunda olduğu gibi, ZFC'nin $\omega$ hakkında ispatladığı aritmetik cümleler aracılığıyla uygulanır.
:::

Geçişken bir model, tutarlılıktan fazlasını ister. ZFC tutarlıysa @thm:henk-model-existence gereğince bir $(M, E)$ modeli vardır, ama $E$'nin iyi temelli olması gerekmez. Erişilemez bir kardinal varsa ZFC'nin tamamının sayılabilir geçişken bir modeli vardır (@exr:absm-inaccessible-ctm).

## “$M$, ZFC'nin sayılabilir geçişken bir modeli olsun” ne demektir?

Zorlama üzerine kitaplar ispatlarına “$M$, ZFC'nin sayılabilir geçişken bir modeli olsun” sözleriyle başlar ve biz de Bölüm 4'ten itibaren aynısını yapacağız. Bu, kısa bir söyleyiş biçimidir ve şunun yerine geçer:

> ZFC aksiyomlarının sonlu bir $\Lambda$ listesini sabit tutarız. Bu liste, akıl yürütmenin $M$'de kullandığı aksiyomları içerir ve yeterince uzundur. $M$, $\Lambda$'nın sayılabilir geçişken bir modeli olsun. Böyle bir $M$, @thm:absm-ctm gereğince vardır.

Her akıl yürütme sonlu bir metindir, bu yüzden $M$'de sonlu sayıda aksiyom kullanır. Listeyi yazmayız.

Bu, $\neg$CH'nin ZFC ile tutarlı olduğunu ispatlamak için yeterlidir. Kısım 5.8'de uygulanan plan şudur. $\neg$CH ile birlikte ZFC'nin tutarsız olduğunu varsayalım. Bir çelişkinin ispatı, ZFC'nin yalnızca sonlu sayıda $\sigma_1, \dots, \sigma_k$ aksiyomunu ve $\neg$CH'yi kullanır. Bu $\sigma_i$'ler için zorlama teorisi, sonlu bir $\Lambda$ listesi ve ZFC içinde bir ispat verir. Bu ispat, $\Lambda$'nın her sayılabilir geçişken $M$ modelinin, içinde $\sigma_1, \dots, \sigma_k$ ve $\neg$CH'nin doğru olduğu bir $M[G]$ genişlemesi bulunduğunu gösterir. @thm:absm-ctm gereğince ZFC, böyle bir $M$ bulunduğunu ispatlar. Dolayısıyla ZFC, içinde $\sigma_1, \dots, \sigma_k, \neg$CH cümlelerinin hepsinin doğru olduğu bir küme bulunduğunu ispatlar. Ama hiçbir küme, bir çelişkiye götüren cümlelerin modeli değildir. Dolayısıyla ZFC tutarsızdır.

Hiçbir adım, ZFC'nin tamamının geçişken bir modelinin var olduğunu varsaymaz.

::: check chk:absm-ctm
1. @thm:absm-ctm teoreminin ispatındaki üç adımdan hangisi, genişleme aksiyomunun listede olmasını gerektirir?
2. $N = \{0, \{0\}, \omega\}$ olsun. $\pi(\omega)$ çöküşünü bulun. $N$, bir $V_\beta$'nın elemanter alt modeli midir?
3. $M$, uzun bir listenin sayılabilir geçişken bir modelidir. $M$, doğal sayıların her sonlu kümesini içerir mi? Doğal sayıların, bir programın listeleyebildiği her kümesini içerir mi?
4. Bir öğrenci şöyle diyor: “ZFC, aksiyomlarının her birini ispatlar ve aksiyomların her sonlu listesi için ZFC bir model bulunduğunu ispatlar. Kompaktlık gereğince ZFC, ZFC'nin bir modeli olduğunu ispatlar.” Hata nerededir?
:::
