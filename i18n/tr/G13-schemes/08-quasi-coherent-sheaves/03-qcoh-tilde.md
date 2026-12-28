---
title: "Modüllerden demetlere"
source: content/G13-schemes/08-quasi-coherent-sheaves/03-qcoh-tilde.md
source_hash: "fb6983c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir modülün demeti

$A$ bir halka, $X = \operatorname{Spec} A$ ve $M$ bir $A$-modülü olsun. $D(f)$ üzerindeki kesitleri $M_f$'nin elemanları olan bir demet isteriz. Zor parça, @thm:aff-exact teoremini her modül için ispatladığımız Bölüm 2'de yapıldı.

::: theorem thm:qcoh-tilde (Bir modülün demeti)
$M$ bir $A$ halkası üzerinde bir modül ve $X = \operatorname{Spec} A$ olsun.

1. Her $f \in A$ için $\widetilde{M}(D(f)) = M_f$ olan bir $\widetilde{M}$ $\mathcal{O}_X$-modülü vardır. $D(g) \subseteq D(f)$ için kısıtlama, $M_f \to M_g$ kanonik dönüşümüdür.
2. $D(f)$ kümeleri üzerinde birim dönüşüm olan, $\mathcal{O}_X$-modüllerinin biricik bir izomorfizması farkıyla biriciktir.
3. $\Gamma(X, \widetilde{M}) = M$'dir ve bir $\mathfrak{p}$ noktasındaki sap $M_{\mathfrak{p}}$'dir.
:::

::: proof
*Taban üzerinde bir demet.* $D(f)$ kümeleri, $X$'in sonlu kesişimler altında kapalı bir tabanıdır. $D(g) \subseteq D(f)$ ise $f$, $A_g$'de tersinirdir (@lem:aff-basic-inclusion), dolayısıyla $A$-modüllerinin yalnız bir kanonik $M_f \to M_g$ dönüşümü vardır. $D(f) = D(g)$ için bu bir izomorfizmadır ve $\widetilde{M}(D(f)) = M_f$ koyabiliriz. (@eq:aff-values ile değer, $f$ seçilmeden tanımlanır.) $D(f)$, $D(f_1), \dots, D(f_n)$'nin birleşimi olsun. $f_i$'lerin görüntüleri $A_f$'nin birim idealini üretir. Demek ki $A_f$ halkası ve $M_f$ modülü için @thm:aff-exact, bu örtü için demet koşuludur. Her $D(f)$ kuazi kompakttır. @prop:lrs-finite-covers gereğince sonlu örtüler yeter, dolayısıyla taban üzerinde bir demetimiz vardır.

*Genişletme.* @thm:lrs-basis gereğince bu, $X$ üzerinde, biricik bir izomorfizma farkıyla biricik olan ve sapı $\varinjlim_{f \notin \mathfrak{p}} M_f = M_{\mathfrak{p}}$ olan bir demete genişler. Bir $U$ açık kümesi için $U$ üzerindeki bir kesit, $D(f) \subseteq U$'lar için kısıtlamayla uyumlu bir $m_f \in M_f$ elemanları ailesidir. Bir $a \in \mathcal{O}_X(U)$ fonksiyonu onu $a|_{D(f)} \in A_f$ ile çarpar. Bu, $\widetilde{M}$'yi bir $\mathcal{O}_X$-modülü yapar. 2\. maddenin izomorfizması doğrusaldır, çünkü $D(f)$ kümeleri üzerinde doğrusaldır. $f = 1$ ile $\Gamma(X, \widetilde{M}) = M$'yi elde ederiz.
:::

::: lean thm:qcoh-tilde
:::

$\widetilde{M}$, **modüle eşlik eden demet**tir (sheaf associated with a module); ona $M$'ye eşlik eden demet deriz. $M = A$ için bu $\mathcal{O}_X$'tir.

@fig:qcoh-tilde bir örnek gösterir.

::: figure fig:qcoh-tilde {fig=g13-qcoh-tilde width=0.95}
$M = k[t] \oplus k[t]/(t^2(t - 1))$ modülünün demeti, doğrunun dört temel açık kümesi üzerinde. Uzun çizgi $k[t]$ toplananıdır. Üstündeki işaretler ikinci toplananı, $t = 0$'da uzunluğu $2$, $t = 1$'de uzunluğu $1$ olan bir modülü gösterir. İçi boş bir daire, açık kümede olmayan bir noktadır. Demetin değeri sağda yazılıdır.
:::

