---
title: Uyumlu tabanlar
source: content/A4-rings/09-pid-modules/04-snf-stacked.md
source_hash: "ab621413"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F^n$ uzayının bir $W$ alt uzayının tabanı, $F^n$ uzayının bir tabanına genişletilebilir. $R^n$ modülünün bir alt modülü için bu her zaman doğru değildir: $2\mathbb{Z}$ alt modülünün $2$ tabanı, $\mathbb{Z}$ modülünün bir tabanına genişletilemez. Smith normal biçimi, doğru olan en iyi sonucu verir. $R^n$ modülünün ve alt modülün tabanları, ikincinin her vektörü birincinin bir vektörünün katı olacak biçimde seçilebilir.

::: definition def:snf-stacked (Uyumlu tabanlar)
$N$, $R^n$ modülünün bir alt modülü olsun. $R^n$ modülünün bir $e_1, \dots, e_n$ tabanı ve $R$ halkasının $r \leq n$ olmak üzere sıfırdan farklı $d_1, \dots, d_r$ elemanları, $d_1 \mid d_2 \mid \dots \mid d_r$ olduğunda ve $d_1 e_1, \dots, d_r e_r$ kümesi $N$ alt modülünün bir tabanı olduğunda, $N \subseteq R^n$ için **uyumlu tabanlar** (stacked bases) oluşturur.
:::

::: proposition prop:snf-stacked (Uyumlu tabanlar vardır)
$R$ bir esas ideal bölgesi olsun. $R^n$ modülünün her $N$ alt modülünün uyumlu tabanları vardır.
:::

::: proof
@thm:snf-submodule-free gereğince $N$ alt modülünün $r \leq n$ olmak üzere bir $c_1, \dots, c_r$ tabanı vardır. $A$, sütunları $c_j$ olan $n \times r$ matrisi olsun. @thm:snf-smith gereğince $PAQ = D$ Smith normal biçiminde olacak şekilde tersinir $P$ ve $Q$ matrisleri vardır.

$e_1, \dots, e_n$, $P^{-1}$ matrisinin sütunları olsun. Bunlar $R^n$ modülünün bir tabanını oluşturur, çünkü $v \mapsto P^{-1}v$, $R^n$ modülünün standart tabanı onlara gönderen bir otomorfizmasıdır. $AQ$ matrisinin sütunları $N$ alt modülünü gerer, çünkü $Q$ tersinirdir. Bu sütunlar bağımsızdır da: $AQv = 0$ ise $A$ matrisinin sütunları bağımsız olduğundan $Qv = 0$ olur ve böylece $v = 0$ bulunur. Demek ki $AQ = P^{-1}D$ matrisinin sütunları $N$ alt modülünün bir tabanını oluşturur. $D$ matrisinin $j$. sütunu, $j$. standart taban vektörünün $d_j$ katıdır. Bu yüzden $P^{-1}D$ matrisinin $j$. sütunu $d_j e_j$ olur. Bir taban sıfır vektörü içermez, bu yüzden $d_1, \dots, d_r$ elemanlarının hepsi sıfırdan farklıdır. $D$ Smith normal biçiminde olduğundan her biri sıradaki elemanı böler.
:::

Uyumlu tabanlarda $N \to R^n$ içerme dönüşümünün matrisi $D$'dir: $N$ alt modülünün $j$. taban vektörünü $d_j e_j$ vektörüne gönderir. İki tarafta da taban seçmek, içerme dönüşümünü köşegen yapar. A2 teoremi alt uzaylar için bu biçimde ifade eder. Bu durumda bütün $d_j = 1$ olur.

::: example ex:snf-stacked (Düzlemde uyumlu tabanlar)
$N \subseteq \mathbb{Z}^2$, $(4, 2)$ ve $(2, 4)$ vektörleri tarafından gerilsin. $A = \begin{pmatrix} 4 & 2 \\ 2 & 4 \end{pmatrix}$ matrisinin Smith normal biçimi $\operatorname{diag}(2, 6)$'dır: elemanların en büyük ortak böleni $2$'dir ve $\det A = 12$'dir. @alg:snf-smith algoritmasının bir çalışması sütunların yerini değiştirir, 1. satırın $2$ katını 2. satırdan çıkarır ve 1. satırı temizler. Son işaret değişikliğinden önce şunları elde eder:
$$ P = \begin{pmatrix} 1 & 0 \\ -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix}, \qquad P^{-1} = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} . $$
Böylece $e_1 = (1, 2)$ ve $e_2 = (0, 1)$ vektörleri $\mathbb{Z}^2$ modülünün bir tabanıdır. $2e_1 = (2, 4)$ ve $-6e_2$ de $N$ alt modülünün bir tabanıdır. $6e_2 = (0, 6)$ olmak üzere $2e_1, 6e_2$ da öyledir. Gerçekten $(4, 2) = 2 \cdot (2, 4) - (0, 6)$ olur. @fig:snf-stacked eski tabanları ve uyumlu tabanları gösteriyor. $N$ için çizilen iki paralelkenarın da alanı $12$'dir. Bu, $N$ alt modülünün $\mathbb{Z}^2$ içindeki indeksidir ve $\mathbb{Z}^2 / N \cong \mathbb{Z}/2 \oplus \mathbb{Z}/6$ olur.
:::

