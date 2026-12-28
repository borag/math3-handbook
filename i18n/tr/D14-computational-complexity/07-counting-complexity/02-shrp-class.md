---
title: Sertifikaları saymak
source: content/D14-computational-complexity/07-counting-complexity/02-shrp-class.md
source_hash: "eff97873"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{NP}$ içindeki bir küme, bir sertifika olup olmadığını sorar. Şimdi sertifikaların sayısını soruyoruz. Bunu bir polinomla ve $\mathrm{P}$ içindeki bir kümeyle ölçeriz, böylece $x$ için bütün sertifikaların uzunluğu aynıdır.

::: definition def:shrp-class (#P sınıfı) {lean="none: Mathlib has no class of counting functions"}
**#P sınıfı** (class #P), aşağıdaki özellikte bir $q$ polinomu ve bir $B \in \mathrm{P}$ kümesi bulunan bütün $f \colon \{0, 1\}^* \to \{0, 1, 2, \dots\}$ fonksiyonlarının kümesidir: bütün $x$ için
$$ f(x) = \# \{ y \in \{0, 1\}^{q(|x|)} : \langle x, y \rangle \in B \} . $$
Formüllerde $\mathrm{\#P}$ yazarız.
:::

Demek ki $0 \leq f(x) \leq 2^{q(|x|)}$ olur ve $f(x)$'in en çok $q(|x|) + 1$ ikili basamağı vardır. Sertifikaların $p(|x|)$'e kadar farklı uzunlukları varsa, $y$ yerine $y \, 1 \, 0^{p(|x|) - |y|}$ yazın. Sayı değişmez.

Eski sınıflar, $\mathrm{\#P}$ içindeki fonksiyonlar hakkında sorulardır. Bir $A$ kümesi ancak ve ancak bir $f \in \mathrm{\#P}$ için $A = \{x : f(x) \geq 1\}$ ise $\mathrm{NP}$ içindedir. Ancak ve ancak polinomu $q$ olan bir $f$ için $A = \{x : f(x) > 2^{q(|x|) - 1}\}$ ise $\mathrm{PP}$ (@def:bppr-classes) içindedir, çünkü bir makinenin rastgele seçimleri bir $y$ kelimesidir.

::: example ex:shrp-members (#P içindeki fonksiyonlar)
1. Bir $\varphi$ formülü için $\mathrm{\#SAT}(\varphi)$, onu sağlayan atamaların sayısı olsun. Bir atama, her değişken için bir biti olan ve sıfırlarla tamamlanmış bir kelimedir. $\varphi$ bir 3-CNF ise (@def:ckl-three-sat) $\mathrm{\#3SAT}$ yazarız.
2. Elemanları $0$ ve $1$ olan bir matrisin permanentı $\mathrm{\#P}$ içindedir: bir sertifika bir $\sigma(1), \dots, \sigma(n)$ listesidir ve bunun, bütün $i$ için $m_{i \sigma(i)} = 1$ olan bir permütasyon olduğunu denetleriz.
3. Bir makinenin polinom zamanda hesapladığı her $f \geq 0$ fonksiyonu $\mathrm{\#P}$ içindedir (@exr:shrp-fp).
4. Bir çizgenin kapsayan ağaçlarının sayısı $\mathrm{\#P}$ içindedir. Bir determinant onu polinom zamanda hesaplar (@thm:gmx-matrix-tree).
:::

Bir formülün, bir matrisin ya da bir çizgenin kodu olmayan bir kelime $0$ değerini alır.

## Fonksiyonlar arasında indirgemeler

::: definition def:shrp-reductions (Sayıyı koruyan indirgeme, #P-tam) {lean="none: Mathlib has no reductions in polynomial time between functions"}
$f, g \colon \{0, 1\}^* \to \{0, 1, 2, \dots\}$ olsun.

1. $f$'den $g$'ye bir **sayıyı koruyan indirgeme** (parsimonious reduction), polinom zamanda hesaplanabilen ve bütün $x$ için $f(x) = g(h(x))$ olan bir $h$ fonksiyonudur.
2. *$g$ kâhinli* bir makine, soru şeridine bir $z$ kelimesi yazar ve bir adımda $g(z)$ değerini ikili yazılışıyla alır. Böyle makinelerin polinom zamanda karar verdiği kümelerin sınıfı $\mathrm{P}^g$'dir. $\mathrm{P}^{\mathrm{\#P}} = \bigcup_{g \in \mathrm{\#P}} \mathrm{P}^g$ koyarız.
3. $g$ kâhinli bir makine her $f \in \mathrm{\#P}$ fonksiyonunu polinom zamanda hesaplıyorsa $g$ fonksiyonuna *#P-zor* denir. Ayrıca $g \in \mathrm{\#P}$ ise ona **#P-tam** (#P-complete) denir.
:::

$g \in \mathrm{\#P}$ için bu kâhinin yerine bir küme kâhini konabilir: $g(z)$'nin $i$ numaralı ikili basamağı $1$ olan $\langle z, 1^i \rangle$ ikililerinin kümesi. Böylece gösterim @def:phie-relativized ile uyuşur. Zorluk, işaret için bir harfle, tam sayı değerli fonksiyonlar için de tanımlanır.

Madde 3 birçok soruya ve cevaplarla hesap yapmaya izin verir. Sayıyı koruyan bir $h$ indirgemesi daha fazlasını verir: $f(x) > 0$ olan $x$'lerin kümesi ile $g(x) > 0$ olan $x$'lerin kümesi arasında da bir indirgemedir (@def:npc-reduction).

::: theorem thm:shrp-sharp-sat (Sağlayan atamaları saymak) {lean="none: rests on the reduction from machines to formulas, which Mathlib does not have"}
Her $f \in \mathrm{\#P}$ için $f$'den $\mathrm{\#3SAT}$ fonksiyonuna sayıyı koruyan bir indirgeme vardır. Verdiği formüller, üç farklı değişken üzerinde tam olarak üç literali olan tümcelerin tümel evetlemeleridir. Demek ki $\mathrm{\#3SAT}$ ve $\mathrm{\#SAT}$ #P-tamdır.
:::

Cook-Levin teoreminin @sec:npcr-short kısmındaki ispatı sayıyı zaten korur.

::: proof
$f$, $q$ polinomuna ve $B \in \mathrm{P}$ kümesine ait olsun. $N$ makinesi bir $x$ girdisi için şunu yapsın. $1^{q(|x|)}$ kelimesini hesaplar, bu uzunlukta bir $y$ kelimesini harf harf tahmin eder, $\langle x, y \rangle$ yazar ve bu kelimenin $B$ içinde olup olmadığına başka tahmin yapmadan karar verir. $N$'nin bir yolu, tahmin ettiği harflerle belirlenir, çünkü öbür bütün adımlarda $N$'nin iki seçimi aynı şeyi yapar (@def:tihi-ntime). Böylece $N$'nin $x$ üzerinde tam olarak $f(x)$ tane kabul eden yolu vardır.

$N$ polinom zamanda çalışır. Sabit bir çarpan farkıyla zaman için bir sınır olan bir $T(n) = n^k + k$ polinomu seçin. Bu polinom zaman kurulabilirdir. @thm:npcr-short-cook-levin gereğince, tümcelerinde en çok üç literal olan ve sağlayan atamaları $N$'nin $x$ üzerindeki kabul eden yollarına birebir karşılık gelen bir $\varphi_x$ formülünü polinom zamanda hesaplayabiliriz. @rem:npcr-three-sat kısa tümceleri farklı değişkenler üzerinde üç literale tamamlar ve sağlayan atamaların sayısı aynı kalır. Böylece $f(x) = \mathrm{\#3SAT}(\varphi_x)$ olur.

@ex:shrp-members gereğince $\mathrm{\#3SAT}$ ve $\mathrm{\#SAT}$, $\mathrm{\#P}$ içindedir. $\mathrm{\#SAT}$ fonksiyonunun $\varphi_x$'teki değeri aynı sayıdır, dolayısıyla iki fonksiyon da #P-tamdır.
:::

@rem:npcr-three-sat içindeki yeni değişkenleri sabitleyen yedi tümce burada önemlidir: serbest yeni değişkenler sayıyı değiştirirdi.

::: pitfall pit:shrp-count-lost (Sayıyı kaybeden indirgemeler)
$\mathrm{NP}$ içindeki iki küme arasında bir indirgeme, sertifikaların sayıları hakkında hiçbir şey söylemez. $\mathrm{3SAT}$ kümesinden bir çizgenin bağımsız kümelerine olan alışılmış indirgeme (@prop:ckl-independent-set), her tümcedeki her literal için bir köşe alır. Bir tümcenin birkaç literalini doğru yapan bir sağlayan atama birkaç bağımsız küme verir. @exr:shrp-independent-sets bağımsız kümeleri başka bir kuruluşla sayar.
:::

## Karar vermesi kolay, sayması zor

Bir arama, yönlü bir çizgenin döngüsü olup olmadığına polinom zamanda karar verir. Burada bir döngü hiçbir köşeden iki kez geçmez ve ilmeklere izin vermeyiz. Döngüleri saymak ise başka bir iştir.

::: proposition prop:shrp-cycles (Döngüleri saymak) {lean="none: the hypothesis speaks about machines in polynomial time"}
Bir makine her yönlü çizgenin döngülerinin sayısını polinom zamanda hesaplıyorsa $\mathrm{P} = \mathrm{NP}$ olur.
:::

Her yayın yerine, birçok yerde iki yoldan birini seçme olanağı veren bir yol koyarız. O zaman bütün köşelerden geçen bir döngü, daha kısa olan bütün döngülerin toplamından daha çok sayılır.

::: proof
Böyle bir makineyle, $n \geq 2$ köşeli ve ilmeksiz bir $G$ yönlü çizgesinin bir Hamilton döngüsü olup olmadığına karar veririz. Bu problem NP-tamdır (@thm:ckl-hamiltonian).

$L = n \lceil \log n \rceil$ olsun; böylece $2^L \geq n^n$ olur. $u$'dan $v$'ye bir *elmasın* iki yeni köşesi $a$ ve $b$ ile $u \to a \to v$ ve $u \to b \to v$ yayları vardır. $G$'nin her yayının yerine, aralarında yeni köşeler bulunan $L$ elmaslık bir zincir koyun. Yeni $G'$ çizgesi polinom zamanda hesaplanır. $G'$'nin bir döngüsü bir zincirin içinde kalamaz, bu yüzden zincirleri baştan sona geçer ve $G$'nin bir döngüsüne karşılık gelir. $G$'de $k$ yaylı bir döngü, $G'$'de $2^{Lk}$ döngü verir: $Lk$ elmastaki her yol seçimi için bir tane.

$G$'nin bir Hamilton döngüsü varsa $G'$'nin en az $2^{Ln}$ döngüsü vardır. Yoksa $G$'nin bütün döngülerinin en çok $n - 1$ yayı vardır. Bir döngü, sabit bir başlangıçtan itibaren köşelerinin listesiyle belirlenir, dolayısıyla en çok $n + n^2 + \dots + n^{n-1} < n^n$ döngü vardır. Böylece $G'$'nin döngülerinin sayısı $n^n \cdot 2^{L(n-1)} \leq 2^{Ln}$ sayısından küçüktür. $G'$'nin döngülerinin sayısı soruya karar verir.
:::

::: example ex:shrp-cycles (Üç köşe)
$G$'nin üç köşesi ve altı yayın hepsi olsun. İki yaylı üç döngüsü ve üç yaylı iki döngüsü vardır. Burada $L = 3 \cdot 2 = 6$. Böylece $G'$'nin $3 \cdot 2^{12} + 2 \cdot 2^{18} = 536\,576$ döngüsü vardır; bu, $2^{18} = 262\,144$'ten çoktur.
:::

Bir mükemmel eşleme polinom zamanda bulunur ve @sec:shrp-zero-one, mükemmel eşlemelerin sayısının #P-tam olduğunu gösterir. Her tümcesinde iki literal olan formüller için $\mathrm{SAT}$, $\mathrm{P}$ içindedir (@prop:ckl-two-sat) ve $\mathrm{\#SAT}$ #P-tamdır (@exr:shrp-two-sat).

::: check chk:shrp-class
1. $f \in \mathrm{\#P}$ ve bütün $x$ için $f(x) \geq 1$ olsun. $f$'nin $B$ kümesi neden $f - 1$ fonksiyonu için hemen bir küme vermez?
2. $x_1 \vee x_2$ formülünü sağlayan kaç atama vardır, yeni bir $z$ değişkeniyle $(x_1 \vee x_2 \vee z)$ formülünü sağlayan kaç atama vardır? İkinci formül @thm:shrp-sharp-sat ispatında neden işe yaramaz?
3. @prop:shrp-cycles ispatında $L = 1$ ve $n = 4$ alın. Hamilton döngüsü olmayan ve $G'$'nin en az $2^4$ döngüsünün bulunduğu bir çizge verin.
:::
