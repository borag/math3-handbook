---
title: "Çözümler"
source: content/G13-schemes/08-quasi-coherent-sheaves/solutions.md
source_hash: "152624a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qcoh-opening
1. $x$ ve $y^2$ elemanları aralarında asaldır. Metindeki gibi, bağıntılar $(y^2, -x)$'in katlarıdır. Bu vektör yalnızca orijinde $0$'dır. Demek ki boyut orijinde $2$, başka yerlerde $1$'dir.
2. İdeal $(x)$'tir ve tek bir üreteci olan bir serbest modüldür. Demek ki boyut bütün noktalarda $1$'dir.
3. $\mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2$ modülü.
4. $1$'dir. $K$ kesirler cismi olsun. $\mathfrak{a}$'nın $(0)$ asalındaki yerelleştirmesi, $K$'nin sıfırdan farklı bir idealidir, dolayısıyla $K$'dir.
:::

::: answer chk:qcoh-modules
1. $U$ açık ve boş olmayan bir küme ve $a \in \mathcal{O}_X(U)$, $a\,s|_U = 0$ olacak biçimde olsun. Bir tamlık şeması üzerinde $\mathcal{O}_X(U)$ halkası bir tamlık bölgesidir ve boş olmayan açık kümelere kısıtlama dönüşümleri birebirdir. Demek ki $s|_U \ne 0$ ve $a = 0$'dır.
2. Bir $M$ $A$-modülüdür: bütün uzay üzerindeki kesitler. $\varnothing$ üzerindeki kesitler $0$'dır. Tensör çarpımı $M \otimes_A N$, $\mathcal{H}om$ ise $\operatorname{Hom}_A(M, N)$'dir.
3. İkisinin de rankı $rs$'dir. İkisinin de serbest olduğu bir açık küme üzerinde $\mathcal{O}^r \otimes \mathcal{O}^s \cong \mathcal{O}^{rs}$'dir, çünkü tensör çarpımı direkt toplamlarla değişmelidir. Bir $\mathcal{O}^r \to \mathcal{O}^s$ morfizması $rs$ fonksiyonun bir matrisidir.
4. $\mathcal{O}$'nun geri çekmesi, kesitleri $\mathbb{F}_5$ olan, noktanın yapı demetidir. Dönüşüm $5$ ile çarpma olur ve bu $0$'dır. $\operatorname{Spec}\mathbb{Z}$ üzerinde birebirdir. Demek ki $i^\ast$ tam değildir.
:::

::: answer chk:qcoh-tilde
1. $D(t)$ üzerinde $M_t = 0$ elde ederiz. $t$, $M$ üzerinde nilpotent olduğundan $t - 1$ elemanı $M$ üzerinde bir birebir eşleme olarak etki eder. Demek ki $D(t - 1)$ üzerindeki kesitler $M$'dir. Sap $t = 0$'da $M$, öteki bütün noktalarda $0$'dır.
2. $f \ne 0$ için $K_f = K$'dir ve bütün saplar $K$'dir. Evet: boş olmayan açık kümeler arasındaki bütün kısıtlama dönüşümleri $K$'nin birim dönüşümüdür. İndirgenemez bir uzay üzerinde her açık küme bağlantılıdır, dolayısıyla bu, sabit demettir.
3. $k[x, y]$'dir, çünkü $\widetilde{M} = \mathcal{O}_X$'tir ve $U$ üzerindeki her fonksiyon düzleme genişler (@prop:aff-punctured). Teorem $D(f)$ kümeleri hakkındadır. $U$ kümesi bunların hiçbiri değildir, çünkü sabit olmayan bir polinom bir eğri üzerinde sıfır olur.
4. $f_\ast\mathcal{O}$ demeti $\mathbb{Z}[1/2]$ $\mathbb{Z}$-modülüne eşlik eder. Geri çekme $\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 = \mathbb{Z}/3$'e eşlik eder.
:::

::: answer chk:qcoh-quasi-coherent
1. Çekirdek $0$'dır. Koçekirdek $(A, 0)$'dır, çünkü bölüm modüllerinin ön demeti zaten bir demettir. Burada $0$ ve $(A, K)$ kuazi koherenttir, $(0, K)$ ve $(A, 0)$ değildir.
2. Bir $M$ $A$-modülü ile bir $N$ $B$-modülünün bir ikilisidir. $X = \operatorname{Spec}(A \times B)$ olduğundan aynı zamanda bir $(A \times B)$-modülüdür. $(1, 0)$ ve $(0, 1)$ idempotentleri gereğince $M \times N$ biçimindedir.
3. Hayır. $D(2)$ üzerinde $2$ sayısı $\mathcal{O}$'da tersinirdir, ama $\mathbb{Z}$ üzerinde $2$ ile çarpma birebir örten değildir. $\underline{\mathbb{Q}}$ demeti kuazi koherenttir: önceki kısmın 2. sorusu gereğince $\mathbb{Q}$ modülünün demetidir.
4. $n_i$ sayılarının, $m_i$'ler için $n$'lerin ve $r_{ij}$'lerin en büyüğünü alır. Sonsuz sayıda sayının bir en büyüğü olmak zorunda değildir.
:::

