---
title: Yapılar
source: content/F2-logic/05-first-order-languages/04-fol-structures.md
source_hash: "26219f54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dil, bir semboller listesidir. Bir yapı, sembollere anlam verir. Yapının, değişkenlerin üzerinde değiştiği nesnelerden oluşan bir kümesi ve her sembol için bir elemanı, bir fonksiyonu ya da bir bağıntısı vardır. Bu kısım yapıları tanımlar ve bölümün geri kalanında kullanılacak örnekleri verir.

## Bir dil için yapılar

::: definition def:fol-structure (Yapı)
$\mathcal{L}$ bir dil olsun. Bir $\mathfrak{A}$ $\mathcal{L}$-**yapı**sı (structure) şunlardan oluşur:

1. boş olmayan bir $A$ kümesi, $\mathfrak{A}$'nın *evreni*;
2. $\mathcal{L}$'nin her $c$ sabit sembolü için bir $c^{\mathfrak{A}} \in A$ elemanı;
3. $\mathcal{L}$'nin her $n$-li $f$ fonksiyon sembolü için bir $f^{\mathfrak{A}} \colon A^n \to A$ fonksiyonu;
4. $\mathcal{L}$'nin her $n$-li $R$ bağıntı sembolü için bir $R^{\mathfrak{A}} \subseteq A^n$ bağıntısı.

$c^{\mathfrak{A}}$ elemanı, $f^{\mathfrak{A}}$ fonksiyonu ve $R^{\mathfrak{A}}$ bağıntısı, $c$, $f$ ve $R$ sembollerinin $\mathfrak{A}$ içindeki *yorumları*dır.
:::

::: lean def:fol-structure
:::

Burada $A^n$, $A$'nın $n$ kopyasının Kartezyen çarpımıdır (@def:cartesian-product). Bir $A^n \to A$ fonksiyonu @def:function tanımındaki gibi bir fonksiyondur, $R^{\mathfrak{A}} \subseteq A^n$ de F1'deki anlamda (@def:relation) $n$-li bir bağıntıdır. Yapıları Fraktur harfleriyle $\mathfrak{A}$, $\mathfrak{B}$ ve $\mathfrak{N}$ diye, evrenlerini ise Latin harfleriyle $A$, $B$ ve $N$ diye yazarız. Dil sonlu olduğunda yapıyı $\mathfrak{A} = (A, c^{\mathfrak{A}}, f^{\mathfrak{A}}, R^{\mathfrak{A}})$ gibi bir demet olarak listeleriz ve $f^{\mathfrak{A}}$ ya da $R^{\mathfrak{A}}$ yerine çoğu kez fonksiyonun ya da bağıntının bilinen adını yazarız.

Tanımdaki iki kural birer seçimdir. Birincisi, evren boş değildir. Her yapının bir elemanı vardır, bu yüzden $\exists x \, (x = x)$ cümlesi her yapıda doğru olacaktır ve @lem:fol-prenex-rules buna ihtiyaç duyar. İkincisi, $=$ için bir yorum yoktur. Eşitlik sembolü mantıksal bir semboldür ve her yapıda elemanların eşitliği anlamına gelir.

## Örnekler

::: example ex:fol-structures (Yapılar)
1. *Aritmetiğin standart modeli* $\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$, evreni $\mathbb{N}$ olan $\mathcal{L}_{\mathrm{ar}}$-yapısıdır; bu yapıda $0^{\mathfrak{N}}$, $0$ sayısıdır, $S^{\mathfrak{N}}(n) = n + 1$'dir ve $+$, $\cdot$ ile $<$ bilinen anlamlarını taşır.
2. $\{0, 1, +, \cdot\}$ dili için $\mathbb{Z}_5$ yapısının evreni, $5$ modülünde kalanların $\{0, 1, 2, 3, 4\}$ kümesidir. Toplama ve çarpma $5$ modülünde yapılır, tıpkı F1, Kısım 6.5 ve Bölüm 9'daki gibi. $\mathbb{Z}_6$ yapısı aynıdır, yalnız modül $6$'dır.
3. $\{<\}$ dili için $(\mathbb{N}, <)$, $(\mathbb{Z}, <)$, $(\mathbb{Q}, <)$, $(\mathbb{R}, <)$ ve $(\{0, 1, 2, 3\}, <)$ yapıları $<$ sembolünü bilinen sıralama olarak yorumlar. $(\{1, 2, \dots, 6\}, \mid)$ yapısı ise $<$ sembolünü “böler” bağıntısı olarak yorumlar.
4. $\{E\}$ dili için bir yapı, bir $E^{\mathfrak{G}} \subseteq G^2$ bağıntısı olan bir $G$ kümesidir: $(a, b) \in E^{\mathfrak{G}}$ olduğunda $a$'dan $b$'ye bir ayrıt bulunan yönlü bir çizge. @fig:fol-digraph-structure içindeki resimde gösterilen $\mathfrak{G}$ yapısının evreni $\{a, b, c, d\}$'dir ve ayrıtları $(a, b)$, $(b, c)$, $(c, a)$ ve $(d, a)$'dır.
5. $\{c, f, R\}$ dili için @fig:fol-structure-tables içindeki resimde gösterilen $\mathfrak{A}$ yapısının evreni $\{0, 1, 2, 3\}$'tür. Burada $c^{\mathfrak{A}} = 0$'dır, $f^{\mathfrak{A}}$ fonksiyonu $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$ ve $3 \mapsto 1$ biçimindedir ve
$$
R^{\mathfrak{A}} = \{(0, 1), (0, 3), (1, 2), (2, 2), (2, 3), (3, 1)\} .
$$
:::

