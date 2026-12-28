---
title: Yine küçük bir alfabe
source: content/D14-computational-complexity/11-pcp-theorem/08-pcpg-composition.md
source_hash: "38039969"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuvvet aldıktan sonra harfler uzun kelimelerdir, ama uzunlukları bir sabittir. Böyle iki harf üzerindeki bir kısıt, sabit büyüklükte bir devredir. Her ayrıtın yerine devresinin sınayıcısını koyarız. Eski harfler kaybolur; yalnızca bitler ve bir testin on cevabı kalır.

## Kelime olarak harfler

Bir sınayıcı, birbirinden uzak kelimeler ister. Bu yüzden bir harfi kısa bir kelime olarak yazmayız. $h \geq 1$ ve $\Sigma$ en çok $2^h$ harfli bir alfabe olsun. Farklı harflere $\mathbb{F}_2^h$'nin farklı kelimelerini verin ve her harfi kelimesiyle özdeşleştirin. Bir $a$ harfinin $H(a)$ *uzun kelimesi*, $x \mapsto a \cdot x$ doğrusal fonksiyonunun tablosudur. $2^h$ biti vardır. @sec:pcpg-linearity kısmına göre iki farklı harfin uzun kelimelerinin göreli uzaklığı $\frac12$'dir.

$e$, $u$ ile $v$ arasında, kısıtı $C_e \subseteq \Sigma \times \Sigma$ olan bir ayrıt olsun. $D_e$, $2 \cdot 2^h$ girdili ve tam olarak $(a, b) \in C_e$ olan $(H(a), H(b))$ kelimelerini kabul eden bir devre olsun. Aynı anda iki şeyi kontrol eder: her iki yarı uzun kelimedir ve harfleri kısıtı sağlar. $k$ bitin her fonksiyonunun, bitleri birbiri ardına soran bir devresi vardır. $2 \cdot 2^h$ bitin yalnızca sonlu sayıda fonksiyonu vardır. Bu yüzden hepsi için devreler alabilir ve hepsinin kapı sayısı aynı olana kadar kullanılmayan kapılar ekleriz. O zaman @lem:pcpg-tester gereğince $N$ ve $R$ sayıları yalnızca $h$'ye bağlıdır.

::: theorem thm:pcpg-composition (Bir sınayıcıyla bileşim) {lean="none: uses circuits and constraint graphs, which are not in Mathlib"}
Her $h \geq 1$ için, şu özellikleri olan bir $K_h$ sabiti ve polinom zamanlı bir algoritma vardır. Algoritma, en az bir ayrıtı ve en çok $2^h$ harfi olan her $G$ kısıt çizgesini, $\Sigma_0 = \{0, 1\}^{10}$ üzerinde bir $G'$ kısıt çizgesine dönüştürür.