::: answer chk:qcoh-operations
1. $R = \Gamma(X, \mathcal{O}_X)$ ve $g : X \to \operatorname{Spec} R$ kanonik morfizma olsun. Hedef afin olduğundan kuazi kompakt ve kuazi ayrılmıştır. Demek ki $g_\ast\mathcal{F}$, global kesitleri $\Gamma(X, \mathcal{F})$ ve $D(f)$ üzerindeki kesitleri $\Gamma(X_f, \mathcal{F})$ olmak üzere, kuazi koherenttir. İkinci ispat: @lem:qcoh-extend lemmasında $\mathcal{L} = \mathcal{O}_X$ alın. 1\. madde dönüşümün birebir, 2. madde ise örten olduğunu söyler.
2. $\operatorname{Spec}\mathbb{Z}$ üzerinde değildir, çünkü $\mathbb{Q}$ sonlu üreteçli bir değişmeli grup değildir. $\operatorname{Spec}\mathbb{Q}$ üzerinde evet.
3. $f_\ast\mathcal{O}$ demeti orijindeki $k$ gökdelen demeti, yani $k[t]/(t)$'nin demetidir. İdeal demeti $t$ üreteciyle serbesttir. Demek ki geri çekmesi, boyutu $1$ olan bir vektör uzayıdır.
4. Bunlar $\mathbb{Q}$'nun sonlu üreteçli alt gruplarının demetleridir ve bu gruplar $q \in \mathbb{Q}$ olan $\mathbb{Z}q$ gruplarıdır. $\frac{1}{n!}\mathbb{Z}$ gruplarının birleşimi $\mathbb{Q}$'dur.
:::

::: answer chk:qcoh-ideals
1. Nokta $x_0 = 0$ ile verilir. $U_0$'da değildir, dolayısıyla $\mathcal{I}_x|_{U_0} = \mathcal{O}$'dur. $U_1$ üzerinde bu, $k[x_0/x_1]$'in $(x_0/x_1)$ idealidir. İkisi de rankı $1$ olan serbest demettir.
2. Yalnızca $Z = X$ için $0$, yalnızca $Z = \varnothing$ için $\mathcal{O}_X$'tir. Bu, @thm:qcoh-closed teoreminin birebir eşlemesinden çıkar.
3. $X \sqcup X$'tir, çünkü her $\operatorname{Spec} B$ afin kümesi üzerinde $\operatorname{Spec}(B \times B)$, $\operatorname{Spec} B \sqcup \operatorname{Spec} B$'dir. $\mathcal{A} = 0$ için boştur.
4. Delinmiş düzlem üzerindeki her fonksiyon genişler (@prop:aff-punctured) ve aynısı, @exr:qcoh-many-extensions alıştırmasının çözümündeki gibi, her $D(f)$ üzerinde geçerlidir. Demek ki $j_\ast\mathcal{O}_U = \mathcal{O}_X$'tir ve bağıl spektrumu $X$'tir. Teorem $U$'yu yalnızca $j$ afin ise geri verir. $U$ afin olmadığından $j$ afin değildir.
:::

::: answer chk:qcoh-fibres
1. Rank $(2)$'de $3$, $(3)$'te $2$ ve öteki bütün noktalarda, jenerik noktada da, $1$'dir. Açık küme $D(6)$'dır.
2. Rank, $x = 0$ olan noktalarda $1$, öteki noktalarda $0$'dır. Demek ki sabit değildir ve teorem hiçbir şey söylemez.
3. Evet. $\operatorname{rk}_x\mathcal{F} = r$ olan kümeler açık ve ayrıktır ve $X$'i örterler. $X$ bağlantılı olduğundan bunların yalnızca biri boş değildir. Şimdi teoremi kullanın.
4. $k[x, y]/(x^2, y)$'nin demeti. Sıfırlayanı $(x^2, y)$, desteği ise orijindir.
:::

::: answer chk:qcoh-proj
1. Kesitler, $x_0, \dots, x_3$'te $\mathbb{Z}$ üzerindeki kuadratik formlardır, rankı $\binom{5}{2} = 10$ olan bir serbest modül. $U_0$ üzerinde $x_0x_1 = (x_1/x_0)\,x_0^2$'dir.
2. $U_0$ üzerinde $x_0$ elemanı tersinirdir ve $M$'yi sıfırlar, dolayısıyla $M_{(x_0)} = 0$'dır. $U_1$ üzerinde $k[x_1, 1/x_1]$'in derecesi $0$ olan parçasını, yani $k$'yi elde ederiz. Demek ki $\widetilde{M}$, $(0 : 1)$ noktasının yapı demetidir.
3. $\mathcal{O}(-1)$ demeti yerel serbesttir, dolayısıyla yeni dizi tamdır: $0 \to \mathcal{O}(-2) \to \mathcal{O}(-1) \to i_\ast\mathcal{O}_Z \to 0$. Son terim için $\mathcal{O}(-1)$'in $Z$ noktasının yakınında serbest olduğunu kullandık. $\mathcal{O}(-1)$'in kesitleri $0$, $i_\ast\mathcal{O}_Z$'nin kesitleri ise $k$'dir.
4. $S/(x_1) = k[x_0]$ modülü. Bir noktanın demetinin bütün burguları ona izomorftur, dolayısıyla $\Gamma_\ast$'ın boyutu her derecede, negatif olanlarda da, $1$'dir. Bu, $k[x_0, 1/x_0]$'dır.
:::

::: answer chk:qcoh-serre
1. İdeal demeti, $x_0x_2 - x_1^2$ formuyla çarpmayla, $\mathcal{O}(-2)$'ye izomorftur. Demek ki $m$'inci burgu $\mathcal{O}(m - 2)$'dir. Tam olarak $m \ge 2$ için global üreteçlidir.
2. Hepsi. $x$'in yakınında $\mathcal{O}(m)$ demeti, rankı $1$ olan serbest demettir. Demek ki $\kappa(x)(m) \cong \kappa(x)$'tir ve onu $1$ kesiti üretir.
3. $s_i$'ler $\mathcal{F}$'yi, $t_j$'ler $\mathcal{G}$'yi üretsin. $s_i \otimes t_j$'lerin filizleri $\mathcal{F}_x \otimes \mathcal{G}_x$'i üretir ve bu, @eq:qcoh-tensor-stalk gereğince tensör çarpımının sapıdır.
4. $m$'inci burgunun, her $d \ge 1$ için $\mathcal{O}(m - d)$ bölüm demeti vardır. $d > m$ için bu demet $0$ değildir ve yalnızca $0$ kesiti vardır. Global üreteçli bir demetin bir bölüm demeti global üreteçlidir, dolayısıyla $m$'inci burgu global üreteçli değildir. $d \le D$ üzerinden toplamlar koherenttir ve onların $D$'inci burgusu global üreteçlidir. Birleşimleri demetin tamamıdır.
:::

