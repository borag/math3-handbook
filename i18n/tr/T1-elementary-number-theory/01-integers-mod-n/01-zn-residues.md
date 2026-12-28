---
title: Kalan sistemleri ve $\mathbb{Z}/n\mathbb{Z}$
source: content/T1-elementary-number-theory/01-integers-mod-n/01-zn-residues.md
source_hash: "e3af275d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $n \geq 2$ modülü sabitleyin. F1 tam sayıları $[0], [1], \dots, [n-1]$ olmak üzere $n$ kalan sınıfına ayırdı (@def:residue-class) ve denk sayıların toplamlarının ve çarpımlarının da denk olduğunu gösterdi (@prop:pc-congruence-arithmetic). Bu kısım sınıfların kümesine bir ad verir ve bu kümenin çarpım tablosuna bakar.

## Kalan sistemleri

Sınıflarla hesap yapmak için her sınıftan bir tam sayı seçeriz. Olağan seçim $0, 1, \dots, n - 1$ kalanlarıdır, ama başka seçimler çoğu zaman daha iyidir.

::: definition def:zn-complete-system (Tam kalan sistemi)
$n \geq 2$ olsun. $n$ tam sayıdan oluşan bir küme $n$ modülündeki her kalan sınıfından tek bir tam sayı içeriyorsa, bu kümeye $n$ modülünde bir **tam kalan sistemi** (complete residue system) denir.
:::

::: lean def:zn-complete-system
:::

$n$ tane sınıf olduğundan, $n$ tam sayıdan oluşan bir küme ancak ve ancak hiçbir iki elemanı $n$ modülünde denk değilse bir tam kalan sistemidir. $\{0, 1, \dots, n-1\}$ kalanları bir tam kalan sistemi oluşturur. Tek sayı olan $n$ için $-(n-1)/2$'den $(n-1)/2$'ye kadar olan sayılar bir başkasını oluşturur: en küçük mutlak kalanlar. 7 modülünde bunlar $-3, -2, \dots, 3$ sayılarıdır ve elle yapılan hesapları kısaltır: $6 \cdot 5 \equiv (-1)(-2) = 2 \pmod 7$.

::: proposition prop:zn-shift-scale (Tam kalan sistemini taşımak)
$\{r_1, \dots, r_n\}$ kümesi $n$ modülünde bir tam kalan sistemi, $\gcd(a, n) = 1$ ve $b$ herhangi bir tam sayı olsun. O zaman $\{a r_1 + b, \dots, a r_n + b\}$ kümesi $n$ modülünde bir tam kalan sistemidir.
:::

::: proof
$n$ tane sayı vardır, bu yüzden hiçbir ikisinin denk olmadığını göstermek yeter. $a r_i + b \equiv a r_j + b$ ise $a r_i \equiv a r_j$ olur ve $a$ sadeleştirilerek $r_i \equiv r_j$ bulunur (@cor:pc-cancel). $r_i$ sayıları farklı sınıflarda olduğundan $i = j$ olur.
:::

::: lean prop:zn-shift-scale
:::

$\gcd(a, n) = 1$ koşulu gereklidir. 6 modülünde $2 \cdot 0, 2 \cdot 1, \dots, 2 \cdot 5$ sayıları $0, 2, 4, 0, 2, 4$ kalanlarını verir ve üç sınıf atlanır.

## Sınıfların halkası

::: definition def:zn-ring ($n$ modülünde tam sayılar)
$n \geq 2$ olsun. $n$ modülündeki kalan sınıflarının kümesi, $[a] + [b] = [a + b]$ toplamı ve $[a][b] = [ab]$ çarpımıyla birlikte, $\mathbb{Z}/n\mathbb{Z}$ ile gösterilir; buna $n$ modülünde tam sayılar denir.
:::

::: lean def:zn-ring
:::

@prop:pc-congruence-arithmetic gereğince toplam ve çarpım, sınıflardan seçtiğimiz $a$ ve $b$ tam sayılarına bağlı değildir. Bu yüzden tam sayı aritmetiğinin kuralları aynen geçerlidir: toplam ve çarpım değişmeli ve birleşmelidir, çarpımın toplam üzerine dağılma özelliği vardır, $[0]$ ve $[1]$ etkisiz elemanlardır ve $[-a]$, $[a]$'nın toplamsal tersidir. Cebir diliyle $\mathbb{Z}/n\mathbb{Z}$ bir değişmeli halkadır.

