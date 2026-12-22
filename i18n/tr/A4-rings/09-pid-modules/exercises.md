---
title: Alıştırmalar
source: content/A4-rings/09-pid-modules/exercises.md
source_hash: "89d24da5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:snf-two-by-two {level=1}
Aşağıdaki matrislerin her birinin $\mathbb{Z}$ üzerindeki Smith normal biçimini ve $\mathbb{Z}^2 / N$ grubunu bulun. Burada $N$, sütunların gerdiği alt gruptur.

1. $\begin{pmatrix} 3 & 6 \\ 9 & 12 \end{pmatrix}$.
2. $\begin{pmatrix} 4 & 10 \\ 6 & 14 \end{pmatrix}$.
3. $\begin{pmatrix} 5 & 0 \\ 0 & 7 \end{pmatrix}$.
:::

::: exercise exr:snf-z4-z6-z9 {level=1}
$G = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/9$ olsun.

1. $G$ grubunun elemanter bölenlerini ve değişmez çarpanlarını bulun.
2. $G$, $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ ile izomorf mudur?
:::

::: exercise exr:snf-order-60 {level=1}
Mertebesi $60$ olan değişmeli grupları izomorfizma farkıyla listeleyin. Her birini değişmez çarpanlarıyla ve elemanter bölenleriyle verin.
:::

::: exercise exr:snf-cyclic-sums {level=1}
Bu modüllerden hangileri devirlidir?

1. $\mathbb{Z}$ üzerinde $\mathbb{Z}/6 \oplus \mathbb{Z}/35$ ve $\mathbb{Z}/6 \oplus \mathbb{Z}/9$.
2. $\mathbb{Q}[x]$ üzerinde $\mathbb{Q}[x]/(x^2 + 1) \oplus \mathbb{Q}[x]/(x - 1)$.
3. $\mathbb{Q}[x]$ üzerinde $\mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$.
:::

::: exercise exr:snf-order-360 {level=2}
Mertebesi $360$ olan değişmeli grupları izomorfizma farkıyla, değişmez çarpanlarını vererek listeleyin. Bunların kaç tanesi devirlidir?
:::

::: exercise exr:snf-qx-two {level=2}
$\mathbb{Q}[x]$ üzerinde, her $A$ matrisi için $xI - A$ matrisinin Smith normal biçimini bulun ve $V_A$ modülünü devirli modüllerin direkt toplamı olarak betimleyin.

1. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$.
2. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.
3. $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$.
:::

::: exercise exr:snf-stacked-basis {level=2}
$N \subseteq \mathbb{Z}^2$, $(3, 1)$ ve $(1, 3)$ vektörlerinin gerdiği alt grup olsun. $N \subseteq \mathbb{Z}^2$ için uyumlu tabanlar bulun, işe yaradıklarını kontrol edin ve $\mathbb{Z}^2 / N$ grubunu bulun.
:::

::: exercise exr:snf-z3-quotient {level=2}
$N \subseteq \mathbb{Z}^3$, şu matrisin sütunlarının gerdiği alt grup olsun:
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
$\mathbb{Z}^3 / N$ grubunun değişmez çarpanlarını ve elemanter bölenlerini bulun ve mertebesinin $|\det A|$ olduğunu kontrol edin.
:::

::: exercise exr:snf-index-p {level=2}
$p$ bir asal sayı olsun.

1. $\mathbb{Z}^n$ içinde indeksi $p$ olan bir $N$ alt grubunun $p\mathbb{Z}^n$ alt grubunu içerdiğini ve $\mathbb{Z}^n / N \cong \mathbb{Z}/p$ olduğunu gösterin.
2. İndeksi $p$ olan alt grupların $\mathbb{F}_p^n$ uzayının $n - 1$ boyutlu alt uzaylarına karşılık geldiğini ve bunların sayısının $(p^n - 1)/(p - 1)$ olduğunu gösterin.
3. Sayımı $n = 2$ için @prop:snf-sublattice-count ile karşılaştırarak kontrol edin.
:::

::: exercise exr:snf-not-pid {level=2}
$R = \mathbb{Z}[x]$ üzerinde, $1 \times 2$ boyutlu $\begin{pmatrix} 2 & x \end{pmatrix}$ matrisinin $\begin{pmatrix} d & 0 \end{pmatrix}$ biçimindeki hiçbir matrise denk olmadığını gösterin. Demek ki @thm:snf-smith, $\mathbb{Z}[x]$ üzerinde geçerli değildir.
:::

::: exercise exr:snf-subgroups-q {level=3}
1. $\mathbb{Q}$ içindeki her sonlu üreteçli alt grubun devirli olduğunu gösterin.
2. Buradan $\mathbb{Q}$'nun bir $\mathbb{Z}$-modülü olarak sonlu üreteçli olmadığı sonucunu çıkarın.
3. $\mathbb{Q}$ içinde $0$ dışında burulma elemanı olmadığını gösterin. @cor:snf-torsion-free sonucunun hangi varsayımı sağlanmıyor?
:::

::: exercise exr:snf-unimodular-row {level=3}
$R$ bir esas ideal bölgesi olsun ve $a_1, \dots, a_n \in R$ elemanlarının en büyük ortak böleni $1$ olsun. $R$ üzerinde, ilk satırı $(a_1, \dots, a_n)$ olan tersinir bir $n \times n$ matris bulunduğunu gösterin. $\mathbb{Z}$ üzerinde $(6, 10, 15)$ için böyle bir matris bulun.
:::

::: exercise exr:snf-hom-count {level=3}
$G = \mathbb{Z}/m_1 \oplus \dots \oplus \mathbb{Z}/m_k$ ve $H = \mathbb{Z}/n_1 \oplus \dots \oplus \mathbb{Z}/n_l$ olsun.