::: answer chk:qcoh-computing
1. Modül $k[x, y]/(x) \oplus k[x, y]/(y)$'dir. Rank orijinde $2$, orijini çıkarılmış iki eksen üzerinde $1$ ve başka yerlerde $0$'dır. $\mathbb{F}_p$ üzerinde bunlar $1$, $2(p - 1)$ ve $(p - 1)^2$ noktadır.
2. $\Phi(x)$'in rankı en çok $m$'dir. Demek ki koçekirdeğin rankı en az $n - m$'dir. İlk $m$ satır birim matris olduğunda $n - m$'ye eşittir.
3. Modülün tabanı $1, x_0$'dır. Demek ki boyut $d = 0$ ve $d = 1$ için $1$, başka durumlarda $0$'dır. Demet $0$'dır, çünkü her $x_i$'nin bir kuvveti $M$'yi sıfırlar.
4. Hayır. Yalnız bir elemanı, $x^p - x$, olan matrisi alın. $\mathbb{F}_p^2$'nin bütün noktalarında sıfır olur, dolayısıyla koçekirdeğin oradaki rankı $1$'dir. Jenerik noktada rank $0$'dır. Düzlem bağlantılı olduğundan düzlem üzerinde bir yerel serbest demetin rankı sabittir.
:::

## Alıştırmalar

::: solution exr:qcoh-z60
$\mathbb{Z}/60 = \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$'tir. Rank $(2)$, $(3)$ ve $(5)$'te $1$, öteki bütün noktalarda $0$'dır. $60$ elemanlı bir grup, $4$ elemanlı bir grup ile $\mathbb{Z}/15$'in toplamıdır. $4$ elemanlı grup, $(2)$'deki rankı $1$ olan $\mathbb{Z}/4$ ya da rankı $2$ olan $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir. Demek ki biricik cevap $\mathbb{Z}/2 \oplus \mathbb{Z}/30$'dur. Genelde grup belirlenmez: $\mathbb{Z}/8 \oplus \mathbb{Z}/2$ ve $\mathbb{Z}/4 \oplus \mathbb{Z}/4$'ün ikisinin de $16$ elemanı ve $(2)$'de $2$ rankı vardır.
:::

::: solution exr:qcoh-cubics
@thm:qcoh-sections gereğince $3$ dereceli tek terimliler bir tabandır: $x_0^3$, $x_0^2x_1$, $x_0^2x_2$, $x_0x_1^2$, $x_0x_1x_2$, $x_0x_2^2$, $x_1^3$, $x_1^2x_2$, $x_1x_2^2$, $x_2^3$. Bunlar $\binom{5}{2} = 10$ tanedir. Bir kübik form, ancak ve ancak $x_0^3$'teki katsayısı $0$ ise $(1 : 0 : 0)$'da sıfır olur. Demek ki boyut $9$'dur.
:::

::: solution exr:qcoh-cross-support
İki destek de iki eksenin birleşimidir. $M$'nin sıfırlayanı $(xy)$'dir. $N$'nin sıfırlayanı $(x) \cap (y) = (xy)$'dir. $\widetilde{M}$'nin rankı eksenler üzerinde $1$, başka yerlerde $0$'dır. $\widetilde{N}$'nin rankı orijinde $2$, eksenlerin öteki noktalarında $1$ ve başka yerlerde $0$'dır. Demek ki destekler ve sıfırlayanlar aynı olduğu hâlde demetler izomorf değildir.
:::

::: solution exr:qcoh-pullback-z12
@prop:qcoh-tilde-rules önermesinin 3. maddesi gereğince $B \otimes_{\mathbb{Z}} \mathbb{Z}/12 = B/12B$'yi hesaplarız. Sonuçlar $\mathbb{F}_2$, $\mathbb{Z}/4$, $\mathbb{Z}[1/2]/12 = \mathbb{Z}/3$ ve $0$'dır.
:::

::: solution exr:qcoh-zero-fibres
1. $\widetilde{M} = 0$ ise bütün lifler $0$'dır. Tersine, $M_{\mathfrak{p}}$ sapları sonlu üreteçlidir ve $M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}} = 0$'dır. Nakayama lemması gereğince bütün $\mathfrak{p}$'ler için $M_{\mathfrak{p}} = 0$'dır. Demek ki $\widetilde{M} = 0$'dır.
2. $\mathbb{Q}/\mathbb{Z}$'nin her elemanı pozitif bir tam sayı tarafından sıfırlanır, dolayısıyla $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Q} = 0$'dır. $\mathbb{Q}/\mathbb{Z}$ üzerinde bir $p$ asalıyla çarpma örtendir. Demek ki $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{F}_p = (\mathbb{Q}/\mathbb{Z})/p(\mathbb{Q}/\mathbb{Z}) = 0$'dır. Modül $0$ değildir, dolayısıyla 1. madde sonlu üreteçli olmayan modüller için geçersizdir.
:::

