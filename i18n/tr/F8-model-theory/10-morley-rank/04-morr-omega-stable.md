---
title: "Az sayıda tip"
source: content/F8-model-theory/10-morley-rank/04-morr-omega-stable.md
source_hash: "e349abc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.3, rankı olan bir tipi tek bir formülle betimledi. Demek ki her formülün bir rankının olduğu bir teorinin az sayıda tipi vardır. Bu kısım karşıtını da ispatlar: rankı olmayan bir formül bir ağaç üretir, ağaç da çok fazla tip üretir.

::: definition def:morr-omega-stable (ω-kararlı ve tümüyle aşkın teoriler)
$T$, sonsuz modelleri olan tam bir teori olsun.

1. $\kappa$ sonsuz bir kardinal olsun. $T$'nin her $\mathfrak{M}$ modeli ve $\lvert A \rvert \leq \kappa$ olan her $A \subseteq M$ için $\lvert S_1(A) \rvert \leq \kappa$ ise $T$ *$\kappa$-kararlı*dır. $\aleph_0$-kararlı bir teoriye **ω-kararlı teori** (ω-stable theory) denir.
2. Parametreleri $T$'nin bir modelinde olan her formülün Morley rankı $\infty$'dan farklıysa $T$ bir **tümüyle aşkın teori**dir (totally transcendental theory).
:::

Teorisi ω-kararlı olan bir yapıya ω-kararlı denir. Tanım tek değişkenli tipleri sayar. Bu yeterlidir.

::: lemma lem:morr-stable-tuples (Tek değişkenden çok değişkene)
$T$ $\kappa$-kararlı, $\mathfrak{M} \models T$ ve $\lvert A \rvert \leq \kappa$ olmak üzere $A \subseteq M$ olsun. O zaman her $n \geq 1$ için $\lvert S_n(A) \rvert \leq \kappa$ olur.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. İddia $n$ için geçerli olsun. @prop:mtyp-realize gereğince $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesi her $p \in S_n(A)$'yı gerçekler. Her $p$'nin bir $b_p$ gerçeklenmesini seçin. $x$'in uzunluğu $n$ olmak üzere $q(x, y) \in S_{n+1}(A)$ olsun ve $p \in S_n(A)$, $q$ içindeki $y$'siz formüllerin kümesi olsun. $\theta_1, \dots, \theta_m \in q$ ise $\exists y \, (\theta_1 \wedge \dots \wedge \theta_m)$ formülü $p$ içindedir, dolayısıyla $b_p$ onu sağlar. Demek ki $\theta \in q$ olmak üzere $\theta(b_p, y)$ formülleri bir kısmi tip oluşturur. Bunlar tam bir $q^* \in S_1(A \cup b_p)$ tipi oluşturur, çünkü her $\theta(x, y)$ için $\theta$ ya da $\neg \theta$, $q$ içindedir. $(p, q^*)$ ikilisi $q$'yu belirler. En çok $\kappa$ tane $p$ tipi ve bunların her biri için en çok $\kappa$ tane $q^*$ tipi vardır. Demek ki $\lvert S_{n+1}(A) \rvert \leq \kappa \cdot \kappa = \kappa$ olur.
:::

::: theorem thm:morr-totally-transcendental (Ranklar ve tiplerin sayısı)
$T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisi olsun.

1. $T$ tümüyle aşkınsa, her $n \geq 1$ ve $T$'nin bir modelinin her $A$ alt kümesi için $\lvert S_n(A) \rvert \leq \max(\lvert A \rvert, \lvert \mathcal{L} \rvert)$ olur. Demek ki $T$, her $\kappa \geq \lvert \mathcal{L} \rvert$ için $\kappa$-kararlıdır.
2. $T$ tümüyle aşkın değilse, bir modelin sayılabilir bir $A$ alt kümesi ve $\lvert S_n(A) \rvert \geq 2^{\aleph_0}$ olan bir $n \geq 1$ vardır. Demek ki $T$ ω-kararlı değildir.
3. $\mathcal{L}$ sayılabilir olsun. O zaman $T$, ancak ve ancak tümüyle aşkınsa ω-kararlıdır ve bu durumda $T$ her sonsuz $\kappa$ için $\kappa$-kararlıdır.
:::

