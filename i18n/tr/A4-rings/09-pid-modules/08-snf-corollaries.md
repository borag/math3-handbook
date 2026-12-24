---
title: Burulma, serbest ve devirli
source: content/A4-rings/09-pid-modules/08-snf-corollaries.md
source_hash: "212016b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yapı teoremi, bir esas ideal bölgesi üzerinde sonlu üreteçli bir modülle ilgili soruların çoğunu yanıtlar. Bu kısım, sonraki bölümlerin kullandığı yanıtları bir araya getirir.

::: corollary cor:snf-torsion-free (Burulmasız modüller serbesttir)
Bir esas ideal bölgesi üzerinde, $0$ dışında burulma elemanı olmayan sonlu üreteçli bir modül serbesttir.
:::

::: proof
@thm:snf-structure içinde, $d_i$ tersinir olmamak üzere her $R/(d_i)$ toplam teriminde $1 + (d_i) \neq 0$ burulma elemanı vardır, çünkü $d_i \cdot 1 \in (d_i)$ ve $d_i \neq 0$. Dolayısıyla burulması olmayan bir modülde $t = 0$ olur ve $M \cong R^s$ bulunur.
:::

::: lean cor:snf-torsion-free
:::

İki koşul da önemlidir. $\mathbb{Z}$ üzerindeki $\mathbb{Q}$ modülünde burulma yoktur ama bu modül sonlu üreteçli değildir ve serbest değildir (@prop:modh-q-not-free). $\mathbb{Z}[x]$ halkasının $(2, x)$ idealinde burulma yoktur ve ideal sonlu üreteçlidir, ancak $\mathbb{Z}[x]$ bir esas ideal bölgesi değildir ve bu ideal serbest değildir (@pit:snf-not-pid).

::: corollary cor:snf-torsion-split (Burulma kısmı ayrılır)
$M$, bir $R$ esas ideal bölgesi üzerinde sonlu üreteçli bir modül olsun. O zaman $M_{\mathrm{tors}}$ sonlu üreteçli bir alt modüldür, $M / M_{\mathrm{tors}}$ rankı $s$ olan serbest bir modüldür ve $M \cong M_{\mathrm{tors}} \oplus R^s$ olur.
:::

::: proof
@thm:snf-uniqueness ispatında $M_{\mathrm{tors}} \cong R/(d_1) \oplus \dots \oplus R/(d_t)$ ve $M / M_{\mathrm{tors}} \cong R^s$ bulunmuştu. $R^s$ serbest olduğundan $0 \to M_{\mathrm{tors}} \to M \to R^s \to 0$ dizisi @prop:modh-free-splits gereğince parçalanır.
:::

Burulma alt modülü $M$'nin belirli bir parçasıdır, ama ona serbest bir tümleyen belirli değildir. @fig:snf-torsion-free içinde $M = \mathbb{Z} \oplus \mathbb{Z}/6$ gösteriliyor. Burulma alt modülü $0 \oplus \mathbb{Z}/6$'dır. $\mathbb{Z}(1, 0)$ ve $\mathbb{Z}(1, 1)$ alt modüllerinin ikisi de ona tümleyendir ve birbirinden farklı alt modüllerdir.

::: figure fig:snf-torsion-free {fig=a4-snf-torsion-free width=0.85}
$\mathbb{Z} \oplus \mathbb{Z}/6$ modülü, $a$ için $0$'dan $8$'e kadar, altı yatay tam sayı satırı olarak gösterilmiştir. $b$ satırı, $6$ modülünde $b$ sınıfına karşılık gelir. Burulma alt modülü $a = 0$ sütunudur. Solda: $\mathbb{Z}(1, 0)$ tümleyeni $b = 0$ satırıdır. Sağda: $\mathbb{Z}(1, 1)$ tümleyeni her adımda bir satır yükselir ve $b = 5$ satırından $b = 0$ satırına döner. İkisinden her biri $a = 0$ sütunuyla yalnızca $(0, 0)$ noktasında kesişir.
:::

Yapı teoremi en az üreteç sayısını da verir. Bir cisim üzerinde bu sayı boyuttur. Bir esas ideal bölgesi üzerinde alt sınır bir cisimden gelir. İndirgenemez bir $p$ için $M / pM$ bölüm modülü, $R/(p)$ üzerinde bir vektör uzayıdır ve $M$'nin bir üreteç kümesinin görüntüsü, $M/pM$'nin bir geren kümesidir.

::: proposition prop:snf-generators (En az üreteç sayısı)
$M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$ olsun, @thm:snf-structure içindeki gibi. O zaman $M$, $s + t$ elemanla üretilebilir, daha azıyla üretilemez.
:::

::: proof
$R^s$'nin standart tabanının görüntüleri ile her $R/(d_i)$ içindeki $1$'in görüntüleri $M$'yi üretir, dolayısıyla $s + t$ eleman yeterlidir.