::: solution exr:qcoh-twists
1. Çarpım bir $\mathcal{O}(e - d) \otimes \mathcal{O}(d) \to \mathcal{O}(e)$ morfizması verir (@prop:qcoh-twist). Demek ki $\mathcal{O}(e - d)$'nin bir açık küme üzerindeki bir $s$ kesiti $u \mapsto su$ morfizmasını verir. $U_i$ üzerinde bir $\mathcal{O}(d) \to \mathcal{O}(e)$ morfizması, $x_i^d$ tabanını bir $a$ fonksiyonu için $ax_i^e$'ye gönderir. Bu, $ax_i^{e - d}$ ile çarpmadır. Demek ki $\mathcal{O}(e - d) \to \mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e))$ dönüşümü her $U_i$ üzerinde bir izomorfizmadır.
2. $d > e$ ile $\mathcal{O}(d) \cong \mathcal{O}(e)$ olsun. $\mathcal{O}(-d)$ ile tensör çarpımını alarak $\mathcal{O} \cong \mathcal{O}(e - d)$'yi elde edin. Sol tarafın kesitleri $A \ne 0$'dır. $e - d < 0$ ve $n \ge 1$ olduğundan sağ tarafın yalnızca $0$ kesiti vardır. Bu bir çelişkidir.
3. $d, e \ge 0$ için örtendir: $d + e$ dereceli her tek terimli, $d$ dereceli bir tek terimli ile $e$ dereceli bir tek terimlinin çarpımıdır. $d < 0$ ya da $e < 0$ ise sol taraf $0$'dır. Demek ki dönüşüm o zaman, ancak ve ancak $\Gamma(\mathcal{O}(d + e)) = 0$ ise, yani $d + e < 0$ ise örtendir. Toplamda, $d, e \ge 0$ ya da $d + e < 0$ olduğunda örtendir.
:::

::: solution exr:qcoh-square-map
1. Morfizma, $t \mapsto x^2$ olan $k[t] \to k[x]$'e aittir. @prop:qcoh-tilde-rules önermesinin 3. maddesi gereğince $f_\ast\mathcal{O}$, $k[x]$ $k[t]$-modülünün demetidir. Her polinom, tam olarak bir $a, b$ ikilisi için $a(x^2) + b(x^2)x$'tir. Demek ki $1, x$ bir tabandır. $x \cdot 1 = x$ ve $x \cdot x = t$ olduğundan matris şudur:
   $$ \begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix} . $$
2. $x = 0$'daki gökdelen demeti $k[x]/(x)$'in demetidir. $k[t]$-modülü olarak bu $k[t]/(t)$, yani $t = 0$'daki gökdelen demetidir. $x = 1$ için $k[t]/(t - 1)$'i, yani $t = 1$'deki gökdelen demetini elde ederiz.
3. $\mathcal{F}$ demeti $k[x]$ üzerinde sonlu üreteçli bir $N$ modülüne aittir (@prop:qcoh-finite-type). Yerelleştirmeleri serbesttir, dolayısıyla $N$ burulmasızdır. @cor:snf-torsion-free gereğince $N \cong k[x]^r$'dir. Demek ki $f_\ast\mathcal{F} \cong (f_\ast\mathcal{O})^r$, rankı $2r$ olan serbest demettir.
:::

::: solution exr:qcoh-extension-by-zero
1. $\mathcal{O}_X$'in kısıtlama dönüşümleri $\mathcal{J}(V)$ ideallerine uyar, çünkü $V' \subseteq V \subseteq U$, $V' \subseteq U$ verir. Demek ki $\mathcal{J}$ bir ideal ön demetidir. Boş olmayan $V_i$'lerle $V = \bigcup V_i$ ve $s \in \mathcal{O}_X(V)$'nin kısıtlamaları $s_i \in \mathcal{J}(V_i)$ olsun. $s \in \mathcal{J}(V)$ olduğunu göstermeliyiz. $V \subseteq U$ ise bu tanım gereğince geçerlidir. Değilse bir $V_i$, $U$'nun içinde değildir, dolayısıyla $s_i = 0$'dır. Doğru bir tamlık şemasıdır, dolayısıyla $s = 0$'dır. Bu yüzden $\mathcal{J}$ bir alt demettir. $x \in U$'daki sap $\mathcal{O}_{X, x}$'tir. Bir $x \notin U$ noktasının $U$'nun içinde hiçbir komşuluğu yoktur, dolayısıyla sap $0$'dır.
2. $X$ uzayı afindir ve $X \not\subseteq U$ olduğundan $\mathcal{J}(X) = 0$'dır. $\mathcal{J}$ kuazi koherent olsaydı @thm:qcoh-affine gereğince $0$ olurdu. Ama $U$ üzerindeki sapları $0$ değildir.
3. $V \subseteq U$ için $V \cap Z = \varnothing$'dir, dolayısıyla $\mathcal{I}_Z(V) = \mathcal{O}_X(V) = \mathcal{J}(V)$'dir. Öteki $V$'ler için $\mathcal{J}(V) = 0$'dır.
:::

::: solution exr:qcoh-onto-iso
1. Bunu, iki demetin de serbest olduğu $V = \operatorname{Spec} A$ afin açık kümeleri üzerinde test etmek yeter. Orada $\varphi$, $A$ üzerinde $r$ satırlı bir $P$ kare matrisidir. $A^r \to A^r$ dönüşümü örtendir (@cor:qcoh-sections-exact). Taban vektörlerinin ters görüntülerini seçin. Bunlar, $PQ = 1$ olan bir $Q$ matrisinin sütunlarıdır. Demek ki $\det P \cdot \det Q = 1$'dir, $P$'nin determinantı tersinirdir ve $P$'nin tersi vardır.
2. $\operatorname{Spec}\mathbb{Z}$ üzerinde $\mathcal{O}$ üzerinde $2$ ile çarpma birebirdir ve örten değildir. Sonsuz rank için, boş olmayan bir şema üzerinde $\mathcal{O}^{(\mathbb{N})}$ üzerindeki $(a_0, a_1, a_2, \dots) \mapsto (a_1, a_2, \dots)$ kaydırmasını alın. Örtendir ve çekirdeği $\mathcal{O}$'dur.
:::

::: solution exr:qcoh-lean
Mathlib'de $R$-modüllerinden $\operatorname{Spec} R$ üzerindeki modül demetlerine `tilde.functor R` funktörü vardır ve toplamsaldır. Toplamsal bir funktör sonlu direkt toplamları korur ve `have` olan satır bunu iki nesne için verir. O zaman `Functor.mapBiprod`, `M ⊞ N` direkt toplamı için izomorfizmadır.