::: figure fig:snf-stacked {fig=a4-snf-stacked width=0.85}
$(4, 2)$ ve $(2, 4)$ vektörlerinin gerdiği $N$ alt kafesi için uyumlu tabanlar. Büyük noktalar $N$ alt modülünün noktalarıdır. Solda: $\mathbb{Z}^2$ modülünün standart tabanı ve $N$ alt modülünün verilen tabanı, paralelkenarıyla birlikte. Sağda: $\mathbb{Z}^2$ modülünün $e_1 = (1, 2)$, $e_2 = (0, 1)$ tabanı ve $N$ alt modülünün $2e_1$, $6e_2$ tabanı. İkinci tabanın her vektörü, birincinin bir vektörünün katıdır.
:::

Tabanlar tek değildir. Örnekte $e_1$ ve $e_2 + e_1 = (1, 3)$ vektörleri de işe yarar. Bu durumda $N$ alt modülünün tabanı $2e_1$ ve $6(e_2 + e_1)$ olur, çünkü $6e_1 = 3 \cdot 2e_1$ vektörü $N$ içindedir. $d_j$ elemanları, @sec:snf-uniqueness kısmında gösterildiği gibi tersinir elemanlar farkıyla tektir, çünkü $R^n / N$ modülü tarafından belirlenirler.

::: corollary cor:snf-quotient-of-stacked (Uyumlu bir alt modüle göre bölüm modülü)
$e_1, \dots, e_n$ ve $d_1, \dots, d_r$, $N \subseteq R^n$ için uyumlu tabanlar ise
$$ R^n / N \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} . $$
:::

::: proof
$\varphi: R^n \to R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r}$ dönüşümü şöyle tanımlansın:
$$ \varphi(a_1 e_1 + \dots + a_n e_n) = (a_1 + (d_1), \dots, a_r + (d_r), a_{r+1}, \dots, a_n) $$
Bu dönüşüm iyi tanımlıdır, çünkü $e_i$ elemanları bir taban oluşturur, ve örten bir homomorfizmadır. Çekirdeği, $i \leq r$ için $d_i \mid a_i$ ve $i > r$ için $a_i = 0$ olan $\sum a_i e_i$ elemanlarından oluşur. Bunlar $d_1 e_1, \dots, d_r e_r$ elemanlarının bileşimleridir ve bu küme $N$'dir. Birinci izomorfizma teoremi (@thm:modh-isomorphism-theorems) sonucu verir.
:::

$\mathbb{Z}$ üzerinde ve $r = n$ için bölüm modülünün $|d_1 d_2 \cdots d_n|$ elemanı vardır. @prop:snf-minors gereğince bu sayı, sütunları $N$ alt modülünün bir tabanını oluşturan her $A$ matrisi için $|\det A|$ olur. Bu, A3 içindeki @prop:fab-index-det önermesidir.

::: check chk:snf-stacked
1. $N \subseteq \mathbb{Z}^2$, $(2, 0)$ ve $(0, 3)$ vektörleri tarafından gerilsin. $d_1 = 1$, $d_2 = 6$ ile birlikte $e_1 = (2, 3)$, $e_2 = (1, 1)$ vektörlerinin $N$ için uyumlu tabanlar olduğunu gösterin.
2. $N = 2\mathbb{Z}^2$ için uyumlu tabanlar bulun. $\mathbb{Z}^2$ modülünün hangi tabanları $e_1, e_2$ olarak kullanılabilir?
3. Rankı $n$ olan bir $N \subseteq \mathbb{Z}^n$ alt modülü için $|\mathbb{Z}^n / N| = |d_1 \cdots d_n|$ olduğunu gösterin.
:::