F1 bu küme için $\mathbb{Z}_n$ yazdı, başka kitaplar da öyle yazar. Biz $\mathbb{Z}/n\mathbb{Z}$ yazıyoruz, çünkü sayı teorisinde $\mathbb{Z}_p$ çoğu zaman $p$-adik tam sayıları gösterir ve bunlar @sec:zn-hensel kısmında karşımıza çıkar. $n = p$ asal olduğunda A2 aynı küme için, bir cisim olduğunu vurgulamak üzere $\mathbb{F}_p$ yazar. Karışıklık olmayacaksa köşeli parantezleri atarız ve $\mathbb{Z}/12\mathbb{Z}$ içinde $3 \cdot 4 = 0$ yazarız.

## Sıfır bölenler

Tam sayılarda bir çarpım yalnızca bir çarpan sıfır olduğunda sıfırdır. $\mathbb{Z}/12\mathbb{Z}$ içinde bu geçerli değildir: $3 \cdot 4 = 0$, $2 \cdot 6 = 0$ ve $8 \cdot 9 = 0$. @fig:zn-opening içindeki resimde turuncu hücreler bu tür çarpımların hepsini gösterir.

::: definition def:zn-zero-divisor (Sıfır bölen)
$n \geq 2$ olsun. $\mathbb{Z}/n\mathbb{Z}$'nin bir $a \neq 0$ sınıfı için $ab = 0$ koşulunu sağlayan bir $b \neq 0$ sınıfı varsa, $a$'ya bir **sıfır bölen** (zero divisor) denir.
:::

::: lean def:zn-zero-divisor
:::

::: proposition prop:zn-zero-divisor-gcd (Sıfır bölenler ve en büyük ortak bölen)
$n \geq 2$ ve $a \not\equiv 0 \pmod n$ olsun. O zaman $a$, ancak ve ancak $\gcd(a, n) > 1$ ise $n$ modülünde bir sıfır bölendir.
:::

::: proof
$d = \gcd(a, n) > 1$ ve $b = n/d$ olsun. O zaman $0 < b < n$ olduğundan $b \not\equiv 0$ olur ve $ab = (a/d) n \equiv 0$ bulunur. Tersine, $\gcd(a, n) = 1$ ve $ab \equiv 0$ olsun. O zaman $n \mid ab$ olur, dolayısıyla @lem:div-coprime-divides gereğince $n \mid b$, yani $b \equiv 0$ olur.
:::

Bu yüzden bir $p$ asalı modülünde sıfır bölen yoktur ve sıfırdan farklı her sınıfın bir tersi vardır (@prop:inverse-mod-n). $1 < r, s < n$ olmak üzere bileşik bir $n = rs$ için $rs$ çarpımı 0'dır, oysa $r$ de $s$ de 0 değildir. Bir sonraki kısmın göstereceği gibi, sıfırdan farklı her sınıf ya bir sıfır bölendir ya da bir tersi vardır; ikisi birden asla olmaz.

::: example ex:zn-tables-12 ($\mathbb{Z}/12\mathbb{Z}$'nin tabloları)
@fig:zn-opening içindeki resimde 5'in satırı $0, 5, 10, 3, 8, 1, 6, 11, 4, 9, 2, 7$ biçimindedir. Bu satır her sınıfı birer kez içerir, bu yüzden her $c$ için $5x = c$ denkleminin tek bir çözümü vardır ve $5 \cdot 5 = 1$ olur. 8'in satırı $0, 8, 4, 0, 8, 4, \dots$ biçimindedir ve yalnızca $4 = \gcd(8, 12)$ sayısının katlarını içerir. Bu yüzden $8x = c$ denkleminin $4 \mid c$ ise dört çözümü vardır, değilse hiç çözümü yoktur. @sec:zn-linear bu örüntüyü her satır için ispatlar.
:::

::: pitfall pit:zn-cancel (Bir sıfır böleni sadeleştirmek)
$3 \cdot 4 \equiv 3 \cdot 8 \pmod{12}$ denkliğinden $4 \equiv 8$ sonucunu çıkaramayız. $ab \equiv ac$ denkliğinden $a$'yı sadeleştirmek için $\gcd(a, n) = 1$ gerekir (@cor:pc-cancel). Genel olarak $ab \equiv ac \pmod n$ denkliğinden yalnızca $b \equiv c \pmod{n/\gcd(a, n)}$ çıkar; bunu göstermeniz @exr:zn-solve-linear alıştırmasında istenir.
:::

::: check chk:zn-residues
1. $\{1, 3, 5, 7, 9, 11, 13\}$ kümesi 7 modülünde bir tam kalan sistemi midir?
2. $\mathbb{Z}/15\mathbb{Z}$'nin bütün sıfır bölenlerini bulun; 6 için $6b = 0$ koşulunu sağlayan bütün $b \neq 0$ sınıflarını bulun.
3. 12 modülünde $\{5 r + 2 : r = 0, 1, \dots, 11\}$ kümesi bir tam kalan sistemi midir? Ya $\{4 r + 2\}$ kümesi?
:::