```lean
import Mathlib.AlgebraicGeometry.Modules.Tilde

open CategoryTheory AlgebraicGeometry Limits

universe u

noncomputable example (R : CommRingCat.{u}) (M N : ModuleCat.{u} R) :
    (tilde.functor R).obj (M ⊞ N) ≅
      (tilde.functor R).obj M ⊞ (tilde.functor R).obj N :=
  have := preservesBinaryBiproducts_of_preservesBiproducts (tilde.functor R)
  (tilde.functor R).mapBiprod M N
```

Kâğıt üzerinde: $D(f)$ üzerindeki kesitler $(M \oplus N)_f = M_f \oplus N_f$'dir ve bu izomorfizma kısıtlama dönüşümlerine uyar.
:::

::: solution exr:qcoh-random-strata
1. Bir $v = (x, y)$ noktasını sabit tutun. $\mathbb{F}_p^3$'ten $\mathbb{F}_p$'ye $(a, b, c) \mapsto a + bx + cy$ dönüşümü doğrusal ve örtendir. Demek ki her değer $p^2$ kez alınır. $\Phi$ bütün matrisleri tararsa $\Phi(v)$, $\mathbb{F}_p$ üzerindeki $p^{mn}$ matrisin hepsini, her birini aynı sayıda kez, tarar. Demek ki $v$'deki rankı $n - r$ olan $\Phi$'lerin oranı $N_{n - r}/p^{mn}$'dir. $p^2$ nokta üzerinden toplam, iddiadır. Noktalar bağımsız değildir, ama bir toplamın ortalaması ortalamaların toplamıdır.
2. Rankı $0$ olan tek bir matris vardır. Tersi olan bir matrisin, $0$ olmayan bir birinci sütunu ve birincinin katı olmayan bir ikinci sütunu vardır. Demek ki $N_2 = (p^2 - 1)(p^2 - p)$ ve $N_1 = p^4 - 1 - N_2 = (p^2 - 1)(p + 1)$'dir. $0, 1, 2$ rankları için ortalamalar $N_2/p^2$, $N_1/p^2$ ve $1/p^2$'dir:

   | $p$ | rank $0$ | rank $1$ | rank $2$ |
   | --- | --- | --- | --- |
   | $3$ | $5.333$ | $3.556$ | $0.111$ |
   | $5$ | $19.200$ | $5.760$ | $0.040$ |
   | $7$ | $41.143$ | $7.837$ | $0.020$ |

3. `examples/G13/modules` içindeki `TestRandom` fonksiyonu bunu `Strata` fonksiyonuyla yapar. Sabit bir tohumla bir çalıştırma şu ortalamaları verdi:

   | $p$ | rank $0$ | rank $1$ | rank $2$ |
   | --- | --- | --- | --- |
   | $3$ | $5.346$ | $3.534$ | $0.121$ |
   | $5$ | $19.241$ | $5.715$ | $0.044$ |
   | $7$ | $41.167$ | $7.811$ | $0.022$ |

   Bunların hepsi 2. maddenin ortalamalarına yakındır.
:::

::: solution exr:qcoh-hom
1. İddia yereldir. Demek ki $\mathcal{O}_X^m \to \mathcal{O}_X^n \to \mathcal{F} \to 0$ tam olsun. Bir açık küme üzerinde $\mathcal{F}$'den $\mathcal{G}$'ye bir morfizma, $\mathcal{O}^m \to \mathcal{O}^n$ ile bileşkesi $0$ olan, $\mathcal{O}^n$'den bir morfizmadır. Bir $\mathcal{O}^n \to \mathcal{G}$ morfizması, $n$ kesitin bir ailesidir. Demek ki şu dizi
   $$ 0 \to \mathcal{H}om(\mathcal{F}, \mathcal{G}) \to \mathcal{G}^n \to \mathcal{G}^m $$
   tamdır. Kuazi koherent demetlerin bir morfizmasının çekirdeği kuazi koherenttir (@prop:qcoh-operations).
2. Bir yerel Noether şeması üzerinde bir koherent demet sonlu sunumludur. 1\. madde gereğince demet, yerel olarak, $\mathcal{G}^n$ koherent demetinin bir kuazi koherent alt modülüdür. Demek ki koherenttir.
3. $D(f)$ üzerinde bir $\mathcal{O}^{(\mathbb{N})} \to \mathcal{O}$ morfizması, $\mathbb{Z}[1/f]$'nin elemanlarının bir dizisidir. Demek ki $X$ üzerindeki kesitler $P = \prod_{\mathbb{N}}\mathbb{Z}$, $D(2)$ üzerindeki kesitler ise $\prod_{\mathbb{N}}\mathbb{Z}[1/2]$'dir. $(1/2^n)_n$ dizisi $P[1/2]$'de değildir, çünkü $2$'nin hiçbir kuvveti bütün paydaları yok etmez. @thm:qcoh-affine teoreminin 3. maddesi gereğince demet kuazi koherent değildir.
:::

::: solution exr:qcoh-projection-formula
1. $f_\ast\mathcal{F}$'nin birim dönüşümü bir $f^\ast f_\ast\mathcal{F} \to \mathcal{F}$ morfizmasına aittir (@prop:qcoh-adjunction). Demek ki şunlar vardır:
   $$ f^\ast(f_\ast\mathcal{F} \otimes \mathcal{E}) \cong f^\ast f_\ast\mathcal{F} \otimes f^\ast\mathcal{E} \to \mathcal{F} \otimes f^\ast\mathcal{E} , $$
   ve eşleniklik morfizmayı verir. $s \otimes e$'yi $s \otimes f^\ast e$'ye gönderir. Bunun bir izomorfizma olduğunu görmek için $Y$'nin yerine, üzerinde $\mathcal{E}$'nin serbest olduğu bir açık küme, $X$'in yerine de onun ters görüntüsünü koyabiliriz. İki taraf da $\mathcal{E}$'deki sonlu direkt toplamlarla değişmelidir. Demek ki $\mathcal{E} = \mathcal{O}_Y$ alabiliriz ve o zaman morfizma $f_\ast\mathcal{F}$'nin birim dönüşümüdür.
