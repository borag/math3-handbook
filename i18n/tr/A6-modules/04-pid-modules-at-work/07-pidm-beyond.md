---
title: Esas ideal bölgelerinin ötesi
source: content/A6-modules/04-pid-modules-at-work/07-pidm-beyond.md
source_hash: "52078a67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Yapı teoreminin durduğu yer

Yapı teoreminin (@thm:snf-structure) iki varsayımı vardır: halka bir esas ideal bölgesidir ve modül sonlu üreteçlidir. Bu kısım her birini sırayla bırakır ve devirli modüllerin direkt toplamı olmayan bir modül gösterir. Her örnek tek bir fikre dayanır: bir bölgede sıfırdan farklı iki eleman her zaman buluşur.

## İki değişken

$k$ bir cisim, $R = k[x, y]$ ve $\mathfrak{m} = (x, y)$ olsun. $\mathfrak{m}$, sabit terimi $0$ olan polinomların idealidir. Serbest $R$ modülünün sonlu üreteçli bir alt modülüdür ve burulması yoktur. Bir esas ideal bölgesi üzerinde böyle bir modül serbesttir (@thm:snf-submodule-free). $R$ üzerinde serbest değildir.

::: proposition prop:pidm-xy-not-free ($(x, y)$ ideali)
$R = k[x, y]$ ve $\mathfrak{m} = (x, y)$ olsun.

1. $\mathfrak{m}$'nin herhangi iki elemanı $R$ üzerinde doğrusal bağımlıdır ve $\mathfrak{m}$ serbest değildir.
2. $\mathfrak{m}$ ayrışmazdır: $\mathfrak{m} = N_1 \oplus N_2$ ise $N_1 = 0$ ya da $N_2 = 0$ olur.
3. $\mathfrak{m}$, devirli modüllerin direkt toplamı değildir.
:::

::: proof
1. $a, b \in \mathfrak{m}$ için $b \cdot a - a \cdot b = 0$ olur ve $a = b = 0$ olmadıkça $(b, -a)$ katsayılarının ikisi birden $0$ değildir. Yani $\mathfrak{m}$'nin bir tabanında en çok bir eleman vardır. $\mathfrak{m} \neq 0$ olduğundan taban boş değildir. $\{c\}$ tabanı $\mathfrak{m} = Rc$ verirdi. O zaman $c$, $x$'i ve $y$'yi böler, dolayısıyla $c$ sıfırdan farklı bir sabittir ve bu sabit $\mathfrak{m}$'de değildir. Yani $\mathfrak{m}$ serbest değildir.

2. $\mathfrak{m} = N_1 \oplus N_2$ olsun ve $a \in N_1$ ile $b \in N_2$ elemanlarının ikisi de sıfırdan farklı olsun. $ab$ çarpımı $b \cdot a \in N_1$ ve aynı zamanda $a \cdot b \in N_2$ olur, yani $ab \in N_1 \cap N_2 = 0$. Ama $R$ bir bölge olduğundan $ab \neq 0$. Demek ki $N_1 = 0$ ya da $N_2 = 0$.

3. Madde 2 gereğince, $\mathfrak{m}$'ye eşit olan devirli modüllerin bir direkt toplamında sıfırdan farklı tek bir toplam terimi olur. Bu durumda $\mathfrak{m}$ devirli olurdu: $\mathfrak{m} = Rc$. Madde 1 bunun olmadığını gösterdi.
:::

İspat yalnızca $R$'nin bir bölge olduğunu ve idealin esas olmadığını kullanır. Yani bir bölgenin esas olmayan her ideali ayrışmazdır ve serbest değildir. $\mathbb{Z}[\sqrt{-5}]$ halkasının $I = (2, 1 + \sqrt{-5})$ ideali bir örnektir ve @thm:proj-ideal-not-free bunun projektif olduğunu göstermişti. $\mathfrak{m}$ ideali ise projektif bile değildir (@exr:proj-not-projective-m).

::: figure fig:pidm-xy {fig=a6-pidm-xy width=0.8}
$i, j \leq 4$ için $x^iy^j$ tek terimlileri nokta olarak. $(x, y)$ ideali $1$ dışındaki hepsini içerir. $x$'in katları $i \geq 1$ sütunlarını, $y$'nin katları $j \geq 1$ satırlarını doldurur ve iki bölge $xy$'nin katlarında çakışır. Çakışma $y \cdot x - x \cdot y = 0$ bağıntısıdır ve iki üretecin neden taban olmadığını açıklar.
:::

## Sonlu üreteçli olmayan modüller

