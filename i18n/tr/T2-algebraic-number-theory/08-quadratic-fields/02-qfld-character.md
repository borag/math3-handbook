---
title: "Diskriminantlar ve karakterler"
source: content/T2-algebraic-number-theory/08-quadratic-fields/02-qfld-character.md
source_hash: "7eb23251"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Derecesi $2$ olan bir $K$ sayı cismine **kuadratik cisim** (quadratic field) denir. Karesiz tek bir $m \neq 0, 1$ tam sayısı için $\mathbb{Q}(\sqrt m)$'dir. $m > 0$ olduğunda bir **gerçek kuadratik cisim** (real quadratic field), $m < 0$ olduğunda ise bir **sanal kuadratik cisim** (imaginary quadratic field) adını alır. Bu kısımda tek bir tam sayı cismi adlandırır ve $p$'nin tek bir fonksiyonu asalların nasıl parçalandığını söyler.

## Diskriminant cismi adlandırır

@ex:nfld-quadratic gereğince $\mathbb{Q}(\sqrt m)$'nin tam sayılarının tabanı $1, \omega$'dır; burada $m \equiv 2, 3 \pmod 4$ için $\omega = \sqrt m$ ve $m \equiv 1 \pmod 4$ için $\omega = (1 + \sqrt m)/2$'dir. Demek ki diskriminant şudur:
$$ d = \begin{cases} 4m & \text{eğer } m \equiv 2, 3 \pmod 4, \\ m & \text{eğer } m \equiv 1 \pmod 4. \end{cases} $$ {#eq:qfld-disc}

::: definition def:qfld-fundamental (Temel diskriminant)
Bir kuadratik cismin diskriminantına **temel diskriminant** (fundamental discriminant) denir. Demek ki iki türden birinde olan bir $d \neq 1$ tam sayısıdır: $d \equiv 1 \pmod 4$ karesizdir, ya da $m$ karesiz ve $m \equiv 2, 3 \pmod 4$ olmak üzere $d = 4m$'dir.
:::

::: lean def:qfld-fundamental
:::

Her iki durumda da $K = \mathbb{Q}(\sqrt d)$'dir, dolayısıyla $d$, $K$'yi belirler. Şunlar da geçerlidir:
$$ \mathcal{O}_K = \Bigl\{ \frac{x + y\sqrt d}{2} : x, y \in \mathbb{Z},\ x - dy \text{ çift sayı} \Bigr\} , \qquad \operatorname{N}\Bigl(\frac{x + y\sqrt d}{2}\Bigr) = \frac{x^2 - dy^2}{4} . $$ {#eq:qfld-integers}
$0$'a en yakın temel diskriminantlar aşağıda $-3, -4, -7, -8, -11$, yukarıda ise $5, 8, 12, 13, 17$'dir. $-12$ ve $-16$ sayıları listede yoktur. Bunlar daha küçük olan $\mathbb{Z}[\sqrt{-3}]$ ve $\mathbb{Z}[2i]$ halkalarının diskriminantlarıdır.

Temel diskriminantlar çarpanlarına ayrılır. *Asal diskriminantlar* $-4$, $8$, $-8$ ve tek sayı olan her $q$ asalı için, $q^* \equiv 1 \pmod 4$ olacak biçimde, $q^* = (-1)^{(q-1)/2}q$'dur.

::: lemma lem:qfld-prime-discriminants (Asal diskriminantlar) {lean="none: Mathlib has no factorization of a fundamental discriminant into prime discriminants"}
$t$, $d$ temel diskriminantını bölen asalların sayısı olsun. O zaman ikişer ikişer aralarında asal olan $d_i$ asal diskriminantları ile $d = d_1 \cdots d_t$'dir ve bu çarpanlara ayrılış sıra farkıyla biriciktir.
:::

::: proof
Tek sayı olan bir $q \mid d$ asalının çarpanı $q^*$ olmalıdır. $e$, bu $q^*$'ların çarpımı olsun, dolayısıyla $e \equiv 1 \pmod 4$'tür. $d$ tek sayıysa $d = \pm e$'dir ve ikisi de $4$ modülünde $1$'dir, dolayısıyla $d = e$ olur. $m \equiv 3 \pmod 4$ ile $d = 4m$ ise $m = \pm e$'dir, dolayısıyla $m = -e$ ve $d = -4e$ olur. $m$ çift sayı olmak üzere $d = 4m$ ise $m = \pm 2e$ ve $d = \pm 8e$'dir. Demek ki $2$ asalı için tam olarak bir çarpan uyar.
:::

Örneğin $-20 = (-4) \cdot 5$, $-56 = (-7) \cdot 8$, $-84 = (-4)(-3)(-7)$ ve $40 = 5 \cdot 8$'dir.

## Karakter

@prop:ramk-quadratic gereğince bir $p$ asalı $p \mid d$ olduğunda $K$'de dallanır, bunun dışında parçalanır ya da atıldır. $\mathfrak{p} \neq \mathfrak{p}'$ ile $p\mathcal{O}_K = \mathfrak{p}\mathfrak{p}'$ olduğunda $p$ *parçalanır* deriz.

::: definition def:qfld-character (Bir kuadratik cismin karakteri)
Diskriminantı $d$ olan bir **kuadratik cismin karakteri** (character of a quadratic field), pozitif tam sayılar üzerinde, $\chi_d(1) = 1$ ve $\chi_d(nn') = \chi_d(n)\chi_d(n')$ olan ve $p$ asallarındaki değerleri şunlar olan $\chi_d$ fonksiyonudur:
$$ \chi_d(p) = \begin{cases} 1 & \text{eğer } p \text{ şu cisimde parçalanıyorsa: } K, \\ -1 & \text{eğer } p \text{ atıl ise}, \\ 0 & \text{eğer } p \text{ dallanıyorsa}. \end{cases} $$
Ona $d$'nin **Kronecker sembolü** (Kronecker symbol) de denir.
:::

::: lean def:qfld-character
:::

Tanım asallara birbiri ardına bakar. Karşılıklılık onu bir tabloya dönüştürür. Asal diskriminantlar için, $n$ pozitif tam sayıları üzerinde $\nu$ fonksiyonlarını Jacobi sembolleriyle tanımlarız:
$$ \nu_{q^*}(n) = \left(\frac{n}{q}\right), \qquad \nu_{-4}(n) = \left(\frac{-1}{n}\right), \quad \nu_8(n) = \left(\frac{2}{n}\right), \quad \nu_{-8}(n) = \left(\frac{-2}{n}\right) , $$ {#eq:qfld-prime-characters}
burada son üçü tek sayı olan $n$ içindir ve çift sayı olan $n$ için $0$'dır. Her biri çarpımsaldır. @prop:rcp-jacobi-rules gereğince $\nu_{q^*}(n)$, $n$'nin $q$ modülündeki sınıfına bağlıdır. $\nu_{-4}(n)$ değeri $n \equiv 1$ için $1$, $n \equiv 3 \pmod 4$ için $-1$'dir. $\nu_8$ fonksiyonu $8$ modülündeki $1, 7$ sınıflarında $1$, $\nu_{-8}$ ise $1, 3$ sınıflarında $1$'dir. Tek sayı olan öteki sınıflarda $-1$'dirler.

::: theorem thm:qfld-character (Karakter periyodiktir) {lean="none: the theorem is stated through prime discriminants, which Mathlib does not have"}
$d = d_1 \cdots d_t$, asal diskriminantlarıyla birlikte bir temel diskriminant olsun. O zaman her $n \geq 1$ için şu geçerlidir:
$$ \chi_d(n) = \nu_{d_1}(n) \cdots \nu_{d_t}(n) . $$ {#eq:qfld-character-product}
Demek ki $\chi_d(n)$ yalnızca $n$'nin $\lvert d \rvert$ modülündeki sınıfına bağlıdır ve ancak ve ancak $\gcd(n, d) > 1$ ise $0$'dır. $n + n' \equiv 0 \pmod{\lvert d \rvert}$ olan pozitif $n$ ve $n'$ için, $d > 0$ ise $\chi_d(n') = \chi_d(n)$ ve $d < 0$ ise $\chi_d(n') = -\chi_d(n)$'dir.
:::

::: proof
@eq:qfld-character-product eşitliğinin her iki tarafı da çarpımsaldır ve $n = 1$'de $1$'dir. Demek ki bir $n = p$ asalı almak yeter. $p \mid d$ ise her iki taraf da $0$'dır.

$p \nmid d$ tek sayı olsun. O zaman $p$ ancak ve ancak $d$, $p$ modülünde bir kare ise parçalanır. Demek ki $\chi_d(p)$, $\left(\frac dp\right) = \prod_i \left(\frac{d_i}{p}\right)$ Legendre sembolüdür. $d_i = -4, 8, -8$ için çarpan $\left(\frac{-1}{p}\right)$, $\left(\frac{2}{p}\right)$ ya da $\left(\frac{-2}{p}\right)$'dir, çünkü $4$ bir karedir. $d_i = q^*$ için @thm:rcp-jacobi-reciprocity teoremini ve $\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}$ eşitliğini kullanırız:
$$ \left(\frac{q^*}{p}\right) = \left(\frac{-1}{p}\right)^{(q-1)/2}\left(\frac qp\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}\left(\frac qp\right) = \left(\frac pq\right) . $$
Her durumda çarpan $\nu_{d_i}(p)$'dir.

$p = 2$ olsun ve $d$ tek sayı olsun. O zaman $2$, $d \equiv 1 \pmod 8$ için parçalanır, $d \equiv 5 \pmod 8$ için atıldır. Birinci durumda $\lvert d \rvert \equiv \pm 1 \pmod 8$, ikinci durumda ise $\lvert d \rvert \equiv \pm 3 \pmod 8$'dir. Demek ki $\chi_d(2)$, $\left(\frac{2}{\lvert d \rvert}\right) = \prod_{q \mid d}\left(\frac 2q\right) = \prod_i \nu_{d_i}(2)$ Jacobi sembolüdür. Bu, @eq:qfld-character-product eşitliğini ispatlar.

$\nu_{d_i}(n)$ fonksiyonu $n$'nin $\lvert d_i \rvert$ modülündeki sınıfına bağlıdır ve ancak ve ancak $\gcd(n, d_i) > 1$ ise $0$'dır, dolayısıyla ikinci iddia çıkar. Son iddia için $n + n'$, $\lvert d \rvert$'nin bir katı olsun. O zaman $\nu_{q^*}(n') = \left(\frac{-1}{q}\right)\nu_{q^*}(n)$'dir ve işaret $q^*$'ın işaretidir. $4$ ve $8$ modülündeki tablolardan, işaret $\nu_{-4}$ ve $\nu_{-8}$ için $-1$, $\nu_8$ için $1$'dir. Demek ki her zaman $d_i$'nin işaretidir ve bu işaretlerin çarpımı $d$'nin işaretidir.
:::

Bundan sonra $\nu_{d_i}$ yerine $\chi_{d_i}$ yazarız. Bu, @def:qfld-character tanımıyla uyuşur, çünkü $t = 1$ için teorem $\chi_{d_1} = \nu_{d_1}$ olduğunu söyler. Demek ki $\chi_d = \chi_{d_1} \cdots \chi_{d_t}$'dir.

::: example ex:qfld-chi-23 ($\mathbb{Q}(\sqrt{-23})$ cismi)
Burada $\chi_{-23}(n) = \left(\frac{n}{23}\right)$'tür. Değer, $23$ modülündeki kareler üzerinde $1$'dir; bunlar $1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$ sınıflarıdır. Demek ki $2$, $3$ ve $13$ parçalanır, $5$ ve $7$ atıldır, $23$ ise dallanır. $47 \equiv 1$ asalı parçalanır, $1009 = 43 \cdot 23 + 20$ asalı ise atıldır. @fig:qfld-character içinde $n$ ve $23 - n$ noktalarının işaretleri terstir, çünkü $d < 0$'dır.
:::

::: figure fig:qfld-character {fig=t2-qfld-character width=0.62}
$\chi_{-23}$'ün, $23$ modülündeki kalanlar üzerindeki değerleri; en üstteki $0$'dan başlayarak saat yönünde. Dolu bir noktanın değeri $1$, içi boş bir noktanın değeri $-1$, $0$'daki çarpının değeri $0$'dır. Noktalı doğrular $n = 1, 2, 3$ için $n$ ile $23 - n$'yi birleştirir.
:::

::: pitfall pit:qfld-kronecker (2 asalı)
Tek sayı olan $p$ için parçalanmaya “$d$, $p$ modülünde bir kare midir?” sorusuyla karar verilebilir. $p = 2$ için bu soru işe yaramaz, çünkü her tam sayı $2$ modülünde bir karedir. $2$ asalı, $d$, $8$ modülünde $1$ olduğunda parçalanır. $d = -23 \equiv 1 \pmod 8$ için parçalanır, $d = -19 \equiv 5 \pmod 8$ için ise atıldır.
:::

::: check chk:qfld-character
1. $-24$, $-28$, $-36$, $21$, $45$ ve $60$'tan hangileri temel diskriminanttır? Cisimleri adlandırın.
2. $-24$, $60$ ve $-104$'ü asal diskriminantların çarpımları olarak yazın.
3. $2$, $3$ ve $11$, $\mathbb{Q}(\sqrt{10})$'da nasıl parçalanır? Bir asal orada $40$ modülündeki hangi kalanlar için parçalanır?
:::