::: example ex:qcoh-z12 ($\mathbb{Z}/12$'nin demeti)
$\mathcal{F}$, $\operatorname{Spec}\mathbb{Z}$ üzerinde $\mathbb{Z}/12$'ye eşlik eden demet olsun. O zaman
$$ \mathcal{F}(D(2)) = (\mathbb{Z}/12)[1/2] = \mathbb{Z}/3, \qquad \mathcal{F}(D(3)) = \mathbb{Z}/4, \qquad \mathcal{F}(D(6)) = 0 . $$
Saplar $(2)$'de $\mathbb{Z}/4$, $(3)$'te $\mathbb{Z}/3$ ve öteki bütün noktalarda $0$'dır. Kalan sınıfı cismiyle tensör çarpımından sonra $\mathbb{F}_2$ ve $\mathbb{F}_3$'ü elde ederiz. Demek ki lifin boyutu $(2)$'de ve $(3)$'te $1$'dir. $(2)$'deki sapın uzunluğunun $2$ olduğunu görmez (@fig:qcoh-z12).
:::

::: figure fig:qcoh-z12 {fig=g13-qcoh-z12 width=0.9}
$\mathbb{Z}/12$'nin $\operatorname{Spec}\mathbb{Z}$ üzerindeki demeti. Bir asalın üzerindeki kutuların sayısı sapın uzunluğudur. Koyu kutu, kalan sınıfı cismi üzerinde bir vektör uzayı olan liftir. Alttaki satır onun boyutunu verir. İçi boş daire jenerik noktadır.
:::

::: example ex:qcoh-skyscraper (Gökdelen demetleri)
$x$, $\operatorname{Spec} A$'nın, maksimal ideali $\mathfrak{m}$ olan bir kapalı noktası olsun. $A/\mathfrak{m}$'nin demetinin $x$'teki sapı $(A/\mathfrak{m})_{\mathfrak{m}} = \kappa(x)$'tir. Başka bir $\mathfrak{p}$ noktasında bir $f \in \mathfrak{m}$, $\mathfrak{p}$'de değildir, dolayısıyla sap $0$'dır. $D(f)$ üzerinde kesitler, $x \in D(f)$ ise $\kappa(x)$, değilse $0$'dır. Demek ki $\widetilde{A/\mathfrak{m}}$, $x$'te değeri $\kappa(x)$ olan gökdelen demetidir (@ex:lrs-skyscraper).
:::

## Funktör

::: proposition prop:qcoh-tilde-functor (Bir modülün demetinden morfizmalar)
$X = \operatorname{Spec} A$, $M$ bir $A$-modülü ve $\mathcal{F}$ herhangi bir $\mathcal{O}_X$-modülü olsun. Şu dönüşüm
$$ \operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \mathcal{F}) \to \operatorname{Hom}_A(M, \Gamma(X, \mathcal{F})), \qquad \varphi \mapsto \varphi_X , $$ {#eq:qcoh-tilde-hom}
birebir örtendir. Özel olarak $M$ ve $N$ $A$-modülleri için $\operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \widetilde{N}) = \operatorname{Hom}_A(M, N)$'dir.
:::

::: proof
$u : M \to \Gamma(X, \mathcal{F})$ doğrusal olsun. $\mathcal{F}(D(f))$ üzerinde $f$ fonksiyonu bir birebir eşleme olarak etki eder. Demek ki $u$, $m/f^n \mapsto f^{-n}\, u(m)|_{D(f)}$ olan tam olarak bir $A_f$-doğrusal $M_f \to \mathcal{F}(D(f))$ dönüşümü verir. Bu dönüşümler kısıtlamayla değişmelidir. @thm:lrs-basis teoreminin 3. maddesi gereğince tam olarak bir $\widetilde{M} \to \mathcal{F}$ morfizmasından gelirler ve bu, $D(f)$ kümeleri üzerinde doğrusal olduğundan doğrusaldır.
:::

::: lean prop:qcoh-tilde-functor
:::

::: proposition prop:qcoh-tilde-rules (Bir modülün demeti için kurallar) {lean="none: the proof is long and is left to a later pass"}
$X = \operatorname{Spec} A$ olsun.

1. $A$-modüllerinin bir $M \to N \to P$ dizisi, ancak ve ancak $\widetilde{M} \to \widetilde{N} \to \widetilde{P}$ tam ise tamdır.
2. $\bigoplus_i M_i$'nin demeti $\bigoplus_i \widetilde{M_i}$, $M \otimes_A N$'nin demeti ise $\widetilde{M} \otimes_{\mathcal{O}_X} \widetilde{N}$'dir.
3. $A \to B$ bir halka homomorfizması ve $f : \operatorname{Spec} B \to X$ ona ait olan morfizma olsun. Bir $N$ $B$-modülü için $f_\ast\widetilde{N}$ demeti, $A$-modülü olarak $N$'nin demetidir. Bir $M$ $A$-modülü için $f^\ast\widetilde{M}$ demeti, $B \otimes_A M$'nin demetidir.
:::

