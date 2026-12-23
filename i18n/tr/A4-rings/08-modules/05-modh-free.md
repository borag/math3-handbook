---
title: Serbest modüller
source: content/A4-rings/08-modules/05-modh-free.md
source_hash: "1963dbcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tabanlar

A1'deki sözcükler burada da geçerlidir. Bir $R$-modül $M$'nin elemanlarından oluşan $(e_i)_{i \in I}$ ailesi, $M$'nin her elemanı bunlardan sonlu sayıda olanların $r_1 e_{i_1} + \dots + r_k e_{i_k}$ biçiminde bir bileşimi olduğunda $M$'yi *gerer*. Farklı $e_i$'lerin böyle bir bileşimi ancak bütün katsayıları $0$ olduğunda $0$ oluyorsa aile *doğrusal bağımsızdır*. Doğrusal bağımsız olan ve $M$'yi geren bir aileye *taban* denir.

::: definition def:modh-free (Serbest modül)
Tabanı olan bir $R$-modülüne **serbest modül** (free module) denir.
:::

::: lean def:modh-free
:::

$(e_i)$, $M$'nin bir tabanı ise her $m \in M$, A1'deki gibi, $e_i$'lerin tek bir biçimde bileşimidir. Böylece $M$, her $i$ için bir tane olmak üzere $R$'nin kopyalarının direkt toplamına izomorftur. Tabanın $n$ elemanı varsa $M \cong R^n$ olur.

::: example ex:modh-free (Serbest ve serbest olmayan)
1. $R^n$ serbesttir ve tabanı standart sütunlardan oluşan $e_1, \dots, e_n$'dir. $R[x]$ serbesttir ve tabanı $1, x, x^2, \dots$'dir.
2. A3, Bölüm 8'deki serbest Abel grubu serbest bir $\mathbb{Z}$-modülüdür ve karşıtı da doğrudur.
3. $n \geq 2$ için $\mathbb{Z}/n$, $\mathbb{Z}$ üzerinde serbest değildir. Her $m$ elemanı için $n \neq 0$ olmak üzere $nm = 0$ olur, bu yüzden hiçbir eleman doğrusal bağımsız değildir. Boş tabanlı tek modül de $0$'dır.
4. $\mathbb{Z}/6$ halkası kendi üzerinde bir modül olarak serbesttir ve tabanı $1$'dir. Alt modülü $\{0, 2, 4\}$ ise $\mathbb{Z}/6$ üzerinde serbest değildir: onun her $m$ elemanı için $\mathbb{Z}/6$'da $3 \neq 0$ olmak üzere $3m = 0$ olur.
:::

Demek ki serbest bir modülün alt modülü serbest olmak zorunda değildir. Bölüm 9'da görüleceği gibi, bir esas ideal bölgesi üzerinde ise serbesttir.

::: pitfall pit:modh-basis (Geren kümeler ve bağımsız kümeler)
Bir vektör uzayında her geren küme bir taban içerir ve her bağımsız küme bir tabanın içinde yer alır. $\mathbb{Z}$ üzerinde ikisi de geçerli değildir. $\{2, 3\}$ kümesi $\mathbb{Z}$'yi gerer, çünkü $3 - 2 = 1$'dir, ama bağımsız değildir, çünkü $3 \cdot 2 - 2 \cdot 3 = 0$'dır. Hiçbir alt kümesi taban değildir: $\{2\}$ ve $\{3\}$ germez. $\{2\}$ kümesi bağımsızdır ama hiçbir tabanın içinde yer almaz. $\mathbb{Z}$'nin yalnızca iki tabanı vardır: $\{1\}$ ve $\{-1\}$.
:::

## Evrensel özellik

Bir tabanın önemi, serbest bir modülden çıkan dönüşümlerin serbestçe kurulabilmesidir.

::: theorem thm:modh-free-universal (Serbest bir modülden çıkan dönüşümler)
$M$, tabanı $(e_i)_{i \in I}$ olan serbest bir $R$-modül ve $N$ bir $R$-modül olsun. $N$'nin elemanlarından oluşan her $(n_i)_{i \in I}$ ailesi için, öyle tek bir $\varphi: M \to N$ homomorfizması vardır ki bütün $i$'ler için $\varphi(e_i) = n_i$ olur.
:::

::: proof
Her $m \in M$, yalnızca sonlu sayıda $r_i \neq 0$ içeren tek bir $(r_i)$ ailesi için $\sum_i r_i e_i$ biçimindedir. $\varphi(m) = \sum_i r_i n_i$ alın. Bu, $r_i$'lerin tekliği sayesinde iyi tanımlıdır. Bir homomorfizmadır, çünkü $m + m'$ ve $rm$'nin katsayıları $r_i + r'_i$ ve $r r_i$'dir. $e_i$'yi $n_i$'ye gönderir. $\psi(e_i) = n_i$ olan her $\psi$ homomorfizması için $\psi(m) = \sum_i r_i \psi(e_i) = \varphi(m)$ olur, yani böyle başka homomorfizma yoktur.
:::