2. $\mathcal{F} = \mathcal{O}$ olsun. $f_\ast\mathcal{O} = \mathcal{O}$'dur, çünkü her $g \in A$ için $\mathbb{P}^n_{A_g}$ üzerindeki fonksiyonlar $A_g$'dir (@prop:schm-projective-functions). Demek ki $f_\ast f^\ast\widetilde{P} \cong \widetilde{P}$'dir ve kesitler $P$'dir.
3. Burada $j_\ast\mathcal{O}_U = \mathcal{O}$'dur (@sec:qcoh-ideals kısmının 4. sorusu). Demek ki sol taraf $\kappa(0) \ne 0$'dır. $\kappa(0)$'ın $U$'ya kısıtlaması $0$'dır. Demek ki sağ taraf $0$'dır. $\kappa(0)$ demeti yerel serbest değildir.
:::

::: solution exr:qcoh-infinite-union
1. $D(f)$ üzerinde $f_\ast\mathcal{O}_X$'in kesitleri $\prod_n \mathbb{Z}[1/f]$'dir. @exr:qcoh-hom alıştırmasının çözümündeki gibi, $D(2)$ üzerindeki $(1/2^n)_n$ dizisi $\left(\prod_n \mathbb{Z}\right)[1/2]$'de değildir. Demek ki demet kuazi koherent değildir.
2. Morfizma kuazi kompakt değildir, çünkü $\operatorname{Spec}\mathbb{Z}$ afin şemasının ters görüntüsü olan $X$, boş olmayan açık kümelerin sonsuz bir ayrık birleşimidir. Kuazi ayrılmıştır: $V, W \subseteq X$ afin açık kümeleri için her $V \cap X_n$ ve $W \cap X_n$ afindir, bunların yalnızca sonlu sayıda olanı boş değildir ve $\operatorname{Spec}\mathbb{Z}$'nin afin açık kümelerinin kesişimi afindir.
3. Evet. $\operatorname{Spec}\mathbb{Z}$ üzerindeki kesitler $M = \prod_n \mathbb{Z}/2$'dir. Çift $f \neq 0$ için $D(f)$ üzerindeki kesitler $0$'dır ve $M_f$ de $0$'dır. Tek sayı olan $f$ için ikisi de $M$'dir, çünkü $f$, $\mathbb{Z}/2$ üzerinde birim dönüşüm olarak etki eder. $f = 0$ için ikisi de $0$'dır. Demek ki @thm:qcoh-affine teoreminin koşulu $D(f)$ kümeleri için geçerlidir ve demet $\widetilde{M}$'dir. Demek ki @thm:qcoh-direct-image teoreminin varsayımı, tek tek her demet için gerekli değildir.
:::

::: solution exr:qcoh-large-degrees
1. $S$'deki bütün dereceler en az $0$'dır. Demek ki $d \ge e$ için $S_cM_d \subseteq M_{c + d} \subseteq M_{\ge e}$'dir. Demetlere giden funktör tamdır, dolayısıyla $M_{\ge e}$'nin demeti $\widetilde{M}$'nin bir alt modülüdür. $U_i$ üzerinde $m \in M_d$ olan bir $m/x_i^d$ kesiti aynı zamanda $x_i^rm/x_i^{d + r}$'dir ve $d + r \ge e$ için $x_i^rm \in M_{\ge e}$'dir. Demek ki ikisinin $U_i$ üzerindeki kesitleri aynıdır.
2. $d \ge e$ için $M_d = 0$ ise $M_{\ge e} = 0$ ve 1. madde gereğince $\widetilde{M} = 0$'dır. Tersine $\widetilde{M} = 0$ olsun, dolayısıyla bütün $i$'ler için $M_{(x_i)} = 0$'dır. $M_{x_i}$'nin $d$ dereceli parçası $x_i^dM_{(x_i)}$'dir, dolayısıyla $M_{x_i} = 0$'dır. $m_1, \dots, m_q$, $M$'nin $d_1, \dots, d_q$ dereceli homojen üreteçleri olsun. Bütün $i$ ve $l$'ler için $x_i^rm_l = 0$ olan ortak bir $r \ge 1$ vardır. $M_d$'nin her elemanı, $|a| = d - d_l$ olan $x^am_l$ çarpımlarının $A$ üzerinde bir bileşimidir. $d - d_l > (n + 1)(r - 1)$ ise $a$'daki bir üs en az $r$'dir ve çarpım $0$'dır. Demek ki bütün büyük $d$'ler için $M_d = 0$'dır.
3. $(x_0)$ ve $(x_0^2, x_0x_1)$ idealleri bütün $d \ge 2$ derecelerinde uyuşur ve $1$ derecesinde farklıdır. İkisi de $(0 : 1)$ noktasını verir. İkinci iddia için, $e$ numaralı toplanan $e$ derecesine konmak üzere, $M = \bigoplus_{e \ge 0} S/(x_0, \dots, x_n)$ olsun. Her $x_i$, $M$'yi sıfırlar, dolayısıyla $\widetilde{M} = 0$'dır. Ama bütün $d \ge 0$'lar için $M_d = A$'dır ve bu, $A \ne 0$ için $0$ değildir.
:::

