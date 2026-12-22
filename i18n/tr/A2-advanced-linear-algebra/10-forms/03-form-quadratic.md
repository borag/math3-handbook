---
title: Cisim üzerinde kuadratik formlar
source: content/A2-advanced-linear-algebra/10-forms/03-form-quadratic.md
source_hash: "89672c3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kuadratik formlar ve polarizasyon

A1'de kuadratik form, $\mathbb{R}^n$ üzerinde $x^{\mathsf T}Ax$ biçiminde bir fonksiyondu. Genel bir cisim üzerinde onu, matris kullanmadan, iki özelliğiyle tanımlarız.

::: definition def:form-quadratic-field (Cisim üzerinde kuadratik form)
$F$ cismi üzerindeki bir $V$ vektör uzayında bir **cisim üzerinde kuadratik form** (quadratic form over a field), şu iki koşulu sağlayan bir $Q : V \to F$ dönüşümüdür: $F$ içindeki her $a$ ve $V$ içindeki her $v$ için $Q(av) = a^2Q(v)$ olur ve
$$ B_Q(u, v) = Q(u + v) - Q(u) - Q(v) $$
bir çift doğrusal formdur. $F^n$ üzerindeki iki $Q$ ve $Q'$ kuadratik formu, tersinir bir $P$ matrisi için $Q'(x) = Q(Px)$ ise [denk kuadratik formlar]{.idx} olarak adlandırılır.
:::

::: lean def:form-quadratic-field
:::

$B_Q$ formu simetriktir. Koordinatlarda bir kuadratik form, 2. dereceden homojen bir polinomdur: $Q(x) = \sum_{i \le j} c_{ij}x_ix_j$ (@exr:form-quadratic-polynomial). Her simetrik $B$ çift doğrusal formu, $Q(v) = B(v, v)$ kuadratik formunu verir ve bu durumda $B_Q = 2B$ olur. 2'ye bölebildiğimizde bu iki yönde de çalışır.

::: theorem thm:form-polarization (Polarizasyon)
$F$ içinde $1 + 1 \neq 0$ olsun. $Q(v) = B(v, v)$ ile $B \mapsto Q$ dönüşümü ve
$$ B(u, v) = \tfrac12\left(Q(u + v) - Q(u) - Q(v)\right) $$ {#eq:form-polarization}
ile $Q \mapsto B$ dönüşümü, $V$ üzerindeki simetrik çift doğrusal formlarla kuadratik formlar arasında birbirinin tersi olan birebir örten dönüşümlerdir.
:::

::: proof
$B$ simetrik olmak üzere $Q(v) = B(v, v)$ ise $Q(u + v) - Q(u) - Q(v) = B(u, v) + B(v, u) = 2B(u, v)$ olur, dolayısıyla @eq:form-polarization yeniden $B$'yi verir. Tersine, $Q$ bir kuadratik form ve $B = \frac12B_Q$ olsun. O zaman $B$ çift doğrusal ve simetriktir, ayrıca $B(v, v) = \frac12(Q(2v) - 2Q(v)) = \frac12(4Q(v) - 2Q(v)) = Q(v)$ olur.
:::

::: lean thm:form-polarization
:::

Matrislerde $\sum_{i \le j} c_{ij}x_ix_j$ polinomu, köşegen elemanları $c_{ii}$ ve köşegen dışındaki elemanları $c_{ij}/2$ olan simetrik matrise karşılık gelir. Böylece $x_1^2 + 6x_1x_2 + 5x_2^2$ polinomunun matrisi $\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$ olur. İki kuadratik form ancak ve ancak matrisleri kongrüent ise denktir ve @thm:form-orthogonal-basis her kuadratik formun bir [köşegen forma]{.idx} denk olduğunu söyler: $d_1x_1^2 + \dots + d_nx_n^2$. Gerçek durumda bu, Lagrange'ın yöntemiydi: her seferinde bir değişken alarak kareye tamamlamak.

Karakteristik 2'de polarizasyon bozulur. $\mathbb{F}_2$ üzerinde $Q(x) = x_1x_2$ formu hiçbir simetrik $B$ için $B(x, x)$ değildir, çünkü $1 + 1 = 0$ iken $B(x, x) = a_{11}x_1^2 + a_{22}x_2^2$ olur. Yani karakteristik 2'de bir kuadratik form, kendi çift doğrusal formu $B_Q$'dan daha fazla bilgi taşır ve oradaki teori farklıdır. Bundan sonra $1 + 1 \neq 0$ olduğunu varsayarız.

## Cevap cisme bağlıdır

İki köşegen form ne zaman denktir? $x_k$'yi sıfırdan farklı bir $c$ ile çarpmak $d_k$'yi $c^2$ ile çarpar. Bu yüzden yalnızca $d_k$'nin, sıfırdan farklı karelere göre sınıfı önemlidir ve cevap, $F$ içinde hangi sayıların kare olduğuna bağlıdır.

- $\mathbb{C}$ üzerinde her sayı bir karedir ve @sec:form-orthogonal-bases kısmında gösterildiği gibi tek değişmez ranktır.
- $\mathbb{R}$ üzerinde kareler en az 0 olan sayılardır ve her $d_k$, $1$, $-1$ ya da $0$ yapılabilir. İşaretler @sec:form-inertia kısmında sayılır.
- $\mathbb{Q}$ üzerinde çok sayıda sınıf vardır. Örneğin $x^2 + y^2$ ile $x^2 + 3y^2$ denk değildir, çünkü 1 ve 3 determinantları, bir kesrin karesi olmayan bir çarpanla farklılaşır. Ama $2x^2 + 2y^2$, $x^2 + y^2$ ile denktir, çünkü $2x^2 + 2y^2 = (x + y)^2 + (x - y)^2$.
- $p$ tek sayı olmak üzere $\mathbb{F}_p$ üzerinde, sıfırdan farklı sayıların yarısı karedir. Her sayı iki karenin toplamıdır (@exr:form-two-squares) ve dejenere olmayan bir form, $x_1^2 + \dots + x_{n-1}^2 + dx_n^2$ formuna denktir. Burada $d$, 1 ya da kare olmayan sabit bir sayıdır [@serre1973]. Yani her rank için iki sınıf vardır.

@fig:form-finite-conic içindeki resim, sonlu bir cisim üzerinde bir kuadratik form gösterir.

::: figure fig:form-finite-conic {fig=a2-form-finite-conic width=0.95}
$\mathbb{F}_p^2$ düzleminde $x^2 + y^2 = 1$ denkleminin noktaları, $p = 11$ (solda) ve $p = 13$ (sağda) için, $p \times p$ ızgarasında renkli noktalar olarak. Her “çember”in 12 noktası vardır: $p$ sayısı 4'e bölündüğünde kalan 3 ise $p + 1$, kalan 1 ise $p - 1$ nokta. İkinci durumda $-1 = 5^2$ bir karedir ve iki izotrop doğru $y = 5x$ ile $y = -5x$ (gri) eğriyle hiçbir yerde kesişmez. Bunlar, eğrinin yitirdiği iki yöndür.
:::

::: check chk:form-quadratic
$\mathbb{Q}$ üzerinde $Q(x) = 3x_1^2 - 4x_1x_2 + x_2x_3$ formunun simetrik matrisini yazın ve @eq:form-polarization ile $B(e_1, e_2)$ değerini bulun.
:::
