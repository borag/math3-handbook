---
title: "Seyrek çizgelerden kodlar"
source: content/D5-coding-theory/12-expander-codes/01-expc-opening.md
source_hash: "87e2a522"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 her oranda iyi kodların var olduğunu gösterdi, ama onlar için hızlı bir çözücü vermedi. @prop:lcod-hard gereğince bütün doğrusal kodlar için çalışan hızlı bir çözücü bekleyemeyiz. Bu yüzden bir kod ailesi arıyoruz.

Soru şudur. $n$ uzunluğunda $O(n)$ işlemle, konumların sabit bir kesrine kadar yanlış harfi düzelten bir çözücüsü olan, asimptotik olarak iyi bir kod ailesi var mıdır?

Bu bölümün yanıtı evettir. Hem uzaklık hem çözücü, bir çizgenin bir tek özelliğinden gelir.

## Bir denetim matrisinin çizgesi

::: definition def:expc-tanner (Tanner çizgesi)
$H = (h_{ji})$, $\mathbb{F}_q$ üzerinde $m \times n$ boyutlu bir matris ve $C = \{x \in \mathbb{F}_q^n : Hx^{\mathsf T} = 0\}$ olsun. $H$'nin **Tanner çizgesi** (Tanner graph), solda $n$ konumun, sağda $H$'nin denetim denen $m$ satırının bulunduğu [[bipartite-graph|iki parçalı çizgedir]]. $i$ konumu ile $j$ denetimi, ancak ve ancak $h_{ji} \ne 0$ ise bir ayrıtla bağlıdır. Buna $C$ kodunun bir Tanner çizgesi de deriz.
:::

::: lean def:expc-tanner
:::

Burada $H$'nin satırları bağımlı olabilir, dolayısıyla $H$'nin @def:lcod-parity-check anlamında bir parite denetim matrisi olması gerekmez. $q = 2$ için çizge $H$'yi, dolayısıyla kodu belirler. $G$ çizgesinin ikili kodu için $C(G)$ yazarız. Bir kelime, ancak ve ancak her denetimde o denetime bağlı konumların harflerinin toplamı 0 ise $C(G)$'dedir. $q > 2$ için her ayrıta $h_{ji}$ elemanını da yazmak gerekir.

::: example ex:expc-seven (Uzunluğu 7 olan Hamming kodu)
$H$'nin $i$. sütunu, en düşük basamağı en üstte olmak üzere, iki tabanında $i$ sayısı olsun:
$$ H = \begin{bmatrix} 1 & 0 & 1 & 0 & 1 & 0 & 1 \\ 0 & 1 & 1 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 1 & 1 & 1 & 1 \end{bmatrix} . $$
@fig:expc-opening içinde 1, 2 ve 4 konumlarının derecesi 1, 7 konumunun derecesi 3, ötekilerin derecesi 2'dir. Her denetimin derecesi 4'tür. $1110000$ kelimesi bir kod kelimesidir: 1 harflerini denetim 1, 1 ve 3 konumlarında, denetim 2 ise 2 ve 3 konumlarında okur; denetim 3 hiç 1 harfi okumaz.
:::

## Bir kod, birçok çizge

Bir Tanner çizgesi bir matrise aittir ve bir kodun birçok matrisi vardır. 1. satırı 2. satıra eklersek kod aynı kalır, ama denetim 2'nin konumları artık 1, 2, 5 ve 6 olur. İki satırın toplamını yeni bir satır olarak da ekleyebiliriz. Kod değişmez, ama çizgenin bir denetimi daha olur.

Çizge üzerinde çalışan bir çözücü bu farkları görür. Demek ki bir çözücü hakkındaki soru, iyi çizgeler hakkında bir soru olur. Az ayrıt isteriz, çünkü her ayrıtın bir iş bedeli vardır. Ayrıca her küçük konum kümesinin birçok farklı denetimi olmasını isteriz; böylece birkaç hata birçok iz bırakır.

::: check chk:expc-opening
1. $h_j$, $j$ satırı olmak üzere, @ex:expc-seven örneğindeki matrisin $h_1 + h_2 + h_3$ denetimi hangi konumları okur?
2. Uzunluğu 5 olan ve ağırlığı çift sayı olan bütün kelimelerin ikili kodunun, bir denetimli Tanner çizgesini çizin. Uzunluğu 5 olan tekrar kodu için dört denetimli bir başkasını çizin.
3. İkili bir Tanner çizgesinin, derecesi 0 olan bir konumu vardır. Kodunun en küçük uzaklığı nedir?
:::