::: solution exr:qcoh-many-extensions
1. $\mathfrak{m} = (x, y)$ olsun. Her $n \ge 0$ için $\mathfrak{m}^n$ idealinin demeti koherenttir. $D(x)$ üzerinde ve $D(y)$ üzerinde ideal bir tersinir eleman içerir, dolayısıyla $U$'ya kısıtlama $\mathcal{O}_U$'dur. Orijindeki lif, tabanı $n$ dereceli $n + 1$ tek terimli olan $\mathfrak{m}^n/\mathfrak{m}^{n + 1}$'dir. Demek ki orijindeki ranklar farklıdır ve demetlerin hiçbir ikisi izomorf değildir.
2. Eşleniklik bir $\mathcal{E} \to j_\ast(\mathcal{E}|_U)$ morfizması verir. Bunun bir izomorfizma olup olmadığı $X$ üzerinde yereldir, dolayısıyla üzerinde $\mathcal{E}$'nin serbest olduğu bir $D(f)$ kümesine kısıtlayabiliriz. Sonlu direkt toplamlar gereğince $\mathcal{E} = \mathcal{O}$ durumu yeter. O zaman iddia, $A = k[x, y]$ ile $\mathcal{O}(D(f) \cap U) = A_f$'dir. $D(f) \cap U$ kümesi $D(fx) \cup D(fy)$'dir. Demek ki kesitler, $k(x, y)$ cisminde $A_{fx} \cap A_{fy}$'dir. $a, b \in A_f$ ile $a/x^n = b/y^m$ olsun. O zaman $A_f$ tek türlü çarpanlama bölgesinde $y^ma = x^nb$'dir. Orada $x$ bir asal ya da bir tersinir elemandır ve asal ise $y$'yi bölmez. Demek ki $x^n$, $a$'yı böler ve eleman $A_f$'dedir.

   $\mathcal{E}$ ve $\mathcal{E}'$, $U$ üzerindeki aynı $\mathcal{G}$ demetinin, ikisi de sonlu ranklı yerel serbest olan iki genişlemesi ise, ikisi de $j_\ast\mathcal{G}$'ye izomorftur.
:::

::: hint exr:qcoh-curve-splitting
3\. madde için, $z$'deki saplar üzerinde bir doğrusal dönüşümden bir $\mathcal{F} \to i_{z\ast}T_z$ morfizması kurun. Kapalı noktalardaki yerel halkalar ayrık değerleme halkalarıdır ve orada burulma bir direkt toplanan olarak ayrılır.
:::

::: solution exr:qcoh-curve-splitting
Bir $z$ kapalı noktası $\eta$ jenerik noktası değildir. Demek ki $\mathcal{O}_{X, z}$, tam kapalı olan bir Noether tamlık bölgesidir ve boyutu $1$'dir. @thm:dede-dvr gereğince bir ayrık değerleme halkasıdır ve dolayısıyla bir esas ideal bölgesidir.

1. $U = \operatorname{Spec} A$ ve $M = \Gamma(U, \mathcal{F})$ olsun. Bir $m \in M$ elemanı, $A$'daki bir $a \ne 0$ için $am = 0$ ise bir burulma elemanıdır. Burulma elemanları bir $M'$ alt modülü oluşturur. $f \ne 0$ için $(M_f)' = (M')_f$'dir: $a/f^i$, $m/f^j$'yi sıfırlıyorsa ve $a \ne 0$ ise bir $l$ için $f^lam = 0$'dır, dolayısıyla $m \in M'$'dür. Açık ve boş olmayan $V$ için $\mathcal{T}(V)$, $\mathcal{F}$'nin $V$ üzerindeki, $\eta$'daki filizi $0$ olan kesitlerinin kümesi olsun. Bu bir alt demettir ve afin bir $U$ üzerinde burulma alt modülüdür. Demek ki $\mathcal{T}$, @thm:qcoh-affine teoreminin 3. maddesi gereğince kuazi koherenttir. $X$ bir Noether şeması olduğundan koherenttir. Aynı biçimde her $x$ noktası için $\mathcal{T}_x$, $\mathcal{F}_x$'in burulmasıdır. Demek ki $\mathcal{F}/\mathcal{T}$'nin sapları sonlu üreteçli ve burulmasızdır. $\eta$'da sap bir vektör uzayıdır, $z$'de ise bir esas ideal bölgesi üzerinde bir modüldür, dolayısıyla @cor:snf-torsion-free gereğince serbesttir. @prop:qcoh-free-modules gereğince $\mathcal{F}/\mathcal{T}$ yerel serbesttir.
2. $\mathcal{T}_\eta = 0$'dır. Demek ki $\mathcal{T}$'nin desteği $\eta$'yı içermeyen bir kapalı kümedir (@thm:qcoh-semicontinuous). Sonlu sayıda indirgenemez bileşeni vardır ve $\dim X = 1$ olduğundan bunların her biri bir kapalı noktadır. $z_1, \dots, z_q$ bu noktalar olsun. Filizlere giden dönüşümler, $\mathcal{T}$'den $i_{z_l\ast}T_{z_l}$'lerin direkt toplamına bir morfizma verir. $z_l$ kapalı olduğundan $z_l$'deki gökdelen demetinin sapı $z_l$'de $T_{z_l}$, başka yerlerde $0$'dır. Demek ki morfizma bütün saplar üzerinde bir izomorfizmadır.
3. @cor:snf-torsion-split gereğince, $T_z$ üzerinde birim dönüşüm olan bir $r_z : \mathcal{F}_z \to T_z$ doğrusal dönüşümü vardır. $z$'yi içeren her açık $V$ için $s \mapsto r_z(s_z)$ dönüşümü bir $\mathcal{F} \to i_{z\ast}T_z$ morfizması verir. $z_1, \dots, z_q$ üzerinden toplam, 2. madde gereğince bir $r : \mathcal{F} \to \mathcal{T}$ morfizmasıdır. $\mathcal{T}$ üzerinde birim dönüşümdür, çünkü saplar üzerinde öyledir. Bu yüzden $\mathcal{F} = \mathcal{T} \oplus \ker r$ ve $\ker r \cong \mathcal{F}/\mathcal{T}$'dir.
4. $A = k[t^2, t^3]$ ve $\mathfrak{m} = (t^2, t^3)$ olsun. $\mathfrak{m}$'nin demeti burulmasızdır. Jenerik noktada rankı $1$'dir. $\mathfrak{m}$'nin noktasındaki lif, $\mathfrak{m}^2 = (t^4, t^5, t^6)$ ile, $\mathfrak{m}/\mathfrak{m}^2$'dir. Demek ki rank orada $2$'dir ve demet yerel serbest değildir.
:::