::: lean thm:modh-free-universal
:::

Teorem, her modülün serbest bir modülün bölüm modülü olduğunu gösterir.

::: proposition prop:modh-quotient-of-free (Her modül serbest bir modülün bölüm modülüdür)
$(m_i)_{i \in I}$, $R$-modül $M$'yi geren bir aile ve $F$, tabanı $(e_i)_{i \in I}$ olan serbest bir modül olsun. $\pi(e_i) = m_i$ olan $\pi: F \to M$ homomorfizması örtendir ve $M \cong F / \ker \pi$ olur. $M$, $n$ elemanla gerilirse $R^n$'nin bir $K$ alt modülü için $M \cong R^n / K$ olur.
:::

::: proof
$\pi$ dönüşümü @thm:modh-free-universal gereğince vardır. Görüntüsü her $m_i$'yi içerir, bu yüzden $M$'dir. Birinci izomorfizma teoremini uygulayın (@thm:modh-isomorphism-theorems).
:::

::: lean prop:modh-quotient-of-free
:::

## Matrisler

$\varphi: R^m \to R^n$ homomorfizması, $R^n$'deki $\varphi(e_1), \dots, \varphi(e_m)$ sütunlarıyla belirlenir. Bunları yan yana koyarak $R$ üzerinde $n \times m$ boyutlu bir $A$ matrisi elde edin. O zaman her $v$ sütunu için $\varphi(v) = Av$ olur.

::: proposition prop:modh-free-matrices (Serbest modüllerin homomorfizmaları matrislerdir)
$A \mapsto (v \mapsto Av)$ dönüşümü, $R$ üzerindeki $n \times m$ matrislerden $\operatorname{Hom}_R(R^m, R^n)$'ye bir $R$-modül izomorfizmasıdır. $v \mapsto Bv$ ile $v \mapsto Av$'nin bileşkesi $v \mapsto ABv$'dir. $R^n$ üzerindeki $v \mapsto Av$ dönüşümü, ancak ve ancak $\det A$ değeri $R$'nin bir tersinir elemanı ise bir izomorfizmadır.
:::

::: proof
@thm:modh-free-universal gereğince her homomorfizma tek bir matristen gelir: $\varphi(e_j)$ sütunlarından oluşan matristen. Toplamlar, skaler katlar ve bileşkeler, A1'deki gibi uyuşur. Son ifade için, determinant ve ek matris her değişmeli halka üzerinde, bir cisim üzerindeki formüllerin aynısıyla tanımlanır. $\det(AB) = \det A \det B$ ve $A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A) I$ özdeşlikleri orada da geçerlidir. Her iki tarafın her elemanı, $A$ ve $B$'nin elemanlarının tam sayı katsayılı bir polinomudur. İki taraf bütün gerçek elemanlar için uyuşur, bu yüzden polinom olarak eşittirler ve sonra herhangi bir değişmeli halkadaki elemanlar için de uyuşurlar. $\det A = u$ tersinir bir eleman ise $u^{-1}\operatorname{adj}(A)$, $A$'nın bir tersidir. $AB = I$ ise $\det A \det B = 1$ olur, yani $\det A$ tersinirdir.
:::

::: lean prop:modh-free-matrices
:::

Demek ki $\mathbb{Z}^n$'nin otomorfizmaları, A3'teki gibi (@prop:fab-unimodular), determinantı $\pm 1$ olan tam sayı matrisleridir. $F[x]$ üzerinde ise determinantı sıfırdan farklı bir sabit olan polinom matrisleridir.

## Rank

Bir cisim üzerinde, $m$ vektörlük bir tabanı ve $n$ vektörlük bir tabanı olan uzayda $m = n$ olur. Sıfırdan farklı herhangi bir değişmeli halka üzerinde de aynısı geçerlidir ve ispat soruyu bir cisme indirger.

$R$'nin bir $I$ ideali ve bir $M$ modülü için $IM$, $a \in I$ ve $m \in M$ olmak üzere $am$ çarpımlarının ürettiği alt modül olsun. $M/IM$ bölüm modülü, $(r + I)(m + IM) = rm + IM$ ile $R/I$ üzerinde bir modüldür. Bu iyi tanımlıdır, çünkü $a \in I$ için $am \in IM$'dir.

::: theorem thm:modh-rank (Rank iyi tanımlıdır)
$R$ sıfırdan farklı bir değişmeli halka olsun. $R^m \cong R^n$ ise $m = n$ olur. Yani sonlu tabanlı bir serbest modülün bütün tabanları aynı sayıda elemana sahiptir.
:::