::: proof
1. Demetlerin dizisi, bütün $M_{\mathfrak{p}} \to N_{\mathfrak{p}} \to P_{\mathfrak{p}}$ dizileri tam olduğunda tamdır (@prop:qcoh-abelian). Bunlar bütün maksimal idealler için tam ise modüllerin dizisi tamdır ve o zaman hepsi tamdır (@prop:lclz-exact-local, @prop:injf-localization-exact).
2. @eq:qcoh-tilde-hom gereğince $\bigoplus_i M_i$'nin demetinden $\mathcal{F}$'ye bir morfizma, bir $\widetilde{M_i} \to \mathcal{F}$ morfizmaları ailesidir. Bu, direkt toplamın evrensel özelliğidir. Tensör çarpımı için $m \otimes n \mapsto m \otimes n$, $M \otimes_A N$'den $\Gamma(X, \widetilde{M} \otimes \widetilde{N})$'ye doğrusal bir dönüşümdür, dolayısıyla bir demet morfizması verir. Saplar üzerinde bu, $(M \otimes_A N)_{\mathfrak{p}} \to M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$ dönüşümüdür. Birebir örtendir: @thm:injf-localization-tensor gereğince iki taraf da $A_{\mathfrak{p}} \otimes_A M \otimes_A N$'dir.
3. $a \in A$'nın görüntüsü $b \in B$ olsun. O zaman $f^{-1}(D(a)) = D(b)$ ve $\Gamma(D(b), \widetilde{N}) = N_b = N_a$'dır. Bu, birinci iddiadır. $\operatorname{Spec} B$ üzerindeki her $\mathcal{F}$ için şu geçerlidir:
   $$ \begin{aligned} \operatorname{Hom}(f^\ast\widetilde{M}, \mathcal{F}) &= \operatorname{Hom}(\widetilde{M}, f_\ast\mathcal{F}) \\ &= \operatorname{Hom}_A(M, \Gamma(\operatorname{Spec} B, \mathcal{F})) = \operatorname{Hom}_B(B \otimes_A M, \Gamma(\operatorname{Spec} B, \mathcal{F})) , \end{aligned} $$
   burada @eq:qcoh-adjunction ve @eq:qcoh-tilde-hom kullanılır. Son küme, $B \otimes_A M$'nin $\mathcal{F}'$ demeti için $\operatorname{Hom}(\mathcal{F}', \mathcal{F})$'dir. Birebir eşleme $\mathcal{F}$'de doğaldır, dolayısıyla $f^\ast\widetilde{M} \cong \mathcal{F}'$'dür.
:::

3\. madde bir temel açık kümeye kısıtlamayı içerir: $\widetilde{M}|_{D(f)}$, $M_f$ $A_f$-modülünün demetidir.

::: proposition prop:qcoh-free-modules (Yerel serbest modüller) {lean="none: the statement uses locally free sheaves, which this library has not stated yet"}
$M$ sonlu sunumlu bir $A$-modülü olsun. $\widetilde{M}$ demeti, ancak ve ancak $M$, A7'deki anlamda yerel serbest ise, yani her $\mathfrak{p}$ asalı için $M_{\mathfrak{p}}$ bir serbest $A_{\mathfrak{p}}$-modülü ise yerel serbesttir.
:::

::: proof
$\widetilde{M}$ yerel serbest ise sapları serbesttir. Tersine $M_{\mathfrak{p}}$ serbest olsun. Sonlu üreteçlidir, dolayısıyla sonlu bir tabanı vardır ve onu $M$'nin görüntüsünden seçebiliriz. Bu, $u_{\mathfrak{p}}$ birebir örten olmak üzere bir $u : A^r \to M$ verir. $M$ modülünün sonlu sayıda üreteci ve bağıntısı vardır. Demek ki $u_{\mathfrak{p}}$'nin tersi yalnızca sonlu sayıda paydaya ihtiyaç duyar ve bir $f \notin \mathfrak{p}$ için bir $v : M_f \to A_f^r$ doğrusal dönüşümünden gelir. $u_f v = 1$ ve $v u_f = 1$ denklemleri $A_{\mathfrak{p}}$ üzerinde geçerlidir. Bunlar sonlu sayıda üretecin görüntüleri arasındaki denklemlerdir, dolayısıyla bir $g \notin \mathfrak{p}$'yi daha tersinir yaptıktan sonra geçerlidirler. Demek ki $\widetilde{M}$, $D(fg)$ üzerinde serbesttir.
:::

::: check chk:qcoh-tilde
1. Doğru üzerinde $M = k[t]/(t^3)$ olsun. $\widetilde{M}$'nin $D(t)$ üzerindeki ve $D(t - 1)$ üzerindeki kesitlerini ve sapları bulun.
2. $K$, bir $A$ tamlık bölgesinin kesirler cismi olsun. $\widetilde{K}$'nin boş olmayan her $D(f)$ üzerindeki kesitlerini ve bütün saplarını bulun. $\widetilde{K}$ bir sabit demet midir?
3. $U$, $X = \mathbb{A}^2_k$ içindeki delinmiş düzlem ve $M = k[x, y]$ olsun. $\Gamma(U, \widetilde{M})$'yi hesaplayın. @thm:qcoh-tilde neden bir $f$ için $\Gamma(U, \widetilde{M}) = M_f$ olduğunu söylemez?
4. $f : \operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ için $f_\ast \mathcal{O}$'yu ve $\mathbb{Z}/6$'nın demetinin $f^\ast$'ını hesaplayın.
:::