::: hint exr:qcoh-line-bundles-sum
4\. maddede bir $\sum c_i s^{d_i}e_i \in sM_1$ bağıntısı varsayın. $c_l \ne 0$ ve $d_l$ mümkün olduğunca büyük olacak biçimde $l$ seçin ve $e_l$'nin yerine $\sum c_i t^{d_l - d_i}e_i$ koyun.
:::

::: solution exr:qcoh-line-bundles-sum
1. $\Gamma(U_0, \mathcal{O}) = k[t]$ halkası bir esas ideal bölgesidir. $M_0$ modülü sonlu üreteçlidir (@prop:qcoh-finite-type) ve yerelleştirmeleri, rankı $r$ olan serbest modüllerdir. Demek ki burulmasızdır ve @cor:snf-torsion-free gereğince serbesttir. Aynısı $k[s]$ üzerinde $M_1$ için geçerlidir. Ayrıca $L = M_0[1/t] = M_1[1/s]$, $R = k[t, 1/t]$ üzerinde rankı $r$ olan serbest modüldür.
2. $e \in M_1[1/s]$ olduğundan bütün büyük $d$'ler için $s^de \in M_1$'dir. $s^de \in M_1$ ise $s^{d + 1}e$ de $M_1$'dedir. $e$'nin $M_1$'in bir tabanındaki koordinatları $u_1, \dots, u_r \in R$ olsun. Bir $u_i$, $0$ değildir. $d$ negatif ve $|d|$ büyük ise $s^du_i$, $k[s]$'de değildir. Demek ki en küçük bir $d$ vardır.
3. $g_1, \dots, g_r$, $M_1$'in bir tabanı olsun. $C$, $R$ üzerinde, $e_1, \dots, e_r$'yi onda yazan matris olsun. İki aile de $L$'nin $R$ üzerindeki tabanlarıdır. Demek ki $\det C$, $R$'de tersinirdir, yani $c \in k^\times$ ve $N \in \mathbb{Z}$ ile $\det C = cs^{N}$'dir. $M_0$'ın başka bir tabanı için determinant $k[t]$'nin bir tersinir elemanı, yani $k^\times$'in bir elemanı çarpanıyla değişir. Demek ki $N$ tabana bağlı değildir. $h_i = s^{d_i}e_i$ elemanları $M_1$'dedir ve matrislerinin elemanları $k[s]$'de, determinantı ise $cs^{N + \sum d_i}$'dir. Demek ki her taban için $\sum d_i \ge -N$'dir. Alt sınırı olan boş olmayan bir tam sayı kümesinin en küçük bir elemanı vardır.
4. $c_i \in k$, hepsi birden $0$ olmamak üzere, $\sum c_ih_i \in sM_1$ olduğunu varsayın. $c_l \ne 0$ ve $d_l$, $c_i \ne 0$ olan $d_i$'ler arasında mümkün olduğunca büyük olacak biçimde $l$ seçin. Şunu koyun:
   $$ e_l' = \sum_{c_i \neq 0} c_i\,t^{d_l - d_i}\,e_i . $$
   Üsler en az $0$'dır, dolayısıyla $e_l' \in M_0$'dır. $e_l$'nin katsayısı $c_l \ne 0$'dır. Demek ki $e_l'$ ve öteki $e_i$'ler $M_0$'ın bir tabanıdır. Ama $s^{d_l}e_l' = \sum c_is^{d_i}e_i \in sM_1$'dir, dolayısıyla $s^{d_l - 1}e_l' \in M_1$ ve $\delta(e_l') < d_l$'dir. Yeni tabanın toplamı daha küçüktür, bir çelişki. Demek ki $h_i$'ler, $k$ üzerinde $r$ boyutlu bir vektör uzayı olan $M_1/sM_1$'de bağımsızdır. Bu yüzden $h_i$'lerin matrisinin $s = 0$'da tersi vardır. $cs^{N + \sum d_i}$ determinantı $s = 0$'da $0$ değildir, dolayısıyla $N + \sum d_i = 0$'dır ve determinant $c \ne 0$ sabitidir. Demek ki $h_1, \dots, h_r$, $M_1$'in bir tabanıdır.
5. *Varlık.* $\mathcal{E}$ demetinin $U_0$ üzerinde $e_i$ tabanı, $U_1$ üzerinde ise $s^{d_i}e_i = t^{-d_i}e_i$ tabanı vardır. Demek ki bu elemanların ürettiği $\mathcal{L}_i$ alt modüllerinin direkt toplamıdır. $\mathcal{O}(m)$ demetinin $U_0$ üzerinde $x_0^m$ tabanı, $U_1$ üzerinde ise $x_1^m = t^mx_0^m$ tabanı vardır. Demek ki $\mathcal{L}_i \cong \mathcal{O}(-d_i)$ ve $m_i = -d_i$'dir.

   *Biriciklik.* @thm:qcoh-sections gereğince $\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$'nin boyutu $h(j) = \sum_i \max(m_i + j + 1, 0)$'dır. $g(u) = \max(u + 1, 0)$ için $g(u) - 2g(u - 1) + g(u - 2)$ sayısı $u = 0$ için $1$, öteki bütün $u$ tam sayıları için $0$'dır. Demek ki $h(j) - 2h(j - 1) + h(j - 2)$, $m_i = -j$ olan $i$'lerin sayısıdır. Demet $h$'yi belirler ve $h$, sıra farkıyla $m_i$'leri belirler.
:::