$t \geq 1$ olsun. O zaman $d_1$ tersinir değildir, bu yüzden indirgenemez bir $p$ çarpanı vardır ve $p$ her $d_i$'yi böler. $pR^s = (p)^s$ olduğundan $R^s / pR^s \cong (R/(p))^s$ olur. Tek bir toplam terimi için, $(d_i) \subseteq (p)$ olduğundan $p(R/(d_i)) = (p)/(d_i)$ olur ve üçüncü izomorfizma teoremi gereğince $(R/(d_i)) / p(R/(d_i)) \cong R/(p)$ bulunur. Böylece $M / pM \cong (R/(p))^{s+t}$ olur; bu, $R/(p)$ cismi üzerinde boyutu $s + t$ olan bir vektör uzayıdır. $m_1, \dots, m_k$ elemanları $M$'yi üretiyorsa sınıfları $M/pM$'yi gerer, dolayısıyla $k \geq s + t$ olur. $t = 0$ ise ve $R$ bir cisim değilse herhangi bir indirgenemez $p$ alın; aynı sayım $k \geq s$ verir. $t = 0$ ise ve $R$ bir cisimse, $M \cong R^s$ boyutu $s$ olan bir vektör uzayıdır, dolayısıyla yine $k \geq s$ olur.
:::

::: corollary cor:snf-cyclic-test (Bir modül ne zaman devirlidir)
Bir esas ideal bölgesi üzerinde sonlu üreteçli bir modül, ancak ve ancak @thm:snf-structure içinde $s + t \leq 1$ ise, yani bir $d$ için $R$'ye ya da $R/(d)$'ye izomorf ise devirlidir. Özel olarak, $\mathbb{Z}/m \oplus \mathbb{Z}/n$ ancak ve ancak $\gcd(m, n) = 1$ olduğunda devirlidir.
:::

::: proof
İlk iddia, @prop:snf-generators önermesinin $s + t \leq 1$ durumudur. İkincisi için $g = \gcd(m, n)$ ve $l = \operatorname{lcm}(m, n)$ olsun. $\Delta_1 = g$ ve $\Delta_2 = mn$ olduğundan, @prop:snf-minors gereğince $\operatorname{diag}(m, n)$ matrisinin Smith normal biçimi $\operatorname{diag}(g, l)$'dir. Yani $\mathbb{Z}/m \oplus \mathbb{Z}/n \cong \mathbb{Z}/g \oplus \mathbb{Z}/l$ olur. $g = 1$ ise bu $\mathbb{Z}/l$'dir ve devirlidir. $g > 1$ ise iki değişmez çarpan vardır, $t = 2$ olur ve grup devirli değildir.
:::

::: example ex:snf-generators (Üreteçleri saymak)
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ grubunun değişmez çarpanları $2, 12$'dir, bu yüzden $2$ üretece ihtiyaç duyar. $p = 2$ modülünde bu grup $(\mathbb{Z}/2)^2$ verir. $p = 3$ modülünde ise yalnızca $\mathbb{Z}/3$ verir, dolayısıyla tek bir asaldan gelen sınır $s + t$'den küçük olabilir. Doğru asal, $d_1$'i bölen bir asaldır.
2. $\mathbb{Q}[x]/(x^2) \oplus \mathbb{Q}[x]/(x - 1)$ modülü, $x^2$ ve $x - 1$ aralarında asal olduğundan $\mathbb{Q}[x]$ üzerinde devirlidir. $1$ tarafından üretilen $\mathbb{Q}[x]/(x^3 - x^2)$ modülüne izomorftur. $\mathbb{Q}$ üzerinde bir vektör uzayı olarak $3$ üretece ihtiyaç duyar.
3. Bir alt modül, modülden daha fazla üretece ihtiyaç duyabilir. $R = \mathbb{Z}$ üzerinde bu olmaz: $\mathbb{Z}^n$'nin bir alt grubu, @thm:snf-submodule-free gereğince rankı en çok $n$ olan serbest bir gruptur. $\mathbb{Z}[x]$ üzerinde halka $1$ ile üretilir ama $(2, x)$ ideali $2$ üretece ihtiyaç duyar.
:::

::: check chk:snf-corollaries
1. $\mathbb{Z}/10 \oplus \mathbb{Z}/21$, $\mathbb{Z}/10 \oplus \mathbb{Z}/15$ ve $\mathbb{Z} \oplus \mathbb{Z}/2$ modüllerinden hangileri devirlidir?
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}$ için en az üreteç sayısını bulun.
3. $M = \mathbb{Z} \oplus \mathbb{Z}/2$ içinde, $M = M_{\mathrm{tors}} \oplus F$ olacak şekilde iki farklı $F$ alt modülü söyleyin.
:::