::: proof
*Madde 1.* $p \in S_n(A)$ için, rankı $\operatorname{MR}(p)$ ve derecesi $\operatorname{MD}(p)$ olan bir $\varphi_p \in p$ formülü seçin. $\varphi_p = \varphi_q$ olsun. İki tip de bu formülü içerir ve ikisinin de rankı onunkidir. @prop:morr-type-formula önermesinin 1. maddesi gereğince eşittirler. Demek ki $p \mapsto \varphi_p$ birebirdir. $\mathcal{L}(A)$-formüllerinin sayısı en çok $\max(\lvert A \rvert, \lvert \mathcal{L} \rvert)$'dir.

*Madde 2.* $\varphi$, $n$ değişkenli ve rankı $\infty$ olan bir formül olsun. Parametrelerini $\aleph_0$-doygun bir $\mathfrak{M}$ modelinde alabiliriz. $M^n$'nin tanımlanabilir alt kümelerinin ordinal olan rankları bir küme oluşturur, dolayısıyla bunların hepsinden büyük bir $\beta$ ordinali vardır. Demek ki $M^n$'nin, rankı en az $\beta$ olan tanımlanabilir bir alt kümesinin rankı $\infty$'dur.

$\operatorname{MR}(X) = \infty$ olsun. O zaman $\operatorname{MR}(X) \geq \beta + 1$'dir, dolayısıyla $X$, rankı en az $\beta$ olan ayrık iki tanımlanabilir küme içerir. İkisinin de rankı $\infty$'dur. Demek ki $X$, rankı $\infty$ olan iki tanımlanabilir kümenin ayrık birleşimidir: bu ikisinden biri ve onun $X$ içindeki tümleyeni. Bunu $\varphi_\emptyset = \varphi$'den başlayarak tekrar tekrar uygularız. Bu, her sonlu $s$ ikili kelimesi için, rankı $\infty$ olan bir $\varphi_s$ formülü verir; öyle ki $\varphi_s$, $\varphi_{s0} \vee \varphi_{s1}$'e denktir ve hiçbir eleman hem $\varphi_{s0}$'ı hem $\varphi_{s1}$'i sağlamaz. @fig:morr-tree ağacı gösterir.

$A$, bütün $\varphi_s$'lerin parametrelerinin kümesi olsun. Sayılabilirdir. Sonsuz bir $f$ ikili dizisi için $f|k$, ilk $k$ teriminin kelimesi olsun. $k \in \mathbb{N}$ olmak üzere her $\varphi_{f|k}$ formülünün çözümleri vardır ve bu formül öncekileri, yani $j \leq k$ için $\varphi_{f|j}$'leri gerektirir. Demek ki bunlar bir kısmi tip oluşturur ve bu tip bir $p_f \in S_n(A)$'nın içindedir. $f \neq g$ ise $k$, farklı oldukları ilk yer olsun ve $s = f|k = g|k$ olsun. O zaman $p_f$ ile $p_g$'den her biri, $\varphi_{s0}$ ve $\varphi_{s1}$ formüllerinden birini, biri birini öbürü öbürünü olmak üzere, içerir. Demek ki $p_f \neq p_g$'dir ve $2^{\aleph_0}$ tip vardır. @lem:morr-stable-tuples gereğince $T$ ω-kararlı değildir.

*Madde 3*, $\lvert \mathcal{L} \rvert = \aleph_0$ ile, madde 1 ve 2'den çıkar.
:::

::: figure fig:morr-tree {fig=f8-morr-tree width=0.85}
Rankı $\infty$ olan bir formülden çıkan formül ağacı. Her formül, altındaki iki formülün tikel evetlemesidir ve bu ikisi birbirini dışlar. Ağacın sayılabilir sayıda formülü ve $2^{\aleph_0}$ sonsuz yolu vardır. İşaretli yol bir tipin yerini tutar. Resim üç düzeyden sonra durur.
:::