$\mathbb{Z}$ üzerinde ikinci varsayım önemlidir. Rasyonel sayıların burulması yoktur ve serbest değildirler (@prop:modh-q-not-free). Yukarıdaki madde 2'nin akıl yürütmesi daha fazlasını gösterir: $\mathbb{Q} = N_1 \oplus N_2$ ve sıfırdan farklı $a = p/q \in N_1$, $b = r/s \in N_2$ ise $qr \cdot a = pr = ps \cdot b$, $N_1 \cap N_2$ içinde sıfırdan farklı bir elemandır. Yani $\mathbb{Q}$ ayrışmazdır ve devirli değildir, dolayısıyla devirli grupların direkt toplamı değildir.

$\mathbb{Z}$'nin sayılabilir sonsuz kopyasının çarpımı olan $\mathbb{Z}^{\mathbb{N}}$, terim terim toplamla birlikte bütün tam sayı dizilerinin grubudur. Burulması yoktur ve sonlu sayıda terimi sıfırdan farklı olan dizilerin direkt toplamı $\mathbb{Z}^{(\mathbb{N})}$'yi içerir. Bu toplam $e_0, e_1, e_2, \dots$ tabanıyla serbesttir. Çarpımın kendisi serbest değildir. Bunu ispatsız veriyoruz.

::: theorem thm:pidm-baer-specker (Baer ve Specker)
1. $\mathbb{Z}^{\mathbb{N}}$ grubu serbest bir değişmeli grup değildir [@baer1937].
2. $\mathbb{Z}^{\mathbb{N}}$'nin her sayılabilir alt grubu serbesttir [@specker1950].
3. Her $\mathbb{Z}^{\mathbb{N}} \to \mathbb{Z}$ homomorfizması, bir $N$ için, $N$ tane sıfırla başlayan dizilerde sıfırdır. Dolayısıyla $e_n$'lere kısıtlama yoluyla $\operatorname{Hom}(\mathbb{Z}^{\mathbb{N}}, \mathbb{Z}) \cong \mathbb{Z}^{(\mathbb{N})}$ olur [@specker1950].
:::

Madde 2, madde 1'deki başarısızlığı hiçbir sayılabilir sınamanın göremeyeceğini gösterir: $\mathbb{Z}^{\mathbb{N}}$'nin her sayılabilir parçası serbesttir ama bütünü değildir. Madde 3, madde 1'i verir. $\mathbb{Z}^{\mathbb{N}}$'nin bir $B$ tabanı olsaydı $B$ sayılamaz olurdu, çünkü $\mathbb{Z}^{\mathbb{N}}$ sayılamazdır ve sayılabilir bir küme üzerindeki serbest değişmeli grup sayılabilirdir. @thm:modh-free-universal gereğince $\mathbb{Z}$'ye giden homomorfizmalar $B \to \mathbb{Z}$ dönüşümleriyle eşleşirdi ve bunlardan sayılamaz sonsuz çoklukta vardır. Madde 3 ise yalnızca sayılabilir sonsuz çoklukta olduğunu söyler.

## Dedekind bölgeleri

Esas ideal bölgeleriyle $k[x, y]$ arasında, $\mathbb{Z}[\sqrt{-5}]$ gibi sayı cisimlerinin tam sayılar halkaları yer alır. Burada ideallerin esas olması gerekmez ama sıfırdan farklı her ideal projektiftir. Steinitz teoremi (@thm:proj-steinitz) sonlu üreteçli projektif modülleri betimler: sıfırdan farklı her biri, bir $J$ ideali için $R^{n-1} \oplus J$ biçimindedir. Burada $n \geq 1$ onun rankıdır ve $J$, kesirler cisminin sıfırdan farklı bir elemanıyla çarpmaya kadar önemlidir. Böyle bir halka üzerinde burulmasız sonlu üreteçli bir modül ideallerin direkt toplamıdır, dolayısıyla projektiftir [@steinitz1911]. Burulma alt modülü $T$ olan sonlu üreteçli bir $M$ modülü için $M/T$ burulmasızdır, yani projektiftir ve $0 \to T \to M \to M/T \to 0$ dizisi @thm:proj-equivalent gereğince parçalanır. Böylece $M \neq T$ iken $M \cong T \oplus R^{n-1} \oplus J$ olur. Yapı teoremi tek bir değişiklikle geçerli kalır: serbest kısım $R^n$, $R^{n-1} \oplus J$ olur ve $J$'nin sınıfı yeni bir değişmezdir. A7 bu sonuçları bütün Dedekind bölgeleri için ispatlar.

::: check chk:pidm-beyond
1. $r \cdot x^2 + s \cdot (xy + y^2) = 0$ olacak biçimde, ikisi birden $0$ olmayan $r, s \in k[x, y]$ bulun.
2. $\mathbb{Z}[x]$ halkasının $(2, x)$ ideali serbest midir? Ayrışmaz mıdır?
3. $\mathbb{Z}[\tfrac12] = \{ a/2^n : a \in \mathbb{Z}, \ n \geq 0 \}$ grubunun devirli grupların direkt toplamı olmadığını gösterin.
:::