1. $G \to H$ homomorfizmalarının sayısının $\prod_{i, j} \gcd(m_i, n_j)$ olduğunu gösterin. @prop:modh-hom-cyclic önermesini kullanın.
2. $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \to \mathbb{Z}/6 \oplus \mathbb{Z}/8$ homomorfizmalarını sayın.
3. Her $q$ asal kuvveti için $|\operatorname{Hom}(\mathbb{Z}/q, G)| = |\operatorname{Hom}(\mathbb{Z}/q, G')|$ olan iki sonlu değişmeli grup $G$ ve $G'$ için bu grupların izomorf olduğunu gösterin.
:::

::: exercise exr:snf-sublattice-count {level=3}
$n \geq 1$ olsun.

1. $\mathbb{Z}^2 / N \cong \mathbb{Z}/n$ olan $N$ alt gruplarının, $\mathbb{Z}^2 \to \mathbb{Z}/n$ örten homomorfizmalarının çekirdekleri olduğunu ve böyle iki dönüşümün çekirdeklerinin, ancak ve ancak dönüşümler $\mathbb{Z}/n$ grubunun bir otomorfizması farkıyla aynıysa eşit olduğunu gösterin.
2. $\mathbb{Z}^2 \to \mathbb{Z}/n$ örten homomorfizmalarının sayısının $n^2 \prod_{p \mid n} (1 - 1/p^2)$ olduğunu gösterin.
3. Buradan bu alt grupların sayısının $n \prod_{p \mid n} (1 + 1/p)$ olduğunu çıkarın ve $n = 4$ için @ex:snf-index-four ile karşılaştırarak kontrol edin.
:::

::: exercise exr:snf-smith1861 {level=4 source=smith1861}
Smith'in makalesi [@smith1861] dikdörtgen biçimli bir tam sayı matrisiyle çalışır. Makalenin, matrisin değişmezlerini minörlerinin en büyük ortak bölenleriyle tanımladığı yeri ve bir matrisin köşegen biçime getirilebileceğini ispatladığı yeri bulun. İfadeleri @thm:snf-smith ve @prop:snf-minors ile karşılaştırın. Smith'in ispatı, @thm:snf-smith ispatının hangi adımlarını kullanıyor?
:::

::: exercise exr:snf-frobenius1879 {level=4 source=frobenius1879}
Frobenius [@frobenius1879] tam sayı matrislerini ve polinom matrislerini birlikte ele alır. Onun değişmez çarpanlar için kullandığı adı ve aynı boyutlu iki matrisin ancak ve ancak değişmez çarpanları aynı ise denk olduğunu gösteren ispatını bulun. Bunu, matrisler yerine modülleri kullanan @thm:snf-uniqueness ispatıyla karşılaştırın.
:::

::: exercise exr:snf-kaplansky1949 {level=4 source=kaplansky1949}
Kaplansky [@kaplansky1949], üzerindeki her matris, köşegen elemanları sırayla birbirini bölen bir köşegen matrise denk olan $R$ değişmeli halkasına *elemanter bölen halkası* der.

1. Tanımı makaleden okuyun ve bir esas ideal bölgesinin elemanter bölen halkası olduğunu kontrol edin.
2. İki üreteci olan her ideali esas olan bir tamlık bölgesine *Bézout bölgesi* denir. Bir elemanter bölen bölgesinin Bézout bölgesi olduğunu gösterin. $\begin{pmatrix} a & b \end{pmatrix}$ matrisini kullanın.
:::

::: exercise exr:snf-compute {level=2 compute=true}
`examples/A4/smith` paketini kullanın.

1. Elemanları $\gcd(i, j)$ olan $6 \times 6$ boyutlu $G$ matrisinin Smith normal biçimini bulun. Değişmez çarpanların çarpımının $\det G = \varphi(1)\varphi(2)\cdots\varphi(6) = 32$ olduğunu kontrol edin. Burada $\varphi$, Euler fonksiyonudur.
2. Aynısını $8 \times 8$ boyutlu matris için yapın ve karşılaştırın.
3. Elemanları $-10$ ile $10$ arasında olan $2 \times 2$ matrisleri rastgele seçin ve $\det A \neq 0$ olanları tutun. Bunlardan $\mathbb{Z}^2 / A\mathbb{Z}^2$ grubunun devirli olduğu matrislerin oranını tahmin edin. Bunu, en büyük ortak böleni $1$ olan tam sayı dörtlülerinin yoğunluğu olan $1/\zeta(4) = 90/\pi^4 \approx 0.924$ ile karşılaştırın.
:::

## Konuşalım

- Yapı teoreminin iki biçimi vardır: değişmez çarpanlarla ve elemanter bölenlerle. Bir arkadaşınızla, verilen mertebedeki grupları saymayı hangi biçimin kolaylaştırdığını ve en az üreteç sayısını okumayı hangi biçimin kolaylaştırdığını tartışın.
- @thm:snf-smith ispatı yalnızca her eleman çiftinin, kendilerinin bir bileşimi olan bir en büyük ortak böleni olmasını gerektirir. İspatın $\mathbb{Z}[x]$ üzerinde nerede bozulacağını ve $\ell(a)$ uzunluğunun neden gerektiğini konuşun.
- Bir cisim üzerinde her modül serbesttir ve yapı teoremi yalnızca bir vektör uzayının bir boyutu olduğunu söyler. Teoremin $\mathbb{Z}$ üzerinde hangi yeni bilgiyi verdiğini ve $F[x]$ üzerinde neyi verdiğini açıklayın.
- Küçük bir proje: $200$'e kadar her $n$ için mertebesi $n$ olan değişmeli grupları sayın ve en çok gruba sahip $n$ sayısını bulun.