Bölüm 12, yalnızca bazı $\kappa$'lar için $\kappa$-kararlı olan teorileri inceler.

::: example ex:morr-stable-examples (Dört teori)

1. *Cebirsel kapalı cisimler.* $A$, cebirsel kapalı bir cismin sayılabilir bir alt kümesi ve $k$, onun ürettiği alt cisim olsun. O zaman $k$ sayılabilirdir, $k[x]$ de öyledir. $k[x]$'in bir asal ideali $0$'dır ya da indirgenemez bir polinom tarafından üretilir. Demek ki @prop:mtyp-prime-ideals gereğince $S_1(k)$ sayılabilirdir. $A$ üzerindeki her tip $k$ üzerinde bir tipe genişler, dolayısıyla $S_1(A)$ sayılabilirdir. $\operatorname{ACF}_0$ ve $\operatorname{ACF}_p$ teorileri ω-kararlıdır. Demek ki tümüyle aşkındırlar ve her tanımlanabilir kümenin bir rankı vardır.
2. *Sonsuz sayıda sonsuz sınıfı olan bir denklik bağıntısı.* $A$ sayılabilir bir küme olsun. $A$ üzerindeki bir tip $x$'i ya $A$'nın bir elemanı ya bir $a \in A$'nın sınıfında yeni bir eleman ya da böyle hiçbir sınıfta olmayan bir eleman yapar. @ex:morr-classes örneğindeki gibi başka tip yoktur, dolayısıyla teori ω-kararlıdır.
3. *Yoğun sıralamalar.* $S_1(\mathbb{Q})$ kümesinin $2^{\aleph_0}$ elemanı vardır (@exr:mtyp-count-cuts), dolayısıyla $(\mathbb{Q}, <)$ teorisi ω-kararlı değildir. Teoremin 1. maddesi gereğince rankı olmayan bir formül vardır; bu, @ex:morr-dense-order ile uyumludur.
4. *Sayılamaz bir dil.* $\mathcal{L}$'nin $i \in \mathbb{R}$ için $c_i$ sabitleri olsun ve $T$ bunların farklı olduğunu söylesin. Yapısız bir kümede olduğu gibi bütün ranklar sonludur (Kısım 10.7), dolayısıyla $T$ tümüyle aşkındır. Ama $S_1(\emptyset)$, $2^{\aleph_0}$ tane $x = c_i$ tipini içerir ve $T$ ω-kararlı değildir. Sayılamaz bir dilde, 2. madde gereğince, yalnızca bir yön geçerlidir.
:::

Bir teorinin ω-kararlı olmadığını göstermek için bir ağaç bulun; örneğin, @exr:morr-integers alıştırmasının $(\mathbb{Z}, +)$ için gösterdiği gibi, tanımlanabilir grupların azalan bir zincirinin yan kümelerinden.

::: pitfall pit:morr-unstable-definable (Tek bir kötü formül yeter)
ω-kararlı olmak, bütün tanımlanabilir kümelerin birlikte taşıdığı bir özelliktir. $\mathbb{R}$ için bir yüklemi olan $\mathbb{C}$ cismi ω-kararlı değildir. $\mathbb{R}$'nin sıralaması onda tanımlanabilirdir ve @exr:morr-orders gereğince bu yeter: ancak ve ancak $y - x$, $\mathbb{R}$'nin bir elemanının sıfırdan farklı bir karesiyse $x < y$ olur.
:::

::: check chk:morr-omega-stable

1. Boş dilde sonsuz bir kümenin teorisinin her sonsuz $\kappa$ için $\kappa$-kararlı olduğunu doğrudan tanımdan gösterin. Bir $A$ kümesi üzerinde kaç $1$-tipi vardır?
2. $T$ ω-kararlı olsun. $T$'nin dili sayılabilirse @def:omty-small-theory anlamında küçük olduğunu gösterin.
:::