1. $G'$'nün ilmeği yoktur ve $|E'| = K_h |E|$ olur.
2. $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G') = 0$ olur.
3. $\mathrm{UNSAT}(G') \geq \frac{1}{1600} \mathrm{UNSAT}(G)$.
:::

$1600$'lük kayıp $h$'ye bağlı değildir. Bütün kuruluşun nedeni budur: büyük bir alfabe büyüklüğe mal olur, ama aralığa mal olmaz. @fig:pcpg-composition bir ayrıta ne olduğunu gösterir. Büyük harflerin yerine sabit büyüklükte harfler konmasına **alfabe küçültme** (alphabet reduction) denir.

::: figure fig:pcpg-composition {fig=d14-pcpg-composition width=0.95}
Bir ayrıtın yerine bir sınayıcı konur. $u$ ve $v$ blokları uzun kelimeler tutar ve $u$ ile $v$'deki öbür ayrıtlar aynı blokları kullanır.
:::

::: proof
*Kuruluş* (@fig:pcpg-composition). $G$'nin, ayrıtı olan her $v$ köşesi $2^h$ bit köşesinden oluşan bir *blok* olur. $u$ ile $v$ arasındaki her $e$ ayrıtı için, $D_e$ devresine karşılık gelen @lem:pcpg-tester-graph içindeki $T_e$ çizgesini, eklenen ispat ve testler için yeni köşelerle alırız. $T_e$'nin ilk $2 \cdot 2^h$ bit köşesi yeni değildir. Bunlar $u$'nun bloğu ve ardından $v$'nin bloğudur. Bir ilmek için her iki yarı da tek $v$ köşesinin bloğudur. $v$'deki bütün ayrıtlar $v$'nin bloğunu paylaşır.

$G$'nin her ayrıtı tam olarak $10 R$ ayrıt verir, dolayısıyla $K_h = 10 R$'dir. Her yeni ayrıt bir test köşesini bir bit köşesiyle birleştirir, dolayısıyla ilmek yoktur. Sabit bir $h$ için, sonlu sayıdaki devrelerin her birinin sınayıcısı sonlu bir tablodur, dolayısıyla algoritma polinom zamanda çalışır.

*Madde 2.* $\sigma$, $G$'nin hiçbir ayrıtını ihlal etmiyorsa $v$'nin bloğuna $H(\sigma(v))$ yazın. Her $e$ ayrıtı için $D_e$ devresi iki bloğu kabul eder. @lem:pcpg-tester-graph gereğince $T_e$'nin öbür köşeleri, hiçbir ayrıtı ihlal etmeyen harfler alır.

*Madde 3.* $\sigma'$, $G'$'nün herhangi bir ataması olsun. $w_v$, $v$'nin bloğundaki $2^h$ bitlik kelime olsun. $\sigma(v)$, $H(a)$'nın $w_v$'ye uzaklığının en küçük olduğu bir $a \in \Sigma$ harfi olsun. $F$, $G$'nin $\sigma$'nın ihlal ettiği ayrıtlarının kümesi olsun; o hâlde $|F| \geq \mathrm{UNSAT}(G) |E|$ olur.

$e \in F$, $u$ ile $v$ arasında bir ayrıt olsun. $(w_u, w_v)$'nin $D_e$'den $\frac18$-uzak olduğunu iddia ediyoruz. $D_e$'nin kabul ettiği bir $(H(a), H(b))$ kelimesi alın. O zaman $(a, b) \in C_e$ ve $(\sigma(u), \sigma(v)) \notin C_e$'dir. Demek ki $a \neq \sigma(u)$ ya da $b \neq \sigma(v)$ olur. $a \neq \sigma(u)$ olsun; öbür durum aynıdır. $H(a)$ ile $H(\sigma(u))$ kelimelerinin uzaklığı $\frac12$'dir. Üçgen eşitsizliği gereğince bunlardan birinin $w_u$'ya uzaklığı en az $\frac14$'tür. $H(\sigma(u))$ en yakınlardan biri olduğundan $H(a)$'nın uzaklığı en az bu kadardır. $w_u$ bloğu $(w_u, w_v)$ kelimesinin yarısıdır, dolayısıyla bütün kelimelerin göreli uzaklığı en az $\frac18$'dir.

@lem:pcpg-tester-graph gereğince $\sigma'$, $T_e$'nin $10 R$ ayrıtının en az $\frac{1}{8 \cdot 200} = \frac{1}{1600}$ oranını ihlal eder. Farklı $e$'ler için $T_e$ çizgelerinin ortak ayrıtı yoktur. Demek ki $\sigma'$ en az $\frac{1}{1600} |F| \cdot 10 R \geq \frac{1}{1600} \mathrm{UNSAT}(G) \, |E'|$ ayrıtı ihlal eder.
:::

İspat, bir bloğun doğru bir uzun kelime olup olmadığını hiç sormaz. Bütün uzun kelimelerden uzak olan bir blok, kabul edilen her kelimeden uzaktır, dolayısıyla aynı akıl yürütme onu da kapsar.

::: pitfall pit:pcpg-shared-blocks (Bloklar paylaşılmalıdır)
Her ayrıta iki bloğun kendi kopyasını verin. O zaman bir köşe her ayrıt için farklı bir harf kullanabilir ve her kısıt en az bir ikiliyi kabul ediyorsa her sınayıcı sağlanabilir. Sağlanmama değeri $0$'a düşer. Ortak blok, bir köşedeki bütün ayrıtlar için tek bir harfi zorunlu kılar.
:::

::: check chk:pcpg-composition
1. Bir alfabenin $1000$ harfi var. Bir uzun kelime ne kadar uzundur?
2. $D_e$ devresi neden her iki yarının da uzun kelime olduğunu kontrol eder?
3. $v$'deki bir ilmek için $w_v$ kelimesi iki kez kullanılır. Madde 3'ün ispatı bu durumu nerede ele alır?
:::