::: proof
@prop:rquo-maximal-exists gereğince $R$ halkasının bir $\mathfrak{m}$ maksimal ideali vardır ve $k = R/\mathfrak{m}$ bir cisimdir (@thm:rquo-prime-maximal). $R^n$ içinde $\mathfrak{m}R^n$ alt modülü, bütün elemanları $\mathfrak{m}$'de olan sütunların kümesidir. Bu yüzden her elemanın $\mathfrak{m}$ modülünde indirgenmesi, $k$ üzerinde vektör uzayları olarak $R^n / \mathfrak{m}R^n \cong k^n$ izomorfizmasını verir.

$\varphi: R^m \to R^n$ bir izomorfizma olsun. $\varphi(am) = a\varphi(m)$ olduğundan $\varphi$, $\mathfrak{m}R^m$'yi $\mathfrak{m}R^n$ içine gönderir ve tersi $\mathfrak{m}R^n$'yi $\mathfrak{m}R^m$ içine gönderir. Böylece $\varphi$ bir $R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n$ izomorfizması üretir ve bu dönüşüm $k$-doğrusaldır. Yani $k$ üzerinde vektör uzayları olarak $k^m \cong k^n$ olur ve A1'deki boyut kavramı gereğince $m = n$ olur.

$M$'nin $m$ ve $n$ elemanlı tabanları varsa $R^m \cong M \cong R^n$ olur, dolayısıyla $m = n$'dir.
:::

::: lean thm:modh-rank
:::

::: definition def:modh-rank (Serbest modülün rankı)
Sonlu tabanlı bir $M$ serbest modülünün bir tabanındaki eleman sayısına **serbest modülün rankı** (rank of a free module) denir.
:::

::: lean def:modh-rank
:::

$R = \mathbb{Z}$ için bu rank, bir serbest Abel grubunun rankıdır (A3, @thm:fab-rank-invariant). Oradaki ispat $2$ modülünde indirger ve bu, $\mathfrak{m} = 2\mathbb{Z}$ ile aynı ispattır.

## Rasyoneller serbest değildir

Burulmasız bir değişmeli grubun serbest olması gerekmez. Standart örnek rasyonel sayılardır.

::: proposition prop:modh-q-not-free (Rasyoneller tam sayılar üzerinde serbest değildir)
$\mathbb{Z}$-modül $\mathbb{Q}$ serbest değildir.
:::

::: proof
$\mathbb{Q}$'nun sıfırdan farklı herhangi iki elemanı $a/b$ ve $c/d$, $\mathbb{Z}$ üzerinde doğrusal bağımlıdır:
$$ bc \cdot \frac{a}{b} - ad \cdot \frac{c}{d} = ac - ac = 0 , $$
ve $bc \neq 0$'dır. Bu yüzden $\mathbb{Q}$'nun bir tabanı en çok bir elemanlıdır. Taban boş değildir, çünkü $\mathbb{Q} \neq 0$'dır. $\{q\}$ bir taban olsaydı $q \neq 0$ ve $\mathbb{Q} = \mathbb{Z}q$ olurdu. Ama $q/2 \notin \mathbb{Z}q$'dur, çünkü $q/2 = nq$ eşitliği $n = 1/2$ verir.
:::

::: lean prop:modh-q-not-free
:::

@fig:modh-q-not-free içindeki resim ispatın fikrini gösteriyor. Her devirli $\mathbb{Z}q$ alt modülü $q/2$'yi içermez ve $\mathbb{Z} \subset \tfrac12\mathbb{Z} \subset \tfrac14\mathbb{Z} \subset \cdots$ zinciri $\mathbb{Q}$ içinde hiç durmaz. Aynı ispat, $\mathbb{Q}$'nun $\mathbb{Z}$ üzerinde sonlu üreteçli olmadığını da gösterir (@exr:modh-q-not-free).

::: figure fig:modh-q-not-free {fig=a4-modh-q-not-free width=0.8}
$\mathbb{Q}$'nun $\mathbb{Z}$, $\tfrac12\mathbb{Z}$, $\tfrac14\mathbb{Z}$ ve $\tfrac18\mathbb{Z}$ alt modülleri, $0$'dan $2$'ye uzanan aralığın dört kopyası üzerinde çizilmiştir. Her satır, üstündeki satırın noktalarını ve ardışık herhangi iki noktanın tam ortasında yeni bir nokta içerir. Hiçbir satır, bir sonrakinin bütün noktalarını içermez.
:::

::: check chk:modh-free
1. $\mathbb{Z}^2$'nin $\{(a, b) \in \mathbb{Z}^2 : a + b \text{ çift}\}$ alt modülünün bir tabanını bulun.
2. $\begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}$ matrisi $\mathbb{Z}^2$'nin bir otomorfizması mıdır? $\begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$ matrisi bir otomorfizma mıdır?
3. $\mathbb{Z}[x]$, $\mathbb{Z}$ üzerinde serbest midir? $a/2^k$ kesirlerinin kümesi olan $\mathbb{Z}[\tfrac12]$ serbest midir?
:::