::: figure fig:fol-structure-tables {fig=f2-fol-structure-tables width=0.95}
$\{c, f, R\}$ dili için tablolarla verilen $\mathfrak{A}$ yapısı. $c^{\mathfrak{A}}$ sabiti tek bir elemandır, $f^{\mathfrak{A}}$ fonksiyonu tek satırlı bir tablodur. $R^{\mathfrak{A}}$ bağıntısı, $(a, b) \in R^{\mathfrak{A}}$ olduğunda $a$ satırı ile $b$ sütununda $1$ bulunan bir tablodur. Sağ taraf aynı veriyi bir resim olarak çizer: $R^{\mathfrak{A}}$ için oklar, $f^{\mathfrak{A}}$ için kesikli oklar.
:::

::: figure fig:fol-digraph-structure {fig=f2-fol-digraph-structure width=0.7}
$\{E\}$ dili için, evreni $\{a, b, c, d\}$ ve dört ayrıtı olan $\mathfrak{G}$ yapısı. Tek bir ikili bağıntı sembolü için bir yapı yönlü bir çizgedir ve yönlü bir çizge $\{E\}$ için bir yapıdır.
:::

Sonlu bir yapı, sonlu miktarda veridir. $A$'nın $n$ elemanı varsa, evreni $A$ olan ve $\{c, f, R\}$ için olan bir yapıda $c$ için $n$ elemandan biri, $f$ için $n^n$ fonksiyondan biri ve $R$ için $2^{n^2}$ bağıntıdan biri seçilir. Yani bunlardan $n \cdot n^n \cdot 2^{n^2}$ tane vardır, bu da $n = 4$ için $67\,108\,864$ eder. Bu yapıların birçoğu yalnızca elemanların adlarında ayrılır; @sec:fol-isomorphism kısmı onları izomorfizma farkıyla sayar.

## Bir küme, çok yapı

Bir yapı, evreninden daha fazlasıdır. $\{0, 1, 2, 3\}$ kümesi, $(\{0, 1, 2, 3\}, <)$ sıralama yapısını, $\{c, f, R\}$ için $\mathfrak{A}$ yapısını ve $\{<\}$ için $2^{16}$ yapıyı, yani onun üzerindeki her bağıntı için bir yapıyı taşır. Aynı dilin birbirinden çok farklı türde yapıları da vardır: $\{<\}$ sıralama dilinin $(\mathbb{Q}, <)$ ve $(\{1, \dots, 6\}, \mid)$ yapıları bulunur, ayrıca $E$ yerine $<$ ile okunan her yönlü çizge de onun bir yapısıdır. Dilin bir cümlesi bu yapıların her birinden söz eder ve @sec:fol-satisfaction kısmı onun her birindeki doğruluğunu tanımlar.

Bir $\mathcal{L}'$ diline ait bir yapı, her daha küçük $\mathcal{L} \subseteq \mathcal{L}'$ dili için bir yapı verir: evreni ve $\mathcal{L}$'nin sembollerinin yorumlarını tutun, gerisini unutun. Bu, yapının $\mathcal{L}$'ye *indirgemesi*dir (reduct). Örneğin $(\mathbb{N}, <)$, $\mathfrak{N}$'nin $\{<\}$ diline indirgemesidir. Öbür yönde, bir yapı yeni sembollerin yorumlarıyla genişletilebilir. Bölüm 7 yapıları, her eleman için bir tane olmak üzere yeni sabit sembolleriyle genişletir.

examples/F2/fol paketinde `Structure` tipi, evreni $\{0, 1, \dots, n - 1\}$ olan sonlu bir yapıyı saklar. Tipte $n$ büyüklüğü ve fonksiyon ile bağıntı sembollerinden eleman listeleri üzerindeki Go fonksiyonlarına giden eşlemeler vardır; bir sabit sembolü de argümanı olmayan bir fonksiyon sembolüdür. Testler $\mathbb{Z}_5$'i, $\mathfrak{A}$ yapısını, $\mathfrak{G}$ çizgesini ve dört elemanlı sıralamayı bu yolla kurar.

::: check chk:fol-structures
1. $\mathfrak{A}$ içinde $f^{\mathfrak{A}}(f^{\mathfrak{A}}(c^{\mathfrak{A}}))$ değerini hesaplayın ve $(b, 2) \in R^{\mathfrak{A}}$ olan $b$ elemanlarını listeleyin.
2. $\{<\}$ dili için evreni $\{0, 1, 2\}$ olan kaç yapı vardır? Bunlardan kaçı $<$ sembolünü katı tam sıralama olarak yorumlar?
3. $\{c, f, R\}$ için evreni $\varnothing$ olan bir yapı var mıdır? Evreni tek elemanlı olan var mıdır?
:::
